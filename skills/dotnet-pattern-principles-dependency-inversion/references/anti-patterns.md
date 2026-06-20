# Dependency Inversion Principle : Anti-patterns

Each entry: the symptom, the WRONG code, why it fails in C#/.NET, and the FIX. C# 13 / .NET 10.

## 1. New-is-glue : policy news-up a volatile detail

**Symptom** : a high-level class creates a concrete I/O collaborator (DB, SMTP, HTTP, file, clock) in its constructor or methods. You cannot test it without the real resource and cannot swap implementations.

```csharp
// WRONG
public sealed class NotificationService
{
    private readonly EmailSender _sender = new();          // hard-wired
    private readonly SqlReportRepository _repo = new("conn"); // hard-wired

    public void Notify(int reportId, string user)
    {
        var report = _repo.GetById(reportId);
        _sender.Send(user, $"Ready: {report?.Title}");
    }
}
```

**Why it fails** : the dependency arrow points high-level -> low-level. Every unit test opens a real SQL connection and a real SMTP socket. Changing infrastructure forces edits inside the tested business class, and you cannot send by SMS without rewriting policy.

```csharp
// FIX: depend on consumer-owned abstractions; inject the details.
public interface IMessageSender { void Send(string recipient, string message); }
public interface IReportRepository { Report? GetById(int id); }

public sealed class NotificationService(
    IMessageSender sender, IReportRepository repo)
{
    public void Notify(int reportId, string user)
    {
        var report = repo.GetById(reportId);
        sender.Send(user, $"Ready: {report?.Title}");
    }
}
public sealed record Report(int Id, string Title);
```

## 2. Confusing the principle with the technique or the tool

**Symptom** : "We use Dependency Injection, so DIP is handled," or "We have a container, so we are SOLID." The team conflates DIP (principle), DI (technique), and IoC container (tool).

```csharp
// WRONG: DI is used, but the abstraction is the concrete type, so nothing inverts.
services.AddScoped<SqlReportRepository>();  // registered, but...

public sealed class ReportService(SqlReportRepository repo) // depends on the CONCRETE
{
    public void Run() => repo.GetById(1);
}
```

**Why it fails** : injecting a *concrete* type still couples policy to the detail. The arrow never inverted. You used the technique (DI) without the principle (DIP). The container does not make you SOLID; it only automates wiring of whatever you registered.

```csharp
// FIX: register and depend on the abstraction.
services.AddScoped<IReportRepository, SqlReportRepository>();

public sealed class ReportService(IReportRepository repo)
{
    public void Run() => repo.GetById(1);
}
```

Note: DIP is satisfiable with a plain constructor parameter and no container at all. The container is convenience, not the principle. See `dotnet-pattern-architectural-dependency-injection`.

## 3. The leaky abstraction (clause 2 violation)

**Symptom** : the interface exposes the detail's concrete types, so every caller is recoupled to the mechanism the interface was supposed to hide.

```csharp
// WRONG: the "abstraction" depends on the detail.
public interface IMessageSender
{
    void Send(System.Net.Mail.MailMessage message); // ties all callers to SMTP
}
public interface IReportRepository
{
    Microsoft.EntityFrameworkCore.DbSet<Report> Reports { get; } // leaks EF Core
}
```

**Why it fails** : clause 2 says abstractions must not depend on details. An `SmsSender` cannot honestly produce a `MailMessage`; an in-memory repository cannot return a `DbSet<T>`. The detail has leaked through the seam, so swapping or faking is impossible.

```csharp
// FIX: express the abstraction in the consumer's vocabulary only.
public interface IMessageSender { void Send(string recipient, string message); }

public interface IReportRepository
{
    Report? GetById(int id);
    IReadOnlyList<Report> All();
}
public sealed record Report(int Id, string Title);
```

## 4. Wrong assembly ownership : implementer defines the interface

**Symptom** : the interface lives in the low-level/infrastructure project, and the high-level/domain project references *down* to infrastructure to see it. The dependency direction is not actually inverted.

```text
// WRONG (project references)
Domain.dll  ----references---->  Infrastructure.dll (defines IReportRepository)
//   ^ high-level depends on low-level: NOT inverted
```

**Why it fails** : the consumer (domain) now depends on the infrastructure assembly, dragging EF Core, SMTP, and HTTP packages into the pure domain. The interface being present does not help; the *direction* is wrong.

```text
// FIX: the consumer owns the abstraction; the detail references up.
Domain.dll (defines IReportRepository)  <----references----  Infrastructure.dll
//   detail depends on the abstraction (upward) = inverted
```

In .NET this is the Clean/Onion layering rule: the domain project defines the interfaces and references nothing outward; infrastructure references the domain to implement them.

## 5. Service Locator masquerading as inversion

**Symptom** : instead of declaring dependencies in the constructor, the class is handed `IServiceProvider` and pulls services from it on demand.

```csharp
// WRONG: dependencies are hidden inside the method body.
public sealed class ReportService(IServiceProvider services)
{
    public void Run()
    {
        var repo = services.GetRequiredService<IReportRepository>(); // hidden dependency
        var sender = services.GetRequiredService<IMessageSender>();  // hidden dependency
        sender.Send("u", repo.GetById(1)?.Title ?? "n/a");
    }
}
```

**Why it fails** : the constructor lies, it claims to need only `IServiceProvider`. Real dependencies are invisible, so tests cannot tell what to supply, and a missing registration fails at runtime instead of at construction. This is the Service Locator anti-pattern; it is not DIP because the class still controls resolution.

```csharp
// FIX: declare the real dependencies; let the container inject them.
public sealed class ReportService(IReportRepository repo, IMessageSender sender)
{
    public void Run() => sender.Send("u", repo.GetById(1)?.Title ?? "n/a");
}
```

## 6. Interface-per-class speculation (DIP as cargo cult)

**Symptom** : every class gets an `IFoo` with exactly one implementation, no I/O, and no test that fakes it, "to follow DIP."

```csharp
// WRONG: a record with no I/O hidden behind a pointless interface.
public interface IMoneyFormatter { string Format(decimal amount); }
public sealed class MoneyFormatter : IMoneyFormatter
{
    public string Format(decimal amount) => amount.ToString("C");
}
```

**Why it fails** : DIP targets *volatile* details (I/O, infrastructure, non-determinism). A pure, deterministic value formatter is stable, never swapped, and trivially testable as-is. The extra interface adds indirection and registration with zero benefit, this is speculative generality (YAGNI).

```csharp
// FIX: keep stable, pure logic concrete. Invert only volatile details.
public sealed class MoneyFormatter
{
    public string Format(decimal amount) => amount.ToString("C");
}
```

Introduce the interface the moment a second implementation or a genuine test seam appears, not before.

## 7. Hidden non-deterministic detail : DateTime.Now / Random in policy

**Symptom** : time-, GUID-, or randomness-dependent policy calls `DateTime.Now`, `Guid.NewGuid()`, or `new Random()` directly. Tests are flaky or impossible to pin.

```csharp
// WRONG: an untestable hidden dependency on the clock.
public sealed class TokenService
{
    public bool IsExpired(DateTimeOffset issued) =>
        DateTimeOffset.Now - issued > TimeSpan.FromHours(1); // hidden clock
}
```

**Why it fails** : `DateTimeOffset.Now` is a concrete, non-deterministic detail baked into the policy. A test cannot freeze "now," so expiry behavior cannot be asserted reliably, exactly the coupling DIP forbids.

```csharp
// FIX: depend on the TimeProvider abstraction (since .NET 8); inject a fake clock in tests.
public sealed class TokenService(TimeProvider clock)
{
    public bool IsExpired(DateTimeOffset issued) =>
        clock.GetUtcNow() - issued > TimeSpan.FromHours(1);
}
```

## Sources

- DotNetTutorials Dependency Inversion Principle: https://dotnettutorials.net/lesson/dependency-inversion-principle/
- DotNetTutorials SOLID Principles: https://dotnettutorials.net/lesson/solid-design-principles/
- Dependency injection guidelines (incl. anti-patterns): https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- `TimeProvider` class: https://learn.microsoft.com/dotnet/api/system.timeprovider

Verified 2026-06-20.
