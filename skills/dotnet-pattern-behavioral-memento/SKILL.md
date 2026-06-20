---
name: dotnet-pattern-behavioral-memento
description: >
  Use when you must capture and restore an object's internal state without exposing
  its fields, e.g. "I need undo/redo", "save and roll back to a checkpoint", "snapshot
  this object's state so I can revert later", or "let the user cancel and go back to
  how things were" — while keeping the object's encapsulation intact.
  Prevents leaking private state through public setters, confusing Memento (stores the
  state to restore) with Command (stores the action to undo), and the memory blowup
  of keeping deep snapshots without bounding history or sharing immutable data.
  Covers the Memento pattern (Originator/Memento/Caretaker, narrow vs wide interface),
  the encapsulation guarantee via nested private/`internal` types, undo/redo with a
  caretaker stack, Memento vs Command, and idiomatic .NET snapshots via `record`
  immutability and `System.Text.Json` serialization with the deep-copy/cost caveat.
  Targets C# 13 / .NET 10.
  Keywords: memento pattern, snapshot, undo, redo, undo stack, rollback, checkpoint,
  save and restore state, revert, restore previous state, state history, originator
  caretaker, immutable snapshot record, serialize state, deep copy state, how do I
  implement undo, how do I save and restore an object's state, how do I roll back changes.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Memento Design Pattern

Without violating encapsulation, capture and externalize an object's internal state so
that the object can be restored to this state later.

## Quick Reference

| GoF role    | C# construct                                                                          |
| ----------- | ------------------------------------------------------------------------------------- |
| Originator  | `sealed class` that builds a memento from its state (`Save`) and restores from one (`Restore`) |
| Memento     | An opaque snapshot — a nested `private`/`internal` type or a `record` only the Originator can read |
| Caretaker   | Holds mementos (often a `Stack<>`) for undo/redo but NEVER inspects their contents     |
| Narrow interface  | The empty/marker contract the Caretaker sees (e.g. `interface IMemento {}`)      |
| Wide interface    | The full state access only the Originator uses (the concrete memento's fields)   |

| Use when                                                          | Avoid when                                                       |
| ----------------------------------------------------------------- | --------------------------------------------------------------- |
| You need undo/redo or rollback to a prior state                   | The object is already immutable — keep old references instead   |
| A checkpoint must be restored exactly, without exposing internals | State is trivially recomputed — recompute instead of snapshot   |
| The Caretaker must store state without depending on its shape     | Snapshots are huge and frequent — bound history or share data   |
| Encapsulation must hold: no public setters just for restore       | You need to replay *actions*, not restore *state* — use Command |

## Decision Tree

```
Should I use Memento here?
|
+-- Do I need to RESTORE an object to a previous internal state?
|     NO  -> not Memento. To re-run/reverse an operation, use Command.
|     YES -> continue
|
+-- Would exposing that state via public getters/setters break encapsulation?
|     NO  -> the state is already public/immutable; just copy the value. No pattern needed.
|     YES -> continue
|
+-- Must some OTHER object (a caretaker/history) hold the snapshot without reading it?
      NO  -> the originator can keep its own private history field.
      YES -> use Memento: caretaker holds opaque mementos; only the originator reads them.
```

```
Memento vs Command (commonly confused)?
|
+-- "Undo" means revert object STATE to a saved snapshot?       -> Memento.
+-- "Undo" means apply the INVERSE operation (the action knows how to reverse itself)? -> Command.
+-- Big or non-reversible state changes, simplest to snapshot?  -> Command that stores a Memento internally.
```

## Structure

- **Originator** -> the object whose state is saved. It exposes `Save()` returning a memento
  and `Restore(memento)` taking one back. Only the Originator can create and read the memento.
- **Memento** -> the snapshot. It stores the Originator's internal state but hides it from
  everyone except the Originator (narrow vs wide interface). In C#: a nested `private`/`internal`
  type, or a `record` whose constructor/access is limited to the Originator's assembly.
- **Caretaker** -> requests `Save()` from the Originator, stores the returned mementos (commonly
  in a `Stack<IMemento>` for undo and a second stack for redo), and later hands one back to
  `Restore()`. It NEVER calls into the memento's wide interface — it treats it as opaque.

## Patterns

### 1. Classic GoF Memento (nested private class, narrow interface)

The Caretaker sees only the empty narrow interface `IMemento`; the concrete `Memento` is a
`private` nested class, so only the `Editor` (Originator) can read its fields. This is the
encapsulation guarantee — no other code can reach the saved state.

```csharp
// Narrow interface: all the Caretaker is allowed to know.
public interface IMemento { }

public sealed class Editor
{
    private string _content = "";

    public void Type(string text) => _content += text;
    public override string ToString() => $"Editor[\"{_content}\"]";

    // Originator creates the wide-interface memento.
    public IMemento Save() => new Memento(_content);

    // Originator is the only code that can read the memento's state.
    public void Restore(IMemento memento)
    {
        if (memento is not Memento m)
            throw new ArgumentException("Unknown memento type.", nameof(memento));
        _content = m.Content;   // wide interface, visible only here
    }

    // Memento: private nested type. Its state is inaccessible outside Editor.
    private sealed class Memento(string content) : IMemento
    {
        public string Content { get; } = content;   // wide interface
    }
}
```

```csharp
var editor = new Editor();
editor.Type("Hello");
IMemento snapshot = editor.Save();     // Caretaker holds an opaque IMemento
editor.Type(", world");
Console.WriteLine(editor);             // Editor["Hello, world"]
editor.Restore(snapshot);
Console.WriteLine(editor);             // Editor["Hello"]
```

The Caretaker cannot write `snapshot.Content` — `Memento` is `private` to `Editor`. That is
how Memento captures state *without violating encapsulation*.

### 2. Undo/redo with a Caretaker stack

The Caretaker owns history. Push a memento before each change for undo; on undo, push the
current state onto a redo stack first so redo can replay it.

```csharp
public sealed class History
{
    private readonly Stack<IMemento> _undo = new();
    private readonly Stack<IMemento> _redo = new();

    public void Backup(Editor originator)
    {
        _undo.Push(originator.Save());
        _redo.Clear();   // a fresh edit invalidates the redo branch
    }

    public void Undo(Editor originator)
    {
        if (_undo.Count == 0) return;
        _redo.Push(originator.Save());      // remember current for redo
        originator.Restore(_undo.Pop());
    }

    public void Redo(Editor originator)
    {
        if (_redo.Count == 0) return;
        _undo.Push(originator.Save());
        originator.Restore(_redo.Pop());
    }
}
```

```csharp
var editor = new Editor();
var history = new History();

history.Backup(editor); editor.Type("a");
history.Backup(editor); editor.Type("b");
Console.WriteLine(editor);   // Editor["ab"]
history.Undo(editor);
Console.WriteLine(editor);   // Editor["a"]
history.Redo(editor);
Console.WriteLine(editor);   // Editor["ab"]
```

ALWAYS clear the redo stack when a new edit is recorded — keeping a stale redo branch lets
the user "redo" into a state that never followed the current one.

### 3. Idiomatic .NET: `record` immutable snapshot

In .NET, model the memento as an immutable `record`. The Originator copies its state into a
private/internal `record` and assigns from it on restore. Value equality and `with`-expression
copying make snapshots cheap to compare and clone. Keep the record's *type* limited to the
Originator (nested or `internal`) so the encapsulation guarantee still holds.

```csharp
public sealed class TextDocument
{
    private string _text = "";
    private int _caret;

    public void Insert(string s) { _text = _text.Insert(_caret, s); _caret += s.Length; }
    public override string ToString() => $"Doc[\"{_text}\", caret={_caret}]";

    public Snapshot Save() => new(_text, _caret);          // capture
    public void Restore(Snapshot s) => (_text, _caret) = (s.Text, s.Caret); // restore

    // Nested record: opaque to callers (they hold it but cannot meaningfully mutate it).
    public sealed record Snapshot(string Text, int Caret);
}
```

```csharp
var doc = new TextDocument();
doc.Insert("abc");
var snap = doc.Save();
doc.Insert("XYZ");
Console.WriteLine(doc);          // Doc["abcXYZ", caret=6]
doc.Restore(snap);
Console.WriteLine(doc);          // Doc["abc", caret=3]
```

PREFER the immutable `record` form for new .NET code: it is the smallest correct snapshot and
removes any chance of the memento being mutated after capture.

### 4. Idiomatic .NET: serialization-based snapshot (`System.Text.Json`)

When the state is a deep object graph, serialize it to capture a true deep copy, then
deserialize to restore. This sidesteps hand-written copy code but is the most expensive option
(allocations + reflection) — use it for occasional checkpoints, not per-keystroke undo.

```csharp
using System.Text.Json;

public sealed class GameState
{
    public int Level { get; set; }
    public List<string> Inventory { get; set; } = [];

    // Deep snapshot: JSON round-trip clones the whole graph (including the List).
    public string Save() => JsonSerializer.Serialize(this);

    public void Restore(string memento)
    {
        var restored = JsonSerializer.Deserialize<GameState>(memento)
                       ?? throw new InvalidOperationException("Corrupt memento.");
        Level = restored.Level;
        Inventory = restored.Inventory;   // a fresh list, not the original reference
    }
}
```

```csharp
var game = new GameState { Level = 1, Inventory = { "sword" } };
string checkpoint = game.Save();
game.Level = 2; game.Inventory.Add("shield");
Console.WriteLine($"{game.Level} / {string.Join(",", game.Inventory)}");  // 2 / sword,shield
game.Restore(checkpoint);
Console.WriteLine($"{game.Level} / {string.Join(",", game.Inventory)}");  // 1 / sword
```

NEVER store a *shallow* memento of a mutable graph: a snapshot that copies only the reference
to `Inventory` will mutate alongside the live object, and "restore" restores nothing. Snapshot
mutable reference state with a deep copy (serialization, copy constructors, or `record` with
copied collections).

## .NET in the wild

- **Undo/redo stacks in editors**: Visual Studio, WPF `TextBox` undo, and rich editors keep a
  stack of state snapshots (mementos) and pop them on Ctrl+Z — the textbook Memento use case.
- **EF Core change tracker**: `DbContext` snapshots each tracked entity's original values when
  it begins tracking; `ChangeTracker` compares current vs the snapshot to compute updates, and
  resetting `EntityEntry.OriginalValues`/`CurrentValues` is a memento-style restore.
- **`record` immutable snapshots**: a captured `record` (with `with`-expression copies) is an
  idiomatic in-memory memento — value semantics make "save the state" a single assignment.
- **Serialization-based save state**: persisting game/app state with `System.Text.Json` (or
  binary) and reloading it later is Memento applied across process boundaries — the serialized
  blob is the externalized, opaque snapshot.
- **`ITransactionsuspendable`/transactions and savepoints**: a DB `SAVEPOINT` you roll back to is
  the same idea at the storage layer — capture a restorable point without exposing internals.

## Anti-patterns (summary)

- NEVER expose the originator's state through public setters just to enable restore — that
  defeats the pattern's whole purpose (encapsulation); use an opaque memento the caretaker cannot read.
- NEVER let the Caretaker read or mutate the memento's fields — keep the memento type nested
  `private`/`internal` (narrow vs wide interface). A caretaker that inspects state is just shared mutable state.
- NEVER take a shallow snapshot of mutable reference state — copy the reference and "restore"
  is a no-op; deep-copy via `record` with copied collections, copy constructors, or serialization.
- NEVER keep unbounded snapshot history — per-keystroke deep mementos blow up memory; bound the
  undo stack, coalesce edits, or store deltas instead of full snapshots.
- NEVER confuse Memento with Command — Memento restores *state*; Command reverses *actions*. If
  "undo" means applying an inverse operation, that is Command (which may store a Memento internally).
- NEVER serialize on a hot path for trivial state — JSON round-trips are the most expensive
  snapshot; for small immutable state, a `record` copy is orders of magnitude cheaper.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-behavioral-command` — Command encapsulates an action and its undo; it often
  stores a Memento internally to roll back to the pre-execution state. Memento stores the state,
  Command stores the operation.
- `dotnet-pattern-creational-prototype` — Prototype clones an object to produce a new instance;
  Memento clones state to restore the *same* instance later. Both rely on shallow-vs-deep copy.
- `dotnet-pattern-core-overview` — the catalog and how the behavioral patterns relate.

## Sources

- DotNetTutorials, Memento Design Pattern in C#:
  https://dotnettutorials.net/lesson/memento-design-pattern/
- Microsoft Learn, EF Core change tracking (snapshot of original values):
  https://learn.microsoft.com/ef/core/change-tracking/
- Microsoft Learn, `System.Text.Json` serialization:
  https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/overview
- Microsoft Learn, Records (C#):
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record

Verified 2026-06-20.
