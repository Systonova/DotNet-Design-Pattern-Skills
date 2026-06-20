# Bridge: Anti-patterns

Each entry: symptom, WRONG code, why it fails in C#/.NET, the FIX.

## 1. A subclass per combination (the class explosion Bridge removes)

Symptom: a concrete type for every (abstraction, implementation) pair, so the type
count is `N * M` and every new backend forces `N` new classes.

WRONG:

```csharp
public sealed class VectorCircle { public string Draw() => "vector circle"; }
public sealed class RasterCircle { public string Draw() => "raster circle"; }
public sealed class VectorSquare { public string Draw() => "vector square"; }
public sealed class RasterSquare { public string Draw() => "raster square"; }
// Add SvgRenderer => must add SvgCircle AND SvgSquare AND ... one per shape.
```

Why it fails: the two independent axes (shape, renderer) are fused into one
hierarchy, so they multiply. Each new renderer or shape touches the whole grid;
the codebase grows combinatorially and duplication is unavoidable.

FIX: split the axes with a Bridge — abstraction holds an implementor by composition.

```csharp
public interface IRenderer { string RenderCircle(float r); string RenderSquare(float s); }

public abstract class Shape(IRenderer renderer)
{
    protected IRenderer Renderer { get; } = renderer;
    public abstract string Draw();
}

public sealed class Circle(IRenderer renderer, float radius) : Shape(renderer)
{
    public override string Draw() => Renderer.RenderCircle(radius);
}
// N shapes + M renderers = N + M classes; new renderer is ONE class.
```

## 2. Abstraction depends on a concrete Implementor

Symptom: the Abstraction news up or names a concrete backend, so the
implementation axis can no longer be swapped or tested.

WRONG:

```csharp
public sealed class Circle(float radius)
{
    private readonly VectorRenderer _renderer = new();   // concrete dependency
    public string Draw() => _renderer.RenderCircle(radius);
}
```

Why it fails: `Circle` is welded to `VectorRenderer`. You cannot render the same
circle with a raster or SVG backend, and a unit test cannot inject a fake. The
bridge is broken because there is no seam.

FIX: depend on the `IRenderer` Implementor interface and inject it.

```csharp
public sealed class Circle(IRenderer renderer, float radius) : Shape(renderer)
{
    public override string Draw() => Renderer.RenderCircle(radius);
}
```

## 3. Using Bridge when there is only one implementation

Symptom: an `IRenderer` interface with exactly one implementation, added "for
flexibility" that never arrives.

WRONG:

```csharp
public interface IRenderer { string RenderCircle(float r); }   // only ever one impl
public sealed class TheOnlyRenderer : IRenderer
{
    public string RenderCircle(float r) => $"circle {r}";
}
public sealed class Circle(IRenderer renderer, float radius) : Shape(renderer) { /* ... */ }
```

Why it fails: with a single implementation the indirection adds types and reading
cost while buying nothing. Bridge pays off only when the implementation axis
genuinely varies. This is speculative generality (YAGNI).

FIX: inline the single implementation until a second one actually appears.

```csharp
public sealed class Circle(float radius)
{
    public string Draw() => $"circle {radius}";   // introduce the seam when M >= 2
}
```

## 4. Confusing Bridge with Adapter (retrofitting vs designing in)

Symptom: an existing, incompatible third-party class is wrapped to fit a target
interface, and the result is mislabelled (and mis-shaped) as a Bridge.

WRONG:

```csharp
// ThirdPartyGauge already exists with an incompatible API.
public sealed class ThirdPartyGauge { public double ReadKpa() => 101.3; }

// Calling this a "Bridge" and growing two hierarchies around a one-off wrapper.
public abstract class PressureBridge { /* needless abstraction hierarchy */ }
```

Why it fails: Bridge is designed UP FRONT so two hierarchies vary independently.
Making a pre-existing incompatible type usable is the Adapter pattern; forcing a
Bridge structure onto it adds hierarchies that have no second variant.

FIX: use an Adapter to conform the existing type to the target interface.

```csharp
public interface IPressureSensor { double ReadPascals(); }

public sealed class GaugeAdapter(ThirdPartyGauge gauge) : IPressureSensor
{
    public double ReadPascals() => gauge.ReadKpa() * 1000.0;
}
```

See `dotnet-pattern-structural-adapter`.

## 5. Confusing Bridge with Strategy (one algorithm vs two hierarchies)

Symptom: a single swappable algorithm is dressed up as a full Bridge with an
abstraction hierarchy that has only one member.

WRONG:

```csharp
// Only ONE "abstraction" exists; only the algorithm varies.
public abstract class SorterBridge(ISortAlgorithm algo)
{
    protected ISortAlgorithm Algo { get; } = algo;
}
public sealed class TheSorter(ISortAlgorithm algo) : SorterBridge(algo) { /* ... */ }
```

Why it fails: there is no second abstraction, so there is no second axis. A
single interchangeable algorithm inside one context is Strategy, not Bridge.
Building an abstraction hierarchy of one is ceremony.

FIX: use Strategy (inject the algorithm into the context directly).

```csharp
public sealed class Sorter(ISortAlgorithm algorithm)
{
    public IReadOnlyList<int> Sort(IReadOnlyList<int> data) => algorithm.Sort(data);
}
```

See `dotnet-pattern-behavioral-strategy`.

## 6. Implementation details leak into the Abstraction

Symptom: pixel math, SQL strings, or socket calls appear in the Abstraction
instead of behind the Implementor interface.

WRONG:

```csharp
public sealed class Circle(IRenderer renderer, float radius) : Shape(renderer)
{
    public override string Draw()
    {
        // Backend-specific pixel logic in the abstraction defeats the bridge.
        int pixels = (int)(Math.PI * radius * radius);
        return $"plotting {pixels} pixels";
    }
}
```

Why it fails: putting "how" logic in the "what" layer re-couples the axes. A
vector or SVG backend cannot reuse `Circle` because pixel logic is baked in, so
the abstraction silently assumes one implementation.

FIX: keep the Abstraction high-level; push backend specifics into the Implementor.

```csharp
public sealed class Circle(IRenderer renderer, float radius) : Shape(renderer)
{
    public override string Draw() => Renderer.RenderCircle(radius);   // delegate the "how"
}

public sealed class RasterRenderer : IRenderer
{
    public string RenderCircle(float radius) =>
        $"plotting {(int)(Math.PI * radius * radius)} pixels";   // pixel math lives here
    public string RenderSquare(float side) => $"plotting {(int)(side * side)} pixels";
}
```

## 7. Implementor calls back into the Abstraction (cyclic dependency)

Symptom: the ConcreteImplementor references the Abstraction, creating a two-way
dependency and a tangled hierarchy.

WRONG:

```csharp
public sealed class RasterRenderer : IRenderer
{
    public string RenderCircle(float radius)
    {
        var circle = new Circle(this, radius);   // implementor depends on abstraction!
        return circle.Draw();                    // infinite recursion / circular design
    }
    public string RenderSquare(float side) => $"raster square s={side}";
}
```

Why it fails: the bridge dependency must point one way, Abstraction -> Implementor.
A back-reference creates a cycle, makes the implementor un-reusable across
abstractions, and here causes infinite recursion.

FIX: the Implementor knows nothing about the Abstraction; it only renders primitives.

```csharp
public sealed class RasterRenderer : IRenderer
{
    public string RenderCircle(float radius) => $"raster circle r={radius}";
    public string RenderSquare(float side) => $"raster square s={side}";
}
```

## Sources

- https://dotnettutorials.net/lesson/bridge-design-pattern/
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.logging.ilogger
- https://learn.microsoft.com/dotnet/api/system.data.common.dbconnection

Verified 2026-06-20.
