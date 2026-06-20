# Iterator: Anti-patterns

Each entry: the symptom, the WRONG code, why it fails in C#/.NET, and the FIX.

## 1. Leaking the backing collection just so callers can loop

**Symptom:** A property returns the internal `List<T>`/array so clients can `foreach`, which also
lets them mutate the aggregate's private state.

WRONG:

```csharp
public sealed class Playlist
{
    private readonly List<string> _songs = [];
    public List<string> Songs => _songs;     // callers can Add/Clear/reorder behind your back
    public void Add(string song) => _songs.Add(song);
}

// elsewhere:
playlist.Songs.Clear();                       // wrecks the aggregate; nothing stops it
```

**Why it fails in .NET:** exposing the mutable field defeats the Iterator pattern's intent —
"without exposing its underlying representation." The list's identity and mutation API escape.

FIX — expose `IEnumerable<T>` (or `IReadOnlyList<T>`) so the representation stays encapsulated:

```csharp
public sealed class Playlist
{
    private readonly List<string> _songs = [];
    public IEnumerable<string> Songs => _songs;   // iterate, but cannot mutate
    public void Add(string song) => _songs.Add(song);
}
```

## 2. Hand-rolling a MoveNext/Current state machine

**Symptom:** Pages of `_index`, `MoveNext`, `Current`, and `Reset` written by hand for a simple
forward traversal — easy to get the off-by-one and disposal wrong.

WRONG:

```csharp
public sealed class IntList : IEnumerable<int>
{
    private readonly int[] _data;
    public IntList(int[] data) => _data = data;

    public IEnumerator<int> GetEnumerator() => new Cursor(_data);
    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() => GetEnumerator();

    private sealed class Cursor(int[] data) : IEnumerator<int>
    {
        private int _i = 0;                      // bug: Current is valid before MoveNext
        public int Current => data[_i];          // off-by-one vs the contract
        object System.Collections.IEnumerator.Current => Current!;
        public bool MoveNext() => ++_i < data.Length;
        public void Reset() => _i = 0;
        public void Dispose() { }
    }
}
```

**Why it fails in .NET:** the `IEnumerator<T>` contract says `Current` is undefined until the
first `MoveNext()`, and the cursor must start *before* index 0. Hand-written state machines
routinely violate this and skip the first or read past the last element.

FIX — let the compiler generate the iterator with `yield return`:

```csharp
public sealed class IntList(int[] data) : IEnumerable<int>
{
    public IEnumerator<int> GetEnumerator()
    {
        foreach (var x in data) yield return x;   // correct contract, for free
    }
    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() => GetEnumerator();
}
```

## 3. Putting validation inside a deferred iterator method

**Symptom:** Argument checks live in a `yield`-based method, so they do not run when the method is
called — only later, on enumeration, far from the offending call site.

WRONG:

```csharp
public static IEnumerable<int> Window(int[] src, int size)
{
    if (size <= 0)                              // does NOT run at call time (deferred)
        throw new ArgumentOutOfRangeException(nameof(size));
    for (int i = 0; i + size <= src.Length; i++)
        yield return src[i];
}

var q = Window(data, 0);                        // no exception here — surprising
foreach (var x in q) { }                        // exception thrown only now
```

**Why it fails in .NET:** the body of an iterator method does not execute until the first
`MoveNext()`. Eager validation is silently deferred, so bad arguments surface late.

FIX — validate eagerly in a wrapper, delegate iteration to a private iterator method:

```csharp
public static IEnumerable<int> Window(int[] src, int size)
{
    ArgumentNullException.ThrowIfNull(src);
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(size);   // runs at call time
    return Iterate(src, size);

    static IEnumerable<int> Iterate(int[] src, int size)
    {
        for (int i = 0; i + size <= src.Length; i++)
            yield return src[i];
    }
}
```

## 4. Re-enumerating an expensive or side-effecting deferred sequence

**Symptom:** The same `IEnumerable<T>` query is iterated multiple times; each pass re-runs the
whole pipeline (re-hits the DB, re-reads the file, re-fires side effects).

WRONG:

```csharp
IEnumerable<int> Load() { Console.WriteLine("querying"); return ExpensiveQuery(); }

var results = Load();                            // (returns a deferred query)
if (results.Any())                              // enumerates once -> "querying"
    Console.WriteLine($"count {results.Count()}"); // enumerates AGAIN -> "querying"
```

**Why it fails in .NET:** LINQ/`yield` sequences are deferred and re-executed on every
enumeration. `Any()` then `Count()` walks the source twice.

FIX — materialize once when you need multiple passes:

```csharp
var results = Load().ToList();                   // enumerate exactly once
if (results.Count > 0)
    Console.WriteLine($"count {results.Count}"); // no re-query
```

## 5. Calling Reset() to restart a traversal

**Symptom:** Code calls `enumerator.Reset()` to walk a sequence again.

WRONG:

```csharp
var e = source.GetEnumerator();
while (e.MoveNext()) Process(e.Current);
e.Reset();                                       // throws on yield-generated iterators
while (e.MoveNext()) ProcessAgain(e.Current);
```

**Why it fails in .NET:** `Reset()` is optional and almost never implemented — every
`yield`-generated iterator and most BCL enumerators throw `NotSupportedException`. Enumerators
are forward-only, single-pass.

FIX — get a fresh enumerator (or just `foreach` twice over the `IEnumerable<T>`):

```csharp
foreach (var x in source) Process(x);
foreach (var x in source) ProcessAgain(x);       // a new enumerator each time
```

## 6. Manually advancing an enumerator without disposing it

**Symptom:** A `while (e.MoveNext())` loop over a manually obtained enumerator never disposes it,
leaking the underlying resource (file handle, DB reader) the iterator may hold.

WRONG:

```csharp
var e = File.ReadLines(path).GetEnumerator();
while (e.MoveNext())
    Console.WriteLine(e.Current);                // enumerator never disposed
```

**Why it fails in .NET:** `IEnumerator<T>` is `IDisposable`; iterators backing I/O release their
handle in `Dispose()`. `foreach` disposes automatically, but a manual loop does not.

FIX — use `foreach` (which disposes in a `finally`), or wrap the enumerator in `using`:

```csharp
foreach (var line in File.ReadLines(path))       // disposes automatically
    Console.WriteLine(line);

// or, if you must drive it manually:
using var e = File.ReadLines(path).GetEnumerator();
while (e.MoveNext()) Console.WriteLine(e.Current);
```

## 7. Unbounded consumption of an infinite iterator

**Symptom:** A `foreach` over an infinite generator with no break/`Take`, hanging forever.

WRONG:

```csharp
IEnumerable<long> Naturals() { long n = 0; while (true) yield return n++; }

foreach (var n in Naturals())                    // never terminates
    Console.WriteLine(n);
```

**Why it fails in .NET:** the producer is deliberately infinite; only a bounded consumer stops it.
An unbounded `foreach` loops until the process is killed.

FIX — bound the consumer with `Take`, `TakeWhile`, or an explicit `break`:

```csharp
foreach (var n in Naturals().Take(5))            // 0,1,2,3,4
    Console.WriteLine(n);
```

## 8. Blocking on async data instead of using IAsyncEnumerable<T>

**Symptom:** An iterator does synchronous-over-async work (`.Result`/`.Wait()`) to yield elements
that require I/O, risking deadlocks and starving the thread pool.

WRONG:

```csharp
public static IEnumerable<string> ReadAll(HttpClient http, string[] urls)
{
    foreach (var url in urls)
        yield return http.GetStringAsync(url).Result;   // blocks; deadlock risk
}
```

**Why it fails in .NET:** `yield return` cannot `await`, so callers block a thread per element and
can deadlock in contexts with a synchronization context. There is no streaming back-pressure.

FIX — make it an async iterator returning `IAsyncEnumerable<T>`, consumed with `await foreach`:

```csharp
public static async IAsyncEnumerable<string> ReadAllAsync(
    HttpClient http, string[] urls,
    [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken ct = default)
{
    foreach (var url in urls)
        yield return await http.GetStringAsync(url, ct);
}

// await foreach (var body in ReadAllAsync(http, urls, ct)) { ... }
```

## Sources

- DotNetTutorials, Iterator Design Pattern in C#:
  https://dotnettutorials.net/lesson/iterator-design-pattern/
- Microsoft Learn, `yield` statement:
  https://learn.microsoft.com/dotnet/csharp/language-reference/statements/yield
- Microsoft Learn, `System.Collections.Generic.IEnumerator-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerator-1
- Microsoft Learn, `System.Collections.Generic.IAsyncEnumerable-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.iasyncenumerable-1
- Microsoft Learn, `foreach` statement:
  https://learn.microsoft.com/dotnet/csharp/language-reference/statements/iteration-statements

Verified 2026-06-20.
