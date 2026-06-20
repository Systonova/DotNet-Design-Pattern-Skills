# Changelog

All notable changes to this package are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/), and this project adheres to
[Semantic Versioning](https://semver.org/).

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
