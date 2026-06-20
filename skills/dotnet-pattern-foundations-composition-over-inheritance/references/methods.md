# Composition over Inheritance: Structure and API Surface

This reference formalizes the two relationships, the Fragile Base Class Problem,
and the C# / .NET mechanics that make composition the default reuse tool.

## Participant roles

Composition over inheritance is a principle, not a single GoF pattern, so its
"participants" are the roles that recur whenever you choose has-a over is-a.

| Role | Responsibility | C# construct |
| --- | --- | --- |
| Component interface | Declares the behavior the host depends on | `interface IWeapon` |
| Concrete collaborator | Implements the behavior | `sealed class Sword : IWeapon` |
| Composite host | HAS-A collaborator; delegates work to it | `sealed class Player`, holding `IWeapon` field |
| Client / composer | Picks the collaborator and wires the host | `Main`, or the DI container |

For the inheritance alternative the roles collapse: there is only a `base class`
and a `derived class`, and the derived class is permanently bound to the base.

## Text UML: inheritance vs composition

```
INHERITANCE (is-a)                     COMPOSITION (has-a)

      +------------+                   +-----------+        +-----------+
      |  Weapon    |                   |  Player   |<>------|  IWeapon  |  <interface>
      +------------+                   +-----------+ holds  +-----------+
      | +Attack()  |                   | -_weapon  |              ^
      +------------+                   | +Attack() |              | realizes
            ^                          +-----------+         +----+----+
            | extends (solid triangle)                       |  Sword  |
      +------------+                   Filled diamond (<>) at the
      |  Player    |                   owner end = composition.
      +------------+
      Solid line + hollow triangle = generalization.
      Player welded to Weapon forever.
```

In UML arrow terms (see `dotnet-pattern-foundations-uml`): inheritance is the
hollow-triangle generalization arrow; composition is the filled-diamond arrow
from host to collaborator; "programs against an interface" is the dashed hollow
triangle (realization) from collaborator to interface.

## Consequences

| Benefit of composition | Liability of composition |
| --- | --- |
| Loose coupling: host depends only on an interface | More wiring: must construct and inject collaborators |
| Runtime flexibility: swap collaborators via a setter or DI | Indirection: behavior is one delegation hop away |
| Combine many behaviors (no single-inheritance limit) | Forwarding boilerplate for wide interfaces |
| Change is isolated behind the interface boundary | Object graph is larger (more small objects) |
| Testable: inject a fake/mock collaborator | No automatic member reuse; you write delegators |

| Benefit of inheritance | Liability of inheritance |
| --- | --- |
| Zero-boilerplate member reuse | Tight coupling to base internals (FBC) |
| Polymorphism through the base type | Single base class only in C# |
| Template Method: base owns the skeleton | Deep hierarchies become brittle |
| Natural for a true, stable is-a | Forced is-a breaks LSP and callers |

## The Fragile Base Class Problem (FBC), precisely

FBC is the failure mode where a syntactically safe change to a base class breaks
derived classes that compiled against the OLD behavior. Two sub-cases:

1. Self-call coupling: a subclass overrides a method that the base happens to
   call internally. If the base later stops (or starts) calling it, or changes
   the call order, the override's assumption is violated even though the base's
   public signature is unchanged.
2. Invariant coupling: a subclass overrides a method to enforce an invariant
   (e.g. counting), but other base methods mutate state through a different,
   non-virtual path, bypassing the override. `List<T>.AddRange` bypassing a
   hidden `Add` is the textbook example.

The root cause is that inheritance exposes a SECOND interface: the protected,
self-call contract between base and derived, which is rarely documented and
freely changes between versions. Composition exposes only the public interface,
so this hidden contract does not exist.

## C# language mechanics that shape the choice

- Single inheritance: a class has exactly one direct base class (`object` by
  default). There is no multiple class inheritance, so multiple-inheritance of
  STATE is impossible; the C++ diamond problem for fields cannot occur.
- Multiple interface implementation: a class may implement any number of
  interfaces. Since C# 8, interfaces may carry default method implementations,
  giving controlled behavior reuse without state and without a base class.
- `virtual` / `override` / `new`: only `virtual`/`abstract` members can be
  overridden. Hiding a non-virtual member with `new` does NOT achieve
  polymorphism; a base-typed reference calls the base member. This is why
  subclassing `List<T>` to "intercept" `Add` fails.
- `sealed`: seals a class against inheritance or seals an override against
  further overriding. Sealing by default is the idiomatic guard against FBC.
- `protected`: a member visible to derived classes; it is part of your API
  contract with every subclass and constrains future refactoring.
- `base.Member`: how an override reuses base behavior; creates explicit coupling
  to the base implementation.

## BCL / framework API surface that embodies composition

| Type | How it composes |
| --- | --- |
| `System.IO.Stream` and decorators | `GZipStream(Stream inner, ...)`, `BufferedStream(Stream inner)`, `CryptoStream(Stream inner, ...)` each hold and delegate to an inner stream |
| `System.Net.Http.DelegatingHandler` | Holds `InnerHandler`; chained handlers add behavior by composition |
| `Microsoft.Extensions.DependencyInjection.IServiceProvider` | Constructs objects by injecting collaborators (constructor injection) |
| `Microsoft.Extensions.Logging.ILogger<T>` | Injected collaborator; classes HAVE a logger rather than inheriting one |
| `System.Collections.ObjectModel.Collection<T>` | The SUPPORTED base when you must derive a collection: exposes `protected virtual` hooks (`InsertItem`, `SetItem`) so overrides are not bypassed |

Note the contrast in the last row: `Collection<T>` is the BCL's answer to the
`List<T>` subclassing trap. Its mutators funnel through `protected virtual`
hooks, so an override is honored. `List<T>` has no such hooks, so you must
compose (wrap) it instead.

Relevant signatures:

```csharp
// Composition via constructor (the Decorator-shaped Stream chain):
public sealed class BufferedStream : Stream
{
    public BufferedStream(Stream stream);            // HAS-A inner stream
    public BufferedStream(Stream stream, int bufferSize);
}

// The supported derive-a-collection hooks:
public class Collection<T> : IList<T>
{
    protected virtual void InsertItem(int index, T item);
    protected virtual void SetItem(int index, T item);
    protected virtual void RemoveItem(int index);
    protected virtual void ClearItems();
}
```

## Relationship to other patterns

- Strategy IS composition: the context HAS-A `IStrategy` and delegates the
  varying algorithm to it. See `dotnet-pattern-behavioral-strategy`.
- Decorator IS composition: the decorator HAS-A wrapped component and forwards
  to it, adding behavior. See `dotnet-pattern-structural-decorator`.
- Bridge IS composition: the abstraction HAS-A implementor, decoupling the two
  hierarchies. See `dotnet-pattern-structural-bridge`.
- Composite IS composition: a node HAS-A collection of child components.
- Liskov Substitution Principle defines when an is-a is legitimate; a forced
  is-a that fails LSP should be composition. See
  `dotnet-pattern-principles-liskov-substitution`.
- Template Method is the inheritance counterpart: use it only when the is-a is
  true and the base owns a stable skeleton. See
  `dotnet-pattern-behavioral-template-method`.

## Sources

- https://dotnettutorials.net/lesson/inheritance-vs-composition-in-csharp/
- https://dotnettutorials.net/lesson/composition-in-csharp/
- https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/inheritance
- https://learn.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1
- https://learn.microsoft.com/dotnet/api/system.io.stream

Verified 2026-06-20.
