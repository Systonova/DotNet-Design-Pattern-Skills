# Single Responsibility Principle — Methods and Structure

## Definition, both framings

The Single Responsibility Principle has two complementary statements that mean the
same thing from different angles:

1. **Classic / "reason to change" framing (Robert C. Martin, *Agile Software
   Development*):** *A class should have only one reason to change.* If you can think
   of more than one motive to edit a class, it has more than one responsibility.

2. **"Actor" framing (Robert C. Martin, *Clean Architecture*):** *A module should be
   responsible to one, and only one, actor.* An **actor** is a single source of change
   — a group of stakeholders who request the same kind of modification (accounting,
   the DBA, the design team, ops). When two actors share one class, a change demanded
   by one can break behavior the other relies on. The actor framing is sharper because
   "reason to change" alone can be argued endlessly; "who asks for this change" is
   concrete.

Both reduce to: **separate things that change for different reasons; group things that
change for the same reason.**

## Roles after refactoring

SRP is a principle, not a GoF pattern, so the "participants" are the roles the
extracted classes play once a god class is decomposed:

| Role | Responsibility | C# construct |
| --- | --- | --- |
| Model / entity | Hold data and invariants only. | `record` / `sealed class` |
| Calculator / policy | Compute / decide. Pure where possible. | `sealed class`, pure methods |
| Repository | Persist and retrieve. | `interface` + implementation |
| Formatter / presenter | Render to a target format. | `interface` + implementation |
| Notifier / gateway | Talk to the outside world (email, queue). | `interface` + implementation |
| Coordinator / service | Sequence the collaborators (the workflow). | `sealed class` with primary constructor |
| Composition root | Wire concrete types to interfaces. | `IServiceCollection` / factory |

## Text UML

```
                         +------------------+
                         |  InvoiceService  |   (coordinator: one reason = workflow order)
                         +------------------+
                          |   |   |   |
        +-----------------+   |   |   +------------------+
        |                     |   |                      |
        v                     v   v                      v
+------------------+  +-----------------+  +--------------------+  +-------------------+
| InvoiceCalculator|  | IInvoiceFormatter| | IInvoiceRepository |  | IInvoiceNotifier  |
| (accounting)     |  | (design)         | | (DBA)              |  | (ops)             |
+------------------+  +-----------------+  +--------------------+  +-------------------+
                              ^                    ^                       ^
                              |                    |                       |
                       TextInvoiceFormatter  FileInvoiceRepository   EmailInvoiceNotifier

Each box = one actor = one reason to change. Arrows are dependencies through interfaces.
Invoice (record) holds data only and is referenced by all of them.
```

## Consequences

| Benefit | Liability |
| --- | --- |
| Maximum cohesion — each class is about one thing. | More types and files to navigate. |
| Lower coupling between concerns; a change is localized. | Over-applied, it produces anemic shrapnel (ceremony without cohesion). |
| Pure logic is unit-testable without I/O. | Requires a composition root / DI to reassemble the pieces. |
| Concerns become independently reusable and swappable. | Premature splitting before a second actor exists is speculative. |
| Smaller surface area per class reduces merge conflicts. | Indirection can obscure a simple flow if overdone. |

## Cohesion vs coupling, precisely

- **Cohesion** measures how strongly the elements *inside* a class belong together.
  SRP drives cohesion to its maximum: every member serves the single responsibility.
- **Coupling** measures how dependent one class is on *another*. Extracting concerns
  and depending on interfaces lowers coupling between concerns, even though the number
  of collaborations rises. The goal is **high cohesion, low coupling**.

## How to detect an SRP violation

- The class name contains "Manager", "Helper", "Util", or "Processor" and grows without
  bound.
- Its one-sentence description needs "and" ("calculates totals **and** saves **and**
  emails").
- You import unrelated namespaces in one file (`System.Data`, `System.Net.Mail`,
  `System.Text` for layout) — a sign of multiple concerns.
- A unit test for the core logic must mock a database, network, or filesystem.
- Two different teams keep editing the same file for unrelated reasons (merge conflicts
  across actors).

## Relationship to patterns and the other SOLID principles

- **Repository** is SRP applied to persistence — the data-access reason to change is
  pulled out of the domain.
- **Facade** preserves SRP at the subsystem level: one focused entry point, while each
  subsystem class keeps its own single responsibility.
- **Strategy** removes the "support every algorithm variant" responsibility from a host
  class by extracting the algorithm.
- **Factory / Abstract Factory** separates the *creation* responsibility from the *use*
  responsibility.
- **Open/Closed (OCP)** builds on SRP: once responsibilities are isolated, you can add
  a new variant (a new formatter) without modifying existing classes.
- **Dependency Inversion (DIP)** is how the focused classes are wired — depend on the
  interface, inject the implementation.

## Framework API surface that embodies SRP

```csharp
// Logging is its own responsibility, injected — not done inline by every class.
public interface ILogger<out TCategoryName> : ILogger { }

// Serialization is separate from the model.
public static class JsonSerializer
{
    public static string Serialize<TValue>(TValue value, JsonSerializerOptions? options = null);
    public static TValue? Deserialize<TValue>(string json, JsonSerializerOptions? options = null);
}

// Configuration binding is isolated from consumers.
public interface IOptions<out TOptions> where TOptions : class
{
    TOptions Value { get; }
}

// The composition root that reassembles focused classes.
public interface IServiceCollection : IList<ServiceDescriptor> { }
public interface IServiceProvider { object? GetService(Type serviceType); }
```

## Sources

- DotNetTutorials — Single Responsibility Principle in C#:
  https://dotnettutorials.net/lesson/single-responsibility-principle/
- DotNetTutorials — SOLID Design Principles in C#:
  https://dotnettutorials.net/lesson/solid-design-principles/
- Microsoft Learn — Architectural principles:
  https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/architectural-principles
- Microsoft Learn — Logging in .NET (`ILogger<T>`):
  https://learn.microsoft.com/dotnet/core/extensions/logging
- Microsoft Learn — How to serialize and deserialize JSON:
  https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/how-to

Verified 2026-06-20.
