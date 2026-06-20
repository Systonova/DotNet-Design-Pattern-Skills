---
name: dotnet-pattern-behavioral-mediator
description: >
  Use when a set of objects must interact but you do not want them holding direct
  references to each other, e.g. "my dialog controls each know about every other
  control and the wiring is a tangle", "I have N components that all talk to each
  other and changing one breaks the others", or "I want my ASP.NET Core controllers
  to just hand a request off to a handler instead of calling services directly".
  Prevents the many-to-many spaghetti of colleagues referencing colleagues, and
  prevents confusing Mediator (a two-way coordinator that colleagues call back into)
  with Observer (one-way broadcast) or Facade (one-way simplification of a subsystem).
  Covers the Mediator pattern (Mediator/ConcreteMediator/Colleague/ConcreteColleague),
  the chat-room and interacting-dialog-controls examples, a hand-rolled in-process
  mediator, the idiomatic .NET MediatR form (IMediator.Send/Publish, IRequestHandler,
  INotificationHandler) used for CQRS, and the "is this just a service call?" critique.
  Targets C# 13 / .NET 10.
  Keywords: mediator pattern, mediator vs observer, mediator vs facade, decouple
  objects, many-to-many communication, central coordinator, chat room, dialog controls,
  reduce coupling between components, objects referencing each other, MediatR, IMediator,
  Send Publish, IRequestHandler, INotificationHandler, CQRS, request handler dispatch,
  notification dispatch, in-process messaging, how do I stop my components knowing about
  each other, how do I centralize interaction logic, how do I wire controls together.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Mediator Design Pattern

Define an object that encapsulates how a set of objects interact. Mediator promotes loose
coupling by keeping objects from referring to each other explicitly, and lets you vary their
interaction independently.

## Quick Reference

| GoF role          | C# construct                                                          |
| ----------------- | -------------------------------------------------------------------- |
| Mediator          | `interface IChatRoom` / `IMediator` — declares `Notify`/`Send`        |
| ConcreteMediator  | the class that knows all colleagues and coordinates them              |
| Colleague         | abstract base / interface each participant implements                 |
| ConcreteColleague | a participant; talks ONLY to the mediator, never to peers directly    |
| Client            | builds the mediator, registers colleagues, kicks off interaction      |

| Use when                                                          | Avoid when                                                     |
| ----------------------------------------------------------------- | -------------------------------------------------------------- |
| Many objects communicate in a complex, ill-structured web         | Two objects talk directly and that is the whole interaction     |
| Reusing a component is hard because it references many others      | A one-way broadcast fits (use Observer/`event`/`IObservable`)   |
| Behavior spread across classes should be customizable in one place | A subsystem just needs a simpler entry point (use Facade)       |
| Dialog controls / chat participants must coordinate as peers       | The "mediator" only ever forwards 1:1 (it is just a service)    |

## Decision Tree

```
Should I use the Mediator pattern here?
|
+-- Do several objects interact in a tangled, many-to-many way?
|     NO  -> a direct reference or a simple service call is clearer. Stop.
|     YES -> continue
|
+-- Do those objects currently reference EACH OTHER directly?
|     NO  -> if it is one-way fan-out, use Observer instead. Stop.
|     YES -> continue
|
+-- Must a colleague trigger reactions in OTHER colleagues (two-way)?
      YES -> Mediator: route every interaction through one coordinator.
      NO, it is one publisher -> many subscribers -> Observer (event / IObservable<T>).
```

```
Mediator vs Observer vs Facade?
|
+-- One subject changes, many observers react, no reply expected?     -> OBSERVER (broadcast).
+-- Peers send messages that cause the coordinator to drive OTHER peers
|   back (two-way, many-to-many collapsed to many-to-one-to-many)?     -> MEDIATOR (coordinator).
+-- Clients just want a simpler door into a subsystem that never
    calls back?                                                        -> FACADE (one-way).
```

The giveaway for Mediator: colleagues hold a reference to the mediator, NOT to each other, and
they call back INTO the mediator, which then drives the other colleagues.

## Structure

- **Mediator** -> an interface (e.g. `IChatRoom`, `IDialogMediator`) declaring the method
  colleagues call to communicate (`Notify`, `Send`, `Receive`).
- **ConcreteMediator** -> implements coordination; holds references to all colleagues and
  knows which to drive in response to each message. The interaction logic lives ONLY here.
- **Colleague** -> abstract base/interface each participant implements; holds a reference to
  the mediator and routes all outbound communication through it.
- **ConcreteColleague** -> a specific participant. It never references sibling colleagues —
  only the mediator. This is what collapses many-to-many into many-to-one-to-many.
- **Client** -> constructs the mediator, registers colleagues with it, and starts interaction.

## Patterns

### 1. Classic GoF Mediator (chat room)

The canonical example. Participants (`User`) never reference each other; they send messages to
the `IChatRoom` mediator, which decides who receives them. Adding a user or changing routing
rules touches only the mediator.

```csharp
public interface IChatRoom
{
    void Register(User user);
    void Send(string from, string message);
}

public abstract class User(IChatRoom room, string name)
{
    protected IChatRoom Room { get; } = room;
    public string Name { get; } = name;
    public void Send(string message) => Room.Send(Name, message);   // talk only to the mediator
    public abstract void Receive(string from, string message);
}

public sealed class ChatUser(IChatRoom room, string name) : User(room, name)
{
    public override void Receive(string from, string message)
        => Console.WriteLine($"[{Name}] {from}: {message}");
}

public sealed class ChatRoom : IChatRoom                            // ConcreteMediator
{
    private readonly List<User> _users = [];
    public void Register(User user) => _users.Add(user);
    public void Send(string from, string message)
    {
        foreach (var u in _users)
            if (u.Name != from) u.Receive(from, message);           // routing lives here only
    }
}
```

```csharp
var room = new ChatRoom();
var alice = new ChatUser(room, "Alice");
var bob   = new ChatUser(room, "Bob");
room.Register(alice);
room.Register(bob);
alice.Send("Hi!");          // Bob receives; Alice does not see her own message
```

### 2. Classic GoF Mediator (interacting dialog controls)

GoF's other example: a dialog where controls coordinate (selecting a list item enables a
button, etc.). Controls do not wire to each other; each notifies the mediator, which re-applies
the dialog's interaction rules. This is where Mediator shines over direct wiring.

```csharp
public interface IDialogMediator { void Notify(object sender, string ev); }

public sealed class Button(IDialogMediator mediator)
{
    public bool Enabled { get; set; }
    public void Click() => mediator.Notify(this, "click");
}

public sealed class ListBox(IDialogMediator mediator)
{
    public string? Selected { get; private set; }
    public void Select(string item) { Selected = item; mediator.Notify(this, "select"); }
}

public sealed class FontDialog : IDialogMediator                   // ConcreteMediator
{
    private readonly Button _ok;
    private readonly ListBox _fonts;
    public FontDialog()
    {
        _ok = new Button(this);
        _fonts = new ListBox(this);
    }
    public void Choose(string font) => _fonts.Select(font);

    public void Notify(object sender, string ev)
    {
        if (sender == _fonts && ev == "select")
            _ok.Enabled = _fonts.Selected is not null;             // interaction rule, centralized
        else if (sender == _ok && ev == "click")
            Console.WriteLine($"Applied font: {_fonts.Selected}");
    }
    public void ClickOk() => _ok.Click();
}
```

### 3. Idiomatic .NET: a minimal hand-rolled mediator (request/handler)

The modern in-process form decouples a *sender* from a *handler* via a mediator that resolves
the right handler for each message type. This is the shape MediatR popularized for CQRS. Below
is a tiny hand-rolled version (no library) so the mechanism is visible.

```csharp
public interface IRequest<out TResponse>;                          // marker: a message expecting a reply
public interface IRequestHandler<in TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    TResponse Handle(TRequest request);
}

public interface IMediator { TResponse Send<TResponse>(IRequest<TResponse> request); }

public sealed class Mediator(IServiceProvider provider) : IMediator
{
    public TResponse Send<TResponse>(IRequest<TResponse> request)
    {
        var handlerType = typeof(IRequestHandler<,>)
            .MakeGenericType(request.GetType(), typeof(TResponse));
        dynamic handler = provider.GetService(handlerType)
            ?? throw new InvalidOperationException($"No handler for {request.GetType().Name}");
        return handler.Handle((dynamic)request);                   // dispatch to the resolved handler
    }
}

// A message and its handler:
public sealed record GetGreeting(string Name) : IRequest<string>;

public sealed class GetGreetingHandler : IRequestHandler<GetGreeting, string>
{
    public string Handle(GetGreeting request) => $"Hello, {request.Name}!";
}
```

The sender depends only on `IMediator` and the request record — never on the concrete handler.
The mediator is the coordinator that maps message -> handler. Notifications (one message, many
handlers, no reply) follow the same shape with a `Publish` that invokes every registered
`INotificationHandler<T>`.

### 4. The MediatR library form (CQRS in ASP.NET Core)

In real .NET apps you rarely hand-roll the above; you use the **MediatR** NuGet package. Its
surface mirrors §3:

- `IMediator.Send(IRequest<TResponse>)` -> routes to the single `IRequestHandler<TRequest, TResponse>`.
- `IMediator.Publish(INotification)` -> fans out to every `INotificationHandler<TNotification>`.
- Handlers are registered by assembly scan: `services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(Program).Assembly));`

```csharp
// using MediatR;
public sealed record CreateOrder(string Sku, int Qty) : IRequest<Guid>;

public sealed class CreateOrderHandler : IRequestHandler<CreateOrder, Guid>
{
    public Task<Guid> Handle(CreateOrder request, CancellationToken ct)
        => Task.FromResult(Guid.NewGuid());          // do the work, return the id
}

// ASP.NET Core controller delegates to the mediator instead of calling services directly:
[ApiController, Route("orders")]
public sealed class OrdersController(IMediator mediator) : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> Post(CreateOrder cmd, CancellationToken ct)
        => Ok(await mediator.Send(cmd, ct));         // thin controller: one line
}
```

CRITIQUE (state this explicitly): an in-process mediator that always maps one request to exactly
one handler is, mechanically, an indirected method call. The value is consistency (every feature
is a `Request` + `Handler`), cross-cutting pipeline behaviors (validation, logging, transactions
via `IPipelineBehavior<,>`), and decoupling the caller from handler construction — NOT message
routing in the GoF sense. If you only have a handful of straightforward calls, injecting the
service directly is simpler and faster. ALWAYS justify MediatR by the pipeline/consistency
benefit, NEVER adopt it reflexively "because CQRS."

## .NET in the wild

- **MediatR** (`IMediator.Send`/`Publish`, `IRequestHandler<,>`, `INotificationHandler<>`):
  the de-facto in-process mediator; dominant in ASP.NET Core CQRS/Clean-Architecture stacks.
- **ASP.NET Core controllers / Minimal APIs delegating to handlers**: the controller is a thin
  Client that hands a request to the mediator, keeping HTTP concerns out of business logic.
- **Message-bus abstractions** (`MassTransit`, `NServiceBus`, `Wolverine`): the same
  send/publish split scaled out-of-process — a distributed mediator over a transport.
- **WPF/WinUI messenger** (`CommunityToolkit.Mvvm.Messaging.IMessenger`): view models exchange
  messages through a mediator instead of referencing one another.

## Anti-patterns (summary)

- NEVER let ConcreteColleagues reference each other "just this once" — every direct peer link
  defeats the pattern and re-creates the many-to-many tangle the mediator exists to remove.
- NEVER let the ConcreteMediator absorb the colleagues' domain logic — it coordinates
  interaction; it is not where business rules live. Unchecked, it becomes a god-object.
- NEVER use a Mediator for one-way broadcast — that is Observer; reach for `event`/`IObservable<T>`
  so subjects do not need to know subscribers exist.
- NEVER call it a Mediator when it only simplifies one-directional access to a subsystem and
  nothing calls back — that is a Facade.
- NEVER adopt MediatR for a 1:1 request->handler call when a plain injected service is simpler;
  add the mediator only for its pipeline behaviors and consistency, not by reflex.
- NEVER swallow handler resolution failures — a missing `IRequestHandler<,>` should throw loudly
  at dispatch, not silently no-op.
- NEVER make the mediator a static global singleton you reach into from everywhere — inject
  `IMediator`; a static hub is a hidden dependency and untestable.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-behavioral-observer` — one-way broadcast (subject -> observers). Mediator is
  the two-way coordinator; Observer is fire-and-forget fan-out.
- `dotnet-pattern-behavioral-command` — MediatR requests are Commands; the mediator dispatches
  them to handlers, combining both patterns.
- `dotnet-pattern-structural-facade` — also centralizes, but one-directional and with no
  call-back from the subsystem; contrast with Mediator's peer coordination.
- `dotnet-pattern-core-overview` — the catalog and how the behavioral patterns relate.

## Sources

- DotNetTutorials, Mediator Design Pattern in C#:
  https://dotnettutorials.net/lesson/mediator-design-pattern/
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, `IServiceProvider`:
  https://learn.microsoft.com/dotnet/api/system.iserviceprovider
- Microsoft Learn, Tutorial: Create a minimal API / controllers in ASP.NET Core:
  https://learn.microsoft.com/aspnet/core/web-api/

Verified 2026-06-20.
