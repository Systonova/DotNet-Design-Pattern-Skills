---
name: dotnet-pattern-principles-dependency-inversion
description: >
  Use when high-level business logic is hard-wired to a concrete detail, e.g.
  "my service news-up an EmailSender / SqlReportRepository inside its
  constructor", "I can't unit test this class without a real database or SMTP
  server", "I want to swap the implementation without editing the policy class",
  or "which class should own the interface, the consumer or the implementer?".
  Teaches the Dependency Inversion Principle (the D in SOLID): high-level and
  low-level modules both depend on abstractions, and abstractions do not depend
  on details.
  Prevents confusing the PRINCIPLE (DIP) with the TECHNIQUE (Dependency
  Injection) and the TOOL (an IoC container); DI is only one way to apply DIP.
  Covers the two clauses of DIP, the new-is-glue smell, who owns the abstraction,
  the test seam, and WRONG-then-RIGHT refactors. Targets C# 13 / .NET 10.
  Keywords: DIP, dependency inversion, dependency inversion principle, D in SOLID,
  depend on abstractions not concretions, high-level low-level modules, invert
  dependencies, who owns the interface, consumer-defined interface, new is glue,
  hard-wired concrete class, cannot test without database, swap implementation,
  test seam, dependency inversion vs dependency injection, IMessageSender,
  IReportRepository, abstraction should not depend on details.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Dependency Inversion Principle

High-level modules should not depend on low-level modules; both should depend on abstractions. Abstractions should not depend on details; details should depend on abstractions. (Robert C. Martin, the "D" in SOLID.)

## Quick Reference

| Concept | Meaning | C# construct |
| --- | --- | --- |
| High-level module | Policy / business rules ("send the notification") | `NotificationService` |
| Low-level module | A detail / mechanism ("speak SMTP", "write SQL") | `EmailSender`, `SqlReportRepository` |
| Abstraction | The stable contract both sides agree on | `interface IMessageSender` |
| Inversion | The arrow flips: the detail depends on the abstraction, not the reverse | `EmailSender : IMessageSender` |

| DIP is... | DIP is NOT... |
| --- | --- |
| A design PRINCIPLE about which way dependencies point. | Dependency Injection (a TECHNIQUE for supplying the abstraction). |
| About owning and depending on abstractions. | An IoC container (a TOOL that automates injection). |
| Satisfiable by hand with a constructor parameter. | "Add an interface to every class." |

DIP, DI, and IoC containers are three different things. DIP says *depend on abstractions*. Dependency Injection is one way to *supply* that abstraction (pass it in, do not `new` it). An IoC container (`Microsoft.Extensions.DependencyInjection`) is a tool that *automates* the injection. You can satisfy DIP with a single constructor parameter and zero frameworks. For the DI/container mechanics, lifetimes, and registration see `dotnet-pattern-architectural-dependency-injection`; this skill is about the PRINCIPLE.

## The two clauses

1. **Decouple policy from mechanism.** High-level modules (policy) must not depend on low-level modules (mechanism). BOTH depend on an abstraction. So `NotificationService` and `EmailSender` both point at `IMessageSender`.
2. **Keep the abstraction clean.** Abstractions must not depend on details; details depend on abstractions. So `IMessageSender` exposes `Send(string message)`, NOT `SmtpClient`, `MailMessage`, or a connection string. If your interface leaks `System.Net.Mail` types, the abstraction depends on the detail and you have only half-inverted.

## Decision Tree

```
Is my high-level class hard-wired to a low-level detail?

Does the class do `new ConcreteDetail()` for something that does
I/O (DB, SMTP, file, clock, HTTP, random)? ................ YES -> apply DIP:
                                                            extract an interface,
                                                            inject the concrete.

Is the dependency a pure value/record with no I/O
(e.g. Money, a DTO, a math helper)? ...................... NO -> just `new` it.
                                                            DIP is about volatile
                                                            details, not values.

Do I need to swap the implementation, or fake it in a
unit test? .............................................. YES -> the seam pays
                                                            for itself.

Will there only ever be one implementation, it never
needs a test double, and it has no I/O? ................. The interface is
                                                          speculative; skip it
                                                          (YAGNI) until a second
                                                          reason appears.
```

```
DIP vs Dependency Injection vs IoC container

"Which direction do my dependencies point?" .............. DIP (principle)
"How does the abstraction get into the object?" .......... DI (technique)
"What wires the graph automatically at startup?" ......... IoC container (tool)
```

## Structure

- **Abstraction** : `interface IMessageSender` (or `IReportRepository`). Stable, expressed in the high-level module's language. The CONSUMER owns it.
- **High-level module** : `NotificationService` depends only on `IMessageSender`. It states a need.
- **Low-level module / detail** : `EmailSender`, `SmsSender`, `SqlReportRepository` implement the abstraction.
- **Injector / composition root** : `Program.cs` (or the IoC container) picks the concrete and hands it over.

## Patterns

### 1. The smell : policy news-up a detail (WRONG)

```csharp
// WRONG: high-level policy is welded to a low-level mechanism.
public sealed class EmailSender
{
    public void Send(string to, string body) =>
        Console.WriteLine($"SMTP -> {to}: {body}");
}

public sealed class NotificationService
{
    private readonly EmailSender _sender = new(); // <-- "new is glue"

    public void Notify(string user, string message)
    {
        // Business policy (WHEN/WHAT to notify) is now bound to SMTP (HOW).
        _sender.Send(user, $"Alert: {message}");
    }
}
```

`new EmailSender()` welds the policy to one mechanism. You cannot send via SMS, cannot fake the sender in a unit test (every test hits the real transport), and changing email infrastructure forces an edit to the tested business class. The dependency arrow points the WRONG way: high-level -> low-level.

### 2. Invert it : depend on an abstraction, inject the detail (RIGHT)

```csharp
// The abstraction lives with (is owned by) the consumer's module.
public interface IMessageSender
{
    void Send(string recipient, string message);
}

// Detail depends on the abstraction (arrow inverted).
public sealed class EmailSender : IMessageSender
{
    public void Send(string recipient, string message) =>
        Console.WriteLine($"SMTP -> {recipient}: {message}");
}

public sealed class SmsSender : IMessageSender
{
    public void Send(string recipient, string message) =>
        Console.WriteLine($"SMS -> {recipient}: {message}");
}

// High-level policy depends ONLY on the abstraction.
public sealed class NotificationService(IMessageSender sender)
{
    public void Notify(string user, string message) =>
        sender.Send(user, $"Alert: {message}");
}

// Composition root chooses the detail and injects it.
var service = new NotificationService(new EmailSender());
service.Notify("ops@corp.com", "disk 95% full");
// SMTP -> ops@corp.com: Alert: disk 95% full
```

Now `NotificationService` (high) and `EmailSender` (low) both depend on `IMessageSender`. Swapping to `SmsSender` is a one-line change at the composition root; the policy class is untouched. This is DIP. The constructor parameter is Dependency Injection (the technique) applied by hand.

### 3. Who owns the abstraction

The CONSUMER defines the interface it needs, in its own vocabulary. `NotificationService` does not ask for "a thing wrapping `SmtpClient`"; it declares "I need to send a message" (`IMessageSender`). Put the interface in the high-level module's assembly/namespace, and let the low-level detail reference *up* to it. This is what makes the dependency truly inverted: the volatile detail assembly depends on the stable policy assembly, never the reverse. A repository follows the same rule: the domain owns `IReportRepository`; the EF Core `SqlReportRepository` in the infrastructure project implements it.

```csharp
// Domain (high-level) owns the contract, in domain language.
public interface IReportRepository
{
    Report? GetById(int id);
    void Save(Report report);
}

public sealed record Report(int Id, string Title);

// Infrastructure (low-level) depends on the domain's abstraction.
public sealed class SqlReportRepository : IReportRepository
{
    public Report? GetById(int id) => new(id, $"Report #{id}");
    public void Save(Report report) =>
        Console.WriteLine($"INSERT report {report.Id}");
}
```

### 4. The test seam

Because policy depends on an interface, a test supplies a fake with no SMTP server or database.

```csharp
public sealed class FakeSender : IMessageSender
{
    public List<string> Sent { get; } = [];
    public void Send(string recipient, string message) =>
        Sent.Add($"{recipient}|{message}");
}

// In a unit test:
var fake = new FakeSender();
var svc = new NotificationService(fake);
svc.Notify("u@x.com", "hi");
// Assert: fake.Sent[0] == "u@x.com|Alert: hi"  -- no network, deterministic.
```

The interface is the seam. DIP is what *makes code testable* in the first place; the mock framework only fills the seam DIP created.

### 5. Keep the abstraction free of details (clause 2)

```csharp
// WRONG: the "abstraction" leaks the detail; it depends on System.Net.Mail.
public interface IMessageSender_Leaky
{
    void Send(System.Net.Mail.MailMessage message); // ties every caller to SMTP
}

// RIGHT: the abstraction speaks the consumer's language only.
public interface IMessageSender_Clean
{
    void Send(string recipient, string message);
}
```

If the interface exposes `MailMessage`, an `SmsSender` cannot honestly implement it and the abstraction depends on the detail, breaking clause 2.

## .NET in the wild

The framework is built on DIP; you consume abstractions and the container supplies details.

- `Microsoft.Extensions.DependencyInjection` : you register `services.AddScoped<IReportRepository, SqlReportRepository>()` and constructors receive the interface. The composition root is the IoC container. See `dotnet-pattern-architectural-dependency-injection`.
- Constructor injection in ASP.NET Core : controllers and minimal-API handlers declare the abstractions they need (`IReportRepository repo`); the framework injects the registered concrete. Your code never `new`s the detail.
- `ILogger<T>` : high-level code logs through the `ILogger<T>` abstraction; the configured provider (Console, Debug, Serilog) is the detail, chosen at the composition root.
- `IOptions<T>` : code depends on `IOptions<MyOptions>` rather than reading raw `IConfiguration`/files, inverting the dependency on the configuration source.
- `HttpClient` via `IHttpClientFactory` : you depend on the factory abstraction; lifetime, handler, and socket pooling details are inverted behind it instead of `new HttpClient()` in your policy class.

## Anti-patterns (summary)

Full detail in `references/anti-patterns.md`.

- NEVER `new` a volatile detail (DB, SMTP, clock, HTTP) inside a high-level class; inject the abstraction.
- NEVER confuse DIP with Dependency Injection or with an IoC container; DI is one way to apply DIP, the container automates DI.
- NEVER let the abstraction leak the detail's types (`SmtpClient`, `MailMessage`, `DbContext`), or you violate clause 2.
- NEVER let the high-level module reference the low-level assembly; invert it so the detail references the abstraction.
- NEVER add an interface with one implementation, no I/O, and no test need just to "follow DIP" (speculative, violates YAGNI).
- NEVER inject a Service Locator (`IServiceProvider`) and pull dependencies from it; that hides the dependencies and is not inversion.
- NEVER call `DateTime.Now`, `Guid.NewGuid()`, or `new Random()` directly in policy you need to test; depend on `TimeProvider`/an abstraction.

## Cross-references

- The technique and the IoC container mechanics : `dotnet-pattern-architectural-dependency-injection`.
- Choosing the concrete without `new` : `dotnet-pattern-creational-factory-method`.
- The other four principles and how they fit : `dotnet-pattern-principles-solid-overview`.
- Pattern selection and the full catalog : `dotnet-pattern-core-overview`.
- Deeper detail : `references/methods.md` (formal structure, UML, consequences), `references/examples.md` (complete runnable programs), `references/anti-patterns.md` (misapplications and fixes).

## Sources

- DotNetTutorials Dependency Inversion Principle: https://dotnettutorials.net/lesson/dependency-inversion-principle/
- DotNetTutorials SOLID Principles: https://dotnettutorials.net/lesson/solid-design-principles/
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Dependency injection guidelines: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines
- Logging in .NET (`ILogger<T>`): https://learn.microsoft.com/dotnet/core/extensions/logging
- `IHttpClientFactory` guidelines: https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory

Verified 2026-06-20.
