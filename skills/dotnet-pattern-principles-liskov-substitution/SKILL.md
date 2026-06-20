---
name: dotnet-pattern-principles-liskov-substitution
description: >
  Use when a subclass overrides a base member in a way that surprises callers who hold
  a base reference, or when you catch yourself saying "this derived type can't really do
  what the base promises so I throw NotSupportedException / leave it empty / change the
  meaning of the property". Also use when a Square breaks code that sets width and height
  independently, when an override tightens what inputs it accepts or weakens what it
  guarantees, or when an `is`/`as`/`GetType` check exists only to special-case one subtype.
  Prevents the classic LSP smells: the Rectangle/Square trap, the throwing override, and
  strengthened preconditions / weakened postconditions / broken invariants.
  Covers the Barbara Liskov definition, the behavioral subtyping contract (preconditions,
  postconditions, invariants, no-new-exceptions), covariance/contravariance in C#, and
  refactoring a bad hierarchy toward composition or interface segregation. Targets C# 13 / .NET 10.
  Keywords: Liskov substitution principle, LSP, the L in SOLID, behavioral subtyping,
  subtype substitutability, Rectangle Square problem, NotSupportedException override,
  override throws exception, strengthen precondition, weaken postcondition, preserve invariant,
  covariance contravariance, base reference must work with derived, why does my subclass break callers,
  is this a real is-a relationship, prefer composition over a broken inheritance hierarchy.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Liskov Substitution Principle

Subtypes must be substitutable for their base types: any code that works with a base reference must keep working, unchanged, when given any derived instance.

## Quick Reference

| Concept                  | Meaning                                                              | C# manifestation                                              |
| ------------------------ | ------------------------------------------------------------------- | ------------------------------------------------------------ |
| Substitutability         | A `Base b = new Derived();` must behave correctly everywhere `b` is used | Override keeps the base method's promise                  |
| Precondition (input)     | What the caller must satisfy before calling                         | An override must NOT demand more (no narrower argument checks) |
| Postcondition (output)   | What the method guarantees on return                                | An override must NOT deliver less (no weaker guarantees)     |
| Invariant                | A truth the type keeps true for its whole lifetime                  | An override must NOT break it (e.g. balance never negative)  |
| No new exceptions        | A subtype must not throw exceptions the base contract did not allow | No `NotSupportedException` for a method the base promises    |
| Behavioral "is-a"        | Substitutability of BEHAVIOR, not just shape                        | A `Square` is-a `Rectangle` in geometry, NOT in mutable code |

| LSP is satisfied when...                                          | LSP is VIOLATED when...                                          |
| ---------------------------------------------------------------- | --------------------------------------------------------------- |
| Every override honors the base method's promise                  | An override throws `NotSupportedException` / `NotImplementedException` |
| Callers never need `if (x is SomeDerived)` to stay correct       | Callers must type-check to avoid wrong behavior                 |
| Overrides accept at least what the base accepts                  | An override adds a stricter argument check (strengthened precondition) |
| Overrides return at least what the base guarantees               | An override returns less / a wider range (weakened postcondition) |
| Setting one property never silently mutates an unrelated one     | A `Square.Width` setter also changes `Height` behind the caller's back |

## Decision Tree

```
Is my "is-a" inheritance actually substitutable?
├─ Does any override throw NotSupportedException / leave the body empty / no-op?
│   └─ Yes -> LSP violation. The subtype cannot honor the base contract.
│            Fix: rethink the hierarchy, or split the interface so the subtype
│            only implements what it CAN do (Interface Segregation).
├─ Does any override tighten what it accepts (stricter null/range checks)?
│   └─ Yes -> strengthened precondition -> violation. Loosen, or move the check up.
├─ Does any override loosen what it guarantees (returns null where base never did,
│   wider numeric range, different units)?
│   └─ Yes -> weakened postcondition -> violation.
├─ Can a derived instance break a base invariant (e.g. a mutable Square forcing
│   Width == Height when callers set them independently)?
│   └─ Yes -> violation. Model the concept differently (immutable value, or
│            separate Square and Rectangle under a common read-only abstraction).
└─ Do callers EVER need `is`/`as`/GetType() to special-case a subtype?
    └─ Yes -> the hierarchy is not truly substitutable. Prefer composition.
```

```
LSP violation -> which fix?
├─ The subtype shares data but not behavior  -> use composition, not inheritance
│                                               (dotnet-pattern-foundations-composition-over-inheritance).
├─ The base interface is too fat; subtypes can honor only part -> split it
│                                               (dotnet-pattern-principles-interface-segregation).
└─ The base is fine but the override changed the contract -> fix the override
                                                to keep the promise.
```

## Structure

LSP is a constraint on an inheritance/realization relationship, not a class layout. The participants:

- **Base type** -> a `class`, `abstract class`, or `interface` that publishes a behavioral contract (what each member accepts, returns, and guarantees).
- **Subtype** -> a `class` that `: Base` or `: IBase` and MUST keep every published promise when used through a base reference.
- **Client** -> code that holds the base reference (`Base b`, `IBase b`, `IEnumerable<T>`, `Stream s`) and must stay correct for ANY subtype, with NO type checks.
- **Contract** -> preconditions, postconditions, and invariants, plus the allowed exception set. LSP is the rule that the subtype must not strengthen the first, weaken the second, break the third, or grow the fourth.

## Patterns

### 1. The Rectangle/Square trap (WRONG, then RIGHT)

A `Square` "is-a" `Rectangle` geometrically, but NOT as a mutable object. The setter that keeps the square square breaks any caller that sets width and height independently.

```csharp
// WRONG: Square overrides the setters and silently couples width and height.
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}

public class Square : Rectangle
{
    public override int Width  { set => base.Width  = base.Height = value; }
    public override int Height { set => base.Width  = base.Height = value; }
}

// A caller written against Rectangle, given a Square, computes the wrong area:
static int AreaAfterResize(Rectangle r)
{
    r.Width = 5;
    r.Height = 4;     // caller expects 5 * 4 = 20
    return r.Area;    // Square returns 16 -> contract broken
}
```

The invariant "I can set Width and Height independently" belongs to `Rectangle`. `Square` cannot keep it, so `Square : Rectangle` is not substitutable. The fix is to stop forcing an inheritance that does not hold for mutable state.

```csharp
// RIGHT: model both as immutable values under a read-only abstraction.
// Independent mutation is no longer part of the contract, so nothing to break.
public interface IShape
{
    int Area { get; }
}

public sealed record Rectangle(int Width, int Height) : IShape
{
    public int Area => Width * Height;
}

public sealed record Square(int Side) : IShape
{
    public int Area => Side * Side;
}

// Every caller uses IShape.Area; no caller can set sides independently,
// so no subtype can violate an expectation that no longer exists.
```

### 2. The throwing override (WRONG, then RIGHT)

The second classic smell: a subtype that cannot honor a base method "implements" it by throwing. A `Bird` base with `Fly()` forces `Ostrich` to lie.

```csharp
// WRONG: Ostrich is-a Bird, but cannot Fly. The override throws.
public abstract class Bird
{
    public abstract void Fly();   // every Bird promises to fly
}

public sealed class Sparrow : Bird
{
    public override void Fly() => Console.WriteLine("Sparrow flying");
}

public sealed class Ostrich : Bird
{
    public override void Fly() =>
        throw new NotSupportedException("Ostriches cannot fly");  // breaks substitutability
}

// foreach (Bird b in birds) b.Fly();  -> blows up on the Ostrich
```

Throwing for a promised method is a NEW exception the base contract did not allow: a caller iterating `Bird`s must now `try/catch` or type-check. Segregate the capability so only birds that can fly carry `Fly()`.

```csharp
// RIGHT: separate the ability from the base type (Interface Segregation).
public abstract class Bird
{
    public abstract void Eat();
}

public interface IFlyingBird
{
    void Fly();
}

public sealed class Sparrow : Bird, IFlyingBird
{
    public override void Eat() => Console.WriteLine("Sparrow eating");
    public void Fly() => Console.WriteLine("Sparrow flying");
}

public sealed class Ostrich : Bird            // simply does not implement IFlyingBird
{
    public override void Eat() => Console.WriteLine("Ostrich eating");
}

// Callers that need flight ask for IFlyingBird and only ever get fliers.
// foreach (IFlyingBird f in birds.OfType<IFlyingBird>()) f.Fly();
```

### 3. Read-only collection extending a mutable one (WRONG, then RIGHT)

A read-only list that derives from a mutable contract and throws on mutation is the same wart the BCL `Array` has (see "in the wild"). Don't repeat it: implement the narrower interface instead of inheriting and throwing.

```csharp
// WRONG: claims IList<T> but cannot honor Add/Remove.
public sealed class FrozenList<T>(IList<T> source) : IList<T>
{
    public void Add(T item) => throw new NotSupportedException();      // lies
    public bool Remove(T item) => throw new NotSupportedException();   // lies
    public void Clear() => throw new NotSupportedException();          // lies
    public T this[int i] { get => source[i]; set => throw new NotSupportedException(); }
    public int Count => source.Count;
    public bool IsReadOnly => true;
    // ... many more members that must throw ...
    public int IndexOf(T item) => source.IndexOf(item);
    public void Insert(int i, T item) => throw new NotSupportedException();
    public void RemoveAt(int i) => throw new NotSupportedException();
    public bool Contains(T item) => source.Contains(item);
    public void CopyTo(T[] a, int i) => source.CopyTo(a, i);
    public System.Collections.Generic.IEnumerator<T> GetEnumerator() => source.GetEnumerator();
    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() => GetEnumerator();
}
```

```csharp
// RIGHT: implement the contract you can actually honor.
public sealed class ReadOnlyView<T>(IReadOnlyList<T> source) : IReadOnlyList<T>
{
    public T this[int index] => source[index];
    public int Count => source.Count;
    public System.Collections.Generic.IEnumerator<T> GetEnumerator() => source.GetEnumerator();
    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() => GetEnumerator();
}
// A caller holding IReadOnlyList<T> never expects Add, so nothing can throw unexpectedly.
```

### 4. The behavioral contract: preconditions, postconditions, invariants

LSP is "behavioral subtyping" (Liskov and Wing, 1994). An override MUST:

- Accept at least what the base accepts -> **preconditions cannot be strengthened**.
- Guarantee at least what the base guarantees -> **postconditions cannot be weakened**.
- Keep every base invariant true -> **invariants are preserved**.
- Throw no exception type the base contract did not permit -> **no new exceptions**.

```csharp
public class Validator
{
    // Base accepts any non-null string (precondition: value is not null).
    public virtual bool IsValid(string value)
    {
        ArgumentNullException.ThrowIfNull(value);
        return value.Length > 0;
    }
}

// WRONG: strengthened precondition. Rejects inputs the base accepted.
public sealed class StrictValidator : Validator
{
    public override bool IsValid(string value)
    {
        ArgumentNullException.ThrowIfNull(value);
        if (value.Length > 100)                         // NEW demand the base never made
            throw new ArgumentException("too long");    // NEW exception the base never threw
        return value.Length > 0;
    }
}

// RIGHT: an override may LOOSEN the precondition (accept more) and STRENGTHEN
// the postcondition (guarantee more) — never the reverse.
public sealed class LenientValidator : Validator
{
    public override bool IsValid(string? value) =>      // accepts null too (loosened input)
        !string.IsNullOrEmpty(value);                   // still returns the promised bool
}
```

### 5. Covariance and contravariance in C#

C#'s variance rules ENCODE LSP for generic interfaces and delegates. `out` (covariant) lets a producer of a subtype substitute for a producer of the base; `in` (contravariant) lets a consumer of the base substitute for a consumer of a subtype.

```csharp
public abstract class Animal { }
public sealed class Cat : Animal { }

// Covariance (out T): IEnumerable<Cat> is substitutable for IEnumerable<Animal>.
IEnumerable<Cat> cats = new List<Cat> { new(), new() };
IEnumerable<Animal> animals = cats;            // legal: out T is covariant

// Contravariance (in T): an IComparer<Animal> can compare Cats.
IComparer<Animal> byHash = Comparer<Animal>.Create((a, b) => a!.GetHashCode().CompareTo(b!.GetHashCode()));
IComparer<Cat> catComparer = byHash;           // legal: in T is contravariant

// Arrays are covariant but UNSAFE — the BCL wart that motivates the rule:
Animal[] zoo = new Cat[2];                      // compiles
// zoo[0] = new Dog();                          // throws ArrayTypeMismatchException at runtime
```

Variance is the type-system expression of "a subtype must be usable wherever the base is": producers vary with the subtype (`out`), consumers vary against it (`in`).

## .NET in the wild

- **`Array` implementing `IList<T>`** is a real LSP wart: `int[]` is an `IList<int>`, but `((IList<int>)arr).Add(1)` throws `NotSupportedException` because arrays are fixed-size. The BCL signals it through `IList.IsFixedSize` / `ICollection<T>.IsReadOnly` — capability flags that let careful callers avoid the throw.
- **`Stream` subclasses that don't support seeking** — `Stream` exposes `Seek`/`Position`, but `NetworkStream` and many compression streams throw `NotSupportedException`. The mitigation is the `CanSeek`, `CanRead`, `CanWrite`, and `CanTimeout` capability flags: callers query the flag instead of assuming the base contract holds for every subtype.
- **`NotSupportedException` as a pattern** — across the BCL it marks members a subtype cannot honor (read-only collections, fixed-size lists, non-seekable streams). It is the BCL's pragmatic escape hatch where a single base contract is wider than some subtypes can satisfy. The lesson for your own code: prefer **capability flags** or **segregated interfaces** so callers never have to catch a "you can't do that" exception. `ReadOnlyCollection<T>` exposing `IsReadOnly == true` is the flag-based mitigation done right.
- **`ImmutableArray<T>` / `FrozenSet<T>`** implement `IReadOnlyList<T>` / `IReadOnlyCollection<T>` precisely so callers that only read never see a mutation method to misuse — the segregation fix from pattern 3, shipped in the BCL.

## Anti-patterns (summary)

- NEVER override a base method to throw `NotSupportedException` / `NotImplementedException` for a capability the base promises — segregate the interface or rethink the hierarchy.
- NEVER strengthen a precondition in an override (stricter null/range/type checks) — it rejects inputs the base accepted and breaks callers.
- NEVER weaken a postcondition (return null where the base never did, a wider range, different units) — callers relying on the base guarantee silently break.
- NEVER break a base invariant in a subtype — the mutable `Square : Rectangle` that couples width and height is the textbook case.
- NEVER force a subtype to no-op or leave an override empty to "satisfy" a contract it cannot honor — that is a hidden LSP violation.
- NEVER require callers to use `is`/`as`/`GetType()` to special-case a subtype — if they must, the hierarchy is not substitutable; prefer composition.
- NEVER inherit just to reuse data/fields when the behavior contract does not hold — use composition instead.

## Cross-references

- `dotnet-pattern-foundations-composition-over-inheritance` — the usual fix when an "is-a" fails the LSP test: hold the type instead of extending it.
- `dotnet-pattern-principles-interface-segregation` — split a fat base so a subtype implements only what it can honor (the Ostrich/Bird and read-only-collection fixes).
- `dotnet-pattern-principles-solid-overview` — how LSP relates to the other four principles.
- `dotnet-pattern-core-overview` — pattern and principle catalog with selection guidance.

## Sources

- https://dotnettutorials.net/lesson/liskov-substitution-principle/
- https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/
- https://learn.microsoft.com/en-us/dotnet/api/system.io.stream.canseek
- https://learn.microsoft.com/en-us/dotnet/api/system.notsupportedexception
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ilist-1

Verified 2026-06-20.
