# Single Responsibility Principle — Anti-patterns

Each entry: the symptom, WRONG code, why it fails specifically in C#/.NET, and the FIX.

---

## 1. The god class (the canonical SRP violation)

**Symptom:** one class calculates, formats, persists, and notifies. Its description
needs "and". Every stakeholder edits the same file.

**WRONG**

```csharp
public sealed class Invoice
{
    public required string Customer { get; init; }
    public required IReadOnlyList<(string, decimal, int)> Lines { get; init; }

    public decimal Total() { /* accounting */ return 0m; }
    public string Format() => "...";               // design
    public void Save() => File.WriteAllText("x", "..."); // DBA
    public void Email() => SmtpSend();             // ops
    private static void SmtpSend() { }
}
```

**Why it fails in .NET:** the class pulls in `System.IO` and SMTP types, so you cannot
unit-test `Total()` without touching the filesystem. A change to the report layout
forces re-test of persistence and email. Four actors share one recompile unit.

**FIX:** split into `InvoiceCalculator`, `IInvoiceFormatter`, `IInvoiceRepository`,
`IInvoiceNotifier`, and a thin `InvoiceService` coordinator wired via DI (see SKILL.md
section 2).

---

## 2. EF Core / DbContext leaking into a controller or entity

**Symptom:** an ASP.NET Core controller action runs LINQ-to-EF queries, or a domain
entity holds a `DbContext`.

**WRONG**

```csharp
[ApiController]
[Route("orders")]
public sealed class OrdersController(AppDbContext db) : ControllerBase
{
    [HttpGet("{id:int}")]
    public IActionResult Get(int id)
    {
        // HTTP responsibility AND data-access responsibility in one method
        var order = db.Orders
            .Where(o => o.Id == id && o.Status == "Open")
            .Select(o => new { o.Id, o.Total })
            .FirstOrDefault();
        return order is null ? NotFound() : Ok(order);
    }
}
```

**Why it fails in .NET:** the controller now changes for two reasons — HTTP contract
changes (routing, status codes) and query changes (filters, projections, schema). You
cannot test the query shape without an HTTP pipeline, and the query cannot be reused by
a background worker.

**FIX:** extract persistence behind a repository; the controller only does HTTP.

```csharp
public interface IOrderRepository { OrderDto? GetOpen(int id); }

public sealed class EfOrderRepository(AppDbContext db) : IOrderRepository
{
    public OrderDto? GetOpen(int id) =>
        db.Orders.Where(o => o.Id == id && o.Status == "Open")
                 .Select(o => new OrderDto(o.Id, o.Total))
                 .FirstOrDefault();
}

[ApiController]
[Route("orders")]
public sealed class OrdersController(IOrderRepository orders) : ControllerBase
{
    [HttpGet("{id:int}")]
    public IActionResult Get(int id) =>
        orders.GetOpen(id) is { } dto ? Ok(dto) : NotFound();
}

public sealed record OrderDto(int Id, decimal Total);
```

---

## 3. Measuring SRP by line count instead of reason-to-change

**Symptom:** a developer splits a cohesive 150-line class "because it's long", or
refuses to split a 30-line class that answers to two actors "because it's short".

**WRONG (reasoning, not code):** "This class is over 100 lines, so it violates SRP."

**Why it fails in .NET:** SRP is about **actors / reasons to change**, not size. A
long, single-purpose parser is fine; a short class that both validates input and writes
to a database violates SRP regardless of brevity.

**FIX:** ask "how many distinct stakeholders would request a change here?" Split only
when the answer is more than one. Size is irrelevant.

---

## 4. Anemic shrapnel (over-splitting)

**Symptom:** dozens of one-method classes (`SubtotalAdder`, `TaxApplier`,
`LineMultiplier`) that always change together for the same reason.

**WRONG**

```csharp
public sealed class LineMultiplier { public decimal Apply(OrderLine l) => l.Price * l.Qty; }
public sealed class Accumulator    { public decimal Add(decimal a, decimal b) => a + b; }
public sealed class TaxApplier     { public decimal Apply(decimal x) => x * 1.20m; }
```

**Why it fails in .NET:** these have zero independent reason to change — they are one
algorithm shredded into ceremony. Callers must orchestrate three objects to compute one
number, defeating cohesion. This is SRP misread as "one method per class".

**FIX:** merge cohesive steps into a single class whose one responsibility is the whole
calculation.

```csharp
public sealed class OrderTotaller
{
    private const decimal TaxRate = 0.20m;
    public decimal Total(IReadOnlyList<OrderLine> lines)
    {
        decimal subtotal = 0m;
        foreach (var line in lines) subtotal += line.Price * line.Qty;
        return subtotal * (1m + TaxRate);
    }
}
```

---

## 5. Cross-cutting concerns hard-coded inside the business method

**Symptom:** logging, caching, retry, and timing are written inline in the method that
does the real work.

**WRONG**

```csharp
public sealed class PriceService
{
    public decimal GetPrice(string sku)
    {
        Console.WriteLine($"LOG: GetPrice {sku}");      // logging responsibility
        var cached = MemoryCacheLookup(sku);            // caching responsibility
        if (cached is not null) return cached.Value;
        var price = Compute(sku);                        // the actual job
        MemoryCacheStore(sku, price);
        return price;
    }
    private decimal Compute(string sku) => 9.99m;
    private decimal? MemoryCacheLookup(string sku) => null;
    private void MemoryCacheStore(string sku, decimal p) { }
}
```

**Why it fails in .NET:** the method now changes when logging format, cache policy, or
the pricing rule changes — three reasons. You cannot test pricing without exercising
cache and log code.

**FIX:** keep the core class pure and inject `ILogger<T>`; move caching to a decorator
or `IMemoryCache` collaborator. The business method has one job again.

```csharp
public interface IPriceService { decimal GetPrice(string sku); }

public sealed class PriceService(ILogger<PriceService> logger) : IPriceService
{
    public decimal GetPrice(string sku)
    {
        logger.LogInformation("GetPrice {Sku}", sku);
        return 9.99m; // the single responsibility: compute the price
    }
}

// Caching is a separate responsibility: a decorator wrapping IPriceService.
public sealed class CachingPriceService(IPriceService inner, IMemoryCache cache) : IPriceService
{
    public decimal GetPrice(string sku) =>
        cache.GetOrCreate(sku, _ => inner.GetPrice(sku));
}
```

---

## 6. A class that both decides a policy and performs the I/O

**Symptom:** one method decides *whether* to send (policy) and *how* to send (I/O).

**WRONG**

```csharp
public sealed class AlertManager
{
    public void Maybe(decimal temperature)
    {
        if (temperature > 100m)                  // policy: should we alert?
            new SmtpClient("mail.example.com")   // I/O: how do we alert?
                .Send("ops@example.com", "Overheat!");
    }
}
```

**Why it fails in .NET:** the alert threshold (a business rule) and the SMTP channel
(an infrastructure detail) change for different reasons and from different actors. The
policy cannot be tested without a mail server.

**FIX:** separate the decision from the delivery.

```csharp
public sealed class OverheatPolicy
{
    public bool ShouldAlert(decimal temperature) => temperature > 100m;
}

public interface IAlertChannel { void Send(string message); }
public sealed class EmailAlertChannel : IAlertChannel
{
    public void Send(string message) => Console.WriteLine($"SMTP -> {message}");
}

public sealed class AlertService(OverheatPolicy policy, IAlertChannel channel)
{
    public void Evaluate(decimal temperature)
    {
        if (policy.ShouldAlert(temperature))
            channel.Send("Overheat!");
    }
}
```

---

## 7. Utility / Manager / Helper dumping ground

**Symptom:** a `Utils`, `Helper`, or `Manager` static class accretes unrelated methods
because there is "nowhere else to put them".

**WRONG**

```csharp
public static class Utils
{
    public static string Slugify(string s) => s.ToLowerInvariant().Replace(' ', '-');
    public static decimal CalcTax(decimal x) => x * 1.20m;
    public static void LogToFile(string m) => File.AppendAllText("log.txt", m);
}
```

**Why it fails in .NET:** the class answers to everyone and no one — string formatting,
tax rules, and logging change independently, yet share a file and a recompile. It is a
god class wearing a static hat, and the static `LogToFile` is untestable.

**FIX:** give each method a home with its real owner: string formatting on a presenter,
tax on the calculator, logging via injected `ILogger<T>`. Delete `Utils`.

## Sources

- DotNetTutorials — Single Responsibility Principle in C#:
  https://dotnettutorials.net/lesson/single-responsibility-principle/
- DotNetTutorials — SOLID Design Principles in C#:
  https://dotnettutorials.net/lesson/solid-design-principles/
- Microsoft Learn — Architectural principles (separation of concerns):
  https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/architectural-principles
- Microsoft Learn — Logging in .NET (`ILogger<T>`):
  https://learn.microsoft.com/dotnet/core/extensions/logging

Verified 2026-06-20.
