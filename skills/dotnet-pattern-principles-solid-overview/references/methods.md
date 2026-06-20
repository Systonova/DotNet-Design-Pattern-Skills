# SOLID Overview : Formal structure and relationships

This file states each of the five principles formally, gives the history of the
acronym, maps each principle to the C# constructs that express it, and lists the
relationships between the principles and the patterns they motivate. Each principle
has its own dedicated skill for the full WRONG-then-RIGHT treatment.

## History

Robert C. Martin ("Uncle Bob") published the five principles across the late 1990s
papers and "Agile Software Development, Principles, Patterns, and Practices" (2002).
Michael Feathers proposed the **SOLID** mnemonic (re-ordering the principles) around
2004 so they spell a memorable word. The principles target class-level design in
statically typed OO languages; C# is the canonical teaching language for them today.

## The five principles, stated formally

### S : Single Responsibility Principle (SRP)
"A class should have only one reason to change." A responsibility is an axis of
change driven by one actor/stakeholder. If reporting requirements and persistence
requirements both force edits to the same class, it has two responsibilities.
- C# expression: small, cohesive classes; split orthogonal concerns into separate
  types; use composition to recombine them.
- Smell: a class named `...Manager`/`...Helper` with unrelated method clusters.

### O : Open/Closed Principle (OCP)
"Software entities should be open for extension but closed for modification." You
should be able to add behavior by adding new code, not by editing existing,
tested code.
- C# expression: program to an `interface`/`abstract class`; add a new implementing
  type to extend. Strategy, Decorator, Template Method, and Factory Method are OCP in
  pattern form. A `switch` expression over a sealed `record` hierarchy you own is the
  acceptable closed-set alternative.
- Smell: editing an existing `switch (type)` block every time a new case appears.

### L : Liskov Substitution Principle (LSP)
"Subtypes must be substitutable for their base types." Code written against a base
type must keep working when given any derived type. Formally (Barbara Liskov / Jeannette
Wing): a subtype may weaken preconditions and strengthen postconditions, must preserve
invariants, and must not throw new exception types the base did not.
- C# expression: an override must not throw `NotSupportedException` for an operation
  the base advertises, narrow accepted inputs, or relax guarantees. Prefer modeling the
  "is-not-really-a" case with a separate type or a capability flag.
- Smell: `Square : Rectangle` that breaks `width/height` independence; an override that
  throws or returns `null` where the base never does.

### I : Interface Segregation Principle (ISP)
"Clients should not be forced to depend on interfaces they do not use." Prefer many
small role interfaces over one fat interface.
- C# expression: split `IRepository` into `IReadRepository`/`IWriteRepository`; a
  reader takes only `IReadRepository`. The BCL collection interfaces are the textbook
  example. An interface implementer that throws `NotImplementedException` on some members
  is the classic violation.
- Smell: implementing a member only to throw because the interface demanded it.

### D : Dependency Inversion Principle (DIP)
"High-level modules should not depend on low-level modules; both should depend on
abstractions. Abstractions should not depend on details; details should depend on
abstractions." Invert the source-code dependency so it points at a stable interface,
not a volatile concrete class.
- C# expression: depend on `ILogger`, `IClock`, `IOrderRepository`; receive them via
  constructor injection; let an IoC container (`IServiceCollection`/`IServiceProvider`)
  supply the concrete. DIP is the principle; Dependency Injection is the mechanism.
- Smell: a high-level service whose body contains `new SmtpClient()` or `DateTime.Now`.

## Principle-to-construct map

| Principle | C# / .NET construct | Pattern in pattern form |
| --- | --- | --- |
| SRP | one cohesive class per responsibility; composition | Command, Mediator, Observer |
| OCP | `interface` + new implementing type; `switch` over owned closed set | Strategy, Decorator, Template Method, State, Factory Method |
| LSP | honest overrides; capability flags (`CanWrite`); separate types | safe Template Method, Composite, Strategy |
| ISP | small role interfaces; `IEnumerable<T>` vs `IList<T>` | role interfaces, Adapter |
| DIP | constructor injection of interfaces; IoC container | Dependency Injection, Abstract Factory, Bridge |

## Relationships between the principles

```
            depends-on / enables
SRP  ---> small classes that each have one job
 |          \
 |           ISP ---> small interfaces those classes expose
 |          /
OCP  <--- extend by adding a type implementing one of those interfaces
 |
DIP  ---> high-level code depends on the interface, not the new type
 |
LSP  ---> every implementation honors the interface's contract, so the
           substitution OCP/DIP rely on is actually safe
```

SRP and ISP are about SIZE (small classes, small interfaces). OCP and DIP are about
DIRECTION (depend on abstractions so extension does not require modification). LSP is
the CONTRACT guarantee that makes the abstractions in OCP/DIP trustworthy. Remove LSP
and polymorphism stops being safe, which silently breaks every other principle.

## Consequences

| Benefit | Liability |
| --- | --- |
| Change stays local; one reason per class. | More types and interfaces to navigate. |
| New behavior via new code, not edits to tested code. | Indirection can obscure a simple straight-line flow. |
| Units test in isolation with fakes (no DB/network/clock). | Speculative abstraction if applied before a second variation exists. |
| Polymorphic substitution is safe and predictable. | Contract discipline (LSP) is not enforced by the compiler. |
| Small interfaces compose without dragging dependencies. | Over-segmentation produces interface sprawl. |

## .NET / framework API surface that embodies SOLID

- DIP / DI container: `IServiceCollection.AddSingleton/AddScoped/AddTransient`,
  `IServiceProvider.GetRequiredService<T>()`. Constructors receive interfaces.
- ISP segregated collection interfaces:
  - `IEnumerable<T>` : `IEnumerator<T> GetEnumerator()`.
  - `IReadOnlyCollection<T>` : `int Count`.
  - `IReadOnlyList<T>` : `T this[int index]` (read).
  - `ICollection<T>` : `Add`, `Remove`, `Clear`, `Contains`, `Count`, `IsReadOnly`.
  - `IList<T>` : indexer set, `Insert`, `RemoveAt`.
- OCP extension seams: `IMiddleware` / `RequestDelegate` pipeline, `ILoggerProvider`,
  `IConfigurationProvider`, `IModelBinderProvider`.
- LSP capability contract: `Stream.CanRead`, `Stream.CanSeek`, `Stream.CanWrite` let a
  subtype declare what it honors instead of throwing on the base contract.

## Relationship to other skills

- Each letter: `dotnet-pattern-principles-single-responsibility`,
  `dotnet-pattern-principles-open-closed`,
  `dotnet-pattern-principles-liskov-substitution`,
  `dotnet-pattern-principles-interface-segregation`,
  `dotnet-pattern-principles-dependency-inversion`.
- Patterns that realize the principles: `dotnet-pattern-behavioral-strategy` (OCP),
  `dotnet-pattern-structural-decorator` (OCP),
  `dotnet-pattern-architectural-dependency-injection` (DIP).
- Where these principles sit among all patterns: `dotnet-pattern-core-overview`.

## Sources

- DotNetTutorials SOLID Principles: https://dotnettutorials.net/lesson/solid-design-principles/
- DotNetTutorials Design Patterns course: https://dotnettutorials.net/course/dot-net-design-patterns/
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Collection interfaces: https://learn.microsoft.com/dotnet/standard/collections/
- `IReadOnlyList<T>`: https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist-1
- ASP.NET Core middleware: https://learn.microsoft.com/aspnet/core/fundamentals/middleware/
- `Stream` class: https://learn.microsoft.com/dotnet/api/system.io.stream

Verified 2026-06-20.
