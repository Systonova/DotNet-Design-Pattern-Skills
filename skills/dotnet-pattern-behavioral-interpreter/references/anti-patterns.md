# Interpreter Pattern: Anti-patterns, Why They Fail in .NET, and Fixes

Each entry: the symptom, the WRONG code, why it fails specifically in C#/.NET, and the FIX.

---

## 1. Using Interpreter for a complex or growing grammar

**Symptom:** Dozens of expression classes, tangled precedence handling, new bugs every time the
grammar changes. You are reimplementing a compiler front-end by hand.

**WRONG:**

```csharp
// A "small" calculator that grew: precedence, parentheses, functions, unary minus...
// now 30+ Nonterminal classes and a fragile hand-written recursive-descent parser
// glued into the same types. Every new operator touches parsing AND evaluation.
public sealed class PowExpression(IExpr b, IExpr e) : IExpr { /* ... */ }
public sealed class FuncCallExpression(string name, IExpr[] args) : IExpr { /* ... */ }
// ... and the parser keeps breaking on precedence and associativity.
```

**Why it fails in .NET:** Interpreter's documented liability is exactly this — it does NOT scale
to complex grammars. You get class explosion, and precedence/associativity errors are easy to
introduce and hard to spot. .NET already ships better tools for this tier.

**FIX:** For a real language, generate the parser/AST with **ANTLR** (`Antlr4.Runtime`), or use
**Roslyn scripting** for C#-like expressions. Keep hand-written Interpreter only for tiny,
stable grammars.

```csharp
using Microsoft.CodeAnalysis.CSharp.Scripting;

// Full expression language, no hand-rolled parser:
int result = await CSharpScript.EvaluateAsync<int>("(2 + 3) * Math.Max(4, 1)");  // 25
```

---

## 2. Hand-assembling `Expression` trees when a `Func<>` or `switch` suffices

**Symptom:** Heavyweight `System.Linq.Expressions` plumbing to evaluate a rule that is just a
predicate or a small fixed computation.

**WRONG:**

```csharp
using System.Linq.Expressions;

// Overkill: build an expression tree to test "age >= 18".
ParameterExpression p = Expression.Parameter(typeof(int), "age");
var body = Expression.GreaterThanOrEqual(p, Expression.Constant(18));
Func<int, bool> isAdult = Expression.Lambda<Func<int, bool>>(body, p).Compile();
```

**Why it fails in .NET:** `Expression` assembly is verbose, allocates, and the one-time
`Compile()` costs far more than the check it produces. It buys nothing unless the expression is
DATA built at runtime and reused many times.

**FIX:** Write the delegate directly. Reserve `Expression.Compile()` for trees you build from
external data (user-entered rules, query providers) and cache.

```csharp
Func<int, bool> isAdult = age => age >= 18;          // done.
```

---

## 3. Rebuilding the AST on every evaluation

**Symptom:** The same sentence is parsed into a fresh tree (or recompiled) on every call, in a
hot path.

**WRONG:**

```csharp
public bool Evaluate(string rule, Context ctx)
{
    IBooleanExpression ast = Parse(rule);   // re-parses the SAME rule every call
    return ast.Interpret(ctx);
}
```

**Why it fails in .NET:** Parsing (and especially `Expression.Compile()`, which emits IL) is far
more expensive than interpreting an existing tree. Doing it per call dominates runtime and
allocates garbage each time.

**FIX:** Parse/compile ONCE, cache the AST or compiled delegate keyed by the rule text, then
interpret many times.

```csharp
private static readonly ConcurrentDictionary<string, IBooleanExpression> _cache = new();

public bool Evaluate(string rule, Context ctx) =>
    _cache.GetOrAdd(rule, Parse).Interpret(ctx);
```

---

## 4. Putting parsing/tokenizing inside `Interpret`

**Symptom:** Node classes both parse text and evaluate, so you cannot test evaluation without
feeding raw strings, and you cannot reuse the AST.

**WRONG:**

```csharp
public sealed class AddExpression(string raw) : IExpr
{
    public int Interpret(Context ctx)
    {
        var parts = raw.Split('+');                 // parsing leaked into evaluation
        return int.Parse(parts[0]) + int.Parse(parts[1]);
    }
}
```

**Why it fails in .NET:** Mixing the two responsibilities defeats the whole point — the AST is
supposed to be a reusable representation. You re-parse on every `Interpret`, cannot compose
nodes, and cannot unit-test evaluation in isolation. It also violates single responsibility.

**FIX:** Separate the parser (text -> AST) from the interpreter (AST -> value). Nodes hold
already-parsed child `IExpr`s.

```csharp
public sealed class Add(IExpr left, IExpr right) : IExpr   // holds children, no parsing
{
    public int Interpret(Context ctx) => left.Interpret(ctx) + right.Interpret(ctx);
}
// A dedicated parser produces: new Add(new Num(1), new Num(2))
```

---

## 5. A mutable, shared global `Context`

**Symptom:** `Context` is a `static` singleton holding the input cursor or variable bindings.
Concurrent or nested evaluations corrupt each other.

**WRONG:**

```csharp
public static class GlobalContext
{
    public static string Input = "";     // shared parsing cursor — not thread-safe
    public static int Total;
}
```

**Why it fails in .NET:** Static mutable state is shared across all threads and all evaluations.
Two requests parsing different sentences race on `Input`/`Total`; results are nondeterministic.
In ASP.NET Core (inherently multi-threaded) this is a classic data-corruption bug.

**FIX:** Create one Context per evaluation/parse and pass it through `Interpret`. No shared
mutable state.

```csharp
var ctx = new RomanContext("MCMXCIV");   // local, per-call
foreach (var expr in tree) expr.Interpret(ctx);
int value = ctx.Total;
```

---

## 6. Using Interpreter when you really need a Visitor

**Symptom:** Every node class accumulates more and more operations — `Interpret`, `Print`,
`Validate`, `Optimize`, `ToSql` — and you edit every class whenever you add an operation.

**WRONG:**

```csharp
public interface IExpr
{
    int Interpret(Context ctx);
    string Print();          // added later
    bool Validate();         // added later
    string ToSql();          // added later — now EVERY node must change again
}
```

**Why it fails in .NET:** Interpreter is for ONE operation (evaluation) per node. Open-ended
operations spread across many node types is the textbook motivation for **Visitor** — folding
them all into the nodes violates the open/closed principle and bloats the hierarchy.

**FIX:** Keep `Interpret` on the nodes if that is the core operation; move additional operations
into a Visitor (`IExpr.Accept(IExprVisitor v)`), or use a modern `switch` expression over a
sealed/`record` node hierarchy. See `dotnet-pattern-behavioral-visitor`.

```csharp
public abstract record Expr;
public sealed record Num(int Value) : Expr;
public sealed record Add(Expr Left, Expr Right) : Expr;

static int Eval(Expr e) => e switch          // one operation, externalized
{
    Num n     => n.Value,
    Add(var l, var r) => Eval(l) + Eval(r),
    _ => throw new NotSupportedException()
};
```

---

## 7. Ignoring operator precedence and associativity when building the AST

**Symptom:** `2 + 3 * 4` evaluates to 20 instead of 14, or `10 - 4 - 3` gives 9 instead of 3,
because the parser nested Nonterminals wrong.

**WRONG:**

```csharp
// Naive left-to-right build ignoring precedence:
// parses "2 + 3 * 4" as ((2 + 3) * 4) = 20  -- WRONG
IExpr ast = new Mul(new Add(new Num(2), new Num(3)), new Num(4));
```

**Why it fails in .NET:** The AST shape IS the meaning. If precedence/associativity are not
encoded in how Nonterminals nest, the interpreter computes a different, valid-looking-but-wrong
answer. The compiler cannot catch this; it is a logic bug.

**FIX:** Encode precedence in the grammar/parser (e.g. precedence-climbing or distinct grammar
levels for `term`/`factor`), or sidestep the issue with an unambiguous notation such as RPN
(see Example 2). For `2 + 3 * 4`:

```csharp
// Correct nesting: multiplication binds tighter than addition.
IExpr ast = new Add(new Num(2), new Mul(new Num(3), new Num(4)));   // = 14
```

## Sources

- DotNetTutorials, Interpreter Design Pattern in C#:
  https://dotnettutorials.net/lesson/interpreter-design-pattern/
- Microsoft Learn, Expression Trees (C#):
  https://learn.microsoft.com/dotnet/csharp/advanced-topics/expression-trees/
- Microsoft Learn, `LambdaExpression.Compile`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.lambdaexpression.compile
- Microsoft Learn, Pattern matching (`switch` expression):
  https://learn.microsoft.com/dotnet/csharp/language-reference/operators/patterns
- Microsoft Learn, `System.Func-2` delegate:
  https://learn.microsoft.com/dotnet/api/system.func-2

Verified 2026-06-20.
