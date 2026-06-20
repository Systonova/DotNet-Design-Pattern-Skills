# Factory Method: Complete Runnable Programs

Each program is self-contained. Classic GoF form first, then the idiomatic .NET
forms (`Func<T>`, DI/`IServiceProvider`, keyed services). Expected console output is
shown as comments at the end of each file.

## Example 1 — Simple/Static Factory (input-driven)

```csharp
// File: Program.cs  (console app, net10.0)
namespace FactoryMethod.SimpleFactory;

public interface IDocument
{
    string Render();
}

public sealed class PdfDocument : IDocument
{
    public string Render() => "Rendering PDF document";
}

public sealed class WordDocument : IDocument
{
    public string Render() => "Rendering Word document";
}

public enum DocKind { Pdf, Word }

public static class DocumentFactory
{
    public static IDocument Create(DocKind kind) => kind switch
    {
        DocKind.Pdf  => new PdfDocument(),
        DocKind.Word => new WordDocument(),
        _ => throw new ArgumentOutOfRangeException(nameof(kind), kind, "Unsupported kind")
    };
}

public static class Program
{
    public static void Main()
    {
        foreach (DocKind kind in Enum.GetValues<DocKind>())
        {
            IDocument doc = DocumentFactory.Create(kind);
            Console.WriteLine(doc.Render());
        }
    }
}

// Expected output:
// Rendering PDF document
// Rendering Word document
```

## Example 2 — Classic GoF Factory Method (subclass-driven)

```csharp
// File: Program.cs  (console app, net10.0)
namespace FactoryMethod.Classic;

// Product
public interface ITransport
{
    string Deliver(string cargo);
}

// ConcreteProducts
public sealed class Truck : ITransport
{
    public string Deliver(string cargo) => $"Delivering {cargo} by road in a truck";
}

public sealed class Ship : ITransport
{
    public string Deliver(string cargo) => $"Delivering {cargo} by sea in a ship";
}

// Creator: owns the workflow, defers the product choice to subclasses.
public abstract class Logistics
{
    protected abstract ITransport CreateTransport();   // the Factory Method

    public string Plan(string cargo)
    {
        ITransport transport = CreateTransport();
        return $"[plan] {transport.Deliver(cargo)}";
    }
}

// ConcreteCreators
public sealed class RoadLogistics : Logistics
{
    protected override ITransport CreateTransport() => new Truck();
}

public sealed class SeaLogistics : Logistics
{
    protected override ITransport CreateTransport() => new Ship();
}

public static class Program
{
    public static void Main()
    {
        Logistics[] planners = [new RoadLogistics(), new SeaLogistics()];
        foreach (Logistics planner in planners)
            Console.WriteLine(planner.Plan("electronics"));
    }
}

// Expected output:
// [plan] Delivering electronics by road in a truck
// [plan] Delivering electronics by sea in a ship
```

## Example 3 — Idiomatic .NET: `Func<T>` delegate factory

```csharp
// File: Program.cs  (console app, net10.0)
namespace FactoryMethod.FuncDelegate;

public interface IReport
{
    string Build();
}

public sealed class SalesReport : IReport
{
    public string Build() => "Sales report (Q-to-date)";
}

public sealed class AuditReport : IReport
{
    public string Build() => "Audit report (full)";
}

// No Creator hierarchy: the creation step is injected as a delegate.
public sealed class ReportRunner(Func<IReport> reportFactory)
{
    public string Run()
    {
        IReport report = reportFactory();   // fresh instance per call
        return report.Build();
    }
}

public static class Program
{
    public static void Main()
    {
        var salesRunner = new ReportRunner(() => new SalesReport());
        var auditRunner = new ReportRunner(() => new AuditReport());

        Console.WriteLine(salesRunner.Run());
        Console.WriteLine(auditRunner.Run());
    }
}

// Expected output:
// Sales report (Q-to-date)
// Audit report (full)
```

## Example 4 — Idiomatic .NET: DI typed factory + keyed services

```csharp
// File: Program.cs  (console app, net10.0)
// Requires PackageReference: Microsoft.Extensions.DependencyInjection
using Microsoft.Extensions.DependencyInjection;

namespace FactoryMethod.DependencyInjection;

public interface IPaymentGateway
{
    string Charge(decimal amount);
}

public sealed class StripeGateway : IPaymentGateway
{
    public string Charge(decimal amount) => $"Stripe charged {amount:C}";
}

public sealed class PayPalGateway : IPaymentGateway
{
    public string Charge(decimal amount) => $"PayPal charged {amount:C}";
}

public enum Provider { Stripe, PayPal }

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();

        // Keyed registrations: the container is the factory.
        services.AddKeyedTransient<IPaymentGateway, StripeGateway>(Provider.Stripe);
        services.AddKeyedTransient<IPaymentGateway, PayPalGateway>(Provider.PayPal);

        // A typed factory delegate that selects by key from the provider.
        services.AddSingleton<Func<Provider, IPaymentGateway>>(sp =>
            provider => sp.GetRequiredKeyedService<IPaymentGateway>(provider));

        using ServiceProvider root = services.BuildServiceProvider();

        var factory = root.GetRequiredService<Func<Provider, IPaymentGateway>>();
        Console.WriteLine(factory(Provider.Stripe).Charge(19.99m));
        Console.WriteLine(factory(Provider.PayPal).Charge(5.00m));

        // Direct keyed resolution is also a factory call:
        IPaymentGateway direct = root.GetRequiredKeyedService<IPaymentGateway>(Provider.Stripe);
        Console.WriteLine(direct.Charge(100m));
    }
}

// Expected output (invariant/en-US currency formatting):
// Stripe charged $19.99
// PayPal charged $5.00
// Stripe charged $100.00
```

## Sources

- https://dotnettutorials.net/lesson/factory-design-pattern-csharp/
- https://dotnettutorials.net/lesson/factory-method-design-pattern-csharp/
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-keyed-services
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.servicecollection

Verified 2026-06-20.
