# Iterator: Participants, Structure, and API Surface

## Intent

Provide a way to access the elements of an aggregate object sequentially without exposing its
underlying representation. The aggregate decides which iterator to hand out; the iterator owns
the traversal state, so multiple cursors can walk the same aggregate independently.

## Participants and responsibilities

- **Iterator** — defines the interface for accessing and traversing elements. In .NET this is
  `IEnumerator<T>`: `MoveNext()` advances and reports whether an element exists; `Current`
  returns the element at the current position; `Reset()` returns to before-the-first position
  (optional, usually unsupported); `Dispose()` releases resources.
- **ConcreteIterator** — implements the Iterator interface and keeps track of the current
  position in the traversal. With `yield`, the C# compiler generates this class for you.
- **Aggregate** — defines the interface for creating an Iterator object. In .NET this is
  `IEnumerable<T>` with its single `GetEnumerator()` method.
- **ConcreteAggregate** — implements the Aggregate creation interface to return an instance of
  the proper ConcreteIterator (your collection class).
- **Client** — holds the Aggregate and Iterator interfaces and drives traversal. `foreach` is
  the language-provided Client.

## Text UML / ASCII class diagram

```
        +---------------------+            +-----------------------+
        |   IEnumerable<T>    |            |     IEnumerator<T>    |
        |  (Aggregate)        |            |     (Iterator)        |
        +---------------------+            +-----------------------+
        | + GetEnumerator()   |----------->| + MoveNext() : bool   |
        +----------+----------+   creates  | + Current   : T       |
                   ^                        | + Reset()            |
                   | implements             | + Dispose()          |
        +----------+----------+            +-----------+-----------+
        |  MyCollection<T>    |                        ^
        |  (ConcreteAggregate)|                        | implements
        +---------------------+            +-----------+-----------+
        | - items : T[]       |            |  <compiler-generated> |
        | + GetEnumerator()   |----------->|  (ConcreteIterator)   |
        +---------------------+            | - state, current      |
                   ^                        +-----------------------+
                   |
            uses   |
        +----------+----------+
        |       foreach       |   (Client: GetEnumerator + while(MoveNext) + Dispose)
        +---------------------+
```

## How `foreach` lowers (the Client mechanics)

The compiler rewrites `foreach (var x in source) Body(x);` roughly as:

```csharp
var e = source.GetEnumerator();
try
{
    while (e.MoveNext())
    {
        var x = e.Current;
        Body(x);
    }
}
finally
{
    (e as IDisposable)?.Dispose();   // generic IEnumerator<T> is always IDisposable
}
```

`foreach` binds by pattern (duck typing): the source needs a public `GetEnumerator()` returning a
type with a `bool MoveNext()` and a `Current` property. Implementing `IEnumerable<T>` is the
standard way to satisfy this and also unlock LINQ and collection expressions.

## BCL / framework API surface

```csharp
namespace System.Collections.Generic
{
    public interface IEnumerable<out T> : IEnumerable
    {
        IEnumerator<T> GetEnumerator();
    }

    public interface IEnumerator<out T> : IEnumerator, IDisposable
    {
        T Current { get; }
        // inherited from IEnumerator:
        // bool MoveNext();
        // void Reset();
        // object? Current { get; }
    }

    public interface IAsyncEnumerable<out T>
    {
        IAsyncEnumerator<T> GetAsyncEnumerator(CancellationToken cancellationToken = default);
    }

    public interface IAsyncEnumerator<out T> : IAsyncDisposable
    {
        T Current { get; }
        ValueTask<bool> MoveNextAsync();
    }
}

namespace System.Collections
{
    public interface IEnumerable { IEnumerator GetEnumerator(); }

    public interface IEnumerator
    {
        bool MoveNext();
        object? Current { get; }
        void Reset();
    }
}
```

Key facts:

- `IEnumerator<T>` extends `IDisposable`; the non-generic `IEnumerator` does not. `foreach`
  disposes the generic one unconditionally.
- `yield return`/`yield break` may appear only in a method/accessor whose return type is
  `IEnumerable<T>`, `IEnumerator<T>`, `IAsyncEnumerable<T>`, `IAsyncEnumerator<T>` (or the
  non-generic equivalents). The compiler synthesizes the ConcreteIterator state machine.
- `Reset()` on a `yield`-generated iterator throws `NotSupportedException`. Treat enumerators
  as forward-only, single-pass.
- `[EnumeratorCancellation]` (on a `CancellationToken` parameter of an async iterator) forwards
  the token passed to `GetAsyncEnumerator` / `await foreach (... .WithCancellation(ct))`.

## Consequences (benefits and liabilities)

| Benefit                                                        | Liability                                                          |
| ------------------------------------------------------------- | ----------------------------------------------------------------- |
| Hides the aggregate's representation from clients             | An extra object (the iterator) per traversal allocates            |
| Supports multiple, independent, simultaneous traversals       | Deferred execution surprises: side effects fire on enumeration    |
| Enables lazy / infinite / on-demand sequences                 | Re-enumerating a deferred source re-runs the whole pipeline       |
| Uniform `foreach`/LINQ interface across all collections       | `Reset()` is generally unsupported; forward-only only             |
| Decouples traversal algorithm from the collection             | Manual `MoveNext` loops must dispose the enumerator themselves     |

## Relationship to other patterns

- **Composite** — Iterator is the standard way to traverse a Composite tree; a `yield`-based
  `GetEnumerator()` flattens the tree (pre/in/post/breadth-first) lazily.
- **Visitor** — Iterator provides element access; Visitor defines the operation applied to each
  element. They compose: iterate the structure, visit each node.
- **Factory Method** — `GetEnumerator()`/`CreateIterator()` is a Factory Method: the aggregate
  decides which ConcreteIterator to instantiate.
- **Memento** — an external iterator's position can be captured/restored as a memento.

## External vs internal iteration

- **External** (`foreach`, raw `IEnumerator<T>`): the client controls advancement; supports
  early exit, peeking, interleaving multiple sequences.
- **Internal** (`List<T>.ForEach`, `Array.ForEach`, LINQ terminal operators): the collection
  controls the loop and the client supplies a delegate. Simpler call site, less control.

## Sources

- DotNetTutorials, Iterator Design Pattern in C#:
  https://dotnettutorials.net/lesson/iterator-design-pattern/
- Microsoft Learn, `System.Collections.Generic.IEnumerable-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1
- Microsoft Learn, `System.Collections.Generic.IEnumerator-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerator-1
- Microsoft Learn, `System.Collections.Generic.IAsyncEnumerable-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.iasyncenumerable-1
- Microsoft Learn, `yield` statement:
  https://learn.microsoft.com/dotnet/csharp/language-reference/statements/yield
- Microsoft Learn, `foreach` statement:
  https://learn.microsoft.com/dotnet/csharp/language-reference/statements/iteration-statements

Verified 2026-06-20.
