# INDEX : .NET Design Patterns Skill Catalog

27 deterministic Claude AI skills for the Gang-of-Four and related design patterns in
C# 13 / .NET 10, mirroring the
[DotNetTutorials Design Patterns course](https://dotnettutorials.net/course/dot-net-design-patterns/).

## Summary

| Category | Skills | Focus |
|----------|:------:|-------|
| **core** | 1 | Pattern catalog, choosing a pattern, category map |
| **creational** | 5 | Object creation: factories, builder, prototype, singleton |
| **structural** | 7 | Composition: adapter, facade, decorator, bridge, composite, flyweight, proxy |
| **behavioral** | 11 | Interaction: iterator, observer, CoR, state, template method, command, visitor, strategy, interpreter, mediator, memento |
| **architectural** | 3 | DI / IoC, Repository, Unit of Work |
| **principles** | 6 | SOLID: overview + SRP, OCP, LSP, ISP, DIP |
| **foundations** | 3 | Four pillars of OOP, composition over inheritance, UML |
| **Total** | **36** | |

All skills live flat under `skills/<name>/` for Claude Code plugin auto-discovery.

## Core (1)

| Skill | Use when |
|-------|----------|
| `dotnet-pattern-core-overview` | Choosing which pattern fits a problem, understanding the three GoF categories, or learning how the patterns relate; a routing skill that points to the specific pattern skills |

## Creational (5)

| Skill | Use when |
|-------|----------|
| `dotnet-pattern-creational-factory-method` | Deferring which concrete type to instantiate to a subclass/method; replacing scattered `new`; Simple/Static Factory and Factory Method (both) |
| `dotnet-pattern-creational-abstract-factory` | Creating families of related objects that must vary together (e.g. a UI theme's controls); Abstract Factory vs Factory Method |
| `dotnet-pattern-creational-builder` | Constructing a complex object step by step; killing telescoping constructors; the Fluent Interface (method chaining) |
| `dotnet-pattern-creational-prototype` | Cloning an existing object instead of building anew; Shallow Copy vs Deep Copy, `MemberwiseClone`, `ICloneable`, copy constructors |
| `dotnet-pattern-creational-singleton` | Guaranteeing one instance; thread-safe singleton, `Lazy<T>`, eager vs lazy, Singleton vs static class, why it is sealed, and the DI-singleton alternative |

## Structural (7)

| Skill | Use when |
|-------|----------|
| `dotnet-pattern-structural-adapter` | Making an incompatible interface usable by a client; wrapping a legacy/third-party API |
| `dotnet-pattern-structural-facade` | Giving a simple front to a complicated subsystem |
| `dotnet-pattern-structural-decorator` | Adding behavior to an object at runtime without changing its class; `Stream` stacking, middleware |
| `dotnet-pattern-structural-bridge` | Decoupling an abstraction from its implementation so both vary independently |
| `dotnet-pattern-structural-composite` | Treating individual objects and compositions uniformly; tree structures |
| `dotnet-pattern-structural-flyweight` | Sharing many fine-grained objects to save memory; intrinsic vs extrinsic state, string interning |
| `dotnet-pattern-structural-proxy` | A stand-in that controls access: Virtual, Remote, Protection/Firewall, Cache, Logging, Synchronization, Smart Reference; Proxy vs Decorator vs Adapter |

## Behavioral (11)

| Skill | Use when |
|-------|----------|
| `dotnet-pattern-behavioral-iterator` | Sequential access without exposing internals; `IEnumerator<T>`, `yield return`, custom iterators |
| `dotnet-pattern-behavioral-observer` | Notifying many dependents when one object changes; `event`, `IObservable<T>` |
| `dotnet-pattern-behavioral-chain-of-responsibility` | Passing a request along a chain of handlers; ASP.NET Core middleware |
| `dotnet-pattern-behavioral-state` | Changing an object's behavior when its internal state changes; replacing big state `switch`es |
| `dotnet-pattern-behavioral-template-method` | Fixing an algorithm's skeleton while letting subclasses fill steps |
| `dotnet-pattern-behavioral-command` | Encapsulating a request as an object; undo/redo, queues, `ICommand` |
| `dotnet-pattern-behavioral-visitor` | Adding operations to an object structure without changing its classes; double dispatch |
| `dotnet-pattern-behavioral-strategy` | Selecting an algorithm at runtime; `Func<>`, DI-injected strategies |
| `dotnet-pattern-behavioral-interpreter` | Evaluating sentences in a small language/grammar; expression trees |
| `dotnet-pattern-behavioral-mediator` | Centralizing complex many-to-many communication; MediatR |
| `dotnet-pattern-behavioral-memento` | Capturing and restoring an object's state without breaking encapsulation; undo |

## Architectural (3)

| Skill | Use when |
|-------|----------|
| `dotnet-pattern-architectural-dependency-injection` | Inverting control of dependencies; constructor/property/method injection; `IServiceCollection`, lifetimes (Singleton/Scoped/Transient) |
| `dotnet-pattern-architectural-repository` | Abstracting data access behind a collection-like interface; Repository and Generic Repository over EF Core |
| `dotnet-pattern-architectural-unit-of-work` | Coordinating multiple repository changes in one transaction; over `DbContext.SaveChanges` |

## Principles : SOLID (6)

| Skill | Use when |
|-------|----------|
| `dotnet-pattern-principles-solid-overview` | Learning what SOLID is, which principle a code smell violates, or how SOLID enables the GoF patterns |
| `dotnet-pattern-principles-single-responsibility` | A class has more than one reason to change; splitting a god class into focused responsibilities (SRP) |
| `dotnet-pattern-principles-open-closed` | A growing `switch`/`if-else` you must edit for every new type; extending behavior without modifying tested code (OCP) |
| `dotnet-pattern-principles-liskov-substitution` | A subclass breaks code that works with the base type; Rectangle/Square, `NotSupportedException` overrides (LSP) |
| `dotnet-pattern-principles-interface-segregation` | A fat interface forces classes to implement methods they do not use; splitting into role interfaces (ISP) |
| `dotnet-pattern-principles-dependency-inversion` | High-level code `new`s concrete low-level types; depending on abstractions (DIP, the principle behind DI) |

## Foundations : OOP + UML (3)

| Skill | Use when |
|-------|----------|
| `dotnet-pattern-foundations-oop-pillars` | Encapsulation, abstraction, inheritance, polymorphism in C#; abstract class vs interface, property vs field, virtual vs sealed |
| `dotnet-pattern-foundations-composition-over-inheritance` | Choosing has-a over is-a; the Fragile Base Class Problem; refactoring brittle inheritance to composition |
| `dotnet-pattern-foundations-uml` | Reading or drawing UML class diagrams; association vs aggregation vs composition vs inheritance arrows; Mermaid/PlantUML |

## Discovery

- Claude Code plugin: [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json)
- npm-agentskills manifest: [package.json](package.json) `agents.skills[]`
- OpenAI Codex: [agents/openai.yaml](agents/openai.yaml)

## Adaptation contract

Every skill follows [docs/DOTNET-PATTERN-ADAPTATION-SPEC.md](docs/DOTNET-PATTERN-ADAPTATION-SPEC.md).
