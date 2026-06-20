# Dependency Injection / IoC: Complete Runnable Examples

Each program is self-contained. Examples 1 and 4 are plain console programs (only the
BCL). Examples 2 and 3 require the `Microsoft.Extensions.DependencyInjection` package
(included in the ASP.NET Core / Worker shared framework; add via
`dotnet add package Microsoft.Extensions.DependencyInjection` in a bare console app).
Target `net10.0`. Expected console output is shown as a trailing comment.

## Example 1: Pure DI and the three injection forms (classic GoF form, no container)

Shows constructor, property/setter, and method injection wired by hand in a composition
root. No framework dependency — this is "Pure DI".

```csharp
using System;

namespace PureDiForms;

// --- Abstractions ---
public interface IMessageSink { void Send(string message); }
public interface IAuditLog { void Write(string entry); }
public interface IClock { DateTime UtcNow { get; } }

// --- Concretes ---
public sealed class ConsoleSink : IMessageSink
{
    public void Send(string message) => Console.WriteLine($"SINK: {message}");
}

public sealed class NullAuditLog : IAuditLog
{
    public void Write(string entry) { /* no-op default */ }
}

public sealed class RecordingAuditLog : IAuditLog
{
    public void Write(string entry) => Console.WriteLine($"AUDIT: {entry}");
}

public sealed class FixedClock(DateTime fixedUtc) : IClock
{
    public DateTime UtcNow => fixedUtc;
}

// --- Client using all three injection forms ---
public sealed class OrderService(IMessageSink sink)        // (1) constructor injection
{
    // (2) property/setter injection: optional, safe no-op default
    public IAuditLog Audit { get; set; } = new NullAuditLog();

    // (3) method injection: the clock is needed only here and may vary per call
    public void Place(string order, IClock clock)
    {
        Audit.Write($"placing {order} at {clock.UtcNow:O}");
        sink.Send($"Order placed: {order} ({clock.UtcNow:yyyy-MM-dd})");
    }
}

public static class Program
{
    public static void Main()
    {
        // Composition root: the ONE place that knows concrete types.
        var orders = new OrderService(new ConsoleSink())
        {
            Audit = new RecordingAuditLog()        // opt in to auditing
        };

        IClock clock = new FixedClock(new DateTime(2026, 6, 20, 0, 0, 0, DateTimeKind.Utc));
        orders.Place("SKU-42", clock);
    }
}

// Expected output:
// AUDIT: placing SKU-42 at 2026-06-20T00:00:00.0000000Z
// SINK: Order placed: SKU-42 (2026-06-20)
```

## Example 2: The .NET container, lifetimes, and proving Scoped vs Singleton vs Transient

Registers all three lifetimes and prints instance ids to prove the semantics: a Singleton
is the same everywhere, a Scoped is one-per-scope, a Transient is new every resolution.

```csharp
using System;
using System.Threading;
using Microsoft.Extensions.DependencyInjection;

namespace ContainerLifetimes;

public interface ISingletonSvc { int Id { get; } }
public interface IScopedSvc { int Id { get; } }
public interface ITransientSvc { int Id { get; } }

public sealed class SingletonSvc : ISingletonSvc
{
    private static int _count;
    public int Id { get; } = Interlocked.Increment(ref _count);
}
public sealed class ScopedSvc : IScopedSvc
{
    private static int _count;
    public int Id { get; } = Interlocked.Increment(ref _count);
}
public sealed class TransientSvc : ITransientSvc
{
    private static int _count;
    public int Id { get; } = Interlocked.Increment(ref _count);
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddSingleton<ISingletonSvc, SingletonSvc>();
        services.AddScoped<IScopedSvc, ScopedSvc>();
        services.AddTransient<ITransientSvc, TransientSvc>();

        using ServiceProvider provider = services.BuildServiceProvider();

        for (int request = 1; request <= 2; request++)
        {
            using IServiceScope scope = provider.CreateScope();
            IServiceProvider sp = scope.ServiceProvider;

            var single = sp.GetRequiredService<ISingletonSvc>();
            var scoped1 = sp.GetRequiredService<IScopedSvc>();
            var scoped2 = sp.GetRequiredService<IScopedSvc>();
            var trans1 = sp.GetRequiredService<ITransientSvc>();
            var trans2 = sp.GetRequiredService<ITransientSvc>();

            Console.WriteLine($"Scope {request}: singleton={single.Id} " +
                $"scoped=({scoped1.Id},{scoped2.Id}) transient=({trans1.Id},{trans2.Id})");
        }
    }
}

// Expected output:
// Scope 1: singleton=1 scoped=(1,1) transient=(1,2)
// Scope 2: singleton=1 scoped=(2,2) transient=(3,4)
//
// singleton id never changes; scoped id is constant WITHIN a scope but differs BETWEEN
// scopes; transient id increments on every single resolution.
```

## Example 3: Constructor injection by the container, plus the captive-dependency guard

The container auto-injects `INotifier`'s dependency. The second half proves that
`ValidateScopes` catches a Singleton capturing a Scoped service at resolution time.

```csharp
using System;
using Microsoft.Extensions.DependencyInjection;

namespace ContainerInjectionAndCaptive;

public interface IMessageSink { void Send(string message); }
public sealed class ConsoleSink : IMessageSink
{
    public void Send(string message) => Console.WriteLine($"SINK: {message}");
}

// Constructor injection performed by the container: it resolves IMessageSink for us.
public sealed class Notifier(IMessageSink sink)
{
    public void Ping(string who) => sink.Send($"Hello, {who}");
}

// A Scoped unit of work, and a Singleton that WRONGLY depends on it (captive dependency).
public interface IUnitOfWork { }
public sealed class UnitOfWork : IUnitOfWork { }
public sealed class BadSingleton(IUnitOfWork uow)
{
    public IUnitOfWork Uow { get; } = uow;
}

public static class Program
{
    public static void Main()
    {
        // Part A: normal constructor injection.
        var services = new ServiceCollection();
        services.AddSingleton<IMessageSink, ConsoleSink>();
        services.AddTransient<Notifier>();
        using (var provider = services.BuildServiceProvider())
        {
            provider.GetRequiredService<Notifier>().Ping("Ada");
        }

        // Part B: captive dependency caught by ValidateScopes.
        var bad = new ServiceCollection();
        bad.AddScoped<IUnitOfWork, UnitOfWork>();
        bad.AddSingleton<BadSingleton>();
        using var badProvider = bad.BuildServiceProvider(
            new ServiceProviderOptions { ValidateScopes = true });

        try
        {
            // Resolving a Singleton that needs a Scoped service from the ROOT scope throws.
            _ = badProvider.GetRequiredService<BadSingleton>();
            Console.WriteLine("No error (unexpected).");
        }
        catch (InvalidOperationException ex)
        {
            Console.WriteLine($"Captive dependency rejected: {ex.GetType().Name}");
        }
    }
}

// Expected output:
// SINK: Hello, Ada
// Captive dependency rejected: InvalidOperationException
```

## Example 4: ActivatorUtilities mixing container services with a runtime value

Builds an unregistered `Invoice` whose `IMessageSink` comes from the container and whose
`customer` is a runtime argument — the typed-factory technique.

```csharp
using System;
using Microsoft.Extensions.DependencyInjection;

namespace ActivatorUtilitiesDemo;

public interface IMessageSink { void Send(string message); }
public sealed class ConsoleSink : IMessageSink
{
    public void Send(string message) => Console.WriteLine($"SINK: {message}");
}

// NOT registered in the container; built on demand with a mix of DI + explicit args.
public sealed class Invoice(IMessageSink sink, string customer, decimal amount)
{
    public void Notify() => sink.Send($"Invoice for {customer}: {amount:C}");
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddSingleton<IMessageSink, ConsoleSink>();
        using ServiceProvider provider = services.BuildServiceProvider();

        // sink resolved from the container; "Acme" and 99m supplied explicitly.
        Invoice inv = ActivatorUtilities.CreateInstance<Invoice>(provider, "Acme", 99m);
        inv.Notify();

        // A reusable factory avoids re-reflecting the constructor on each create.
        var factory = ActivatorUtilities.CreateFactory(
            typeof(Invoice), [typeof(string), typeof(decimal)]);
        var inv2 = (Invoice)factory(provider, ["Globex", 5m]);
        inv2.Notify();
    }
}

// Expected output (current culture en-US):
// SINK: Invoice for Acme: $99.00
// SINK: Invoice for Globex: $5.00
```

## Sources

- DotNetTutorials, "Inversion of Control (IoC) in C#":
  https://dotnettutorials.net/lesson/inversion-of-control-design-pattern-csharp/
- DotNetTutorials, "Dependency Injection Design Pattern in C#":
  https://dotnettutorials.net/lesson/dependency-injection-design-pattern-csharp/
- DotNetTutorials, "Dependency Inversion Principle in C#":
  https://dotnettutorials.net/lesson/dependency-inversion-principle/
- Microsoft Learn, "Dependency injection in .NET":
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, "Dependency injection guidelines":
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines
- Microsoft Learn, `ActivatorUtilities`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.activatorutilities
- Microsoft Learn, `ServiceLifetime`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.servicelifetime

Verified 2026-06-20.
