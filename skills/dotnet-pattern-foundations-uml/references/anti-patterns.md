# UML Anti-Patterns: Common Diagram Mistakes and Fixes

Each entry: the symptom, the WRONG diagram/code, why it misleads in a C# / .NET
design, and the FIX. UML is notation, so "wrong code" here means the diagram does
not match what the C# actually does.

## 1. Aggregation drawn as composition (or vice versa)

Symptom: a filled (composition) diamond on a relationship where the part is
injected and shared, or a hollow (aggregation) diamond where the whole truly owns
and creates the part.

WRONG (filled diamond, but the code injects a shared part):

```
+--------+ <#>----- +----------+        // filled diamond claims exclusive ownership
| Team   |          | Player   |
+--------+          +----------+
```

```csharp
public sealed class Team
{
    private readonly List<Player> _players;
    public Team(List<Player> players) => _players = players;  // INJECTED -> shared
}
```

Why it misleads: the filled diamond tells a reader "delete the Team and its
Players die with it." But the players were passed in and may belong to other
teams or a roster, they outlive the team. A maintainer trusting the diagram might
add cascade-delete logic that destroys shared objects.

FIX: use a HOLLOW diamond (aggregation) whenever the part arrives via constructor
or setter and could be shared or reused. Reserve the FILLED diamond for parts the
whole creates itself with `new` and never exposes for outside ownership.

```
+--------+ <>------- 1..* +----------+   // hollow diamond = shared lifetime
| Team   |                | Player   |
+--------+                +----------+
```

Rule of thumb: "Who calls `new`?" If the whole does and keeps it private, it is
composition; if the part is handed in, it is aggregation.

## 2. Inheritance arrow pointing the wrong way

Symptom: the hollow triangle points from the base class down to the derived
class, or the relationship is reversed.

WRONG:

```
+-----------+
|  Circle   |
+-----------+
      ^
      |          // triangle on Circle, pointing at Shape's box from the wrong end
+-----------+
|  Shape    |
+-----------+
```

Why it misleads: in UML the hollow triangle ALWAYS sits at and points to the more
general type (the base). Reversing it suggests `Shape : Circle`, the opposite of
the real `Circle : Shape`. Readers infer the wrong type hierarchy and the wrong
substitutability (Liskov) direction.

FIX: the triangle points UP to the base. `Derived ---|> Base`. A `Circle` is a
`Shape`, so the arrowhead is on the `Shape` end.

```csharp
public abstract class Shape { public abstract double Area(); }
public sealed class Circle : Shape { /* ... */ }   // Circle --|> Shape
```

## 3. Solid triangle used for interface implementation

Symptom: a class-to-interface link drawn with a SOLID line and hollow triangle
(the generalization symbol) instead of a DASHED line.

WRONG:

```
+-------------+
|  IShape     |   «interface»
+-------------+
      ^
      |   (solid line)   // looks like class inheritance
+-------------+
|  Square     |
+-------------+
```

Why it misleads: a solid triangle means class inheritance (generalization). Using
it for an interface hides that `IShape` is a contract, not a base class, and
obscures that C# allows many interfaces but one base class. A reader may assume
shared implementation that does not exist.

FIX: realization uses a DASHED line with the hollow triangle. `Square ..|> IShape`.

```csharp
public interface IShape { double Area(); }
public sealed class Square : IShape { public required double Side { get; init; }
    public double Area() => Side * Side; }
```

## 4. Modeling a dependency as a stored association

Symptom: a transient use (a method parameter or local) drawn as a solid
association line, implying the type holds a field it does not.

WRONG:

```
+-----------+        +-----------+
| Report    |------->| IPrinter  |   // solid line implies a stored field
+-----------+        +-----------+
```

```csharp
public sealed class Report
{
    public void Print(IPrinter printer) => printer.Send("...");  // param only
}
```

Why it misleads: the solid association line says `Report` has an `IPrinter`
field, suggesting state and lifetime coupling. In reality `Report` only borrows
an `IPrinter` for one call. The wrong arrow inflates the perceived coupling and
may trigger needless DI registration or disposal handling.

FIX: use a DASHED dependency arrow for parameters, locals, and return types that
are not stored. Switch to a solid association ONLY when a field/property holds
the reference.

```
+-----------+        +-----------+
| Report    |- - - ->| IPrinter  |   // dashed = transient dependency
+-----------+        +-----------+
```

## 5. Over-detailed diagram

Symptom: a diagram meant to show ONE pattern lists every property, backing field,
ToString, equality member, and private helper, so the one relationship that
matters is buried.

WRONG: a Strategy diagram where the `Context` box has twenty members and three
unrelated associations, hiding the single `IStrategy` link that defines the
pattern.

Why it misleads: UML's value is selective emphasis. A diagram that mirrors the
source line-for-line gives no more insight than the source and costs more to read
and maintain. It also drifts faster, every new private helper invalidates it.

FIX: show only the members and relationships that carry the idea being
communicated. For a Strategy diagram, show `Context`, its one `IStrategy`
reference, the interface, and the concrete strategies, nothing else. Omit
constructors, trivial accessors, and unrelated collaborators.

## 6. Diagram disagrees with the code

Symptom: the committed diagram shows an interface, multiplicity, or relationship
that the current code no longer has (a renamed type, a removed observer list, a
`1` that should be `0..*`).

Why it fails in .NET practice: an out-of-date diagram is actively harmful, worse
than no diagram, because readers trust it and code against the wrong mental model.
Refactoring tools update the C#; nothing updates a hand-drawn PNG.

FIX:
- Keep diagrams as TEXT (Mermaid `classDiagram` or PlantUML) in the repo next to
  the code so they are diffable and reviewable in pull requests.
- Treat a structural change to the code as a required edit to the diagram, the
  same way you would update a test.
- When in doubt, regenerate or delete the diagram rather than leave a stale one.

```mermaid
classDiagram
    class Context {
        -IStrategy strategy
        +Execute() void
    }
    class IStrategy {
        <<interface>>
        +Do() void
    }
    Context o--> IStrategy
    IStrategy <|.. ConcreteA
    IStrategy <|.. ConcreteB
```

## 7. Confusing multiplicity ends

Symptom: multiplicity numbers placed on the wrong end, so `1 ---- 0..*` is read
backwards and the collection ends up on the wrong side.

WRONG: drawing `Author 0..* ---- 1 Book` when one author writes many books.

Why it misleads: the multiplicity at the FAR end states how many of THAT type
each near instance links to. Swapping them inverts the cardinality, suggesting
each book has many authors and each author has one book.

FIX: place the "many" multiplicity next to the type there are many OF.
`Author 1 ---- 0..* Book`: one author, many books; each book has exactly one
author.

```csharp
public sealed class Author { public List<Book> Books { get; } = []; }       // 1 -> 0..*
public sealed class Book   { public required Author Writer { get; init; } }  // 0..* -> 1
```

## Sources

- https://dotnettutorials.net/lesson/uml-class-diagrams/
- https://dotnettutorials.net/course/dot-net-design-patterns/
- https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/inheritance
- https://learn.microsoft.com/dotnet/csharp/fundamentals/types/interfaces
- https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers

Verified 2026-06-20.
