---
name: dotnet-pattern-behavioral-template-method
description: >
  Use when several classes share the same overall algorithm but differ in a few
  steps, e.g. "I have nearly-identical methods that only vary in the middle" or
  "I want to fix the order of steps in a base class and let subclasses fill in the
  blanks" or "how do I remove duplicated boilerplate from parse/validate/save flows".
  Prevents the copy-pasted-algorithm smell and prevents confusing Template Method
  (inheritance, fixed at compile time) with Strategy (composition, swapped at runtime).
  Covers the Template Method pattern (template method + primitive operations + hooks),
  AbstractClass/ConcreteClass participants, the Hollywood Principle and inversion of
  control, Template Method vs Strategy, and the idiomatic .NET choice of injecting a
  Func<>/delegate or a Strategy instead of subclassing. Targets C# 13 / .NET 10.
  Keywords: template method pattern, skeleton of an algorithm, fixed algorithm steps,
  hook method, primitive operation, abstract base method, Hollywood principle, don't
  call us we'll call you, inversion of control, override a step, base class workflow,
  remove duplicated algorithm, parse validate save pipeline, Stream.CopyTo, HostedService
  ExecuteAsync, when to use Template Method vs Strategy, replace inheritance with a delegate.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Template Method Design Pattern

Define the skeleton of an algorithm in an operation, deferring some steps to
subclasses. Template Method lets subclasses redefine certain steps of an algorithm
without changing the algorithm's structure.

## Quick Reference

| GoF role            | C# construct                                                          |
| ------------------- | -------------------------------------------------------------------- |
| AbstractClass       | `abstract class DataProcessor` — holds the template method           |
| Template method      | `public void Process()` — non-virtual/`sealed`, fixes the step order |
| Primitive operation | `protected abstract void ReadData();` — subclass MUST supply         |
| Hook method         | `protected virtual bool ShouldValidate() => true;` — optional override |
| ConcreteClass       | `sealed class CsvProcessor : DataProcessor` — fills in the steps     |

| Use when                                                          | Avoid when                                              |
| ----------------------------------------------------------------- | ------------------------------------------------------- |
| Several classes share one algorithm but vary a few steps          | The varying part must change at runtime (use Strategy)  |
| You want to fix the step ORDER and forbid subclasses reordering   | There is only one implementation — no abstraction needed |
| You want to factor common boilerplate into one place              | You need many independent varying axes (combinatorial)  |
| The variation is known at compile time, one variant per subclass  | You favor composition over inheritance for testability  |

## Decision Tree

```
Should I use Template Method here?
|
+-- Do multiple types run the SAME ordered steps with a few differences?
|     NO  -> one behavior -> just write the method; no pattern.
|     YES -> continue
|
+-- Must the OVERALL order/structure stay fixed (subclasses fill blanks only)?
|     NO  -> steps vary independently -> compose with Strategy/delegates instead.
|     YES -> continue
|
+-- Is the varying step chosen at COMPILE time (one variant per concrete type)?
      NO  -> must swap at runtime / per call -> use Strategy (inject the step).
      YES -> use Template Method: a sealed template calling abstract/virtual steps.
```

```
Template Method vs Strategy? (both vary part of an algorithm)
|
+-- Does the variation bind at COMPILE time, one variant per subclass?
|     YES -> Template Method (inheritance; subclass overrides the step).
|
+-- Must the variation be CHOSEN/SWAPPED at runtime or injected for testing?
      YES -> Strategy (composition; pass a Func<>/interface the host calls).
```

## Structure

- **AbstractClass** -> an `abstract class` that defines the **template method** plus the
  abstract **primitive operations** and optional **hook** methods.
- **Template method** -> a concrete method (ideally `sealed` or simply non-`virtual`) that
  implements the algorithm by calling primitive operations and hooks in a fixed order. It is
  the only public entry point; it MUST NOT be overridden, or subclasses could break the order.
- **Primitive operation** -> a `protected abstract` method each ConcreteClass MUST implement;
  these are the mandatory "holes" in the algorithm.
- **Hook method** -> a `protected virtual` method with a default (often empty or returning a
  default) body that a ConcreteClass MAY override to influence the algorithm at defined points.
- **ConcreteClass** -> a `sealed class` that implements the primitive operations (and
  optionally overrides hooks) but never the template method.

## Patterns

### 1. Classic GoF Template Method (abstract base + sealed template)

The base class owns the algorithm. `Build()` is the template method and is `sealed`-by-design
(non-`virtual`, so it cannot be overridden); it calls `protected abstract` primitive operations
that each subclass fills in.

```csharp
// AbstractClass: owns the skeleton.
public abstract class HouseBuilder
{
    // Template method: fixes the step ORDER. Non-virtual -> subclasses cannot reorder.
    public void Build()
    {
        LayFoundation();
        BuildWalls();
        BuildRoof();
        Console.WriteLine("House complete.");
    }

    // Primitive operations: subclasses MUST supply these.
    protected abstract void LayFoundation();
    protected abstract void BuildWalls();
    protected abstract void BuildRoof();
}

// ConcreteClass: fills in the holes; never touches Build().
public sealed class WoodenHouseBuilder : HouseBuilder
{
    protected override void LayFoundation() => Console.WriteLine("Concrete slab foundation.");
    protected override void BuildWalls()    => Console.WriteLine("Wooden frame walls.");
    protected override void BuildRoof()     => Console.WriteLine("Shingle roof.");
}
```

```csharp
HouseBuilder builder = new WoodenHouseBuilder();
builder.Build();
// Concrete slab foundation.
// Wooden frame walls.
// Shingle roof.
// House complete.
```

### 2. Hook methods (optional steps the subclass MAY override)

A hook is a `virtual` method with a default body. The template calls it at a defined point;
overriding it is optional. Use a boolean hook to make a step conditional, and a `void` hook
for an optional extension point.

```csharp
public abstract class ReportGenerator
{
    // Template method.
    public void Generate()
    {
        FetchData();
        if (ShouldSortData())     // boolean hook gates a step
            SortData();
        RenderReport();
        OnReportGenerated();      // void hook: optional extension, empty by default
    }

    protected abstract void FetchData();
    protected abstract void RenderReport();

    // Hooks: defaults provided; ConcreteClass overrides only when needed.
    protected virtual bool ShouldSortData() => true;
    protected virtual void SortData() => Console.WriteLine("Sorting data.");
    protected virtual void OnReportGenerated() { }
}

public sealed class RawDumpReport : ReportGenerator
{
    protected override void FetchData()    => Console.WriteLine("Fetching rows.");
    protected override void RenderReport() => Console.WriteLine("Writing raw dump.");
    protected override bool ShouldSortData() => false;   // opt out of the optional step
}
```

```csharp
new RawDumpReport().Generate();
// Fetching rows.
// Writing raw dump.
```

### 3. The Hollywood Principle ("don't call us, we'll call you")

Template Method inverts control: the subclass does NOT drive the flow and call shared helpers.
Instead the base class drives the flow and calls *down* into the subclass's overridden steps.
The subclass plugs in behavior; the framework decides *when* it runs — the essence of inversion
of control and the basis of every framework "override this method" extension point.

```csharp
public abstract class GameLoop
{
    // The base class is in charge of the loop; it CALLS YOU at the right moments.
    public void Run()
    {
        Initialize();
        for (var frame = 1; frame <= 2; frame++)
        {
            Update(frame);    // we'll call you...
            Render(frame);    // ...and you, in this order
        }
    }

    protected abstract void Initialize();
    protected abstract void Update(int frame);
    protected abstract void Render(int frame);
}

public sealed class PongGame : GameLoop
{
    protected override void Initialize()    => Console.WriteLine("Pong ready.");
    protected override void Update(int f)   => Console.WriteLine($"Update {f}.");
    protected override void Render(int f)   => Console.WriteLine($"Render {f}.");
}
```

A subclass never calls `Initialize`/`Update`/`Render` itself — `Run()` does. That is "don't
call us, we'll call you": you supply the steps, the template decides the order and timing.

### 4. Template Method vs Strategy (inheritance vs composition)

Both vary part of an algorithm. Template Method binds the variation by **inheritance at
compile time** (one variant per subclass, fixed for that type's lifetime). Strategy binds it by
**composition at runtime** (the varying step is an object/delegate you can swap per instance).

```csharp
// Template Method: the variation is BAKED INTO the subclass.
public abstract class Exporter
{
    public string Export(IReadOnlyList<string> rows)
    {
        var body = FormatBody(rows);          // varying step, chosen by subtype
        return $"BEGIN\n{body}\nEND";         // fixed skeleton
    }
    protected abstract string FormatBody(IReadOnlyList<string> rows);
}

public sealed class CsvExporter : Exporter
{
    protected override string FormatBody(IReadOnlyList<string> rows) => string.Join(",", rows);
}

// Strategy: the SAME skeleton, but the varying step is injected and swappable at runtime.
public sealed class StrategyExporter(Func<IReadOnlyList<string>, string> formatBody)
{
    public string Export(IReadOnlyList<string> rows) => $"BEGIN\n{formatBody(rows)}\nEND";
}
```

```csharp
string a = new CsvExporter().Export(["x", "y"]);
string b = new StrategyExporter(r => string.Join("|", r)).Export(["x", "y"]); // swap at runtime
// a -> "BEGIN\nx,y\nEND"      b -> "BEGIN\nx|y\nEND"
```

Choose Template Method when the variants are a small, closed set known at compile time and the
shared structure is the point. Choose Strategy when the step must change at runtime, be injected
for testing, or combine independently with other varying steps.

### 5. Idiomatic .NET: inject a `Func<>`/delegate instead of subclassing

In modern C#, a one-method abstract base is often better expressed as a host that takes a
delegate. You skip the inheritance hierarchy, gain runtime flexibility, and make the step
trivially mockable. PREFER this when the only thing a subclass would override is a single step.

```csharp
public static class Pipeline
{
    // The "template" is a plain method; the varying step is a delegate parameter.
    public static T Run<T>(
        Func<string> read,
        Func<string, T> transform,
        Action<T> write)
    {
        var raw = read();              // fixed step
        var result = transform(raw);   // varying step (injected)
        write(result);                 // fixed step
        return result;
    }
}
```

```csharp
int length = Pipeline.Run(
    read: () => "hello world",
    transform: s => s.Length,
    write: n => Console.WriteLine($"Length = {n}"));
// Length = 11
```

Use abstract-class Template Method when there are MULTIPLE coordinated steps and shared
protected state; use the delegate form when one or two independent steps vary and you want
composition over inheritance.

### 6. Idiomatic .NET: an async template with virtual steps

`BackgroundService` is the BCL's async Template Method: the base owns `StartAsync`/`StopAsync`
and calls your abstract `ExecuteAsync`. You can model your own this way — a `sealed` async
template calling virtual/abstract async steps.

```csharp
public abstract class JobBase
{
    // Async template method; non-virtual so the order is guaranteed.
    public async Task RunAsync(CancellationToken ct)
    {
        await OnStartingAsync(ct);
        await ExecuteAsync(ct);          // primitive operation
        Console.WriteLine("Job done.");
    }

    protected abstract Task ExecuteAsync(CancellationToken ct);
    protected virtual Task OnStartingAsync(CancellationToken ct) => Task.CompletedTask; // hook
}

public sealed class EmailJob : JobBase
{
    protected override Task ExecuteAsync(CancellationToken ct)
    {
        Console.WriteLine("Sending emails.");
        return Task.CompletedTask;
    }
}
```

## .NET in the wild

- **`Stream.CopyTo`/`CopyToAsync`**: the base `Stream` implements the copy loop (the template)
  and calls the abstract `Read`/`Write` primitive operations that each concrete stream supplies.
- **`Microsoft.Extensions.Hosting.BackgroundService`**: `StartAsync` runs the template and calls
  your `protected abstract Task ExecuteAsync(CancellationToken)` — the canonical async hook.
- **ASP.NET Core `ControllerBase` and filter pipeline**: the framework drives request handling
  and calls down into your action/filter override points (`OnActionExecuting`, etc.) — Hollywood
  Principle in action.
- **`System.Net.Http.HttpMessageHandler.SendAsync`**: the abstract send method is the primitive
  operation handlers override; `DelegatingHandler` supplies a base that calls down into it.
- **`Comparer<T>` / `IComparer<T>`**: `Comparer<T>.Default` and base sort routines call your
  `Compare` step; the surrounding sort/search algorithm is fixed.
- **Custom xUnit/NUnit base test fixtures**: a base fixture owns setup/teardown ordering and calls
  protected virtual `Arrange`/`Act` steps the derived test class fills in.

## Anti-patterns (summary)

- NEVER make the template method `virtual` or let subclasses override it — that lets a subclass
  reorder or skip steps and defeats the whole pattern. Keep it non-`virtual`/`sealed`.
- NEVER expose primitive operations as `public` — they are `protected` implementation details
  called only by the template, not part of the object's outward API.
- NEVER use Template Method when the variation must change at runtime or be injected for tests —
  that is Strategy; inheritance locks the variant to the type.
- NEVER build a deep inheritance tree to mix independent varying steps — combinations explode;
  compose delegates/Strategies instead.
- NEVER call `base` step methods OUT of the template's intended order from a subclass — the order
  is the base class's responsibility, not the subclass's.
- NEVER turn a hook into a mandatory step by throwing in its default body — make mandatory steps
  `abstract` primitive operations and keep hooks genuinely optional.
- NEVER reach for an abstract base when a single `Func<>` parameter would do — prefer composition
  for one-step variation.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-behavioral-strategy` — the composition counterpart: inject the varying step at
  runtime instead of overriding it in a subclass.
- `dotnet-pattern-behavioral-command` — encapsulates a single step as an object; a template's
  primitive operation can be modeled as a Command.
- `dotnet-pattern-core-overview` — the catalog and how the behavioral patterns relate.

## Sources

- DotNetTutorials, Template Method Design Pattern in C#:
  https://dotnettutorials.net/lesson/template-method-design-pattern/
- Microsoft Learn, `System.IO.Stream.CopyTo`:
  https://learn.microsoft.com/dotnet/api/system.io.stream.copyto
- Microsoft Learn, `Microsoft.Extensions.Hosting.BackgroundService`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.hosting.backgroundservice
- Microsoft Learn, `System.Net.Http.HttpMessageHandler`:
  https://learn.microsoft.com/dotnet/api/system.net.http.httpmessagehandler

Verified 2026-06-20.
