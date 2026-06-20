# .NET Design Pattern Adaptation Spec

This is the binding contract for every skill in this package. Each skill teaches one
Gang-of-Four (or related architectural) design pattern as covered by the
[DotNetTutorials Design Patterns course](https://dotnettutorials.net/course/dot-net-design-patterns/),
expressed entirely in **modern C# / .NET (C# 13, .NET 10)** terms. Read this before
adding or editing any skill.

## 1. Audience and language

- C# only. Every code example compiles against .NET 10 / C# 13.
- Deterministic prose: "ALWAYS use X when Y", "NEVER do X because Y".
- English only. Colon-style headings (no em-dashes in headings).
- Prefer modern idiom: `record`/`record struct` where value semantics fit, `sealed`
  by default, file-scoped namespaces, primary constructors, `required` members,
  pattern matching, `nameof`, nullable reference types enabled, `IReadOnlyList<T>`
  over arrays in public surface. Note where the classic GoF form differs from the
  idiomatic .NET form (e.g. Strategy as a delegate/`Func<>`, Observer as `IObservable<T>`
  or `event`, Iterator as `IEnumerator<T>`/`yield`).

## 2. Required file layout per skill

```
skills/dotnet-pattern-<category>-<name>/
  SKILL.md                 Main guidance (< 500 lines)
  references/
    methods.md             Participants, UML/structure, API surface, framework hooks
    examples.md            Complete, copy-ready C# programs
    anti-patterns.md       What NOT to do, the .NET-specific reason, and the fix
```

`<category>` is one of `core`, `creational`, `structural`, `behavioral`,
`architectural`, `principles` (SOLID), `foundations` (OOP + UML). Names are
kebab-case, ≤ 64 chars.

## 3. Frontmatter (REQUIRED, exact format)

```yaml
---
name: dotnet-pattern-<category>-<name>
description: >
  Use when [trigger scenario, including the problem-shape the user describes
  WITHOUT naming the pattern, e.g. "I need to add behavior to an object without
  changing its class"].
  Prevents [the common mistake / mis-application this pattern is confused with].
  Covers [the dotnettutorials sub-topics this skill teaches]. Targets C# 13 / .NET 10.
  Keywords: [pattern name + aliases], [intent phrases], [symptom phrases],
  [plain-language like "how do I support multiple algorithms at runtime"].
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---
```

Rules: folded scalar `>` (never quoted). Description STARTS with "Use when". MUST
include a `Keywords:` line mixing the pattern name, its aliases, intent phrases, and
problem-shape phrases a user types without knowing the pattern's name. This is how the
skill auto-triggers.

## 4. SKILL.md structure (in this order)

1. Frontmatter.
2. `# <Pattern> Design Pattern` H1, then a one-line intent (the GoF intent sentence).
3. `## Quick Reference` — a table of participants and/or a "use when / avoid when"
   table; the canonical UML roles mapped to C# constructs.
4. `## Decision Tree` — `Should I use <pattern> here?` and, where the pattern is
   commonly confused with a sibling (Strategy vs State, Factory Method vs Abstract
   Factory, Proxy vs Decorator vs Adapter), a `<pattern> vs <sibling>` tree.
5. `## Structure` — the participant roles as a list mapping role → C# type.
6. `## Patterns` (the implementations) — numbered, each with a minimal but complete
   C# snippet. Cover EVERY sub-topic the dotnettutorials lesson lists for this pattern
   (see §7). The classic implementation first, then the idiomatic-.NET variant.
7. `## .NET in the wild` — where the BCL / ASP.NET Core / EF Core already uses this
   pattern (e.g. `IEnumerator<T>` = Iterator, `Stream`/`BufferedStream` = Decorator,
   `IServiceProvider` = Service Locator/DI, `ILogger` = Strategy). Grounds the pattern.
8. `## Anti-patterns (summary)` — 4-8 NEVER bullets; full detail in references.
9. `## Cross-references` — ONLY skill names from the inventory in §8.
10. `## Sources` — the dotnettutorials lesson URL(s) for this pattern PLUS Microsoft
    Learn / official docs for any BCL type cited. End with `Verified 2026-06-20.`

Keep SKILL.md under 500 lines. Push long programs and exhaustive variant lists into
`references/examples.md` and `references/methods.md`.

## 5. Reference files

- `methods.md` — the formal structure: participant roles and responsibilities, a
  text UML/ASCII class diagram, the consequences (benefits/liabilities) table, the
  relationship to other patterns, and the exact BCL/framework API surface that
  embodies the pattern (signatures of `IEnumerator<T>`, `IObservable<T>`,
  `IServiceCollection`, etc. where relevant). End with `## Sources` + `Verified 2026-06-20.`
- `examples.md` — 2-4 COMPLETE, copy-ready programs (full `namespace`, `class`,
  `Main` or top-level statements, expected console output as a comment). At least one
  classic GoF-form example and one idiomatic-.NET example. Include every sub-topic
  variant from §7 as runnable code. End with `## Sources` + `Verified 2026-06-20.`
- `anti-patterns.md` — each entry: symptom, WRONG code, why it fails in C#/.NET, the
  FIX with corrected code. Include the pattern's classic misuse (e.g. Singleton as a
  global mutable god-object, Strategy that should have been a `Func<>`, over-engineered
  Visitor where a `switch` expression suffices). End with `## Sources` + `Verified 2026-06-20.`

## 6. Content standards

- Every code block must be self-consistent and compile mentally: correct usings,
  access modifiers, and types. Prefer `Console.WriteLine` for demonstrable output.
- When the idiomatic .NET form supersedes the textbook form, say so explicitly and
  recommend the idiomatic one ("In .NET, prefer `IObservable<T>`/`event` over a
  hand-rolled observer list because ...").
- Always state the pattern's INTENT, the PROBLEM it solves, and at least one concrete
  scenario. Always state when NOT to use it.
- Cite https://dotnettutorials.net/lesson/... for the pattern and Microsoft Learn
  (https://learn.microsoft.com/dotnet/...) for BCL facts.

## 7. dotnettutorials coverage map (do NOT miss any sub-topic)

Each skill MUST cover every sub-lesson the course lists for its pattern:

- creational-factory-method: Simple/Static Factory Pattern AND Factory Method Pattern
  (both), the "why not `new`" motivation, and the difference between the two.
- creational-abstract-factory: families of related products; Abstract Factory vs
  Factory Method.
- creational-builder: Builder pattern AND the Fluent Interface pattern (method
  chaining), director vs builder, telescoping-constructor problem.
- creational-prototype: Prototype pattern AND Shallow Copy vs Deep Copy
  (`MemberwiseClone`, `ICloneable`, copy constructors, serialization-based deep copy).
- creational-singleton: Singleton; Thread-Safe Singleton (lock, double-check,
  `Lazy<T>`, static initialization); Lazy vs Eager loading; Singleton vs Static class;
  Why the Singleton class is Sealed; and the modern "register as DI singleton instead".
- structural-proxy: Virtual, Remote, Protection/Firewall, Cache, Logging,
  Synchronization, and Smart Reference proxies; Proxy vs Decorator vs Adapter.
- behavioral-iterator: `IEnumerator<T>`/`IEnumerable<T>`, `yield return`, custom
  iterators; vs LINQ.
- architectural-dependency-injection: Dependency Injection AND Inversion of Control
  (IoC); constructor/property/method injection; the .NET `IServiceCollection` /
  `IServiceProvider` container; service lifetimes (Singleton/Scoped/Transient).
- architectural-repository: Repository pattern AND Generic Repository pattern; over
  EF Core `DbContext`/`DbSet<T>`.
- architectural-unit-of-work: Unit of Work over `DbContext.SaveChanges`; coordinating
  multiple repositories in one transaction.

- principles-* (SOLID): each principle gets its own skill — its definition, the
  smell it fixes, a WRONG-then-RIGHT C# refactor, how it enables the patterns, and
  the design patterns most associated with it. solid-overview ties the five together.
- foundations-*: oop-pillars covers encapsulation, abstraction, inheritance, AND
  polymorphism (all four) in C#; composition-over-inheritance covers composition vs
  inheritance, the Fragile Base Class Problem, and "favor composition"; uml covers
  class diagrams and the relationship arrows (association, aggregation, composition,
  inheritance/generalization, realization/implementation, dependency) used to draw
  the patterns.

All other skills cover their single named pattern fully (intent, structure,
participants, classic + idiomatic implementation, .NET-in-the-wild, anti-patterns).

These skills round out the package beyond the GoF catalog so it also matches the
freeCodeCamp "Master Design Patterns & SOLID Principles in C#" OOP course scope.

## 8. Skill inventory (the ONLY valid cross-reference targets)

core:
- dotnet-pattern-core-overview

creational:
- dotnet-pattern-creational-factory-method
- dotnet-pattern-creational-abstract-factory
- dotnet-pattern-creational-builder
- dotnet-pattern-creational-prototype
- dotnet-pattern-creational-singleton

structural:
- dotnet-pattern-structural-adapter
- dotnet-pattern-structural-facade
- dotnet-pattern-structural-decorator
- dotnet-pattern-structural-bridge
- dotnet-pattern-structural-composite
- dotnet-pattern-structural-flyweight
- dotnet-pattern-structural-proxy

behavioral:
- dotnet-pattern-behavioral-iterator
- dotnet-pattern-behavioral-observer
- dotnet-pattern-behavioral-chain-of-responsibility
- dotnet-pattern-behavioral-state
- dotnet-pattern-behavioral-template-method
- dotnet-pattern-behavioral-command
- dotnet-pattern-behavioral-visitor
- dotnet-pattern-behavioral-strategy
- dotnet-pattern-behavioral-interpreter
- dotnet-pattern-behavioral-mediator
- dotnet-pattern-behavioral-memento

architectural:
- dotnet-pattern-architectural-dependency-injection
- dotnet-pattern-architectural-repository
- dotnet-pattern-architectural-unit-of-work

principles (SOLID):
- dotnet-pattern-principles-solid-overview
- dotnet-pattern-principles-single-responsibility
- dotnet-pattern-principles-open-closed
- dotnet-pattern-principles-liskov-substitution
- dotnet-pattern-principles-interface-segregation
- dotnet-pattern-principles-dependency-inversion

foundations (OOP + UML):
- dotnet-pattern-foundations-oop-pillars
- dotnet-pattern-foundations-composition-over-inheritance
- dotnet-pattern-foundations-uml

## 9. Catalogs to keep in sync when adding/removing a skill

`package.json` (`agents.skills[]`), `.claude-plugin/marketplace.json`, `INDEX.md`,
`README.md` counts, `agents/openai.yaml`.
