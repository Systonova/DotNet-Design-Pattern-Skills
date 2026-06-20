# Memento: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role             | Responsibility                                                                                       |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| Originator       | The object whose state is captured/restored. Creates a memento holding a snapshot of its current internal state (`Save`), and uses a memento to revert (`Restore`). It is the ONLY type allowed to read the memento's full (wide) interface. A `sealed class`. |
| Memento          | Stores the Originator's internal state. Exposes a *narrow* interface to the Caretaker (ideally nothing) and a *wide* interface to the Originator (the actual fields). In C#: a nested `private` class, an `internal` type, or a `record` whose access is limited to the Originator's assembly. |
| Caretaker        | Asks the Originator to `Save`, holds the resulting mementos (commonly a `Stack<>`), and later hands one back to `Restore`. NEVER operates on the memento's contents — treats it as opaque. |
| Narrow interface | The contract the Caretaker depends on — typically an empty marker `interface IMemento {}`. It guarantees the Caretaker cannot reach the state. |
| Wide interface   | The full state-access surface, visible only to the Originator (the concrete memento's properties/fields). |

The two interfaces are the heart of the pattern: the Memento simultaneously hides its state
from the Caretaker (narrow) and reveals it to the Originator (wide). C# expresses this with
visibility — a `private` nested type, or `internal` members, rather than a runtime check.

## Text UML / ASCII class diagram

```
   +-----------------------+                 creates    +------------------------+
   |     Originator        |---------------------------> |       Memento          |
   +-----------------------+                             +------------------------+
   | - state               |                             | - state   (wide: only  |
   +-----------------------+                             |            Originator   |
   | + Save() : IMemento   |  reads wide interface       |            reads this)  |
   | + Restore(IMemento)   |<--------------------------- +------------------------+
   +-----------------------+                                       ^ implements
                                                                   |
                                                          +------------------------+
                                                          |  <<interface>>          |
                                                          |   IMemento  (narrow)    |
                                                          +------------------------+
                                                                   ^ holds (opaque)
                                                                   |
                              +-----------------------+            |
                              |      Caretaker        |------------+
                              +-----------------------+
                              | - history : Stack<IMemento>        |
                              +-----------------------+
                              | + Backup(originator)  |   asks Originator.Save()
                              | + Undo(originator)    |   hands memento to Restore()
                              +-----------------------+
```

The Caretaker arrow touches only `IMemento` (narrow); the Originator arrow reaches the concrete
`Memento`'s state (wide). No other type can cross from narrow to wide.

## Encapsulation: narrow vs wide interface in C#

Three ways to enforce "only the Originator reads the memento", strongest first:

1. **Nested `private` class** (classic, strongest): the concrete memento is `private` inside the
   Originator, so it is literally unnameable outside. The Caretaker holds it as the narrow
   `IMemento`. Restore downcasts internally.
2. **`internal` type / members**: the memento is `public` for cross-class use within the same
   assembly but its state is `internal`, so consumers in other assemblies cannot read it. Use
   when the Caretaker lives in the same project as the Originator.
3. **Immutable `record` returned as the narrow interface**: expose `Save()` as `IMemento` while
   the concrete is a `record`. Immutability means even if a caller sees the wide type, it cannot
   mutate the snapshot. Weaker on hiding, strong on tamper-resistance.

NEVER add public setters to the Originator merely so external code can restore state — that
trades the pattern's encapsulation away for nothing.

## API surface and framework hooks

### Snapshot mechanisms in the BCL

| Mechanism                       | Signature / usage                                                       | Snapshot semantics                          |
| ------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------- |
| `record` value copy             | `var snap = state with { };` or `new Snapshot(...)`                      | Shallow copy with value equality; cheap. Collections inside are shared unless copied. |
| `object.MemberwiseClone()`      | `protected object MemberwiseClone()`                                     | Shallow copy of all fields; reference fields are shared. |
| `System.Text.Json`              | `JsonSerializer.Serialize(obj)` / `Deserialize<T>(json)`                | True deep copy of the serializable graph; expensive (reflection + allocations). |
| Copy constructor                | `public T(T other) { ... }`                                             | Author-controlled deep/shallow copy; fastest deep option you write by hand. |

### EF Core change tracker (Memento in the framework)

| Member                                                   | Role                                                          |
| -------------------------------------------------------- | ------------------------------------------------------------- |
| `ChangeTracker`                                          | Holds the snapshot of original values for tracked entities.   |
| `EntityEntry.OriginalValues`                             | The captured "memento" of the entity as first tracked.        |
| `EntityEntry.CurrentValues`                              | The live state; diffed against original to compute updates.   |
| `entry.CurrentValues.SetValues(entry.OriginalValues)`    | Restore-style operation: revert current to the snapshot.      |

EF Core's snapshot change tracking IS Memento: the context externalizes each entity's original
state (opaque to your code) so it can compute and, if desired, revert changes.

## Consequences (benefits and liabilities)

| Benefits                                                        | Liabilities                                                              |
| --------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Preserves encapsulation — state is saved without public exposure | Mementos can be expensive in memory if state is large or saved often    |
| Simplifies the Originator — it does not keep its own version history | Caretaker must manage memento lifetime; unbounded history leaks memory |
| Snapshots are self-contained — restore is exact and atomic       | Deep copying mutable graphs is non-trivial (serialization or hand copy) |
| Decouples "who stores history" (Caretaker) from "what the state is" | Hidden cost: defining the snapshot can duplicate the Originator's shape |

## Relationship to other patterns

- **Command**: Command stores an *operation* and how to undo it; it frequently holds a Memento
  internally to capture the pre-execution state, then restores that memento to roll back. Memento
  is the "what to revert to"; Command is the "how the action reverses".
- **Prototype**: both clone object data. Prototype clones to produce a *new* object; Memento
  clones state to later restore the *same* object. Both confront shallow-vs-deep copy.
- **Iterator**: an iterator's position can itself be captured in a memento so traversal can be
  paused and resumed.
- **Caretaker often = the invoker/history in a Command stack**: undo systems combine Command +
  Memento — a stack of commands, each carrying the memento needed to reverse it.

## Sources

- DotNetTutorials, Memento Design Pattern in C#:
  https://dotnettutorials.net/lesson/memento-design-pattern/
- Microsoft Learn, EF Core change tracking and snapshots:
  https://learn.microsoft.com/ef/core/change-tracking/
- Microsoft Learn, `Microsoft.EntityFrameworkCore.ChangeTracking.EntityEntry`:
  https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.changetracking.entityentry
- Microsoft Learn, `System.Object.MemberwiseClone`:
  https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone
- Microsoft Learn, `System.Text.Json.JsonSerializer`:
  https://learn.microsoft.com/dotnet/api/system.text.json.jsonserializer

Verified 2026-06-20.
