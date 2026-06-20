# Bridge: Complete Runnable Examples

Each program is self-contained. Save as `Program.cs` in a `net10.0` console
project (`<LangVersion>13</LangVersion>`) and run with `dotnet run`. Example 4
also needs a `PackageReference` to `Microsoft.Extensions.DependencyInjection`.

## Example 1: Classic GoF Bridge (shape x renderer, both axes vary)

```csharp
namespace Bridge.Classic;

// Implementor: the low-level "how" axis.
public interface IRenderer
{
    string RenderCircle(float radius);
    string RenderSquare(float side);
}

// ConcreteImplementors.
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

// Abstraction holds the Implementor (the bridge) via composition.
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

public static class Program
{
    public static void Main()
    {
        IRenderer vector = new VectorRenderer();
        IRenderer raster = new RasterRenderer();

        // Same Circle/Square reused with different implementors.
        Shape[] shapes =
        [
            new Circle(vector, 5f),
            new Circle(raster, 5f),
            new Square(vector, 3f),
            new Square(raster, 3f),
        ];

        foreach (Shape shape in shapes)
            Console.WriteLine(shape.Draw());
    }
}

// Expected output:
// Drawing a circle of radius 5 with vectors
// Drawing pixels for a circle of radius 5
// Drawing a square of side 3 with vectors
// Drawing pixels for a square of side 3
```

## Example 2: Class-explosion fix and RefinedAbstraction (N+M, not N*M)

```csharp
namespace Bridge.NoExplosion;

public interface IRenderer
{
    string RenderCircle(float radius);
    string RenderSquare(float side);
}

public sealed class VectorRenderer : IRenderer
{
    public string RenderCircle(float radius) => $"vector circle r={radius}";
    public string RenderSquare(float side) => $"vector square s={side}";
}

public sealed class RasterRenderer : IRenderer
{
    public string RenderCircle(float radius) => $"raster circle r={radius}";
    public string RenderSquare(float side) => $"raster square s={side}";
}

// Adding this third renderer is ONE class; it works with every existing shape.
public sealed class SvgRenderer : IRenderer
{
    public string RenderCircle(float radius) => $"<circle r=\"{radius}\" />";
    public string RenderSquare(float side) => $"<rect width=\"{side}\" height=\"{side}\" />";
}

public abstract class Shape(IRenderer renderer)
{
    protected IRenderer Renderer { get; } = renderer;
    public abstract string Draw();
}

public sealed class Circle(IRenderer renderer, float radius) : Shape(renderer)
{
    public override string Draw() => Renderer.RenderCircle(radius);
}

public sealed class Square(IRenderer renderer, float side) : Shape(renderer)
{
    public override string Draw() => Renderer.RenderSquare(side);
}

// Adding this RefinedAbstraction is ONE class; it works with every renderer.
public sealed class RoundedSquare(IRenderer renderer, float side, float corner) : Shape(renderer)
{
    public override string Draw() => $"{Renderer.RenderSquare(side)} (corner {corner})";
}

public static class Program
{
    public static void Main()
    {
        // 3 shapes + 3 renderers = 6 classes, not 3 * 3 = 9.
        IRenderer[] renderers = [new VectorRenderer(), new RasterRenderer(), new SvgRenderer()];

        foreach (IRenderer r in renderers)
        {
            Console.WriteLine(new Circle(r, 2f).Draw());
            Console.WriteLine(new Square(r, 4f).Draw());
            Console.WriteLine(new RoundedSquare(r, 4f, 1f).Draw());
        }
    }
}

// Expected output:
// vector circle r=2
// vector square s=4
// vector square s=4 (corner 1)
// raster circle r=2
// raster square s=4
// raster square s=4 (corner 1)
// <circle r="2" />
// <rect width="4" height="4" />
// <rect width="4" height="4" /> (corner 1)
```

## Example 3: Idiomatic .NET — Implementor as a delegate (Bridge meets Strategy)

```csharp
namespace Bridge.DelegateImplementor;

// Abstraction holds a single-operation Implementor expressed as a Func<>.
public abstract class Notification(Func<string, string> send)
{
    protected Func<string, string> Send { get; } = send;
    public abstract string Notify(string message);
}

public sealed class UrgentNotification(Func<string, string> send) : Notification(send)
{
    public override string Notify(string message) => Send($"URGENT: {message}");
}

public sealed class InfoNotification(Func<string, string> send) : Notification(send)
{
    public override string Notify(string message) => Send($"INFO: {message}");
}

public static class Program
{
    public static void Main()
    {
        // ConcreteImplementors are functions: email vs SMS backends.
        Func<string, string> email = m => $"Email body -> {m}";
        Func<string, string> sms = m => $"SMS text -> {m}";

        Console.WriteLine(new UrgentNotification(email).Notify("disk full"));
        Console.WriteLine(new UrgentNotification(sms).Notify("disk full"));
        Console.WriteLine(new InfoNotification(email).Notify("backup done"));
    }
}

// Expected output:
// Email body -> URGENT: disk full
// SMS text -> URGENT: disk full
// Email body -> INFO: backup done
```

## Example 4: Idiomatic .NET — Implementor injected via DI, swappable in one line

```csharp
// Requires: <PackageReference Include="Microsoft.Extensions.DependencyInjection" Version="10.0.0" />
using Microsoft.Extensions.DependencyInjection;

namespace Bridge.DependencyInjection;

public interface IRenderer
{
    string RenderCircle(float radius);
    string RenderSquare(float side);
}

public sealed class VectorRenderer : IRenderer
{
    public string RenderCircle(float radius) => $"vector circle r={radius}";
    public string RenderSquare(float side) => $"vector square s={side}";
}

public sealed class RasterRenderer : IRenderer
{
    public string RenderCircle(float radius) => $"raster circle r={radius}";
    public string RenderSquare(float side) => $"raster square s={side}";
}

public abstract class Shape(IRenderer renderer)
{
    protected IRenderer Renderer { get; } = renderer;
    public abstract string Draw();
}

public sealed class Circle(IRenderer renderer, float radius) : Shape(renderer)
{
    public override string Draw() => Renderer.RenderCircle(radius);
}

public sealed class Square(IRenderer renderer, float side) : Shape(renderer)
{
    public override string Draw() => Renderer.RenderSquare(side);
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();

        // Bind the implementation axis ONCE. Change this line to RasterRenderer
        // and no Shape/Circle/Square code is touched.
        services.AddSingleton<IRenderer, VectorRenderer>();

        // Factories supply per-instance arguments while DI supplies the Implementor.
        services.AddSingleton<Func<float, Circle>>(sp =>
            radius => new Circle(sp.GetRequiredService<IRenderer>(), radius));
        services.AddSingleton<Func<float, Square>>(sp =>
            side => new Square(sp.GetRequiredService<IRenderer>(), side));

        using ServiceProvider provider = services.BuildServiceProvider();

        Func<float, Circle> circle = provider.GetRequiredService<Func<float, Circle>>();
        Func<float, Square> square = provider.GetRequiredService<Func<float, Square>>();

        Console.WriteLine(circle(5f).Draw());
        Console.WriteLine(square(3f).Draw());
    }
}

// Expected output:
// vector circle r=5
// vector square s=3
```

## Sources

- https://dotnettutorials.net/lesson/bridge-design-pattern/
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.serviceprovider
- https://learn.microsoft.com/dotnet/core/extensions/logging

Verified 2026-06-20.
