# Chain of Responsibility: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role            | Responsibility                                                                                       |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| Handler         | Declares the interface for handling requests and (optionally) implements the successor link. Decides whether to handle, pass on, or both. In C#: an `abstract class` (carries `Next` + default forward) or an `interface`. |
| ConcreteHandler | Handles requests it is responsible for; otherwise forwards to its successor. Each link decides independently using only the request. A `sealed class`. |
| Client          | Composes the chain (sets each handler's successor) and submits the request to the first link, unaware of which link ultimately responds. |
| Successor       | The `Handler? Next` reference forming the singly linked list traversed front-to-back. |

The Handler base exists so each ConcreteHandler writes only its own cases and inherits the
default "pass it on" behavior. The Client never knows the chain's depth or which link handled
the request — the sender is decoupled from the receiver.

## Text UML / ASCII class diagram

```
              +-----------------------------+
              |     Handler (abstract)      |
              +-----------------------------+
              | - next : Handler?           |
              | + SetNext(Handler) : Handler|
              | + Handle(request) ----------+--> next?.Handle(request)  (default forward)
              +--------------+--------------+
                             ^ extends
            +----------------+-----------------+
            |                                  |
 +----------+-----------+          +-----------+-----------+
 |  ConcreteHandlerA    |          |   ConcreteHandlerB    |
 +----------------------+          +-----------------------+
 | + Handle(request) {  |          | + Handle(request) {   |
 |   if (canHandle)     |          |   if (canHandle)      |
 |       service();     |  handle  |       service();      |
 |   else               |          |   else                |
 |       base.Handle(); |  pass on |       base.Handle();  |
 | }                    |          | }                     |
 +----------------------+          +-----------------------+

  Client ---> first link.Handle(request)   (chain: A.SetNext(B).SetNext(C))
```

## The handler chain (runtime object graph)

```
 client ---> Handle(request)
      |
      v
 +--------------+   next   +--------------+   next   +--------------+
 | HandlerA     | -------> | HandlerB     | -------> | HandlerC     |
 | (first link) |          |              |          | (terminal)   |
 +--------------+          +--------------+          +--------------+

 The request enters the first link. Each link either HANDLES (and, in a stop-at-first
 chain, returns) or PASSES ON to next. In a pass-through chain every link runs in order.
 At the terminal link, next is null: either it handles, or the request is left unhandled.
```

## Variations

| Variation             | Behavior                                                                          |
| --------------------- | --------------------------------------------------------------------------------- |
| Stop-at-first-handler | The first link that can service the request handles it and returns; later links never run. Used for authorization, routing, dispatch. |
| Pass-through-all      | Every link runs and always forwards; multiple links contribute. Used for pipelines (logging, metrics, validation accumulation). |
| Guaranteed receiver   | A terminal/default handler always services the request so it is never left unhandled. |
| Optional receiver     | The chain may end with the request unhandled (caller must cope with that outcome). |

## API surface and framework hooks

| Hook / type                  | Signature / form                                                          | Role it plays |
| ---------------------------- | ------------------------------------------------------------------------- | ------------- |
| Handler base                 | `abstract class Handler { Handler SetNext(Handler n); void Handle(TReq r); }` | Handler       |
| Default forward              | `public virtual void Handle(TReq r) => _next?.Handle(r);`                  | pass-on       |
| Concrete handler             | `sealed class AuthHandler : Handler { override Handle(...) }`              | ConcreteHandler |
| Delegate handler             | `delegate Task Middleware(TCtx ctx, Func<Task> next);`                     | idiomatic link |
| ASP.NET Core `Use`           | `app.Use(async (HttpContext ctx, RequestDelegate next) => { await next(ctx); });` | framework chain |
| `RequestDelegate`            | `public delegate Task RequestDelegate(HttpContext context);`              | the "next" link |
| `DelegatingHandler`          | `protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage, CancellationToken)` | HTTP chain link |
| `HttpMessageHandler.InnerHandler` | `public HttpMessageHandler? InnerHandler { get; set; }`              | successor link |
| Endpoint filter              | `builder.AddEndpointFilter(async (ctx, next) => await next(ctx));`         | minimal-API chain |

### ASP.NET Core middleware as a Chain of Responsibility

`RequestDelegate` is the "handle/pass-on" function. Each middleware is a factory that wraps the
next `RequestDelegate`; calling it forwards the request, not calling it short-circuits.

```csharp
namespace Microsoft.AspNetCore.Http
{
    // The request handler / "next" continuation.
    public delegate Task RequestDelegate(HttpContext context);
}

namespace Microsoft.AspNetCore.Builder
{
    public static class UseExtensions
    {
        // Adds an inline middleware link to the chain.
        public static IApplicationBuilder Use(
            this IApplicationBuilder app,
            Func<HttpContext, RequestDelegate, Task> middleware);
    }
}
```

### DelegatingHandler as an outbound HTTP chain

`DelegatingHandler` holds an `InnerHandler` successor. `base.SendAsync` forwards to it; the
terminal `HttpClientHandler`/`SocketsHttpHandler` performs the actual send.

```csharp
namespace System.Net.Http
{
    public abstract class DelegatingHandler : HttpMessageHandler
    {
        public HttpMessageHandler? InnerHandler { get; set; }   // successor

        protected override Task<HttpResponseMessage> SendAsync(
            HttpRequestMessage request, CancellationToken cancellationToken);
        // base.SendAsync forwards to InnerHandler.SendAsync(request, ct)
    }
}
```

## Consequences (benefits and liabilities)

| Benefits                                                              | Liabilities                                                              |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Decouples sender from receiver — sender knows only the first link     | A request can fall off the end unhandled if there is no terminal handler |
| Add / remove / reorder handlers without touching the sender           | Harder to observe the full flow; no single place lists all handlers     |
| Each handler has a single responsibility and decides independently    | Forgetting to forward silently breaks the rest of the chain             |
| Supports both first-wins and run-all pipelines                        | Long chains add call-stack depth and can hurt traceability              |
| Order is explicit at composition time and easy to vary by config      | Wrong order changes behavior subtly (e.g. auth after logging leaks data) |

## Relationship to other patterns

- **Decorator**: identical wrapper/chain shape, but a Decorator ALWAYS forwards and augments
  (transparency is its contract); a CoR link MAY handle and stop. ASP.NET Core middleware blends
  both — it decorates the request while allowing short-circuit.
- **Command**: a Command reifies the request as an object; that object is frequently what travels
  along a Chain of Responsibility.
- **Mediator**: centralizes who-talks-to-whom through one hub that routes between colleagues; CoR
  passes a request linearly through a list of independent handlers with no central router.
- **Composite**: a chain is a degenerate (linear) tree; both recurse over linked Handlers.
- **Strategy**: picks one algorithm to run; CoR offers several handlers and lets the request find
  the one that responds.

## Sources

- DotNetTutorials, Chain of Responsibility Design Pattern in C#:
  https://dotnettutorials.net/lesson/chain-of-responsibility-design-pattern/
- Microsoft Learn, ASP.NET Core Middleware:
  https://learn.microsoft.com/aspnet/core/fundamentals/middleware/
- Microsoft Learn, Write custom ASP.NET Core middleware:
  https://learn.microsoft.com/aspnet/core/fundamentals/middleware/write
- Microsoft Learn, `System.Net.Http.DelegatingHandler`:
  https://learn.microsoft.com/dotnet/api/system.net.http.delegatinghandler
- Microsoft Learn, `Microsoft.AspNetCore.Http.RequestDelegate`:
  https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.http.requestdelegate

Verified 2026-06-20.
