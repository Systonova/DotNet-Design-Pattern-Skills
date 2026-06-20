# Strategy: Participants, Structure, and Framework Surface

## Participant roles and responsibilities

| Role             | Responsibility                                                                                  | Notes for C#/.NET                                                            |
| ---------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Strategy         | Declares an interface common to all supported algorithms. The Context uses this interface to call the algorithm defined by a ConcreteStrategy. | A one-method `interface`, or a `delegate`/`Func<>` type when stateless.      |
| ConcreteStrategy | Implements the algorithm using the Strategy interface.                                          | A `sealed class` per variant, or a lambda / method group for the delegate form. |
| Context          | Is configured with a ConcreteStrategy; maintains a reference to a Strategy object; may define an interface that lets Strategy access its data. | Holds the strategy via constructor injection or a settable property; delegates work to it; contains NO algorithm-selection branch. |
| Client           | Creates a ConcreteStrategy and passes it to the Context.                                         | A caller, a `Dictionary<TKey,TStrategy>` lookup, or a DI container (keyed services). |

The defining trait: the Context delegates to the Strategy and never selects the algorithm with a `switch`. Selection happens OUTSIDE the Context, by the client.

## Text UML / ASCII class diagram

```
            +---------------------+        uses        +----------------------+
            |       Context       |------------------->|     IStrategy        |
            +---------------------+                    +----------------------+
            | - strategy: IStrategy|                   | + Execute(input): T  |
            | + SetStrategy(s)     |                   +----------+-----------+
            | + DoWork(): T -------|--> strategy.Execute()        ^
            +---------------------+                              |  implements
                       ^                          +--------------+--------------+
                       | configures               |                             |
                  +----+----+            +---------+---------+        +----------+--------+
                  | Client  |----------> | ConcreteStrategyA |        | ConcreteStrategyB |
                  +---------+            +-------------------+        +-------------------+
                                         | + Execute(input)  |        | + Execute(input)  |
                                         +-------------------+        +-------------------+

Delegate form collapses IStrategy + ConcreteStrategy into a Func<TInput, TResult>:
    Context holds  Func<TInput,TResult>  and calls it directly; lambdas are the variants.
```

## Consequences (benefits and liabilities)

| Benefits                                                                 | Liabilities                                                                       |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Families of related algorithms are reusable and named.                  | Clients must know the strategies differ to choose one (leaky to the caller).      |
| Eliminates conditional statements that select behavior (OCP).           | Increased object count; one class per variant in the interface form.              |
| Provides an alternative to subclassing the Context for each behavior.    | Communication overhead: the Context may pass data the chosen strategy ignores.    |
| Strategies are independently testable and swappable at runtime.         | Over-engineering risk: a single stable algorithm needs no Strategy.               |
| The delegate form removes nearly all boilerplate in .NET.               | Stateful strategies shared as singletons must be thread-safe.                     |

## Relationship to other patterns

- **State**: structurally identical (Context delegates to a polymorphic object). Intent differs: State models behavior that changes with the object's internal state and often manages its own transitions; Strategy variants are independent and client-selected and never transition between each other.
- **Template Method**: solves the same "vary an algorithm" problem with INHERITANCE — a base class fixes the skeleton and subclasses override steps. Strategy uses COMPOSITION — vary the whole algorithm by swapping an object. Prefer Strategy for runtime swapping and to avoid a class explosion; prefer Template Method when only a step or two varies and the skeleton is fixed.
- **Bridge**: also "prefer composition", but separates an abstraction from its implementation hierarchy so both vary; Strategy swaps interchangeable algorithms behind one operation.
- **Decorator**: changes the SKIN (adds responsibilities around an object); Strategy changes the GUTS (the algorithm itself).
- **Flyweight**: stateless strategy objects are ideal flyweights — share one instance across all contexts.
- **Factory Method / Abstract Factory**: often used to CREATE the ConcreteStrategy that a Context receives.

## Strategy variants in this skill (coverage map)

1. Classic GoF interface form (`IStrategy` + `sealed` ConcreteStrategy + Context).
2. Replacing a `switch`-on-algorithm with a key->strategy dictionary.
3. Idiomatic .NET delegate form (`Func<>` strategy; lambdas as variants).
4. Runtime selection via DI keyed services (`AddKeyedSingleton` + `GetRequiredKeyedService`) and the `IEnumerable<IStrategy>` + `Key` dictionary alternative.
5. The BCL strategy: `IComparer<T>` / `Comparison<T>` for sorting.

## Framework / BCL API surface that embodies Strategy

### Comparison strategies

```csharp
namespace System.Collections.Generic
{
    public interface IComparer<in T>
    {
        int Compare(T? x, T? y);          // the swappable ordering algorithm
    }

    public interface IEqualityComparer<in T>
    {
        bool Equals(T? x, T? y);          // pluggable equality strategy
        int GetHashCode(T obj);
    }
}

namespace System
{
    public delegate int Comparison<in T>(T x, T y);   // delegate form of IComparer<T>
}

// Consumers that take a strategy:
public void List<T>.Sort(IComparer<T> comparer);
public void List<T>.Sort(Comparison<T> comparison);
public static void Array.Sort<T>(T[] array, IComparer<T>? comparer);
```

### LINQ delegate strategies

```csharp
// Each takes the algorithm as a delegate strategy.
IEnumerable<T> Where<T>(this IEnumerable<T> source, Func<T, bool> predicate);
IEnumerable<R> Select<T, R>(this IEnumerable<T> source, Func<T, R> selector);
IOrderedEnumerable<T> OrderBy<T, K>(this IEnumerable<T> source, Func<T, K> keySelector);
```

### JSON naming strategy

```csharp
namespace System.Text.Json
{
    public abstract class JsonNamingPolicy
    {
        public static JsonNamingPolicy CamelCase { get; }
        public static JsonNamingPolicy SnakeCaseLower { get; }
        public abstract string ConvertName(string name);   // override = custom strategy
    }
}
// options.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;  // swap the strategy
```

### DI keyed services (runtime strategy selection)

```csharp
namespace Microsoft.Extensions.DependencyInjection
{
    // Registration: bind each ConcreteStrategy to a key.
    IServiceCollection AddKeyedSingleton<TService, TImpl>(this IServiceCollection s, object? serviceKey);
    IServiceCollection AddKeyedScoped<TService, TImpl>(this IServiceCollection s, object? serviceKey);
    IServiceCollection AddKeyedTransient<TService, TImpl>(this IServiceCollection s, object? serviceKey);

    // Resolution by a runtime key:
    static T GetRequiredKeyedService<T>(this IServiceProvider provider, object? serviceKey) where T : notnull;
}
// Constructor injection of a specific keyed strategy:
//   public Handler([FromKeyedServices("express")] IShippingCostStrategy s) { ... }
```

## Sources

- https://dotnettutorials.net/lesson/strategy-design-pattern-csharp/
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.icomparer-1
- https://learn.microsoft.com/en-us/dotnet/api/system.comparison-1
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1
- https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonnamingpolicy
- https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#keyed-services

Verified 2026-06-20.
