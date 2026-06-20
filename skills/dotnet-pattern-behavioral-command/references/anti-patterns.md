# Command: Anti-patterns

Each entry: the symptom, the WRONG code, why it fails in C#/.NET, and the FIX.

## 1. Reaching back to the receiver for the "old value" during Undo

**Symptom:** Undo restores the wrong value when the document changed between Execute and Undo.

WRONG:

```csharp
public sealed class SetTitleCommand(Document doc, string newTitle) : IUndoableCommand
{
    public void Execute() => doc.Title = newTitle;

    // BUG: reads "current" title at undo time, not the value captured at execute time.
    public void Undo() => doc.Title = doc.Title; // no-op / wrong after other edits
}
```

**Why it fails in .NET:** by the time `Undo()` runs, the receiver's state may have been
mutated by later commands. The reverse operation must be derived from the snapshot taken at
**Execute** time, not re-read from the live object.

FIX — capture the prior state inside the command:

```csharp
public sealed class SetTitleCommand(Document doc, string newTitle) : IUndoableCommand
{
    private string _previous = "";
    public void Execute()
    {
        _previous = doc.Title;   // snapshot BEFORE mutating
        doc.Title = newTitle;
    }
    public void Undo() => doc.Title = _previous;
}
```

For richer state, store a Memento snapshot instead of individual fields.

## 2. A full ICommand class where a delegate would do

**Symptom:** A class per trivial action with no undo, no state, no `CanExecute` — pure ceremony.

WRONG:

```csharp
public sealed class PrintHelloCommand : ICommand
{
    public void Execute() => Console.WriteLine("Hello");
}
// var c = new PrintHelloCommand(); c.Execute();
```

**Why it fails in .NET:** the BCL already has the command abstraction — `Action`. A stateless
class adds a type, a file, and indirection with no benefit; `Execute()` is just `Invoke()`.

FIX — use a delegate:

```csharp
Action printHello = () => Console.WriteLine("Hello");
printHello();                       // or queue it: var q = new Queue<Action>();
```

Reach for a class only when you need state, undo, queuing metadata, or `CanExecute`.

## 3. Putting the business logic inside the command instead of a receiver

**Symptom:** Commands grow into a parallel domain layer; the same logic is duplicated across
commands and cannot be reused outside the command framework.

WRONG:

```csharp
public sealed class TransferCommand(Account from, Account to, decimal amount) : ICommand
{
    public void Execute()
    {
        // BUG: all the domain rules live in the command.
        if (amount <= 0) throw new ArgumentOutOfRangeException(nameof(amount));
        if (from.Balance < amount) throw new InvalidOperationException("insufficient");
        from.Balance -= amount;
        to.Balance += amount;
    }
}
```

**Why it fails in .NET:** the command should be a thin request that DELEGATES to a Receiver.
With logic inlined, you cannot call the same transfer from a service, a test, or an API
controller without going through a command, and the rules drift across copies.

FIX — push logic into the receiver; the command only invokes it:

```csharp
public sealed class AccountService                       // Receiver
{
    public void Transfer(Account from, Account to, decimal amount)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(amount);
        if (from.Balance < amount) throw new InvalidOperationException("insufficient");
        from.Balance -= amount;
        to.Balance += amount;
    }
}

public sealed class TransferCommand(AccountService svc, Account from, Account to, decimal amount)
    : ICommand
{
    public void Execute() => svc.Transfer(from, to, amount); // thin: delegates to receiver
}
```

## 4. Forgetting to clear the redo stack on a new command

**Symptom:** After undoing, then doing a different action, Redo replays a stale command and
corrupts the document.

WRONG:

```csharp
public void Do(IUndoableCommand command)
{
    command.Execute();
    _undo.Push(command);
    // BUG: _redo not cleared — old redo entries now belong to a diverged history.
}
```

**Why it fails in .NET:** the redo stack only makes sense along the path you undid. Once a new
command runs, that future no longer exists; replaying it applies an operation against state it
was never computed for.

FIX:

```csharp
public void Do(IUndoableCommand command)
{
    command.Execute();
    _undo.Push(command);
    _redo.Clear();   // a new action invalidates the redo path
}
```

## 5. The Invoker knowing concrete command/receiver types

**Symptom:** The invoker `switch`es on command types or news up receivers — re-coupling exactly
what Command was meant to decouple.

WRONG:

```csharp
public sealed class Invoker
{
    public void Run(object command, Light light)
    {
        // BUG: invoker knows every concrete type and the receiver.
        switch (command)
        {
            case TurnOnCommand:  light.On();  break;
            case TurnOffCommand: light.Off(); break;
        }
    }
}
```

**Why it fails in .NET:** adding a command forces editing the invoker (violates Open/Closed),
and the invoker is now bound to `Light`. The whole point of `ICommand.Execute()` is polymorphic
dispatch so the invoker stays oblivious.

FIX — depend on the abstraction only:

```csharp
public sealed class Invoker
{
    public void Run(ICommand command) => command.Execute(); // knows nothing concrete
}
```

## 6. Undoing a macro in forward order

**Symptom:** A composite command's Undo leaves the receiver in a wrong state because order-
dependent steps are reversed in the wrong sequence.

WRONG:

```csharp
public void Undo()
{
    foreach (var c in commands) // BUG: forward order
        c.Undo();
}
```

**Why it fails in .NET:** undo must mirror execution. If Execute applied A then B then C, Undo
must reverse C then B then A; reversing A first can fail or corrupt when B/C depended on A.

FIX — iterate in reverse:

```csharp
public void Undo()
{
    for (int i = commands.Count - 1; i >= 0; i--)
        commands[i].Undo();
}
```

## 7. Non-atomic macro that pushes a half-applied command onto the undo stack

**Symptom:** A step in a macro throws; the document is left partially modified and the macro is
on the undo stack, so a single Undo cannot cleanly restore it.

WRONG:

```csharp
public void Do(IUndoableCommand macro)
{
    macro.Execute();      // throws halfway through; some children already applied
    _undo.Push(macro);    // BUG: pushes a partially-applied unit
}
```

**Why it fails in .NET:** exceptions propagate out of `Execute()` mid-loop, leaving children
inconsistently applied. A later `Undo()` reverses *all* children, including those that never ran.

FIX — roll back applied children on failure, and only record success:

```csharp
public sealed class MacroCommand(IReadOnlyList<IUndoableCommand> commands) : IUndoableCommand
{
    private int _applied;
    public void Execute()
    {
        _applied = 0;
        try
        {
            foreach (var c in commands) { c.Execute(); _applied++; }
        }
        catch
        {
            for (int i = _applied - 1; i >= 0; i--) commands[i].Undo(); // roll back
            throw;                                                       // surface failure
        }
    }
    public void Undo()
    {
        for (int i = commands.Count - 1; i >= 0; i--) commands[i].Undo();
    }
}
```

Push the macro on the undo stack only if `Execute()` did not throw.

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
