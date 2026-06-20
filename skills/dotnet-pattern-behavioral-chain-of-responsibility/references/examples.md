# Chain of Responsibility: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.
Example 4 targets the ASP.NET Core hosting model (`Microsoft.NET.Sdk.Web`).

## Example 1: Classic GoF chain — expense approval (stop-at-first-handler)

Demonstrates Handler/ConcreteHandler/Client, the linked list via `SetNext`, and the
stop-at-first variation: the first approver authorized for the amount handles it and stops.

```csharp
namespace ChainDemo.Classic;

// Handler: declares Handle and owns the successor link.
public abstract class Approver
{
    private Approver? _next;

    public Approver SetNext(Approver next)
    {
        _next = next;
        return next;                         // enable fluent chaining
    }

    // Default behavior: pass the request along (or leave it unhandled at the tail).
    public virtual void Handle(decimal amount)
    {
        if (_next is not null)
            _next.Handle(amount);
        else
            Console.WriteLine($"No approver could handle {amount:C}");
    }
}

// ConcreteHandlers: each handles its band, otherwise passes on.
public sealed class TeamLead : Approver
{
    public override void Handle(decimal amount)
    {
        if (amount <= 1_000m)
            Console.WriteLine($"TeamLead approved {amount:C}");
        else
            base.Handle(amount);
    }
}

public sealed class Manager : Approver
{
    public override void Handle(decimal amount)
    {
        if (amount <= 10_000m)
            Console.WriteLine($"Manager approved {amount:C}");
        else
            base.Handle(amount);
    }
}

public sealed class Director : Approver
{
    public override void Handle(decimal amount)
    {
        if (amount <= 100_000m)
            Console.WriteLine($"Director approved {amount:C}");
        else
            base.Handle(amount);             // falls off the chain -> default message
    }
}

public static class Program
{
    public static void Main()
    {
        // Client builds the chain and submits to the FIRST link only.
        var lead = new TeamLead();
        lead.SetNext(new Manager()).SetNext(new Director());

        foreach (var amount in new[] { 500m, 5_000m, 50_000m, 500_000m })
            lead.Handle(amount);
    }
}

// Expected output:
// TeamLead approved $500.00
// Manager approved $5,000.00
// Director approved $50,000.00
// No approver could handle $500,000.00
```

## Example 2: Pass-through-all pipeline — order processing

Demonstrates the pass-through variation: every stage runs and always forwards, mutating a
shared request context. The chain is an ordered processing pipeline, not a dispatcher.

```csharp
namespace ChainDemo.Pipeline;

public sealed class OrderContext
{
    public required string Id { get; init; }
    public required decimal Subtotal { get; init; }
    public decimal Tax { get; set; }
    public decimal ShippingFee { get; set; }
    public decimal Total => Subtotal + Tax + ShippingFee;
    public List<string> Log { get; } = [];
}

// Handler base: always processes, then always passes on.
public abstract class OrderStage
{
    private OrderStage? _next;

    public OrderStage SetNext(OrderStage next)
    {
        _next = next;
        return next;
    }

    public void Handle(OrderContext ctx)
    {
        Process(ctx);
        _next?.Handle(ctx);                  // pass-through: always forward
    }

    protected abstract void Process(OrderContext ctx);
}

public sealed class TaxStage : OrderStage
{
    protected override void Process(OrderContext ctx)
    {
        ctx.Tax = Math.Round(ctx.Subtotal * 0.10m, 2);
        ctx.Log.Add($"tax = {ctx.Tax:C}");
    }
}

public sealed class ShippingStage : OrderStage
{
    protected override void Process(OrderContext ctx)
    {
        ctx.ShippingFee = ctx.Subtotal >= 50m ? 0m : 5.99m;
        ctx.Log.Add($"shipping = {ctx.ShippingFee:C}");
    }
}

public sealed class AuditStage : OrderStage
{
    protected override void Process(OrderContext ctx)
        => ctx.Log.Add($"order {ctx.Id} total = {ctx.Total:C}");
}

public static class Program
{
    public static void Main()
    {
        var tax = new TaxStage();
        tax.SetNext(new ShippingStage()).SetNext(new AuditStage());

        var ctx = new OrderContext { Id = "A-100", Subtotal = 40m };
        tax.Handle(ctx);

        foreach (var line in ctx.Log)
            Console.WriteLine(line);
    }
}

// Expected output:
// tax = $4.00
// shipping = $5.99
// order A-100 total = $49.99
```

## Example 3: Idiomatic .NET — chain from a list of delegates (short-circuit)

Demonstrates the framework-style form: each handler is a `Func<context, next, Task>`. The
list is folded into one delegate; any handler may call `next` (pass on) or return (stop).
This mirrors how ASP.NET Core composes middleware, but in plain async code.

```csharp
namespace ChainDemo.Delegates;

public sealed class RequestContext
{
    public required string Path { get; init; }
    public int StatusCode { get; set; } = 200;
    public string Body { get; set; } = "";
}

// A middleware receives the context and a 'next' continuation it may choose to await.
public delegate Task Middleware(RequestContext ctx, Func<Task> next);

public static class Pipeline
{
    // Fold the list from tail to head, capturing each step's 'next'.
    public static Func<RequestContext, Task> Build(IReadOnlyList<Middleware> steps)
    {
        Func<RequestContext, Task> next = static _ => Task.CompletedTask;   // terminal
        for (int i = steps.Count - 1; i >= 0; i--)
        {
            var step = steps[i];
            var localNext = next;
            next = ctx => step(ctx, () => localNext(ctx));
        }
        return next;
    }
}

public static class Program
{
    public static async Task Main()
    {
        var app = Pipeline.Build(new Middleware[]
        {
            // 1. logging (pass-through)
            async (ctx, next) =>
            {
                Console.WriteLine($"--> {ctx.Path}");
                await next();
                Console.WriteLine($"<-- {ctx.StatusCode}");
            },
            // 2. auth gate (may short-circuit)
            async (ctx, next) =>
            {
                if (ctx.Path.StartsWith("/admin"))
                {
                    ctx.StatusCode = 401;
                    ctx.Body = "Unauthorized";
                    return;                              // stop: do NOT call next
                }
                await next();
            },
            // 3. terminal handler
            (ctx, next) =>
            {
                ctx.Body = $"Served {ctx.Path}";
                return Task.CompletedTask;
            }
        });

        await app(new RequestContext { Path = "/home" });
        await app(new RequestContext { Path = "/admin/users" });
    }
}

// Expected output:
// --> /home
// <-- 200
// --> /admin/users
// <-- 401
```

## Example 4: Idiomatic .NET — ASP.NET Core middleware chain

Demonstrates that the middleware pipeline IS Chain of Responsibility. Requires the web SDK
(`<Project Sdk="Microsoft.NET.Sdk.Web">`). Each `Use` adds a link; `await next(context)`
passes on; an early return short-circuits.

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;

var app = WebApplication.Create(args);

// Link 1: logging (pass-through).
app.Use(async (context, next) =>
{
    Console.WriteLine($"--> {context.Request.Path}");
    await next(context);
    Console.WriteLine($"<-- {context.Response.StatusCode}");
});

// Link 2: API-key gate (may short-circuit the chain).
app.Use(async (context, next) =>
{
    if (!context.Request.Headers.ContainsKey("X-Api-Key"))
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        await context.Response.WriteAsync("Missing API key");
        return;                                  // handle and stop: next is never called
    }
    await next(context);                         // pass the request along
});

// Terminal handler: the last link, never calls a successor.
app.Run(async context => await context.Response.WriteAsync("Handled"));

app.Run();

// Behavior:
// GET /  with header X-Api-Key  -> console: "--> /" then "<-- 200"; body "Handled"
// GET /  without the header     -> console: "--> /" then "<-- 401"; body "Missing API key"
//                                  (terminal handler never runs because link 2 short-circuited)
```

## Sources

- DotNetTutorials, Chain of Responsibility Design Pattern in C#:
  https://dotnettutorials.net/lesson/chain-of-responsibility-design-pattern/
- Microsoft Learn, ASP.NET Core Middleware:
  https://learn.microsoft.com/aspnet/core/fundamentals/middleware/
- Microsoft Learn, Write custom ASP.NET Core middleware:
  https://learn.microsoft.com/aspnet/core/fundamentals/middleware/write
- Microsoft Learn, `System.Net.Http.DelegatingHandler`:
  https://learn.microsoft.com/dotnet/api/system.net.http.delegatinghandler

Verified 2026-06-20.
