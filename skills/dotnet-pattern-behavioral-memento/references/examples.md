# Memento: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.
No external packages are required.

## Example 1: Classic GoF Memento with undo/redo (nested private memento)

Demonstrates Originator/Memento/Caretaker, the narrow (`IMemento`) vs wide interface via a
nested `private` class, and a full undo + redo cycle driven by a Caretaker stack.

```csharp
namespace MementoDemo.Classic;

// Narrow interface: everything the Caretaker is permitted to know.
public interface IMemento { }

// Originator.
public sealed class Editor
{
    private string _content = "";

    public void Type(string text) => _content += text;
    public override string ToString() => $"Editor[\"{_content}\"]";

    public IMemento Save() => new Memento(_content);

    public void Restore(IMemento memento)
    {
        if (memento is not Memento m)
            throw new ArgumentException("Unknown memento type.", nameof(memento));
        _content = m.Content;
    }

    // Memento: private nested type — wide interface visible only inside Editor.
    private sealed class Memento(string content) : IMemento
    {
        public string Content { get; } = content;
    }
}

// Caretaker: owns history, never reads memento state.
public sealed class History
{
    private readonly Stack<IMemento> _undo = new();
    private readonly Stack<IMemento> _redo = new();

    public void Backup(Editor originator)
    {
        _undo.Push(originator.Save());
        _redo.Clear();
    }

    public void Undo(Editor originator)
    {
        if (_undo.Count == 0) return;
        _redo.Push(originator.Save());
        originator.Restore(_undo.Pop());
    }

    public void Redo(Editor originator)
    {
        if (_redo.Count == 0) return;
        _undo.Push(originator.Save());
        originator.Restore(_redo.Pop());
    }
}

public static class Program
{
    public static void Main()
    {
        var editor = new Editor();
        var history = new History();

        history.Backup(editor); editor.Type("Hello");
        history.Backup(editor); editor.Type(", world");
        Console.WriteLine(editor);   // Editor["Hello, world"]

        history.Undo(editor);
        Console.WriteLine(editor);   // Editor["Hello"]

        history.Undo(editor);
        Console.WriteLine(editor);   // Editor[""]

        history.Redo(editor);
        Console.WriteLine(editor);   // Editor["Hello"]
    }
}

// Expected output:
// Editor["Hello, world"]
// Editor["Hello"]
// Editor[""]
// Editor["Hello"]
```

## Example 2: Idiomatic .NET memento with an immutable `record` snapshot

Demonstrates capturing multi-field state (text + caret + font size) as a nested immutable
`record`. Value semantics make the snapshot tamper-proof and the restore a single tuple assignment.

```csharp
namespace MementoDemo.RecordSnapshot;

public sealed class TextDocument
{
    private string _text = "";
    private int _caret;
    private int _fontSize = 12;

    public void Insert(string s) { _text = _text.Insert(_caret, s); _caret += s.Length; }
    public void SetFontSize(int size) => _fontSize = size;

    public override string ToString() => $"Doc[\"{_text}\", caret={_caret}, font={_fontSize}]";

    public Snapshot Save() => new(_text, _caret, _fontSize);

    public void Restore(Snapshot s) =>
        (_text, _caret, _fontSize) = (s.Text, s.Caret, s.FontSize);

    // Nested immutable record: opaque, value-equal, cannot be mutated after capture.
    public sealed record Snapshot(string Text, int Caret, int FontSize);
}

public static class Program
{
    public static void Main()
    {
        var doc = new TextDocument();
        doc.Insert("abc");
        doc.SetFontSize(14);

        var snap = doc.Save();
        Console.WriteLine(doc);     // Doc["abc", caret=3, font=14]

        doc.Insert("XYZ");
        doc.SetFontSize(20);
        Console.WriteLine(doc);     // Doc["abcXYZ", caret=6, font=20]

        doc.Restore(snap);
        Console.WriteLine(doc);     // Doc["abc", caret=3, font=14]

        // Two saves of identical state are value-equal (record equality).
        doc.Restore(snap);
        Console.WriteLine(doc.Save() == snap);   // True
    }
}

// Expected output:
// Doc["abc", caret=3, font=14]
// Doc["abcXYZ", caret=6, font=20]
// Doc["abc", caret=3, font=14]
// True
```

## Example 3: Serialization-based deep snapshot (`System.Text.Json`)

Demonstrates the deep-copy caveat: state contains a mutable `List<string>`, so a snapshot must
deep-copy the graph. A JSON round-trip produces an independent clone, so mutating the live
object after `Save` does not corrupt the snapshot, and `Restore` produces fresh collections.

```csharp
using System.Text.Json;

namespace MementoDemo.Serialized;

public sealed class GameState
{
    public int Level { get; set; }
    public List<string> Inventory { get; set; } = [];

    // Deep snapshot via JSON round-trip clones the whole graph.
    public string Save() => JsonSerializer.Serialize(this);

    public void Restore(string memento)
    {
        var restored = JsonSerializer.Deserialize<GameState>(memento)
                       ?? throw new InvalidOperationException("Corrupt memento.");
        Level = restored.Level;
        Inventory = restored.Inventory;   // fresh list instance, not the original reference
    }

    public override string ToString() => $"Level {Level}: [{string.Join(", ", Inventory)}]";
}

public static class Program
{
    public static void Main()
    {
        var game = new GameState { Level = 1, Inventory = { "sword" } };

        string checkpoint = game.Save();      // deep snapshot
        Console.WriteLine(game);              // Level 1: [sword]

        game.Level = 2;
        game.Inventory.Add("shield");         // mutates the LIVE list only
        Console.WriteLine(game);             // Level 2: [sword, shield]

        game.Restore(checkpoint);
        Console.WriteLine(game);             // Level 1: [sword]

        // Proof the restored list is independent: mutating it does not affect a re-restore.
        game.Inventory.Add("torch");
        game.Restore(checkpoint);
        Console.WriteLine(game);             // Level 1: [sword]
    }
}

// Expected output:
// Level 1: [sword]
// Level 2: [sword, shield]
// Level 1: [sword]
// Level 1: [sword]
```

## Example 4: Memento inside Command (undo via stored snapshot)

Demonstrates the Memento-vs-Command relationship: each `Command` captures the Originator's
memento before executing, and `Undo()` restores it. This combines a Command stack (the action
history) with Memento (the state to roll back to) — the standard architecture of real undo systems.

```csharp
namespace MementoDemo.WithCommand;

// Originator with an opaque record memento.
public sealed class Canvas
{
    private readonly List<string> _shapes = [];

    public void Add(string shape) => _shapes.Add(shape);
    public override string ToString() => $"Canvas[{string.Join(", ", _shapes)}]";

    public Memento Save() => new([.. _shapes]);          // deep copy the list into the snapshot
    public void Restore(Memento m) { _shapes.Clear(); _shapes.AddRange(m.Shapes); }

    public sealed record Memento(IReadOnlyList<string> Shapes);
}

// Command stores its own undo memento captured at execution time.
public interface ICommand
{
    void Execute();
    void Undo();
}

public sealed class AddShapeCommand(Canvas canvas, string shape) : ICommand
{
    private Canvas.Memento? _before;

    public void Execute()
    {
        _before = canvas.Save();   // memento captured before the action
        canvas.Add(shape);
    }

    public void Undo()
    {
        if (_before is not null) canvas.Restore(_before);   // roll back to the snapshot
    }
}

// Invoker keeps the command history.
public sealed class CommandStack
{
    private readonly Stack<ICommand> _executed = new();

    public void Run(ICommand command) { command.Execute(); _executed.Push(command); }

    public void UndoLast()
    {
        if (_executed.Count == 0) return;
        _executed.Pop().Undo();
    }
}

public static class Program
{
    public static void Main()
    {
        var canvas = new Canvas();
        var stack = new CommandStack();

        stack.Run(new AddShapeCommand(canvas, "Circle"));
        stack.Run(new AddShapeCommand(canvas, "Square"));
        Console.WriteLine(canvas);   // Canvas[Circle, Square]

        stack.UndoLast();
        Console.WriteLine(canvas);   // Canvas[Circle]

        stack.UndoLast();
        Console.WriteLine(canvas);   // Canvas[]
    }
}

// Expected output:
// Canvas[Circle, Square]
// Canvas[Circle]
// Canvas[]
```

## Sources

- DotNetTutorials, Memento Design Pattern in C#:
  https://dotnettutorials.net/lesson/memento-design-pattern/
- Microsoft Learn, `System.Text.Json.JsonSerializer`:
  https://learn.microsoft.com/dotnet/api/system.text.json.jsonserializer
- Microsoft Learn, Records (C#):
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record
- Microsoft Learn, `System.Collections.Generic.Stack<T>`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.stack-1

Verified 2026-06-20.
