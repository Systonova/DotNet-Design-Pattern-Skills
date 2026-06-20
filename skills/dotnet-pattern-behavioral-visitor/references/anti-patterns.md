# Visitor: Anti-patterns

Each entry: the symptom, WRONG code, why it fails in C#/.NET, and the FIX.

## 1. Using Visitor where a sealed-record `switch` expression suffices

**Symptom:** A Visitor interface, `Accept` plumbing, and per-element overloads are introduced
for a small, sealed hierarchy with one or two simple operations.

**WRONG:**

```csharp
public interface IExprVisitor<out T> { T Visit(Num n); T Visit(Add a); }
public interface IExpr { T Accept<T>(IExprVisitor<T> v); }

public sealed class Num(double v) : IExpr
{
    public double Value { get; } = v;
    public T Accept<T>(IExprVisitor<T> vis) => vis.Visit(this);
}
public sealed class Add(IExpr l, IExpr r) : IExpr
{
    public IExpr Left { get; } = l; public IExpr Right { get; } = r;
    public T Accept<T>(IExprVisitor<T> vis) => vis.Visit(this);
}
public sealed class EvalVisitor : IExprVisitor<double>
{
    public double Visit(Num n) => n.Value;
    public double Visit(Add a) => a.Left.Accept(this) + a.Right.Accept(this);
}
// All this plumbing to compute one number.
```

**Why it fails:** In .NET, a sealed hierarchy plus a `switch` expression expresses the same
operation with far less code and lets the compiler reason about exhaustiveness. The Visitor's
generic `Accept`, interface, and two-class handshake are pure ceremony when there is no public
extension point and only a couple of operations.

**FIX:** Sealed records + `switch` expression.

```csharp
public abstract record Expr;
public sealed record Num(double Value) : Expr;
public sealed record Add(Expr Left, Expr Right) : Expr;

public static double Eval(Expr e) => e switch
{
    Num n             => n.Value,
    Add(var l, var r) => Eval(l) + Eval(r),
    _ => throw new ArgumentOutOfRangeException(nameof(e))
};
```

Reach for a real Visitor only when operations are many/complex/stateful, or you ship visitors
as a public extension point.

## 2. Choosing Visitor for a hierarchy whose ELEMENT types keep growing

**Symptom:** New element kinds are added frequently, and every addition forces a `Visit`
overload into every existing visitor (or the project stops compiling).

**WRONG:**

```csharp
public interface IShapeVisitor
{
    void Visit(Circle c);
    void Visit(Rectangle r);
    // Add a Hexagon element -> must add Visit(Hexagon) to THIS interface and to
    // AreaVisitor, PerimeterVisitor, RenderVisitor, ExportVisitor, ... all of them.
}
```

**Why it fails:** This is the wrong side of the expression problem. Visitor makes new
OPERATIONS easy and new ELEMENT types hard. If the element set churns, every new element is a
breaking change rippling through every visitor — the opposite of what you want.

**FIX:** Put the operation on the element (virtual method) when elements churn but operations
are stable; then a new element is one new class implementing the known operations.

```csharp
public interface IShape { double Area(); double Perimeter(); }   // stable operation set

public sealed class Circle(double r) : IShape
{
    public double Area() => Math.PI * r * r;
    public double Perimeter() => 2 * Math.PI * r;
}
public sealed class Hexagon(double side) : IShape   // new element: one class, done
{
    public double Area() => 3 * Math.Sqrt(3) / 2 * side * side;
    public double Perimeter() => 6 * side;
}
```

## 3. Putting logic in `Accept` instead of `visitor.Visit(this)`

**Symptom:** `Accept` does work or branches on the visitor type; double dispatch breaks and the
correct overload is no longer selected by the element's static type.

**WRONG:**

```csharp
public sealed class Circle : IShape
{
    public double Radius { get; init; }
    public void Accept(IShapeVisitor v)
    {
        if (v is AreaVisitor area)            // element now knows about concrete visitors
            area.AddArea(Math.PI * Radius * Radius);
        else
            v.Visit(this);                    // inconsistent dispatch path
    }
}
```

**Why it fails:** The whole point of `Accept` is to be a one-line trampoline that lets `this`
(statically `Circle`) select `Visit(Circle)`. Branching on the visitor's concrete type couples
elements to visitors, defeats extensibility (a new visitor needs a new branch here), and means
some visitors are dispatched correctly and others are not.

**FIX:** `Accept` must be exactly `visitor.Visit(this)`. All per-element logic lives in the
visitor's `Visit` overloads.

```csharp
public sealed class Circle : IShape
{
    public double Radius { get; init; }
    public void Accept(IShapeVisitor v) => v.Visit(this);   // nothing else
}
```

## 4. Faking double dispatch with `is`/`switch` on a single `Visit(IShape)`

**Symptom:** The visitor takes the base type and type-tests inside, so adding an element
silently falls through instead of producing a compile error.

**WRONG:**

```csharp
public interface IShapeVisitor { void Visit(IShape shape); }   // single overload

public sealed class AreaVisitor : IShapeVisitor
{
    public double Total { get; private set; }
    public void Visit(IShape shape)
    {
        if (shape is Circle c)        Total += Math.PI * c.Radius * c.Radius;
        else if (shape is Rectangle r) Total += r.Width * r.Height;
        // Add Triangle later -> NO compile error, it just gets ignored at runtime.
    }
}
```

**Why it fails:** This is single dispatch plus manual type-testing. You lose the compiler's
guarantee that every element is handled: a new element type is silently skipped, surfacing as a
wrong total far from the cause. It also re-implements the type switch in every visitor.

**FIX:** Give the Visitor one overload per ConcreteElement so a missing case is a compile error
(the new element's `Accept` calls a `Visit` overload that does not exist until you add it). Or,
if you genuinely want one method, use a sealed hierarchy + exhaustive `switch` expression so the
compiler warns on unhandled cases — but do not bolt a hidden type switch onto a Visitor shape.

```csharp
public interface IShapeVisitor
{
    void Visit(Circle c);
    void Visit(Rectangle r);
    void Visit(Triangle t);     // adding Triangle forces every visitor to implement this
}
```

## 5. A `Visit(BaseElement)` catch-all that swallows missing cases

**Symptom:** The visitor adds a base-typed overload "for convenience," so when a new element is
added, calls bind to the catch-all and the missing specific behavior goes unnoticed.

**WRONG:**

```csharp
public interface IShapeVisitor
{
    void Visit(Circle c);
    void Visit(Rectangle r);
    void Visit(IShape other);   // catch-all
}

public sealed class Triangle : IShape
{
    public void Accept(IShapeVisitor v) => v.Visit(this); // binds to Visit(IShape), silently
}
```

**Why it fails:** The catch-all defeats the one safety Visitor gives you: a compile error when a
visitor forgets an element. New elements quietly route to the generic handler and produce wrong
results with no warning.

**FIX:** No catch-all. One overload per concrete element so the absence of `Visit(Triangle)`
fails to compile until handled. If you truly need a default, make it an explicit, loud
`DefaultVisit` the way Roslyn does — and review every visitor when adding an element.

```csharp
public interface IShapeVisitor
{
    void Visit(Circle c);
    void Visit(Rectangle r);
    void Visit(Triangle t);     // explicit; forgetting it is a compile error
}
```

## 6. Visitors that mutate the elements they visit without that being the intent

**Symptom:** A "read-only" reporting visitor quietly changes element state, so unrelated callers
see surprising side effects after running a report.

**WRONG:**

```csharp
public sealed class ReportVisitor : IShapeVisitor
{
    public void Visit(Circle c)    => c.Radius = 0;     // "normalizing" during a report (!)
    public void Visit(Rectangle r) => r.Width  = 0;
}
```

**Why it fails:** Callers expect a reporting/measuring visitor to be pure. Mutating elements as
a side effect of traversal corrupts shared state and makes results order-dependent and
non-repeatable. It also requires elements to expose mutable setters they otherwise would not.

**FIX:** Keep query visitors pure — accumulate in the visitor, never write to elements. If a
transformation IS the intent, make it explicit (a result-returning visitor that builds NEW
elements) and name it accordingly; prefer immutable elements (`init`/records) so accidental
mutation cannot compile.

```csharp
public sealed class Circle(double radius) : IShape   // immutable: no setter to misuse
{
    public double Radius { get; } = radius;
    public void Accept(IShapeVisitor v) => v.Visit(this);
}

public sealed class TotalAreaVisitor : IShapeVisitor
{
    public double Total { get; private set; }         // state lives on the visitor
    public void Visit(Circle c)    => Total += Math.PI * c.Radius * c.Radius;
    public void Visit(Rectangle r) => Total += r.Width * r.Height;
}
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
- Microsoft Learn, `System.ArgumentOutOfRangeException`:
  https://learn.microsoft.com/dotnet/api/system.argumentoutofrangeexception

Verified 2026-06-20.
