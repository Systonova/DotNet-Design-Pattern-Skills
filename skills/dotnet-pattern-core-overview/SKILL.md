---
name: dotnet-pattern-core-overview
description: >
  Use when you have a design problem but do not yet know which pattern fits, e.g.
  "I must add behavior to one object at runtime", "I need exactly one instance",
  "I have several interchangeable algorithms", "I want to notify many objects on
  change", "I need to build a complex object step by step", "two interfaces are
  incompatible", "I must control access to an object", or "I need undo/redo".
  Prevents picking the wrong pattern, pattern-itis, and over-engineering simple
  code that a plain language feature would handle. Covers the GoF catalog
  (Creational, Structural, Behavioral) plus the .NET architectural group
  (Dependency Injection, Repository, Unit of Work), how to choose between them,
  and where the BCL already ships each pattern. Targets C# 13 / .NET 10.
  Keywords: design patterns, GoF, Gang of Four, which pattern should I use,
  pattern selection, pattern catalog, decision tree, creational structural
  behavioral, how do I choose a design pattern, pattern overview, when to use a
  pattern, over-engineering, pattern-itis, .NET idiomatic patterns.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Design Patterns in .NET : Overview

A catalog and selection guide that routes a described design problem to the one pattern skill that solves it, in modern C# 13 / .NET 10 terms.

## Quick Reference

| Category | Intent | Member patterns |
| --- | --- | --- |
| Creational | How objects are created; decouple construction from use. | Factory Method, Abstract Factory, Builder, Prototype, Singleton |
| Structural | How objects are composed into larger structures. | Adapter, Facade, Decorator, Bridge, Composite, Flyweight, Proxy |
| Behavioral | How objects communicate and distribute responsibility. | Iterator, Observer, Chain of Responsibility, State, Template Method, Command, Visitor, Strategy, Interpreter, Mediator, Memento |
| Architectural (.NET) | App-level composition and data-access seams. | Dependency Injection / IoC, Repository, Unit of Work |

23 Gang-of-Four patterns plus 3 architectural patterns the .NET ecosystem treats as first-class. Each has its own skill (see `## The catalog`).

## Decision Tree

```
What problem are you solving?

CREATION
- I need exactly one shared instance ............... Singleton (prefer DI singleton)
                                                     -> dotnet-pattern-creational-singleton
                                                     -> dotnet-pattern-architectural-dependency-injection
- I must pick which concrete type to new up ........ Factory Method
                                                     -> dotnet-pattern-creational-factory-method
- I need whole families of related objects ......... Abstract Factory
                                                     -> dotnet-pattern-creational-abstract-factory
- I must build a complex object step by step ....... Builder
                                                     -> dotnet-pattern-creational-builder
- I need a cheap copy of an existing object ........ Prototype
                                                     -> dotnet-pattern-creational-prototype

STRUCTURE
- Two incompatible interfaces must work together ... Adapter
                                                     -> dotnet-pattern-structural-adapter
- I want one simple entry point to a subsystem ..... Facade
                                                     -> dotnet-pattern-structural-facade
- I must add behavior to one object at runtime ..... Decorator
                                                     -> dotnet-pattern-structural-decorator
- I want abstraction and implementation to vary .... Bridge
                                                     -> dotnet-pattern-structural-bridge
- I have a tree of part/whole objects .............. Composite
                                                     -> dotnet-pattern-structural-composite
- I have huge numbers of similar small objects ..... Flyweight
                                                     -> dotnet-pattern-structural-flyweight
- I must control access to an object ............... Proxy
                                                     -> dotnet-pattern-structural-proxy

BEHAVIOR
- I must traverse without exposing internals ....... Iterator
                                                     -> dotnet-pattern-behavioral-iterator
- I must notify many objects on change ............. Observer
                                                     -> dotnet-pattern-behavioral-observer
- A request should pass down a chain of handlers ... Chain of Responsibility
                                                     -> dotnet-pattern-behavioral-chain-of-responsibility
- An object behaves differently per internal state . State
                                                     -> dotnet-pattern-behavioral-state
- I have a fixed skeleton with varying steps ....... Template Method
                                                     -> dotnet-pattern-behavioral-template-method
- I must support undo/redo or queue operations ..... Command (+ Memento for state)
                                                     -> dotnet-pattern-behavioral-command
                                                     -> dotnet-pattern-behavioral-memento
- I must add operations over a type hierarchy ...... Visitor
                                                     -> dotnet-pattern-behavioral-visitor
- I have multiple interchangeable algorithms ....... Strategy
                                                     -> dotnet-pattern-behavioral-strategy
- I must evaluate a little language/grammar ........ Interpreter
                                                     -> dotnet-pattern-behavioral-interpreter
- Too many objects talk directly to each other ..... Mediator
                                                     -> dotnet-pattern-behavioral-mediator
- I must capture and restore an object's state ..... Memento
                                                     -> dotnet-pattern-behavioral-memento

APPLICATION COMPOSITION
- I want to inject dependencies, not new them up ... Dependency Injection / IoC
                                                     -> dotnet-pattern-architectural-dependency-injection
- I want a collection-like seam over persistence ... Repository
                                                     -> dotnet-pattern-architectural-repository
- I must commit many changes as one transaction .... Unit of Work
                                                     -> dotnet-pattern-architectural-unit-of-work
```

ALWAYS describe the problem first, then route. NEVER start from a pattern name and look for a place to use it.

## The catalog

### Creational
- Factory Method — defer instantiation of a single product to subclasses/factories; "why not `new`". -> `dotnet-pattern-creational-factory-method`
- Abstract Factory — create families of related products without naming concretes. -> `dotnet-pattern-creational-abstract-factory`
- Builder — assemble a complex object step by step, with a fluent interface. -> `dotnet-pattern-creational-builder`
- Prototype — clone an existing object (shallow vs deep copy). -> `dotnet-pattern-creational-prototype`
- Singleton — guarantee one instance; thread-safe variants; prefer DI singleton. -> `dotnet-pattern-creational-singleton`

### Structural
- Adapter — make an incompatible interface usable through a wrapper. -> `dotnet-pattern-structural-adapter`
- Facade — expose one simple interface over a complex subsystem. -> `dotnet-pattern-structural-facade`
- Decorator — attach responsibilities to one object dynamically. -> `dotnet-pattern-structural-decorator`
- Bridge — decouple an abstraction from its implementation so both vary. -> `dotnet-pattern-structural-bridge`
- Composite — treat individual objects and compositions uniformly in a tree. -> `dotnet-pattern-structural-composite`
- Flyweight — share fine-grained objects to save memory. -> `dotnet-pattern-structural-flyweight`
- Proxy — provide a surrogate that controls access to a real object. -> `dotnet-pattern-structural-proxy`

### Behavioral
- Iterator — traverse a collection without exposing its representation. -> `dotnet-pattern-behavioral-iterator`
- Observer — notify dependents automatically when subject state changes. -> `dotnet-pattern-behavioral-observer`
- Chain of Responsibility — pass a request along handlers until one handles it. -> `dotnet-pattern-behavioral-chain-of-responsibility`
- State — let an object alter behavior when its internal state changes. -> `dotnet-pattern-behavioral-state`
- Template Method — fix an algorithm skeleton, defer steps to subclasses. -> `dotnet-pattern-behavioral-template-method`
- Command — encapsulate a request as an object; enables queue/log/undo. -> `dotnet-pattern-behavioral-command`
- Visitor — add new operations over an object structure without changing it. -> `dotnet-pattern-behavioral-visitor`
- Strategy — make interchangeable algorithms swappable at runtime. -> `dotnet-pattern-behavioral-strategy`
- Interpreter — represent and evaluate sentences of a small grammar. -> `dotnet-pattern-behavioral-interpreter`
- Mediator — centralize complex many-to-many communication. -> `dotnet-pattern-behavioral-mediator`
- Memento — capture and restore an object's state without breaking encapsulation. -> `dotnet-pattern-behavioral-memento`

### Architectural (.NET)
- Dependency Injection / IoC — supply collaborators from a container; constructor/property/method injection; lifetimes. -> `dotnet-pattern-architectural-dependency-injection`
- Repository — a collection-like abstraction over data access (incl. generic repository). -> `dotnet-pattern-architectural-repository`
- Unit of Work — coordinate multiple repositories under one transaction/`SaveChanges`. -> `dotnet-pattern-architectural-unit-of-work`

## Choosing well

- Patterns are a SHARED VOCABULARY first and a solution second. Naming a structure "Decorator" lets a reviewer understand intent instantly. That communication value is real even when the pattern is small.
- ALWAYS start from the PROBLEM, not the pattern. If you cannot state the forces (what varies, what must stay stable) in one sentence, you are not ready to pick a pattern.
- NEVER apply a pattern to demonstrate that you know it. "Pattern-itis" — wrapping trivial code in factories, strategies, and mediators — adds indirection without removing a real cost. The cure is YAGNI: add the seam when the second variation actually arrives.
- Patterns serve principles, not the reverse. Most patterns exist to satisfy OCP (open for extension) and DIP (depend on abstractions). If a pattern is not buying you a SOLID benefit here, drop it.
- A `switch` expression, a `Func<>`, a `record`, or a DI registration is often the idiomatic .NET answer to a textbook GoF form. Reach for the language feature first; reach for the full pattern when the feature stops scaling. See `references/anti-patterns.md`.
- One pattern, one reason. If a class needs three patterns to be understandable, the design is probably wrong, not under-patterned.

## .NET already ships these

| Pattern | BCL / framework embodiment |
| --- | --- |
| Iterator | `IEnumerator<T>` / `IEnumerable<T>` and `yield return` |
| Decorator | `Stream` chain: `BufferedStream`, `GZipStream`, `CryptoStream` wrap a `Stream` |
| Observer | `IObservable<T>` / `IObserver<T>`, C# `event`, `INotifyPropertyChanged` |
| Strategy | `IComparer<T>`, `Func<>`/delegates, `ILogger` providers |
| Factory | `IHttpClientFactory`, `ILoggerFactory`, `DbProviderFactory` |
| Abstract Factory | `DbProviderFactory` creating `DbConnection`/`DbCommand` families |
| Singleton | `services.AddSingleton<T>()`, `Lazy<T>`, `string.Empty` |
| Command | `ICommand` (WPF/MVVM), `IRequest` (MediatR) |
| Builder | `StringBuilder`, `HostBuilder`/`WebApplicationBuilder`, `UriBuilder` |
| Adapter | `TextReader`/`StreamReader` adapting a `Stream`, `DataReaderExtensions` |
| Proxy | `DispatchProxy`, EF Core lazy-loading proxies, `System.Runtime.Remoting` |
| Composite | WPF/MAUI visual trees, `CompositeFormat`, `ILoggerProvider` aggregation |
| Mediator | MediatR `ISender`/`IMediator` |
| Template Method | `HostedService`/`BackgroundService.ExecuteAsync` skeleton |
| Chain of Responsibility | ASP.NET Core middleware pipeline, `DelegatingHandler` |
| Memento | `IMemoryCache` snapshots, `EntityEntry.OriginalValues` in EF Core |
| Prototype | `MemberwiseClone`, `ICloneable`, `record` `with` expressions |
| Flyweight | interned strings (`string.Intern`), `ArrayPool<T>` |
| Repository / Unit of Work | EF Core `DbSet<T>` (repository) and `DbContext.SaveChanges` (unit of work) |
| Dependency Injection | `IServiceCollection` / `IServiceProvider` |

## Cross-references

- Creational: `dotnet-pattern-creational-factory-method`, `dotnet-pattern-creational-abstract-factory`, `dotnet-pattern-creational-builder`, `dotnet-pattern-creational-prototype`, `dotnet-pattern-creational-singleton`.
- Structural: `dotnet-pattern-structural-adapter`, `dotnet-pattern-structural-facade`, `dotnet-pattern-structural-decorator`, `dotnet-pattern-structural-bridge`, `dotnet-pattern-structural-composite`, `dotnet-pattern-structural-flyweight`, `dotnet-pattern-structural-proxy`.
- Behavioral: `dotnet-pattern-behavioral-iterator`, `dotnet-pattern-behavioral-observer`, `dotnet-pattern-behavioral-chain-of-responsibility`, `dotnet-pattern-behavioral-state`, `dotnet-pattern-behavioral-template-method`, `dotnet-pattern-behavioral-command`, `dotnet-pattern-behavioral-visitor`, `dotnet-pattern-behavioral-strategy`, `dotnet-pattern-behavioral-interpreter`, `dotnet-pattern-behavioral-mediator`, `dotnet-pattern-behavioral-memento`.
- Architectural: `dotnet-pattern-architectural-dependency-injection`, `dotnet-pattern-architectural-repository`, `dotnet-pattern-architectural-unit-of-work`.
- Deeper detail: `references/methods.md` (history, category definitions, relationships, SOLID), `references/examples.md` (problem-to-pattern walkthroughs), `references/anti-patterns.md` (meta anti-patterns).

## Sources

- DotNetTutorials Design Patterns course: https://dotnettutorials.net/course/dot-net-design-patterns/
- Iterators and `yield`: https://learn.microsoft.com/dotnet/csharp/iterators
- `IObservable<T>` / observer pattern: https://learn.microsoft.com/dotnet/standard/events/observer-design-pattern
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- `Stream` class: https://learn.microsoft.com/dotnet/api/system.io.stream
- `IHttpClientFactory`: https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory

Verified 2026-06-20.
