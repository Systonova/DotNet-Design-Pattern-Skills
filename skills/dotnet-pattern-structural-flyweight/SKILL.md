---
name: dotnet-pattern-structural-flyweight
description: >
  Use when you must support a very large number of fine-grained objects and memory
  is the bottleneck, e.g. "I am creating millions of nearly-identical objects and the
  app runs out of RAM", "I render thousands of trees/particles/glyphs that only differ
  by position", or "many objects share the same configuration data and I am duplicating it".
  Prevents the mistake of creating one heavyweight object per element when most of their
  state is identical and could be shared, and prevents mutating a shared instance so that
  one client's change corrupts every other client's view.
  Covers the Flyweight pattern (Flyweight/ConcreteFlyweight/FlyweightFactory/Client),
  intrinsic vs extrinsic state, the immutability requirement of shared flyweights, the
  shared object pool/cache, the classic glyph and tree/particle examples, and idiomatic
  .NET sharing (string interning, ArrayPool<T>, cached enums and immutable singletons).
  Targets C# 13 / .NET 10.
  Keywords: flyweight pattern, object sharing, shared instances, intrinsic state,
  extrinsic state, object pool, cache, memory optimization, reduce memory footprint,
  too many objects, millions of objects, string interning, ArrayPool, glyph cache,
  how do I reduce memory when I have lots of similar objects, how do I share common
  object state, deduplicate objects.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Flyweight Design Pattern

Use sharing to support large numbers of fine-grained objects efficiently.

## Quick Reference

| GoF role         | C# construct                                                       |
| ---------------- | ----------------------------------------------------------------- |
| Flyweight        | `interface ITreeType { void Draw(Canvas c, int x, int y); }`      |
| ConcreteFlyweight| `sealed class TreeType : ITreeType` (immutable, holds intrinsic)  |
| FlyweightFactory | `sealed class TreeTypeFactory` with a `Dictionary<key, flyweight>`|
| Client           | Holds extrinsic state (x, y) and a reference to a shared flyweight |
| Intrinsic state  | Shared, immutable, stored INSIDE the flyweight                    |
| Extrinsic state  | Context-dependent, passed IN by the client at call time          |

| Use when                                                       | Avoid when                                            |
| -------------------------------------------------------------- | ----------------------------------------------------- |
| You create a huge number of objects and memory is the limit    | You have only a handful of objects                    |
| Most per-object state is identical and can be shared (intrinsic)| Each object's state is genuinely unique               |
| The remaining (extrinsic) state can be computed or passed in    | Extrinsic state is large and per-object anyway        |
| The shared state can be made immutable                          | The shared state must be mutable per client           |
| Object identity does not matter (instances are interchangeable) | Clients depend on reference identity of each object   |

## Decision Tree

```
Should I use Flyweight here?
|
+-- Am I creating a LARGE number of objects (thousands+) AND is memory a real problem?
|     NO  -> do not bother; the indirection costs more than it saves.
|     YES -> continue
|
+-- Can the object's state be split into shared (intrinsic) and context (extrinsic) parts?
|     NO  -> every object is unique; Flyweight cannot help.
|     YES -> continue
|
+-- Can the shared intrinsic part be made IMMUTABLE?
|     NO  -> sharing a mutable object corrupts other clients; do NOT use Flyweight.
|     YES -> continue
|
+-- Is the number of DISTINCT intrinsic states small relative to the object count?
      NO  -> the factory cache holds nearly as many flyweights as objects; little gain.
      YES -> use Flyweight: one shared ConcreteFlyweight per distinct intrinsic state,
             handed out by a FlyweightFactory; clients pass extrinsic state per call.
```

```
Flyweight vs a plain cache / object pool?
|
+-- Are returned objects IMMUTABLE and shared concurrently by many clients?
|     YES -> Flyweight (read-only sharing; never returned/checked out).
|
+-- Are objects MUTABLE and "checked out", used, then RETURNED for reuse?
      YES -> Object Pool (ArrayPool<T>/ObjectPool<T>); each lease has one owner at a time.
```

## Structure

- **Flyweight** -> an interface or abstract type declaring operations that accept the
  extrinsic state as parameters (e.g. `Draw(Canvas, int x, int y)`).
- **ConcreteFlyweight** -> a `sealed`, **immutable** class storing the intrinsic (shared)
  state; one instance per distinct intrinsic state, shared across all clients.
- **UnsharedConcreteFlyweight** (optional) -> a flyweight that is not shared (e.g. a
  composite leaf) but conforms to the same interface.
- **FlyweightFactory** -> creates and **caches** flyweights, returning an existing instance
  for a known key and creating one only on first request (the shared pool).
- **Client** -> stores or computes the extrinsic state and passes it to flyweight operations;
  it obtains flyweights only through the factory, never with `new`.

## Patterns

### 1. Intrinsic vs extrinsic state (the core idea)

Split every object's state in two:

- **Intrinsic state** is independent of context and identical across many objects, so it
  can be **shared**: a glyph's character code and font, a tree's mesh and texture, a
  particle's color and sprite. It lives inside the flyweight and is immutable.
- **Extrinsic state** depends on context and differs per object, so it is **NOT** stored in
  the flyweight: the glyph's (row, column) on the page, the tree's (x, y) in the forest, the
  particle's velocity. The client supplies it as method arguments at call time.

The memory win: instead of `N` full objects you keep `N` small contexts (extrinsic only)
plus a handful of shared flyweights (one per distinct intrinsic state).

```csharp
// Intrinsic (shared, immutable): character + font define how to render a glyph.
public sealed record GlyphStyle(char Symbol, string Font, int Size);

// Extrinsic (per-position): WHERE on the page this glyph instance sits.
// Passed in by the client, never stored in the shared GlyphStyle.
public interface IGlyph
{
    void Render(int row, int column);
}
```

### 2. Classic GoF Flyweight with a FlyweightFactory

```csharp
using System.Collections.Generic;

public interface IGlyph
{
    void Render(int row, int column); // extrinsic state arrives as parameters
}

// ConcreteFlyweight: immutable, stores ONLY intrinsic (shared) state.
public sealed class CharacterGlyph(char symbol, string font) : IGlyph
{
    private readonly char _symbol = symbol; // intrinsic
    private readonly string _font = font;   // intrinsic

    public void Render(int row, int column) =>
        Console.WriteLine($"'{_symbol}' [{_font}] at ({row},{column})");
}

// FlyweightFactory: the shared pool. Returns an existing flyweight or creates one once.
public sealed class GlyphFactory
{
    private readonly Dictionary<(char, string), IGlyph> _pool = [];

    public IGlyph GetGlyph(char symbol, string font)
    {
        var key = (symbol, font);
        if (!_pool.TryGetValue(key, out var glyph))
        {
            glyph = new CharacterGlyph(symbol, font);
            _pool[key] = glyph; // cache for reuse
        }
        return glyph;
    }

    public int DistinctFlyweights => _pool.Count;
}
```

Client typing "AAB" in one font allocates only two flyweights (`A`, `B`), reused for every
occurrence; the (row, column) is extrinsic and passed per `Render` call.

### 3. Immutability requirement of shared flyweights

A flyweight is shared by reference across unrelated clients. If it were mutable, one client
mutating it would silently change what every other client sees. ALWAYS make the intrinsic
state immutable: `readonly` fields, `init`-only / get-only properties, or a `record`. The
factory's `Dictionary` then safely returns the same instance to everyone.

```csharp
// Immutable ConcreteFlyweight: nothing can change after construction.
public sealed class TreeType(string name, string mesh, string bark, string leaf)
{
    public string Name { get; } = name;   // intrinsic, get-only
    public string Mesh { get; } = mesh;    // intrinsic
    public string Bark { get; } = bark;    // intrinsic
    public string Leaf { get; } = leaf;    // intrinsic

    // Extrinsic (x, y, scale) is passed in; never stored here.
    public void Draw(int x, int y) =>
        Console.WriteLine($"{Name} ({Mesh}) at ({x},{y})");
}
```

### 4. Tree/particle example: the client holds extrinsic state

The famous game example: a forest of a million trees. Each `Tree` context is tiny (x, y and
a pointer to a shared `TreeType`); the heavy mesh/texture lives once per type.

```csharp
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
}

// Client context: small. Holds extrinsic state + a shared flyweight reference.
public readonly record struct Tree(int X, int Y, TreeType Type)
{
    public void Draw() => Type.Draw(X, Y); // hand extrinsic state to the flyweight
}
```

### 5. Idiomatic .NET: factory backed by `ConcurrentDictionary.GetOrAdd`

For a thread-safe factory, use `ConcurrentDictionary<TKey, TValue>` so concurrent clients
share one pool without locks in your code. Because flyweights are immutable, a rare duplicate
creation under contention is harmless.

```csharp
using System.Collections.Concurrent;

public sealed class ConcurrentTreeFactory
{
    private readonly ConcurrentDictionary<string, TreeType> _types = new();

    public TreeType GetTreeType(string name, string mesh, string bark, string leaf) =>
        _types.GetOrAdd(name, _ => new TreeType(name, mesh, bark, leaf));
}
```

### 6. Measuring the win

The point of Flyweight is memory, so prove it. Use `GC.GetTotalAllocatedBytes()` or
`GC.GetTotalMemory(true)` before/after to compare "one object each" against "shared
flyweights + small contexts". A million trees sharing a few `TreeType` instances allocates
the per-tree (x, y) plus a handful of types, not a million meshes. See `references/examples.md`
for a runnable measurement.

## .NET in the wild

- **`string` interning** (`string.Intern` / `string.IsInterned`): the CLR maintains an
  intern pool so identical string literals share one immutable instance. This is Flyweight:
  the immutable `string` is the shared flyweight, the intern pool is the factory. Compiler-
  emitted literals are interned automatically.
- **Boxed `bool` and small-`int` caching (concept)**: the canonical motivation for sharing a
  small set of immutable instances rather than allocating a fresh one each time. .NET does
  not box-cache by default, but the idea — hand out cached immutable instances for a small
  domain of values — is pure Flyweight, and you can implement it yourself for hot enum/flag
  values.
- **`ArrayPool<T>` / `MemoryPool<T>`** (`System.Buffers`): reuse buffers instead of
  allocating per use. This is the object-pool sibling of Flyweight: same goal (avoid mass
  allocation) but leased/returned and mutable, not shared read-only.
- **Cached `Enum` and immutable singletons**: `Enum` values, `DBNull.Value`,
  `Comparer<T>.Default`, `EqualityComparer<T>.Default`, and `Array.Empty<T>()` hand out a
  single shared immutable instance for a value used everywhere — Flyweight in the BCL.
- **Glyph / brush / pen caches in graphics stacks**: text and drawing layers cache rendered
  glyphs and immutable `Brushes.Red` / `Pens.Black` instances so thousands of draw calls
  share one object — the original GoF motivating example.

## Anti-patterns (summary)

- NEVER store extrinsic (context-dependent) state inside a shared flyweight — it makes the
  object unshareable and corrupts every other client.
- NEVER make a shared flyweight mutable; one client's mutation leaks to all others.
- NEVER apply Flyweight when you have few objects or each object is genuinely unique — the
  factory indirection costs more than it saves.
- NEVER `new` a flyweight directly in client code; always go through the factory or you
  defeat the sharing.
- NEVER use an unbounded factory cache as a long-lived store for keys that keep growing — it
  becomes a memory leak; bound or evict it.
- NEVER confuse Flyweight (immutable, shared read-only, never returned) with an Object Pool
  (mutable, leased, returned) — picking the wrong one causes either corruption or contention.
- NEVER include mutable reference fields in the intrinsic state of a `record` flyweight and
  assume it is safe; the shared reference is still mutable.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-creational-singleton` — a Flyweight with exactly one distinct intrinsic
  state degenerates to a Singleton; the factory often holds singletons.
- `dotnet-pattern-creational-factory-method` — the FlyweightFactory is a factory; it decides
  whether to reuse or create.
- `dotnet-pattern-creational-prototype` — an alternative way to produce many objects; Prototype
  copies state, Flyweight shares it.
- `dotnet-pattern-core-overview` — the catalog and how the structural patterns relate.

## Sources

- DotNetTutorials, Flyweight Design Pattern in C#:
  https://dotnettutorials.net/lesson/flyweight-design-pattern/
- Microsoft Learn, `string.Intern`:
  https://learn.microsoft.com/dotnet/api/system.string.intern
- Microsoft Learn, `string.IsInterned`:
  https://learn.microsoft.com/dotnet/api/system.string.isinterned
- Microsoft Learn, `System.Buffers.ArrayPool<T>`:
  https://learn.microsoft.com/dotnet/api/system.buffers.arraypool-1
- Microsoft Learn, `System.Collections.Concurrent.ConcurrentDictionary<TKey,TValue>`:
  https://learn.microsoft.com/dotnet/api/system.collections.concurrent.concurrentdictionary-2
- Microsoft Learn, `GC.GetTotalAllocatedBytes`:
  https://learn.microsoft.com/dotnet/api/system.gc.gettotalallocatedbytes

Verified 2026-06-20.
