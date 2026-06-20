# Command: Participants, Structure, and Framework Surface

This file gives the formal structure of the Command pattern, a text UML diagram, the
consequences table, relationships to other patterns, and the exact .NET API surface that
embodies Command.

## Participants and responsibilities

| Participant     | Responsibility                                                                 |
| --------------- | ------------------------------------------------------------------------------ |
| Command         | Declares the interface for executing an operation (`Execute()`; `Undo()` if reversible). |
| ConcreteCommand | Binds a Receiver to an action; implements `Execute()` by invoking the receiver; stores undo state. |
| Receiver        | Knows how to carry out the request. Any class can be a Receiver.               |
| Invoker         | Holds a command and asks it to carry out the request (`Execute()`); may keep history/queue. |
| Client          | Creates a ConcreteCommand and sets its Receiver, then assigns it to an Invoker.|

Key division of labor: the **Client** decides *which* command runs against *which* receiver
(the wiring), while the **Invoker** decides *when* it runs (the timing). The Invoker never
knows the concrete command or receiver type — it depends only on the Command abstraction.

## Text UML / ASCII class diagram

```
        +------------------+        +---------------------+
        |     Invoker      |        |   <<interface>>     |
        |------------------|  uses  |     ICommand        |
        | - command        |------->|---------------------|
        | + Store/Trigger()|        | + Execute()         |
        +------------------+        | + Undo()  (optional)|
                                    +----------+----------+
                                               ^
                                               | implements
                                    +----------+----------+
                                    |   ConcreteCommand   |
                                    |---------------------|
                                    | - receiver          |
                                    | - state (for undo)  |
                                    | + Execute()         |---------+
                                    | + Undo()            |         | calls
                                    +---------------------+         v
                                                            +---------------+
   +--------+   creates ConcreteCommand,                    |   Receiver    |
   | Client |   sets receiver, gives to Invoker             |---------------|
   +--------+ -------------------------------------------->  | + Action()    |
                                                            +---------------+
```

Macro/composite variant: a `MacroCommand` implements `ICommand` and holds an ordered list of
`ICommand` children, executing them forward and undoing them in reverse — Command + Composite.

## Consequences (benefits and liabilities)

| Benefits                                                              | Liabilities                                              |
| -------------------------------------------------------------------- | -------------------------------------------------------- |
| Decouples the invoker (sender) from the receiver that performs work.  | Adds a class per operation; can multiply small types.    |
| Commands are first-class objects: queue, log, serialize, transmit.    | Undo requires careful state capture; easy to get wrong.  |
| Easy to add new commands without changing the invoker (Open/Closed).  | Over-applied where a plain method call or delegate fits. |
| Supports undo/redo via a history stack and reversible commands.        | History can grow unbounded if not capped.                |
| Macro commands compose several operations into one (Composite).        | Atomicity of multi-step macros is the author's burden.   |
| Maps cleanly to delegates (`Action`) for the lightweight form.         | The delegate form loses identity/metadata for logging.   |

## Relationships to other patterns

- **Composite** — a MacroCommand is a Composite of commands; the macro executes its children.
- **Memento** — Command often uses a Memento to store the state needed for `Undo()`; the
  command holds the memento and asks the receiver to restore it rather than re-deriving state.
- **Prototype** — a command that must be copied before being placed on a history list (e.g.
  to log it) may be cloned via Prototype.
- **Chain of Responsibility** — both treat a request as something to route; CoR passes one
  request along handlers, Command packages a request to invoke/queue/undo.
- **Strategy** — both inject behavior into an object, but Strategy swaps an interchangeable
  algorithm producing a result, while Command represents a request to be invoked later.
- **Mediator** — MediatR-style command dispatch is Mediator routing Command messages to handlers.

## .NET / framework API surface that embodies Command

### `System.Windows.Input.ICommand` (WPF, UWP, .NET MAUI)

```csharp
namespace System.Windows.Input;

public interface ICommand
{
    bool CanExecute(object? parameter);          // Invoker uses this to enable/disable UI
    void Execute(object? parameter);             // the Command.Execute()
    event EventHandler? CanExecuteChanged;       // raised to re-query CanExecute
}
```

A bound XAML control is the **Invoker**; the `ICommand` instance on the ViewModel is the
**ConcreteCommand**; the ViewModel/model it calls is the **Receiver**.

### `CommunityToolkit.Mvvm` RelayCommand

```csharp
// Delegate-backed concrete commands implementing ICommand.
public class RelayCommand(Action execute, Func<bool>? canExecute = null) : IRelayCommand;
public class RelayCommand<T>(Action<T?> execute, Predicate<T?>? canExecute = null) : IRelayCommand<T>;
public class AsyncRelayCommand(Func<Task> execute, ...) : IAsyncRelayCommand;

// Source generator: turns a method into an ICommand property.
//   [RelayCommand] private void Save() { ... }   // generates SaveCommand : IRelayCommand
//   [RelayCommand] private Task SaveAsync() { ... } // generates SaveCommand : IAsyncRelayCommand
```

### MediatR command dispatch

```csharp
namespace MediatR;

public interface IRequest<out TResponse> { }              // a command message (with result)
public interface IRequest : IRequest<Unit> { }            // a command message (no result)

public interface IRequestHandler<in TRequest, TResponse>  // the Receiver
    where TRequest : IRequest<TResponse>
{
    Task<TResponse> Handle(TRequest request, CancellationToken cancellationToken);
}

public interface ISender                                  // the Invoker
{
    Task<TResponse> Send<TResponse>(IRequest<TResponse> request, CancellationToken ct = default);
}
```

### Delegates as commands

```csharp
namespace System;

public delegate void Action();              // parameterless command: Execute() == Invoke()
public delegate void Action<in T>(T arg);   // command carrying one argument
public delegate TResult Func<out TResult>(); // command that returns a value (query)
```

A `Queue<Action>` is a command queue; a `Func<Task>` enqueued on a background channel or
Hangfire is a deferred work item — the queuing/logging use case of Command.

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
- Microsoft Learn, `System.Func<TResult>` delegate:
  https://learn.microsoft.com/dotnet/api/system.func-1

Verified 2026-06-20.
