---
name: dotnet-pattern-structural-facade
description: >
  Use when you want a single simplified entry point over a complicated subsystem of many
  interacting classes, e.g. "I have to call five services in the right order just to place
  an order and the calling code is a mess" or "I want one clean method clients call instead
  of wiring up a dozen low-level objects".
  Prevents the facade degenerating into a god-object stuffed with business logic, and stops
  it from being confused with Adapter (which converts one incompatible interface) or
  Mediator (which coordinates peers that talk back).
  Covers the Facade pattern (Facade/subsystem classes/Client), transparent vs opaque
  facades (the facade does NOT forbid direct subsystem use), Facade vs Adapter and Facade
  vs Mediator, and the idiomatic .NET facade: a thin DI-registered service that orchestrates
  several injected subsystem services. Targets C# 13 / .NET 10.
  Keywords: facade pattern, structural pattern, simplify subsystem, single entry point,
  wrapper over many classes, hide complexity, orchestration service, how do I simplify a
  complex API, how do I provide one method over many services, opaque facade, transparent
  facade, facade vs adapter, facade vs mediator, keep facade thin, god object.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Facade Design Pattern

Provide a unified interface to a set of interfaces in a subsystem. Facade defines a
higher-level interface that makes the subsystem easier to use.

## Quick Reference

| GoF role          | C# construct                                                       |
| ----------------- | ----------------------------------------------------------------- |
| Facade            | `sealed class OrderFacade` exposing a few high-level methods       |
| Subsystem classes | `Inventory`, `Payment`, `Shipping`, ... (each still usable alone)  |
| Client            | Code that calls `facade.PlaceOrder(...)` instead of wiring them up |
| Idiomatic .NET    | A DI-registered service whose ctor injects the subsystem services  |

| Use when                                                      | Avoid when                                                       |
| ------------------------------------------------------------- | --------------------------------------------------------------- |
| A common task spans many subsystem calls in a fixed sequence  | The subsystem is already one simple class — there is nothing to simplify |
| You want to decouple clients from subsystem internals/wiring  | You need to CONVERT one incompatible interface (use Adapter)     |
| You want one obvious entry point for the 80% use case         | Peers must talk back and forth with each other (use Mediator)    |
| You are layering: present a clean API over a messy library    | You would only forward one call 1:1 (a pointless pass-through)   |

## Decision Tree

```
Should I use Facade here?
|
+-- Is there a SUBSYSTEM of several classes a client must coordinate?
|     NO  -> nothing to simplify; a Facade adds an empty layer. Stop.
|     YES -> continue
|
+-- Do clients repeatedly perform the SAME multi-step orchestration?
|     NO  -> maybe they need different slices; a Facade may over-constrain. Reconsider.
|     YES -> continue
|
+-- Will the new type just SIMPLIFY access (no new behavior, no business rules)?
|     YES -> Facade. Keep it thin: orchestrate, don't compute.
|     NO  -> if it adds real domain logic it's a domain Service, not a Facade.
|            (A Facade that grows rules becomes a god-object anti-pattern.)
```

```
Facade vs Adapter vs Mediator?
|
+-- Goal is to SIMPLIFY access to MANY classes behind one easy API?  -> Facade
+-- Goal is to CONVERT ONE existing interface into the one a client expects? -> Adapter
+-- Goal is to let MANY peers communicate without referencing each other,
    with two-way coordination between them?                          -> Mediator
```

## Structure

- **Facade** -> `sealed class` (e.g. `OrderFacade`) that knows which subsystem classes to
  call and in what order, and delegates client requests to them. Holds no domain rules.
- **Subsystem classes** -> the many cooperating types (`Inventory`, `Payment`,
  `Shipping`). They do the real work and have no reference to the Facade. Clients MAY still
  use them directly (the facade is transparent, not a wall).
- **Client** -> calls the Facade for the common case; reaches past it to a subsystem class
  only for the rare advanced case.

## Patterns

### 1. Classic GoF Facade (facade `new`s the subsystem)

The textbook form: the facade owns and constructs its subsystem objects, exposing one or
two coarse methods. Subsystem classes do not know the facade exists.

```csharp
// Subsystem classes — each independently usable.
public sealed class Inventory
{
    public bool IsAvailable(string sku, int qty) { Console.WriteLine($"Inventory: check {sku} x{qty}"); return true; }
    public void Reserve(string sku, int qty)     => Console.WriteLine($"Inventory: reserve {sku} x{qty}");
}

public sealed class Payment
{
    public bool Charge(string account, decimal amount) { Console.WriteLine($"Payment: charge {amount:C} to {account}"); return true; }
}

public sealed class Shipping
{
    public string Schedule(string sku, int qty) { Console.WriteLine($"Shipping: schedule {sku} x{qty}"); return "TRACK-001"; }
}

// Facade: simple entry point that orchestrates the subsystem in order.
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
        return _shipping.Schedule(sku, qty); // tracking number
    }
}
```

```csharp
var facade = new OrderFacade();
string tracking = facade.PlaceOrder("BOOK-42", 2, "acct-9", 12.50m);
Console.WriteLine($"Tracking: {tracking}");   // Tracking: TRACK-001
```

### 2. Transparent facade: clients may still use the subsystem directly

A facade does NOT hide or seal off the subsystem. It offers the easy path; advanced clients
keep full access to the low-level classes for the 20% case the facade does not cover. This
is the **transparent** (default) facade.

```csharp
var inventory = new Inventory();   // subsystem class used directly...
inventory.Reserve("PEN-1", 100);   // ...for a bulk pre-reservation the facade doesn't expose

var facade = new OrderFacade();    // ...while normal orders still go through the facade
facade.PlaceOrder("PEN-1", 1, "acct-9", 0.99m);
```

An **opaque** facade instead makes the subsystem types `internal` so only the facade (in the
same assembly) can reach them — choose this only when you must enforce that no client bypasses
the facade. Prefer transparent: it keeps the escape hatch open and avoids over-constraining.

### 3. Idiomatic .NET: a thin facade service registered in DI

In modern .NET the facade is an injectable service. The subsystem classes become services
too, registered in the container; the facade takes them via primary-constructor injection and
orchestrates them. This keeps it testable (mock the subsystem) and lifetime-managed.

```csharp
using Microsoft.Extensions.DependencyInjection;

public interface IInventoryService { bool IsAvailable(string sku, int qty); void Reserve(string sku, int qty); }
public interface IPaymentService   { bool Charge(string account, decimal amount); }
public interface IShippingService  { string Schedule(string sku, int qty); }

public interface IOrderFacade { string PlaceOrder(string sku, int qty, string account, decimal price); }

// Facade depends on ABSTRACTIONS of the subsystem; it only sequences calls.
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

// Composition root: register subsystem + facade.
var services = new ServiceCollection();
services.AddScoped<IInventoryService, InventoryService>();
services.AddScoped<IPaymentService, PaymentService>();
services.AddScoped<IShippingService, ShippingService>();
services.AddScoped<IOrderFacade, OrderFacade>();
```

The facade has NO `if`-laden pricing rules, no tax math, no retries — those belong in the
subsystem services. The facade only decides the order of calls and short-circuits on failure.

### 4. Keep the facade thin (no business-logic creep)

The single most common failure is the facade absorbing logic that belongs in the subsystem.
A thin facade forwards and sequences; a fat facade computes.

```csharp
// THIN (good): orchestrate only.
public sealed class ReportFacade(IDataSource data, IFormatter formatter, IMailer mailer)
{
    public void EmailDailyReport(string to)
    {
        var rows = data.LoadToday();          // subsystem owns the query
        var html = formatter.ToHtml(rows);    // subsystem owns formatting
        mailer.Send(to, "Daily report", html);// subsystem owns delivery
    }
}
```

If you find yourself writing tax tables, validation rules, or retry loops inside the facade,
extract them into a subsystem service. The facade should read like a short recipe.

## .NET in the wild

- **`HttpClient`** — a facade over `HttpMessageHandler`, `SocketsHttpHandler`, connection
  pooling, DNS resolution, TLS, and header handling. `GetStringAsync(url)` hides the whole
  request/response subsystem, yet you can still drop to `HttpRequestMessage` and a custom
  handler when you need to.
- **`WebApplication` / `Host` (`WebApplication.CreateBuilder`)** — a facade over the entire
  startup subsystem: configuration, logging, DI container, the Kestrel server, and the
  middleware pipeline. One builder call wires up dozens of cooperating components.
- **`File.ReadAllText` / `File.WriteAllText`** — a facade over `FileStream`, `StreamReader`,
  encoding detection, and buffering. One line replaces the open/read/close dance, while the
  underlying `FileStream` API remains available for streaming scenarios.
- **`ILogger` / `ILoggerFactory`** — a facade over the logging-provider subsystem (console,
  debug, EventSource, third-party sinks). `logger.LogInformation(...)` fans out to every
  configured provider without the caller knowing they exist.

## Anti-patterns (summary)

- NEVER let the facade accumulate business rules — pricing, validation, retries belong in
  subsystem services; a rule-laden facade becomes an untestable god-object.
- NEVER make the facade a 1:1 pass-through that forwards a single call to a single class —
  that adds a layer with no simplification; call the class directly.
- NEVER force every access through the facade by hiding subsystems unless you truly need an
  opaque boundary; over-sealing removes the escape hatch transparent facades intend to keep.
- NEVER confuse Facade with Adapter — Facade simplifies access to MANY classes; Adapter
  CONVERTS ONE class's interface to the one a client expects.
- NEVER confuse Facade with Mediator — a facade calls down into a subsystem one way; a
  mediator coordinates peers that talk back to it.
- NEVER have subsystem classes depend on the facade — dependencies point only from facade to
  subsystem, never the reverse, or you create a cycle.
- NEVER `new` heavy subsystem services inside the facade in DI code — inject them so lifetimes
  and mocking work.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-structural-adapter` — convert ONE incompatible interface into the one a
  client expects (Facade simplifies many; Adapter converts one).
- `dotnet-pattern-behavioral-mediator` — coordinate communication between peer objects that
  talk back (Facade is one-way into a subsystem; Mediator is two-way between colleagues).
- `dotnet-pattern-core-overview` — the catalog and how the structural patterns relate.

## Sources

- DotNetTutorials, Facade Design Pattern in C#:
  https://dotnettutorials.net/lesson/facade-design-pattern/
- Microsoft Learn, `HttpClient`:
  https://learn.microsoft.com/dotnet/api/system.net.http.httpclient
- Microsoft Learn, `WebApplication`:
  https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.builder.webapplication
- Microsoft Learn, `File.ReadAllText`:
  https://learn.microsoft.com/dotnet/api/system.io.file.readalltext
- Microsoft Learn, Logging in .NET (`ILogger`):
  https://learn.microsoft.com/dotnet/core/extensions/logging
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
