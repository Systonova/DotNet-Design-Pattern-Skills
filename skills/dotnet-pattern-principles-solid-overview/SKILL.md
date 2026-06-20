---
name: dotnet-pattern-principles-solid-overview
description: >
  Use when a class is hard to change, test, or extend and you suspect a design
  smell but do not know which rule it breaks, e.g. "this class does too many
  things", "I keep editing the same file to add a new type", "my subclass throws
  on a method it inherited", "this interface forces me to implement methods I do
  not need", or "my business logic news-up a concrete database class". Routes the
  symptom to the right SOLID principle and the patterns that fix it.
  Prevents misattributing a smell to the wrong principle and bolting on patterns
  that do not address the real coupling. Covers the SOLID acronym (Robert C.
  Martin), why each principle matters, a smell-to-principle decision tree, and how
  SOLID enables the GoF patterns. Targets C# 13 / .NET 10.
  Keywords: SOLID, SOLID principles, Robert C. Martin, Uncle Bob, SRP, OCP, LSP,
  ISP, DIP, single responsibility, open closed, liskov substitution, interface
  segregation, dependency inversion, which principle does this violate, god class,
  fat interface, maintainable object-oriented design, clean architecture, why is
  my code hard to test, design smells, refactoring principles.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# SOLID Principles : Overview

Five object-oriented design principles (Robert C. Martin) that together make code easier to change, extend, and test by managing dependencies between classes.

## Quick Reference

| Letter | Principle | One-line definition | Skill |
| --- | --- | --- | --- |
| S | Single Responsibility | A class should have one reason to change. | `dotnet-pattern-principles-single-responsibility` |
| O | Open/Closed | Open for extension, closed for modification. | `dotnet-pattern-principles-open-closed` |
| L | Liskov Substitution | A subtype must be usable anywhere its base type is, without breaking the contract. | `dotnet-pattern-principles-liskov-substitution` |
| I | Interface Segregation | No client should be forced to depend on methods it does not use. | `dotnet-pattern-principles-interface-segregation` |
| D | Dependency Inversion | Depend on abstractions, not concretions; high-level policy must not depend on low-level detail. | `dotnet-pattern-principles-dependency-inversion` |

The acronym was assembled by Michael Feathers from Robert C. Martin's principles around 2000-2004. SOLID is not five unrelated rules: SRP gives you small classes, ISP gives them small interfaces, OCP and DIP let you compose those classes without editing them, and LSP keeps the substitutions safe. The shared goal is to make dependencies point at stable abstractions so change stays local.

## Why it matters

- MAINTAINABLE : a change touches one class for one reason (SRP), not a tangle.
- EXTENSIBLE : new behavior arrives as a new type, not an edit to a tested file (OCP).
- TESTABLE : a class that depends on an interface (DIP) accepts a fake/mock in a unit test with no database, network, or clock.
- SUBSTITUTABLE : abstractions actually hold, so polymorphism and patterns work (LSP).
- COMPOSABLE : small role interfaces (ISP) snap together instead of dragging dependencies.

NEVER treat SOLID as a checklist to maximize. Each principle trades simplicity for flexibility; apply it where change actually happens, not everywhere (that is just speculative generality / over-engineering).

## Decision Tree

```
Which principle is this smell violating?

The class is a "god class": parsing + validating + saving + emailing
in one type; one feature touches it for many unrelated reasons ........ SRP
                          -> dotnet-pattern-principles-single-responsibility

To add a new shape/format/payment type I must edit an existing
switch/if-else inside a tested class ................................. OCP
                          -> dotnet-pattern-principles-open-closed

A subclass overrides a method to throw NotSupportedException,
tightens a precondition, or returns null where the base never did;
callers of the base type break when handed the subclass ............. LSP
                          -> dotnet-pattern-principles-liskov-substitution

An interface is "fat": implementers throw on methods they do not
need, or a client drags in members it never calls ................... ISP
                          -> dotnet-pattern-principles-interface-segregation

A high-level class directly `new`s a concrete SqlRepository,
SmtpClient, or DateTime.Now, so it cannot be tested or swapped ...... DIP
                          -> dotnet-pattern-principles-dependency-inversion
```

ALWAYS name the smell first, then route. Several smells can co-occur: a god class (SRP) that news-up its collaborators (DIP) and switches on a type code (OCP) is common. Fix the most painful one first.

## How SOLID enables the patterns

Most GoF patterns exist to satisfy a SOLID principle. The principle is the WHY; the pattern is one concrete HOW.

| Principle | Patterns it leads to |
| --- | --- |
| OCP | Strategy, Decorator, Template Method, State, Factory Method — add a type instead of editing code. |
| DIP | Dependency Injection, Abstract Factory, Bridge — depend on an interface supplied from outside. |
| ISP | Role interfaces, Adapter — split or adapt a fat interface to what each client needs. |
| LSP | Any pattern relying on polymorphism (Template Method, Composite, Strategy) only works if subtypes substitute cleanly. |
| SRP | Command, Mediator, Observer — give each responsibility its own object. |

Worked example: a report exporter that `switch`es over format codes violates OCP. Extracting an `IExporter` abstraction (DIP) with one implementation per format that the caller selects at runtime is exactly the Strategy pattern. The principle motivated the pattern. See `dotnet-pattern-behavioral-strategy` and `dotnet-pattern-structural-decorator`.

## .NET in the wild

The BCL and ASP.NET Core are built on SOLID, so the framework is the best worked example.

- DIP : `Microsoft.Extensions.DependencyInjection`. You register `IServiceCollection` mappings (`AddScoped<IRepo, SqlRepo>()`) and constructors receive interfaces, never concretes. Your code depends on `ILogger<T>`, `IOptions<T>`, `HttpClient` abstractions; the container supplies the detail. See `dotnet-pattern-architectural-dependency-injection`.
- ISP : the collection interfaces are deliberately segregated. `IEnumerable<T>` (iterate), `IReadOnlyList<T>` (index + count, no mutation), `ICollection<T>` (add/remove), `IList<T>` (full). A method that only enumerates asks for `IEnumerable<T>` and depends on nothing more.
- OCP : the ASP.NET Core middleware pipeline. You add cross-cutting behavior (auth, logging, compression) by registering a new middleware component, not by editing the request handler. Each middleware is a Strategy/Chain-of-Responsibility link. Logging providers, `IConfigurationProvider`, and model binders extend the same way.
- LSP : `Stream`. `FileStream`, `MemoryStream`, and `NetworkStream` are all usable wherever a `Stream` is expected. Where a subtype cannot honor the full contract it reports via `CanSeek`/`CanWrite` capability flags instead of throwing unexpectedly.
- SRP : the `Microsoft.Extensions` split: `ILogger` logs, `IConfiguration` reads config, `IOptions<T>` exposes settings. Each has one reason to change.

## Anti-patterns (summary)

Full detail in `references/anti-patterns.md`.

- NEVER treat SOLID as five boxes to tick on every class; speculative abstraction is over-engineering (violates YAGNI).
- NEVER split a class until it actually has two reasons to change; premature SRP scatters cohesive logic.
- NEVER add an interface with exactly one implementation "for DIP" when nothing will ever swap it and it is not a test seam.
- NEVER satisfy OCP with a sea of tiny classes when a `switch` expression over a closed set (a `record` hierarchy you own) is clearer and the set is stable.
- NEVER claim LSP compliance because it compiles; the contract (pre/postconditions, exceptions, invariants) is what must hold.
- NEVER inject every concrete type behind an interface "to be testable" when the type is a pure value/`record` with no I/O.
- NEVER let "depend on abstractions" become depending on a leaky abstraction that exposes the concrete type's quirks.

## Cross-references

- The five principle skills: `dotnet-pattern-principles-single-responsibility`, `dotnet-pattern-principles-open-closed`, `dotnet-pattern-principles-liskov-substitution`, `dotnet-pattern-principles-interface-segregation`, `dotnet-pattern-principles-dependency-inversion`.
- Patterns SOLID enables: `dotnet-pattern-behavioral-strategy`, `dotnet-pattern-structural-decorator`, `dotnet-pattern-architectural-dependency-injection`.
- Pattern selection and the full catalog: `dotnet-pattern-core-overview`.
- Deeper detail: `references/methods.md` (each principle stated formally, history, relationships), `references/examples.md` (a before/after refactor), `references/anti-patterns.md` (misapplication and fixes).

## Sources

- DotNetTutorials SOLID Principles: https://dotnettutorials.net/lesson/solid-design-principles/
- DotNetTutorials Design Patterns course: https://dotnettutorials.net/course/dot-net-design-patterns/
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- ASP.NET Core middleware: https://learn.microsoft.com/aspnet/core/fundamentals/middleware/
- Collection interfaces (`IEnumerable<T>`, `IReadOnlyList<T>`): https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1
- `Stream` class: https://learn.microsoft.com/dotnet/api/system.io.stream

Verified 2026-06-20.
