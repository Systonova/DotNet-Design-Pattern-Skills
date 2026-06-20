# .NET Design Patterns : Claude Skill Package

![Claude Code Ready](https://img.shields.io/badge/Claude_Code-Ready-blue?style=flat-square)
![C#](https://img.shields.io/badge/C%23-13-239120?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-10-512BD4?style=flat-square)
![Skills](https://img.shields.io/badge/Skills-36-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)
![Agent Skills](https://img.shields.io/badge/agent--skills-compatible-purple?style=flat-square)

**36 deterministic Claude AI skills for object-oriented design in C# 13 / .NET 10.**

Covers **every pattern** in the
[DotNetTutorials Design Patterns course](https://dotnettutorials.net/course/dot-net-design-patterns/):
all five Creational patterns, all seven Structural patterns, all eleven Behavioral
patterns, plus the architectural patterns the course adds — Dependency Injection /
Inversion of Control, Repository / Generic Repository, and Unit of Work. It also
covers the full OOP-design foundation taught in the freeCodeCamp
[Master Design Patterns & SOLID Principles in C#](https://www.youtube.com/watch?v=rylaiB2uH2A)
course: the five **SOLID** principles, the four **pillars of OOP**, **composition over
inheritance**, and **UML** class diagrams.

Each skill teaches the **classic GoF form** and the **idiomatic-.NET form** (Strategy as
`Func<>`, Observer as `IObservable<T>`/`event`, Iterator as `yield`, Singleton as a DI
registration), shows where the **BCL / ASP.NET Core / EF Core already use the pattern**,
and lists the **anti-patterns** that make each one a liability when misapplied.

## Why this exists

Without skills, Claude tends to reach for a textbook GoF class hierarchy even when .NET
already ships the pattern, or applies a pattern where a language feature is simpler:

```csharp
// OVER-ENGINEERED : a class hierarchy for what is one method
public interface IDiscountStrategy { decimal Apply(decimal total); }
public sealed class TenPercentOff : IDiscountStrategy { /* ... */ }
```

With this package, Claude reaches for the idiomatic form first and explains the trade-off:

```csharp
// IDIOMATIC .NET : Strategy is just a function
Func<decimal, decimal> tenPercentOff = total => total * 0.9m;
// Promote to an interface ONLY when the strategy needs state, DI, or discovery.
```

## What's inside

| Category | Count | Patterns |
|----------|:-----:|----------|
| **core** | 1 | Pattern catalog, how to choose, category map |
| **creational** | 5 | Factory Method (+ Simple Factory), Abstract Factory, Builder (+ Fluent Interface), Prototype (+ Shallow/Deep Copy), Singleton (+ thread-safe, lazy/eager, vs static, sealed) |
| **structural** | 7 | Adapter, Facade, Decorator, Bridge, Composite, Flyweight, Proxy (all 7 proxy kinds) |
| **behavioral** | 11 | Iterator, Observer, Chain of Responsibility, State, Template Method, Command, Visitor, Strategy, Interpreter, Mediator, Memento |
| **architectural** | 3 | Dependency Injection / IoC, Repository / Generic Repository, Unit of Work |
| **principles** | 6 | SOLID overview + Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion |
| **foundations** | 3 | Four pillars of OOP, Composition over Inheritance (+ Fragile Base Class), UML class diagrams |
| **Total** | **36** | |

See [INDEX.md](INDEX.md) for the full catalog with per-skill descriptions.

## Installation

See [INSTALL.md](INSTALL.md) for full detail. Two paths:

### Claude Code plugin (recommended)

```
/plugin marketplace add Systonova/DotNet-Design-Pattern-Skills
/plugin install dotnet-design-pattern-skills@dotnet-design-pattern-skills
```

### Manual

```bash
git clone https://github.com/Systonova/DotNet-Design-Pattern-Skills.git
cp -r DotNet-Design-Pattern-Skills/skills/* ~/.claude/skills/
```

## Skill structure

```
skills/dotnet-pattern-{category}-{pattern}/
  SKILL.md                 Main guidance (< 500 lines)
  references/
    methods.md             Participants, UML, consequences, BCL API surface
    examples.md            Complete, copy-ready C# programs
    anti-patterns.md       What NOT to do, with the .NET-specific reason
```

Skills trigger automatically from their `description` / `Keywords` when you describe a
problem that maps to a pattern — even when you do not name the pattern.

## License

MIT : Systonova. Built on the [Agent Skills](https://agentskills.org) open standard.
Pattern coverage mirrors the
[DotNetTutorials Design Patterns course](https://dotnettutorials.net/course/dot-net-design-patterns/);
.NET specifics are verified against Microsoft Learn.
