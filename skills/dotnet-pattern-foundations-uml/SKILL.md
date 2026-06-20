---
name: dotnet-pattern-foundations-uml
description: >
  Use when you need to read or draw a class diagram to communicate an
  object-oriented design or a Gang-of-Four pattern, when a tutorial or book
  shows boxes with arrows and you cannot tell which line means "owns" vs
  "references" vs "implements", or when you want to sketch a design before
  writing the C#.
  Prevents the classic mistakes: confusing aggregation with composition,
  pointing inheritance arrows the wrong way, over-detailing diagrams, and
  drawing a diagram that contradicts the actual code.
  Covers UML class-box notation, visibility (+ - # ~), abstract and interface
  stereotypes, static underlining, all six relationship arrows (association,
  aggregation, composition, generalization, realization, dependency),
  multiplicity, reading a GoF pattern diagram, and Mermaid/PlantUML rendering.
  Targets C# 13 / .NET 10.
  Keywords: UML, class diagram, unified modeling language, how do I draw a
  class diagram, what does the diamond mean, hollow diamond vs filled diamond,
  aggregation vs composition, association arrow, dependency arrow, dashed arrow
  UML, hollow triangle inheritance, realization, generalization, multiplicity,
  0..*, 1..*, plus minus visibility, «interface» stereotype, Mermaid
  classDiagram, PlantUML, how to read a design pattern diagram, map UML to C#.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# UML Class Diagrams for Design Patterns

Intent: communicate the static structure of an object-oriented design, the
classes and the relationships between them, in a notation that maps directly to
C# so a diagram and its code agree.

UML (Unified Modeling Language) is notation, not a runtime artifact. Every
diagram element corresponds to a concrete C# construct. This skill teaches the
subset needed to read and draw the Gang-of-Four pattern diagrams.

## Quick Reference

Visibility markers (left of each member name):

| UML | C# modifier | Meaning |
|-----|-------------|---------|
| `+` | `public` | visible everywhere |
| `-` | `private` | visible only inside the class |
| `#` | `protected` | visible to the class and its subclasses |
| `~` | `internal` | visible inside the same assembly |

Member styling:

| Style | Means | C# |
|-------|-------|-----|
| *italic* class name | abstract class | `abstract class` |
| `«interface»` over name | interface stereotype | `interface` |
| *italic* operation | abstract method | `abstract` member |
| <u>underlined</u> member | static member | `static` |

The six relationships (covered in full below):

| Relationship | Arrow | C# meaning |
|--------------|-------|------------|
| Association | solid line, open arrowhead | a field/property reference (uses-a / has-a) |
| Aggregation | solid line, hollow diamond | has-a, shared lifetime (injected, not owned) |
| Composition | solid line, filled diamond | owns-a, exclusive lifetime (created and destroyed by owner) |
| Generalization | solid line, hollow triangle | `: BaseClass` (is-a) |
| Realization | dashed line, hollow triangle | `: IInterface` (implements) |
| Dependency | dashed line, open arrowhead | transient use (a method parameter, local, return) |

## Decision Tree

```
Do I even need a diagram?
├─ Explaining structure to a human / picking a pattern? -> YES, draw it.
├─ A relationship is non-obvious from the code? -> YES, draw that part only.
└─ It just restates trivial code 1:1? -> NO, the code is the diagram.

Which relationship arrow?
├─ One type STORES a reference to another?
│   ├─ Does the holder CREATE and OWN it (dies with it)? -> Composition (filled diamond)
│   ├─ Is it PASSED IN and outlives/shared? ----------------> Aggregation (hollow diamond)
│   └─ Just a plain reference, ownership unimportant? ------> Association (open arrow)
├─ One type only TOUCHES another transiently (param/local)? -> Dependency (dashed arrow)
├─ B extends a class A? --------------------------------------> Generalization (hollow triangle)
└─ B implements interface I? --------------------------------> Realization (dashed triangle)
```

Aggregation vs Composition is the most-confused pair. Rule: if removing the
whole object would (and should) destroy the part, it is composition; if the part
can exist independently, it is aggregation.

## Structure

The class box has three compartments, top to bottom:

```
+-----------------------------+
|          ClassName          |   <- name (italic if abstract, «interface» stereotype)
+-----------------------------+
| - field : Type              |   <- attributes (visibility + name : type)
| + Property : Type           |
+-----------------------------+
| + Operation(arg : T) : TRet |   <- operations (visibility + signature : return)
| # Helper() : void           |
+-----------------------------+
```

Maps to:

```csharp
public abstract class ClassName            // italic name -> abstract
{
    private Type field;                     // -  field : Type
    public Type Property { get; set; }      // +  Property : Type
    public TRet Operation(T arg) { ... }    // +  Operation(arg : T) : TRet
    protected void Helper() { }             // #  Helper() : void
}
```

## Patterns

The six relationship arrows, each with its text rendering and the C# it means.

### 1. Association (solid line, open arrowhead, uses-a / has reference)

The most general "has a reference to" link. Direction of the open arrowhead
shows who knows whom. Often carries multiplicity.

```
+--------+ 1      0..* +---------+
| Order  |------------>| LineItem|
+--------+             +---------+
```

```csharp
public sealed class Order
{
    public IReadOnlyList<LineItem> Items { get; } = [];   // Order -> 0..* LineItem
}
public sealed class LineItem { public required string Sku { get; init; } }
```

### 2. Aggregation (hollow diamond, has-a, SHARED lifetime)

A whole-part link where the part is supplied from outside and may be shared or
outlive the whole. Diamond sits on the WHOLE (container) end.

```
+--------+ <>------- 1..* +----------+
| Team   |               | Player   |
+--------+               +----------+
```

```csharp
public sealed class Team
{
    private readonly List<Player> _players;
    public Team(List<Player> players) => _players = players;  // passed in, not owned
}
public sealed class Player { public required string Name { get; init; } }
// A Player can move between Teams; disposing a Team does not destroy its Players.
```

### 3. Composition (filled diamond, owns-a, EXCLUSIVE lifetime)

A stronger whole-part link: the whole creates the part and the part cannot
outlive the whole. Filled diamond on the WHOLE end.

```
+--------+ <#>----- 1 +----------+
| House  |            | Kitchen  |
+--------+            +----------+
```

```csharp
public sealed class House
{
    private readonly Kitchen _kitchen = new();   // created and owned here
    // No external code hands a Kitchen in; it lives and dies with the House.
}
public sealed class Kitchen { }
```

### 4. Generalization / Inheritance (hollow triangle, is-a)

Subclass points to its base with a hollow (unfilled) triangle. Solid line.

```
        +-----------+
        |  Shape    |   (italic = abstract)
        +-----------+
              ^
              | (hollow triangle)
        +-----------+
        |  Circle   |
        +-----------+
```

```csharp
public abstract class Shape { public abstract double Area(); }
public sealed class Circle : Shape                       // Circle -|> Shape
{
    public required double Radius { get; init; }
    public override double Area() => Math.PI * Radius * Radius;
}
```

### 5. Realization / Implementation (dashed line, hollow triangle, implements)

Same triangle as inheritance but a DASHED line: a class realizes an interface.

```
        «interface»
        +-------------+
        | IShape      |
        +-------------+
              ^
              ¦ (dashed + hollow triangle)
        +-------------+
        | Square      |
        +-------------+
```

```csharp
public interface IShape { double Area(); }
public sealed class Square : IShape                      // Square ..|> IShape
{
    public required double Side { get; init; }
    public double Area() => Side * Side;
}
```

### 6. Dependency (dashed line, open arrowhead, transient use)

The weakest link: one type uses another only momentarily, typically as a method
parameter, local variable, or return type, without storing it.

```
+-----------+        +-----------+
| Report    |- - - ->| IPrinter  |
+-----------+        +-----------+
   void Print(IPrinter p)   (p is a parameter, not a field)
```

```csharp
public sealed class Report
{
    public void Print(IPrinter printer) => printer.Send("...");  // uses, never stores
}
public interface IPrinter { void Send(string content); }
```

### 7. Multiplicity

Numbers at each end say how many instances participate.

| Notation | Meaning |
|----------|---------|
| `1` | exactly one |
| `0..1` | zero or one (nullable reference) |
| `0..*` or `*` | zero or more (a collection) |
| `1..*` | one or more (non-empty collection) |
| `2..5` | a bounded range |

```
+--------+ 1     0..* +----------+
| Author |----------->| Book     |
+--------+            +----------+
```

```csharp
public sealed class Author { public List<Book> Books { get; } = []; }   // 1 -> 0..*
public sealed class Book   { public required Author Writer { get; init; } } // 0..* -> 1
```

### 8. Reading a GoF pattern diagram (Strategy, worked example)

Every GoF diagram is just these arrows combined. Strategy:

```
+----------------+        +-----------------+
|    Context     |<>----->|  «interface»    |
+----------------+ 1    1 |   IStrategy     |
| - strategy     |        +-----------------+
| + Execute()    |        | + Do() : void   |
+----------------+        +-----------------+
                                  ^
                                  ¦ (realization, dashed triangle)
                    +-------------+-------------+
                    |                           |
            +---------------+          +-----------------+
            | ConcreteA     |          | ConcreteB       |
            +---------------+          +-----------------+
            | + Do() : void |          | + Do() : void   |
            +---------------+          +-----------------+
```

Read it as: `Context` AGGREGATES one `IStrategy` (hollow diamond + association,
it is handed in), `ConcreteA`/`ConcreteB` REALIZE `IStrategy` (dashed triangle).

```csharp
public interface IStrategy { void Do(); }
public sealed class ConcreteA : IStrategy { public void Do() => Console.WriteLine("A"); }
public sealed class ConcreteB : IStrategy { public void Do() => Console.WriteLine("B"); }

public sealed class Context(IStrategy strategy)   // aggregation: injected
{
    public void Execute() => strategy.Do();
}
```

The same shape, with a delegate where the interface has one method, is the
idiomatic .NET form (`Func<>`/`Action<>`); see dotnet-pattern-behavioral-strategy.

### 9. Tooling: Mermaid and PlantUML

You rarely draw UML by hand. Mermaid `classDiagram` (renders in GitHub, VS Code,
many docs sites) and PlantUML both produce these diagrams from text. Tiny Mermaid
example of the Strategy diagram above:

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
    Context o--> IStrategy : aggregates
    IStrategy <|.. ConcreteA
    IStrategy <|.. ConcreteB
```

Mermaid arrow cheatsheet: `<|--` generalization, `<|..` realization,
`*--` composition, `o--` aggregation, `-->` association, `..>` dependency.

## .NET in the wild

- Realization: every `class Foo : IDisposable` is a dashed-triangle realization.
- Generalization: `class StringBuilder` types deriving from a base, `Stream`
  subclasses (`FileStream`, `MemoryStream`) generalize `Stream`.
- Aggregation: ASP.NET Core controllers that receive services via constructor
  injection aggregate them, the DI container owns the lifetime.
- Composition: a type that does `new HttpClient()` in its constructor and never
  exposes it composes that client (and usually should inject it instead).
- Dependency: any method taking `ILogger` or `CancellationToken` as a parameter
  depends on it without storing it.

## Anti-patterns (summary)

- NEVER use a filled diamond (composition) when the part is injected and shared,
  that is aggregation; the diamond marks who controls the lifetime.
- NEVER point the inheritance triangle from base to derived; it always points
  from the subclass TO the base (the more general type).
- NEVER use a solid-line triangle for an interface; realization is DASHED.
- NEVER store the type from a "dependency" relationship in a field; a stored
  reference is association/aggregation, not a dependency.
- NEVER cram every getter, setter, and private helper onto a diagram meant to
  show one pattern; show only the members that carry the relationship.
- NEVER let the diagram drift from the code; an out-of-date diagram is worse than
  none. Treat Mermaid-in-the-repo as the source of truth and review it in PRs.

Full symptom/fix detail in `references/anti-patterns.md`.

## Cross-references

- dotnet-pattern-foundations-oop-pillars
- dotnet-pattern-behavioral-strategy
- dotnet-pattern-behavioral-observer
- dotnet-pattern-core-overview

## Sources

- https://dotnettutorials.net/lesson/uml-class-diagrams/
- https://dotnettutorials.net/course/dot-net-design-patterns/
- https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers
- https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/inheritance
- https://learn.microsoft.com/dotnet/csharp/fundamentals/types/interfaces

Verified 2026-06-20.
