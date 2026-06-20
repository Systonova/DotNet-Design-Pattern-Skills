# SOLID Overview : Anti-patterns

These are the ways SOLID itself is misapplied — over-applying the principles is as
damaging as ignoring them. Each entry gives the symptom, the WRONG code, why it fails in
C# / .NET terms, and the FIX. For per-principle WRONG-then-RIGHT refactors, see the five
dedicated skills.

## 1. SOLID as a checklist to maximize on every class

Symptom: every value type gets an interface, every method is split into its own class,
and a three-line feature spans nine files. The team confuses "follows SOLID" with "has
the most abstractions."

WRONG:
```csharp
// A pure value object hidden behind an interface for no reason.
public interface IMoney { decimal Amount { get; } string Currency { get; } }
public sealed class Money : IMoney
{
    public required decimal Amount { get; init; }
    public required string Currency { get; init; }
}
// Nothing ever provides a second IMoney. The interface only adds indirection.
```

Why it fails: SOLID manages dependencies that actually change. A `record` value with no
I/O and no second implementation has nothing to invert or extend. The interface adds a
navigation hop and a mock-able seam that no test needs. This is speculative generality —
the YAGNI violation.

FIX:
```csharp
public sealed record Money(decimal Amount, string Currency);
// Introduce an interface only when a real second implementation or a test seam appears.
```

## 2. Premature SRP : shattering cohesive logic

Symptom: a small, cohesive class is split into `XCalculator`, `XFormatter`,
`XCoordinator`, `XManager` before any second reason to change exists. Reading one feature
now requires opening five files.

WRONG:
```csharp
public sealed class TaxRateProvider { public decimal Rate => 0.2m; }
public sealed class TaxMultiplier { public decimal Apply(decimal a, decimal r) => a * r; }
public sealed class TaxRounder { public decimal Round(decimal v) => Math.Round(v, 2); }
public sealed class TaxFacade(TaxRateProvider p, TaxMultiplier m, TaxRounder r)
{
    public decimal Compute(decimal a) => r.Round(m.Apply(a, p.Rate));
}
```

Why it fails: SRP is about *reasons to change from different actors*, not line count.
None of these pieces varies independently, so the split adds wiring without isolating any
real axis of change. Cohesion dropped.

FIX:
```csharp
public sealed class TaxCalculator
{
    private const decimal Rate = 0.2m;
    public decimal Compute(decimal amount) => Math.Round(amount * Rate, 2);
}
// Split later, when (e.g.) rates must come from a DB or vary per region.
```

## 3. Interface with one implementation "for DIP"

Symptom: every concrete class gets an `IFoo` extracted automatically, even infrastructure
that will never be swapped and is never faked in a test.

WRONG:
```csharp
public interface IGuidProvider { Guid New(); }
public sealed class GuidProvider : IGuidProvider { public Guid New() => Guid.NewGuid(); }
// Registered, injected, mocked — to test that NewGuid returns a Guid. No value added.
```

Why it fails: DIP exists to decouple high-level policy from *volatile* low-level detail
and to create *test seams*. A non-deterministic source like `Guid.NewGuid()` is rarely
something tests assert on, and there is no second implementation. The interface is pure
ceremony.

FIX: depend on the concrete where it is genuinely stable, or — if you truly need
determinism in tests — inject a delegate, which is lighter than an interface:
```csharp
public sealed class OrderFactory(Func<Guid> newId)
{
    public Guid CreateId() => newId();
}
// Production: new OrderFactory(Guid.NewGuid);  Test: new OrderFactory(() => knownGuid);
```

## 4. OCP via class explosion over a stable closed set

Symptom: a fixed, fully-known set of cases (you own all of them and they rarely change)
is modeled as an interface plus one class per case "for OCP", when a `switch` expression
over a sealed hierarchy would be clearer and equally safe.

WRONG:
```csharp
public interface IDirectionMover { (int X, int Y) Move(int x, int y); }
public sealed class MoveNorth : IDirectionMover { public (int, int) Move(int x, int y) => (x, y - 1); }
public sealed class MoveSouth : IDirectionMover { public (int, int) Move(int x, int y) => (x, y + 1); }
// ...East, West. Plus a factory to map an enum to the right class.
```

Why it fails: OCP buys you the ability to add cases *without editing existing code*. When
the set is closed and owned (four compass directions), that benefit is hypothetical; the
indirection is real. The compiler can no longer warn about an unhandled case.

FIX: a `switch` expression — exhaustiveness-checked, all logic in one readable place:
```csharp
public enum Direction { North, South, East, West }

public static (int X, int Y) Move(Direction d, int x, int y) => d switch
{
    Direction.North => (x, y - 1),
    Direction.South => (x, y + 1),
    Direction.East  => (x + 1, y),
    Direction.West  => (x - 1, y),
};
```
Use the interface form when the set is *open* (plugins, third-party-provided types).

## 5. "It compiles, so LSP holds"

Symptom: a subtype satisfies the interface syntactically but breaks the contract at
runtime — throwing on a supported operation, or relaxing a guarantee callers rely on.

WRONG:
```csharp
public interface IReadOnlyStore { string Get(string key); void Set(string key, string v); }

public sealed class ImmutableStore : IReadOnlyStore
{
    private readonly Dictionary<string, string> _data = new();
    public string Get(string key) => _data[key];
    public void Set(string key, string v) => throw new NotSupportedException(); // LSP break
}
```

Why it fails: any code holding an `IReadOnlyStore` may legitimately call `Set` (the
interface advertises it) and will get a runtime exception. The subtype is not
substitutable. The compiler cannot catch this; the *contract* is violated, not the
signature.

FIX: segregate the interface (ISP) so the contract matches the capability — then there is
nothing to violate:
```csharp
public interface IReadStore { string Get(string key); }
public interface IWriteStore { void Set(string key, string v); }

public sealed class ImmutableStore : IReadStore
{
    private readonly Dictionary<string, string> _data = new();
    public string Get(string key) => _data[key];
}
```

## 6. ISP over-segmentation : interface sprawl

Symptom: a coherent role is shredded into one-method interfaces that are always
implemented and consumed together, producing `ICanGetName`, `ICanGetAge`, `ICanGetEmail`
where one `ICustomerInfo` was the real role.

WRONG:
```csharp
public interface IHasName { string Name { get; } }
public interface IHasAge { int Age { get; } }
public interface IHasEmail { string Email { get; } }
// Every consumer takes all three; every model implements all three. Pure noise.
```

Why it fails: ISP says do not force a client to depend on members it does not use. It does
*not* say one member per interface. When members are always used together, splitting adds
type-juggling with no decoupling benefit — the inverse mistake of the fat interface.

FIX: one interface per actual client role:
```csharp
public interface ICustomerInfo { string Name { get; } int Age { get; } string Email { get; } }
// Split only if a real client genuinely needs a strict subset (e.g. a mailer needs only Email).
```

## 7. Leaky abstraction : depending on a concrete through an interface

Symptom: an interface is introduced "for DIP" but its members expose the concrete type's
implementation details, so callers still couple to the detail.

WRONG:
```csharp
public interface IRepository
{
    SqlDataReader Query(string sql); // leaks SqlDataReader + raw SQL
}
```

Why it fails: the abstraction exposes `SqlDataReader` and SQL text, so every consumer is
still bound to ADO.NET and the relational schema. Swapping to a different store is
impossible without editing all callers — DIP was not actually achieved.

FIX: the abstraction should speak the domain, not the technology:
```csharp
public interface ICustomerRepository
{
    IReadOnlyList<Customer> FindActive();
}
// Implementations may use SqlDataReader internally; callers never see it.
```

## Sources

- DotNetTutorials SOLID Principles: https://dotnettutorials.net/lesson/solid-design-principles/
- DotNetTutorials Dependency Inversion Principle: https://dotnettutorials.net/lesson/dependency-inversion-principle/
- Pattern (`switch`) matching: https://learn.microsoft.com/dotnet/csharp/language-reference/operators/patterns
- Dependency injection guidelines: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines
- Collection interfaces: https://learn.microsoft.com/dotnet/standard/collections/

Verified 2026-06-20.
