# Facade: Anti-patterns (and the .NET-correct fix)

Each entry: the symptom, WRONG code, why it fails in C#/.NET, and the FIX.

## 1. The god-object facade (business-logic creep)

**Symptom:** the facade started as a thin orchestrator and now contains pricing tables, tax
math, validation rules, and retry loops. It is hundreds of lines and impossible to unit test
without standing up the whole world.

**WRONG**

```csharp
public sealed class OrderFacade(IInventoryService inventory, IShippingService shipping)
{
    public string PlaceOrder(string sku, int qty, string region, decimal unitPrice)
    {
        // Business logic that does NOT belong in a facade:
        decimal tax = region switch
        {
            "EU" => 0.20m, "US-CA" => 0.0725m, "US-NY" => 0.08875m, _ => 0m
        };
        decimal total = unitPrice * qty * (1 + tax);
        if (qty > 100 && unitPrice > 50) total *= 0.9m;      // volume discount rule
        if (total <= 0) throw new InvalidOperationException(); // validation rule
        // ...orchestration buried under all this logic...
        inventory.Reserve(sku, qty);
        return shipping.Schedule(sku, qty);
    }
}
```

**Why it fails in .NET:** a facade's job is to SIMPLIFY access to a subsystem, not to be the
subsystem. Tax/discount/validation are domain rules. Embedding them makes the facade a
god-object: every rule change edits the facade, it cannot be reused, and testing the
orchestration requires exercising all the rules.

**FIX** — move rules into subsystem services; the facade only sequences calls.

```csharp
public interface IPricingService { decimal ComputeTotal(string sku, int qty, string region, decimal unitPrice); }

public sealed class OrderFacade(
    IPricingService pricing,
    IPaymentService payment,
    IInventoryService inventory,
    IShippingService shipping)
{
    public string PlaceOrder(string sku, int qty, string region, decimal unitPrice)
    {
        decimal total = pricing.ComputeTotal(sku, qty, region, unitPrice); // rules live here
        if (!payment.Charge("acct", total)) return "PAYMENT_FAILED";
        inventory.Reserve(sku, qty);
        return shipping.Schedule(sku, qty);
    }
}
```

## 2. The pointless 1:1 pass-through facade

**Symptom:** the "facade" forwards a single method to a single subsystem class, adding a layer
that simplifies nothing.

**WRONG**

```csharp
public sealed class EmailFacade(ISmtpClient smtp)
{
    // Just forwards. No orchestration, no simplification.
    public void Send(string to, string subject, string body) => smtp.Send(to, subject, body);
}
```

**Why it fails in .NET:** Facade exists to reduce MANY subsystem interactions to one easy call.
Wrapping one class with the same shape is an empty indirection layer — more code, more DI
registration, zero benefit.

**FIX** — call the subsystem directly; introduce a facade only when more than one class must
be coordinated.

```csharp
// Inject and use ISmtpClient directly until a real subsystem (templating, retries,
// attachments, logging) emerges that genuinely needs orchestrating.
public sealed class WelcomeHandler(ISmtpClient smtp)
{
    public void Run(string to) => smtp.Send(to, "Welcome", "Hi!");
}
```

## 3. Over-sealing: forcing everything through an opaque facade

**Symptom:** every subsystem type is made `internal` so clients are forbidden from reaching
them, and now a legitimate advanced scenario the facade does not cover is impossible without
editing the facade.

**WRONG**

```csharp
// All subsystem classes hidden; only the facade can touch them.
internal sealed class Inventory { public void BulkReserve(string sku, int qty) { /* ... */ } }

public sealed class OrderFacade
{
    private readonly Inventory _inventory = new();
    public string PlaceOrder(string sku, int qty) { /* ...only the common path exposed... */ return "OK"; }
    // No way for a client to do a bulk pre-reservation — and BulkReserve is sealed away.
}
```

**Why it fails in .NET:** GoF is explicit that a facade "does not prevent applications from
using subsystem classes if they need to." A transparent facade keeps the escape hatch open.
Defaulting to opaque over-constrains clients and pushes one-off needs into facade bloat
(feeding anti-pattern #1).

**FIX** — keep subsystem types `public` (transparent facade); use the facade for the common
case and let advanced callers reach the subsystem directly. Reserve `internal` only for true
invariants that must never be bypassed.

```csharp
public sealed class Inventory { public void BulkReserve(string sku, int qty) { /* ... */ } }

public sealed class OrderFacade
{
    private readonly Inventory _inventory = new();
    public string PlaceOrder(string sku, int qty) { /* common path */ return "OK"; }
}

// Advanced client, no facade change needed:
var inventory = new Inventory();
inventory.BulkReserve("PEN-1", 1000);
```

## 4. Calling it a Facade when it is really an Adapter

**Symptom:** the type wraps ONE incompatible class to convert its interface into the one the
client expects, but it is named/justified as a "facade."

**WRONG**

```csharp
// Client wants ILogger; the wrapped library exposes a different shape.
public sealed class LoggingFacade(ThirdPartyLog lib) // mislabeled
{
    public void LogInformation(string message) => lib.Write("INFO", message); // 1:1 conversion
}
```

**Why it fails in .NET:** this is the Adapter pattern — CONVERT one interface to another — not
Facade, which SIMPLIFIES access to MANY classes. Mislabeling it hides the intent and invites
people to grow it the wrong way.

**FIX** — call it an Adapter and implement the target interface honestly. See
`dotnet-pattern-structural-adapter`.

```csharp
public sealed class ThirdPartyLogAdapter(ThirdPartyLog lib) : ISimpleLogger
{
    public void Log(string level, string message) => lib.Write(level, message);
}
```

## 5. Calling it a Facade when peers must talk back (it is a Mediator)

**Symptom:** the "facade" is invoked by the very objects it coordinates, and those objects
need to notify each other through it. Communication is two-way and many-to-many.

**WRONG**

```csharp
// Dialog "facade" that buttons/checkboxes call back into when they change.
public sealed class DialogFacade
{
    public Button Ok = null!;
    public CheckBox Terms = null!;
    public void Changed(object sender) { /* re-evaluate state of ALL controls, talk back */ }
}
```

**Why it fails in .NET:** colleagues calling back into the coordinator, which then drives the
other colleagues, is the Mediator pattern (two-way, many-to-many). A Facade is one-directional:
clients call in, the facade delegates down, the subsystem does not call back.

**FIX** — model it as a Mediator with a colleague abstraction. See
`dotnet-pattern-behavioral-mediator`.

```csharp
public interface IDialogMediator { void Notify(object sender, string ev); }

public sealed class SignupDialog : IDialogMediator
{
    public void Notify(object sender, string ev) { /* coordinate colleagues both ways */ }
}
```

## 6. Subsystem classes depending on the facade (dependency cycle)

**Symptom:** a subsystem class takes a reference to the facade, creating a cycle and breaking
the one-way Client -> Facade -> Subsystem flow.

**WRONG**

```csharp
public sealed class Shipping(OrderFacade facade) // subsystem depends UP on the facade
{
    public string Schedule(string sku, int qty)
    {
        facade.NotifySomething(); // cyclic call back into the facade
        return "TRACK-001";
    }
}
```

**Why it fails in .NET:** the facade must depend on the subsystem, never the reverse. A cycle
makes the subsystem un-reusable on its own and, with constructor injection, the DI container
throws on the circular dependency at resolve time.

**FIX** — keep dependencies one-way. If a subsystem must signal something, raise an event or
return a value the facade acts on; the subsystem stays ignorant of the facade.

```csharp
public sealed class Shipping
{
    public string Schedule(string sku, int qty) => "TRACK-001"; // no facade reference
}
// The facade decides what to do with the returned tracking number.
```

## Sources

- DotNetTutorials, Facade Design Pattern in C#:
  https://dotnettutorials.net/lesson/facade-design-pattern/
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, Logging in .NET (`ILogger`):
  https://learn.microsoft.com/dotnet/core/extensions/logging

Verified 2026-06-20.
