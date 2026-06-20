---
name: dotnet-pattern-behavioral-strategy
description: >
  Use when you have several interchangeable ways to do one thing and want to pick
  one at runtime without a growing switch/if-else, or when you catch yourself saying
  "I need to support multiple algorithms / output formats / pricing rules / sorting
  orders and swap them based on configuration or input".
  Prevents conflating Strategy with State (Strategy is independent and client-chosen;
  State is transition-aware and self-driven), and prevents writing a heavyweight
  interface hierarchy where a `Func<>` delegate is the idiomatic .NET answer.
  Covers intent, Strategy/ConcreteStrategy/Context participants, replacing
  conditional-on-algorithm with strategies, the delegate (`Func<>`) form, selecting
  a strategy at runtime via DI (keyed services / dictionary), and Strategy vs State
  vs Template Method. Targets C# 13 / .NET 10.
  Keywords: strategy pattern, policy pattern, interchangeable algorithms,
  pluggable behavior, swap algorithm at runtime, replace switch with strategy,
  Func delegate strategy, IComparer Comparison, JsonNamingPolicy, keyed services,
  how do I support multiple algorithms at runtime, how do I pick behavior by config,
  multiple output formats, pricing rules engine, sorting order selection.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Strategy Design Pattern

Define a family of algorithms, encapsulate each one, and make them interchangeable so the algorithm varies independently of the clients that use it.

## Quick Reference

| GoF role        | Responsibility                                              | Idiomatic C# construct                                    |
| --------------- | ---------------------------------------------------------- | --------------------------------------------------------- |
| Strategy        | Declares the common operation all variants implement       | `interface` with one method, OR a `Func<>`/delegate type  |
| ConcreteStrategy| One specific algorithm implementation                      | `sealed class : IStrategy`, OR a lambda / method group    |
| Context         | Holds a Strategy and delegates the work to it              | Class with a `IStrategy` field/property set via ctor/DI   |
| Client          | Picks which ConcreteStrategy the Context will use          | Caller, DI container, or a `Dictionary`/keyed-service map  |

| Use Strategy when...                                          | Avoid Strategy when...                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------- |
| Several variants of an algorithm differ only in behavior     | There is only one algorithm and never will be more            |
| A `switch`/`if` selects behavior by a type-of-algorithm flag | The branches share most logic and differ only in one step (use Template Method) |
| The chosen behavior must change at runtime / per request     | The object must change behavior as its OWN state evolves (use State) |
| Callers should plug in behavior without editing the Context  | The "strategies" need to call each other or trigger transitions |

## Decision Tree

```
Should I use Strategy here?
├─ Do I have 2+ interchangeable ways to perform ONE conceptual operation?
│   ├─ No  -> Not Strategy.
│   └─ Yes -> continue
├─ Is the choice made by the CLIENT / config / input (not by the object's own state)?
│   ├─ No, the object transitions itself between behaviors -> use State.
│   └─ Yes -> continue
├─ Does the variant need state, multiple methods, or DI dependencies?
│   ├─ No  (stateless, single method) -> use a Func<>/delegate strategy.
│   └─ Yes -> use an interface-based strategy (one sealed class per variant).
└─ Do variants share a skeleton and differ in only a step or two?
    └─ Yes -> consider Template Method (inheritance) instead of Strategy (composition).
```

```
Strategy vs State vs Template Method
├─ Who selects the behavior?
│   ├─ Client/config picks, variants are peers, no transitions -> Strategy.
│   └─ The object swaps its own behavior as a reaction to events  -> State.
└─ How is the variation wired?
    ├─ Composition: Context HOLDS a strategy object -> Strategy.
    └─ Inheritance: subclass OVERRIDES a step of a fixed algorithm -> Template Method.
```

## Structure

- **Strategy** -> a one-method `interface` (e.g. `IShippingCostStrategy`) or a delegate (`Func<Order, decimal>`).
- **ConcreteStrategy** -> a `sealed class` implementing the interface, or a lambda/method group for the delegate form.
- **Context** -> a class that owns a `Strategy` reference and exposes a method that delegates to it; never branches on an algorithm flag itself.
- **Client / Selector** -> chooses the strategy: directly, via a `Dictionary<TKey, TStrategy>`, or via DI keyed services (`[FromKeyedServices]` / `GetKeyedService`).

## Patterns

### 1. Classic GoF interface form

The Context delegates to a Strategy interface. Concrete strategies are swappable.

```csharp
public interface IShippingCostStrategy
{
    decimal Calculate(decimal weightKg);
}

public sealed class StandardShipping : IShippingCostStrategy
{
    public decimal Calculate(decimal weightKg) => 5m + weightKg * 1.0m;
}

public sealed class ExpressShipping : IShippingCostStrategy
{
    public decimal Calculate(decimal weightKg) => 12m + weightKg * 2.5m;
}

public sealed class ShippingContext(IShippingCostStrategy strategy)
{
    private IShippingCostStrategy _strategy = strategy;

    public void SetStrategy(IShippingCostStrategy strategy) => _strategy = strategy;

    public decimal Quote(decimal weightKg) => _strategy.Calculate(weightKg);
}

// var ctx = new ShippingContext(new StandardShipping());
// ctx.Quote(3m);                 // 8.0
// ctx.SetStrategy(new ExpressShipping());
// ctx.Quote(3m);                 // 19.5
```

### 2. Replacing a switch-on-algorithm with strategies

The smell: a method that branches on a "kind of algorithm" flag. ALWAYS replace this with a strategy lookup so adding a variant does not edit the Context (Open/Closed Principle).

```csharp
// BEFORE: the Context decides the algorithm itself.
public decimal Quote(string method, decimal weightKg) => method switch
{
    "standard" => 5m + weightKg * 1.0m,
    "express"  => 12m + weightKg * 2.5m,
    _ => throw new ArgumentOutOfRangeException(nameof(method))
};

// AFTER: a map from key to strategy. Adding "overnight" never touches Quote().
private static readonly IReadOnlyDictionary<string, IShippingCostStrategy> Strategies =
    new Dictionary<string, IShippingCostStrategy>(StringComparer.OrdinalIgnoreCase)
    {
        ["standard"] = new StandardShipping(),
        ["express"]  = new ExpressShipping(),
    };

public decimal Quote(string method, decimal weightKg) =>
    Strategies.TryGetValue(method, out var s)
        ? s.Calculate(weightKg)
        : throw new ArgumentOutOfRangeException(nameof(method));
```

### 3. Idiomatic .NET form: Strategy as a `Func<>`/delegate

For a STATELESS, single-method strategy, an interface is ceremony. In .NET the strategy IS a delegate. RECOMMENDED for this case; use the interface form (pattern 1) only when the strategy needs DI, state, or multiple methods.

```csharp
public sealed class ShippingService
{
    private Func<decimal, decimal> _calculate;

    public ShippingService(Func<decimal, decimal> calculate) => _calculate = calculate;

    public void Use(Func<decimal, decimal> calculate) => _calculate = calculate;

    public decimal Quote(decimal weightKg) => _calculate(weightKg);
}

// Strategies are just lambdas or method groups — no class per variant.
// var svc = new ShippingService(w => 5m + w);
// svc.Quote(3m);                       // 8.0
// svc.Use(w => 12m + w * 2.5m);
// svc.Quote(3m);                       // 19.5
```

### 4. Selecting a strategy at runtime via DI keyed services

.NET 8+ supports keyed services. Register each strategy under a key, then resolve by a runtime value. This is the production-grade form of pattern 2.

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddKeyedSingleton<IShippingCostStrategy, StandardShipping>("standard");
services.AddKeyedSingleton<IShippingCostStrategy, ExpressShipping>("express");
var provider = services.BuildServiceProvider();

string method = "express";                              // from config/request
var strategy = provider.GetRequiredKeyedService<IShippingCostStrategy>(method);
decimal quote = strategy.Calculate(3m);                 // 19.5
```

For a dictionary-of-strategies alternative (no keyed services), inject `IEnumerable<IShippingCostStrategy>` and have each strategy expose a `Key`, then build a `Dictionary` in the constructor. See `references/examples.md`.

### 5. The BCL strategy: `IComparer<T>` / `Comparison<T>`

Sorting is Strategy: `List<T>.Sort` and `Array.Sort` delegate the comparison algorithm to a pluggable strategy. The interface form is `IComparer<T>`; the delegate form is `Comparison<T>` — the same dual the pattern describes.

```csharp
var names = new List<string> { "bob", "Alice", "carol" };

names.Sort(StringComparer.OrdinalIgnoreCase);            // interface strategy
// Alice, bob, carol

names.Sort((a, b) => b.Length.CompareTo(a.Length));      // delegate strategy
// longest first
```

## .NET in the wild

- **`IComparer<T>` / `Comparison<T>`** passed to `List<T>.Sort`, `Array.Sort`, `OrderBy` — the canonical Strategy in the BCL (interface AND delegate variants).
- **`Func<>` predicates / selectors in LINQ** — `Where(predicate)`, `Select(selector)`, `OrderBy(keySelector)` take the algorithm as a delegate strategy.
- **`IEqualityComparer<T>`** — pluggable equality/hashing strategy for `Dictionary`, `HashSet`, `Distinct`, `GroupBy`.
- **`JsonNamingPolicy`** (`System.Text.Json`) — `JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase` swaps the name-conversion algorithm.
- **ASP.NET Core authorization** — `IAuthorizationHandler` / policy handlers are interchangeable authorization strategies selected by policy name.
- **Resilience policies (Polly / `Microsoft.Extensions.Http.Resilience`)** — retry, circuit-breaker, and timeout are pluggable strategies composed onto an `HttpClient`.
- **`ILogger` providers** — the configured provider is the logging strategy chosen at startup.

## Anti-patterns (summary)

- NEVER keep a `switch`/`if-else` on an algorithm flag inside the Context — that is exactly the conditional Strategy exists to remove. Map key -> strategy instead.
- NEVER write a one-method interface + a class per variant when the variant is stateless — use a `Func<>` delegate; the class-per-lambda is pure ceremony.
- NEVER use Strategy where the object drives its OWN behavior changes through transitions — that is State, not Strategy.
- NEVER let strategies call each other or know about the Context's other strategies — they must be independent peers.
- NEVER use Strategy when the variants share a skeleton and differ in one step — that is Template Method (inheritance), and Strategy adds needless indirection.
- NEVER make the Context responsible for CHOOSING the strategy when the client should inject it — leaks the variation back into the Context.
- NEVER `new` a strategy deep inside the Context; inject it (constructor/DI) so it stays testable and swappable.

## Cross-references

- `dotnet-pattern-behavioral-state` — same shape, but the object transitions its own behavior.
- `dotnet-pattern-behavioral-template-method` — vary one step via inheritance instead of composing a whole algorithm.
- `dotnet-pattern-structural-bridge` — also composition over inheritance, but separates abstraction from implementation rather than swapping algorithms.
- `dotnet-pattern-architectural-dependency-injection` — keyed services and lifetimes for selecting strategies at runtime.
- `dotnet-pattern-core-overview` — pattern catalog and selection guidance.

## Sources

- https://dotnettutorials.net/lesson/strategy-design-pattern-csharp/
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.icomparer-1
- https://learn.microsoft.com/en-us/dotnet/api/system.comparison-1
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1
- https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonnamingpolicy
- https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#keyed-services

Verified 2026-06-20.
