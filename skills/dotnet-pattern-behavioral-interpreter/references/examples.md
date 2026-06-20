# Interpreter Pattern: Complete Runnable Examples

Each program is self-contained: full `namespace`, types, and a top-level `Main`. Targets
C# 13 / .NET 10. Expected console output is shown as a trailing comment block. Copy a single
program into a `Program.cs` of a console project (`dotnet new console`) to run it.

---

## Example 1 — Classic GoF Interpreter: boolean rule evaluator

The textbook participants: `IBooleanExpression` (AbstractExpression), `Variable`/`Constant`
(Terminals), `And`/`Or`/`Not` (Nonterminals), `Context` (variable bindings), and the `Main`
method (Client) that builds the AST and evaluates it against two different contexts.

```csharp
using System;
using System.Collections.Generic;

namespace InterpreterClassic;

public sealed class Context(IReadOnlyDictionary<string, bool> variables)
{
    public bool Lookup(string name) =>
        variables.TryGetValue(name, out var v)
            ? v
            : throw new KeyNotFoundException($"Unknown variable '{name}'");
}

public interface IBooleanExpression                        // AbstractExpression
{
    bool Interpret(Context context);
}

public sealed class Constant(bool value) : IBooleanExpression          // Terminal
{
    public bool Interpret(Context context) => value;
}

public sealed class Variable(string name) : IBooleanExpression         // Terminal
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

public static class Program
{
    public static void Main()
    {
        // Rule:  (isAdmin OR isOwner) AND NOT isLocked
        IBooleanExpression rule = new And(
            new Or(new Variable("isAdmin"), new Variable("isOwner")),
            new Not(new Variable("isLocked")));

        var owner = new Context(new Dictionary<string, bool>
        {
            ["isAdmin"] = false, ["isOwner"] = true, ["isLocked"] = false
        });
        var lockedAdmin = new Context(new Dictionary<string, bool>
        {
            ["isAdmin"] = true, ["isOwner"] = false, ["isLocked"] = true
        });

        Console.WriteLine($"owner can act?       {rule.Interpret(owner)}");
        Console.WriteLine($"locked admin can act? {rule.Interpret(lockedAdmin)}");
    }
}

/* Expected output:
owner can act?       True
locked admin can act? False
*/
```

---

## Example 2 — Arithmetic AST with a tiny postfix (RPN) parser

Shows the FULL pipeline: a parser turns a reverse-Polish sentence (text) into an AST of
Terminal (`Num`, `Var`) and Nonterminal (`Add`, `Sub`, `Mul`) nodes, then the same tree is
interpreted against different variable contexts. Parsing is kept OUT of `Interpret`.

```csharp
using System;
using System.Collections.Generic;

namespace InterpreterArithmetic;

public interface IExpr                                              // AbstractExpression
{
    int Interpret(IReadOnlyDictionary<string, int> ctx);
}

public sealed class Num(int value) : IExpr                          // Terminal
{
    public int Interpret(IReadOnlyDictionary<string, int> ctx) => value;
}

public sealed class Var(string name) : IExpr                        // Terminal
{
    public int Interpret(IReadOnlyDictionary<string, int> ctx) => ctx[name];
}

public sealed class Add(IExpr l, IExpr r) : IExpr                   // Nonterminal
{
    public int Interpret(IReadOnlyDictionary<string, int> ctx) => l.Interpret(ctx) + r.Interpret(ctx);
}

public sealed class Sub(IExpr l, IExpr r) : IExpr                   // Nonterminal
{
    public int Interpret(IReadOnlyDictionary<string, int> ctx) => l.Interpret(ctx) - r.Interpret(ctx);
}

public sealed class Mul(IExpr l, IExpr r) : IExpr                   // Nonterminal
{
    public int Interpret(IReadOnlyDictionary<string, int> ctx) => l.Interpret(ctx) * r.Interpret(ctx);
}

// Parser: text (RPN) -> AST. Separate from interpretation.
public static class RpnParser
{
    public static IExpr Parse(string sentence)
    {
        var stack = new Stack<IExpr>();
        foreach (var token in sentence.Split(' ', StringSplitOptions.RemoveEmptyEntries))
        {
            IExpr node = token switch
            {
                "+" => Combine(stack, static (l, r) => new Add(l, r)),
                "-" => Combine(stack, static (l, r) => new Sub(l, r)),
                "*" => Combine(stack, static (l, r) => new Mul(l, r)),
                _ when int.TryParse(token, out var n) => new Num(n),
                _ => new Var(token)
            };
            stack.Push(node);
        }
        return stack.Pop();
    }

    // Pop right THEN left so operand order is preserved for non-commutative ops (-, /).
    private static IExpr Combine(Stack<IExpr> s, Func<IExpr, IExpr, IExpr> make)
    {
        var right = s.Pop();
        var left = s.Pop();
        return make(left, right);
    }
}

public static class Program
{
    public static void Main()
    {
        // "x 3 + 2 *"  ==  (x + 3) * 2
        IExpr ast = RpnParser.Parse("x 3 + 2 *");

        var ctxA = new Dictionary<string, int> { ["x"] = 4 };
        var ctxB = new Dictionary<string, int> { ["x"] = 10 };

        Console.WriteLine($"(x + 3) * 2 with x=4  -> {ast.Interpret(ctxA)}");
        Console.WriteLine($"(x + 3) * 2 with x=10 -> {ast.Interpret(ctxB)}");

        // "10 4 -"  ==  10 - 4
        Console.WriteLine($"10 - 4 -> {RpnParser.Parse("10 4 -").Interpret(ctxA)}");
    }
}

/* Expected output:
(x + 3) * 2 with x=4  -> 14
(x + 3) * 2 with x=10 -> 26
10 - 4 -> 6
*/
```

> Note: the `Add` arm uses `PopTwo`; both branches preserve left/right operand order, which
> matters for `-` and (in general) division. Always nest Nonterminals to respect operand order.

---

## Example 3 — Roman-numeral parser (Terminal consumes a Context cursor)

A classic Interpreter use: each numeral place (Thousand/Hundred/Ten/One) is a Terminal that
reads and advances a shared `RomanContext` cursor. The Client chains them largest-to-smallest;
the accumulated `Total` is the interpreted value.

```csharp
using System;

namespace InterpreterRoman;

public sealed class RomanContext(string input)
{
    public string Input { get; set; } = input;
    public int Total { get; set; }
}

public abstract class RomanExpression
{
    public void Interpret(RomanContext ctx)
    {
        if (ctx.Input.Length == 0) return;

        if (ctx.Input.StartsWith(Nine())) { ctx.Total += 9 * Multiplier(); ctx.Input = ctx.Input[2..]; }
        else if (ctx.Input.StartsWith(Four())) { ctx.Total += 4 * Multiplier(); ctx.Input = ctx.Input[2..]; }
        else
        {
            if (ctx.Input.StartsWith(Five())) { ctx.Total += 5 * Multiplier(); ctx.Input = ctx.Input[1..]; }
            while (ctx.Input.StartsWith(One())) { ctx.Total += Multiplier(); ctx.Input = ctx.Input[1..]; }
        }
    }

    protected abstract string One();
    protected abstract string Four();
    protected abstract string Five();
    protected abstract string Nine();
    protected abstract int Multiplier();
}

public sealed class ThousandExpression : RomanExpression
{
    protected override string One() => "M";
    protected override string Four() => " ";   // no Roman 4000 in standard notation
    protected override string Five() => " ";
    protected override string Nine() => " ";
    protected override int Multiplier() => 1000;
}

public sealed class HundredExpression : RomanExpression
{
    protected override string One() => "C";
    protected override string Four() => "CD";
    protected override string Five() => "D";
    protected override string Nine() => "CM";
    protected override int Multiplier() => 100;
}

public sealed class TenExpression : RomanExpression
{
    protected override string One() => "X";
    protected override string Four() => "XL";
    protected override string Five() => "L";
    protected override string Nine() => "XC";
    protected override int Multiplier() => 10;
}

public sealed class OneExpression : RomanExpression
{
    protected override string One() => "I";
    protected override string Four() => "IV";
    protected override string Five() => "V";
    protected override string Nine() => "IX";
    protected override int Multiplier() => 1;
}

public static class Program
{
    // Client: the grammar tree is just the ordered list of place-value Terminals.
    private static readonly RomanExpression[] Tree =
    [
        new ThousandExpression(),
        new HundredExpression(),
        new TenExpression(),
        new OneExpression()
    ];

    private static int ToInt(string roman)
    {
        var ctx = new RomanContext(roman);
        foreach (var expr in Tree)
            expr.Interpret(ctx);
        return ctx.Total;
    }

    public static void Main()
    {
        foreach (var s in new[] { "MCMXCIV", "XLII", "III", "MMXXVI" })
            Console.WriteLine($"{s,-8} = {ToInt(s)}");
    }
}

/* Expected output:
MCMXCIV  = 1994
XLII     = 42
III      = 3
MMXXVI   = 2026
*/
```

---

## Example 4 — Idiomatic .NET: `Expression.Compile()` AND `Func<>` rule composition

The two production-grade .NET relatives side by side. Part A builds a `System.Linq.Expressions`
AST and compiles it to a fast `Func<int,int>`. Part B composes `Func<Order,bool>` predicates as
a lightweight rule engine — the delegates ARE the AST.

```csharp
using System;
using System.Linq.Expressions;

namespace InterpreterIdiomatic;

public readonly record struct Order(int Quantity, decimal UnitPrice, string Country, bool IsGift);

public static class Rule
{
    public static Func<T, bool> And<T>(Func<T, bool> a, Func<T, bool> b) => x => a(x) && b(x);
    public static Func<T, bool> Or<T>(Func<T, bool> a, Func<T, bool> b) => x => a(x) || b(x);
    public static Func<T, bool> Not<T>(Func<T, bool> a) => x => !a(x);
}

public static class Program
{
    public static void Main()
    {
        // Part A: System.Linq.Expressions AST -> compiled delegate.
        // Build  (x + 3) * 2  and compile it.
        ParameterExpression x = Expression.Parameter(typeof(int), "x");
        Expression body = Expression.Multiply(
            Expression.Add(x, Expression.Constant(3)),
            Expression.Constant(2));
        Func<int, int> compiled = Expression.Lambda<Func<int, int>>(body, x).Compile();

        Console.WriteLine($"compiled (x+3)*2 with x=4  -> {compiled(4)}");
        Console.WriteLine($"compiled (x+3)*2 with x=20 -> {compiled(20)}");

        // Part B: Func<> rule composition — a lightweight interpreter for predicates.
        // "(country is US OR is a gift) AND quantity >= 2"
        Func<Order, bool> fromUs   = o => o.Country == "US";
        Func<Order, bool> isGift   = o => o.IsGift;
        Func<Order, bool> bulk     = o => o.Quantity >= 2;
        Func<Order, bool> eligible = Rule.And(Rule.Or(fromUs, isGift), bulk);

        Order[] orders =
        [
            new(Quantity: 3, UnitPrice: 9.99m, Country: "US", IsGift: false),
            new(Quantity: 1, UnitPrice: 9.99m, Country: "US", IsGift: false),
            new(Quantity: 5, UnitPrice: 4.00m, Country: "DE", IsGift: true)
        ];

        foreach (var o in orders)
            Console.WriteLine($"Order(qty={o.Quantity}, {o.Country}, gift={o.IsGift}) eligible? {eligible(o)}");
    }
}

/* Expected output:
compiled (x+3)*2 with x=4  -> 14
compiled (x+3)*2 with x=20 -> 46
Order(qty=3, US, gift=False) eligible? True
Order(qty=1, US, gift=False) eligible? False
Order(qty=5, DE, gift=True) eligible? True
*/
```

## Sources

- DotNetTutorials, Interpreter Design Pattern in C#:
  https://dotnettutorials.net/lesson/interpreter-design-pattern/
- Microsoft Learn, Expression Trees (C#):
  https://learn.microsoft.com/dotnet/csharp/advanced-topics/expression-trees/
- Microsoft Learn, `System.Linq.Expressions.Expression`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.expression
- Microsoft Learn, `LambdaExpression.Compile`:
  https://learn.microsoft.com/dotnet/api/system.linq.expressions.lambdaexpression.compile
- Microsoft Learn, `System.Func-2` delegate:
  https://learn.microsoft.com/dotnet/api/system.func-2

Verified 2026-06-20.
