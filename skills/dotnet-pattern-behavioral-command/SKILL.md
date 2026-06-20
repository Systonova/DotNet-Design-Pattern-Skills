---
name: dotnet-pattern-behavioral-command
description: >
  Use when you need to turn a request into a standalone object so you can pass it
  around, queue it, log it, or undo it, e.g. "I want to support undo/redo", "I need
  to queue or schedule operations as work items", "I want to record what the user did
  and replay it", or "I need to decouple the button/menu that triggers an action from
  the code that performs it".
  Prevents hard-wiring a sender directly to a receiver method, prevents reaching for
  a giant if/switch on an action enum, and prevents confusing Command (do/undo a
  request) with Strategy (swap an algorithm) or Chain of Responsibility (pass a request
  along handlers).
  Covers the Command pattern (Command/ConcreteCommand/Invoker/Receiver/Client), undo/redo
  via an Undo method and a history stack, queuing/logging and macro (composite) commands,
  and idiomatic .NET forms: WPF/MAUI ICommand/RelayCommand, MediatR IRequest dispatch,
  and Func/Action delegates as lightweight commands. Targets C# 13 / .NET 10.
  Keywords: command pattern, encapsulate a request as an object, undo redo, undo stack,
  command history, macro command, composite command, queue operations, job queue,
  work item, ICommand, RelayCommand, CanExecute, MediatR IRequest IRequestHandler,
  command dispatch, Action Func delegate command, decouple invoker from receiver,
  how do I implement undo, how do I queue or log operations, how do I replay user actions.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Command Design Pattern

Encapsulate a request as an object, thereby letting you parameterize clients with
different requests, queue or log requests, and support undoable operations.

## Quick Reference

| GoF role        | C# construct                                                        |
| --------------- | ------------------------------------------------------------------- |
| Command         | `interface ICommand { void Execute(); }` (add `Undo()` for undoable) |
| ConcreteCommand | `sealed class InsertTextCommand : ICommand` — binds a receiver + args |
| Receiver        | `sealed class Document` — knows how to perform the actual work       |
| Invoker         | `sealed class Button`/`CommandHistory` — triggers and/or stores commands |
| Client          | Wires a ConcreteCommand to its Receiver and hands it to the Invoker  |

| Use when                                                       | Avoid when                                              |
| -------------------------------------------------------------- | ------------------------------------------------------- |
| You need undo/redo, history, or replay of operations           | The action runs once, immediately, with no undo/queue   |
| You want to queue, schedule, log, or transmit requests          | A direct method call is clear and sufficient            |
| The sender (button/menu/key) must not know the receiver         | Sender and receiver are already trivially coupled       |
| You compose several operations into one macro                   | There is exactly one parameterless callback — use `Action` |
| You parameterize objects with an action to run later            | The "command" only wraps a lambda with no state/undo    |

## Decision Tree

```
Should I use Command here?
|
+-- Do I need to invoke an operation LATER, or store/queue/log/undo it?
|     NO  -> just call the method directly. A Command object adds no value.
|     YES -> continue
|
+-- Does the operation carry STATE (receiver + arguments) or need an Undo()?
|     NO  -> a Func<>/Action<> delegate IS the command. Stop here.
|     YES -> continue
|
+-- Does the sender need to stay ignorant of the receiver / be reconfigurable?
      NO  -> a small delegate field may still be enough.
      YES -> use a full Command object (ICommand with Execute/Undo).
```

```
Command vs Strategy vs Chain of Responsibility? (all wrap "something to run")
|
+-- Am I swapping HOW one operation is computed (interchangeable algorithms)?
|     YES -> Strategy. One result, many algorithms, no undo/queue.
|
+-- Am I passing ONE request down a line of handlers until one handles it?
|     YES -> Chain of Responsibility.
|
+-- Am I packaging a request as an object to queue/log/undo/replay it?
      YES -> Command.
```

## Structure

- **Command** -> `interface ICommand` declaring `Execute()` (and `Undo()` when the
  operation must be reversible). The Invoker depends only on this abstraction.
- **ConcreteCommand** -> a `sealed class` that holds a reference to its **Receiver** plus
  any captured arguments, and implements `Execute()` by calling the receiver. For undo it
  stores the prior state and reverses it in `Undo()`.
- **Receiver** -> the object that knows how to perform the real work (`Document`, `Light`,
  `BankAccount`). The command delegates to it; it is the domain logic.
- **Invoker** -> the object that triggers the command (a `Button`, a `RemoteControl`, a
  `CommandHistory`/queue). It calls `Execute()` and may keep a stack/queue of commands.
- **Client** -> creates a ConcreteCommand, binds it to a Receiver, and registers it with
  the Invoker. The client decides the wiring; the invoker decides the timing.

## Patterns

### 1. Classic GoF Command

A `Light` receiver, concrete commands that call it, and a `RemoteControl` invoker that
holds and triggers a command without knowing what it does.

```csharp
// Command: the abstraction the invoker depends on.
public interface ICommand
{
    void Execute();
}

// Receiver: knows how to do the real work.
public sealed class Light
{
    public void On()  => Console.WriteLine("Light is ON");
    public void Off() => Console.WriteLine("Light is OFF");
}

// ConcreteCommand: binds a receiver + the chosen operation.
public sealed class TurnOnCommand(Light light) : ICommand
{
    public void Execute() => light.On();
}

public sealed class TurnOffCommand(Light light) : ICommand
{
    public void Execute() => light.Off();
}

// Invoker: triggers a command, ignorant of the receiver.
public sealed class RemoteControl
{
    private ICommand? _slot;
    public void SetCommand(ICommand command) => _slot = command;
    public void PressButton() => _slot?.Execute();
}
```

```csharp
// Client wires ConcreteCommand -> Receiver and hands it to the Invoker.
var light = new Light();
var remote = new RemoteControl();

remote.SetCommand(new TurnOnCommand(light));
remote.PressButton(); // Light is ON

remote.SetCommand(new TurnOffCommand(light));
remote.PressButton(); // Light is OFF
```

### 2. Undo/redo via Undo() and a history stack

Add `Undo()` to the command contract. Each ConcreteCommand captures enough state to
reverse itself. The Invoker keeps an undo stack and a redo stack.

```csharp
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

// ConcreteCommand: stores what it added so Undo can reverse it.
public sealed class AppendTextCommand(TextDocument doc, string text) : IUndoableCommand
{
    public void Execute() => doc.Append(text);
    public void Undo() => doc.RemoveLast(text.Length);
}

// Invoker: command history with undo + redo.
public sealed class CommandHistory
{
    private readonly Stack<IUndoableCommand> _undo = new();
    private readonly Stack<IUndoableCommand> _redo = new();

    public void Do(IUndoableCommand command)
    {
        command.Execute();
        _undo.Push(command);
        _redo.Clear();           // a new action invalidates the redo path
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
```

```csharp
var doc = new TextDocument();
var history = new CommandHistory();
history.Do(new AppendTextCommand(doc, "Hello"));
history.Do(new AppendTextCommand(doc, ", World"));
Console.WriteLine(doc.Text); // Hello, World
history.Undo();
Console.WriteLine(doc.Text); // Hello
history.Redo();
Console.WriteLine(doc.Text); // Hello, World
```

ALWAYS capture the state needed for `Undo()` *inside the command* at execute time; never
reach back to the document for "the previous value" later, because it may have changed.

### 3. Macro (composite) command

A macro is a command that holds a list of commands and executes them as one. Undo runs
them in reverse order. This is the Command pattern combined with Composite.

```csharp
public sealed class MacroCommand(IReadOnlyList<IUndoableCommand> commands) : IUndoableCommand
{
    public void Execute()
    {
        foreach (var c in commands) c.Execute();
    }

    public void Undo()
    {
        for (int i = commands.Count - 1; i >= 0; i--) // reverse order
            commands[i].Undo();
    }
}
```

```csharp
var doc = new TextDocument();
var history = new CommandHistory();
var macro = new MacroCommand([
    new AppendTextCommand(doc, "A"),
    new AppendTextCommand(doc, "B"),
    new AppendTextCommand(doc, "C"),
]);
history.Do(macro);
Console.WriteLine(doc.Text); // ABC
history.Undo();              // undoes C, B, A
Console.WriteLine(doc.Text); // (empty)
```

### 4. Queuing and logging commands

Because a command is an object, you can put it on a queue and run it later, or log it.
A simple in-process queue treats each command as a deferred work item.

```csharp
public sealed class CommandQueue
{
    private readonly Queue<ICommand> _queue = new();
    public void Enqueue(ICommand command) => _queue.Enqueue(command);

    public void ProcessAll()
    {
        while (_queue.Count > 0)
        {
            var command = _queue.Dequeue();
            Console.WriteLine($"[log] running {command.GetType().Name}");
            command.Execute();
        }
    }
}
```

```csharp
var light = new Light();
var queue = new CommandQueue();
queue.Enqueue(new TurnOnCommand(light));
queue.Enqueue(new TurnOffCommand(light));
queue.ProcessAll();
// [log] running TurnOnCommand
// Light is ON
// [log] running TurnOffCommand
// Light is OFF
```

### 5. Idiomatic .NET: Action/Func delegate as a lightweight command

When a command has no undo and no state beyond a captured closure, a `delegate` (`Action`)
IS the command — the BCL's `Execute()` is just `Invoke()`. This is the most common .NET form.

```csharp
// A delegate-backed command: no ICommand class needed.
public sealed class DelegateCommand(Action execute)
{
    public void Execute() => execute();
}

var light = new Light();
var on = new DelegateCommand(light.On);   // method group is the command
var queue = new Queue<Action> { };
queue.Enqueue(light.On);                  // even simpler: queue raw Actions
queue.Enqueue(() => Console.WriteLine("custom step"));
on.Execute();                             // Light is ON
while (queue.Count > 0) queue.Dequeue()();// Light is ON \n custom step
```

PREFER a bare `Action`/`Func<>` when there is no undo, no `CanExecute`, and no need for the
sender to inspect the command. Reach for a full `ICommand` class only when you need state,
undo, queuing metadata, or polymorphic dispatch.

### 6. Idiomatic .NET: WPF/MAUI ICommand and RelayCommand

XAML frameworks bind buttons to `System.Windows.Input.ICommand`, which adds `CanExecute`
(enable/disable the control) and `CanExecuteChanged`. `RelayCommand` (from the MVVM Toolkit)
wraps an `Action`/`Func<bool>` so the ViewModel exposes commands without bespoke classes.

```csharp
// System.Windows.Input.ICommand shape:
//   bool CanExecute(object? parameter);
//   void Execute(object? parameter);
//   event EventHandler? CanExecuteChanged;

// Hand-rolled RelayCommand (the MVVM Toolkit's CommunityToolkit.Mvvm provides this).
public sealed class RelayCommand(Action execute, Func<bool>? canExecute = null)
    : System.Windows.Input.ICommand
{
    public bool CanExecute(object? parameter) => canExecute?.Invoke() ?? true;
    public void Execute(object? parameter) => execute();
    public event EventHandler? CanExecuteChanged;
    public void RaiseCanExecuteChanged() => CanExecuteChanged?.Invoke(this, EventArgs.Empty);
}

public sealed class CounterViewModel
{
    public int Count { get; private set; }
    public RelayCommand IncrementCommand { get; }
    public CounterViewModel() =>
        IncrementCommand = new RelayCommand(() => Count++, () => Count < 10);
}
```

In real apps PREFER `CommunityToolkit.Mvvm`'s `[RelayCommand]` source generator over a
hand-written class — it generates the `ICommand` property from a method automatically.

### 7. Idiomatic .NET: MediatR IRequest command dispatch

MediatR models a command as an `IRequest` (the message/ConcreteCommand) and its
`IRequestHandler` (the Receiver). The `ISender`/`IMediator` is the Invoker; it decouples
the caller from the handler and routes by type — the Command pattern at application scale.

```csharp
using MediatR; // dotnet add package MediatR

// Command message (carries the request data).
public sealed record CreateOrder(string Product, int Quantity) : IRequest<Guid>;

// Handler = Receiver: knows how to fulfil the request.
public sealed class CreateOrderHandler : IRequestHandler<CreateOrder, Guid>
{
    public Task<Guid> Handle(CreateOrder request, CancellationToken ct)
    {
        Console.WriteLine($"Creating order: {request.Quantity} x {request.Product}");
        return Task.FromResult(Guid.NewGuid());
    }
}

// Invoker: caller depends on ISender, never on the handler type.
// Guid id = await sender.Send(new CreateOrder("Widget", 3));
```

Use MediatR-style dispatch when commands cross a process boundary or you want pipeline
behaviors (logging, validation, transactions) wrapped around every command uniformly.

## .NET in the wild

- **`System.Windows.Input.ICommand`** — the BCL command interface bound by WPF, UWP, and
  .NET MAUI buttons/menus; `Execute`/`CanExecute`/`CanExecuteChanged` is Command verbatim.
- **`RelayCommand`/`AsyncRelayCommand` (CommunityToolkit.Mvvm)** — delegate-backed concrete
  commands, plus the `[RelayCommand]` generator that turns a method into an `ICommand`.
- **MediatR `IRequest`/`IRequestHandler`** — command messages dispatched through `ISender`,
  the de facto Command pattern in ASP.NET Core CQRS architectures.
- **`Action`/`Func<>` delegates and `EventHandler`** — the lightweight command form; a
  queued `Action` is a deferred work item, and event subscribers are mini-commands.
- **Background job queues (Hangfire, `Channel<T>`, `IHostedService`)** — enqueued
  `Task`-returning work items are commands queued for later execution, the queuing use case.
- **`Task`/`Func<Task>` work items** on `ThreadPool`/`TaskScheduler` — units of deferred
  work scheduled and run by an invoker, exactly the "parameterize with a request" intent.

## Anti-patterns (summary)

- NEVER reach back to the receiver for "the old value" during `Undo()` — capture the state
  to reverse *inside the command at Execute time*, or undo corrupts when state changed.
- NEVER build a full `ICommand` class when a stateless `Action`/`Func<>` would do; the class
  is ceremony with no payoff unless you need undo, queuing, or `CanExecute`.
- NEVER make a ConcreteCommand contain the business logic itself — it must DELEGATE to a
  Receiver; commands that do the work become a parallel god-object hierarchy.
- NEVER forget to clear the redo stack when a new command executes — stale redo entries
  replay against a diverged document and corrupt it.
- NEVER let the Invoker know the concrete command or receiver types — it must depend only
  on `ICommand`/`IUndoableCommand`, or you have re-coupled what Command decoupled.
- NEVER undo a macro in forward order — composite commands MUST undo their children in
  reverse to restore state correctly.
- NEVER swallow exceptions mid-macro and push a half-applied command on the undo stack —
  either make the macro atomic or record only the steps that succeeded.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-behavioral-memento` — pairs with Command for undo: the memento stores the
  receiver's snapshot that a command restores, instead of computing the reverse operation.
- `dotnet-pattern-behavioral-chain-of-responsibility` — also wraps a request, but passes it
  along handlers until one handles it, rather than packaging it to queue/undo.
- `dotnet-pattern-behavioral-mediator` — the MediatR command-dispatch form is Mediator plus
  Command: requests are routed to handlers through a central sender.
- `dotnet-pattern-core-overview` — the catalog and how the behavioral patterns relate.

## Sources

- DotNetTutorials, Command Design Pattern in C#:
  https://dotnettutorials.net/lesson/command-design-pattern/
- Microsoft Learn, `System.Windows.Input.ICommand`:
  https://learn.microsoft.com/dotnet/api/system.windows.input.icommand
- Microsoft Learn, Commanding overview (WPF):
  https://learn.microsoft.com/dotnet/desktop/wpf/advanced/commanding-overview
- Microsoft Learn, MVVM Toolkit RelayCommand:
  https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/relaycommand
- Microsoft Learn, `System.Action` delegate:
  https://learn.microsoft.com/dotnet/api/system.action

Verified 2026-06-20.
