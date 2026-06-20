# Iterator: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.

## Example 1: Classic GoF Iterator — hand-rolled Aggregate + ConcreteIterator

The textbook shape with explicit `IAggregate`/`IIterator` roles. Two iterators traverse the
same aggregate independently, proving each cursor owns its position. The backing array is hidden.

```csharp
namespace IteratorDemo.Classic;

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
    internal string Get(int i) => _names[i];

    public IIterator<string> CreateIterator() => new NameIterator(this);

    private sealed class NameIterator(NameCollection agg) : IIterator<string>
    {
        private int _index;                           // independent cursor state
        public bool HasNext => _index < agg.Count;
        public string Next() => agg.Get(_index++);
    }
}

public static class Program
{
    public static void Main()
    {
        var names = new NameCollection("Ada", "Linus", "Grace");

        var a = names.CreateIterator();
        var b = names.CreateIterator();
        a.Next();                                     // advance cursor a only

        Console.WriteLine($"a -> {a.Next()}");        // a -> Linus
        Console.WriteLine($"b -> {b.Next()}");        // b -> Ada (independent)

        while (a.HasNext) Console.WriteLine($"a -> {a.Next()}");  // a -> Grace
    }
}

// Expected output:
// a -> Linus
// b -> Ada
// a -> Grace
```

## Example 2: Idiomatic .NET — custom collection implements IEnumerable<T> via yield

A fixed-capacity circular buffer that callers `foreach` over and query with LINQ. `GetEnumerator`
uses `yield return`, so the compiler builds the ConcreteIterator. Demonstrates collection
expressions (`[.. buffer]`) and LINQ working for free once `IEnumerable<T>` is implemented.

```csharp
using System.Collections;

namespace IteratorDemo.Idiomatic;

public sealed class RingBuffer<T>(int capacity) : IEnumerable<T>
{
    private readonly T[] _items = new T[capacity];
    private int _next;
    private int _count;

    public void Add(T item)
    {
        _items[_next] = item;
        _next = (_next + 1) % _items.Length;
        if (_count < _items.Length) _count++;
    }

    public IEnumerator<T> GetEnumerator()
    {
        // walk oldest -> newest; the compiler generates the iterator state machine
        int start = _count == _items.Length ? _next : 0;
        for (int i = 0; i < _count; i++)
            yield return _items[(start + i) % _items.Length];
    }

    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}

public static class Program
{
    public static void Main()
    {
        var buffer = new RingBuffer<int>(3);
        foreach (var n in new[] { 1, 2, 3, 4, 5 }) buffer.Add(n);  // 1,2 overwritten

        foreach (var x in buffer) Console.Write($"{x} ");          // 3 4 5
        Console.WriteLine();

        int[] snapshot = [.. buffer];                              // collection expression
        Console.WriteLine(string.Join(",", snapshot));             // 3,4,5
        Console.WriteLine(buffer.Sum());                           // 12  (LINQ, for free)
    }
}

// Expected output:
// 3 4 5
// 3,4,5
// 12
```

## Example 3: yield deferred execution, yield break, custom tree traversals, external vs internal

Shows deferred execution (side effect fires on enumeration, not on the call), `yield break`,
multiple traversal orders over a custom tree, an infinite generator bounded by `Take`, and
external (`foreach`) vs internal (`List<T>.ForEach`) iteration.

```csharp
namespace IteratorDemo.Yield;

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

public static class Program
{
    // Deferred: "producing" prints only as each element is pulled.
    public static IEnumerable<int> Produce(int max)
    {
        for (int i = 1; i <= max; i++)
        {
            if (i == 4) yield break;     // stop the sequence early
            Console.WriteLine($"producing {i}");
            yield return i;
        }
    }

    public static IEnumerable<long> Naturals()
    {
        long n = 0;
        while (true) yield return n++;   // infinite; safe only because consumers are bounded
    }

    public static void Main()
    {
        var seq = Produce(10);           // nothing printed yet (deferred)
        Console.WriteLine("built");
        foreach (var x in seq) Console.WriteLine($"got {x}");

        //          1
        //         / \
        //        2   3
        var tree = new BinaryTree<int>(1, new BinaryTree<int>(2), new BinaryTree<int>(3));
        Console.WriteLine("in-order: " + string.Join(",", tree.InOrder()));        // 2,1,3
        Console.WriteLine("bfs:      " + string.Join(",", tree.BreadthFirst()));   // 1,2,3

        Console.WriteLine("naturals: " + string.Join(",", Naturals().Take(3)));    // 0,1,2

        // external iteration (client drives) vs internal (collection drives)
        var list = new List<int> { 10, 20 };
        foreach (var x in list) Console.Write($"ext{x} ");   // ext10 ext20
        Console.WriteLine();
        list.ForEach(x => Console.Write($"int{x} "));        // int10 int20
        Console.WriteLine();
    }
}

// Expected output:
// built
// producing 1
// got 1
// producing 2
// got 2
// producing 3
// got 3
// in-order: 2,1,3
// bfs:      1,2,3
// naturals: 0,1,2
// ext10 ext20
// int10 int20
```

## Example 4: IAsyncEnumerable<T> + await foreach — async streams with cancellation

An async iterator yields pages as each completes; the Client consumes with `await foreach`. The
LINQ-style pipeline stays lazy. `[EnumeratorCancellation]` forwards the token from `WithCancellation`.

```csharp
using System.Runtime.CompilerServices;

namespace IteratorDemo.Async;

public static class Program
{
    public static async IAsyncEnumerable<int> FetchPagesAsync(
        int pages, [EnumeratorCancellation] CancellationToken ct = default)
    {
        for (int page = 1; page <= pages; page++)
        {
            await Task.Delay(20, ct);    // simulate async I/O per page
            yield return page * 10;      // stream each result as it arrives
        }
    }

    public static async Task Main()
    {
        using var cts = new CancellationTokenSource();

        await foreach (var value in FetchPagesAsync(3).WithCancellation(cts.Token))
            Console.WriteLine($"received {value}");

        // Compose async streams lazily, then materialize.
        var total = 0;
        await foreach (var value in FetchPagesAsync(4, cts.Token))
            total += value;
        Console.WriteLine($"total {total}");
    }
}

// Expected output:
// received 10
// received 20
// received 30
// total 100
```

## Sources

- DotNetTutorials, Iterator Design Pattern in C#:
  https://dotnettutorials.net/lesson/iterator-design-pattern/
- Microsoft Learn, `System.Collections.Generic.IEnumerable-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1
- Microsoft Learn, `System.Collections.Generic.IAsyncEnumerable-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.iasyncenumerable-1
- Microsoft Learn, `yield` statement:
  https://learn.microsoft.com/dotnet/csharp/language-reference/statements/yield
- Microsoft Learn, `foreach` statement:
  https://learn.microsoft.com/dotnet/csharp/language-reference/statements/iteration-statements

Verified 2026-06-20.
