# Liskov Substitution Principle: Formal Structure

LSP is a constraint on the inheritance/realization relationship, not a class layout. This
file states the formal definition, the behavioral-subtyping rules, a text diagram, the
consequences table, relationships to other principles, and the BCL API surface that
encodes (and sometimes violates) the principle.

## Formal definition

Barbara Liskov (1987 keynote; formalized with Jeannette Wing, 1994):

> Let q(x) be a property provable about objects x of type T. Then q(y) should be true for
> objects y of type S where S is a subtype of T.

Plain form: **if S is a subtype of T, an S can be substituted for a T anywhere a T is
expected, without changing the correctness of the program.** This is "behavioral
subtyping" — substitutability of BEHAVIOR, not merely of method signatures (which the
compiler already enforces).

## The behavioral contract (the four rules)

A subtype `S : T` must obey all four for every overridden/implemented member:

| Rule                         | Direction allowed                          | Violation example                                   |
| ---------------------------- | ------------------------------------------ | --------------------------------------------------- |
| Preconditions                | May be WEAKENED (accept more), never strengthened | Override adds a stricter range/null/type check |
| Postconditions               | May be STRENGTHENED (guarantee more), never weakened | Override returns null where base never did     |
| Invariants                   | Must be PRESERVED                          | Mutable `Square` couples `Width`/`Height`           |
| Exceptions (history rule)    | Must throw only what the base contract allowed (no NEW types) | Override throws `NotSupportedException` |

Two further classical constraints from Liskov/Wing:

- **History constraint:** a subtype must not allow state changes the base type forbids
  (e.g. a mutable subtype of an immutable base lets clients mutate through the base
  reference in ways the base never permitted).
- **No new methods that break substitutability through the base view:** adding members is
  fine; changing the meaning of inherited ones is not.

## Text structure diagram

```
            +---------------------------+
            |   Base (contract owner)   |
            |---------------------------|
            | + Op(in args) : result    |   preconditions on args
            |                           |   postconditions on result
            |   invariants over state   |
            +-------------▲-------------+
                          | : Base   (realization / generalization)
          +---------------+----------------+
          |                                |
+---------+----------+          +----------+-----------+
|  SubtypeA          |          |  SubtypeB            |
|--------------------|          |----------------------|
| override Op(...)   |          | override Op(...)     |
| KEEPS the contract |          | KEEPS the contract   |
+--------------------+          +----------------------+

   Client  ----uses---->  Base reference  (NO `is`/`as` needed)
   Substitutability holds <=> client stays correct for A and B alike.
```

When a client needs `if (x is SubtypeA)` to remain correct, the diagram's promise is
broken and LSP is violated.

## Consequences

| Benefit                                                        | Liability / cost                                              |
| ------------------------------------------------------------- | ------------------------------------------------------------- |
| Polymorphism is SAFE: base-typed code works for all subtypes  | Forces honest hierarchies; some tempting "is-a" relations fail (Square/Rectangle) |
| Enables Open/Closed: new subtypes extend without editing callers | May require splitting interfaces (more types) to keep subtypes honest |
| Eliminates type-checking (`is`/`switch on type`) in clients   | Demands up-front thought about contracts, not just signatures |
| Makes patterns relying on substitution (Strategy, State, Template Method, Decorator) reliable | Catching violations needs reasoning or contract tests; the compiler won't |
| Capability flags / segregated interfaces document real abilities | Capability flags add branching at call sites (`if (stream.CanSeek)`) |

## Relationship to other SOLID principles and patterns

- **Open/Closed (OCP):** LSP is what makes OCP work. You extend by adding substitutable
  subtypes; if a subtype is not substitutable, "extension" silently breaks existing
  callers, defeating OCP.
- **Interface Segregation (ISP):** the standard cure for a throwing override. If a base is
  too wide for some subtypes, split it so each subtype implements only the slice it can
  honor (Bird vs IFlyingBird; IReadOnlyList<T> vs IList<T>).
- **Dependency Inversion (DIP):** clients depend on the base abstraction; LSP guarantees
  that any concrete substituted in still satisfies the abstraction's contract.
- **Composition over inheritance:** when an "is-a" fails the LSP test, model it as
  "has-a" — the subtype holds the would-be base and exposes only honest behavior.
- **Strategy / State / Template Method / Decorator:** all depend on substituting one
  implementation for another behind a base type; each silently corrupts if a participant
  violates LSP.

## C# / BCL API surface that encodes or violates LSP

### Variance keywords (the type-system form of LSP)

```csharp
public interface IEnumerable<out T> : IEnumerable { /* producer: covariant */ }
public interface IComparer<in T>   { int Compare(T? x, T? y); }   // consumer: contravariant
public delegate TResult Func<in T, out TResult>(T arg);            // both
```

- `out T` (covariance): `IEnumerable<Cat>` is substitutable for `IEnumerable<Animal>`.
- `in T` (contravariance): `IComparer<Animal>` is substitutable for `IComparer<Cat>`.
- Allowed only where it is provably safe: `out` for output positions, `in` for input
  positions. The compiler rejects unsafe variance, enforcing LSP at the type level.

### Capability-flag pattern (the BCL's LSP mitigation)

```csharp
public abstract class Stream : IDisposable, IAsyncDisposable
{
    public abstract bool CanRead  { get; }
    public abstract bool CanSeek  { get; }   // false on NetworkStream etc.
    public abstract bool CanWrite { get; }
    public abstract long Seek(long offset, SeekOrigin origin);   // throws if !CanSeek
}

public interface ICollection<T> : IEnumerable<T>
{
    bool IsReadOnly { get; }            // false on List<T>, true on ReadOnlyCollection<T>
    void Add(T item);                  // throws NotSupportedException when IsReadOnly
}

public interface IList : ICollection
{
    bool IsFixedSize { get; }          // true on arrays viewed as IList
}
```

Capability flags let a single wide base contract serve subtypes of differing ability:
the caller queries the flag (`if (stream.CanSeek)`) instead of assuming the base method
always works. This is the pragmatic, documented alternative to a hard LSP violation.

### The unavoidable BCL violations (know them, don't copy them)

- `Array` as `IList<T>`: `Add`/`Remove`/`Clear`/`Insert` throw `NotSupportedException`;
  signalled by `IList.IsFixedSize == true` and `ICollection<T>.IsReadOnly == true`.
- Non-seekable `Stream` subtypes: `Seek`/`Position` throw; signalled by `CanSeek == false`.
- `ReadOnlyCollection<T>` implementing `IList<T>`: mutators throw; signalled by
  `IsReadOnly == true`. Prefer exposing `IReadOnlyList<T>` so the methods are not even
  visible.

## Sources

- https://dotnettutorials.net/lesson/liskov-substitution-principle/
- https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/
- https://learn.microsoft.com/en-us/dotnet/api/system.io.stream.canseek
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1
- https://learn.microsoft.com/en-us/dotnet/api/system.notsupportedexception

Verified 2026-06-20.
