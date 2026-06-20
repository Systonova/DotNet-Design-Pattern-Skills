# Facade: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role              | Responsibility                                                                                          |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| Facade            | Knows which subsystem classes handle a request and delegates client requests to the right ones in the right order. Exposes a small, high-level API. Holds NO domain rules. |
| Subsystem classes | Implement the actual subsystem functionality. Handle work assigned by the Facade. Have NO knowledge of and NO reference to the Facade. |
| Client            | Uses the Facade for the common case instead of wiring up subsystem classes itself. May still reach a subsystem class directly for advanced cases (transparent facade). |

The dependency direction is one-way: Client -> Facade -> Subsystem. Subsystem classes never
depend on the Facade, so the subsystem stays independently usable and testable.

## Text UML / ASCII class diagram

```
        Client
          |
          | calls high-level method(s)
          v
   +----------------+
   |    Facade      |  (sealed; thin; orchestrates only)
   +----------------+
   | + PlaceOrder() |
   +----------------+
     |     |     |
     |     |     +--------------------+
     |     +--------+                 |
     v              v                 v
+-----------+  +-----------+   +-----------+
| Inventory |  |  Payment  |   | Shipping  |   <- subsystem classes
+-----------+  +-----------+   +-----------+   (no reference back to Facade)
| IsAvail() |  | Charge()  |   | Schedule()|
| Reserve() |  +-----------+   +-----------+
+-----------+

  Client may also call any subsystem class directly (transparent facade):
        Client - - - - - - - - - - - - - - -> Inventory.Reserve(...)
```

## Transparent vs opaque facade

| Variant     | Subsystem visibility                          | When to choose                                                  |
| ----------- | --------------------------------------------- | -------------------------------------------------------------- |
| Transparent | Subsystem types are `public`; clients MAY use them directly. The facade is a convenience, not a wall. | Default. Keeps an escape hatch for advanced use cases the facade does not cover. |
| Opaque      | Subsystem types are `internal`; only the facade (same assembly) can reach them. | Only when you must enforce that no client bypasses the facade (e.g. invariants that must always run). |

GoF describes both: "Facade does not prevent applications from using subsystem classes if they
need to." Opacity is an extra constraint you opt into, not part of the core intent.

## Idiomatic .NET facade API surface

A .NET facade is usually an interface plus an implementation registered in DI. The
subsystem classes are also services so they can be mocked and lifetime-managed.

```csharp
public interface IOrderFacade
{
    string PlaceOrder(string sku, int qty, string account, decimal price);
}

public sealed class OrderFacade(
    IInventoryService inventory,
    IPaymentService payment,
    IShippingService shipping) : IOrderFacade
{
    public string PlaceOrder(string sku, int qty, string account, decimal price) { /* sequence calls */ }
}
```

Registration (the composition root is where the facade is wired, not inside the facade):

```csharp
// Microsoft.Extensions.DependencyInjection.IServiceCollection
services.AddScoped<IInventoryService, InventoryService>();
services.AddScoped<IPaymentService, PaymentService>();
services.AddScoped<IShippingService, ShippingService>();
services.AddScoped<IOrderFacade, OrderFacade>();
```

## BCL facades and the subsystem they hide

| BCL facade                         | Subsystem it simplifies                                                       |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| `HttpClient.GetStringAsync(url)`   | `HttpMessageHandler` / `SocketsHttpHandler`, connection pool, DNS, TLS, headers |
| `WebApplication.CreateBuilder()`   | configuration, logging, DI container, Kestrel, middleware pipeline setup       |
| `File.ReadAllText(path)`           | `FileStream`, `StreamReader`, encoding detection, buffering, open/read/close   |
| `ILogger.LogInformation(...)`      | every registered logging provider (console, debug, EventSource, sinks)         |

Each exposes a tiny high-level call while the underlying subsystem types remain public for
advanced use — `HttpRequestMessage` + custom `HttpMessageHandler`, raw `FileStream`, etc.
These are textbook transparent facades.

## Consequences (benefits and liabilities)

| Benefits                                                            | Liabilities                                                              |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| Shields clients from subsystem complexity and wiring               | Risk of becoming a god-object if business logic creeps in                 |
| Promotes weak coupling between clients and subsystem internals      | Adds a layer that is pure overhead if it only forwards 1:1                 |
| Subsystem can be refactored without breaking clients (stable facade)| Can over-constrain if it hides capabilities clients legitimately need     |
| One obvious entry point for the common (80%) case                   | A single facade for a huge subsystem can itself grow too wide             |
| Easy to test in DI form: mock the injected subsystem services        | Opaque facades remove the escape hatch and can force awkward workarounds  |

## Relationship to other patterns

- **Adapter**: Adapter CONVERTS one existing interface into a different one a client expects;
  Facade SIMPLIFIES access to a whole subsystem with a new, higher-level interface. Adapter
  wraps one object to change its interface; Facade wraps many to reduce them to one.
- **Mediator**: both centralize. A Facade is one-directional — clients call into it and it
  delegates down to a subsystem that does not call back. A Mediator coordinates peer objects
  (colleagues) that send messages back to the mediator; communication is many-to-many through
  the hub. Use Mediator when colleagues must talk to each other; use Facade to simplify outward
  access.
- **Abstract Factory**: can be used together — a Facade may hand out subsystem objects, and an
  Abstract Factory can provide the subsystem objects the facade composes.
- **Singleton**: a Facade is often a single shared instance, but in modern .NET register it as a
  DI service (Scoped/Singleton) rather than hand-rolling a Singleton.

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
