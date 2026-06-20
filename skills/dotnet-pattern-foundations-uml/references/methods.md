# UML Class Diagrams: Full Notation Reference

The complete notation table for reading and drawing class diagrams that map
cleanly to C# 13 / .NET 10. This is notation, so the "API surface" here is the
notation itself plus the C# constructs each symbol denotes.

## 1. The class box

Three stacked compartments. The lower two may be omitted when irrelevant.

```
+-------------------------------+
|         «stereotype»          |   optional stereotype line, e.g. «interface»
|          ClassName            |   name compartment (required)
+-------------------------------+
| <visibility> name : Type      |   attribute compartment (fields/properties)
+-------------------------------+
| <visibility> Op(p : T) : TRet |   operation compartment (methods)
+-------------------------------+
```

Name-compartment conventions:

| Appearance | Meaning | C# |
|------------|---------|-----|
| `ClassName` (upright) | concrete class | `class` / `sealed class` |
| *ClassName* (italic) | abstract class | `abstract class` |
| `«interface»` above name | interface | `interface` |
| `«enumeration»` above name | enum type | `enum` |
| `«record»` (common convention) | value-semantic type | `record` |

## 2. Visibility table (every marker)

The marker is the first character of an attribute or operation line.

| UML marker | Access | C# keyword | Visible to |
|------------|--------|-----------|------------|
| `+` | public | `public` | any code referencing the type |
| `-` | private | `private` | only the declaring type |
| `#` | protected | `protected` | the type and derived types |
| `~` | package/internal | `internal` | the same assembly |

Combined modifiers (UML has no symbol; annotate or rely on stereotype/styling):

| C# | Convention on the diagram |
|----|---------------------------|
| `protected internal` | `#~` annotation or a note |
| `private protected` | a note; rarely diagrammed |

## 3. Member styling

| Styling | Meaning | C# |
|---------|---------|-----|
| <u>underline</u> | static member | `static` field/method |
| *italic* operation | abstract operation | `abstract` method (no body) |
| operation with `{ }` body note | default/virtual | `virtual` method |
| `name : Type` | typed attribute | field or property of that type |
| `Op(p : T) : TRet` | operation with params and return | method signature |
| `Op()` with no return | returns void | `void Op()` |
| `/derivedAttr` (leading slash) | derived/computed attribute | a computed property |

Property note: UML does not distinguish a field from a C# auto-property; both
appear in the attribute compartment as `+ Name : Type`. Use a get/set note only
when it matters.

## 4. The six relationships (complete)

Listed weakest to strongest semantic coupling, each with its line style,
end decoration, text rendering, and exact C# meaning.

### 4.1 Dependency

- Line: dashed. End: open (stick) arrowhead pointing at the supplier.
- Meaning: the client uses the supplier transiently, a parameter, local
  variable, or return type, and does NOT keep a reference.
- Text: `Client - - -> Supplier`
- C#: `void M(Supplier s)`, `Supplier Make()`, `var x = new Supplier()` inside a
  method body.

### 4.2 Association

- Line: solid. End: open arrowhead (navigable direction); a plain solid line
  means bidirectional/unspecified navigability.
- Meaning: a structural link, the source holds a reference (field/property) to
  the target. Ownership/lifetime is not asserted.
- Text: `Source --------> Target`
- C#: `private Target _t;` or `public Target T { get; set; }`.
- May carry: role names at each end, multiplicity, an association name.

### 4.3 Aggregation (shared whole-part)

- Line: solid. End: HOLLOW (unfilled) diamond on the WHOLE/container end; arrow
  optional on the part end.
- Meaning: has-a where the part is provided externally and may be shared between
  wholes or outlive the whole. Whole does not control the part's lifetime.
- Text: `Whole <>-------- Part`
- C#: the part is passed into the constructor or a setter:
  `Team(List<Player> players)`.

### 4.4 Composition (exclusive whole-part)

- Line: solid. End: FILLED (solid) diamond on the WHOLE end.
- Meaning: owns-a; the whole creates the part and the part's lifetime is bounded
  by the whole's. Deleting the whole deletes the part. Implies multiplicity `1`
  (or `0..1`) at the whole end.
- Text: `Whole <#>------- Part`   (`<#>` here denotes a FILLED diamond in ASCII)
- C#: the whole instantiates the part itself and never leaks ownership:
  `private readonly Kitchen _k = new();`.

### 4.5 Generalization (inheritance)

- Line: solid. End: HOLLOW triangle pointing at the BASE (more general) type.
- Meaning: is-a; subclass inherits from a base class.
- Text: subclass `--|>` base, drawn pointing up to the base.
- C#: `class Derived : Base`.

### 4.6 Realization (interface implementation)

- Line: DASHED. End: HOLLOW triangle pointing at the interface.
- Meaning: a class realizes (implements) an interface contract.
- Text: class `..|>` interface.
- C#: `class Concrete : IContract`.

### Summary arrow table

| Relationship | Line | End decoration | Points at | C# |
|--------------|------|----------------|-----------|-----|
| Dependency | dashed | open arrowhead | supplier | method param/local/return |
| Association | solid | open arrowhead | target | stored field/property |
| Aggregation | solid | hollow diamond | whole | injected reference, shared |
| Composition | solid | filled diamond | whole | owned `new`, exclusive |
| Generalization | solid | hollow triangle | base class | `: BaseClass` |
| Realization | dashed | hollow triangle | interface | `: IInterface` |

## 5. Multiplicity (complete)

Placed at each END of an association/aggregation/composition line.

| Notation | Lower..Upper | Meaning | Typical C# |
|----------|--------------|---------|------------|
| `1` | 1..1 | exactly one (required) | `required T X` |
| `0..1` | 0..1 | optional single | `T? X` |
| `*` or `0..*` | 0..N | any number incl. zero | `List<T>` (may be empty) |
| `1..*` | 1..N | at least one | non-empty collection (invariant enforced) |
| `n` | n..n | exactly n | fixed-size array `T[n]` |
| `m..n` | m..n | bounded range | collection with a validated size |

Reading direction: the multiplicity at the FAR end tells you how many of THAT
type each instance of the NEAR type is linked to. `Author 1 ---- 0..* Book`
means one Author has zero-or-more Books and each Book has exactly one Author.

## 6. Other annotations

| Symbol | Meaning |
|--------|---------|
| role name near a line end | the field/property name on that side |
| `{abstract}` next to a name | abstract (alternative to italics) |
| `{readOnly}` | immutable member (`init`/`readonly`) |
| `{ordered}` | the collection preserves order (`List<T>`) |
| note box (dog-eared rectangle) | free-text comment attached by a dashed line |
| `+`/`-` on a nested element | inner/nested type visibility |

## 7. Consequences (benefits and liabilities)

| Benefit | Liability |
|---------|-----------|
| Communicates structure faster than reading source | Drifts from code if not maintained |
| Distinguishes ownership (composition) from sharing (aggregation), which code alone hides | Aggregation/composition is a judgement call, easy to get wrong |
| GoF patterns are defined by their diagrams, so reading UML unlocks the catalog | Over-detailed diagrams obscure the one idea they should show |
| Tool-rendered (Mermaid/PlantUML) diagrams can live in the repo and be reviewed | Notation has dialects; teams must agree on conventions |

## 8. Relationship to other skills

- The arrows here are exactly the relationships exercised by every GoF pattern
  diagram in this package; see dotnet-pattern-core-overview for the catalog.
- Generalization/realization express the inheritance and interface pillars from
  dotnet-pattern-foundations-oop-pillars.
- The Strategy and Observer diagrams are worked end-to-end in
  dotnet-pattern-behavioral-strategy and dotnet-pattern-behavioral-observer.

## Sources

- https://dotnettutorials.net/lesson/uml-class-diagrams/
- https://dotnettutorials.net/course/dot-net-design-patterns/
- https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers
- https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/inheritance
- https://learn.microsoft.com/dotnet/csharp/fundamentals/types/interfaces

Verified 2026-06-20.
