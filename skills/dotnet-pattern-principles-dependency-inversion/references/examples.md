# Dependency Inversion Principle : Complete Examples

Each program is self-contained (`dotnet run` against a .NET 10 console project). Expected console output is shown as comments. C# 13 / .NET 10.

## Example 1 : the smell and the inversion (classic, hand-wired)

Shows the WRONG hard-wired version, then the RIGHT inverted version with a hand-written constructor injection (no container). Demonstrates swapping the detail with a one-line change.

```csharp
using System;

namespace Dip.Example1;

// ----- WRONG: high-level policy news-up a low-level detail. -----
file sealed class EmailSenderBad
{
    public void Send(string to, string body) =>
        Console.WriteLine($"[bad] SMTP -> {to}: {body}");
}

file sealed class NotificationServiceBad
{
    private readonly EmailSenderBad _sender = new(); // "new is glue"
    public void Notify(string user, string message) =>
        _sender.Send(user, $"Alert: {message}");
}

// ----- RIGHT: both sides depend on an abstraction the consumer owns. -----
public interface IMessageSender
{
    void Send(string recipient, string message);
}

public sealed class EmailSender : IMessageSender
{
    public void Send(string recipient, string message) =>
        Console.WriteLine($"SMTP -> {recipient}: {message}");
}

public sealed class SmsSender : IMessageSender
{
    public void Send(string recipient, string message) =>
        Console.WriteLine($"SMS  -> {recipient}: {message}");
}

// High-level policy depends ONLY on IMessageSender (primary constructor).
public sealed class NotificationService(IMessageSender sender)
{
    public void Notify(string user, string message) =>
        sender.Send(user, $"Alert: {message}");
}

internal static class Program
{
    private static void Main()
    {
        // The bad design: policy bound to SMTP, untestable.
        new NotificationServiceBad().Notify("ops@corp.com", "disk full");

        // The inverted design: composition root picks the detail.
        var viaEmail = new NotificationService(new EmailSender());
        viaEmail.Notify("ops@corp.com", "disk full");

        // Swap the implementation with a one-line change; policy untouched.
        var viaSms = new NotificationService(new SmsSender());
        viaSms.Notify("+15550000", "disk full");
    }
}

// Expected output:
// [bad] SMTP -> ops@corp.com: Alert: disk full
// SMTP -> ops@corp.com: Alert: disk full
// SMS  -> +15550000: Alert: disk full
```

## Example 2 : the test seam (fake instead of a real transport)

The interface created by DIP is the seam a test fills. No SMTP server, no network, deterministic assertions, using a hand-rolled fake (no mock library needed).

```csharp
using System;
using System.Collections.Generic;

namespace Dip.Example2;

public interface IMessageSender
{
    void Send(string recipient, string message);
}

public sealed class NotificationService(IMessageSender sender)
{
    public void Notify(string user, string message) =>
        sender.Send(user, $"Alert: {message}");
}

// A fake supplied in place of the real sender. Records calls instead of
// touching a network.
public sealed class FakeSender : IMessageSender
{
    public List<string> Sent { get; } = [];
    public void Send(string recipient, string message) =>
        Sent.Add($"{recipient}|{message}");
}

internal static class Program
{
    private static void Main()
    {
        var fake = new FakeSender();
        var service = new NotificationService(fake);

        service.Notify("u@x.com", "deploy done");

        // Hand-written assertions (stand in for xUnit/NUnit).
        Check(fake.Sent.Count == 1, "exactly one message sent");
        Check(fake.Sent[0] == "u@x.com|Alert: deploy done", "recipient and body correct");

        Console.WriteLine("All assertions passed.");
    }

    private static void Check(bool condition, string label)
    {
        if (!condition) throw new InvalidOperationException($"FAILED: {label}");
        Console.WriteLine($"PASS: {label}");
    }
}

// Expected output:
// PASS: exactly one message sent
// PASS: recipient and body correct
// All assertions passed.
```

## Example 3 : idiomatic .NET with the IoC container (consumer-owned abstraction)

The same inversion applied through `Microsoft.Extensions.DependencyInjection`. The domain owns `IReportRepository`; the infrastructure `SqlReportRepository` implements it; the container is the composition root. (Requires the `Microsoft.Extensions.DependencyInjection` and `Microsoft.Extensions.Logging.Console` packages.)

```csharp
using System;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace Dip.Example3;

// ----- Domain (high-level) owns the abstraction, in domain language. -----
public sealed record Report(int Id, string Title);

public interface IReportRepository
{
    Report? GetById(int id);
}

// High-level policy depends on the abstraction and on ILogger<T> (an
// abstraction the framework supplies).
public sealed class ReportService(IReportRepository repository, ILogger<ReportService> logger)
{
    public void Print(int id)
    {
        var report = repository.GetById(id);
        if (report is null)
        {
            logger.LogWarning("Report {Id} not found", id);
            return;
        }
        Console.WriteLine($"Report {report.Id}: {report.Title}");
    }
}

// ----- Infrastructure (low-level) depends on the domain abstraction. -----
public sealed class SqlReportRepository : IReportRepository
{
    public Report? GetById(int id) =>
        id > 0 ? new Report(id, $"Quarterly #{id}") : null;
}

internal static class Program
{
    private static void Main()
    {
        // Composition root: map abstraction -> detail.
        using var provider = new ServiceCollection()
            .AddLogging(b => b.AddConsole().SetMinimumLevel(LogLevel.Warning))
            .AddScoped<IReportRepository, SqlReportRepository>()
            .AddScoped<ReportService>()
            .BuildServiceProvider();

        var service = provider.GetRequiredService<ReportService>();
        service.Print(7);   // found
        service.Print(-1);  // not found -> warning via ILogger
    }
}

// Expected output (console logger formatting may vary slightly):
// Report 7: Quarterly #7
// warn: Dip.Example3.ReportService[0]
//       Report -1 not found
```

## Example 4 : inverting the clock with TimeProvider (clause 2, testable time)

Direct `DateTime.Now` is a hidden, untestable dependency. `TimeProvider` (the abstraction, since .NET 8) inverts it. The real provider runs in production; a fake fixed-time provider runs in tests, all without leaking the detail into the abstraction.

```csharp
using System;

namespace Dip.Example4;

// High-level policy depends on the TimeProvider abstraction, not DateTime.Now.
public sealed class GreetingService(TimeProvider clock)
{
    public string Greet(string name)
    {
        var hour = clock.GetUtcNow().Hour;
        var part = hour < 12 ? "morning" : hour < 18 ? "afternoon" : "evening";
        return $"Good {part}, {name}.";
    }
}

// A test double: time is frozen, so the assertion is deterministic.
public sealed class FixedTimeProvider(DateTimeOffset now) : TimeProvider
{
    public override DateTimeOffset GetUtcNow() => now;
}

internal static class Program
{
    private static void Main()
    {
        // Production: inject the real system clock.
        var live = new GreetingService(TimeProvider.System);
        Console.WriteLine(live.Greet("Ada") is { Length: > 0 }
            ? "live greeting produced"
            : "no greeting");

        // Test: inject a frozen clock; assert deterministically.
        var morning = new GreetingService(
            new FixedTimeProvider(new DateTimeOffset(2026, 6, 20, 9, 0, 0, TimeSpan.Zero)));
        Console.WriteLine(morning.Greet("Ada"));

        var evening = new GreetingService(
            new FixedTimeProvider(new DateTimeOffset(2026, 6, 20, 20, 0, 0, TimeSpan.Zero)));
        Console.WriteLine(evening.Greet("Ada"));
    }
}

// Expected output:
// live greeting produced
// Good morning, Ada.
// Good evening, Ada.
```

## Sources

- DotNetTutorials Dependency Inversion Principle: https://dotnettutorials.net/lesson/dependency-inversion-principle/
- DotNetTutorials SOLID Principles: https://dotnettutorials.net/lesson/solid-design-principles/
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Logging in .NET (`ILogger<T>`): https://learn.microsoft.com/dotnet/core/extensions/logging
- `TimeProvider` class: https://learn.microsoft.com/dotnet/api/system.timeprovider

Verified 2026-06-20.
