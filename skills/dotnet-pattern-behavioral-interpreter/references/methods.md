# Interpreter Pattern: Participants, Structure, and Framework Surface

## Intent

Given a language, define a representation for its grammar along with an interpreter that uses
the representation to interpret sentences in the language. Each grammar rule becomes a class (or
closure); a sentence becomes an Abstract Syntax Tree (AST) of those nodes; evaluation is a
recursive walk that calls `Interpret` on the root.

## Participants and responsibilities

| Participant            | Responsibility                                                                                  |
| ---------------------- | ----------------------------------------------------------------------------------------------- |
| AbstractExpression     | Declares the `Interpret(Context)` operation common to every node in the AST.                    |
| TerminalExpression     | Implements `Interpret` for a *terminal* symbol (a literal, a variable). It is a leaf — no children. There is one Terminal class per terminal symbol of the grammar. |
| NonterminalExpression  | Implements `Interpret` for a grammar *rule* `R ::= R1 R2 ...`. Holds references to child `AbstractExpression`s and recursively interprets them, combining their results. |
| Context                | Holds information global to the interpreter: variable bindings, an input string + cursor for parsing, accumulated output. Passed into every `Interpret` call. |
| Client                 | Builds (or has a parser build) the AST representing a specific sentence, then invokes `Interpret(context)` on the root node. |

Key rule: ONE operation (evaluation) is distributed across the node classes — each node knows how
to interpret itself. If you need additional, open-ended operations over the same structure, add a
Visitor rather than more methods on every node.

## Text UML / ASCII class diagram

```
            +------------------------+
   Client ->|  AbstractExpression    |<>------------------+
            |  + Interpret(ctx): T   |                    | (children)
            +-----------+------------+                    |
                        ^                                 |
          +-------------+--------------+                  |
          |                            |                  |
+---------------------+   +-----------------------------+ |
|  TerminalExpression |   |   NonterminalExpression     |-+
|  + Interpret(ctx)   |   |   - children: Expression[]  |
|  (leaf: literal,    |   |   + Interpret(ctx):         |
|   variable)         |   |       combine(child.Interpret(ctx)...) |
+---------------------+   +-----------------------------+

       Context  -- variable bindings / input cursor / output  (read by every Interpret)
```

The AST is a Composite (part-whole tree): Nonterminals are composites, Terminals are leaves.
Interpreter adds the recursive `Interpret` operation over that Composite.

## Consequences (benefits and liabilities)

| Benefit                                                              | Liability                                                                 |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Easy to change/extend the grammar — each rule is its own class      | Hard to maintain for COMPLEX grammars: many classes, one per rule         |
| Easy to implement a rule (each node is small and local)             | Grammar growth = class explosion; precedence/associativity bugs creep in  |
| Sentences become reusable, inspectable in-memory objects (the AST)  | A naive tree-walk is slow; needs `Expression.Compile()` for throughput    |
| New ways to interpret can be added via a Visitor                    | Mixing parsing and interpreting in one class makes both harder to test    |

## Relationship to other patterns

- **Composite**: the AST is a Composite tree; Interpreter defines the `Interpret` operation that
  recurses over it. NonterminalExpression == Composite node, TerminalExpression == Leaf.
- **Visitor**: when you need MANY operations over the AST (evaluate, pretty-print, type-check,
  optimize), define them as Visitors so node classes stay thin. Interpreter folds one operation
  into the nodes; Visitor externalizes operations.
- **Flyweight**: Terminal symbols are often shared. A single `Constant(true)` or a per-letter
  Roman terminal can be a shared Flyweight rather than re-instantiated per occurrence.
- **Iterator**: can traverse the AST for non-recursive evaluation or printing.
- **Strategy / `Func<>`**: a lightweight Interpreter where each rule is a delegate rather than a
  class. The idiomatic .NET rule-engine form.

## When to use versus when NOT to

USE Interpreter when ALL hold:
- There is a language/notation with a defined grammar (not a single fixed formula).
- The grammar is SIMPLE and STABLE — a handful of rules, infrequent change.
- Efficiency is not critical, OR you will compile the AST (`Expression.Compile()`).
- You evaluate sentences in the language repeatedly (rules, filters, formulas, feature flags).

Do NOT use Interpreter when:
- The grammar is large, complex, ambiguous, or rapidly evolving -> use a parser generator
  (ANTLR) to produce the AST, then interpret or compile it.
- You need a full programming language -> use Roslyn scripting (`CSharpScript.EvaluateAsync`).
- The "rule" is a single predicate or formula -> a `Func<>` or `switch` expression suffices.

## .NET framework API surface that embodies the pattern

### `System.Linq.Expressions` — the BCL's first-class AST

```csharp
namespace System.Linq.Expressions;

public abstract class Expression
{
    public ExpressionType NodeType { get; }
    public Type Type { get; }

    public static ConstantExpression  Constant(object? value);
    public static ParameterExpression Parameter(Type type, string? name);
    public static BinaryExpression    Add(Expression left, Expression right);
    public static BinaryExpression    Multiply(Expression left, Expression right);
    public static BinaryExpression    GreaterThan(Expression left, Expression right);
    public static Expression<TDelegate> Lambda<TDelegate>(Expression body, params ParameterExpression[] parameters);
    // ... AndAlso, OrElse, Condition (ternary), Call (method), Property, etc.
}

public abstract class LambdaExpression : Expression
{
    public Delegate Compile();               // emits IL -> a runnable delegate
}

public sealed class Expression<TDelegate> : LambdaExpression
{
    public new TDelegate Compile();          // strongly typed: e.g. Func<int,int>
}
```

Node types (`ConstantExpression`, `ParameterExpression`, `BinaryExpression`,
`MethodCallExpression`, `ConditionalExpression`) are the AbstractExpression hierarchy.
`Compile()` is a code-generating interpreter: it walks the tree once and emits IL.

### `Func<>` composition (lightweight Interpreter)

```csharp
namespace System;

public delegate TResult Func<in T, out TResult>(T arg);

// Combinators act as Nonterminal nodes:
//   Func<T,bool> And(Func<T,bool> a, Func<T,bool> b) => x => a(x) && b(x);
//   Func<T,bool> Or (Func<T,bool> a, Func<T,bool> b) => x => a(x) || b(x);
//   Func<T,bool> Not(Func<T,bool> a)                 => x => !a(x);
```

### Roslyn scripting (full-language interpreter)

```csharp
namespace Microsoft.CodeAnalysis.CSharp.Scripting;

public static class CSharpScript
{
    public static Task<T> EvaluateAsync<T>(string code, ScriptOptions? options = null, ...);
}
// CSharpScript.EvaluateAsync<int>("1 + 2 * 3")  ->  7
```

### Regex engine (a grammar interpreter in the BCL)

```csharp
namespace System.Text.RegularExpressions;

public partial class Regex
{
    public Regex(string pattern, RegexOptions options);  // RegexOptions.Compiled == "compile the AST"
    public bool IsMatch(string input);                   // interprets the pattern program against input
}
```

## Sources

- DotNetTutorials, Interpreter Design Pattern in C#:
  https://dotnettutorials.net/lesson/interpreter-design-pattern/
- Microsoft Learn, `System.Linq.Expressions.Expression`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.expression
- Microsoft Learn, Expression Trees (C#):
  https://learn.microsoft.com/dotnet/csharp/advanced-topics/expression-trees/
- Microsoft Learn, `LambdaExpression.Compile`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.lambdaexpression.compile
- Microsoft Learn, `System.Text.RegularExpressions.Regex`:
  https://learn.microsoft.com/dotnet/api/system.text.regularexpressions.regex
- Microsoft Learn, `System.Func-2` delegate:
  https://learn.microsoft.com/dotnet/api/system.func-2

Verified 2026-06-20.
