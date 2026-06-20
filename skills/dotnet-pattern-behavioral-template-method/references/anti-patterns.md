# Template Method: Anti-patterns

Each entry: the symptom, the WRONG code, why it fails in C#/.NET, and the FIX.

## 1. Making the template method overridable

**Symptom:** The template method is `virtual` (or `abstract`), so a subclass can reorder, skip,
or replace the algorithm — defeating the pattern's one guarantee.

WRONG:

```csharp
public abstract class Report
{
    // WRONG: virtual template lets subclasses break the fixed order.
    public virtual void Generate()
    {
        Fetch();
        Render();
    }
    protected abstract void Fetch();
    protected abstract void Render();
}

public sealed class BrokenReport : Report
{
    public override void Generate() => Render();   // skipped Fetch(); structure violated
    protected override void Fetch() => Console.WriteLine("fetch");
    protected override void Render() => Console.WriteLine("render");
}
```

**Why it fails:** The whole point of Template Method is that the base class OWNS the algorithm's
structure. A `virtual` template hands that control back to subclasses, so the invariant ("Fetch
always runs before Render") is no longer enforced. Bugs surface only at runtime in specific
subclasses.

FIX: keep the template non-`virtual` (effectively `sealed`); expose only the steps.

```csharp
public abstract class Report
{
    // Non-virtual: order is guaranteed, no subclass can override it.
    public void Generate()
    {
        Fetch();
        Render();
    }
    protected abstract void Fetch();
    protected abstract void Render();
}
```

## 2. Exposing primitive operations as public API

**Symptom:** The step methods are `public`, so callers invoke them directly out of order,
bypassing the template.

WRONG:

```csharp
public abstract class Installer
{
    public void Install() { Download(); Unpack(); }

    // WRONG: public steps become a second, unguarded API.
    public abstract void Download();
    public abstract void Unpack();
}

// Caller can now do this and corrupt the flow:
// installer.Unpack();   // unpack before download
```

**Why it fails:** Primitive operations are implementation details of the algorithm, not part of
the object's contract. Public steps invite callers to run them in the wrong order and widen the
surface that subclasses must keep consistent.

FIX: make steps `protected` so only the template (and subclasses) can see them.

```csharp
public abstract class Installer
{
    public void Install() { Download(); Unpack(); }
    protected abstract void Download();
    protected abstract void Unpack();
}
```

## 3. Using Template Method when the variation must change at runtime

**Symptom:** You create subclasses to vary a single step that actually needs to be chosen or
swapped at runtime (or mocked in tests). The hierarchy fights you.

WRONG:

```csharp
public abstract class PriceCalculator
{
    public decimal Total(decimal amount) => amount + Tax(amount);
    protected abstract decimal Tax(decimal amount);  // varies by REGION, decided at runtime
}

public sealed class UsCalculator : PriceCalculator
{
    protected override decimal Tax(decimal a) => a * 0.07m;
}
public sealed class EuCalculator : PriceCalculator
{
    protected override decimal Tax(decimal a) => a * 0.20m;
}

// At runtime you must branch to pick a subclass:
// PriceCalculator calc = region == "EU" ? new EuCalculator() : new UsCalculator();
```

**Why it fails:** The tax rule is data/configuration chosen at runtime, not a compile-time type
distinction. Inheritance locks one rule per type, forces a `new`-branch everywhere, and makes the
step awkward to unit-test in isolation. This is a Strategy, not a Template Method.

FIX: inject the varying step (Strategy / `Func<>`).

```csharp
public sealed class PriceCalculator(Func<decimal, decimal> tax)
{
    public decimal Total(decimal amount) => amount + tax(amount);
}

// Choose or swap at runtime, trivially mockable:
var calc = new PriceCalculator(a => a * 0.20m);
```

## 4. Inheritance explosion for independently varying steps

**Symptom:** Two or more steps vary independently, so you create a subclass for every
combination — `N x M` classes.

WRONG:

```csharp
public abstract class Exporter
{
    public string Export(string data) => Compress(Encode(data));
    protected abstract string Encode(string data);
    protected abstract string Compress(string data);
}

// WRONG: a class per (encoding x compression) combination.
public sealed class JsonGzipExporter   : Exporter { /* ... */ }
public sealed class JsonZipExporter    : Exporter { /* ... */ }
public sealed class XmlGzipExporter    : Exporter { /* ... */ }
public sealed class XmlZipExporter     : Exporter { /* ... */ }   // ...explodes
```

**Why it fails:** With single inheritance you cannot mix one encoder with any compressor without
a dedicated subclass for each pairing. The class count multiplies and adding a third axis
multiplies again.

FIX: compose the independent steps (inject each as a Strategy/delegate).

```csharp
public sealed class Exporter(
    Func<string, string> encode,
    Func<string, string> compress)
{
    public string Export(string data) => compress(encode(data));
}

// Mix any encoder with any compressor at runtime, no new types.
var exporter = new Exporter(Encoders.Json, Compressors.Gzip);
```

## 5. Turning a hook into a mandatory step

**Symptom:** A hook's default body throws, so "optional" really means "every subclass must
override it" — a primitive operation in disguise.

WRONG:

```csharp
public abstract class Workflow
{
    public void Run() { Step(); Validate(); }
    protected abstract void Step();

    // WRONG: a "hook" that forces every subclass to override it.
    protected virtual void Validate()
        => throw new NotImplementedException("Override Validate().");
}
```

**Why it fails:** A hook is meant to be safely ignorable with a sensible default. Throwing in the
default makes overriding mandatory, but the compiler will NOT enforce it (unlike `abstract`), so a
forgetful subclass compiles and then fails at runtime.

FIX: if the step is mandatory, make it `abstract`; if it is optional, give the hook a real,
no-op default.

```csharp
public abstract class Workflow
{
    public void Run() { Step(); Validate(); }
    protected abstract void Step();           // mandatory -> abstract (compiler-enforced)
    protected virtual void Validate() { }     // genuinely optional -> harmless default
}
```

## 6. Reaching for an abstract base when one delegate would do

**Symptom:** A whole abstract class + subclass exists only to override one trivial step — pure
inheritance ceremony where composition is simpler.

WRONG:

```csharp
public abstract class Greeter
{
    public string Greet(string name) => $"{Prefix()} {name}";
    protected abstract string Prefix();
}
public sealed class FormalGreeter : Greeter
{
    protected override string Prefix() => "Dear";
}
// Need one type per prefix...
```

**Why it fails:** A single-step abstract hierarchy adds types, files, and a virtual call for
something a delegate parameter expresses in one line. It is harder to test and cannot vary at
runtime.

FIX: pass the step as a `Func<>` (the idiomatic .NET form).

```csharp
public sealed class Greeter(Func<string> prefix)
{
    public string Greet(string name) => $"{prefix()} {name}";
}

var formal = new Greeter(() => "Dear");
var casual = new Greeter(() => "Hi");
```

Use abstract-class Template Method when MULTIPLE coordinated steps and shared protected state
justify the hierarchy; otherwise prefer composition.

## Sources

- DotNetTutorials, Template Method Design Pattern in C#:
  https://dotnettutorials.net/lesson/template-method-design-pattern/
- Microsoft Learn, `System.IO.Stream.CopyTo`:
  https://learn.microsoft.com/dotnet/api/system.io.stream.copyto
- Microsoft Learn, `Microsoft.Extensions.Hosting.BackgroundService`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.hosting.backgroundservice

Verified 2026-06-20.
