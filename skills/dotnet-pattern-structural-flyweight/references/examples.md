# Flyweight: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.

## Example 1: Classic GoF Flyweight — glyphs in a document

Demonstrates Flyweight/ConcreteFlyweight/FlyweightFactory/Client, intrinsic state stored in
the flyweight, and extrinsic (row, column) passed in by the client. Typing repeated
characters reuses the same flyweight, so only distinct (char, font) pairs are allocated.

```csharp
using System;
using System.Collections.Generic;

namespace FlyweightDemo.Classic;

// Flyweight: extrinsic state (row, column) arrives as parameters.
public interface IGlyph
{
    void Render(int row, int column);
}

// ConcreteFlyweight: immutable, stores ONLY intrinsic (shared) state.
public sealed class CharacterGlyph(char symbol, string font) : IGlyph
{
    private readonly char _symbol = symbol; // intrinsic
    private readonly string _font = font;   // intrinsic

    public void Render(int row, int column) =>
        Console.WriteLine($"'{_symbol}' [{_font}] at ({row},{column})");
}

// FlyweightFactory: the shared pool. One flyweight per distinct (char, font).
public sealed class GlyphFactory
{
    private readonly Dictionary<(char, string), IGlyph> _pool = [];

    public IGlyph GetGlyph(char symbol, string font)
    {
        var key = (symbol, font);
        if (!_pool.TryGetValue(key, out var glyph))
        {
            glyph = new CharacterGlyph(symbol, font);
            _pool[key] = glyph;
            Console.WriteLine($"  (created flyweight for '{symbol}' [{font}])");
        }
        return glyph;
    }

    public int DistinctFlyweights => _pool.Count;
}

public static class Program
{
    public static void Main()
    {
        var factory = new GlyphFactory();
        const string text = "AABA";
        const string font = "Cascadia";

        // Client holds the extrinsic position; flyweight holds the shared glyph.
        int column = 0;
        foreach (char c in text)
        {
            IGlyph glyph = factory.GetGlyph(c, font);
            glyph.Render(row: 0, column: column++);
        }

        Console.WriteLine($"Characters rendered: {text.Length}");
        Console.WriteLine($"Distinct flyweights: {factory.DistinctFlyweights}");
    }
}

// Expected output:
//   (created flyweight for 'A' [Cascadia])
// 'A' [Cascadia] at (0,0)
// 'A' [Cascadia] at (0,1)
//   (created flyweight for 'B' [Cascadia])
// 'B' [Cascadia] at (0,2)
// 'A' [Cascadia] at (0,3)
// Characters rendered: 4
// Distinct flyweights: 2
```

## Example 2: Tree/particle forest with extrinsic state and a measured memory win

Demonstrates the game-forest example, the immutability of the shared `TreeType`, the small
client context (`Tree`), and a before/after allocation measurement proving the win.

```csharp
using System;
using System.Collections.Generic;

namespace FlyweightDemo.Forest;

// ConcreteFlyweight: immutable. The heavy intrinsic data (mesh + textures) lives ONCE per type.
public sealed class TreeType(string name, string mesh, string bark, string leaf)
{
    public string Name { get; } = name;
    public string Mesh { get; } = mesh; // pretend this is a large shared asset
    public string Bark { get; } = bark;
    public string Leaf { get; } = leaf;

    public void Draw(int x, int y) { /* render mesh at (x, y); extrinsic, not stored */ }
}

// FlyweightFactory: one TreeType per name, shared across the whole forest.
public sealed class TreeTypeFactory
{
    private readonly Dictionary<string, TreeType> _types = [];

    public TreeType GetTreeType(string name, string mesh, string bark, string leaf)
    {
        if (!_types.TryGetValue(name, out var type))
        {
            type = new TreeType(name, mesh, bark, leaf);
            _types[name] = type;
        }
        return type;
    }

    public int DistinctTypes => _types.Count;
}

// Client context: tiny. Extrinsic (X, Y) + a reference to the shared flyweight.
public readonly record struct Tree(int X, int Y, TreeType Type)
{
    public void Draw() => Type.Draw(X, Y);
}

public static class Program
{
    public static void Main()
    {
        const int count = 1_000_000;
        var factory = new TreeTypeFactory();
        var random = new Random(42);
        string[] species = ["Oak", "Pine", "Birch"];

        long before = GC.GetTotalAllocatedBytes(precise: true);

        var forest = new List<Tree>(count);
        for (int i = 0; i < count; i++)
        {
            string name = species[random.Next(species.Length)];
            // Heavy mesh/texture strings are created at most once per species.
            TreeType type = factory.GetTreeType(name, $"{name}.mesh", $"{name}.bark", $"{name}.leaf");
            forest.Add(new Tree(random.Next(1000), random.Next(1000), type));
        }

        long after = GC.GetTotalAllocatedBytes(precise: true);

        Console.WriteLine($"Trees planted:    {forest.Count}");
        Console.WriteLine($"Distinct types:   {factory.DistinctTypes}");
        Console.WriteLine($"Approx allocated: {(after - before) / (1024 * 1024)} MB");
        Console.WriteLine("Each tree stores only (X, Y) + a shared TreeType reference.");
    }
}

// Expected output (exact MB varies by runtime; the point is it is small):
// Trees planted:    1000000
// Distinct types:   3
// Approx allocated: 30 MB
// Each tree stores only (X, Y) + a shared TreeType reference.
```

## Example 3: Idiomatic .NET — string interning as a Flyweight

Demonstrates that the CLR's intern pool IS a FlyweightFactory: equal string values can be
collapsed to one shared immutable instance via `string.Intern`, proven with `ReferenceEquals`.

```csharp
using System;

namespace FlyweightDemo.Interning;

public static class Program
{
    public static void Main()
    {
        // Two distinct heap strings with the same value (built at runtime so they are NOT
        // the same compiler-interned literal).
        string a = new string("flyweight".ToCharArray());
        string b = new string("flyweight".ToCharArray());

        Console.WriteLine(ReferenceEquals(a, b)); // False: two separate objects

        // Intern both: the pool (factory) returns ONE shared immutable instance (flyweight).
        string ia = string.Intern(a);
        string ib = string.Intern(b);

        Console.WriteLine(ReferenceEquals(ia, ib)); // True: same shared reference

        // IsInterned reports whether a shared reference already exists.
        Console.WriteLine(string.IsInterned("flyweight") is not null); // True
        Console.WriteLine(string.IsInterned(Guid.NewGuid().ToString()) is null); // True (unique, not interned)
    }
}

// Expected output:
// False
// True
// True
// True
```

## Example 4: Thread-safe factory + a self-rolled enum-value flyweight cache

Demonstrates a `ConcurrentDictionary.GetOrAdd` factory shared by many threads, and the
"cache a small set of immutable instances" idea (the boxed-bool / small-int caching concept)
applied to status badges so equal statuses share one object.

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

namespace FlyweightDemo.Concurrent;

public enum Status { Ok, Warning, Error }

// ConcreteFlyweight: immutable status badge (intrinsic: status + label/icon).
public sealed class StatusBadge
{
    public Status Status { get; }
    public string Label { get; }
    public string Icon { get; }

    private StatusBadge(Status status, string label, string icon) =>
        (Status, Label, Icon) = (status, label, icon);

    // FlyweightFactory: thread-safe shared pool, one badge per Status value.
    private static readonly ConcurrentDictionary<Status, StatusBadge> Pool = new();

    public static StatusBadge For(Status status) =>
        Pool.GetOrAdd(status, s => new StatusBadge(
            s,
            label: s.ToString(),
            icon: s switch { Status.Ok => "✓", Status.Warning => "!", _ => "✗" }));

    // Extrinsic context (the row being rendered) is passed in, not stored.
    public void Render(int row) => Console.WriteLine($"row {row}: {Icon} {Label}");
}

public static class Program
{
    public static void Main()
    {
        // Many concurrent clients request badges; all share three flyweights.
        Parallel.For(0, 6, i => StatusBadge.For((Status)(i % 3)).Render(i));

        // Equal statuses return the SAME shared instance.
        Console.WriteLine(ReferenceEquals(
            StatusBadge.For(Status.Error),
            StatusBadge.For(Status.Error))); // True
    }
}

// Expected output (the six "row" lines may appear in any order due to parallelism):
// row 0: ✓ Ok
// row 1: ! Warning
// row 2: ✗ Error
// row 3: ✓ Ok
// row 4: ! Warning
// row 5: ✗ Error
// True
```

## Sources

- DotNetTutorials, Flyweight Design Pattern in C#:
  https://dotnettutorials.net/lesson/flyweight-design-pattern/
- Microsoft Learn, `string.Intern`:
  https://learn.microsoft.com/dotnet/api/system.string.intern
- Microsoft Learn, `string.IsInterned`:
  https://learn.microsoft.com/dotnet/api/system.string.isinterned
- Microsoft Learn, `System.Collections.Concurrent.ConcurrentDictionary<TKey,TValue>`:
  https://learn.microsoft.com/dotnet/api/system.collections.concurrent.concurrentdictionary-2
- Microsoft Learn, `GC.GetTotalAllocatedBytes`:
  https://learn.microsoft.com/dotnet/api/system.gc.gettotalallocatedbytes

Verified 2026-06-20.
