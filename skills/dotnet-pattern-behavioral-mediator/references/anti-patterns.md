# Mediator: Anti-patterns (and the .NET-correct fix)

Each entry: the symptom, WRONG code, why it fails in C#/.NET, and the FIX.

## 1. Colleagues that reference each other directly

**Symptom:** the mediator exists, but ConcreteColleagues still hold references to sibling
colleagues "for convenience," re-creating the many-to-many tangle the pattern removes.

**WRONG**

```csharp
public sealed class Button(IDialogMediator mediator)
{
    public ListBox? Fonts { get; set; }                 // direct reference to a peer
    public void Click()
    {
        if (Fonts?.Selected is not null)                // bypasses the mediator entirely
            Console.WriteLine($"Applied {Fonts.Selected}");
    }
}
```

**Why it fails in .NET:** every direct peer link defeats Mediator's purpose. The `Button` can no
longer be reused without a `ListBox`, the interaction rule is now smeared across controls, and
adding a third control means editing the others. You are back to O(N^2) coupling.

**FIX** — colleagues reference ONLY the mediator; the mediator owns the cross-control rule.

```csharp
public sealed class Button(IDialogMediator mediator)
{
    public void Click() => mediator.Notify(this, "click");   // talk only to the mediator
}
// FontDialog.Notify decides what a click means based on the ListBox state it owns.
```

## 2. The god-mediator (business logic creep)

**Symptom:** the ConcreteMediator started as a router and now contains pricing, validation,
persistence, and every feature's rules. It is thousands of lines and untestable.

**WRONG**

```csharp
public sealed class AppMediator
{
    public object Handle(object message)
    {
        switch (message)
        {
            case CreateOrder o:
                if (o.Qty <= 0) throw new ArgumentException();           // validation
                decimal tax = o.Region == "EU" ? 0.20m : 0m;             // pricing
                // ... open DbContext, save, send email, write audit ... // persistence + side effects
                return Guid.NewGuid();
            // ... 40 more cases, each with full business logic inline ...
        }
        throw new InvalidOperationException();
    }
}
```

**Why it fails in .NET:** the mediator's job is to COORDINATE interaction, not to BE every
feature. Inlining rules makes one class own the whole app — the exact god-object Mediator's
liability warns about. Each rule change risks unrelated features.

**FIX** — one handler per message; the mediator only dispatches. Cross-cutting concerns go in
pipeline behaviors, not the mediator.

```csharp
public sealed record CreateOrder(string Sku, int Qty, string Region) : IRequest<Guid>;

public sealed class CreateOrderHandler(IPricing pricing, IOrderRepo repo)
    : IRequestHandler<CreateOrder, Guid>
{
    public async Task<Guid> Handle(CreateOrder request, CancellationToken ct)
    {
        var total = pricing.Total(request.Sku, request.Qty, request.Region);  // rule in handler
        return await repo.AddAsync(request.Sku, request.Qty, total, ct);
    }
}
// Validation/logging/transactions live in IPipelineBehavior<,>, not the mediator.
```

## 3. Using a Mediator where Observer fits (one-way broadcast)

**Symptom:** there is exactly one publisher and several subscribers that never reply, but it is
modeled as a mediator with explicit colleague registration and routing.

**WRONG**

```csharp
public sealed class TemperatureMediator
{
    private readonly List<IDisplay> _displays = [];
    public void Register(IDisplay d) => _displays.Add(d);
    public void Notify(double celsius)                  // pure one-way fan-out
    {
        foreach (var d in _displays) d.Show(celsius);
    }
}
```

**Why it fails in .NET:** when nothing calls back and it is one-to-many broadcast, this is the
Observer pattern wearing a Mediator costume. A `event`/`IObservable<T>` expresses it directly,
the publisher need not know subscriber types, and you get `+=`/`-=` and `IDisposable`
unsubscription for free.

**FIX** — use an `event` (or `IObservable<T>`). See `dotnet-pattern-behavioral-observer`.

```csharp
public sealed class WeatherStation
{
    public event Action<double>? TemperatureChanged;
    public void Update(double celsius) => TemperatureChanged?.Invoke(celsius);
}
// station.TemperatureChanged += c => Console.WriteLine($"Display: {c}C");
```

## 4. Calling it a Mediator when it is a one-way Facade

**Symptom:** the "mediator" simplifies access to a subsystem, clients call into it, and nothing
in the subsystem ever calls back. It is named Mediator but behaves one-directionally.

**WRONG**

```csharp
public sealed class CheckoutMediator(IInventory inv, IPayment pay, IShipping ship)
{
    public string Checkout(string sku, int qty)         // clients call in; subsystem never replies
    {
        inv.Reserve(sku, qty);
        pay.Charge(qty * 10m);
        return ship.Schedule(sku, qty);
    }
}
```

**Why it fails in .NET:** there are no colleagues and no two-way coordination — the subsystem
classes do not call back into the coordinator. This is a Facade (one-way simplification), not a
Mediator. Mislabeling invites people to grow peer call-backs that do not belong.

**FIX** — call it a Facade. See `dotnet-pattern-structural-facade`. (If colleagues genuinely
need to coordinate two-way, keep Mediator and give them a `Notify` they call back into.)

```csharp
public sealed class CheckoutFacade(IInventory inv, IPayment pay, IShipping ship)
{
    public string Checkout(string sku, int qty)
    {
        inv.Reserve(sku, qty);
        pay.Charge(qty * 10m);
        return ship.Schedule(sku, qty);
    }
}
```

## 5. MediatR for a trivial 1:1 call (indirection with no payoff)

**Symptom:** every method call is wrapped as a `Request` + `Handler` even when it maps one
request to one handler with no pipeline behaviors — adding a record, a handler, and DI
registration to replace a one-line service call.

**WRONG**

```csharp
public sealed record GetUserName(int Id) : IRequest<string>;
public sealed class GetUserNameHandler(IUserRepo repo) : IRequestHandler<GetUserName, string>
{
    public Task<string> Handle(GetUserName r, CancellationToken ct) => repo.NameAsync(r.Id, ct);
}
// Caller:  var name = await mediator.Send(new GetUserName(id));   // 3 types to call one method
```

**Why it fails in .NET:** a `Send` that always routes to exactly one handler is mechanically an
indirected method call. With no validation/logging/transaction pipeline, MediatR adds three
types, an allocation, and reflection-based dispatch to replace `repo.NameAsync(id)`. The mediator
earns its keep only via `IPipelineBehavior<,>` and uniform structure — not by reflex.

**FIX** — inject and call the service directly until a real pipeline/consistency need appears.

```csharp
public sealed class ProfilePage(IUserRepo repo)
{
    public Task<string> NameAsync(int id, CancellationToken ct) => repo.NameAsync(id, ct);
}
// Adopt MediatR when you want cross-cutting behaviors applied to EVERY request, or a
// consistent Request+Handler+Behavior structure across many features — not for one call.
```

## 6. Swallowing a missing handler

**Symptom:** the hand-rolled mediator returns a default (or no-ops) when no handler is
registered for a message, hiding a wiring bug until much later.

**WRONG**

```csharp
public TResponse Send<TResponse>(IRequest<TResponse> request)
{
    var handlerType = typeof(IRequestHandler<,>).MakeGenericType(request.GetType(), typeof(TResponse));
    dynamic? handler = provider.GetService(handlerType);
    if (handler is null) return default!;          // silently returns null/0 — bug hidden
    return handler.Handle((dynamic)request);
}
```

**Why it fails in .NET:** `default!` for a reference type is `null`; the caller dereferences it
and gets a `NullReferenceException` far from the cause, or worse, silently wrong behavior. A
missing handler is a configuration error that must surface immediately.

**FIX** — throw at dispatch with the offending message type named.

```csharp
public TResponse Send<TResponse>(IRequest<TResponse> request)
{
    var handlerType = typeof(IRequestHandler<,>).MakeGenericType(request.GetType(), typeof(TResponse));
    dynamic handler = provider.GetService(handlerType)
        ?? throw new InvalidOperationException($"No handler registered for {request.GetType().Name}");
    return handler.Handle((dynamic)request);
}
```

## 7. A static global mediator (hidden dependency)

**Symptom:** the mediator is a `static` singleton reached from anywhere, so dependencies on it
are invisible and tests cannot substitute it.

**WRONG**

```csharp
public static class GlobalMediator
{
    public static IMediator Instance { get; set; } = null!;   // ambient global
}
// Deep inside some service:
var name = GlobalMediator.Instance.Send(new GetUserName(7));   // hidden dependency, set somewhere unknown
```

**Why it fails in .NET:** the static hub is an ambient dependency — callers' signatures lie
about what they need, the order of `Instance` assignment becomes a fragile global, and unit
tests cannot inject a fake without mutating shared static state (and racing other tests).

**FIX** — inject `IMediator` through the constructor; let the DI container own its lifetime.

```csharp
public sealed class ProfileService(IMediator mediator)
{
    public Task<string> NameAsync(int id) => mediator.Send(new GetUserName(id));
}
// Tests pass a mock IMediator; nothing global is touched.
```

## Sources

- DotNetTutorials, Mediator Design Pattern in C#:
  https://dotnettutorials.net/lesson/mediator-design-pattern/
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, `IServiceProvider`:
  https://learn.microsoft.com/dotnet/api/system.iserviceprovider

Verified 2026-06-20.
