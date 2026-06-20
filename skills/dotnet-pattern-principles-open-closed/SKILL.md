---
name: dotnet-pattern-principles-open-closed
description: >
  Use when adding a new "kind" of thing keeps forcing you to edit the same tested
  class — a growing switch/if-else on a type discriminator, e.g. "every time we add
  a shape I have to edit AreaCalculator" or "adding a customer tier means touching
  the discount method again". You want new behavior to plug in by ADDING code, not
  by re-opening and re-testing existing code.
  Prevents two opposite mistakes: leaving the type-switch in place (closed to nothing),
  and over-abstracting speculatively for change axes that never arrive (YAGNI).
  Covers the Open/Closed Principle definition (Meyer/Martin), the type-discriminator
  smell, the WRONG-then-RIGHT refactor to polymorphism / Strategy / an abstraction,
  the C# mechanisms (abstract base, interface, generics, DI extension), choosing the
  axis of change to close against, and the patterns that serve OCP. Targets C# 13 / .NET 10.
  Keywords: open closed principle, OCP, open for extension closed for modification,
  SOLID O, growing switch statement, if-else on type, type discriminator smell,
  AreaCalculator switch on shape, discount calculator customer type, add behavior
  without editing class, polymorphism over switch, Strategy for extensibility,
  how do I add a new case without changing existing code, plugin behavior, extension points.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Open/Closed Principle (OCP)

Software entities (classes, modules, functions) should be OPEN for extension but CLOSED for modification: you can add new behavior without editing existing, tested source.

## Quick Reference

| Concept                | Meaning                                                                 | Idiomatic C# realization                                              |
| ---------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Open for extension     | New behavior can be added                                               | Add a new class implementing an abstraction; register it             |
| Closed for modification| Existing, working code is not re-edited to add that behavior            | The consumer depends on an `interface`/`abstract` type, never a flag |
| The abstraction seam   | The stable contract new variants plug into                             | `interface IShape`, `abstract class`, `Func<>`, generic constraint   |
| The axis of change     | The ONE dimension you expect to vary and therefore close against        | "new shapes", "new discount rules", "new export formats"             |

| Apply OCP when...                                                | Do NOT force OCP when...                                          |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| A `switch`/`if-else` on a type/kind grows with each new variant  | There is exactly one case and no credible second one (YAGNI)     |
| New variants arrive often and must not destabilize old ones      | The "variants" share nearly all logic and differ in one constant |
| You can name the axis of change ("more shapes will come")        | You cannot name a real axis of change — you are guessing         |
| Variants are independent and selectable                          | The branches need to call each other / share mutable state       |

## Decision Tree

```
Should I apply OCP (refactor the switch away) here?
├─ Do I edit the SAME class every time a new "kind" appears?
│   ├─ No  -> the class is already stable; leave it. Don't pre-abstract.
│   └─ Yes -> continue
├─ Can I name the axis of change? ("new shapes", "new tax regions")
│   ├─ No  -> you are speculating. STOP (YAGNI). Add the abstraction when the 2nd case lands.
│   └─ Yes -> continue
├─ Do the variants differ in the WHOLE algorithm, or just one step?
│   ├─ Whole algorithm, client-selected -> Strategy / polymorphic interface.
│   ├─ One step inside a fixed skeleton  -> Template Method (override the hook).
│   └─ Wrap/augment an existing object   -> Decorator (extend without editing).
└─ Where does the new variant get wired in?
    └─ DI registration / a key->type map, so the consumer never changes.
```

```
"Closed against WHAT?" — you cannot close against every axis at once
├─ Pick the axis that actually churns (the one your git history keeps touching).
├─ Close against THAT axis with one abstraction.
└─ Accept that OTHER axes stay open; abstracting all of them = speculative generality.
```

## Structure

OCP is a property, not a class layout, but it is achieved with a recurring shape:

- **Abstraction (the seam)** -> an `interface` or `abstract class` that names the operation that varies (e.g. `IShape.Area()`). This is the part that is CLOSED.
- **Concrete variants** -> a `sealed class` per kind, each implementing the abstraction. New behavior = a NEW class here. This is the part that is OPEN.
- **Consumer / policy** -> code that depends only on the abstraction and calls it polymorphically (e.g. `AreaCalculator` summing `shape.Area()`). It never branches on a type tag and never changes when a variant is added.
- **Composition root** -> where a new variant is registered (DI container, a `Dictionary<TKey, T>`, or a passed list), so even wiring avoids editing the consumer.

## Patterns

### 1. The smell: a type-discriminator switch (WRONG)

Every new shape forces an edit to `AreaCalculator.TotalArea` — it is closed to nothing.

```csharp
public enum ShapeKind { Rectangle, Circle }

public sealed class Shape
{
    public ShapeKind Kind { get; init; }
    public double Width { get; init; }
    public double Height { get; init; }
    public double Radius { get; init; }
}

public sealed class AreaCalculator
{
    public double TotalArea(IEnumerable<Shape> shapes)
    {
        double total = 0;
        foreach (var s in shapes)
        {
            total += s.Kind switch        // <-- edited for EVERY new shape
            {
                ShapeKind.Rectangle => s.Width * s.Height,
                ShapeKind.Circle    => Math.PI * s.Radius * s.Radius,
                _ => throw new ArgumentOutOfRangeException(nameof(shapes))
            };
        }
        return total;
    }
}
```

Adding a triangle reopens `TotalArea`, re-tests the whole method, and risks breaking circle math. That violates OCP.

### 2. The fix: push the varying operation behind an abstraction (RIGHT)

Make the operation polymorphic. The calculator is now CLOSED; shapes are OPEN.

```csharp
public interface IShape
{
    double Area();
}

public sealed record Rectangle(double Width, double Height) : IShape
{
    public double Area() => Width * Height;
}

public sealed record Circle(double Radius) : IShape
{
    public double Area() => Math.PI * Radius * Radius;
}

// CLOSED: this never changes when a new shape is added.
public sealed class AreaCalculator
{
    public double TotalArea(IEnumerable<IShape> shapes)
    {
        double total = 0;
        foreach (var shape in shapes)
            total += shape.Area();        // polymorphism, no type switch
        return total;
    }
}

// OPEN: add a new shape by adding a NEW class. TotalArea is untouched.
public sealed record Triangle(double Base, double Height) : IShape
{
    public double Area() => 0.5 * Base * Height;
}
```

### 3. OCP via Strategy injection (vary the whole algorithm)

When the variation is "which algorithm", inject the abstraction instead of branching. Adding a new discount = a new class + one registration.

```csharp
public interface IDiscountPolicy
{
    decimal Apply(decimal subtotal);
}

public sealed class NoDiscount : IDiscountPolicy
{
    public decimal Apply(decimal subtotal) => subtotal;
}

public sealed class PercentageDiscount(decimal percent) : IDiscountPolicy
{
    public decimal Apply(decimal subtotal) => subtotal - subtotal * (percent / 100m);
}

// CLOSED to modification: Checkout depends on the abstraction, not on customer-type flags.
public sealed class Checkout(IDiscountPolicy policy)
{
    public decimal Total(decimal subtotal) => policy.Apply(subtotal);
}
```

### 4. OCP via DI registration (extend by configuration, not code edits)

A key->variant map closes the consumer against new kinds. Adding "platinum" registers an entry; the resolver never changes.

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddKeyedSingleton<IDiscountPolicy, NoDiscount>("regular");
services.AddKeyedSingleton<IDiscountPolicy>("gold", (_, _) => new PercentageDiscount(10m));
using var provider = services.BuildServiceProvider();

string tier = "gold";                                   // from config/request
var policy = provider.GetRequiredKeyedService<IDiscountPolicy>(tier);
decimal total = policy.Apply(100m);                      // 90.00
```

### 5. OCP via generics (close against the element type)

A generic type/method is open to any `T` without being modified for each one. The constraint is the seam.

```csharp
public sealed class Repository<T> where T : notnull
{
    private readonly List<T> _items = [];
    public void Add(T item) => _items.Add(item);
    public IReadOnlyList<T> All() => _items;
}
// Reused for Repository<Order>, Repository<Customer>, ... with no edits to Repository<T>.
```

### 6. The nuance: do NOT close against axes you do not have

OCP is not "wrap everything in an interface". You cannot make everything closed simultaneously. Close against the axis that actually changes; leave the rest concrete until a real second case arrives.

```csharp
// OVER-ENGINEERED: an interface + factory for a value that has exactly one form
// and no foreseeable second one. This is speculative generality (YAGNI), not OCP.
public interface IPiProvider { double Pi { get; } }       // there is only one Pi
// PREFER:  const double Pi = Math.PI;
```

RULE: introduce the abstraction when the SECOND variant appears (or is concretely planned), not before. The first type-switch is data; the second is a pattern.

## .NET in the wild

- **`ILoggerProvider` / `ILogger`** — add a new logging sink (`AddConsole`, `AddSerilog`, a custom provider) without modifying the logging core; the logging pipeline is closed, providers are open.
- **ASP.NET Core middleware** — `app.Use(...)` / `UseMiddleware<T>` extends the request pipeline by ADDING components; the framework's pipeline is never edited to add behavior.
- **`System.Text.Json` `JsonConverter<T>`** — register a custom converter to serialize a new type; `JsonSerializer` itself is closed to modification, open to new converters.
- **`IComparer<T>` / `Comparison<T>`** — `List<T>.Sort` is closed; you extend sort behavior by supplying a new comparer, never by editing `Sort`.
- **`IModelBinder` / `IActionFilter` / `IAuthorizationHandler`** — MVC extension points: add a class, register it, and the framework picks it up — closed core, open extensions.
- **`IServiceCollection` extension methods** (`AddXxx`) — the DI container is extended via new registrations, never by editing the container.

## Anti-patterns (summary)

- NEVER keep a `switch`/`if-else` on a type tag that you edit for every new kind — push the operation behind an abstraction and add a class instead.
- NEVER add a new `enum` member plus a new `case` in N scattered switches — that is the same modification multiplied; one missed switch is a latent bug.
- NEVER abstract against an axis of change you cannot name — speculative `IFooFactory<IBar>` layering is YAGNI, not OCP.
- NEVER "close" by editing the consumer to call the new variant directly — that re-opens the closed class; wire variants via DI/a map.
- NEVER use OCP polymorphism when the variants differ in one inner step of a shared skeleton — that is Template Method, and full Strategy adds noise.
- NEVER let the abstraction leak the concrete kind back (a `Kind` property the consumer switches on) — that re-creates the smell behind an interface.
- NEVER conflate OCP with "never touch this file" — bug fixes and refactors still edit it; OCP is about not editing it to add *new behavior variants*.

## Cross-references

- `dotnet-pattern-behavioral-strategy` — the primary mechanism for OCP: swap the whole algorithm via an injected abstraction.
- `dotnet-pattern-structural-decorator` — extend an object's behavior by wrapping it, without modifying the object's class.
- `dotnet-pattern-principles-solid-overview` — how OCP ties into SRP, LSP, ISP, and DIP.
- `dotnet-pattern-core-overview` — pattern catalog and selection guidance.

## Sources

- https://dotnettutorials.net/lesson/open-closed-principle/
- https://dotnettutorials.net/lesson/solid-design-principles/
- https://learn.microsoft.com/en-us/dotnet/core/extensions/logging-providers
- https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/
- https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/converters-how-to
- https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#keyed-services

Verified 2026-06-20.
