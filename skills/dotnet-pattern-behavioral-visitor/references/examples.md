# Visitor: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.

## Example 1: Classic GoF Visitor — double dispatch over a shape structure

Visitor/ConcreteVisitor/Element/ConcreteElement/ObjectStructure. Two operations (area and a
description) are two ConcreteVisitors over the SAME shape classes, which never change. Watch
the double dispatch: `shape.Accept(v)` then `v.Visit(this)`.

```csharp
namespace VisitorDemo.Shapes;

public interface IShapeVisitor
{
    void Visit(Circle circle);
    void Visit(Rectangle rectangle);
    void Visit(Triangle triangle);
}

public interface IShape
{
    void Accept(IShapeVisitor visitor);     // first dispatch (virtual on the element)
}

public sealed class Circle(double radius) : IShape
{
    public double Radius { get; } = radius;
    public void Accept(IShapeVisitor v) => v.Visit(this);   // second dispatch (overload)
}

public sealed class Rectangle(double width, double height) : IShape
{
    public double Width { get; } = width;
    public double Height { get; } = height;
    public void Accept(IShapeVisitor v) => v.Visit(this);
}

public sealed class Triangle(double baseLen, double height) : IShape
{
    public double Base { get; } = baseLen;
    public double Height { get; } = height;
    public void Accept(IShapeVisitor v) => v.Visit(this);
}

// ConcreteVisitor 1: accumulate total area across the whole structure.
public sealed class AreaVisitor : IShapeVisitor
{
    public double Total { get; private set; }
    public void Visit(Circle c)    => Total += Math.PI * c.Radius * c.Radius;
    public void Visit(Rectangle r) => Total += r.Width * r.Height;
    public void Visit(Triangle t)  => Total += 0.5 * t.Base * t.Height;
}

// ConcreteVisitor 2: a NEW operation, added without touching any shape class.
public sealed class DescribeVisitor : IShapeVisitor
{
    public void Visit(Circle c)    => Console.WriteLine($"Circle r={c.Radius}");
    public void Visit(Rectangle r) => Console.WriteLine($"Rectangle {r.Width}x{r.Height}");
    public void Visit(Triangle t)  => Console.WriteLine($"Triangle b={t.Base} h={t.Height}");
}

public static class Program
{
    public static void Main()
    {
        // ObjectStructure: the collection that drives Accept over each element.
        IShape[] shapes = [new Circle(2), new Rectangle(3, 4), new Triangle(6, 2)];

        var describe = new DescribeVisitor();
        foreach (var s in shapes) s.Accept(describe);

        var area = new AreaVisitor();
        foreach (var s in shapes) s.Accept(area);
        Console.WriteLine($"Total area = {area.Total:F4}");
    }
}

// Expected output:
// Circle r=2
// Rectangle 3x4
// Triangle b=6 h=2
// Total area = 30.5664
```

## Example 2: Generic result-returning Visitor over an expression AST

`IExprVisitor<TResult>` returns a value, so visitors stay pure and recurse naturally for tree
nodes (`Accept(this)` on children). Eval and Print are two operations; the node classes
(Number/Add/Mul) are stable and untouched by adding either operation.

```csharp
namespace VisitorDemo.Ast;

public interface IExprVisitor<out TResult>
{
    TResult Visit(Number n);
    TResult Visit(Add a);
    TResult Visit(Mul m);
}

public interface IExpr
{
    TResult Accept<TResult>(IExprVisitor<TResult> visitor);
}

public sealed class Number(double value) : IExpr
{
    public double Value { get; } = value;
    public TResult Accept<TResult>(IExprVisitor<TResult> v) => v.Visit(this);
}

public sealed class Add(IExpr left, IExpr right) : IExpr
{
    public IExpr Left { get; } = left;
    public IExpr Right { get; } = right;
    public TResult Accept<TResult>(IExprVisitor<TResult> v) => v.Visit(this);
}

public sealed class Mul(IExpr left, IExpr right) : IExpr
{
    public IExpr Left { get; } = left;
    public IExpr Right { get; } = right;
    public TResult Accept<TResult>(IExprVisitor<TResult> v) => v.Visit(this);
}

public sealed class EvalVisitor : IExprVisitor<double>
{
    public double Visit(Number n) => n.Value;
    public double Visit(Add a)    => a.Left.Accept(this) + a.Right.Accept(this);
    public double Visit(Mul m)    => m.Left.Accept(this) * m.Right.Accept(this);
}

public sealed class PrintVisitor : IExprVisitor<string>   // a NEW operation, new class only
{
    public string Visit(Number n) => n.Value.ToString();
    public string Visit(Add a)    => $"({a.Left.Accept(this)} + {a.Right.Accept(this)})";
    public string Visit(Mul m)    => $"({m.Left.Accept(this)} * {m.Right.Accept(this)})";
}

public static class Program
{
    public static void Main()
    {
        // 2 + (3 * 4)
        IExpr tree = new Add(new Number(2), new Mul(new Number(3), new Number(4)));

        string text  = tree.Accept(new PrintVisitor());
        double value = tree.Accept(new EvalVisitor());

        Console.WriteLine($"{text} = {value}");
    }
}

// Expected output:
// (2 + (3 * 4)) = 14
```

## Example 3: Idiomatic .NET alternative — sealed records + `switch` expression

The SAME AST as Example 2, but as a sealed `record` hierarchy with operations as `switch`
expressions. No `IExpr.Accept`, no visitor interface, no per-element overloads. For a sealed
hierarchy with a handful of operations, this is the idiomatic .NET choice. Note the asymmetry
is identical to Visitor's: adding an operation is one new method; adding a node type edits
every switch.

```csharp
namespace VisitorDemo.SwitchAlternative;

public abstract record Expr;
public sealed record Number(double Value) : Expr;
public sealed record Add(Expr Left, Expr Right) : Expr;
public sealed record Mul(Expr Left, Expr Right) : Expr;

public static class Ops
{
    public static double Eval(Expr e) => e switch
    {
        Number n          => n.Value,
        Add(var l, var r) => Eval(l) + Eval(r),
        Mul(var l, var r) => Eval(l) * Eval(r),
        _ => throw new ArgumentOutOfRangeException(nameof(e))
    };

    public static string Print(Expr e) => e switch   // new operation = new method, no plumbing
    {
        Number n          => n.Value.ToString(),
        Add(var l, var r) => $"({Print(l)} + {Print(r)})",
        Mul(var l, var r) => $"({Print(l)} * {Print(r)})",
        _ => "?"
    };
}

public static class Program
{
    public static void Main()
    {
        Expr tree = new Add(new Number(2), new Mul(new Number(3), new Number(4)));
        Console.WriteLine($"{Ops.Print(tree)} = {Ops.Eval(tree)}");

        // Records compare by value: identical trees are equal.
        Expr a = new Add(new Number(1), new Number(2));
        Expr b = new Add(new Number(1), new Number(2));
        Console.WriteLine($"structural equality: {a == b}");
    }
}

// Expected output:
// (2 + (3 * 4)) = 14
// structural equality: True
```

## Example 4: Visitor over a Composite tree (ObjectStructure that recurses)

The ObjectStructure is a file-system Composite. A single visitor sweeps the whole tree: the
composite node's `Accept` calls `visitor.Visit(this)`, and the visitor recurses into children.
This shows Visitor + Composite together and a stateful visitor (running totals).

```csharp
namespace VisitorDemo.FileSystemVisitor;

public interface IFsVisitor
{
    void Visit(FileNode file);
    void Visit(FolderNode folder);
}

public interface IFsNode
{
    string Name { get; }
    void Accept(IFsVisitor visitor);
}

public sealed class FileNode(string name, long size) : IFsNode
{
    public string Name { get; } = name;
    public long Size { get; } = size;
    public void Accept(IFsVisitor v) => v.Visit(this);
}

public sealed class FolderNode(string name) : IFsNode
{
    private readonly List<IFsNode> _children = [];
    public string Name { get; } = name;
    public IReadOnlyList<IFsNode> Children => _children;
    public FolderNode Add(IFsNode child) { _children.Add(child); return this; }
    public void Accept(IFsVisitor v) => v.Visit(this);
}

// Stateful visitor: counts files/folders and sums sizes; recurses through folders.
public sealed class StatsVisitor : IFsVisitor
{
    public int Files { get; private set; }
    public int Folders { get; private set; }
    public long TotalSize { get; private set; }

    public void Visit(FileNode file)
    {
        Files++;
        TotalSize += file.Size;
    }

    public void Visit(FolderNode folder)
    {
        Folders++;
        foreach (var child in folder.Children)
            child.Accept(this);          // recurse: the visitor drives the traversal
    }
}

public static class Program
{
    public static void Main()
    {
        IFsNode root = new FolderNode("root")
            .Add(new FileNode("readme.txt", 100))
            .Add(new FolderNode("src")
                .Add(new FileNode("Program.cs", 250))
                .Add(new FileNode("Util.cs", 150)));

        var stats = new StatsVisitor();
        root.Accept(stats);

        Console.WriteLine($"Folders: {stats.Folders}");
        Console.WriteLine($"Files:   {stats.Files}");
        Console.WriteLine($"Bytes:   {stats.TotalSize}");
    }
}

// Expected output:
// Folders: 2
// Files:   3
// Bytes:   500
```

## Sources

- DotNetTutorials, Visitor Design Pattern in C#:
  https://dotnettutorials.net/lesson/visitor-design-pattern/
- Microsoft Learn, `System.Linq.Expressions.ExpressionVisitor`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.expressionvisitor
- Microsoft Learn, Pattern matching — `switch` expression:
  https://learn.microsoft.com/dotnet/csharp/language-reference/operators/switch-expression
- Microsoft Learn, Records:
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record
- Microsoft Learn, `System.Collections.Generic.IReadOnlyList-1`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist-1

Verified 2026-06-20.
