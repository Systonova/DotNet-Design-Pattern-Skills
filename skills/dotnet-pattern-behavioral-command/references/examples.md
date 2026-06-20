# Command: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.
Example 4 needs `dotnet add package MediatR` where noted.

## Example 1: Classic GoF Command — remote control over a Light receiver

Demonstrates Command/ConcreteCommand/Receiver/Invoker/Client with a slot-based invoker.

```csharp
namespace CommandDemo.Classic;

// Command: abstraction the invoker depends on.
public interface ICommand
{
    void Execute();
}

// Receiver: knows how to do the real work.
public sealed class Light(string room)
{
    public void On()  => Console.WriteLine($"{room} light is ON");
    public void Off() => Console.WriteLine($"{room} light is OFF");
}

// ConcreteCommands: bind a receiver + an operation.
public sealed class TurnOnCommand(Light light) : ICommand
{
    public void Execute() => light.On();
}

public sealed class TurnOffCommand(Light light) : ICommand
{
    public void Execute() => light.Off();
}

// Invoker: triggers a command without knowing the receiver.
public sealed class RemoteControl
{
    private ICommand? _slot;
    public void SetCommand(ICommand command) => _slot = command;
    public void PressButton() => _slot?.Execute();
}

public static class Program
{
    public static void Main()
    {
        var kitchen = new Light("Kitchen");
        var remote = new RemoteControl();

        remote.SetCommand(new TurnOnCommand(kitchen));
        remote.PressButton();

        remote.SetCommand(new TurnOffCommand(kitchen));
        remote.PressButton();
    }
}

// Expected output:
// Kitchen light is ON
// Kitchen light is OFF
```

## Example 2: Undo/redo with a history stack and a macro command

Demonstrates `Undo()`, an undo/redo invoker, and a Composite MacroCommand that undoes in
reverse order.

```csharp
namespace CommandDemo.Undo;

public interface IUndoableCommand
{
    void Execute();
    void Undo();
}

// Receiver.
public sealed class TextDocument
{
    public string Text { get; private set; } = "";
    public void Append(string s) => Text += s;
    public void RemoveLast(int count) => Text = Text[..^count];
}

// ConcreteCommand: captures what it added so Undo can reverse it.
public sealed class AppendTextCommand(TextDocument doc, string text) : IUndoableCommand
{
    public void Execute() => doc.Append(text);
    public void Undo() => doc.RemoveLast(text.Length);
}

// Composite command: forward execute, reverse undo.
public sealed class MacroCommand(IReadOnlyList<IUndoableCommand> commands) : IUndoableCommand
{
    public void Execute()
    {
        foreach (var c in commands) c.Execute();
    }

    public void Undo()
    {
        for (int i = commands.Count - 1; i >= 0; i--)
            commands[i].Undo();
    }
}

// Invoker: undo + redo stacks.
public sealed class CommandHistory
{
    private readonly Stack<IUndoableCommand> _undo = new();
    private readonly Stack<IUndoableCommand> _redo = new();

    public void Do(IUndoableCommand command)
    {
        command.Execute();
        _undo.Push(command);
        _redo.Clear();
    }

    public void Undo()
    {
        if (_undo.Count == 0) return;
        var c = _undo.Pop();
        c.Undo();
        _redo.Push(c);
    }

    public void Redo()
    {
        if (_redo.Count == 0) return;
        var c = _redo.Pop();
        c.Execute();
        _undo.Push(c);
    }
}

public static class Program
{
    public static void Main()
    {
        var doc = new TextDocument();
        var history = new CommandHistory();

        history.Do(new AppendTextCommand(doc, "Hello"));
        history.Do(new AppendTextCommand(doc, ", World"));
        Console.WriteLine(doc.Text);

        history.Undo();
        Console.WriteLine(doc.Text);

        history.Redo();
        Console.WriteLine(doc.Text);

        // A macro of three appends, executed and undone as one unit.
        var macro = new MacroCommand([
            new AppendTextCommand(doc, " ["),
            new AppendTextCommand(doc, "tag"),
            new AppendTextCommand(doc, "]"),
        ]);
        history.Do(macro);
        Console.WriteLine(doc.Text);

        history.Undo();
        Console.WriteLine(doc.Text);
    }
}

// Expected output:
// Hello, World
// Hello
// Hello, World
// Hello, World [tag]
// Hello, World
```

## Example 3: Idiomatic .NET — delegate commands and a command queue

Demonstrates the lightweight `Action`-as-command form, queuing commands as deferred work
items, and logging each one before it runs.

```csharp
namespace CommandDemo.Delegates;

// Receiver.
public sealed class BankAccount(string owner)
{
    public decimal Balance { get; private set; }
    public void Deposit(decimal amount)
    {
        Balance += amount;
        Console.WriteLine($"{owner}: deposited {amount:0.00}, balance {Balance:0.00}");
    }
    public void Withdraw(decimal amount)
    {
        Balance -= amount;
        Console.WriteLine($"{owner}: withdrew {amount:0.00}, balance {Balance:0.00}");
    }
}

// Invoker: a queue of delegate commands run later, with logging.
public sealed class CommandQueue
{
    private readonly Queue<(string Name, Action Run)> _queue = new();
    public void Enqueue(string name, Action command) => _queue.Enqueue((name, command));

    public void ProcessAll()
    {
        while (_queue.Count > 0)
        {
            var (name, run) = _queue.Dequeue();
            Console.WriteLine($"[log] running {name}");
            run();
        }
    }
}

public static class Program
{
    public static void Main()
    {
        var account = new BankAccount("Ada");
        var queue = new CommandQueue();

        // The Action (a captured closure / method group) IS the command.
        queue.Enqueue("deposit-100", () => account.Deposit(100m));
        queue.Enqueue("withdraw-30", () => account.Withdraw(30m));
        queue.Enqueue("deposit-10",  () => account.Deposit(10m));

        queue.ProcessAll();
        Console.WriteLine($"Final balance: {account.Balance:0.00}");
    }
}

// Expected output:
// [log] running deposit-100
// Ada: deposited 100.00, balance 100.00
// [log] running withdraw-30
// Ada: withdrew 30.00, balance 70.00
// [log] running deposit-10
// Ada: deposited 10.00, balance 80.00
// Final balance: 80.00
```

## Example 4: Idiomatic .NET — MediatR-style command dispatch

Demonstrates the application-scale Command form: a request message, its handler (Receiver),
and an `ISender` invoker that routes by type. Requires `dotnet add package MediatR`.

```csharp
// dotnet add package MediatR
using MediatR;
using Microsoft.Extensions.DependencyInjection;

namespace CommandDemo.Mediatr;

// Command message = ConcreteCommand carrying the request data.
public sealed record PlaceOrder(string Product, int Quantity) : IRequest<string>;

// Handler = Receiver: knows how to fulfil the request.
public sealed class PlaceOrderHandler : IRequestHandler<PlaceOrder, string>
{
    public Task<string> Handle(PlaceOrder request, CancellationToken cancellationToken)
    {
        var confirmation = $"Order#{Random.Shared.Next(1000, 9999)}";
        Console.WriteLine($"Placed {request.Quantity} x {request.Product} -> {confirmation}");
        return Task.FromResult(confirmation);
    }
}

public static class Program
{
    public static async Task Main()
    {
        // Register MediatR + handlers; ISender is the type-routing Invoker.
        var services = new ServiceCollection();
        services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(Program).Assembly));
        var provider = services.BuildServiceProvider();

        var sender = provider.GetRequiredService<ISender>();

        // Caller depends only on ISender + the request type, never on the handler.
        string id1 = await sender.Send(new PlaceOrder("Widget", 3));
        string id2 = await sender.Send(new PlaceOrder("Gadget", 1));

        Console.WriteLine($"Confirmations: {id1}, {id2}");
    }
}

// Expected output (order numbers are random):
// Placed 3 x Widget -> Order#4271
// Placed 1 x Gadget -> Order#8830
// Confirmations: Order#4271, Order#8830
```

## Sources

- DotNetTutorials, Command Design Pattern in C#:
  https://dotnettutorials.net/lesson/command-design-pattern/
- Microsoft Learn, `System.Windows.Input.ICommand`:
  https://learn.microsoft.com/dotnet/api/system.windows.input.icommand
- Microsoft Learn, MVVM Toolkit RelayCommand:
  https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/relaycommand
- Microsoft Learn, `System.Action` delegate:
  https://learn.microsoft.com/dotnet/api/system.action

Verified 2026-06-20.
