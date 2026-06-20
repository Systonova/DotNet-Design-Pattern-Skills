# Visitor: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role            | Responsibility                                                                                  |
| --------------- | ----------------------------------------------------------------------------------------------- |
| Visitor         | Declares a `Visit` operation for each ConcreteElement class. The operation's name/signature identifies the element type it visits, so the Visitor knows the concrete class it works on. |
| ConcreteVisitor | Implements each `Visit` operation. Holds the algorithm for one operation and, optionally, state accumulated across the traversal (running total, output buffer). |
| Element         | Declares an `Accept(visitor)` operation that takes a Visitor as an argument. |
| ConcreteElement | Implements `Accept` so that its body is `visitor.Visit(this)`. This single line performs the second dispatch — `this` is the concrete static type, selecting the matching overload. |
| ObjectStructure | Can enumerate its elements; provides a high-level interface to let a Visitor visit its elements. Often a collection or a Composite tree; iterates and calls `Accept` on each element. |

The Client creates a ConcreteVisitor and traverses the ObjectStructure, calling `Accept` on
each element with that visitor. Each element calls back the visitor's matching `Visit`.

## Double dispatch, step by step

A single virtual call dispatches on ONE runtime type (the receiver). Visitor needs the code to
depend on TWO runtime types: the element and the visitor. It achieves this with two dispatches:

```
client:   element.Accept(visitor)
            |
            | (1) FIRST dispatch — virtual: runtime type of `element` selects
            |     which Accept body runs (Circle.Accept vs Rectangle.Accept).
            v
Circle.Accept(IShapeVisitor v):  v.Visit(this)
            |
            | (2) SECOND dispatch — overload resolution on `this`:
            |     inside Circle.Accept, `this` is statically Circle, so the
            |     compiler binds v.Visit(Circle). The runtime type of `v`
            |     (which ConcreteVisitor) selects the implementation.
            v
AreaVisitor.Visit(Circle c):  ... the right code for (Circle, AreaVisitor) ...
```

Both the element type (via virtual `Accept`) and the visitor type (via the interface call on
`v`) participate. That two-step is "double dispatch." C# has no built-in multiple dispatch, so
Visitor simulates it with this Accept/Visit handshake.

## Text UML / ASCII class diagram

```
        +------------------------+           +-----------------------------+
        |     <<interface>>      |           |       <<interface>>         |
        |        IShape          |           |       IShapeVisitor         |
        +------------------------+           +-----------------------------+
        | + Accept(IShapeVisitor)|           | + Visit(Circle)             |
        +-----------+------------+           | + Visit(Rectangle)          |
                    ^                         +--------------+--------------+
        +-----------+-----------+                            ^
        |                       |              +-------------+-------------+
  +-----+------+         +------+------+       |                           |
  |   Circle   |         |  Rectangle  | +-----+-------+          +--------+--------+
  +------------+         +-------------+ | AreaVisitor |          |  PrintVisitor   |
  | Accept(v)  |         | Accept(v)   | +-------------+          +-----------------+
  |  => v.Visit| (this)  |  => v.Visit | | Visit(Circle)          | Visit(Circle)  |
  |    (this)  |         |    (this)   | | Visit(Rectangle)       | Visit(Rectangle)|
  +------------+         +-------------+ +-------------+          +-----------------+

  ObjectStructure: holds IShape[] / tree; foreach element -> element.Accept(visitor)
```

The two arrows that matter: `Circle.Accept` calls `IShapeVisitor.Visit(Circle)` (resolved at
compile time by the static type of `this`), and the runtime visitor instance decides which
`Visit(Circle)` body runs.

## The expression problem (the central trade-off)

| Axis of change         | Operation-on-Element (virtual methods) | Visitor                                  |
| ---------------------- | -------------------------------------- | ---------------------------------------- |
| Add a new OPERATION    | Hard: edit every element class         | Easy: add one ConcreteVisitor            |
| Add a new ELEMENT type | Easy: one new class, all ops on it     | Hard: add a `Visit` overload to every visitor |
| Where one operation lives | Spread across all element classes   | Gathered in one ConcreteVisitor          |
| Compiler help on gaps  | New op must implement abstract members | New element breaks all visitors (compile error) |

Visitor optimizes for the "operations change often, elements are stable" world. The idiomatic
.NET `switch`-over-sealed-hierarchy approach has the SAME asymmetry (new operation = new method
= easy; new element = edit every switch = hard) but without the `Accept`/interface ceremony.

## API surface that embodies Visitor in .NET

### `System.Linq.Expressions.ExpressionVisitor`

```csharp
namespace System.Linq.Expressions
{
    public abstract class ExpressionVisitor
    {
        public virtual Expression? Visit(Expression? node);          // dispatch entry
        protected internal virtual Expression VisitBinary(BinaryExpression node);
        protected internal virtual Expression VisitMethodCall(MethodCallExpression node);
        protected internal virtual Expression VisitParameter(ParameterExpression node);
        protected internal virtual Expression VisitConstant(ConstantExpression node);
        // ... one Visit<Kind> per expression node type
    }
}
```

`Expression.Accept(ExpressionVisitor)` calls the matching `Visit<Kind>` — the framework's
Accept/Visit double dispatch. EF Core, `System.Linq` providers, and Moq subclass this to
rewrite or translate trees. New OPERATIONS (a query translator, a rewriter) are new subclasses;
the expression node hierarchy is stable.

### Roslyn `CSharpSyntaxVisitor` and `CSharpSyntaxWalker`

```csharp
namespace Microsoft.CodeAnalysis.CSharp
{
    public abstract class CSharpSyntaxVisitor
    {
        public virtual void Visit(SyntaxNode? node);                 // dispatch entry
        public virtual void VisitClassDeclaration(ClassDeclarationSyntax node);
        public virtual void VisitMethodDeclaration(MethodDeclarationSyntax node);
        public virtual void DefaultVisit(SyntaxNode node);
        // ... one Visit<Kind> per syntax node type
    }

    public abstract class CSharpSyntaxVisitor<TResult>              // result-returning form
    {
        public virtual TResult? Visit(SyntaxNode? node);
        public virtual TResult? VisitClassDeclaration(ClassDeclarationSyntax node);
        // ...
    }

    public abstract class CSharpSyntaxWalker : CSharpSyntaxVisitor  // walks children too
    {
        // overrides Visit* to recurse into child nodes by default
    }
}
```

`SyntaxNode.Accept(CSharpSyntaxVisitor)` dispatches to the right `Visit<Kind>`. Analyzers and
code fixes (new operations) subclass a visitor/walker; the syntax node types are stable.

## Consequences (benefits and liabilities)

| Benefits                                                                | Liabilities                                                                 |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Adding a new operation is easy — one new ConcreteVisitor                 | Adding a new ConcreteElement is hard — every visitor must add an overload    |
| Related behavior for one operation is gathered in one class             | Breaks encapsulation: visitors often need element internals exposed          |
| A visitor can accumulate state across the whole structure               | Two-class ping-pong (Accept/Visit) is more indirection than a method call    |
| Works cleanly over a Composite/heterogeneous structure                  | Couples Visitor to the concrete element set — not for open hierarchies       |
| Separates algorithms from the object structure they run on              | In .NET, a `switch` over a sealed hierarchy often does the same with less code |

## Relationship to other patterns

- **Composite**: Visitor is frequently applied to a Composite tree; the ObjectStructure that
  drives `Accept` is the composite, and the visitor recurses by calling `child.Accept(this)`.
- **Iterator**: an Iterator can drive the traversal that hands each element to the Visitor; the
  two compose (Iterator decides order, Visitor decides per-type behavior).
- **Interpreter**: an Interpreter builds an AST; Visitor is a standard way to add operations
  (evaluate, type-check, pretty-print) over that AST without editing the node classes.
- **Pattern matching / `switch` (idiomatic .NET)**: the modern substitute when the element
  hierarchy is sealed and operations are few — no Visitor interface needed.

## Sources

- DotNetTutorials, Visitor Design Pattern in C#:
  https://dotnettutorials.net/lesson/visitor-design-pattern/
- Microsoft Learn, `System.Linq.Expressions.ExpressionVisitor`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.expressionvisitor
- Microsoft Learn, `System.Linq.Expressions.Expression`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.expression
- Microsoft Learn, Pattern matching overview:
  https://learn.microsoft.com/dotnet/csharp/fundamentals/functional/pattern-matching
- Microsoft Learn, Records:
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record

Verified 2026-06-20.
