# Mediator: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.
Example 4 needs the `MediatR` and `Microsoft.Extensions.DependencyInjection` NuGet packages.

## Example 1: Classic GoF Mediator (chat room)

The canonical example. `User` colleagues never reference each other; they send to the
`ChatRoom` mediator, which routes messages. Routing rules live only in the mediator.

```csharp
namespace MediatorDemo.ChatRoom;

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
        => Console.WriteLine($"[{Name}] {from} says: {message}");
}

public sealed class ChatRoom : IChatRoom                            // ConcreteMediator
{
    private readonly List<User> _users = [];
    public void Register(User user) => _users.Add(user);
    public void Send(string from, string message)
    {
        foreach (var u in _users)
            if (u.Name != from) u.Receive(from, message);           // do not echo to sender
    }
}

public static class Program
{
    public static void Main()
    {
        var room = new ChatRoom();
        var alice = new ChatUser(room, "Alice");
        var bob   = new ChatUser(room, "Bob");
        var carol = new ChatUser(room, "Carol");
        room.Register(alice);
        room.Register(bob);
        room.Register(carol);

        alice.Send("Hi everyone");
        bob.Send("Hey Alice");
    }
}

// Expected output:
// [Bob] Alice says: Hi everyone
// [Carol] Alice says: Hi everyone
// [Alice] Bob says: Hey Alice
// [Carol] Bob says: Hey Alice
```

## Example 2: Classic GoF Mediator (interacting dialog controls)

GoF's dialog example. Selecting a list item enables the OK button; controls coordinate through
`FontDialog` rather than wiring to one another. The interaction rule lives in `Notify`.

```csharp
namespace MediatorDemo.Dialog;

public interface IDialogMediator { void Notify(object sender, string ev); }

public sealed class Button(IDialogMediator mediator, string label)
{
    public bool Enabled { get; set; }
    public string Label { get; } = label;
    public void Click()
    {
        if (!Enabled) { Console.WriteLine($"{Label}: ignored (disabled)"); return; }
        mediator.Notify(this, "click");
    }
}

public sealed class ListBox(IDialogMediator mediator)
{
    public string? Selected { get; private set; }
    public void Select(string item)
    {
        Selected = item;
        Console.WriteLine($"ListBox: selected '{item}'");
        mediator.Notify(this, "select");
    }
}

public sealed class FontDialog : IDialogMediator                   // ConcreteMediator
{
    private readonly Button _ok;
    private readonly ListBox _fonts;

    public FontDialog()
    {
        _ok = new Button(this, "OK");
        _fonts = new ListBox(this);
    }

    public void ChooseFont(string font) => _fonts.Select(font);
    public void ClickOk() => _ok.Click();

    public void Notify(object sender, string ev)
    {
        if (sender == _fonts && ev == "select")
        {
            _ok.Enabled = _fonts.Selected is not null;             // rule centralized here
            Console.WriteLine($"OK button enabled: {_ok.Enabled}");
        }
        else if (sender == _ok && ev == "click")
        {
            Console.WriteLine($"Applied font: {_fonts.Selected}");
        }
    }
}

public static class Program
{
    public static void Main()
    {
        var dialog = new FontDialog();
        dialog.ClickOk();              // nothing selected yet -> disabled
        dialog.ChooseFont("Cascadia Code");
        dialog.ClickOk();              // now enabled -> applies
    }
}

// Expected output:
// OK: ignored (disabled)
// ListBox: selected 'Cascadia Code'
// OK button enabled: True
// Applied font: Cascadia Code
```

## Example 3: Idiomatic .NET hand-rolled mediator (request + notification dispatch)

A minimal library-free mediator showing the MediatR shape: `Send` routes one request to one
handler; `Publish` fans a notification out to every handler. Handlers are resolved from the DI
container, so senders depend only on `IMediator` and the message records.

```csharp
namespace MediatorDemo.HandRolled;

using Microsoft.Extensions.DependencyInjection;

// ---- Mediator contracts ----
public interface IRequest<out TResponse>;
public interface IRequestHandler<in TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    TResponse Handle(TRequest request);
}

public interface INotification;
public interface INotificationHandler<in TNotification>
    where TNotification : INotification
{
    void Handle(TNotification notification);
}

public interface IMediator
{
    TResponse Send<TResponse>(IRequest<TResponse> request);
    void Publish(INotification notification);
}

public sealed class Mediator(IServiceProvider provider) : IMediator
{
    public TResponse Send<TResponse>(IRequest<TResponse> request)
    {
        var handlerType = typeof(IRequestHandler<,>)
            .MakeGenericType(request.GetType(), typeof(TResponse));
        dynamic handler = provider.GetService(handlerType)
            ?? throw new InvalidOperationException($"No handler for {request.GetType().Name}");
        return handler.Handle((dynamic)request);
    }

    public void Publish(INotification notification)
    {
        var handlerType = typeof(INotificationHandler<>).MakeGenericType(notification.GetType());
        var handlers = provider.GetServices(handlerType);
        foreach (dynamic handler in handlers)
            handler.Handle((dynamic)notification);                 // every subscriber runs
    }
}

// ---- A request (one handler, returns a reply) ----
public sealed record GetGreeting(string Name) : IRequest<string>;

public sealed class GetGreetingHandler : IRequestHandler<GetGreeting, string>
{
    public string Handle(GetGreeting request) => $"Hello, {request.Name}!";
}

// ---- A notification (many handlers, no reply) ----
public sealed record OrderPlaced(int OrderId) : INotification;

public sealed class EmailHandler : INotificationHandler<OrderPlaced>
{
    public void Handle(OrderPlaced n) => Console.WriteLine($"Email: order {n.OrderId} confirmed");
}

public sealed class AuditHandler : INotificationHandler<OrderPlaced>
{
    public void Handle(OrderPlaced n) => Console.WriteLine($"Audit: logged order {n.OrderId}");
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddSingleton<IMediator, Mediator>();
        services.AddSingleton<IRequestHandler<GetGreeting, string>, GetGreetingHandler>();
        services.AddSingleton<INotificationHandler<OrderPlaced>, EmailHandler>();
        services.AddSingleton<INotificationHandler<OrderPlaced>, AuditHandler>();

        using ServiceProvider provider = services.BuildServiceProvider();
        var mediator = provider.GetRequiredService<IMediator>();

        string greeting = mediator.Send(new GetGreeting("Ada"));   // one handler
        Console.WriteLine(greeting);

        mediator.Publish(new OrderPlaced(42));                     // two handlers
    }
}

// Expected output:
// Hello, Ada!
// Email: order 42 confirmed
// Audit: logged order 42
```

## Example 4: MediatR library form (CQRS request + notification)

The production form. MediatR scans the assembly for handlers; the sender resolves `IMediator`
and calls `Send`/`Publish`. This is exactly how ASP.NET Core controllers delegate to handlers.

```csharp
namespace MediatorDemo.MediatRForm;

using MediatR;
using Microsoft.Extensions.DependencyInjection;

// ---- Command (write) returning the new id ----
public sealed record CreateOrder(string Sku, int Qty) : IRequest<int>;

public sealed class CreateOrderHandler : IRequestHandler<CreateOrder, int>
{
    private static int _next = 1000;
    public Task<int> Handle(CreateOrder request, CancellationToken ct)
    {
        int id = ++_next;
        Console.WriteLine($"Created order {id}: {request.Qty} x {request.Sku}");
        return Task.FromResult(id);
    }
}

// ---- Notification fanned out to many handlers ----
public sealed record OrderCreated(int OrderId) : INotification;

public sealed class SendEmail : INotificationHandler<OrderCreated>
{
    public Task Handle(OrderCreated n, CancellationToken ct)
    {
        Console.WriteLine($"Email: thanks for order {n.OrderId}");
        return Task.CompletedTask;
    }
}

public sealed class UpdateMetrics : INotificationHandler<OrderCreated>
{
    public Task Handle(OrderCreated n, CancellationToken ct)
    {
        Console.WriteLine($"Metrics: order_count++ for {n.OrderId}");
        return Task.CompletedTask;
    }
}

public static class Program
{
    public static async Task Main()
    {
        var services = new ServiceCollection();
        services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(Program).Assembly));

        using ServiceProvider provider = services.BuildServiceProvider();
        var mediator = provider.GetRequiredService<IMediator>();

        int id = await mediator.Send(new CreateOrder("BOOK-42", 3));   // one handler, returns id
        await mediator.Publish(new OrderCreated(id));                  // many handlers
    }
}

// Expected output:
// Created order 1001: 3 x BOOK-42
// Email: thanks for order 1001
// Metrics: order_count++ for 1001
// (Publish handler order is not guaranteed; both lines always appear.)
```

## Sources

- DotNetTutorials, Mediator Design Pattern in C#:
  https://dotnettutorials.net/lesson/mediator-design-pattern/
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, `IServiceProvider`:
  https://learn.microsoft.com/dotnet/api/system.iserviceprovider
- Microsoft Learn, Tutorial: Create a web API with ASP.NET Core:
  https://learn.microsoft.com/aspnet/core/web-api/

Verified 2026-06-20.
