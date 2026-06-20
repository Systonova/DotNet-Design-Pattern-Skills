---
name: dotnet-pattern-behavioral-chain-of-responsibility
description: >
  Use when more than one object could handle a request and you want to decouple
  the sender from the receiver, e.g. "I have a stack of if/else or switch branches
  deciding who processes this request" or "I want to run a request through a sequence
  of steps where any step may handle it or pass it on" or "I need a pluggable pipeline
  of approval/validation/processing stages".
  Prevents hard-wiring the sender to one fixed handler, and prevents confusing this
  with Decorator (always forwards, augments) or Command (encapsulates a request as an
  object) or Mediator (centralizes who-talks-to-whom).
  Covers the Chain of Responsibility pattern (Handler/ConcreteHandler/Client), the
  linked list of handlers each deciding to handle and/or pass on, stop-at-first vs
  pass-through-all variations, and idiomatic .NET via the ASP.NET Core middleware
  pipeline (RequestDelegate/next), HttpClient DelegatingHandler chains, and a list of
  delegates. Targets C# 13 / .NET 10.
  Keywords: chain of responsibility, CoR, handler chain, pass the request along,
  middleware pipeline, RequestDelegate, next delegate, DelegatingHandler, HttpClient
  handler chain, approval chain, validation pipeline, processing pipeline, successor,
  SetNext, pass it on, decouple sender from receiver, who handles this request,
  how do I run a request through a sequence of handlers, replace a big if/else ladder.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Chain of Responsibility Design Pattern

Avoid coupling the sender of a request to its receiver by giving more than one object a
chance to handle the request. Chain the receiving objects and pass the request along the
chain until an object handles it.

## Quick Reference

| GoF role        | C# construct                                                              |
| --------------- | ------------------------------------------------------------------------- |
| Handler         | `abstract class Handler` with `SetNext(Handler)` + `Handle(request)`      |
| ConcreteHandler | `sealed class AuthHandler : Handler` — handles or calls `base.Handle`     |
| Client          | Builds the chain (`a.SetNext(b).SetNext(c)`) and sends to the first link  |
| Successor link  | `protected Handler? Next` — the reference to the next handler             |
| Idiomatic .NET  | `Func<TContext, Func<Task>, Task>` middleware over a `RequestDelegate`    |

| Use when                                                          | Avoid when                                              |
| ----------------------------------------------------------------- | ------------------------------------------------------- |
| Several objects may handle a request; the handler isn't known up front | Exactly one object always handles it — call it directly |
| You want to add/remove/reorder handlers without touching the sender | The order is fixed and never changes                    |
| A request should flow through ordered stages (auth, validate, log) | A simple `switch` expression over a closed set is clearer |
| You want each handler to decide independently to handle or pass on | You need a guaranteed receiver (CoR may leave it unhandled) |

## Decision Tree

```
Should I use Chain of Responsibility here?
|
+-- Could more than one object handle this request, decided at runtime?
|     NO  -> one fixed receiver -> just call it. A switch expression may be enough.
|     YES -> continue
|
+-- Do I want the sender decoupled from which handler actually responds?
|     NO  -> sender can pick the handler -> Strategy or a direct call.
|     YES -> continue
|
+-- Should handlers be added / removed / reordered independently?
      NO  -> a closed switch over known cases is simpler and faster.
      YES -> use Chain of Responsibility: link handlers; pass the request along.
```

```
Chain of Responsibility vs Decorator vs Command vs Mediator?
|
+-- Does each wrapper ALWAYS forward and augment (never stop the call)?
|     YES -> Decorator (transparency is the contract).
|
+-- May a link HANDLE and stop, or pass the request on (short-circuit allowed)?
|     YES -> Chain of Responsibility.
|
+-- Is the REQUEST itself reified as an object you queue/undo/log?
|     YES -> Command.
|
+-- Do many peers talk through one hub that routes between them?
      YES -> Mediator.
```

## Structure

- **Handler** -> an `abstract class` (or interface) declaring `Handle(request)` and holding a
  `Next` successor with `SetNext`. The base `Handle` forwards to `Next` so concrete handlers
  only write the cases they care about.
- **ConcreteHandler** -> a `sealed class` that either services the request and stops, or calls
  `base.Handle(request)` to pass it to the successor. Each decides independently.
- **Client** -> wires the handlers into a chain in the desired order and submits the request to
  the first link, oblivious to which link ultimately handles it.
- **Successor (the linked list)** -> each handler references the next; the chain is just a
  singly linked list of handlers traversed front-to-back.

## Patterns

### 1. Classic GoF Chain of Responsibility (abstract Handler base)

The classic form uses an abstract `Handler` that stores the successor and provides a default
`Handle` that forwards. Each `ConcreteHandler` checks if it can handle; if not, it passes on.

```csharp
public abstract class Approver
{
    private Approver? _next;

    // Returns the successor so callers can chain fluently: a.SetNext(b).SetNext(c).
    public Approver SetNext(Approver next)
    {
        _next = next;
        return next;
    }

    // Default: forward to the successor (or leave unhandled at the end of the chain).
    public virtual void Handle(decimal amount)
        => _next?.Handle(amount);
}

public sealed class TeamLead : Approver
{
    public override void Handle(decimal amount)
    {
        if (amount <= 1_000m)
            Console.WriteLine($"TeamLead approved {amount:C}");
        else
            base.Handle(amount);            // pass it on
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
        => Console.WriteLine($"Director approved {amount:C}");   // end of chain handles all
}
```

```csharp
// Client builds the chain and submits to the FIRST link only.
var lead = new TeamLead();
lead.SetNext(new Manager()).SetNext(new Director());

lead.Handle(500m);     // TeamLead approved $500.00
lead.Handle(5_000m);   // Manager approved $5,000.00
lead.Handle(50_000m);  // Director approved $50,000.00
```

### 2. Stop-at-first-handler vs pass-through-all

The classic chain *stops* at the first handler that services the request (return after
handling). A pass-through chain lets every handler act and always continues — useful for
pipelines (logging, metrics, validation accumulation) where multiple stages contribute.

```csharp
// Stop-at-first: each handler returns true once handled; the loop short-circuits.
public abstract class Validator
{
    private Validator? _next;
    public Validator SetNext(Validator next) { _next = next; return next; }

    public bool Handle(string input)
        => CanHandle(input) || (_next?.Handle(input) ?? false);

    protected abstract bool CanHandle(string input); // true = handled, stop here
}

// Pass-through-all: no short-circuit; every link runs, then forwards unconditionally.
public abstract class PipelineStage
{
    private PipelineStage? _next;
    public PipelineStage SetNext(PipelineStage next) { _next = next; return next; }

    public virtual void Handle(Order order)
    {
        Process(order);          // every stage always contributes
        _next?.Handle(order);    // and always passes on
    }

    protected abstract void Process(Order order);
}

public sealed record Order(string Id, decimal Total);
```

ALWAYS decide up front whether the chain is "first wins" (authorization, routing) or
"all run" (a pipeline). Mixing the two silently is a common bug.

### 3. Idiomatic .NET: a chain built from a list of delegates

Instead of a class per handler, model each handler as a delegate that receives the request and
a `next` continuation. This is exactly how ASP.NET Core middleware works, distilled.

```csharp
// A handler gets the context and a 'next' it may choose to call (or not).
public delegate void Middleware(MessageContext ctx, Action next);

public sealed class MessageContext
{
    public required string Body { get; set; }
    public bool Handled { get; set; }
}

public static class Pipeline
{
    // Fold the list of middlewares into a single Action, building from the tail inward.
    public static Action<MessageContext> Build(IReadOnlyList<Middleware> steps)
    {
        Action<MessageContext> next = _ => { };          // terminal: do nothing
        for (int i = steps.Count - 1; i >= 0; i--)
        {
            var step = steps[i];
            var localNext = next;                        // capture per-iteration
            next = ctx => step(ctx, () => localNext(ctx));
        }
        return next;
    }
}
```

```csharp
var pipeline = Pipeline.Build(new Middleware[]
{
    (ctx, next) => { Console.WriteLine($"log: {ctx.Body}"); next(); },   // pass-through
    (ctx, next) =>
    {
        if (ctx.Body.Contains("stop")) { ctx.Handled = true; return; }   // short-circuit
        next();
    },
    (ctx, next) => { Console.WriteLine("final handler"); ctx.Handled = true; }
});

pipeline(new MessageContext { Body = "hello" });
// log: hello
// final handler
pipeline(new MessageContext { Body = "stop now" });
// log: stop now      (second middleware short-circuits; final handler never runs)
```

PREFER the delegate-list form for in-process pipelines: it is what the framework uses, needs
no class hierarchy, and makes the `next` short-circuit explicit.

### 4. Idiomatic .NET: ASP.NET Core middleware IS this pattern

Each middleware receives a `RequestDelegate next` and decides whether to call it. Calling
`await next(context)` passes the request along; returning early short-circuits the chain.

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;

var app = WebApplication.Create();

app.Use(async (context, next) =>
{
    if (!context.Request.Headers.ContainsKey("X-Api-Key"))
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        return;                          // short-circuit: do NOT call next
    }
    await next(context);                 // pass the request along the chain
});

app.Run(async context => await context.Response.WriteAsync("Handled"));
app.Run();
```

`app.Use(...)` adds a link; `await next(context)` is "pass on"; an early `return` is "handle
and stop." The terminal `app.Run(...)` is the last handler that never calls a successor.

### 5. Idiomatic .NET: HttpClient DelegatingHandler chain

`DelegatingHandler` builds an outbound Chain of Responsibility for HTTP. Each handler may
inspect/modify the request, call `base.SendAsync` (pass on), or short-circuit with its own
response.

```csharp
using System.Net;
using System.Net.Http;

public sealed class AuthHandler : DelegatingHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken ct)
    {
        request.Headers.Add("Authorization", "Bearer token123");
        return await base.SendAsync(request, ct);            // pass on to InnerHandler
    }
}

public sealed class ShortCircuitHandler : DelegatingHandler
{
    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken ct)
    {
        if (request.RequestUri?.Host == "blocked.example")
            return Task.FromResult(new HttpResponseMessage(HttpStatusCode.Forbidden));
        return base.SendAsync(request, ct);
    }
}
```

The terminal `HttpClientHandler` (or `SocketsHttpHandler`) is the last link that actually
performs the network call instead of forwarding.

## .NET in the wild

- **ASP.NET Core middleware pipeline**: the canonical CoR in .NET. `app.Use(async (ctx, next) => ...)`
  links handlers over a `RequestDelegate`; each calls `await next(ctx)` to pass on or returns
  early to short-circuit. `UseAuthentication`, `UseAuthorization`, `UseRouting`, etc. are links.
- **`HttpMessageHandler` / `DelegatingHandler` pipeline**: outbound HTTP requests flow through a
  chain of `DelegatingHandler`s (auth, retry, logging) ending in the terminal handler that sends.
- **MVC/minimal-API filters**: exception filters, action filters, and the endpoint filter
  pipeline (`AddEndpointFilter`) form ordered chains where any link may short-circuit.
- **Validation pipelines** (e.g. FluentValidation rule sets, MediatR behaviors): a request runs
  through ordered behaviors/validators, each able to handle, accumulate, or stop.

## Anti-patterns (summary)

- NEVER build a chain whose end can leave the request unhandled when the contract requires a
  receiver — add a guaranteed default/terminal handler.
- NEVER forget to call the successor (`base.Handle` / `await next`) in a pass-through stage —
  the chain silently dies and later handlers never run.
- NEVER use CoR when exactly one handler always applies — a direct call or `switch` expression
  is clearer and faster.
- NEVER hide the order dependency: the chain order is part of the behavior; make wiring explicit.
- NEVER mutate shared handler state per-request on a singleton/pooled handler — it bleeds across
  requests; keep per-request data in the context object.
- NEVER turn a Decorator (must always forward) into a CoR by letting it silently drop calls, or
  vice versa — the short-circuit contract differs.
- NEVER make handlers depend on each other's internals; each must decide using only the request.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-structural-decorator` — same wrapper/chain shape, but a Decorator ALWAYS
  forwards and augments; a CoR link may handle and stop. ASP.NET Core middleware blends both.
- `dotnet-pattern-behavioral-command` — reifies the request as an object; often the thing passed
  along a chain.
- `dotnet-pattern-behavioral-mediator` — centralizes routing between peers through one hub, where
  CoR passes a request linearly through independent handlers.
- `dotnet-pattern-core-overview` — the catalog and how the behavioral patterns relate.

## Sources

- DotNetTutorials, Chain of Responsibility Design Pattern in C#:
  https://dotnettutorials.net/lesson/chain-of-responsibility-design-pattern/
- Microsoft Learn, ASP.NET Core Middleware:
  https://learn.microsoft.com/aspnet/core/fundamentals/middleware/
- Microsoft Learn, `System.Net.Http.DelegatingHandler`:
  https://learn.microsoft.com/dotnet/api/system.net.http.delegatinghandler
- Microsoft Learn, HTTP message handlers in ASP.NET Core / HttpClient:
  https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory

Verified 2026-06-20.
