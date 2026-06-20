# Flyweight: Anti-patterns (What NOT To Do)

Each entry: the symptom, the WRONG code, why it fails specifically in C#/.NET, and the FIX.

## 1. Storing extrinsic state inside the shared flyweight

**Symptom**: every flyweight ends up unique, the factory cache grows to one entry per object,
and "shared" objects show the wrong position because the last writer wins.

WRONG:

```csharp
// Position is EXTRINSIC but stored inside the shared flyweight.
public sealed class TreeType(string mesh)
{
    public string Mesh { get; } = mesh;
    public int X { get; set; } // WRONG: context state in a shared object
    public int Y { get; set; } // WRONG

    public void Draw() => Console.WriteLine($"{Mesh} at ({X},{Y})");
}

var oak = factory.GetTreeType("Oak"); // one shared instance
oak.X = 10; oak.Y = 20; oak.Draw();   // Oak at (10,20)
oak.X = 99; oak.Y = 99; oak.Draw();   // Oak at (99,99) — clobbered the first "tree"!
```

**Why it fails in C#/.NET**: the factory returns the SAME reference for every "Oak". Writing
`X`/`Y` mutates that one shared object, so every tree sharing the flyweight sees the latest
value. You cannot store per-instance state in something shared by reference.

FIX — keep extrinsic state in the client, pass it per call:

```csharp
public sealed class TreeType(string mesh)
{
    public string Mesh { get; } = mesh;           // intrinsic only
    public void Draw(int x, int y) =>             // extrinsic passed in
        Console.WriteLine($"{Mesh} at ({x},{y})");
}

public readonly record struct Tree(int X, int Y, TreeType Type)
{
    public void Draw() => Type.Draw(X, Y);
}
```

## 2. Mutable shared flyweight

**Symptom**: one client changes a property "for itself" and unrelated clients break.

WRONG:

```csharp
public sealed class Brush(string color)
{
    public string Color { get; set; } = color; // WRONG: settable on a shared object
}

Brush red = BrushFactory.Get("Red");
red.Color = "Crimson"; // every other holder of the shared "Red" brush is now Crimson
```

**Why it fails in C#/.NET**: reference types are shared by reference. A `set` accessor on a
flyweight lets any holder mutate the single shared instance, silently corrupting all others.

FIX — make intrinsic state immutable (`record`, `init`/get-only, `readonly`):

```csharp
public sealed record Brush(string Color); // immutable; safe to share by reference

Brush red = BrushFactory.Get("Red");
// red.Color = ...; // compile error: no setter. To "change", get a different flyweight.
Brush crimson = BrushFactory.Get("Crimson");
```

## 3. Applying Flyweight when there are few or all-unique objects

**Symptom**: more code, a factory, key-building, and extrinsic plumbing — for a handful of
objects or objects whose state is genuinely unique. No memory saved, readability lost.

WRONG:

```csharp
// 5 settings objects, each unique. A factory + cache adds nothing but indirection.
var cache = new Dictionary<string, Settings>();
Settings Get(string k) => cache.TryGetValue(k, out var s) ? s : cache[k] = new Settings(k);
```

**Why it fails in C#/.NET**: Flyweight only pays off when the count is large AND distinct
intrinsic states are few. With unique or few objects, the dictionary holds ~one entry per
object — pure overhead, plus the GC handles small object counts trivially.

FIX — just allocate normally:

```csharp
var settings = new Settings("theme"); // no factory, no cache, clearer
```

## 4. Calling `new` on a flyweight in client code

**Symptom**: memory does not drop even though you "added the flyweight pattern".

WRONG:

```csharp
for (int i = 0; i < 1_000_000; i++)
    trees.Add(new Tree(x[i], y[i], new TreeType("Oak", "Oak.mesh", "bark", "leaf")));
    //                                ^^^ new heavy type per tree: no sharing at all
```

**Why it fails in C#/.NET**: each `new TreeType(...)` allocates the heavy intrinsic data
again. Bypassing the factory defeats the entire pattern — you allocate a million meshes.

FIX — always obtain flyweights through the factory:

```csharp
for (int i = 0; i < 1_000_000; i++)
{
    TreeType type = factory.GetTreeType("Oak", "Oak.mesh", "bark", "leaf"); // shared
    trees.Add(new Tree(x[i], y[i], type));
}
```

## 5. Unbounded factory cache that becomes a memory leak

**Symptom**: memory grows without limit over the process lifetime; the "optimization" leaks.

WRONG:

```csharp
public sealed class LabelFactory
{
    private readonly Dictionary<string, Label> _pool = [];
    // Keyed by user-supplied text: unbounded distinct keys accumulate forever.
    public Label Get(string text) =>
        _pool.TryGetValue(text, out var l) ? l : _pool[text] = new Label(text);
}
```

**Why it fails in C#/.NET**: the `Dictionary` (and the same trap with `string.Intern` on
dynamic strings) holds every distinct key for the lifetime of the factory. If keys are
unbounded (user input, GUIDs), the cache grows without bound — a classic managed leak.

FIX — bound the cache (size cap / eviction), or do not cache unbounded keys:

```csharp
using Microsoft.Extensions.Caching.Memory;

public sealed class LabelFactory(IMemoryCache cache)
{
    public Label Get(string text) =>
        cache.GetOrCreate(text, e =>
        {
            e.Size = 1;
            e.SlidingExpiration = TimeSpan.FromMinutes(10);
            return new Label(text);
        })!;
    // Configure the IMemoryCache with a SizeLimit so entries are evicted.
}
```

Only cache flyweights for a small, bounded domain of keys (enum values, known fonts), or use
an eviction policy.

## 6. Confusing Flyweight with an Object Pool

**Symptom**: either shared buffers get corrupted by concurrent writers, or supposedly
immutable flyweights are mutated and "returned", causing tearing.

WRONG:

```csharp
// Treating a mutable, leased buffer like a read-only shared flyweight.
byte[] shared = ArrayPool<byte>.Shared.Rent(1024);
Parallel.For(0, 8, i => FillAndProcess(shared, i)); // 8 writers on ONE rented buffer
ArrayPool<byte>.Shared.Return(shared);
```

**Why it fails in C#/.NET**: `ArrayPool<T>` is an Object Pool — a rented array has exactly one
owner until `Return`, and it is mutable. Sharing one rented buffer across concurrent writers
causes data races. Flyweights, by contrast, are immutable and shared read-only.

FIX — pool = one owner per lease (mutable); flyweight = many readers (immutable). Do not mix:

```csharp
Parallel.For(0, 8, i =>
{
    byte[] buffer = ArrayPool<byte>.Shared.Rent(1024); // each task rents its own
    try { FillAndProcess(buffer, i); }
    finally { ArrayPool<byte>.Shared.Return(buffer); }
});
```

For genuinely shared, read-only state, use an immutable flyweight handed out by a factory.

## 7. Mutable reference field inside a `record` flyweight

**Symptom**: the flyweight is a `record` ("immutable"), yet shared state still changes under
clients.

WRONG:

```csharp
public sealed record IconSet(List<string> Frames); // List is mutable!

IconSet shared = IconFactory.Get("spinner");
shared.Frames.Add("frame-99"); // mutates the list every client shares
```

**Why it fails in C#/.NET**: `record` gives value equality and `init`-only properties, but the
`List<string>` reference itself is shared and the list is mutable. The flyweight's outer shell
is immutable while its contents are not.

FIX — expose only immutable collections in the flyweight's intrinsic state:

```csharp
public sealed record IconSet(IReadOnlyList<string> Frames);

// Build once from an immutable source so the shared list cannot be mutated.
var shared = new IconSet(["frame-0", "frame-1"]); // collection expr -> read-only view
// shared.Frames.Add(...); // no Add on IReadOnlyList<string>
```

## Sources

- DotNetTutorials, Flyweight Design Pattern in C#:
  https://dotnettutorials.net/lesson/flyweight-design-pattern/
- Microsoft Learn, `System.Buffers.ArrayPool<T>`:
  https://learn.microsoft.com/dotnet/api/system.buffers.arraypool-1
- Microsoft Learn, `string.Intern`:
  https://learn.microsoft.com/dotnet/api/system.string.intern
- Microsoft Learn, `Microsoft.Extensions.Caching.Memory.IMemoryCache`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.caching.memory.imemorycache
- Microsoft Learn, Records:
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record

Verified 2026-06-20.
