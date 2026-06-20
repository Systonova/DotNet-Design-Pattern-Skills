# Flyweight: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role                       | Responsibility                                                                                  |
| -------------------------- | ----------------------------------------------------------------------------------------------- |
| Flyweight                  | Declares the interface through which flyweights receive and act on extrinsic state (as parameters). |
| ConcreteFlyweight          | Implements Flyweight; stores **intrinsic** (shared, immutable) state. Must be shareable, so any state it holds is independent of context. |
| UnsharedConcreteFlyweight  | A Flyweight subclass that is NOT shared (e.g. a node aggregating shared children). Optional; conforms to the same interface. |
| FlyweightFactory           | Creates and manages flyweights. Returns an existing shared instance for a known key; creates and caches one on first request. |
| Client                     | Maintains references to flyweights and computes/stores the **extrinsic** state it passes to flyweight operations. Obtains flyweights only via the factory. |

The Client never stores extrinsic state inside a flyweight and never constructs a flyweight
directly. The FlyweightFactory guarantees that flyweights are shared properly: ask it for a
flyweight and it returns an existing instance if one already exists.

## Text UML / ASCII class diagram

```
        +-----------------------------+        +---------------------------+
        |     FlyweightFactory        |        |     <<interface>>         |
        +-----------------------------+        |        Flyweight          |
        | - pool : Dictionary<K, FW>  |<>------>+---------------------------+
        +-----------------------------+ creates| + Operation(extrinsic)    |
        | + GetFlyweight(key) : FW    |        +-------------+-------------+
        +-----------------------------+                      ^ implements
                    ^                                        |
                    | uses                    +--------------+--------------+
                    |                          |                            |
        +-----------+-----------+   +----------+-----------+   +-----------+-----------+
        |        Client         |   |  ConcreteFlyweight   |   | UnsharedConcreteFly.. |
        +-----------------------+   +----------------------+   +-----------------------+
        | - extrinsicState      |   | - intrinsicState     |   | - allState            |
        +-----------------------+   |   (shared, immutable)|   +-----------------------+
        | calls fw.Operation(   |   +----------------------+   | + Operation(extrinsic)|
        |   extrinsicState)     |   | + Operation(extrinsic)|  +-----------------------+
        +-----------------------+   +----------------------+

  Client holds extrinsic state + a reference to a shared Flyweight.
  Client gets the Flyweight from the Factory (never `new ConcreteFlyweight(...)`).
```

## Intrinsic vs extrinsic state: the partition

```
  One logical object  =  intrinsic (shared)        +  extrinsic (per-instance)
  -------------------    -----------------------       --------------------------
  a glyph 'A' at (3,7)   { Symbol='A', Font, Size }    { Row=3, Column=7 }
  a tree at (120,40)     { Mesh, BarkTex, LeafTex }    { X=120, Y=40, Scale }
  a particle             { Sprite, Color }             { Position, Velocity }

  N objects, D distinct intrinsic states (D << N):
     naive:     N * (intrinsic + extrinsic) allocations
     flyweight: D * intrinsic  +  N * extrinsic   (intrinsic stored once per distinct state)
```

Rule: state is **intrinsic** if it is identical across many objects and independent of where
the object is used; it is **extrinsic** if it varies per use and depends on context. Only
intrinsic state may live inside the shared flyweight.

## API surface (BCL types that embody Flyweight)

| Type / member                                   | Signature / form                                         | Notes |
| ----------------------------------------------- | -------------------------------------------------------- | ----- |
| `string.Intern`                                 | `public static string Intern(string str)`               | Returns the system's shared reference for an equal interned string (Flyweight via the intern pool). |
| `string.IsInterned`                             | `public static string? IsInterned(string str)`          | Returns the interned reference if present, else `null`. |
| `Array.Empty<T>`                                | `public static T[] Empty<T>()`                          | Hands out one shared zero-length array per `T` — a Flyweight for the empty case. |
| `EqualityComparer<T>.Default`                   | `public static EqualityComparer<T> Default { get; }`    | Single cached immutable comparer instance shared everywhere. |
| `Comparer<T>.Default`                           | `public static Comparer<T> Default { get; }`            | Same: one shared immutable instance. |
| `ArrayPool<T>.Shared`                           | `public static ArrayPool<T> Shared { get; }`            | Object-pool sibling: leased/returned buffers (mutable, not read-only sharing). |
| `ConcurrentDictionary<TKey,TValue>.GetOrAdd`    | `TValue GetOrAdd(TKey key, Func<TKey,TValue> valueFactory)` | Thread-safe factory backing for a flyweight pool. |
| `Dictionary<TKey,TValue>.TryGetValue`           | `bool TryGetValue(TKey key, out TValue value)`          | Single-threaded factory pool lookup. |

### `string.Intern` and `string.IsInterned`

```csharp
namespace System
{
    public sealed class String
    {
        public static string Intern(string str);
        public static string? IsInterned(string str);
    }
}
```

`Intern` ensures one shared reference exists in the CLR intern pool for a given string value
and returns it; subsequent calls with an equal value return the same reference. The `string`
is the immutable ConcreteFlyweight, the intern pool is the FlyweightFactory. Note: interned
strings live for the process lifetime, so do not intern unbounded, dynamic strings.

### `ConcurrentDictionary<TKey,TValue>.GetOrAdd`

```csharp
namespace System.Collections.Concurrent
{
    public class ConcurrentDictionary<TKey, TValue>
    {
        public TValue GetOrAdd(TKey key, Func<TKey, TValue> valueFactory);
    }
}
```

Atomically returns the existing value for `key` or invokes `valueFactory` to create one. Note
`valueFactory` may run more than once under contention, but because flyweights are immutable a
discarded duplicate is harmless.

### `ArrayPool<T>` (the pool sibling)

```csharp
namespace System.Buffers
{
    public abstract class ArrayPool<T>
    {
        public static ArrayPool<T> Shared { get; }
        public abstract T[] Rent(int minimumLength);
        public abstract void Return(T[] array, bool clearArray = false);
    }
}
```

Unlike a Flyweight, a rented array has exactly one owner until `Return`; it is mutable and
reused over time, not shared concurrently read-only.

## Consequences (benefits and liabilities)

| Benefits                                                            | Liabilities                                                          |
| ------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Drastically reduces object count and memory when D << N             | Adds indirection: clients must manage and pass extrinsic state       |
| Shared immutable flyweights are inherently thread-safe to read      | Computing/transferring extrinsic state can cost CPU per operation    |
| Factory centralizes creation and reuse                              | Easy to leak shared mutable state if immutability is not enforced    |
| Composes with Composite (shared leaves) and Singleton (one type)    | Factory cache can grow unbounded and become a memory leak            |
| Maps directly onto BCL sharing (interning, cached comparers)        | Net win only when distinct intrinsic states are few relative to N    |

## Relationship to other patterns

- **Singleton**: a Flyweight with a single distinct intrinsic state collapses to a Singleton;
  factories often store singleton flyweights.
- **Factory Method / Abstract Factory**: the FlyweightFactory IS a factory; it chooses reuse
  over creation.
- **Composite**: Flyweight is frequently combined with Composite so that shared leaf nodes are
  flyweights while composite nodes hold extrinsic structure.
- **State / Strategy**: State and Strategy objects, being context-free and immutable, are often
  implemented as flyweights (one shared instance per state/strategy).
- **Prototype**: an alternative for mass object creation — Prototype copies state, Flyweight
  shares it. Use Prototype when each object needs its own mutable copy.
- **Object Pool**: the mutable, lease/return counterpart (`ArrayPool<T>`); choose it when
  objects must be owned exclusively and mutated, not shared read-only.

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
- Microsoft Learn, `Array.Empty<T>`:
  https://learn.microsoft.com/dotnet/api/system.array.empty

Verified 2026-06-20.
