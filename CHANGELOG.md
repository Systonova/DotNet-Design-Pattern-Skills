# Changelog

All notable changes to this package are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/), and this project adheres to
[Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-06-20

### Added

- **principles (6):** SOLID overview plus one skill per principle — Single
  Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and
  Dependency Inversion — each with the smell it fixes, a WRONG→RIGHT C# refactor,
  and how it enables the GoF patterns.
- **foundations (3):** the four pillars of OOP (encapsulation, abstraction,
  inheritance, polymorphism), Composition over Inheritance (with the Fragile Base
  Class Problem), and UML class diagrams (relationship arrows + Mermaid/PlantUML).
- These round the package out to **36 skills**, extending coverage from the GoF
  catalog to the full OOP-design scope of the freeCodeCamp "Master Design Patterns
  & SOLID Principles in C#" course.

### Changed

- Updated `package.json`, `.claude-plugin/{plugin,marketplace}.json`, `README.md`,
  `INDEX.md`, `agents/openai.yaml`, and the adaptation spec to the new 36-skill count
  and the two new categories.

## [1.0.0] - 2026-06-20

### Added

- Initial release: 27 deterministic Claude skills covering every pattern in the
  [DotNetTutorials Design Patterns course](https://dotnettutorials.net/course/dot-net-design-patterns/).
- **core (1):** pattern catalog and selection guide.
- **creational (5):** Factory Method (+ Simple Factory), Abstract Factory, Builder
  (+ Fluent Interface), Prototype (+ Shallow/Deep Copy), Singleton (+ thread-safe,
  lazy/eager, vs static, sealed, DI-singleton).
- **structural (7):** Adapter, Facade, Decorator, Bridge, Composite, Flyweight, Proxy
  (Virtual, Remote, Protection/Firewall, Cache, Logging, Synchronization, Smart Reference).
- **behavioral (11):** Iterator, Observer, Chain of Responsibility, State, Template
  Method, Command, Visitor, Strategy, Interpreter, Mediator, Memento.
- **architectural (3):** Dependency Injection / IoC, Repository / Generic Repository,
  Unit of Work.
- Each skill ships `SKILL.md` plus `references/{methods,examples,anti-patterns}.md`,
  teaching the classic GoF form and the idiomatic-.NET form (C# 13 / .NET 10).
- Plugin + marketplace manifests, npm-agentskills manifest, OpenAI Codex discovery,
  and the binding adaptation spec.
