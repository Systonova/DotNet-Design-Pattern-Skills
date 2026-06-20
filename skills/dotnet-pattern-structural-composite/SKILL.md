---
name: dotnet-pattern-structural-composite
description: >
  Use when you need to treat a single object and a group/tree of objects the same
  way, e.g. "I have a tree of items where some contain others and I want to run one
  operation over the whole thing" or "I want folders and files (or groups and items)
  to share one interface so callers don't special-case leaves vs containers".
  Prevents the client code from being littered with "is this a leaf or a container?"
  type checks and casts, and prevents confusing Composite (part-whole tree) with
  Decorator (one wrapped object) or Chain of Responsibility (a linear list).
  Covers the Composite pattern (Component/Leaf/Composite/Client), recursion over the
  tree, transparent vs safe composite and the uniformity-vs-type-safety trade-off,
  and the idiomatic .NET form using IEnumerable<T> traversal and records for nodes.
  Targets C# 13 / .NET 10.
  Keywords: composite pattern, tree structure, part-whole hierarchy, object tree,
  folder and file, group and item, recursive structure, treat leaf and container
  uniformly, transparent composite, safe composite, IEnumerable traversal, render
  tree, control tree, how do I run one operation over a whole tree of objects,
  how do I model nested groups that contain items.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Composite Design Pattern

Compose objects into tree structures to represent part-whole hierarchies; Composite
lets clients treat individual objects (leaves) and compositions of objects uniformly.

## Quick Reference

| GoF role  | C# construct                                                          |
| --------- | -------------------------------------------------------------------- |
| Component | `abstract class FileSystemNode` / `interface IGraphic`               |
| Leaf      | `sealed class File : FileSystemNode` (no children)                    |
| Composite | `sealed class Folder : FileSystemNode` (holds child Components)       |
| Client    | Code that calls one operation on a Component, leaf or composite alike |

| Use when                                                          | Avoid when                                                  |
| ----------------------------------------------------------------- | ----------------------------------------------------------- |
| The data is naturally a tree / part-whole hierarchy               | The structure is flat — a `List<T>` is simpler              |
| Clients should treat leaves and containers the same way           | Leaves and containers have genuinely different client APIs  |
| An operation must recurse over the whole structure (size, render) | There is only ever one level of nesting                     |
| Nesting depth is arbitrary and decided at runtime                 | Depth is fixed and small (just use distinct typed fields)   |

## Decision Tree

```
Should I use Composite here?
|
+-- Is my data a tree / nested part-whole hierarchy (things contain like things)?
|     NO  -> a flat collection (List<T>) or a single object is enough. Stop.
|     YES -> continue
|
+-- Do clients want to perform the SAME operation on a single item and a group?
|     NO  -> if leaf and group need different client code, Composite buys little.
|     YES -> continue
|
+-- Do I need child-management (Add/Remove) on the same handle clients hold?
      YES -> transparent composite: child ops on Component (uniform, but unsafe on leaves).
      NO  -> safe composite: child ops only on Composite (type-safe, but not uniform).
```

```
Composite vs its siblings?
|
+-- One object WRAPPING one object to add behavior?      -> Decorator (not Composite).
+-- A LINEAR chain passing a request along until handled? -> Chain of Responsibility.
+-- A TREE of many objects treated as one?                -> Composite (this skill).
```

The giveaway for Composite: a Composite holds a collection of Components, and its own
operations are implemented by delegating to (recursing into) its children.

## Structure

- **Component** -> `abstract class` or `interface`: declares the operation(s) common to
  leaves and composites (e.g. `Render()`, `Size`). In the transparent variant it also
  declares `Add`/`Remove`/`GetChild`.
- **Leaf** -> a `sealed class` with no children; implements the operation directly.
- **Composite** -> a `sealed class` that stores child Components (`List<Component>`),
  implements the operation by iterating and recursing into children, and provides
  child-management methods.
- **Client** -> manipulates objects through the Component type and never branches on
  whether a node is a leaf or a composite.

## Patterns

### 1. Classic GoF Composite (file system, recursion over the tree)

The Composite's `Size` recurses: it sums the `Size` of every child, leaf or folder.

```csharp
public abstract class FileSystemNode(string name)
{
    public string Name { get; } = name;
    public abstract long Size { get; }          // common operation
    public abstract void Print(string indent);
}

public sealed class FileNode(string name, long size) : FileSystemNode(name)
{
    public override long Size => size;           // Leaf: answers directly
    public override void Print(string indent) =>
        Console.WriteLine($"{indent}- {Name} ({Size} bytes)");
}

public sealed class FolderNode(string name) : FileSystemNode(name)
{
    private readonly List<FileSystemNode> _children = [];

    public void Add(FileSystemNode child) => _children.Add(child);
    public void Remove(FileSystemNode child) => _children.Remove(child);

    // Composite: recurse into children and aggregate.
    public override long Size => _children.Sum(c => c.Size);

    public override void Print(string indent)
    {
        Console.WriteLine($"{indent}+ {Name}/ ({Size} bytes)");
        foreach (var c in _children)
            c.Print(indent + "  ");
    }
}
```

```csharp
var root = new FolderNode("root");
root.Add(new FileNode("a.txt", 100));
var sub = new FolderNode("sub");
sub.Add(new FileNode("b.txt", 250));
root.Add(sub);

Console.WriteLine(root.Size);   // 350  (recursion summed every leaf)
```

### 2. Transparent composite (child ops on Component — uniform but unsafe)

In the transparent variant, `Add`/`Remove`/`GetChild` live on `Component`, so the client
holds ONE type for every node and never casts. The cost: a Leaf inherits child-management
methods it cannot honor, so they must fail at runtime.

```csharp
public abstract class Graphic
{
    public abstract void Draw();

    // Child management on the Component => transparent (uniform) but unsafe on leaves.
    public virtual void Add(Graphic child) =>
        throw new NotSupportedException("Leaf cannot have children.");
    public virtual void Remove(Graphic child) =>
        throw new NotSupportedException("Leaf cannot have children.");
}

public sealed class Dot : Graphic   // Leaf: Add/Remove inherited but throw
{
    public override void Draw() => Console.WriteLine("Dot");
}

public sealed class Picture : Graphic
{
    private readonly List<Graphic> _children = [];
    public override void Add(Graphic child) => _children.Add(child);
    public override void Remove(Graphic child) => _children.Remove(child);
    public override void Draw()
    {
        foreach (var c in _children) c.Draw();
    }
}
```

### 3. Safe composite (child ops only on Composite — type-safe but not uniform)

In the safe variant, `Component` declares ONLY the shared operation; child-management
lives on `Composite`. A Leaf has no `Add` to misuse, so it is compile-time safe — but the
client must know it holds a `Picture` (and cast/check) before adding children.

```csharp
public abstract class Graphic
{
    public abstract void Draw();                 // ONLY the shared operation
}

public sealed class Dot : Graphic                // Leaf: no child API at all
{
    public override void Draw() => Console.WriteLine("Dot");
}

public sealed class Picture : Graphic
{
    private readonly List<Graphic> _children = [];
    public void Add(Graphic child) => _children.Add(child);   // only on Composite
    public void Remove(Graphic child) => _children.Remove(child);
    public override void Draw()
    {
        foreach (var c in _children) c.Draw();
    }
}
```

**The trade-off (GoF's central Composite tension):** transparent maximizes *uniformity*
(every node is one type, no casts) at the cost of *type safety* (leaves expose child
methods that fail). Safe maximizes *type safety* at the cost of *uniformity* (clients must
distinguish composites to add children). ALWAYS prefer **safe** when callers build the tree
and need compile-time guarantees; choose **transparent** only when truly uniform handling
across the whole tree outweighs the runtime risk.

### 4. Idiomatic .NET: records for nodes + closed hierarchy with pattern matching

A `record` hierarchy gives concise, value-comparable nodes. Sealing the base to a known set
of subtypes lets a `switch` expression handle each node exhaustively — a safe, allocation-light
alternative to virtual dispatch when the operation lives outside the node.

```csharp
public abstract record Expr;
public sealed record Num(double Value) : Expr;
public sealed record Add(Expr Left, Expr Right) : Expr;   // Composite node
public sealed record Mul(Expr Left, Expr Right) : Expr;   // Composite node

public static class Evaluator
{
    public static double Eval(Expr e) => e switch
    {
        Num n      => n.Value,
        Add(var l, var r) => Eval(l) + Eval(r),  // recurse into the tree
        Mul(var l, var r) => Eval(l) * Eval(r),
        _ => throw new ArgumentOutOfRangeException(nameof(e))
    };
}
// Eval(new Add(new Num(2), new Mul(new Num(3), new Num(4)))) == 14
```

### 5. Idiomatic .NET: implement `IEnumerable<T>` for traversal

Make the Composite enumerable so callers traverse the whole tree with `foreach`, LINQ, and
collection expressions. `yield return` flattens the tree lazily; leaves yield themselves.

```csharp
public abstract class Node : IEnumerable<Node>
{
    public abstract IEnumerator<Node> GetEnumerator();
    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() =>
        GetEnumerator();
}

public sealed class Leaf(string name) : Node
{
    public string Name { get; } = name;
    public override IEnumerator<Node> GetEnumerator() { yield return this; }
}

public sealed class Branch : Node
{
    private readonly List<Node> _children = [];
    public void Add(Node child) => _children.Add(child);

    public override IEnumerator<Node> GetEnumerator()
    {
        yield return this;                       // pre-order: self first
        foreach (var child in _children)
            foreach (var descendant in child)    // recurse via the child's enumerator
                yield return descendant;
    }
}
// var leaves = root.OfType<Leaf>().Count();  // LINQ over the whole tree, for free
```

## .NET in the wild

- **UI control trees**: `System.Windows.Forms.Control.Controls`, WPF
  `Panel.Children`/`Visual` tree, and .NET MAUI `Layout.Children` — a `Control`/`View` is a
  Component; containers compose children and recurse for layout/render. Textbook Composite.
- **`System.Xml.Linq`**: `XNode` is the Component; `XElement` (a Composite) holds child
  `XNode`s while `XText`/`XComment` are leaves. `XElement.Descendants()` is the tree traversal.
- **File system**: `FileSystemInfo` is the Component, with `DirectoryInfo` (Composite, has
  `GetFileSystemInfos()`) and `FileInfo` (leaf). `Directory.EnumerateFiles(..., recursive)`
  walks the tree.
- **LINQ Expression trees** (`System.Linq.Expressions`): `Expression` is the Component;
  `BinaryExpression`, `MethodCallExpression` etc. compose child expressions into a tree that
  `ExpressionVisitor` recurses over (Composite + Visitor together).
- **Razor / Blazor render tree**: `RenderTreeBuilder` builds a tree of `RenderTreeFrame`
  nodes; components nest components, and rendering recurses down the tree.

## Anti-patterns (summary)

- NEVER make the client branch on node type (`if (node is Folder f) ...`) to perform the
  shared operation — that defeats the whole point. Put the operation on the Component.
- NEVER expose the Composite's internal child `List<T>` directly; return `IReadOnlyList<T>`
  so callers cannot mutate the tree behind your back.
- NEVER pick **transparent** composite without a plan for the leaf's inherited `Add`/`Remove`
  — silently no-op'ing them hides bugs; throwing `NotSupportedException` is the lesser evil.
- NEVER recurse without guarding against cycles when the tree can be wired into a graph; a
  child added as its own ancestor causes infinite recursion / `StackOverflowException`.
- NEVER use Composite for a flat, single-level list — it adds a base type and ceremony for
  no part-whole benefit.
- NEVER confuse Composite with Decorator: Decorator wraps exactly ONE component to add
  behavior; Composite aggregates MANY components into a tree.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-structural-decorator` — wraps a single component to add behavior; often
  confused with Composite (which aggregates many into a tree).
- `dotnet-pattern-behavioral-iterator` — how `IEnumerable<T>`/`yield` traverses the tree a
  Composite builds.
- `dotnet-pattern-behavioral-visitor` — adds new operations over a Composite tree without
  changing the node classes.
- `dotnet-pattern-core-overview` — the catalog and how the structural patterns relate.

## Sources

- DotNetTutorials, Composite Design Pattern in C#:
  https://dotnettutorials.net/lesson/composite-design-pattern/
- Microsoft Learn, `System.Xml.Linq.XElement`:
  https://learn.microsoft.com/dotnet/api/system.xml.linq.xelement
- Microsoft Learn, `System.IO.DirectoryInfo`:
  https://learn.microsoft.com/dotnet/api/system.io.directoryinfo
- Microsoft Learn, `System.Collections.Generic.IEnumerable-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1
- Microsoft Learn, `yield` statement:
  https://learn.microsoft.com/dotnet/csharp/language-reference/statements/yield

Verified 2026-06-20.
