---
name: dotnet-pattern-behavioral-iterator
description: >
  Use when you need to walk the elements of a collection one at a time without exposing
  how the collection stores them, e.g. "I have a custom collection and I want callers to
  foreach over it" or "I want to expose a sequence lazily so elements are computed on
  demand" or "how do I let multiple cursors traverse the same data independently".
  Prevents leaking the backing array/list/tree out of an aggregate just so callers can
  loop, and prevents hand-rolling an index-and-bounds loop when yield return or
  IEnumerable<T> already gives you a correct, lazy iterator.
  Covers the Iterator pattern (Iterator/ConcreteIterator/Aggregate/ConcreteAggregate),
  the idiomatic .NET form (IEnumerable<T>/IEnumerator<T> with MoveNext/Current/Reset and
  foreach), yield return / yield break compiler-generated iterators with deferred
  execution, custom iterators over a custom collection, IAsyncEnumerable<T> with
  await foreach, and external vs internal iteration and the relation to LINQ.
  Targets C# 13 / .NET 10.
  Keywords: iterator pattern, cursor, enumerator, traverse a collection, sequential
  access, IEnumerable, IEnumerator, MoveNext Current Reset, foreach, yield return,
  yield break, deferred execution, lazy sequence, lazy evaluation, custom collection
  iteration, IAsyncEnumerable, await foreach, async stream, external vs internal
  iteration, how do I make my class foreachable, how do I expose elements without
  exposing the list, how do I generate a sequence on demand.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Iterator Design Pattern

Provide a way to access the elements of an aggregate object sequentially without exposing
its underlying representation.

## Quick Reference

| GoF role          | C# construct                                                       |
| ----------------- | ----------------------------------------------------------------- |
| Iterator          | `interface IEnumerator<out T>` (`MoveNext`, `Current`, `Reset`)    |
| ConcreteIterator  | the type returned by `GetEnumerator()` (often compiler-generated) |
| Aggregate         | `interface IEnumerable<out T>` (declares `GetEnumerator()`)        |
| ConcreteAggregate | your collection class implementing `IEnumerable<T>`               |
| Client            | code that uses `foreach` / LINQ over the aggregate                 |

| Use when                                                       | Avoid when                                                    |
| -------------------------------------------------------------- | ------------------------------------------------------------- |
| Callers must traverse a collection without seeing its storage  | Callers genuinely need random/indexed access (`IReadOnlyList`)|
| You want lazy/deferred, on-demand element production           | The whole result is needed eagerly anyway and is small        |
| Several independent cursors must walk the same data at once    | A single pass with a plain `for` loop already reads clearly   |
| The sequence is infinite or computed (not stored)              | You only ever expose an already-public array/list             |

## Decision Tree

```
Should I use the Iterator pattern here?
|
+-- Do callers need to visit elements one by one?
|     NO  -> expose IReadOnlyList<T>/indexer for random access instead. Stop.
|     YES -> continue
|
+-- Do I want to hide HOW elements are stored or computed?
|     NO  -> if the backing list is already public, callers can foreach it directly.
|     YES -> continue
|
+-- Am I implementing iteration over a CUSTOM collection or a generated sequence?
      CUSTOM COLLECTION -> implement IEnumerable<T>; return an iterator from GetEnumerator().
      GENERATED/LAZY    -> write an iterator method using `yield return` (compiler builds it).
      ASYNC (I/O, paged) -> return IAsyncEnumerable<T> with `yield return`; consume via await foreach.
```

```
External vs internal iteration?
|
+-- Client controls the advance (calls MoveNext / writes the foreach)?  -> EXTERNAL (foreach, IEnumerator).
+-- Collection controls the loop, client passes an action/predicate?    -> INTERNAL (List<T>.ForEach, LINQ).
```

The giveaway for Iterator in .NET: you do NOT hand-write `MoveNext`/`Current` — `yield return`
generates the ConcreteIterator for you, and `foreach` is the Client that drives it.

## Structure

- **Iterator** -> `IEnumerator<T>`: declares `bool MoveNext()`, `T Current`, and `void Reset()`
  (plus `IDisposable`). One cursor over the sequence.
- **ConcreteIterator** -> the state machine returned by `GetEnumerator()`. With `yield`, the
  C# compiler emits this hidden class; you never write it by hand.
- **Aggregate** -> `IEnumerable<T>`: declares `IEnumerator<T> GetEnumerator()`. The thing
  `foreach` binds against (the contract is duck-typed: any type with `GetEnumerator()` works).
- **ConcreteAggregate** -> your collection that implements `IEnumerable<T>`.
- **Client** -> uses `foreach`/LINQ; never touches the backing store directly.

## Patterns

### 1. Classic GoF Iterator (hand-rolled Aggregate + Iterator)

The textbook shape: an Aggregate exposes a `CreateIterator()` factory; a ConcreteIterator holds
its own cursor (`_index`) so multiple iterators can traverse the same aggregate independently.
The backing array is never exposed.

```csharp
public interface IIterator<out T>
{
    bool HasNext { get; }
    T Next();
}

public interface IAggregate<out T>
{
    IIterator<T> CreateIterator();
}

public sealed class NameCollection : IAggregate<string>
{
    private readonly string[] _names;                 // hidden representation
    public NameCollection(params string[] names) => _names = names;

    internal int Count => _names.Length;
    internal string this[int i] => _names[i];

    public IIterator<string> CreateIterator() => new NameIterator(this);

    private sealed class NameIterator(NameCollection agg) : IIterator<string>
    {
        private int _index;                            // each cursor owns its position
        public bool HasNext => _index < agg.Count;
        public string Next() => agg[_index++];
    }
}
```

```csharp
var names = new NameCollection("Ada", "Linus", "Grace");
var it = names.CreateIterator();
while (it.HasNext)
    Console.WriteLine(it.Next());   // Ada / Linus / Grace — array never exposed
```

### 2. Idiomatic .NET: implement `IEnumerable<T>` so callers `foreach`

In .NET, ALWAYS implement the BCL contracts instead of inventing `IIterator`/`IAggregate`:
`IEnumerable<T>` is the Aggregate and `IEnumerator<T>` is the Iterator. Implementing them makes
your type work with `foreach`, LINQ, collection expressions, and `await foreach` (async variant).
The simplest correct body is a `yield`-based `GetEnumerator()`.

```csharp
using System.Collections;
using System.Collections.Generic;

public sealed class RingBuffer<T>(int capacity) : IEnumerable<T>
{
    private readonly T[] _items = new T[capacity];
    private int _count;

    public void Add(T item) => _items[_count++ % _items.Length] = item;

    // ConcreteAggregate.GetEnumerator() — the compiler builds the ConcreteIterator.
    public IEnumerator<T> GetEnumerator()
    {
        for (int i = 0; i < _count; i++)
            yield return _items[i];
    }

    // Non-generic interface delegates to the generic one.
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}
// foreach (var x in buffer) { ... }   // works; LINQ works; [.. buffer] works
```

### 3. `yield return` / `yield break` — compiler-generated iterators, deferred execution

`yield return` turns an ordinary method into an iterator: the compiler generates a hidden
`IEnumerator<T>` state machine implementing `MoveNext`/`Current`. Execution is DEFERRED — the
body runs only as `foreach` pulls each element, pausing at every `yield return`. `yield break`
ends the sequence early. This is the modern, preferred way to implement custom iteration.

```csharp
public static IEnumerable<int> CountTo(int max)
{
    Console.WriteLine("start");      // does NOT run until the first MoveNext
    for (int i = 1; i <= max; i++)
    {
        if (i > 100) yield break;    // ends the sequence
        yield return i;              // pause here; resume on next MoveNext
    }
}

public static IEnumerable<long> Naturals()   // infinite — only lazy iteration makes this safe
{
    long n = 0;
    while (true) yield return n++;
}
// Naturals().Take(3) -> 0, 1, 2   (Take stops pulling; the producer never overruns)
```

Deferred execution means side effects fire on enumeration, not on the call. `var q = CountTo(3);`
prints nothing; the first `foreach`/`MoveNext` prints `start`. Re-enumerating re-runs the body.

### 4. Custom iterators over a custom collection (multiple traversal orders)

A single collection can expose several iterators — one per traversal order — each as a separate
`IEnumerable<T>`-returning member. Here a binary tree offers in-order and breadth-first walks.

```csharp
public sealed class BinaryTree<T>(T value, BinaryTree<T>? left = null, BinaryTree<T>? right = null)
{
    public T Value { get; } = value;
    public BinaryTree<T>? Left { get; } = left;
    public BinaryTree<T>? Right { get; } = right;

    public IEnumerable<T> InOrder()
    {
        if (Left is not null)  foreach (var v in Left.InOrder())  yield return v;
        yield return Value;
        if (Right is not null) foreach (var v in Right.InOrder()) yield return v;
    }

    public IEnumerable<T> BreadthFirst()
    {
        var queue = new Queue<BinaryTree<T>>();
        queue.Enqueue(this);
        while (queue.Count > 0)
        {
            var node = queue.Dequeue();
            yield return node.Value;
            if (node.Left  is not null) queue.Enqueue(node.Left);
            if (node.Right is not null) queue.Enqueue(node.Right);
        }
    }
}
```

### 5. `IAsyncEnumerable<T>` + `await foreach` — async streams

When producing each element requires `await` (paging an API, reading a stream), return
`IAsyncEnumerable<T>` and `yield return` inside an `async` iterator. The Client consumes it with
`await foreach`. ALWAYS thread a `CancellationToken` via `[EnumeratorCancellation]`.

```csharp
using System.Runtime.CompilerServices;

public static async IAsyncEnumerable<int> FetchPagesAsync(
    int pages, [EnumeratorCancellation] CancellationToken ct = default)
{
    for (int page = 1; page <= pages; page++)
    {
        await Task.Delay(50, ct);          // simulate async I/O per page
        yield return page;                 // stream each result as it arrives
    }
}

// await foreach (var page in FetchPagesAsync(3, ct)) Console.WriteLine(page);
```

### 6. External vs internal iteration, and the relation to LINQ

- **External iteration**: the client drives the loop and decides when to advance — `foreach`,
  or calling `MoveNext()` directly. You can stop early, peek, or interleave sources.
- **Internal iteration**: the collection runs the loop; the client only supplies an action or
  predicate — `List<T>.ForEach(Action<T>)`, `Array.ForEach`.

LINQ is Iterator-pattern composition: every operator (`Where`, `Select`, `Take`) is itself a
deferred `yield`-style iterator that wraps the previous `IEnumerable<T>`. Nothing executes until
a terminal operation (`foreach`, `ToList`, `Count`, `First`) pulls elements through the chain.

```csharp
var first3Evens = Naturals().Where(n => n % 2 == 0).Select(n => n * 10).Take(3);
// deferred: builds a pipeline of iterators; runs only when enumerated
foreach (var x in first3Evens) Console.WriteLine(x);   // 0, 20, 40
```

## .NET in the wild

- **`IEnumerable<T>` / `IEnumerator<T>`**: the BCL's canonical Iterator pattern. Every collection
  (`List<T>`, `Dictionary<,>`, `HashSet<T>`, arrays) is a ConcreteAggregate; its `GetEnumerator()`
  returns the ConcreteIterator that `foreach` drives via `MoveNext`/`Current`.
- **`foreach`**: the language-level Client of the pattern. The compiler lowers it to
  `GetEnumerator()` + a `while (MoveNext())` loop + `Dispose()` in a `finally`.
- **`yield return` / `yield break`**: compiler-generated ConcreteIterators — the state machine
  is emitted for you. Used throughout the BCL (e.g. `Enumerable.Range`, `Directory.EnumerateFiles`).
- **LINQ deferred execution**: `System.Linq.Enumerable` operators are lazy iterators chained
  together; the query is an Iterator pipeline that runs only on enumeration.
- **`IAsyncEnumerable<T>` (`await foreach`)**: the async Iterator. EF Core's
  `DbSet<T>.AsAsyncEnumerable()` / `ToAsyncEnumerable()` and channels stream results this way.

## Anti-patterns (summary)

- NEVER expose the backing `List<T>`/array (returning the mutable field) just so callers can loop
  — return `IEnumerable<T>` (or `IReadOnlyList<T>`) so the representation stays hidden.
- NEVER hand-write a `MoveNext`/`Current`/`Reset` state machine when a `yield return` method (or
  delegating to the backing collection's enumerator) produces a correct one for free.
- NEVER do real work eagerly inside an iterator method and assume it ran — `yield`-based methods
  are deferred; the body does not execute until enumerated. Put argument validation in a separate
  non-iterator wrapper method that calls the iterator.
- NEVER enumerate the same deferred `IEnumerable<T>` repeatedly when the source is expensive or
  has side effects — each `foreach` re-runs the pipeline. Materialize once with `ToList()`.
- NEVER rely on `IEnumerator<T>.Reset()` — most iterators (including all `yield`-generated ones)
  throw `NotSupportedException`; get a fresh enumerator instead.
- NEVER forget to `Dispose()` an enumerator you advance manually — `foreach` does it for you;
  a manual `while (MoveNext())` loop must dispose (use `using`).
- NEVER make an iterator infinite without a bounded consumer (`Take`, a break condition); an
  unbounded `foreach` over `Naturals()` never terminates.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-structural-composite` — Iterator (`yield`) is how callers traverse the tree a
  Composite builds.
- `dotnet-pattern-behavioral-visitor` — adds operations over a structure; Iterator gives access
  to the elements, Visitor defines what to do with each.
- `dotnet-pattern-core-overview` — the catalog and how the behavioral patterns relate.

## Sources

- DotNetTutorials, Iterator Design Pattern in C#:
  https://dotnettutorials.net/lesson/iterator-design-pattern/
- Microsoft Learn, `System.Collections.Generic.IEnumerable-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1
- Microsoft Learn, `System.Collections.Generic.IEnumerator-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerator-1
- Microsoft Learn, `yield` statement:
  https://learn.microsoft.com/dotnet/csharp/language-reference/statements/yield
- Microsoft Learn, `System.Collections.Generic.IAsyncEnumerable-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.iasyncenumerable-1
- Microsoft Learn, `foreach` statement:
  https://learn.microsoft.com/dotnet/csharp/language-reference/statements/iteration-statements

Verified 2026-06-20.
