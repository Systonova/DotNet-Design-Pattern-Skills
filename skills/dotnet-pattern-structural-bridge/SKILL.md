---
name: dotnet-pattern-structural-bridge
description: >
  Use when you have two dimensions that each vary independently and you feel a
  class explosion coming, e.g. "I have shapes (circle, square) and renderers
  (raster, vector) and don't want a CircleRaster, CircleVector, SquareRaster,
  SquareVector class for every combination" or "I want to swap the backend
  (OpenGL/Direct2D, Windows/Linux, SMS/email) without touching the high-level
  type" or "my abstraction and its implementation are welded together and I
  can't extend either side alone".
  Prevents confusing Bridge with Adapter (Bridge is designed in up front to let
  two hierarchies vary; Adapter is retrofitted to fit an existing incompatible
  interface) and with Strategy (Bridge splits a whole abstraction from a whole
  implementation hierarchy; Strategy swaps one algorithm).
  Covers the Abstraction / RefinedAbstraction / Implementor / ConcreteImplementor
  participants, the N*M -> N+M class-explosion fix, Bridge vs Adapter, Bridge vs
  Strategy, and the idiomatic .NET form where the Implementor is injected by
  constructor / DI. Targets C# 13 / .NET 10.
  Keywords: bridge pattern, decouple abstraction from implementation, handle-body,
  pimpl, two dimensions vary independently, class explosion, cartesian product,
  N times M classes, N plus M classes, shape renderer, device driver,
  swap backend, swap implementation at runtime, abstraction over implementor,
  how do I avoid a subclass for every combination, how do I separate what from how.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Bridge Design Pattern

Decouple an abstraction from its implementation so that the two can vary independently.

## Quick Reference

| GoF role | Responsibility | C# construct |
| --- | --- | --- |
| Abstraction | Defines the high-level interface; holds a reference to an Implementor | `abstract class Shape(IRenderer renderer)` |
| RefinedAbstraction | Extends the abstraction; adds variants on the "what" axis | `sealed class Circle : Shape`, `Square : Shape` |
| Implementor | Declares the low-level operation interface (the "how" axis) | `interface IRenderer` |
| ConcreteImplementor | One concrete backend implementing the Implementor | `RasterRenderer`, `VectorRenderer` |

Use when:

- Two (or more) dimensions each vary independently and you want to extend each alone.
- You want to avoid a subclass for every (abstraction x implementation) pair.
- An implementation must be selectable or swappable at runtime, including per request.
- You want to share one implementation object across several abstraction objects.

Avoid when:

- There is only ever one implementation (the indirection buys nothing; just inline it).
- The two hierarchies are not truly independent (changes always ripple across both).
- You are adapting an EXISTING incompatible type after the fact (that is Adapter).
- You only need to swap a single algorithm, not a whole hierarchy (that is Strategy).

## Decision Tree

```
Should I use Bridge here?
├─ Do I have TWO things that each change for different reasons (what vs how)?
│   ├─ No  → one axis only → plain inheritance or Strategy is enough.
│   └─ Yes → continue.
├─ Without Bridge would I get a subclass per combination (N*M classes)?
│   ├─ No  → the axes are not independent; do not force a Bridge.
│   └─ Yes → continue.
└─ Am I designing this seam UP FRONT (not retrofitting an existing API)?
    ├─ No  → I am making an incompatible type fit → use Adapter.
    └─ Yes → Bridge: Abstraction holds an Implementor, both vary freely.

Bridge vs Adapter?
├─ Goal is to let two designed-together hierarchies vary independently → Bridge.
└─ Goal is to make a pre-existing, otherwise-incompatible class usable → Adapter.
    (Adapter is glue added later; Bridge is structure planned from the start.)

Bridge vs Strategy?
├─ I am splitting a whole ABSTRACTION hierarchy from a whole IMPLEMENTATION
│   hierarchy; both sides grow → Bridge (structural).
└─ I am swapping ONE interchangeable algorithm inside one class → Strategy
    (behavioral). A Bridge often uses Strategy-shaped objects as its Implementor.
```

## Structure

- Abstraction → `abstract class Shape` holding `protected IRenderer Renderer`.
- RefinedAbstraction → `sealed class Circle : Shape`, `sealed class Square : Shape`.
- Implementor → `interface IRenderer` declaring primitive `DrawCircle`, `DrawLine`.
- ConcreteImplementor → `RasterRenderer`, `VectorRenderer` (the "how").
- Client → builds a RefinedAbstraction with a chosen ConcreteImplementor and calls
  only the Abstraction's high-level methods.

The Abstraction delegates the low-level work to the Implementor it holds. The two
sides connect through composition (the "bridge"), not inheritance, so each side is
extended on its own. Add a shape: one class. Add a renderer: one class.

## Patterns

### 1. Classic GoF Bridge (shape x renderer)

The Abstraction (`Shape`) holds an Implementor (`IRenderer`) by composition.

```csharp
// Implementor: the low-level "how" axis.
public interface IRenderer
{
    string RenderCircle(float radius);
    string RenderSquare(float side);
}

// ConcreteImplementors: independent backends.
public sealed class VectorRenderer : IRenderer
{
    public string RenderCircle(float radius) => $"Drawing a circle of radius {radius} with vectors";
    public string RenderSquare(float side) => $"Drawing a square of side {side} with vectors";
}

public sealed class RasterRenderer : IRenderer
{
    public string RenderCircle(float radius) => $"Drawing pixels for a circle of radius {radius}";
    public string RenderSquare(float side) => $"Drawing pixels for a square of side {side}";
}

// Abstraction: holds an Implementor; primary constructor wires the bridge.
public abstract class Shape(IRenderer renderer)
{
    protected IRenderer Renderer { get; } = renderer;
    public abstract string Draw();
}

// RefinedAbstractions: the "what" axis, ignorant of any concrete renderer.
public sealed class Circle(IRenderer renderer, float radius) : Shape(renderer)
{
    public override string Draw() => Renderer.RenderCircle(radius);
}

public sealed class Square(IRenderer renderer, float side) : Shape(renderer)
{
    public override string Draw() => Renderer.RenderSquare(side);
}
```

`new Circle(new VectorRenderer(), 5)` and `new Circle(new RasterRenderer(), 5)`
reuse the same `Circle`; only the injected Implementor differs.

### 2. The class-explosion fix (N*M -> N+M)

Without Bridge, every (shape, renderer) pair needs its own subclass:

```csharp
// ANTI-STRUCTURE: one class per combination -> N shapes x M renderers = N*M classes.
public sealed class VectorCircle { /* ... */ }
public sealed class RasterCircle { /* ... */ }
public sealed class VectorSquare { /* ... */ }
public sealed class RasterSquare { /* ... */ }
// Add one renderer (e.g. SvgRenderer) and you must add a class for EVERY shape.
```

With Bridge the two axes are independent: `N` shapes + `M` renderers = `N + M`
classes. Adding `SvgRenderer` is one class and instantly works with every shape;
adding `Triangle` is one class and instantly works with every renderer. The
Cartesian product collapses to a sum.

### 3. RefinedAbstraction adds high-level behavior

A RefinedAbstraction may extend the abstraction without touching any Implementor.

```csharp
// Extends the "what" axis only; renderers are untouched.
public sealed class RoundedSquare(IRenderer renderer, float side, float corner) : Shape(renderer)
{
    public override string Draw() =>
        $"{Renderer.RenderSquare(side)} (corner radius {corner})";
}
```

This is the strength of Bridge: new abstractions and new implementors evolve on
separate axes and never force a change on the other side.

### 4. Idiomatic .NET: inject the Implementor via constructor / DI

In .NET the Implementor is a constructor-injected dependency, registered in the
container. The Abstraction depends only on the `IRenderer` interface; the
composition root binds the ConcreteImplementor.

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();

// Choose the backend ("how") once at the composition root.
services.AddSingleton<IRenderer, VectorRenderer>();

// The abstraction takes the implementor by DI; factory provides per-call args.
services.AddSingleton<Func<float, Circle>>(sp =>
    radius => new Circle(sp.GetRequiredService<IRenderer>(), radius));

using ServiceProvider provider = services.BuildServiceProvider();
Func<float, Circle> circleFactory = provider.GetRequiredService<Func<float, Circle>>();
Console.WriteLine(circleFactory(5f).Draw());
// Swap VectorRenderer for RasterRenderer in ONE line; no Circle code changes.
```

ALWAYS depend on the `IRenderer` abstraction in the Abstraction, NEVER on a
concrete renderer, so the implementation axis stays swappable.

### 5. Implementor as a delegate (Bridge meets Strategy)

When the Implementor has a single operation, a `Func<>` can stand in for the
interface. This is where Bridge and Strategy visibly overlap: the Implementor is
a strategy-shaped object that the Abstraction composes.

```csharp
public abstract class Notification(Func<string, string> send)
{
    protected Func<string, string> Send { get; } = send;
    public abstract string Notify(string message);
}

public sealed class UrgentNotification(Func<string, string> send) : Notification(send)
{
    public override string Notify(string message) => Send($"URGENT: {message}");
}

// ConcreteImplementors are just functions: email vs SMS backends.
Func<string, string> email = m => $"Email body -> {m}";
Func<string, string> sms = m => $"SMS text -> {m}";
Console.WriteLine(new UrgentNotification(email).Notify("disk full"));
```

Prefer the interface form when the Implementor has several related operations
(true family of primitives); prefer the delegate form when it is one operation.

## .NET in the wild

- `ILogger` (the Abstraction the app codes against) over `ILoggerProvider`
  ConcreteImplementors (Console, Debug, EventLog, Serilog, file). The provider is
  the implementation axis; logging call sites are the abstraction axis, and they
  vary independently. The provider is registered/injected via DI.
- ADO.NET: `DbConnection` / `DbCommand` are the Abstraction; each provider
  (`SqlConnection`, `NpgsqlConnection`, SQLite) is a ConcreteImplementor. Code
  written against the `DbConnection` abstraction runs over any provider backend.
- Cross-platform device / rendering backends: a high-level drawing or device API
  (the abstraction) over per-platform native backends (Direct2D/Skia/OpenGL,
  Windows/Linux/macOS). MAUI's handler split (control abstraction over native
  platform handler) is the same shape.
- `System.Drawing` `Graphics`: drawing operations are issued against the abstract
  surface while the concrete GDI+/platform backend performs the pixels.

## Anti-patterns (summary)

- NEVER let the Abstraction reference a CONCRETE implementor; depend on the Implementor interface.
- NEVER create a subclass per (abstraction x implementation) pair; that is the explosion Bridge removes.
- NEVER use Bridge when there is only one implementation; the indirection is dead weight.
- NEVER confuse Bridge with Adapter; if you are wrapping an existing incompatible API, that is Adapter.
- NEVER put implementation details (pixels, SQL, sockets) in the Abstraction; they belong in the Implementor.
- NEVER let the Implementor call back into the Abstraction; the dependency points one way (Abstraction -> Implementor).
- NEVER widen the Implementor interface with abstraction-specific methods; keep it a small, stable set of primitives.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-structural-adapter` — the retrofit sibling; Adapter fits an existing type, Bridge is designed in.
- `dotnet-pattern-behavioral-strategy` — swaps one algorithm; a Bridge's Implementor is often strategy-shaped.
- `dotnet-pattern-creational-abstract-factory` — pairs well to create matched (abstraction, implementor) sets.
- `dotnet-pattern-core-overview` — pattern catalog and category map.

## Sources

- https://dotnettutorials.net/lesson/bridge-design-pattern/
- https://learn.microsoft.com/dotnet/core/extensions/logging
- https://learn.microsoft.com/dotnet/api/system.data.common.dbconnection
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
