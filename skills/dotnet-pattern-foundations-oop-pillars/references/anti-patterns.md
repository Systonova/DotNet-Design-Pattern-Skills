# Four Pillars of OOP: Anti-patterns

Each entry: the symptom, the WRONG code, why it fails in C#/.NET, and the FIX.

---

## 1. Public mutable fields break encapsulation

Symptom: a type exposes raw `public` fields, so any caller can set invalid state and no
invariant can be enforced.

WRONG:

```csharp
public sealed class Account
{
    public decimal Balance;          // public field: anyone can write anything
}

var a = new Account();
a.Balance = -5000m;                  // no validation possible; invariant broken
```

Why it fails in .NET: a field cannot validate, raise change notifications, be computed, or
be made `init`-only later. Worse, replacing a public field with a property is a *binary*
breaking change (the field is compiled into callers as a field access), so you cannot
quietly fix it after shipping. Data binding, serialization, and `init` patterns all expect
properties.

FIX: keep the field private; expose a property that guards the invariant.

```csharp
public sealed class Account
{
    private decimal _balance;
    public decimal Balance => _balance;                  // read-only outside

    public void Deposit(decimal amount)
    {
        if (amount <= 0) throw new ArgumentOutOfRangeException(nameof(amount));
        _balance += amount;
    }
}
```

---

## 2. Exposing a mutable internal collection

Symptom: a property returns the backing `List<T>` (or array), so callers add, remove, or
clear items behind the object's back.

WRONG:

```csharp
public sealed class Order
{
    private readonly List<string> _items = [];
    public List<string> Items => _items;   // hands out the live list
}

var order = new Order();
order.Items.Add("smuggled-in");            // mutated the order's state from outside
order.Items.Clear();                       // ...and wiped it
```

Why it fails in .NET: `readonly` on the field only stops *reassigning* the reference, not
mutating the list it points to. Returning it surrenders all control of your invariants.

FIX: expose a read-only view (`IReadOnlyList<T>`) and mutate only through methods.

```csharp
public sealed class Order
{
    private readonly List<string> _items = [];
    public IReadOnlyList<string> Items => _items;        // read-only view

    public void Add(string item)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(item);
        _items.Add(item);                                // controlled mutation
    }
}
```

For a defensive snapshot instead of a live view, return `_items.ToArray()` or
`_items.AsReadOnly()`.

---

## 3. Deep inheritance hierarchies for code reuse

Symptom: four or more inheritance levels created just to share helper methods; a change to
a base class ripples unpredictably through every descendant (the Fragile Base Class
problem).

WRONG:

```csharp
public class Entity { /* Id, timestamps */ }
public class AuditableEntity : Entity { /* CreatedBy, audit logging */ }
public class SoftDeletableEntity : AuditableEntity { /* IsDeleted */ }
public class CachedSoftDeletableEntity : SoftDeletableEntity { /* cache hooks */ }
public sealed class Customer : CachedSoftDeletableEntity { } // 4 levels of incidental reuse
```

Why it fails in .NET: each level couples to the base's implementation details; you cannot
pick "auditable but not soft-deletable", and an `override`/base change can silently alter
every subtype. C# allows only one base class, so the hierarchy also blocks unrelated reuse.

FIX: compose the capabilities instead, or use interfaces with small implementations.

```csharp
public interface IAuditable { string CreatedBy { get; } }
public interface ISoftDeletable { bool IsDeleted { get; set; } }

public sealed class Customer : IAuditable, ISoftDeletable
{
    public string CreatedBy { get; init; } = "system";
    public bool IsDeleted { get; set; }
    // Audit/cache behavior injected as collaborators, not inherited.
}
```

See `dotnet-pattern-foundations-composition-over-inheritance`.

---

## 4. Inheritance used for a "has-a" relationship

Symptom: a class inherits from another only to reuse its members, even though it is not an
"is-a" of the base — violating Liskov and exposing an unwanted API.

WRONG:

```csharp
public sealed class TaskQueue : List<string>   // a queue IS-A list? No.
{
    public void Enqueue(string item) => Add(item);
}

var q = new TaskQueue();
q.Enqueue("a");
q.Insert(0, "jumped-the-queue");               // List<T> API leaks; FIFO invariant broken
```

Why it fails in .NET: inheriting `List<T>` exposes `Insert`, `RemoveAt`, indexer set, and
`Clear`, none of which a queue should allow; substituting a `TaskQueue` for a `List<string>`
can break callers' expectations. It is a "has-a" (a queue *has* a backing list), not an
"is-a".

FIX: compose the list as a private field; expose only the queue contract.

```csharp
public sealed class TaskQueue
{
    private readonly Queue<string> _items = new();
    public void Enqueue(string item) => _items.Enqueue(item);
    public bool TryDequeue(out string? item) => _items.TryDequeue(out item);
    public int Count => _items.Count;
}
```

---

## 5. Abstraction leaks its implementation

Symptom: an interface that was supposed to hide a technology returns or throws that
technology's concrete types, so callers couple to the very detail it hid.

WRONG:

```csharp
public interface ICustomerRepository
{
    IQueryable<Customer> Query();   // leaks EF Core: callers build provider-specific trees
    // implementations also let SqlException escape unwrapped
}
```

Why it fails in .NET: `IQueryable<T>` invites callers to compose queries that only one
provider can translate, and a `SqlException` bubbling up couples the caller to SQL Server.
Swapping the data store later breaks every caller — the abstraction gave none.

FIX: return intent-revealing, provider-neutral types and translate failures.

```csharp
public interface ICustomerRepository
{
    Task<IReadOnlyList<Customer>> GetActiveAsync(CancellationToken ct = default);
    Task<Customer?> FindByIdAsync(int id, CancellationToken ct = default);
}
```

The implementation hides EF Core, `IQueryable`, and `SqlException` behind these methods.

---

## 6. Hiding a base member with `new` instead of overriding

Symptom: a derived member uses `new` (or just shadows by signature) where `override` was
intended; behavior then depends on the *reference* type, not the object.

WRONG:

```csharp
public class Report { public virtual string Render() => "base"; }

public sealed class PdfReport : Report
{
    public new string Render() => "pdf";   // HIDES, does not override
}

Report r = new PdfReport();
Console.WriteLine(r.Render());             // prints "base" — surprising!
```

Why it fails in .NET: `new` creates a separate, non-virtual slot. Calling through a `Report`
reference invokes `Report.Render`; only a `PdfReport` reference sees the new one. This
defeats polymorphism and is almost always a bug.

FIX: use `override` so virtual dispatch picks the derived implementation.

```csharp
public sealed class PdfReport : Report
{
    public override string Render() => "pdf";   // now r.Render() prints "pdf"
}
```

If a method must never be overridden, make it `sealed` (or non-`virtual`) rather than
letting subtypes shadow it with `new`.

## Sources

- DotNetTutorials Encapsulation in C#: https://dotnettutorials.net/lesson/encapsulation-csharp/
- DotNetTutorials Inheritance in C#: https://dotnettutorials.net/lesson/inheritance-c-sharp/
- DotNetTutorials Method Hiding in C#: https://dotnettutorials.net/lesson/method-hiding-csharp/
- Access modifiers (C#): https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers
- Knowing when to use override and new keywords (C#): https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords
- IReadOnlyList<T> interface: https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist-1

Verified 2026-06-20.
