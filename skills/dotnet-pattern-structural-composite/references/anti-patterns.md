# Composite: Anti-patterns

Each entry: the symptom, WRONG code, why it fails in C#/.NET, and the FIX.

## 1. Client branches on node type instead of calling the shared operation

**Symptom:** Client code is full of `is Folder` / `is File` checks and casts to do work the
Component should encapsulate. Adding a new node kind means editing every such site.

**WRONG:**

```csharp
long ComputeSize(FileSystemNode node)
{
    // The client re-implements the recursion the Composite should own.
    if (node is FileNode f)
        return f.RawSize;
    if (node is FolderNode folder)
        return folder.Children.Sum(ComputeSize);
    throw new InvalidOperationException("unknown node");
}
```

**Why it fails:** This defeats the entire point of Composite — uniform treatment. Every new
node type forces a new branch here (and in every other operation), and forgetting one is a
runtime `InvalidOperationException`. The type system gives you no help.

**FIX:** Put the operation on the Component as a polymorphic member; the Composite recurses.

```csharp
public abstract class FileSystemNode { public abstract long Size { get; } }
public sealed class FileNode : FileSystemNode { public override long Size => _size; /* ... */ }
public sealed class FolderNode : FileSystemNode
{
    private readonly List<FileSystemNode> _children = [];
    public override long Size => _children.Sum(c => c.Size); // recursion lives here
}

long total = root.Size; // client calls ONE member, no branching
```

## 2. Exposing the Composite's mutable child list directly

**Symptom:** Callers mutate the tree by reaching into a public `List<T>`, bypassing your
`Add`/`Remove` and any invariants (cycle checks, parent pointers, cache invalidation).

**WRONG:**

```csharp
public sealed class FolderNode
{
    public List<FileSystemNode> Children { get; } = []; // anyone can .Add/.Clear/.Insert
}

folder.Children.Clear(); // silently wipes the subtree, skipping all your logic
```

**Why it fails:** A public `List<T>` hands out full mutation rights. You can no longer enforce
invariants, raise change events, or maintain a cached aggregate, because mutations do not go
through your methods.

**FIX:** Expose `IReadOnlyList<T>` for reading and keep mutation behind controlled methods.

```csharp
public sealed class FolderNode
{
    private readonly List<FileSystemNode> _children = [];
    public IReadOnlyList<FileSystemNode> Children => _children;

    public void Add(FileSystemNode child)
    {
        _children.Add(child);
        // invariants / events / cache-invalidation can run here
    }
}
```

## 3. Transparent composite whose leaf silently no-ops `Add`

**Symptom:** Calling `Add` on a leaf appears to succeed but nothing is stored; the bug
surfaces far away as "the child I added isn't there."

**WRONG:**

```csharp
public abstract class Graphic
{
    public abstract void Draw();
    public virtual void Add(Graphic child) { /* leaf: do nothing */ }  // silent no-op
}

public sealed class Dot : Graphic { public override void Draw() => Console.WriteLine("Dot"); }

Graphic leaf = new Dot();
leaf.Add(new Dot());  // looks fine, does nothing — the child vanishes
```

**Why it fails:** A no-op hides a programming error. The caller believes a child was added.
There is no exception, no log, no compile error — the failure is invisible until something
downstream is wrong.

**FIX:** If you choose transparent, make the leaf FAIL LOUDLY; better still, choose the safe
variant so the call cannot compile.

```csharp
// Transparent, but loud:
public virtual void Add(Graphic child) =>
    throw new NotSupportedException($"{GetType().Name} is a leaf and cannot have children.");

// Or safe variant: Add lives only on the composite, so leaf.Add(...) is a COMPILE error.
```

## 4. Choosing transparent composite by default and inheriting meaningless API

**Symptom:** Every leaf type carries `Add`/`Remove`/`GetChild` it cannot honor, polluting
its public surface and IntelliSense, just so the client never casts.

**WRONG:**

```csharp
// Transparent picked reflexively: hundreds of leaf types now expose Add/Remove that throw.
public abstract class UiElement
{
    public abstract void Render();
    public virtual void Add(UiElement child) => throw new NotSupportedException();
    public virtual void Remove(UiElement child) => throw new NotSupportedException();
}
```

**Why it fails:** Transparency trades type safety for uniformity. If clients only ever *read*
the tree, you paid that cost for nothing — every leaf advertises child-management it will
reject at runtime. The compiler can no longer stop `button.Add(panel)`.

**FIX:** Default to the **safe** variant; reach for transparent only when callers genuinely
need to treat any node uniformly *including* child management.

```csharp
public abstract class UiElement { public abstract void Render(); }   // shared op only
public sealed class Button : UiElement { public override void Render() { /* ... */ } }
public sealed class Panel : UiElement                                 // composite
{
    private readonly List<UiElement> _children = [];
    public void Add(UiElement child) => _children.Add(child);         // only here
    public override void Render() { foreach (var c in _children) c.Render(); }
}
```

## 5. Recursing without cycle protection when the tree can become a graph

**Symptom:** Adding a node as a descendant of itself (or wiring parent pointers wrong) makes
`Size`/`Render`/traversal recurse forever and crash with `StackOverflowException`.

**WRONG:**

```csharp
public sealed class FolderNode
{
    private readonly List<FolderNode> _children = [];
    public void Add(FolderNode child) => _children.Add(child); // no ancestor check
    public long Count => 1 + _children.Sum(c => c.Count);
}

var a = new FolderNode();
a.Add(a);              // a contains itself
_ = a.Count;           // infinite recursion -> StackOverflowException (uncatchable)
```

**Why it fails:** Composite assumes a tree (acyclic). A cycle turns the recursive operation
into an infinite loop. `StackOverflowException` cannot be caught — it kills the process.

**FIX:** Reject cycles when adding (check ancestry), or guard traversal with a visited set.

```csharp
public sealed class FolderNode
{
    private readonly List<FolderNode> _children = [];
    public FolderNode? Parent { get; private set; }

    public void Add(FolderNode child)
    {
        for (var n = this; n is not null; n = n.Parent)
            if (ReferenceEquals(n, child))
                throw new InvalidOperationException("Adding this child would create a cycle.");
        child.Parent = this;
        _children.Add(child);
    }
}
```

## 6. Using Composite for a flat, single-level collection

**Symptom:** A base type, a Leaf, and a Composite are introduced for data that never nests —
ceremony with no part-whole benefit.

**WRONG:**

```csharp
// "Order" only ever holds line items; there is no nesting, ever.
public abstract class OrderComponent { public abstract decimal Total(); }
public sealed class LineItem : OrderComponent { public override decimal Total() => _price; }
public sealed class Order : OrderComponent     // a "composite" that is really just a list
{
    private readonly List<OrderComponent> _items = [];
    public override decimal Total() => _items.Sum(i => i.Total());
}
```

**Why it fails:** Composite earns its keep when nesting is arbitrary and clients must treat a
node and a subtree alike. A single, flat level gains nothing from the extra abstraction — it
just adds indirection and a base type nobody needs.

**FIX:** Use a plain collection.

```csharp
public sealed record LineItem(string Name, decimal Price);

public sealed class Order
{
    private readonly List<LineItem> _items = [];
    public void Add(LineItem item) => _items.Add(item);
    public decimal Total() => _items.Sum(i => i.Price);
}
```

## 7. Confusing Composite with Decorator (wrapping one vs aggregating many)

**Symptom:** A "Composite" is built to add behavior around a single inner object — that is a
Decorator, and modeling it as a Composite over-generalizes.

**WRONG:**

```csharp
// Goal: add a border around ONE widget. This is Decorator, not Composite.
public sealed class BorderComposite : Widget
{
    private readonly List<Widget> _children = [];   // but there is only ever one!
    public void Add(Widget w) => _children.Add(w);
    public override void Render()
    {
        Console.Write("[");
        foreach (var c in _children) c.Render();    // a "collection" of exactly one
        Console.Write("]");
    }
}
```

**Why it fails:** Decorator wraps exactly one component to add a responsibility; Composite
aggregates many into a tree. Forcing a single-wrap relationship into a child list invites
callers to add a second child the design never intended to support.

**FIX:** Use Decorator — hold a single inner Component, not a list.

```csharp
public sealed class BorderDecorator(Widget inner) : Widget
{
    public override void Render()
    {
        Console.Write("[");
        inner.Render();        // exactly ONE wrapped component
        Console.Write("]");
    }
}
```

See `dotnet-pattern-structural-decorator` for the full Decorator treatment.

## Sources

- DotNetTutorials, Composite Design Pattern in C#:
  https://dotnettutorials.net/lesson/composite-design-pattern/
- Microsoft Learn, `System.Collections.Generic.IReadOnlyList-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist-1
- Microsoft Learn, `System.IO.DirectoryInfo`:
  https://learn.microsoft.com/dotnet/api/system.io.directoryinfo
- Microsoft Learn, `System.StackOverflowException`:
  https://learn.microsoft.com/dotnet/api/system.stackoverflowexception
- Microsoft Learn, `System.NotSupportedException`:
  https://learn.microsoft.com/dotnet/api/system.notsupportedexception

Verified 2026-06-20.
