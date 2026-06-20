# Composite: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.

## Example 1: Classic GoF Composite — file system, recursion over the tree

Component/Leaf/Composite/Client with a recursive `Size` and tree `Print`. This is the
textbook transparent-free shape where the Composite owns child management.

```csharp
namespace CompositeDemo.FileSystem;

public abstract class FileSystemNode(string name)
{
    public string Name { get; } = name;
    public abstract long Size { get; }
    public abstract void Print(string indent = "");
}

public sealed class FileNode(string name, long size) : FileSystemNode(name)
{
    public override long Size => size;                       // Leaf answers directly
    public override void Print(string indent = "") =>
        Console.WriteLine($"{indent}- {Name} ({Size} bytes)");
}

public sealed class FolderNode(string name) : FileSystemNode(name)
{
    private readonly List<FileSystemNode> _children = [];

    public FolderNode Add(FileSystemNode child)
    {
        _children.Add(child);
        return this;                                         // fluent for building trees
    }

    public override long Size => _children.Sum(c => c.Size); // Composite recurses

    public override void Print(string indent = "")
    {
        Console.WriteLine($"{indent}+ {Name}/ ({Size} bytes)");
        foreach (var c in _children)
            c.Print(indent + "  ");
    }
}

public static class Program
{
    public static void Main()
    {
        var root = new FolderNode("root")
            .Add(new FileNode("readme.txt", 100))
            .Add(new FolderNode("src")
                .Add(new FileNode("Program.cs", 250))
                .Add(new FileNode("Util.cs", 150)));

        root.Print();
        Console.WriteLine($"Total: {root.Size} bytes");
    }
}

// Expected output:
// + root/ (500 bytes)
//   - readme.txt (100 bytes)
//   + src/ (400 bytes)
//     - Program.cs (250 bytes)
//     - Util.cs (150 bytes)
// Total: 500 bytes
```

## Example 2: Transparent vs safe composite — the trade-off, side by side

The same `Picture`/`Dot` graphic, modeled both ways. The transparent leaf inherits `Add`
and throws at runtime; the safe leaf has no `Add` at all (the commented line would not
compile). This demonstrates the uniformity-vs-type-safety choice concretely.

```csharp
namespace CompositeDemo.TransparentVsSafe;

// ---- Transparent: child ops on Component (uniform, unsafe on leaves) ----
public abstract class TGraphic
{
    public abstract void Draw(string indent = "");
    public virtual void Add(TGraphic child) =>
        throw new NotSupportedException("Leaf cannot have children.");
}

public sealed class TDot : TGraphic
{
    public override void Draw(string indent = "") => Console.WriteLine($"{indent}Dot");
}

public sealed class TPicture : TGraphic
{
    private readonly List<TGraphic> _children = [];
    public override void Add(TGraphic child) => _children.Add(child);
    public override void Draw(string indent = "")
    {
        Console.WriteLine($"{indent}Picture[");
        foreach (var c in _children) c.Draw(indent + "  ");
        Console.WriteLine($"{indent}]");
    }
}

// ---- Safe: child ops only on Composite (type-safe, not uniform) ----
public abstract class SGraphic
{
    public abstract void Draw(string indent = "");
}

public sealed class SDot : SGraphic
{
    public override void Draw(string indent = "") => Console.WriteLine($"{indent}Dot");
}

public sealed class SPicture : SGraphic
{
    private readonly List<SGraphic> _children = [];
    public void Add(SGraphic child) => _children.Add(child);   // only on the composite
    public override void Draw(string indent = "")
    {
        Console.WriteLine($"{indent}Picture[");
        foreach (var c in _children) c.Draw(indent + "  ");
        Console.WriteLine($"{indent}]");
    }
}

public static class Program
{
    public static void Main()
    {
        // Transparent: one type everywhere; adding to a leaf compiles but throws.
        var tPic = new TPicture();
        tPic.Add(new TDot());
        tPic.Draw();

        TGraphic leaf = new TDot();
        try { leaf.Add(new TDot()); }
        catch (NotSupportedException ex) { Console.WriteLine($"Transparent leaf: {ex.Message}"); }

        // Safe: leaf has no Add. The next line would be a COMPILE error:
        //   ((SGraphic)new SDot()).Add(new SDot());   // 'SGraphic' has no 'Add'
        var sPic = new SPicture();
        sPic.Add(new SDot());
        sPic.Draw();
        Console.WriteLine("Safe leaf: no Add method exists (compile-time safety).");
    }
}

// Expected output:
// Picture[
//   Dot
// ]
// Transparent leaf: Leaf cannot have children.
// Picture[
//   Dot
// ]
// Safe leaf: no Add method exists (compile-time safety).
```

## Example 3: Idiomatic .NET — records + pattern matching over an expression tree

A closed `record` hierarchy is a Composite where the recursive operation lives in a
`switch` expression instead of a virtual method. Records give value equality and concise
construction; sealing the subtypes makes the `switch` exhaustive.

```csharp
namespace CompositeDemo.Expressions;

public abstract record Expr;
public sealed record Num(double Value) : Expr;        // Leaf
public sealed record Neg(Expr Operand) : Expr;        // Composite (one child)
public sealed record Add(Expr Left, Expr Right) : Expr;  // Composite
public sealed record Mul(Expr Left, Expr Right) : Expr;  // Composite

public static class Eval
{
    public static double Of(Expr e) => e switch
    {
        Num n             => n.Value,
        Neg(var x)        => -Of(x),
        Add(var l, var r) => Of(l) + Of(r),          // recurse into subtrees
        Mul(var l, var r) => Of(l) * Of(r),
        _ => throw new ArgumentOutOfRangeException(nameof(e))
    };

    public static string Show(Expr e) => e switch
    {
        Num n             => n.Value.ToString(),
        Neg(var x)        => $"-({Show(x)})",
        Add(var l, var r) => $"({Show(l)} + {Show(r)})",
        Mul(var l, var r) => $"({Show(l)} * {Show(r)})",
        _ => "?"
    };
}

public static class Program
{
    public static void Main()
    {
        // 2 + (3 * 4)
        Expr tree = new Add(new Num(2), new Mul(new Num(3), new Num(4)));
        Console.WriteLine($"{Eval.Show(tree)} = {Eval.Of(tree)}");

        // Records compare by value: identical trees are equal.
        Expr a = new Add(new Num(1), new Num(2));
        Expr b = new Add(new Num(1), new Num(2));
        Console.WriteLine($"structural equality: {a == b}");
    }
}

// Expected output:
// (2 + (3 * 4)) = 14
// structural equality: True
```

## Example 4: Idiomatic .NET — IEnumerable<T> traversal + LINQ over the whole tree

The Component implements `IEnumerable<Node>`, so the entire tree is walkable with `foreach`,
LINQ, and collection expressions. `yield return` flattens it lazily in pre-order. Children
are exposed as `IReadOnlyList<Node>` so callers cannot mutate the tree's internals.

```csharp
using System.Collections;

namespace CompositeDemo.Enumerable;

public abstract class Node(string name) : IEnumerable<Node>
{
    public string Name { get; } = name;
    public abstract IEnumerator<Node> GetEnumerator();
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}

public sealed class Item(string name, int weight) : Node(name)
{
    public int Weight { get; } = weight;
    public override IEnumerator<Node> GetEnumerator() { yield return this; }
}

public sealed class Group(string name) : Node(name)
{
    private readonly List<Node> _children = [];
    public IReadOnlyList<Node> Children => _children;          // no leaking the List
    public Group Add(Node child) { _children.Add(child); return this; }

    public override IEnumerator<Node> GetEnumerator()
    {
        yield return this;                                     // pre-order: self first
        foreach (var child in _children)
            foreach (var descendant in child)                 // recurse via child enumerator
                yield return descendant;
    }
}

public static class Program
{
    public static void Main()
    {
        var root = new Group("cart")
            .Add(new Item("pen", 5))
            .Add(new Group("box")
                .Add(new Item("ink", 12))
                .Add(new Item("paper", 30)));

        // LINQ runs over the WHOLE tree because the root is IEnumerable<Node>.
        int totalWeight = root.OfType<Item>().Sum(i => i.Weight);
        int itemCount   = root.OfType<Item>().Count();
        int groupCount  = root.OfType<Group>().Count();

        Console.WriteLine($"Items: {itemCount}, Groups: {groupCount}, Weight: {totalWeight}");

        foreach (var node in root)
            Console.WriteLine(node is Item it ? $"  item {it.Name} ({it.Weight})"
                                              : $"group {node.Name}");
    }
}

// Expected output:
// Items: 3, Groups: 2, Weight: 47
// group cart
//   item pen (5)
// group box
//   item ink (12)
//   item paper (30)
```

## Sources

- DotNetTutorials, Composite Design Pattern in C#:
  https://dotnettutorials.net/lesson/composite-design-pattern/
- Microsoft Learn, `System.Xml.Linq.XElement`:
  https://learn.microsoft.com/dotnet/api/system.xml.linq.xelement
- Microsoft Learn, `System.Collections.Generic.IEnumerable-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1
- Microsoft Learn, `yield` statement:
  https://learn.microsoft.com/dotnet/csharp/language-reference/statements/yield
- Microsoft Learn, Pattern matching — `switch` expression:
  https://learn.microsoft.com/dotnet/csharp/language-reference/operators/switch-expression
- Microsoft Learn, Records:
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record

Verified 2026-06-20.
