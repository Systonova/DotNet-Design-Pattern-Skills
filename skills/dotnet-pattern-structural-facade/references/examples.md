# Facade: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.

## Example 1: Classic GoF Facade (home-theater subsystem)

The canonical GoF example. A `HomeTheaterFacade` orchestrates many subsystem devices behind
two coarse methods. The subsystem classes have no reference to the facade and remain usable
on their own.

```csharp
namespace FacadeDemo.Classic;

// ---- Subsystem classes (each independently usable) ----
public sealed class Amplifier
{
    public void On()              => Console.WriteLine("Amplifier: on");
    public void SetVolume(int v)  => Console.WriteLine($"Amplifier: volume {v}");
    public void Off()             => Console.WriteLine("Amplifier: off");
}

public sealed class DvdPlayer
{
    public void On()                 => Console.WriteLine("DVD: on");
    public void Play(string movie)   => Console.WriteLine($"DVD: playing '{movie}'");
    public void Off()                => Console.WriteLine("DVD: off");
}

public sealed class Projector
{
    public void On()        => Console.WriteLine("Projector: on");
    public void WideScreen()=> Console.WriteLine("Projector: widescreen mode");
    public void Off()       => Console.WriteLine("Projector: off");
}

public sealed class Lights
{
    public void Dim(int percent) => Console.WriteLine($"Lights: dim to {percent}%");
    public void On()             => Console.WriteLine("Lights: on");
}

// ---- Facade: simple entry point that sequences the subsystem ----
public sealed class HomeTheaterFacade
{
    private readonly Amplifier _amp = new();
    private readonly DvdPlayer _dvd = new();
    private readonly Projector _projector = new();
    private readonly Lights _lights = new();

    public void WatchMovie(string movie)
    {
        Console.WriteLine("-- Get ready to watch a movie --");
        _lights.Dim(10);
        _projector.On();
        _projector.WideScreen();
        _amp.On();
        _amp.SetVolume(5);
        _dvd.On();
        _dvd.Play(movie);
    }

    public void EndMovie()
    {
        Console.WriteLine("-- Shutting movie theater down --");
        _dvd.Off();
        _amp.Off();
        _projector.Off();
        _lights.On();
    }
}

public static class Program
{
    public static void Main()
    {
        var theater = new HomeTheaterFacade();
        theater.WatchMovie("The Matrix");
        theater.EndMovie();
    }
}

// Expected output:
// -- Get ready to watch a movie --
// Lights: dim to 10%
// Projector: on
// Projector: widescreen mode
// Amplifier: on
// Amplifier: volume 5
// DVD: on
// DVD: playing 'The Matrix'
// -- Shutting movie theater down --
// DVD: off
// Amplifier: off
// Projector: off
// Lights: on
```

## Example 2: Transparent facade (clients may bypass it)

Shows that the facade does NOT hide the subsystem. Normal orders go through `OrderFacade`,
but an advanced caller reaches `Inventory` directly for a bulk pre-reservation the facade
does not expose.

```csharp
namespace FacadeDemo.Transparent;

public sealed class Inventory
{
    public bool IsAvailable(string sku, int qty)
    {
        Console.WriteLine($"Inventory: check {sku} x{qty}");
        return true;
    }
    public void Reserve(string sku, int qty) => Console.WriteLine($"Inventory: reserve {sku} x{qty}");
}

public sealed class Payment
{
    public bool Charge(string account, decimal amount)
    {
        Console.WriteLine($"Payment: charge {amount:C} to {account}");
        return true;
    }
}

public sealed class Shipping
{
    public string Schedule(string sku, int qty)
    {
        Console.WriteLine($"Shipping: schedule {sku} x{qty}");
        return "TRACK-001";
    }
}

public sealed class OrderFacade
{
    private readonly Inventory _inventory = new();
    private readonly Payment _payment = new();
    private readonly Shipping _shipping = new();

    public string PlaceOrder(string sku, int qty, string account, decimal price)
    {
        if (!_inventory.IsAvailable(sku, qty)) return "OUT_OF_STOCK";
        if (!_payment.Charge(account, price * qty)) return "PAYMENT_FAILED";
        _inventory.Reserve(sku, qty);
        return _shipping.Schedule(sku, qty);
    }
}

public static class Program
{
    public static void Main()
    {
        // Common case: go through the facade.
        var facade = new OrderFacade();
        string tracking = facade.PlaceOrder("BOOK-42", 2, "acct-9", 12.50m);
        Console.WriteLine($"Tracking: {tracking}");

        // Advanced case: reach the subsystem directly (transparent facade).
        var inventory = new Inventory();
        inventory.Reserve("PEN-1", 100);
        Console.WriteLine("Bulk pre-reservation done outside the facade.");
    }
}

// Expected output (currency formatting assumes the en-US culture):
// Inventory: check BOOK-42 x2
// Payment: charge $25.00 to acct-9
// Inventory: reserve BOOK-42 x2
// Shipping: schedule BOOK-42 x2
// Tracking: TRACK-001
// Inventory: reserve PEN-1 x100
// Bulk pre-reservation done outside the facade.
```

## Example 3: Idiomatic .NET facade registered in DI

The modern form. Subsystem classes implement interfaces and are registered in the container;
the facade injects them via a primary constructor and only sequences the calls. Everything is
mockable and lifetime-managed.

```csharp
namespace FacadeDemo.DependencyInjection;

using Microsoft.Extensions.DependencyInjection;

public interface IInventoryService { bool IsAvailable(string sku, int qty); void Reserve(string sku, int qty); }
public interface IPaymentService   { bool Charge(string account, decimal amount); }
public interface IShippingService  { string Schedule(string sku, int qty); }
public interface IOrderFacade      { string PlaceOrder(string sku, int qty, string account, decimal price); }

public sealed class InventoryService : IInventoryService
{
    public bool IsAvailable(string sku, int qty) { Console.WriteLine($"Inventory: check {sku} x{qty}"); return true; }
    public void Reserve(string sku, int qty)     => Console.WriteLine($"Inventory: reserve {sku} x{qty}");
}

public sealed class PaymentService : IPaymentService
{
    public bool Charge(string account, decimal amount) { Console.WriteLine($"Payment: charge {amount:C} to {account}"); return true; }
}

public sealed class ShippingService : IShippingService
{
    public string Schedule(string sku, int qty) { Console.WriteLine($"Shipping: schedule {sku} x{qty}"); return "TRACK-777"; }
}

// Thin facade: orchestrates injected subsystem services, holds no business rules.
public sealed class OrderFacade(
    IInventoryService inventory,
    IPaymentService payment,
    IShippingService shipping) : IOrderFacade
{
    public string PlaceOrder(string sku, int qty, string account, decimal price)
    {
        if (!inventory.IsAvailable(sku, qty)) return "OUT_OF_STOCK";
        if (!payment.Charge(account, price * qty)) return "PAYMENT_FAILED";
        inventory.Reserve(sku, qty);
        return shipping.Schedule(sku, qty);
    }
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddScoped<IInventoryService, InventoryService>();
        services.AddScoped<IPaymentService, PaymentService>();
        services.AddScoped<IShippingService, ShippingService>();
        services.AddScoped<IOrderFacade, OrderFacade>();

        using ServiceProvider provider = services.BuildServiceProvider();
        using IServiceScope scope = provider.CreateScope();

        var facade = scope.ServiceProvider.GetRequiredService<IOrderFacade>();
        string tracking = facade.PlaceOrder("LAMP-3", 1, "acct-42", 39.99m);
        Console.WriteLine($"Tracking: {tracking}");
    }
}

// Expected output (currency formatting assumes the en-US culture):
// Inventory: check LAMP-3 x1
// Payment: charge $39.99 to acct-42
// Inventory: reserve LAMP-3 x1
// Shipping: schedule LAMP-3 x1
// Tracking: TRACK-777
```

This example needs the `Microsoft.Extensions.DependencyInjection` NuGet package (included in
the `Microsoft.NET.Sdk.Web` SDK; add the package reference for a plain console project).

## Example 4: Thin facade over a real BCL subsystem (compression + IO)

A practical facade that hides a multi-step BCL subsystem (`FileStream`, `GZipStream`,
`StreamWriter`/`StreamReader`) behind two simple methods. The facade only sequences the BCL
calls; it owns no domain logic.

```csharp
namespace FacadeDemo.BclSubsystem;

using System.IO;
using System.IO.Compression;
using System.Text;

// Facade over the file + gzip + stream subsystem.
public sealed class CompressedTextFile
{
    public void Save(string path, string text)
    {
        using FileStream file = File.Create(path);
        using var gzip = new GZipStream(file, CompressionLevel.Optimal);
        using var writer = new StreamWriter(gzip, Encoding.UTF8);
        writer.Write(text);
    }

    public string Load(string path)
    {
        using FileStream file = File.OpenRead(path);
        using var gzip = new GZipStream(file, CompressionMode.Decompress);
        using var reader = new StreamReader(gzip, Encoding.UTF8);
        return reader.ReadToEnd();
    }
}

public static class Program
{
    public static void Main()
    {
        string path = Path.Combine(Path.GetTempPath(), "facade-demo.txt.gz");
        var store = new CompressedTextFile();

        store.Save(path, "Facade hides FileStream + GZipStream + StreamWriter.");
        string restored = store.Load(path);

        Console.WriteLine(restored);
        Console.WriteLine($"Round-trip ok: {restored.StartsWith("Facade")}");

        File.Delete(path);
    }
}

// Expected output:
// Facade hides FileStream + GZipStream + StreamWriter.
// Round-trip ok: True
```

## Sources

- DotNetTutorials, Facade Design Pattern in C#:
  https://dotnettutorials.net/lesson/facade-design-pattern/
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, `GZipStream`:
  https://learn.microsoft.com/dotnet/api/system.io.compression.gzipstream
- Microsoft Learn, `File.ReadAllText`:
  https://learn.microsoft.com/dotnet/api/system.io.file.readalltext

Verified 2026-06-20.
