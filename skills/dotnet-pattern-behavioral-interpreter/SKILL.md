---
name: dotnet-pattern-behavioral-interpreter
description: >
  Use when you have a small, stable language or rule notation and need to evaluate
  sentences written in it, e.g. "I want users to type filter rules like
  'age > 18 AND country == US' and evaluate them at runtime" or "I need a tiny
  expression/formula evaluator" or "how do I parse and compute boolean rules or
  arithmetic from a string" or "I want a DSL for business rules".
  Prevents reaching for a hand-rolled if/else soup or string-matching, and prevents
  building an Interpreter for a complex grammar where a real parser generator (ANTLR)
  or System.Linq.Expressions / Roslyn scripting is the right tool.
  Covers the Interpreter pattern (AbstractExpression with Interpret(context),
  TerminalExpression, NonterminalExpression, Context, Client), building an Abstract
  Syntax Tree of expression objects and evaluating it recursively (arithmetic and
  boolean rule evaluators, Roman-numeral parsing), when it fits versus when to use a
  real parser, and the idiomatic .NET relatives: System.Linq.Expressions expression
  trees with Expression.Compile(), and Func<> composition for rule engines.
  Targets C# 13 / .NET 10.
  Keywords: interpreter pattern, grammar, abstract syntax tree, AST, expression tree,
  evaluate expression, rule engine, business rules, DSL, domain-specific language,
  formula evaluator, parse and evaluate, boolean rule evaluator, arithmetic evaluator,
  Roman numeral parser, Interpret context, TerminalExpression, NonterminalExpression,
  System.Linq.Expressions, Expression.Compile, Func composition, how do I evaluate a
  rule from a string, how do I build a tiny expression language, how do I run user
  defined rules at runtime.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Interpreter Design Pattern

Given a language, define a representation for its grammar along with an interpreter that
uses the representation to interpret sentences in the language.

## Quick Reference

| GoF role              | C# construct                                                              |
| --------------------- | ------------------------------------------------------------------------ |
| AbstractExpression    | `interface IExpression` with `T Interpret(Context ctx)`                  |
| TerminalExpression    | leaf node: literal/variable (`NumberExpression`, `VariableExpression`)   |
| NonterminalExpression | composite node: an operation over sub-expressions (`AddExpression`)      |
| Context               | shared input/state the interpretation reads (variable bindings, cursor)  |
| Client                | builds the AST from a sentence, then calls `Interpret` on the root       |

| Use when                                                            | Avoid when                                                       |
| ------------------------------------------------------------------- | --------------------------------------------------------------- |
| The grammar is SIMPLE and STABLE (few rules, rarely changes)        | The grammar is large/complex or ambiguous -> use ANTLR/a parser |
| You evaluate the same kinds of sentences repeatedly (rules, filters)| You need maximum throughput on millions of evals -> compile it  |
| Each grammar rule maps cleanly to one class/closure                 | Performance-critical: prefer `Expression.Compile()` / Roslyn    |
| You own a small DSL (search filters, pricing rules, feature flags)  | It is a one-off parse you will never reuse                       |

## Decision Tree

```
Should I use the Interpreter pattern here?
|
+-- Do I have a defined LANGUAGE/notation (a grammar), not just one fixed formula?
|     NO  -> a plain method or Strategy/Func<> is enough. Stop.
|     YES -> continue
|
+-- Is the grammar SIMPLE and STABLE (a handful of rules, won't grow much)?
|     NO  -> use a parser generator (ANTLR) or Roslyn scripting. Stop.
|     YES -> continue
|
+-- Will I evaluate sentences in it repeatedly / at runtime from data?
      YES, and I control the node types  -> classic Interpreter: one class per rule, recursive Interpret.
      YES, and I want production speed     -> build System.Linq.Expressions tree, Expression.Compile() to a Func<>.
      Rules are just predicates over input  -> compose Func<T,bool> (the idiomatic "lightweight Interpreter").
```

```
Interpreter vs Visitor (commonly confused)?
|
+-- The class hierarchy IS the grammar and each node knows how to evaluate ITSELF?  -> INTERPRETER.
+-- You have a fixed object structure and want to add NEW operations over it
      without changing the node classes?                                             -> VISITOR.
```

Interpreter folds one operation (evaluation) into the node classes. If you later need many
different operations over the same AST (evaluate, pretty-print, type-check, optimize), add a
Visitor so you do not bloat every node — see `dotnet-pattern-behavioral-visitor`.

## Structure

- **AbstractExpression** -> `interface IExpression` declaring `Interpret(Context)`. Every node
  in the AST implements it.
- **TerminalExpression** -> a leaf: a literal value or a variable lookup. Has no child
  expressions. Maps to one terminal symbol of the grammar.
- **NonterminalExpression** -> a composite: an operator holding one or more child
  `IExpression`s. Maps to a grammar rule like `expr ::= expr '+' expr`. Its `Interpret`
  recursively interprets its children and combines the results.
- **Context** -> the shared state interpretation reads/writes: variable bindings
  (`IReadOnlyDictionary<string,int>`), an input cursor for parsing, accumulated output.
- **Client** -> builds the AST (by hand or via a small parser) and invokes
  `root.Interpret(context)`. The AST is the in-memory representation of one sentence.

## Patterns

### 1. Classic GoF Interpreter: boolean rule evaluator

The textbook shape. `IExpression` is the AbstractExpression. `VariableExpression` and
`Constant` are Terminals; `And`/`Or`/`Not` are Nonterminals composing sub-expressions. The
Context supplies variable values. The Client assembles the tree and evaluates the root.

```csharp
public sealed class Context(IReadOnlyDictionary<string, bool> variables)
{
    public bool Lookup(string name) => variables[name];
}

public interface IBooleanExpression                 // AbstractExpression
{
    bool Interpret(Context context);
}

public sealed class Constant(bool value) : IBooleanExpression   // Terminal
{
    public bool Interpret(Context context) => value;
}

public sealed class Variable(string name) : IBooleanExpression  // Terminal
{
    public bool Interpret(Context context) => context.Lookup(name);
}

public sealed class And(IBooleanExpression left, IBooleanExpression right) : IBooleanExpression
{
    public bool Interpret(Context context) => left.Interpret(context) && right.Interpret(context);
}

public sealed class Or(IBooleanExpression left, IBooleanExpression right) : IBooleanExpression
{
    public bool Interpret(Context context) => left.Interpret(context) || right.Interpret(context);
}

public sealed class Not(IBooleanExpression operand) : IBooleanExpression
{
    public bool Interpret(Context context) => !operand.Interpret(context);
}
```

```csharp
// Client: build the AST for  (isAdmin OR isOwner) AND NOT isLocked
IBooleanExpression rule =
    new And(new Or(new Variable("isAdmin"), new Variable("isOwner")), new Not(new Variable("isLocked")));

var ctx = new Context(new Dictionary<string, bool>
{
    ["isAdmin"] = false, ["isOwner"] = true, ["isLocked"] = false
});

Console.WriteLine(rule.Interpret(ctx));   // True
```

### 2. Arithmetic AST evaluated recursively (Nonterminal composition)

Each operator is a Nonterminal holding child expressions; `Interpret` recurses. This is the
canonical "expression tree" the pattern names. A `Context` of variable bindings lets the same
tree evaluate against different inputs.

```csharp
public interface IExpr { int Interpret(IReadOnlyDictionary<string, int> ctx); }

public sealed class Num(int value) : IExpr                       // Terminal
{
    public int Interpret(IReadOnlyDictionary<string, int> ctx) => value;
}

public sealed class Var(string name) : IExpr                     // Terminal
{
    public int Interpret(IReadOnlyDictionary<string, int> ctx) => ctx[name];
}

public sealed class Add(IExpr l, IExpr r) : IExpr               // Nonterminal
{
    public int Interpret(IReadOnlyDictionary<string, int> ctx) => l.Interpret(ctx) + r.Interpret(ctx);
}

public sealed class Mul(IExpr l, IExpr r) : IExpr               // Nonterminal
{
    public int Interpret(IReadOnlyDictionary<string, int> ctx) => l.Interpret(ctx) * r.Interpret(ctx);
}
// (x + 3) * 2  ==  new Mul(new Add(new Var("x"), new Num(3)), new Num(2))
// with x=4 -> 14
```

### 3. Terminal that consumes a Context cursor: Roman-numeral parsing

A Terminal can also *parse*: it reads from a mutable Context (an input string + position) and
advances it. Here each numeral symbol subtracts its value from the running input as far as it
matches. The Nonterminal chains symbols from largest to smallest.

```csharp
public sealed class RomanContext(string input)
{
    public string Input { get; set; } = input;
}

public abstract class RomanExpression
{
    public void Interpret(RomanContext ctx)
    {
        if (ctx.Input.Length == 0) return;
        if (ctx.Input.StartsWith(Nine())) { Total += 9 * Multiplier(); ctx.Input = ctx.Input[2..]; }
        else if (ctx.Input.StartsWith(Four())) { Total += 4 * Multiplier(); ctx.Input = ctx.Input[2..]; }
        else
        {
            if (ctx.Input.StartsWith(Five())) { Total += 5 * Multiplier(); ctx.Input = ctx.Input[1..]; }
            while (ctx.Input.StartsWith(One())) { Total += Multiplier(); ctx.Input = ctx.Input[1..]; }
        }
    }

    public int Total { get; protected set; }
    protected abstract string One();
    protected abstract string Four();
    protected abstract string Five();
    protected abstract string Nine();
    protected abstract int Multiplier();
}
// Full runnable parser (Thousand/Hundred/Ten/One terminals) is in references/examples.md.
```

### 4. Idiomatic .NET: `System.Linq.Expressions` + `Expression.Compile()`

In .NET, when you need a *fast* interpreter, prefer building a `System.Linq.Expressions`
expression tree — the BCL's first-class AST — and call `Compile()` to emit a real delegate.
You get JIT-compiled speed instead of a recursive tree walk. ALWAYS prefer this over a
hand-written Interpreter when performance matters and the grammar is arithmetic/predicate-shaped.

```csharp
using System.Linq.Expressions;

// Build (x + 3) * 2 as a compiled Func<int,int>.
ParameterExpression x = Expression.Parameter(typeof(int), "x");
Expression body = Expression.Multiply(Expression.Add(x, Expression.Constant(3)), Expression.Constant(2));
Func<int, int> f = Expression.Lambda<Func<int, int>>(body, x).Compile();

Console.WriteLine(f(4));   // 14  — runs as native code, not a tree walk
```

The classic Interpreter's AST and `Expression` trees are the SAME idea: nodes (`BinaryExpression`,
`ConstantExpression`, `ParameterExpression`) form a grammar; `Compile()` is a code-generating
"interpreter". EF Core, dynamic LINQ, and rules engines all build `Expression` trees this way.

### 5. Idiomatic .NET: `Func<>` composition for a rule engine

For predicate-style rules, the lightest "interpreter" is composing `Func<T,bool>` closures.
Each combinator (`And`, `Or`, `Not`) is a Nonterminal; each leaf predicate is a Terminal. No
class hierarchy needed — the delegates ARE the AST.

```csharp
public static class Rule
{
    public static Func<T, bool> And<T>(Func<T, bool> a, Func<T, bool> b) => x => a(x) && b(x);
    public static Func<T, bool> Or<T>(Func<T, bool> a, Func<T, bool> b) => x => a(x) || b(x);
    public static Func<T, bool> Not<T>(Func<T, bool> a) => x => !a(x);
}

// "adult AND from US" over an Order-like record:
Func<(int Age, string Country), bool> isAdult = o => o.Age >= 18;
Func<(int Age, string Country), bool> fromUs  = o => o.Country == "US";
Func<(int Age, string Country), bool> rule = Rule.And(isAdult, fromUs);

Console.WriteLine(rule((20, "US")));   // True
Console.WriteLine(rule((16, "US")));   // False
```

## .NET in the wild

- **`System.Linq.Expressions`**: the BCL's expression-tree API IS the Interpreter pattern made
  first-class. `BinaryExpression`/`ConstantExpression`/`ParameterExpression` are the AST nodes;
  `LambdaExpression.Compile()` turns the tree into a runnable delegate.
- **EF Core / `IQueryable<T>`**: a LINQ query against a `DbSet<T>` is an `Expression` tree that
  the provider *interprets* — translating the AST into SQL rather than evaluating it in memory.
- **`System.Text.RegularExpressions`**: a regex pattern is a tiny language; the engine parses it
  into an internal program and interprets it against input. `RegexOptions.Compiled` is the
  "compile the AST" optimization, mirroring `Expression.Compile()`.
- **`DataColumn.Expression` / `DataTable.Compute`** and dynamic-LINQ libraries: evaluate
  string expressions like `"Quantity * Price"` by parsing them into an AST and interpreting it.
- **Roslyn scripting (`Microsoft.CodeAnalysis.CSharp.Scripting`, `CSharpScript.EvaluateAsync`)**:
  the production-grade end of the spectrum — a full C# interpreter for evaluating code from text.

## Anti-patterns (summary)

- NEVER build an Interpreter for a large, evolving, or ambiguous grammar — class explosion and
  precedence bugs follow. Use ANTLR or a real parser, then interpret/compile the result.
- NEVER reach for `System.Linq.Expressions` hand-assembly when a plain `Func<>` or a `switch`
  expression already evaluates your rule; the expression-tree API is heavyweight.
- NEVER rebuild the AST on every evaluation when the sentence is fixed — build once, interpret
  many times (or `Compile()` once and cache the delegate).
- NEVER put parsing/tokenizing logic inside `Interpret`. Separate the parser (text -> AST) from
  the interpreter (AST -> value); the pattern is about evaluating an existing representation.
- NEVER let `Context` become a mutable global. Pass it in; for parsing-cursor contexts, scope
  one per parse so evaluations stay independent and thread-safe.
- NEVER use Interpreter when you actually need many operations over one structure — that is
  Visitor. One operation per node = Interpreter; open-ended operations = Visitor.
- NEVER ignore left/right associativity and operator precedence when building the AST by hand;
  encode them in how you nest Nonterminals, or you will compute the wrong answer.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-behavioral-visitor` — when you need MANY operations over the AST (evaluate,
  print, type-check), externalize them with a Visitor instead of swelling every node class.
- `dotnet-pattern-structural-composite` — the AST is a Composite tree; Interpreter adds the
  `Interpret` operation that recurses over that part-whole structure.
- `dotnet-pattern-core-overview` — the catalog and how the behavioral patterns relate.

## Sources

- DotNetTutorials, Interpreter Design Pattern in C#:
  https://dotnettutorials.net/lesson/interpreter-design-pattern/
- Microsoft Learn, `System.Linq.Expressions.Expression`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.expression
- Microsoft Learn, Expression Trees (C#):
  https://learn.microsoft.com/dotnet/csharp/advanced-topics/expression-trees/
- Microsoft Learn, `LambdaExpression.Compile`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.lambdaexpression.compile
- Microsoft Learn, `System.Func-2` delegate:
  https://learn.microsoft.com/dotnet/api/system.func-2

Verified 2026-06-20.
