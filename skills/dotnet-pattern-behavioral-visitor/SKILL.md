---
name: dotnet-pattern-behavioral-visitor
description: >
  Use when you need to add new operations across a fixed set of node/element types
  without editing those types, e.g. "I have a tree of expression/AST/document nodes
  and I keep adding operations (evaluate, pretty-print, type-check) and want them in
  one place" or "I want to run a new algorithm over a stable object structure without
  touching every class". Prevents scattering one logical operation across many element
  classes, and prevents reaching for Visitor when a sealed-record hierarchy plus a
  switch expression is simpler. Covers the Visitor pattern (Visitor/ConcreteVisitor/
  Element/ConcreteElement/ObjectStructure), double dispatch via Accept then Visit, the
  expression-problem trade-off (easy new operations, hard new element types), and the
  idiomatic .NET alternative of pattern matching over a sealed hierarchy. Targets C# 13
  / .NET 10.
  Keywords: visitor pattern, double dispatch, Accept Visit, add operation without
  changing classes, operation over object structure, AST traversal, expression tree
  visitor, syntax visitor, pretty printer, evaluate and print, separate algorithm from
  data, expression problem, sealed hierarchy switch expression, how do I add a new
  operation to a class hierarchy without editing every class, how do I run many
  algorithms over the same node tree.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Visitor Design Pattern

Represent an operation to be performed on the elements of an object structure; Visitor
lets you define a new operation without changing the classes of the elements on which it
operates.

## Quick Reference

| GoF role        | C# construct                                                          |
| --------------- | -------------------------------------------------------------------- |
| Visitor         | `interface IShapeVisitor` with one `Visit(ConcreteElement)` overload per element |
| ConcreteVisitor | `sealed class AreaVisitor : IShapeVisitor` (one algorithm)           |
| Element         | `interface IShape { void Accept(IShapeVisitor v); }`                 |
| ConcreteElement | `sealed class Circle : IShape` whose `Accept` calls `v.Visit(this)`  |
| ObjectStructure | The collection/tree of elements that drives `Accept` over each node  |

| Use when                                                          | Avoid when                                                   |
| ----------------------------------------------------------------- | ----------------------------------------------------------- |
| Element types are STABLE but operations keep being added          | New element types are added often (operations are stable)   |
| One operation must touch many unrelated element classes           | The operation belongs naturally on the element itself       |
| You want each operation grouped in one class, not scattered       | A single `switch` over a sealed hierarchy is simpler        |
| Operations need state accumulated across the whole structure      | There is only one operation and it will never grow          |

## Decision Tree

```
Should I use Visitor here?
|
+-- Is my set of ELEMENT types stable (rarely add new node kinds)?
|     NO  -> Visitor punishes you: every new element breaks every visitor. Prefer a
|            sealed hierarchy + switch, or put the operation on the element. Stop.
|     YES -> continue
|
+-- Do I keep adding NEW OPERATIONS over those same elements?
|     NO  -> one operation? Just write a method or a switch expression. Stop.
|     YES -> continue
|
+-- Do the operations need per-element-type behavior + shared accumulated state?
      YES -> Visitor (double dispatch) groups each operation in one ConcreteVisitor.
      NO  -> a switch expression over the sealed hierarchy is usually simpler in .NET.
```

```
Visitor vs a sealed-record switch (the .NET decision)?
|
+-- Hierarchy is open / 3rd parties add element types?      -> neither fits cleanly;
|                                                              reconsider the design.
+-- Hierarchy is sealed AND ops are few/simple?             -> switch expression (idiomatic).
+-- Hierarchy is sealed, ops are many/complex/stateful,     -> Visitor: each op is its own
    or you ship visitors as an extension point?               class, double dispatch picks
                                                               the overload at runtime.
```

The giveaway for Visitor: a double-dispatch handshake — `element.Accept(visitor)` calls back
`visitor.Visit(this)`, so the runtime type of BOTH the element and the visitor select the code.

## Structure

- **Visitor** -> an `interface` declaring one `Visit(TElement)` overload per ConcreteElement.
  Adding an operation means adding a ConcreteVisitor, not editing elements.
- **ConcreteVisitor** -> a `sealed class` implementing the Visitor; one algorithm (area,
  rendering, type-checking) with all its per-element logic in one place. May carry state.
- **Element** -> an `interface`/`abstract class` declaring `Accept(IVisitor)`.
- **ConcreteElement** -> a `sealed class` whose `Accept` body is exactly `v.Visit(this)`. That
  one line is the second dispatch; `this` is statically the concrete type, so the right
  `Visit` overload is chosen.
- **ObjectStructure** -> the collection or tree (often a Composite) that iterates its elements
  and calls `Accept` on each, letting a visitor sweep the whole structure.

## Patterns

### 1. Classic GoF Visitor (double dispatch over shapes)

Each element's `Accept` calls back `v.Visit(this)`. Because `this` is the concrete static type
inside that element, the compiler binds the correct `Visit` overload — that is the second
dispatch. The first dispatch is the virtual `Accept` call selecting the element type.

```csharp
public interface IShapeVisitor
{
    void Visit(Circle circle);
    void Visit(Rectangle rectangle);
}

public interface IShape
{
    void Accept(IShapeVisitor visitor);   // first dispatch: picks the element
}

public sealed class Circle(double radius) : IShape
{
    public double Radius { get; } = radius;
    public void Accept(IShapeVisitor visitor) => visitor.Visit(this); // second dispatch
}

public sealed class Rectangle(double width, double height) : IShape
{
    public double Width { get; } = width;
    public double Height { get; } = height;
    public void Accept(IShapeVisitor visitor) => visitor.Visit(this); // second dispatch
}
```

```csharp
public sealed class AreaVisitor : IShapeVisitor      // one operation, in one class
{
    public double Total { get; private set; }        // accumulated across the structure
    public void Visit(Circle c)    => Total += Math.PI * c.Radius * c.Radius;
    public void Visit(Rectangle r) => Total += r.Width * r.Height;
}

IShape[] shapes = [new Circle(1), new Rectangle(2, 3)];
var area = new AreaVisitor();
foreach (var s in shapes) s.Accept(area);            // ObjectStructure drives Accept
Console.WriteLine(area.Total);                       // 9.14159...
```

### 2. Generic visitor returning a result (`IVisitor<TResult>`)

The void-returning GoF form forces visitors to accumulate state. A generic `Visit` that
RETURNS a value is cleaner for pure operations and composes recursively for tree elements.

```csharp
public interface IExprVisitor<out TResult>
{
    TResult Visit(Number n);
    TResult Visit(Add a);
}

public interface IExpr { TResult Accept<TResult>(IExprVisitor<TResult> visitor); }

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

public sealed class EvalVisitor : IExprVisitor<double>
{
    public double Visit(Number n) => n.Value;
    public double Visit(Add a)    => a.Left.Accept(this) + a.Right.Accept(this); // recurse
}
// new Add(new Number(2), new Number(3)).Accept(new EvalVisitor()) == 5
```

### 3. Multiple operations, zero element edits (adding a ConcreteVisitor)

The payoff: a second operation (pretty-printing) is a NEW class. The element classes above are
untouched. This is the half of the expression problem Visitor makes easy.

```csharp
public sealed class PrintVisitor : IExprVisitor<string>
{
    public string Visit(Number n) => n.Value.ToString();
    public string Visit(Add a)    => $"({a.Left.Accept(this)} + {a.Right.Accept(this)})";
}
// Same Number/Add classes now support Eval AND Print with no modification.
```

### 4. Idiomatic .NET ALTERNATIVE: sealed hierarchy + `switch` expression

When the hierarchy is sealed (closed to a known set), a `switch` expression over the runtime
type often REPLACES Visitor: no `Accept`, no per-element overloads, just one method per
operation. Records add value equality and positional deconstruction. **In .NET, prefer this
for sealed hierarchies with a handful of operations** — it is less ceremony and the compiler
can warn on unhandled cases. Visitor still earns its keep when (a) operations are many/complex
or stateful, (b) you ship visitors as a public extension point, or (c) you want each operation
forced into a single cohesive class.

```csharp
public abstract record Expr;
public sealed record Number(double Value) : Expr;
public sealed record Add(Expr Left, Expr Right) : Expr;
public sealed record Mul(Expr Left, Expr Right) : Expr;

public static class Operations
{
    public static double Eval(Expr e) => e switch
    {
        Number n          => n.Value,
        Add(var l, var r) => Eval(l) + Eval(r),    // recurse into subtrees
        Mul(var l, var r) => Eval(l) * Eval(r),
        _ => throw new ArgumentOutOfRangeException(nameof(e))
    };

    public static string Print(Expr e) => e switch  // a new operation = a new method
    {
        Number n          => n.Value.ToString(),
        Add(var l, var r) => $"({Print(l)} + {Print(r)})",
        Mul(var l, var r) => $"({Print(l)} * {Print(r)})",
        _ => "?"
    };
}
// Adding Mul above touched every switch — the SAME cost Visitor pays for new operations,
// mirrored. The switch makes new OPERATIONS easy; new ELEMENT types still touch every switch.
```

### 5. The expression-problem trade-off (state it explicitly)

Visitor and the element-method approach sit on opposite sides of one tension:

- **Put the operation on the Element** (a virtual method per element): adding a new ELEMENT
  type is easy (one new class implements all operations), but adding a new OPERATION edits
  every element class.
- **Put the operation in a Visitor**: adding a new OPERATION is easy (one new ConcreteVisitor),
  but adding a new ELEMENT type is hard (every existing visitor must add a `Visit` overload, or
  fail to compile).

ALWAYS choose Visitor when element types are STABLE and operations grow. NEVER choose Visitor
when element types churn — each new element breaks every visitor.

## .NET in the wild

- **Roslyn** `Microsoft.CodeAnalysis.CSharp.CSharpSyntaxVisitor` / `CSharpSyntaxVisitor<TResult>`
  and `CSharpSyntaxWalker`: the syntax-node hierarchy is stable; analyzers and refactorings add
  operations by subclassing a visitor/walker and overriding `Visit*` methods. Textbook Visitor.
- **`System.Linq.Expressions.ExpressionVisitor`**: walks an expression tree by dispatching on
  node type (`VisitBinary`, `VisitMethodCall`, ...). EF Core and LINQ providers translate
  queries by subclassing it — the canonical Visitor in the BCL.
- **`System.Xml.Xsl` / XSLT processors and `XPathNavigator`**: operations sweep a stable node
  model. Similarly, DOM-walking code dispatches on node kind.
- **Modern alternative in the BCL's own style**: sealed `record` hierarchies plus `switch`
  expressions (e.g. C# pattern matching over closed unions) now express many "operation over a
  node tree" cases without a Visitor interface at all.

## Anti-patterns (summary)

- NEVER reach for Visitor when a sealed-record hierarchy + a `switch` expression does the job —
  the interface, `Accept` plumbing, and per-element overloads are pure ceremony there.
- NEVER use Visitor when ELEMENT types are added frequently — every new element forces a `Visit`
  overload into every visitor, which is exactly the wrong axis for a churning hierarchy.
- NEVER put real logic in `Accept`; its body must be exactly `visitor.Visit(this)` so double
  dispatch picks the overload. Logic in `Accept` defeats the pattern.
- NEVER fake double dispatch with `if (e is Circle)` chains inside one `Visit(IShape)` — that is
  single dispatch with type-testing and loses the compiler's overload checking.
- NEVER have visitors mutate the elements they visit unless that is the explicit intent; a
  read/transform visitor that silently edits nodes surprises every caller.
- NEVER give `IVisitor` a `Visit(BaseElement)` catch-all to dodge adding overloads — it hides
  missing cases and turns compile errors into silent no-ops at runtime.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-structural-composite` — Visitor commonly sweeps a Composite tree; the
  ObjectStructure that drives `Accept` is often a composite.
- `dotnet-pattern-behavioral-iterator` — how `IEnumerable<T>`/`yield` traverses the structure
  a visitor operates over.
- `dotnet-pattern-behavioral-interpreter` — an AST whose nodes are interpreted; Visitor is a
  common way to add operations (evaluate, print) over an interpreter's grammar tree.
- `dotnet-pattern-core-overview` — the catalog and how the behavioral patterns relate.

## Sources

- DotNetTutorials, Visitor Design Pattern in C#:
  https://dotnettutorials.net/lesson/visitor-design-pattern/
- Microsoft Learn, `System.Linq.Expressions.ExpressionVisitor`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.expressionvisitor
- Microsoft Learn, Pattern matching — `switch` expression:
  https://learn.microsoft.com/dotnet/csharp/language-reference/operators/switch-expression
- Microsoft Learn, Records:
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record

Verified 2026-06-20.
