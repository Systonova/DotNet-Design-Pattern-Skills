# Four Pillars of OOP: Structure and C# Surface

The formal definition of each pillar, the C# constructs that realize it, and the
relationship to the design patterns and SOLID principles.

## The four pillars, formally

| Pillar | Definition | Realized in C# by | Guards against |
| --- | --- | --- | --- |
| Encapsulation | Bind data and the operations on it into one unit; restrict direct access to internal state. | `private` fields + properties; `init`/`readonly`/`required`; read-only collection views. | Invalid state, uncontrolled mutation, broken invariants. |
| Abstraction | Expose a simplified, intent-revealing surface; hide implementation. | `interface`, `abstract class`, `abstract` members. | Callers coupling to mechanism instead of contract. |
| Inheritance | A derived type acquires and specializes the members of a base type along an is-a relationship. | `class D : B`; `virtual`/`override`/`abstract`/`sealed`/`base`. | Code duplication (when used well); rigidity (when overused). |
| Polymorphism | A single interface drives many implementations selected at run time (or many types from one definition). | Virtual dispatch; overloading; generics `<T>`. | `switch`/type-code branching; copy-paste per type. |

## Access modifiers (encapsulation surface)

| Modifier | Visible to | Typical use |
| --- | --- | --- |
| `private` | the declaring type only | fields, helper methods (default for fields) |
| `private protected` | declaring type or derived types in the same assembly | protected extension points kept in-assembly |
| `protected` | declaring type or any derived type | members a subclass may use/override |
| `internal` | the same assembly | assembly-internal types/APIs |
| `protected internal` | same assembly OR any derived type | rarely needed; broadest non-public |
| `public` | any code referencing the assembly | the deliberate, supported API surface |

Members default to `private`; top-level types default to `internal`. ALWAYS choose the narrowest modifier that still works.

## Property vs field: the API surface

```csharp
public sealed class Temperature
{
    private double _celsius;                         // backing field, private

    public double Celsius                            // full property: validate on set
    {
        get => _celsius;
        set => _celsius = value >= -273.15
            ? value
            : throw new System.ArgumentOutOfRangeException(nameof(value));
    }

    public double Fahrenheit => _celsius * 9 / 5 + 32; // computed, get-only
    public required string Sensor { get; init; }       // set once, at construction
}
```

- Auto-property: `public int Count { get; private set; }` — compiler creates the backing field.
- `init` accessor: settable in an object initializer or constructor, immutable after.
- Expression-bodied property: `public double Area => W * H;` — computed, no backing field.
- A field-to-property change is a binary-breaking change. Start with a property on any member that crosses the type boundary.

## Inheritance keywords

| Keyword | Where | Effect |
| --- | --- | --- |
| `virtual` | base member | may be overridden by derived types; provides a default body |
| `abstract` | base member / class | no body; derived MUST override; class cannot be instantiated |
| `override` | derived member | replaces the base implementation; participates in virtual dispatch |
| `sealed` | class / overriding member | class: cannot be inherited; member: stops further overriding |
| `base` | inside derived | calls the base constructor or a base member implementation |
| `new` | derived member | HIDES (does not override) a base member — usually a mistake; avoid |

`override` vs `new`: `override` is chosen by the object's runtime type (polymorphism); `new` is chosen by the reference's compile-time type (hiding). Hiding silently changes behavior depending on the reference type and is almost always wrong.

## Polymorphism: three forms

1. Subtype / runtime (inclusion) polymorphism — a `Base` reference invokes the derived `override`. Powered by the method table; resolved at run time.
2. Ad-hoc polymorphism — method **overloading**: same name, different parameter lists, resolved at compile time by overload resolution. Operator overloading is the same idea.
3. Parametric polymorphism — **generics**: one definition, many type arguments, with `where` constraints for capability. Type-safe and allocation-free for value types (no boxing).

## Abstract class vs interface

| | `abstract class` | `interface` |
| --- | --- | --- |
| State (fields) | yes | no (only static fields) |
| Constructors | yes | no |
| Implementation | yes (concrete + abstract members) | default interface methods allowed, but no instance state |
| Multiple inheritance | one base class only | a type may implement many |
| Access modifiers on members | full | members effectively public (DIMs can vary) |
| Best for | shared state + behavior under a real is-a | a capability/contract a type opts into |

Default to an interface; choose an abstract class only when subtypes genuinely share state and implementation.

## Text UML

```
              <<abstract>>
              +-----------+
              |   Shape   |  Area(): double {abstract}   <-- abstraction + inheritance root
              +-----------+  Describe(): string
                   ^  (generalization / is-a)
        -----------+-----------
        |                     |
   +---------+          +-----------+
   | Circle  |          | Rectangle |   override Area()  <-- polymorphism (virtual dispatch)
   +---------+          +-----------+

   +------------------+
   |   BankAccount    |   _balance:decimal {private}     <-- encapsulation
   +------------------+   Deposit(amount) / TryWithdraw  (guard invariants)
   |  Entries: IReadOnlyList<string>  (read-only view)   |
   +------------------+
```

## Relationship to patterns and principles

- Polymorphism + abstraction underpin Strategy, State, Template Method, Command, Observer, Visitor — every behavioral pattern dispatches through a base type or interface.
- Inheritance + the substitutability rule are the subject of the Liskov Substitution Principle; misuse breaks it.
- Open/Closed is achieved by adding a new subtype/implementation (polymorphism) instead of editing a `switch`.
- Encapsulation is the precondition for the Memento, Proxy, and Facade patterns (they rely on hidden state and a controlled surface).
- "Favor composition over inheritance" governs *when not* to reach for the inheritance pillar (see `dotnet-pattern-foundations-composition-over-inheritance`).

## Consequences

| Benefit | Liability |
| --- | --- |
| Encapsulation localizes change and enforces invariants. | Over-encapsulation (a property/method for every field with no logic) adds ceremony. |
| Abstraction decouples callers from detail and enables testing/mocking. | A leaky abstraction couples callers to the very detail it hid. |
| Inheritance removes duplication and enables polymorphism. | Deep/incidental hierarchies are rigid; base changes ripple to all subtypes. |
| Polymorphism removes type-code branching and supports OCP. | Virtual dispatch is slightly slower than a direct call and obscures the concrete target. |

## Sources

- DotNetTutorials Object-Oriented Programming (OOPs) in C#: https://dotnettutorials.net/lesson/object-oriented-programming-csharp/
- DotNetTutorials Inheritance in C#: https://dotnettutorials.net/lesson/inheritance-c-sharp/
- DotNetTutorials Abstract Class and Abstract Methods in C#: https://dotnettutorials.net/lesson/abstract-class-abstract-methods-csharp/
- Object-oriented programming (C#): https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/
- Inheritance (C#): https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/inheritance
- Access modifiers (C#): https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers
- Generics (C#): https://learn.microsoft.com/dotnet/csharp/fundamentals/types/generics

Verified 2026-06-20.
