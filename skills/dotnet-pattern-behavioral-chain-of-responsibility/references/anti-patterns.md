# Chain of Responsibility: Anti-patterns

Each entry: the symptom, the WRONG code, why it fails in C#/.NET, and the FIX.

## 1. The request falls off the end unhandled

**Symptom**: a request flows past the last handler and nothing happens; callers see no result,
no error — a silent no-op that is hard to diagnose.

WRONG:

```csharp
public abstract class Approver
{
    private Approver? _next;
    public Approver SetNext(Approver next) { _next = next; return next; }
    public virtual void Handle(decimal amount) => _next?.Handle(amount);  // tail just stops
}

// If no link approves, Handle returns silently and the caller assumes success.
```

**Why it fails**: the chain offers no guaranteed receiver. The classic GoF intent allows an
unhandled outcome, but in real systems that becomes a missing-result bug — there is no exception,
no log, nothing to observe.

FIX: add a terminal/default handler (or signal the unhandled case explicitly).

```csharp
public abstract class Approver
{
    private Approver? _next;
    public Approver SetNext(Approver next) { _next = next; return next; }

    public virtual bool Handle(decimal amount)
        => _next?.Handle(amount) ?? false;   // explicit: false = not handled
}

public sealed class EscalationHandler : Approver
{
    public override bool Handle(decimal amount)
    {
        Console.WriteLine($"Escalated to CFO: {amount:C}");
        return true;                         // guaranteed receiver at the tail
    }
}
```

## 2. Forgetting to forward in a pass-through stage

**Symptom**: a logging or validation stage runs, but every handler after it is silently skipped;
the pipeline "stops working" halfway with no error.

WRONG:

```csharp
public sealed class LoggingStage : PipelineStage
{
    protected override void Process(Order order)
        => Console.WriteLine($"Processing {order.Id}");
    // Inherited Handle forwards via _next?.Handle — BUT this stage OVERRODE Handle:
    public override void Handle(Order order)
    {
        Console.WriteLine($"Processing {order.Id}");
        // forgot to call the successor -> the rest of the chain never runs
    }
}
```

**Why it fails**: in a pass-through chain, "continue" is not automatic once you override `Handle`.
Dropping the `next` call breaks the contract; the framework analog is an ASP.NET Core middleware
that never `await next(context)`.

FIX: always forward in a pass-through stage; only omit `next` deliberately to short-circuit.

```csharp
public abstract class PipelineStage
{
    private PipelineStage? _next;
    public PipelineStage SetNext(PipelineStage next) { _next = next; return next; }

    public virtual void Handle(Order order)
    {
        Process(order);
        _next?.Handle(order);                // ALWAYS forward in a pass-through chain
    }
    protected abstract void Process(Order order);
}
```

## 3. Using a chain where one fixed handler always applies

**Symptom**: a multi-class Handler hierarchy and `SetNext` wiring for a decision that is a closed,
fixed set — extra indirection with no benefit.

WRONG:

```csharp
// A whole chain to map a known, closed set of shipping methods.
var standard = new StandardShippingHandler();
standard.SetNext(new ExpressShippingHandler()).SetNext(new OvernightShippingHandler());
standard.Handle(method);
```

**Why it fails**: CoR pays for itself only when the set of handlers varies or is unknown at the
sender. For a closed enum, the chain is slower (linear scan), harder to read, and a `switch`
expression already gives exhaustiveness and clarity.

FIX: use a `switch` expression over the closed set.

```csharp
decimal fee = method switch
{
    ShippingMethod.Standard  => 4.99m,
    ShippingMethod.Express   => 9.99m,
    ShippingMethod.Overnight => 19.99m,
    _ => throw new ArgumentOutOfRangeException(nameof(method))
};
```

## 4. Mutable per-request state on a shared (singleton) handler

**Symptom**: under concurrency, requests see each other's data; fields set for one request leak
into another.

WRONG:

```csharp
public sealed class AuthHandler : Handler
{
    private string? _currentUser;            // instance field on a shared handler

    public override void Handle(Request r)
    {
        _currentUser = r.User;               // races across concurrent requests
        Console.WriteLine($"Auth for {_currentUser}");
        base.Handle(r);
    }
}
```

**Why it fails**: handlers in pipelines (ASP.NET Core middleware, `DelegatingHandler`) are
typically singletons reused across all requests and threads. Storing per-request state in a field
causes cross-request data bleed and intermittent, hard-to-reproduce bugs.

FIX: keep per-request data in the request/context object, not in the handler.

```csharp
public sealed class AuthHandler : Handler
{
    public override void Handle(Request r)
    {
        Console.WriteLine($"Auth for {r.User}");   // read from the request, no shared field
        base.Handle(r);
    }
}
```

## 5. Confusing Chain of Responsibility with Decorator

**Symptom**: a "decorator" silently drops calls it doesn't like, or a "handler chain" that must
short-circuit always forwards — the short-circuit contract is wrong for the intent.

WRONG:

```csharp
// Claims to be a Decorator (must be transparent) but conditionally drops the inner call.
public sealed class CachingNotifier(INotifier inner) : INotifier
{
    public void Send(string msg)
    {
        if (msg.Length > 100) return;        // silently swallows -> NOT a Decorator anymore
        inner.Send(msg);
    }
}
```

**Why it fails**: a Decorator's contract is transparency — it ALWAYS forwards and only augments.
Swallowing the call makes it a Chain-of-Responsibility link in disguise, breaking every caller
that assumes the inner behavior always runs.

FIX: pick the intent deliberately. If links may stop the request, model it as CoR with an explicit
"handled" signal; if it must always forward, keep the Decorator transparent.

```csharp
// Chain of Responsibility: returning true means "handled, stop here".
public interface IHandler { bool Handle(Notification n); }

public sealed class SpamFilter(IHandler? next) : IHandler
{
    public bool Handle(Notification n)
        => n.IsSpam ? true                   // handled (dropped) on purpose, chain stops
                    : next?.Handle(n) ?? false;
}
```

## 6. Hidden, implicit chain order

**Symptom**: handlers are registered in scattered places (DI, attributes, reflection scan) and the
effective order is non-obvious; reordering silently changes behavior (e.g. auth running after
logging leaks sensitive data into logs).

WRONG:

```csharp
// Order depends on reflection/registration order — invisible at the call site.
foreach (var handler in Assembly.GetExecutingAssembly()
             .GetTypes().Where(t => typeof(IHandler).IsAssignableFrom(t)))
    chain.Add((IHandler)Activator.CreateInstance(handler)!);  // arbitrary order
```

**Why it fails**: chain order is part of the behavior. An implicit order makes the system fragile;
a refactor that changes type discovery order changes runtime behavior with no code-level signal.

FIX: make the order explicit and reviewable at one composition point.

```csharp
IReadOnlyList<IHandler> chain =
[
    new AuthHandler(),        // 1. authenticate FIRST
    new ValidationHandler(),  // 2. then validate
    new LoggingHandler(),     // 3. then log (after auth, so no leaks)
    new ProcessHandler(),     // 4. finally process
];
```

## Sources

- DotNetTutorials, Chain of Responsibility Design Pattern in C#:
  https://dotnettutorials.net/lesson/chain-of-responsibility-design-pattern/
- Microsoft Learn, ASP.NET Core Middleware:
  https://learn.microsoft.com/aspnet/core/fundamentals/middleware/
- Microsoft Learn, Middleware order and short-circuiting:
  https://learn.microsoft.com/aspnet/core/fundamentals/middleware/#middleware-order
- Microsoft Learn, `System.Net.Http.DelegatingHandler`:
  https://learn.microsoft.com/dotnet/api/system.net.http.delegatinghandler

Verified 2026-06-20.
