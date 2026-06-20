# Memento: Anti-patterns

Each entry: the symptom, the WRONG code, why it fails in C#/.NET, and the FIX.

## 1. Exposing state through public setters "for restore"

**Symptom:** To enable undo, every private field gets a public getter/setter so external code
can read and write it back. The pattern's encapsulation guarantee is gone.

**WRONG**

```csharp
public sealed class Editor
{
    public string Content { get; set; } = "";   // public ONLY so the caretaker can save/restore
}

// Caretaker now reaches straight into the originator's state.
var saved = editor.Content;        // "save"
editor.Content = "anything";       // anyone can corrupt state at any time
editor.Content = saved;            // "restore"
```

**Why it fails in C#/.NET:** Memento exists *precisely* to capture state WITHOUT violating
encapsulation. Public setters let any caller mutate the originator at will, defeating invariants
and making the "memento" indistinguishable from shared mutable state. There is no narrow/wide
interface separation.

**FIX** — keep state private; expose an opaque memento the caretaker cannot read.

```csharp
public interface IMemento { }

public sealed class Editor
{
    private string _content = "";
    public void Type(string s) => _content += s;

    public IMemento Save() => new Memento(_content);
    public void Restore(IMemento m) { if (m is Memento mm) _content = mm.Content; }

    private sealed class Memento(string content) : IMemento   // state unreachable outside Editor
    {
        public string Content { get; } = content;
    }
}
```

## 2. The Caretaker reads or mutates the memento's state

**Symptom:** The memento is a public mutable DTO, and the caretaker (or any code holding it)
pokes at its fields — sometimes "fixing up" state before restoring.

**WRONG**

```csharp
public sealed class Memento { public string Content { get; set; } = ""; }  // public + mutable

var snapshot = editor.Save();
snapshot.Content = snapshot.Content.ToUpper();   // caretaker edits the snapshot
editor.Restore(snapshot);                        // restores corrupted state
```

**Why it fails in C#/.NET:** A memento must be opaque to the caretaker (narrow interface). A
public mutable memento turns the caretaker into a co-owner of originator state, reintroducing the
coupling and tampering the pattern was meant to prevent.

**FIX** — narrow interface (nested `private`/`internal`) or an immutable `record`.

```csharp
public interface IMemento { }   // caretaker sees only this — no readable members

public sealed class Editor
{
    private string _content = "";
    public IMemento Save() => new Memento(_content);
    public void Restore(IMemento m) { if (m is Memento mm) _content = mm.Content; }

    private sealed record Memento(string Content) : IMemento;   // immutable + private
}
```

## 3. Shallow snapshot of mutable reference state

**Symptom:** The memento copies references, not values. The "snapshot" mutates in lockstep with
the live object, so restore appears to do nothing.

**WRONG**

```csharp
public sealed class Cart
{
    private List<string> _items = ["apple"];

    public List<string> Save() => _items;            // copies the REFERENCE, not the contents
    public void Restore(List<string> m) => _items = m;
}

var cart = new Cart();
var snapshot = cart.Save();   // same List instance the cart still uses
// ... cart adds "banana" to _items ...
cart.Restore(snapshot);       // snapshot already contains "banana" — restore is a no-op
```

**Why it fails in C#/.NET:** `List<T>` is a reference type. Returning `_items` hands out the live
list; every later mutation is visible through the "snapshot". A memento of mutable state must be
a *copy*.

**FIX** — deep-copy the mutable graph (copy collections, use `record` with copied lists, or
serialize).

```csharp
public sealed class Cart
{
    private List<string> _items = ["apple"];

    public Memento Save() => new([.. _items]);                 // copy the contents
    public void Restore(Memento m) { _items = [.. m.Items]; }  // copy back, not alias

    public sealed record Memento(IReadOnlyList<string> Items);
}
```

For deep object graphs, prefer a `System.Text.Json` round-trip (`Serialize`/`Deserialize`) to
clone the entire graph in one step.

## 4. Unbounded snapshot history

**Symptom:** Every keystroke pushes a full deep snapshot onto an undo stack that is never
trimmed. Memory grows without limit on long sessions.

**WRONG**

```csharp
public sealed class History
{
    private readonly Stack<IMemento> _undo = new();
    public void Backup(Editor e) => _undo.Push(e.Save());   // grows forever; full copy each time
}
```

**Why it fails in C#/.NET:** Each memento (especially a serialized or deep-copied one) holds a
complete snapshot. Saving per-keystroke on a large document multiplies that by thousands of edits.
The GC cannot reclaim anything the stack still references.

**FIX** — bound the history, coalesce rapid edits, or store deltas instead of full snapshots.

```csharp
public sealed class History(int capacity = 100)
{
    private readonly LinkedList<IMemento> _undo = new();

    public void Backup(Editor e)
    {
        _undo.AddLast(e.Save());
        if (_undo.Count > capacity)
            _undo.RemoveFirst();   // drop the oldest snapshot — bounded memory
    }
}
```

## 5. Confusing Memento with Command

**Symptom:** "Undo" is implemented by snapshotting the whole world before every action when the
action is trivially reversible, or conversely, trying to reverse complex state with hand-written
inverse logic that drifts out of sync.

**WRONG**

```csharp
// Reversing a single increment by snapshotting the ENTIRE document is wasteful.
history.Backup(hugeDocument);   // full deep snapshot...
counter.Increment();            // ...for an action whose inverse is just Decrement()
```

**Why it fails in C#/.NET:** Memento restores *state*; Command reverses *actions*. When the
inverse operation is cheap and exact (increment/decrement, add/remove), a Command with an `Undo()`
is far cheaper than snapshotting state. Snapshotting shines when the action is hard to reverse or
state is small.

**FIX** — choose by reversibility. Cheap exact inverse -> Command. Hard-to-reverse state ->
Memento (often stored *inside* a Command).

```csharp
// Cheap inverse: Command.
public sealed class IncrementCommand(Counter c) : ICommand
{
    public void Execute() => c.Increment();
    public void Undo() => c.Decrement();   // exact inverse, no snapshot needed
}

// Hard-to-reverse state: Command holding a Memento.
public sealed class ReplaceAllCommand(Canvas canvas, IReadOnlyList<string> next) : ICommand
{
    private Canvas.Memento? _before;
    public void Execute() { _before = canvas.Save(); canvas.ReplaceAll(next); }
    public void Undo() { if (_before is not null) canvas.Restore(_before); }
}
```

## 6. Serializing on a hot path for trivial state

**Symptom:** A per-frame or per-keystroke undo uses `JsonSerializer` to snapshot a tiny struct of
a few primitives, dominating CPU with reflection and allocation.

**WRONG**

```csharp
public string Save() => JsonSerializer.Serialize(this);   // called every keystroke for (x, y, z)
```

**Why it fails in C#/.NET:** `System.Text.Json` round-trips allocate buffers and walk metadata.
For small immutable state this is orders of magnitude slower than a value copy, and it churns the
GC on hot paths.

**FIX** — use a `record`/`struct` value copy for small state; reserve serialization for large
graphs or cross-process persistence.

```csharp
public readonly record struct Snapshot(int X, int Y, int Z);

public Snapshot Save() => new(_x, _y, _z);          // a stack value copy — no allocation
public void Restore(Snapshot s) => (_x, _y, _z) = (s.X, s.Y, s.Z);
```

## Sources

- DotNetTutorials, Memento Design Pattern in C#:
  https://dotnettutorials.net/lesson/memento-design-pattern/
- Microsoft Learn, `System.Text.Json` overview and performance:
  https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/overview
- Microsoft Learn, Records (C#):
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record
- Microsoft Learn, `System.Object.MemberwiseClone`:
  https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone

Verified 2026-06-20.
