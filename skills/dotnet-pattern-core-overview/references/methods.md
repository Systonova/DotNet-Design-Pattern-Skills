# Core Overview : Methods and Structure

The formal background a selection guide rests on: the history of the catalog, the
definition of each category, how patterns relate, and the SOLID principles they serve.

## GoF history

The catalog comes from *Design Patterns: Elements of Reusable Object-Oriented Software*
(1994) by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides — the "Gang of
Four" (GoF). It records 23 recurring solutions, each as a named, structured form:
intent, motivation, applicability, structure, participants, collaborations,
consequences, and known uses. The book groups the 23 along two axes: PURPOSE
(creational, structural, behavioral) and SCOPE (class vs object). Modern .NET work
adds a fourth, informal ARCHITECTURAL group for app-composition patterns (Dependency
Injection, Repository, Unit of Work) that the framework itself standardizes.

A pattern is NOT a finished design or a library. It is a template you adapt to your
context. The value is twofold: a vetted structure for a recurring problem, and a shared
vocabulary that makes designs reviewable.

## Category definitions

### Creational (5 patterns)
Abstract the instantiation process so a system is independent of how its objects are
created, composed, and represented. They answer "who creates the object and how", and
let you swap concrete classes without touching client code. Members: Factory Method,
Abstract Factory, Builder, Prototype, Singleton.
- Class-scoped: Factory Method (uses inheritance to vary the created class).
- Object-scoped: Abstract Factory, Builder, Prototype, Singleton (delegate creation to
  another object).

### Structural (7 patterns)
Compose classes and objects into larger structures while keeping them flexible and
efficient. They answer "how are objects assembled". Members: Adapter, Facade, Decorator,
Bridge, Composite, Flyweight, Proxy.
- Class Adapter uses inheritance; the rest compose objects at runtime.

### Behavioral (11 patterns)
Concerned with algorithms and the assignment of responsibility between objects; they
describe the patterns of communication. They answer "how do objects collaborate".
Members: Iterator, Observer, Chain of Responsibility, State, Template Method, Command,
Visitor, Strategy, Interpreter, Mediator, Memento.
- Class-scoped: Template Method, Interpreter (use inheritance).
- Object-scoped: the rest (model how a group of objects cooperate).

### Architectural group (.NET, 3 patterns)
Not GoF, but standardized in modern .NET application design.
- Dependency Injection / IoC: invert control of construction; a container supplies
  collaborators by abstraction. Realized by `IServiceCollection`/`IServiceProvider`.
- Repository: a collection-like abstraction over persistence, hiding the data store.
- Unit of Work: track a set of changes and commit them atomically (EF Core's
  `DbContext` is itself a Unit of Work over its `DbSet<T>` repositories).

## Pattern relationships (combine and compete)

Patterns rarely appear alone. Knowing which ones combine or compete prevents misuse.

### Sibling pairs commonly confused
- Strategy vs State. Same structure (an object delegates to a swappable inner object),
  different intent. STRATEGY: the client picks the algorithm; the strategies do not know
  about each other. STATE: the object transitions itself between states; states often
  trigger the next transition. If the caller chooses, it is Strategy; if the object's
  own lifecycle chooses, it is State. -> `dotnet-pattern-behavioral-strategy`,
  `dotnet-pattern-behavioral-state`.
- Factory Method vs Abstract Factory. Factory Method creates ONE product via a single
  overridable method. Abstract Factory creates FAMILIES of related products via a set of
  methods, and is frequently implemented using several Factory Methods.
  -> `dotnet-pattern-creational-factory-method`, `dotnet-pattern-creational-abstract-factory`.
- Proxy vs Decorator vs Adapter. All wrap one object. PROXY keeps the same interface and
  controls access (lazy, remote, security, caching) — the client does not know it is
  there. DECORATOR keeps the same interface and ADDS behavior, stackably. ADAPTER CHANGES
  the interface so an incompatible client can use the object. Intent distinguishes them:
  control vs augment vs convert. -> `dotnet-pattern-structural-proxy`,
  `dotnet-pattern-structural-decorator`, `dotnet-pattern-structural-adapter`.
- Facade vs Adapter. Facade defines a NEW simpler interface over a whole subsystem;
  Adapter conforms an existing object to an EXISTING expected interface.
  -> `dotnet-pattern-structural-facade`.

### Patterns that compose
- Composite + Iterator + Visitor. A Composite builds a tree; an Iterator walks it; a
  Visitor adds operations across the node types without modifying them. The three are a
  classic trio for tree-shaped data. -> `dotnet-pattern-structural-composite`,
  `dotnet-pattern-behavioral-iterator`, `dotnet-pattern-behavioral-visitor`.
- Command + Memento. Command encapsulates an action; Memento captures the state needed
  to undo it. Together they implement undo/redo stacks.
  -> `dotnet-pattern-behavioral-command`, `dotnet-pattern-behavioral-memento`.
- Abstract Factory + Singleton. A factory is often registered as a single shared
  instance (a DI singleton). -> `dotnet-pattern-creational-abstract-factory`,
  `dotnet-pattern-architectural-dependency-injection`.
- Builder + Fluent Interface. Builder assembles a complex object; the fluent interface
  is the chained API that drives it. -> `dotnet-pattern-creational-builder`.
- Repository + Unit of Work + DI. Repositories expose collections; a Unit of Work commits
  them together; DI wires both into consumers. -> `dotnet-pattern-architectural-repository`,
  `dotnet-pattern-architectural-unit-of-work`, `dotnet-pattern-architectural-dependency-injection`.
- Decorator + Factory/DI. Decorators are typically composed at registration time; .NET DI
  supports decoration when wiring services. -> `dotnet-pattern-structural-decorator`.
- Strategy + Factory. A factory chooses which Strategy to hand back based on input.
  -> `dotnet-pattern-behavioral-strategy`, `dotnet-pattern-creational-factory-method`.
- Mediator vs Observer. Both decouple senders from receivers. Mediator centralizes the
  logic of WHO talks to WHOM in one hub; Observer broadcasts an event to anonymous
  subscribers. -> `dotnet-pattern-behavioral-mediator`, `dotnet-pattern-behavioral-observer`.
- Chain of Responsibility vs Decorator. Both build a linked pipeline. A chain may STOP at
  the first handler that handles the request; decorators always pass through and augment.
  -> `dotnet-pattern-behavioral-chain-of-responsibility`, `dotnet-pattern-structural-decorator`.

## SOLID principles note

Most patterns exist to satisfy one or more SOLID principles. Pick the pattern that buys
the principle you need; if no principle is at risk, do not add the pattern.

- SRP (Single Responsibility): Command, Visitor, and Mediator pull a distinct
  responsibility out of an overloaded class.
- OCP (Open/Closed): Strategy, Decorator, Template Method, State, and Factory Method let
  you EXTEND behavior with new classes instead of MODIFYING existing ones. This is the
  single most common reason a GoF pattern earns its keep.
- LSP (Liskov Substitution): patterns that rely on polymorphic substitution (Strategy,
  State, Template Method, Abstract Factory) require that subtypes honor the base
  contract; violating LSP breaks them.
- ISP (Interface Segregation): Adapter and Facade narrow a fat or wrong interface to the
  one a client actually needs.
- DIP (Dependency Inversion): Dependency Injection, Abstract Factory, Factory Method, and
  Strategy make high-level code depend on ABSTRACTIONS, with concretes supplied from
  outside. DI is the framework-level realization of DIP.

Rule of thumb: a pattern that does not improve an SRP/OCP/DIP property in your specific
code is decoration, not design. Prefer the plain language feature (a `Func<>`, a `record`,
a `switch` expression, a DI registration) until the principle benefit is real.

## Sources

- DotNetTutorials Design Patterns course: https://dotnettutorials.net/course/dot-net-design-patterns/
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Service lifetimes: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#service-lifetimes
- Observer design pattern in .NET: https://learn.microsoft.com/dotnet/standard/events/observer-design-pattern
- Iterators (`yield`): https://learn.microsoft.com/dotnet/csharp/iterators

Verified 2026-06-20.
