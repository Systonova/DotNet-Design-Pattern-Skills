# Open/Closed Principle: Anti-Patterns and Fixes

Each entry: the symptom, the WRONG code, why it fails specifically in C#/.NET, and the FIX.

---

## 1. The type-discriminator switch that grows forever

**Symptom:** a `switch`/`if-else` on a `Kind`/type tag that you re-open and re-test every
time a new kind appears. The class is closed to nothing.

**WRONG:**

```csharp
public sealed class ShippingCalculator
{
    public decimal Cost(string carrier, decimal weightKg) => carrier switch
    {
        "standard" => 5m + weightKg,
        "express"  => 12m + weightKg * 2.5m,
        _ => throw new ArgumentOutOfRangeException(nameof(carrier))
    };
}
```

**Why it fails in .NET:** adding "overnight" reopens `Cost`, forces a full re-test of the
method, and risks breaking the existing branches. The class violates OCP and cannot be
extended by anyone who does not own its source.

**FIX:** push the operation behind an abstraction; add a class per carrier.

```csharp
public interface IShippingCost { decimal Cost(decimal weightKg); }

public sealed class StandardShipping : IShippingCost { public decimal Cost(decimal w) => 5m + w; }
public sealed class ExpressShipping  : IShippingCost { public decimal Cost(decimal w) => 12m + w * 2.5m; }

public sealed class ShippingCalculator(IShippingCost carrier)   // CLOSED
{
    public decimal Cost(decimal weightKg) => carrier.Cost(weightKg);
}
// "overnight" = a new class + one registration. ShippingCalculator never changes.
```

---

## 2. The enum + scattered switches (same modification, multiplied)

**Symptom:** an `enum` whose every new member requires a new `case` in several different
switches across the codebase. One forgotten switch becomes a runtime bug.

**WRONG:**

```csharp
public enum PaymentKind { Card, Paypal }

public static string Label(PaymentKind k) => k switch { PaymentKind.Card => "Card", PaymentKind.Paypal => "PayPal", _ => "?" };
public static decimal Fee(PaymentKind k)  => k switch { PaymentKind.Card => 0.02m, PaymentKind.Paypal => 0.03m, _ => 0m };
// Adding PaymentKind.ApplePay means hunting down EVERY switch on PaymentKind.
```

**Why it fails in .NET:** the behavior for a kind is spread across N locations. The compiler
does not force you to update every `switch` (the `_` default silently swallows the new
member), so additions are error-prone — the opposite of "closed".

**FIX:** make each kind a polymorphic type that owns its own data and behavior.

```csharp
public interface IPaymentMethod
{
    string Label { get; }
    decimal Fee { get; }
}

public sealed class CardPayment   : IPaymentMethod { public string Label => "Card";   public decimal Fee => 0.02m; }
public sealed class PaypalPayment : IPaymentMethod { public string Label => "PayPal"; public decimal Fee => 0.03m; }
// ApplePay = one new class implementing the interface. Nothing else changes.
```

---

## 3. Speculative abstraction for an axis that does not exist (YAGNI)

**Symptom:** an interface + factory wrapping a value that has exactly one form and no
credible second one, "in case we need it later". This is over-engineering disguised as OCP.

**WRONG:**

```csharp
public interface ICurrencyProvider { string Currency { get; } }
public sealed class UsdProvider : ICurrencyProvider { public string Currency => "USD"; }
public interface ICurrencyProviderFactory { ICurrencyProvider Create(); }
public sealed class CurrencyProviderFactory : ICurrencyProviderFactory
{
    public ICurrencyProvider Create() => new UsdProvider();   // there is only ever one
}
```

**Why it fails in .NET:** OCP closes against an axis of change you can NAME. There is no
second currency planned, so this is pure indirection — more types, more files, no benefit.
Speculative generality makes the code harder to read and is not OCP.

**FIX:** use the concrete value; introduce the abstraction when the SECOND case actually
arrives.

```csharp
public const string Currency = "USD";
// When a real second currency is needed, refactor to an abstraction THEN.
```

RULE: the first type-switch is data; the second is a pattern. Abstract on the second.

---

## 4. The leaky abstraction: a `Kind` property the consumer switches on

**Symptom:** you introduced an interface but the consumer still casts or reads a `Kind`
tag and branches — the smell is now hidden behind the abstraction.

**WRONG:**

```csharp
public interface IShape { ShapeKind Kind { get; } double Width { get; } double Radius { get; } }

public double Area(IShape s) => s.Kind switch        // still a type switch!
{
    ShapeKind.Rectangle => s.Width * s.Width,
    ShapeKind.Circle    => Math.PI * s.Radius * s.Radius,
    _ => throw new ArgumentOutOfRangeException(nameof(s))
};
```

**Why it fails in .NET:** the consumer is NOT closed — adding a shape still edits `Area`.
Exposing a `Kind` discriminator and a union of all variants' fields defeats polymorphism;
you have an interface in name only.

**FIX:** put the operation ON the abstraction so the consumer never branches.

```csharp
public interface IShape { double Area(); }
public sealed record Rectangle(double Side) : IShape { public double Area() => Side * Side; }
public sealed record Circle(double Radius) : IShape { public double Area() => Math.PI * Radius * Radius; }

public double Area(IShape s) => s.Area();             // truly closed
```

---

## 5. "Closing" by editing the consumer to call the new variant directly

**Symptom:** a new variant exists, but it is wired in by editing the consumer to reference
the concrete type — re-opening the class you meant to close.

**WRONG:**

```csharp
public sealed class ReportService(StandardExporter standard, PdfExporter pdf)  // grows per format
{
    public string Export(string format, Data d) =>
        format == "pdf" ? pdf.Export(d) : standard.Export(d);   // edited for every new format
}
```

**Why it fails in .NET:** each new format adds a constructor parameter and a branch — the
service is modified for extension, the exact thing OCP forbids. Concrete dependencies leak
into the closed class.

**FIX:** depend on the abstraction and resolve the variant from a map / DI, not from edits.

```csharp
public sealed class ReportService(IReadOnlyDictionary<string, IExporter> exporters)
{
    public string Export(string format, Data d) =>
        exporters.TryGetValue(format, out var e)
            ? e.Export(d)
            : throw new ArgumentOutOfRangeException(nameof(format));
}
// New format = register one IExporter. ReportService is untouched.
```

---

## 6. Using full Strategy where only one step varies (should be Template Method)

**Symptom:** every variant re-implements the same surrounding steps and differs in one
inner step, so the shared skeleton is copy-pasted across implementations.

**WRONG:**

```csharp
public interface IImportStrategy { void Import(string path); }

public sealed class CsvImport : IImportStrategy
{
    public void Import(string path)
    {
        Validate(path);                    // duplicated in every variant
        var rows = ParseCsv(path);         // the only real difference
        Save(rows);                        // duplicated in every variant
    }
    private void Validate(string p) { /* shared */ }
    private void Save(object[] r)   { /* shared */ }
    private object[] ParseCsv(string p) => [];
}
// JsonImport repeats Validate/Save verbatim, differing only in the parse step.
```

**Why it fails in .NET:** OCP via Strategy varies the WHOLE algorithm, so identical steps
are duplicated and must be fixed in N places — fragile, and not really closed (a skeleton
change reopens every variant).

**FIX:** Template Method — a base class fixes the skeleton; subclasses override one hook.
See `dotnet-pattern-behavioral-template-method`.

```csharp
public abstract class Importer
{
    public void Import(string path)        // skeleton, defined once
    {
        Validate(path);
        var rows = Parse(path);            // the varying step
        Save(rows);
    }
    protected abstract object[] Parse(string path);
    private void Validate(string p) { /* shared */ }
    private void Save(object[] r)   { /* shared */ }
}
public sealed class CsvImporter  : Importer { protected override object[] Parse(string p) => []; }
public sealed class JsonImporter : Importer { protected override object[] Parse(string p) => []; }
```

---

## 7. Treating OCP as "never touch this file" (paralysis)

**Symptom:** refusing to fix a bug or refactor a closed class because "OCP says closed for
modification", leading to workarounds that pile up around it.

**WRONG (mindset):**

```csharp
// "AreaCalculator is closed, so I'll patch the bug in a wrapper instead of fixing it."
public sealed class AreaCalculatorBugfixWrapper(AreaCalculator inner)
{
    public double TotalArea(IEnumerable<IShape> shapes) =>
        Math.Round(inner.TotalArea(shapes), 10);   // hides a precision bug instead of fixing it
}
```

**Why it fails in .NET:** OCP means closed to *new behavior variants*, NOT immune to bug
fixes or refactoring. Refusing legitimate edits creates wrapper sprawl and leaves defects in
place.

**FIX:** fix bugs and refactor freely in the closed class; OCP only constrains how you add
NEW variants of behavior. Edit `AreaCalculator` to correct the precision; keep adding shapes
via new `IShape` types.

---

## Sources

- https://dotnettutorials.net/lesson/open-closed-principle/
- https://dotnettutorials.net/lesson/solid-design-principles/
- https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/converters-how-to
- https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#keyed-services
- https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism

Verified 2026-06-20.
