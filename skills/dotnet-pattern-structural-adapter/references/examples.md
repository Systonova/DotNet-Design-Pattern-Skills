# Adapter: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable
enabled, implicit usings) and run with `dotnet run`. Expected console output is shown
as comments.

## Example 1: Object Adapter and Class Adapter side by side (classic GoF)

Shows both forms reaching the same Target. The Object Adapter composes the Adaptee;
the Class Adapter inherits it. The Client only ever sees `ITemperatureSensor`.

```csharp
namespace AdapterDemo.ObjectVsClass;

// Target: what the client calls.
public interface ITemperatureSensor
{
    double GetCelsius();
}

// Adaptee: existing, Fahrenheit-based. NOT sealed so the class adapter can inherit it.
public class FahrenheitProbe
{
    public virtual double ReadFahrenheit() => 98.6;
}

// Object Adapter: composes the Adaptee (preferred in C#).
public sealed class ObjectAdapter(FahrenheitProbe probe) : ITemperatureSensor
{
    public double GetCelsius() => (probe.ReadFahrenheit() - 32) * 5 / 9;
}

// Class Adapter: inherits the Adaptee, implements the Target.
public sealed class ClassAdapter : FahrenheitProbe, ITemperatureSensor
{
    public double GetCelsius() => (ReadFahrenheit() - 32) * 5 / 9;
}

public static class Program
{
    // Client depends only on the Target.
    private static void Report(ITemperatureSensor sensor) =>
        Console.WriteLine($"{sensor.GetCelsius():F1} C");

    public static void Main()
    {
        Report(new ObjectAdapter(new FahrenheitProbe())); // 37.0 C
        Report(new ClassAdapter());                       // 37.0 C
    }
}

// Expected output:
// 37.0 C
// 37.0 C
```

## Example 2: Adapting a sealed third-party SDK behind a domain interface

The realistic case: a `sealed` vendor type with the wrong shape (cents, string
result, vendor exception). The Adapter is the only code that names the SDK and maps
its error model to a domain exception.

```csharp
namespace AdapterDemo.ThirdParty;

// Adaptee: a SEALED third-party SDK we cannot edit or inherit.
public sealed class AcmePaymentSdk
{
    public string Charge(long amountCents, string token)
    {
        if (string.IsNullOrEmpty(token))
            throw new InvalidOperationException("ACME-ERR: missing token");
        return $"ACME-OK-{amountCents}";
    }
}

// Domain exception the rest of the app understands.
public sealed class PaymentFailedException(string message) : Exception(message);

// Target: our interface.
public interface IPaymentGateway
{
    bool Pay(decimal dollars, string customerToken);
}

// Adapter: dollars -> cents, string -> bool, vendor exception -> domain exception.
public sealed class AcmePaymentAdapter(AcmePaymentSdk sdk) : IPaymentGateway
{
    public bool Pay(decimal dollars, string customerToken)
    {
        try
        {
            long cents = (long)(dollars * 100);
            string result = sdk.Charge(cents, customerToken);
            return result.StartsWith("ACME-OK", StringComparison.Ordinal);
        }
        catch (InvalidOperationException ex)
        {
            throw new PaymentFailedException("Payment rejected by gateway.");
            // (original vendor message ex.Message stays inside the adapter)
        }
    }
}

public static class Program
{
    public static void Main()
    {
        IPaymentGateway gateway = new AcmePaymentAdapter(new AcmePaymentSdk());

        Console.WriteLine(gateway.Pay(19.99m, "tok_123")); // True

        try
        {
            gateway.Pay(5m, "");
        }
        catch (PaymentFailedException ex)
        {
            Console.WriteLine(ex.Message); // Payment rejected by gateway.
        }
    }
}

// Expected output:
// True
// Payment rejected by gateway.
```

## Example 3: Two-way adapter plus BCL adapters (StreamReader, Cast)

The two-way adapter is usable as either interface. The same program also exercises
two real BCL adapters: `StreamReader` adapting a `Stream`, and `Enumerable.Cast`
adapting a non-generic `ArrayList` to `IEnumerable<int>`.

```csharp
using System.Collections;
using System.Text;

namespace AdapterDemo.TwoWayAndBcl;

public interface ICelsius { double Celsius { get; } }
public interface IFahrenheit { double Fahrenheit { get; } }

// Two-way adapter: one object, both interfaces.
public sealed class TwoWayTemperature(double celsius) : ICelsius, IFahrenheit
{
    public double Celsius => celsius;
    public double Fahrenheit => celsius * 9 / 5 + 32;
}

public static class Program
{
    public static void Main()
    {
        var t = new TwoWayTemperature(100);
        ICelsius asC = t;
        IFahrenheit asF = t;
        Console.WriteLine($"{asC.Celsius} C = {asF.Fahrenheit} F"); // 100 C = 212 F

        // BCL Object Adapter: StreamReader adapts a byte Stream into a TextReader.
        using var stream = new MemoryStream(Encoding.UTF8.GetBytes("hello\nworld"));
        using var reader = new StreamReader(stream);
        Console.WriteLine(reader.ReadLine()); // hello

        // BCL Adapter: Cast adapts a non-generic ArrayList to IEnumerable<int>.
        var legacy = new ArrayList { 1, 2, 3 };
        int sum = legacy.Cast<int>().Sum();
        Console.WriteLine(sum); // 6
    }
}

// Expected output:
// 100 C = 212 F
// hello
// 6
```

## Example 4: Idiomatic .NET — SDK adapter via DI, plus a delegate adapter

The modern form: an interface, a fake for tests and an SDK-backed adapter for
production, both resolved from the DI container. Also shows a `Func<>` acting as a
lightweight adapter for a one-call translation.

```csharp
using Microsoft.Extensions.DependencyInjection;

namespace AdapterDemo.DiAndDelegate;

public interface IClock
{
    DateTimeOffset Now { get; }
}

// Adapter over the static BCL clock so callers can be tested with a fake.
public sealed class SystemClockAdapter : IClock
{
    public DateTimeOffset Now => DateTimeOffset.UnixEpoch; // fixed for deterministic output
}

// A consumer depending only on the abstraction.
public sealed class Greeter(IClock clock)
{
    public string Greet() => $"Now: {clock.Now:yyyy-MM-dd}";
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddSingleton<IClock, SystemClockAdapter>(); // swap-in seam
        services.AddSingleton<Greeter>();

        using ServiceProvider provider = services.BuildServiceProvider();
        var greeter = provider.GetRequiredService<Greeter>();
        Console.WriteLine(greeter.Greet()); // Now: 1970-01-01

        // Delegate-as-adapter: translate a string into its upper-cased form.
        Func<string, string> shout = s => s.ToUpperInvariant();
        Console.WriteLine(shout("adapter")); // ADAPTER
    }
}

// Expected output:
// Now: 1970-01-01
// ADAPTER
```

This example needs the `Microsoft.Extensions.DependencyInjection` package
(included in the ASP.NET Core shared framework; add the NuGet package for a plain
console app).

## Sources

- DotNetTutorials, Adapter Design Pattern in C#:
  https://dotnettutorials.net/lesson/adapter-design-pattern/
- Microsoft Learn, `StreamReader`:
  https://learn.microsoft.com/dotnet/api/system.io.streamreader
- Microsoft Learn, `Enumerable.Cast`:
  https://learn.microsoft.com/dotnet/api/system.linq.enumerable.cast
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, `ServiceCollection`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.servicecollection

Verified 2026-06-20.
