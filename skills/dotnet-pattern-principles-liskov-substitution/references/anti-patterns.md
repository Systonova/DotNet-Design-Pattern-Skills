# Liskov Substitution Principle: Anti-Patterns and Fixes

Each entry: the symptom, the WRONG code, why it fails specifically in C#/.NET, and the
FIX with corrected code.

---

## 1. The throwing override

**Symptom:** a subtype "implements" a promised base member by throwing
`NotSupportedException` / `NotImplementedException`, so a base-typed caller blows up on
that subtype.

**WRONG:**

```csharp
public abstract class PaymentMethod
{
    public abstract void Refund(decimal amount);
}

public sealed class CashPayment : PaymentMethod
{
    public override void Refund(decimal amount) =>
        throw new NotSupportedException("Cash payments cannot be refunded online");
}

// var methods = new PaymentMethod[] { new CardPayment(), new CashPayment() };
// foreach (var m in methods) m.Refund(10m);   // throws on CashPayment
```

**Why it fails in .NET:** the base contract says "every PaymentMethod can Refund." Adding
an exception the base never declared violates the history rule. A caller holding
`PaymentMethod` now must `try/catch` or `is CashPayment`-check — exactly the type coupling
substitutability is meant to remove.

**FIX:** segregate the capability so only refundable methods expose `Refund`.

```csharp
public abstract class PaymentMethod
{
    public abstract void Charge(decimal amount);
}

public interface IRefundable
{
    void Refund(decimal amount);
}

public sealed class CardPayment : PaymentMethod, IRefundable
{
    public override void Charge(decimal amount) => Console.WriteLine($"Charged {amount}");
    public void Refund(decimal amount) => Console.WriteLine($"Refunded {amount}");
}

public sealed class CashPayment : PaymentMethod   // simply not IRefundable
{
    public override void Charge(decimal amount) => Console.WriteLine($"Took cash {amount}");
}

// Callers needing a refund ask for IRefundable and never receive a CashPayment.
```

---

## 2. The mutable Square that breaks an inherited invariant

**Symptom:** a subtype overrides setters to maintain its own constraint, silently
mutating an unrelated property and breaking callers who set fields independently.

**WRONG:**

```csharp
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}

public class Square : Rectangle
{
    public override int Width  { set => base.Width = base.Height = value; }
    public override int Height { set => base.Width = base.Height = value; }
}
```

**Why it fails in .NET:** `Rectangle`'s implicit invariant is "Width and Height are
independent." `Square` cannot hold it, so `Square` is not a behavioral subtype. Any method
typed `Rectangle` that sets both sides computes the wrong `Area` for a `Square`.

**FIX:** drop the inheritance; model both as immutable values behind a read-only
abstraction so the broken invariant no longer exists.

```csharp
public interface IShape { int Area { get; } }

public sealed record Rectangle(int Width, int Height) : IShape
{
    public int Area => Width * Height;
}

public sealed record Square(int Side) : IShape
{
    public int Area => Side * Side;
}
```

---

## 3. A read-only collection that extends a mutable contract

**Symptom:** a type claims `IList<T>` (or extends `List<T>`) but throws on every mutator,
replicating the `Array`-as-`IList<T>` BCL wart in your own code.

**WRONG:**

```csharp
public sealed class FrozenList<T>(IList<T> source) : IList<T>
{
    public void Add(T item) => throw new NotSupportedException();
    public bool Remove(T item) => throw new NotSupportedException();
    public void Clear() => throw new NotSupportedException();
    public void Insert(int i, T item) => throw new NotSupportedException();
    public void RemoveAt(int i) => throw new NotSupportedException();
    public T this[int i] { get => source[i]; set => throw new NotSupportedException(); }
    public int Count => source.Count;
    public bool IsReadOnly => true;
    public int IndexOf(T item) => source.IndexOf(item);
    public bool Contains(T item) => source.Contains(item);
    public void CopyTo(T[] a, int i) => source.CopyTo(a, i);
    public IEnumerator<T> GetEnumerator() => source.GetEnumerator();
    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() => GetEnumerator();
}
```

**Why it fails in .NET:** a method that takes `IList<T>` reasonably calls `Add`. Passing a
`FrozenList<T>` throws at runtime. The `IsReadOnly` flag mitigates it only for callers who
remember to check — most don't. You have shipped a landmine.

**FIX:** implement the narrower interface you can honor. Callers holding
`IReadOnlyList<T>` never see a mutator, so nothing can throw unexpectedly.

```csharp
public sealed class ReadOnlyView<T>(IReadOnlyList<T> source) : IReadOnlyList<T>
{
    public T this[int index] => source[index];
    public int Count => source.Count;
    public IEnumerator<T> GetEnumerator() => source.GetEnumerator();
    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() => GetEnumerator();
}
// Or reuse the BCL: source.AsReadOnly() / ImmutableArray<T> / FrozenSet<T>.
```

---

## 4. Strengthening a precondition in an override

**Symptom:** an override adds a stricter argument check (range, length, null, type) than
the base, rejecting inputs the base accepted.

**WRONG:**

```csharp
public class Discount
{
    // Base accepts any non-negative percent 0..100.
    public virtual decimal Apply(decimal price, int percent)
    {
        if (percent is < 0 or > 100) throw new ArgumentOutOfRangeException(nameof(percent));
        return price - price * percent / 100m;
    }
}

public sealed class CappedDiscount : Discount
{
    public override decimal Apply(decimal price, int percent)
    {
        if (percent > 50)                                  // NEW, narrower demand
            throw new ArgumentOutOfRangeException(nameof(percent), "max 50%");
        return base.Apply(price, percent);
    }
}
```

**Why it fails in .NET:** a caller written for `Discount` legitimately passes `percent = 70`.
With a `CappedDiscount` substituted in, it now throws. The override demands MORE than the
base — a strengthened precondition.

**FIX:** keep the base precondition; express the cap as policy data the base already
accepts, or model the capped variant as its own type clients opt into explicitly.

```csharp
public sealed class CappedDiscount(int maxPercent) : Discount
{
    // Loosen, never strengthen: clamp instead of reject, so all base inputs still work.
    public override decimal Apply(decimal price, int percent)
        => base.Apply(price, Math.Min(percent, maxPercent));
}
// Callers passing any valid percent still get a sensible result; none break.
```

---

## 5. Weakening a postcondition

**Symptom:** an override returns less than the base guarantees — `null` where the base
never returned null, a wider numeric range, or a different unit/meaning.

**WRONG:**

```csharp
public class UserRepository
{
    // Contract: returns a User, never null (throws if missing).
    public virtual User GetById(int id)
        => Find(id) ?? throw new KeyNotFoundException($"User {id}");
    protected virtual User? Find(int id) => /* ... */ null;
}

public sealed class CachingUserRepository : UserRepository
{
    // VIOLATION: returns null on a cache miss instead of honoring "never null".
    public override User GetById(int id) => Cache.TryGetValue(id, out var u) ? u : null!;
    private static readonly Dictionary<int, User> Cache = new();
}
```

**Why it fails in .NET:** callers of `UserRepository.GetById` rely on a non-null result
and do not null-check. With the caching subtype substituted, they dereference null and get
a `NullReferenceException`. The override weakened the postcondition ("never null" became
"maybe null").

**FIX:** keep the guarantee. The cache is an internal optimization, not a contract change.

```csharp
public sealed class CachingUserRepository(UserRepository inner) : UserRepository
{
    private static readonly Dictionary<int, User> Cache = new();

    public override User GetById(int id)
    {
        if (Cache.TryGetValue(id, out var cached)) return cached;
        var user = inner.GetById(id);        // still throws on miss -> postcondition kept
        Cache[id] = user;
        return user;
    }
}
```

---

## 6. Clients that type-check to stay correct

**Symptom:** code holding a base reference must run `is`/`as`/`GetType()` to special-case a
subtype — a confession that the hierarchy is not substitutable.

**WRONG:**

```csharp
static decimal AreaOf(Shape s)
{
    if (s is Circle c) return 3.14159m * c.Radius * c.Radius;
    if (s is Square sq) return sq.Side * sq.Side;
    throw new InvalidOperationException("unknown shape");   // breaks for any new subtype
}
```

**Why it fails in .NET:** every new `Shape` subtype reopens `AreaOf` and risks the
`throw`. The base does not actually provide the behavior the client needs, so the client
reaches behind the abstraction with type checks — the opposite of substitutability and a
direct Open/Closed violation.

**FIX:** push the behavior onto the abstraction so any subtype is substitutable with no
type checks.

```csharp
public abstract class Shape
{
    public abstract decimal Area { get; }
}
public sealed class Circle(decimal radius) : Shape
{
    public override decimal Area => 3.14159m * radius * radius;
}
public sealed class Square(decimal side) : Shape
{
    public override decimal Area => side * side;
}

static decimal AreaOf(Shape s) => s.Area;   // works for every present and future subtype
```

---

## 7. Inheriting only to reuse data, not behavior

**Symptom:** a class extends another purely to reuse fields/helpers, even though the base
contract does not truly apply to it. The "is-a" is a lie of convenience.

**WRONG:**

```csharp
// A Stack reusing List<T> internals — but List<T> exposes index insert/remove
// that violate stack discipline through the base view.
public sealed class Stack<T> : List<T>
{
    public void Push(T item) => Add(item);
    public T Pop() { var last = this[^1]; RemoveAt(Count - 1); return last; }
}
// Callers can do stack.Insert(0, x) or stack[2] = y — breaking LIFO invariants.
```

**Why it fails in .NET:** by inheriting `List<T>`, the stack inherits `Insert`, indexer
set, `RemoveAt`, etc. A caller holding `List<T>` can mutate it in ways that violate the
stack's invariant. The behavior contract of `List<T>` is wider than a stack can honor.

**FIX:** compose — hold the list privately and expose only the honest operations (favor
composition over inheritance).

```csharp
public sealed class Stack<T>
{
    private readonly List<T> _items = new();
    public void Push(T item) => _items.Add(item);
    public T Pop()
    {
        var last = _items[^1];
        _items.RemoveAt(_items.Count - 1);
        return last;
    }
    public int Count => _items.Count;
}
// No base view leaks index mutation; the LIFO invariant cannot be broken.
```

## Sources

- https://dotnettutorials.net/lesson/liskov-substitution-principle/
- https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel.readonlycollection-1
- https://learn.microsoft.com/en-us/dotnet/api/system.notsupportedexception
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1

Verified 2026-06-20.
