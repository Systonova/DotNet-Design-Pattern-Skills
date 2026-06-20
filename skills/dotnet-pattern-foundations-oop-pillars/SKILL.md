---
name: dotnet-pattern-foundations-oop-pillars
description: >
  Use when you need to model a domain with classes and are unsure how to hide
  state, expose intent, share behavior, or vary it at runtime, e.g. "should this
  be a public field or a property", "abstract class or interface", "how do I stop
  callers mutating my internal list", "what does virtual/override actually do", or
  "why is my collection getting changed from outside". Grounds the four pillars of
  object-oriented programming in modern C# so the GoF patterns and SOLID make sense.
  Prevents the classic mistakes: public mutable fields, leaking internal collections,
  deep inheritance where composition fits, and confusing overloading with overriding.
  Covers encapsulation (access modifiers, properties, invariants, readonly/init),
  abstraction (abstract class vs interface), inheritance (virtual/override/sealed/
  abstract/base, is-a), and polymorphism (virtual dispatch, overriding vs overloading,
  generics as parametric polymorphism). Targets C# 13 / .NET 10.
  Keywords: OOP, object oriented programming, four pillars, encapsulation, abstraction,
  inheritance, polymorphism, access modifiers, public private protected internal,
  property vs field, auto property, readonly init required, invariants, abstract class
  vs interface, virtual override sealed base, is-a relationship, method overriding vs
  overloading, virtual dispatch, runtime polymorphism, subtype polymorphism, generics,
  parametric polymorphism, encapsulate collection, IReadOnlyList, how do I hide state.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# The Four Pillars of OOP in C#

Encapsulation, abstraction, inheritance, and polymorphism: the four properties that let object-oriented C# bundle state with behavior, hide detail behind contracts, reuse code, and vary it at runtime.

## Quick Reference

| Pillar | Intent (one line) | Primary C# constructs |
| --- | --- | --- |
| Encapsulation | Bundle state with the code that guards it; hide the fields, expose a controlled surface. | `private`/`protected`/`internal` fields, properties, `init`, `readonly`, `required`, `IReadOnlyList<T>` |
| Abstraction | Expose *what* a type does, not *how*; depend on intent. | `interface`, `abstract class`, `abstract` members |
| Inheritance | Share and specialize behavior along an "is-a" relationship. | `class B : A`, `virtual`, `override`, `sealed`, `abstract`, `base` |
| Polymorphism | One reference type, many runtime behaviors. | `virtual`/`override` dispatch, overloading, generics `<T>` |

These four are NOT academic trivia: every GoF pattern is built from them. Strategy/State/Template Method are polymorphism + abstraction; the Liskov Substitution and Open/Closed principles are rules *about* inheritance and polymorphism; "favor composition" is a rule about *when not* to use inheritance. Learn the pillars and the patterns stop looking like magic.

## Decision Tree

```
Should this member be a field or a property?
  Exposed outside the class at all? ............ property (or private field)
  Internal, never seen by callers? ............. private field is fine
  Public and you might add validation later? ... property (changing field->property
                                                 is a breaking ABI change; start with property)

Abstract class or interface?
  Need to share IMPLEMENTATION (state + default methods) across subtypes? ... abstract class
  Only a CONTRACT, and a type may need several of them? ..................... interface
  A type is fundamentally one thing but plays many roles? .................. interfaces (multiple)
  There is real "is-a" identity and a common base state? .................. abstract class
  (C# allows ONE base class but MANY interfaces. Default to interface; reach
   for abstract class only when shared state/implementation earns it.)

virtual or sealed?
  Subtypes must be able to replace this behavior? ........... virtual
  This method/class must NOT be overridden (correctness/security)? ... sealed
  Default a class to sealed; open it (virtual / unsealed) deliberately.

Inheritance or composition?
  Genuine, permanent "is-a" with substitutability? ......... inheritance (carefully)
  "has-a" / "uses-a" / behavior you want to swap? .......... composition
                          -> dotnet-pattern-foundations-composition-over-inheritance
```

## Structure

The four pillars map onto concrete C# constructs:

- Encapsulation -> access modifiers + properties: `private`/`protected`/`internal`/`public`, auto-properties, `{ get; init; }`, `readonly` fields, `required` members, returning `IReadOnlyList<T>` instead of `List<T>`.
- Abstraction -> `interface` (pure contract) and `abstract class` (partial implementation); `abstract` members force subclasses to supply behavior.
- Inheritance -> `class Derived : Base`; `virtual` marks an overridable member, `override` replaces it, `sealed` closes it, `abstract` demands it, `base` calls the parent.
- Polymorphism -> runtime (virtual dispatch through a base reference), compile-time (method *overloading*), and parametric (generics `<T>`).

## Pillars

### 1. Encapsulation

Hide fields behind a controlled surface so the object enforces its own invariants. ALWAYS keep fields `private` and expose them through properties; NEVER expose `public` mutable fields.

```csharp
using System;
using System.Collections.Generic;

public sealed class BankAccount
{
    private decimal _balance;                       // private state
    private readonly List<string> _entries = [];    // never handed out directly

    public BankAccount(decimal opening)
    {
        if (opening < 0) throw new ArgumentOutOfRangeException(nameof(opening));
        _balance = opening;
    }

    public decimal Balance => _balance;             // read-only computed property
    public IReadOnlyList<string> Entries => _entries; // expose a read-only VIEW

    public void Deposit(decimal amount)
    {
        if (amount <= 0) throw new ArgumentOutOfRangeException(nameof(amount));
        _balance += amount;                         // invariant enforced HERE
        _entries.Add($"+{amount}");
    }

    public bool TryWithdraw(decimal amount)
    {
        if (amount <= 0 || amount > _balance) return false;
        _balance -= amount;
        _entries.Add($"-{amount}");
        return true;
    }
}
```

Access modifiers (least to most visible): `private` (this type), `private protected` (this type or derived in same assembly), `protected` (this type or derived), `internal` (this assembly), `protected internal` (derived OR same assembly), `public` (everyone). Default to the narrowest that works.

`init` and `readonly` make immutability cheap. `required` forces the caller to set a member without a constructor parameter:

```csharp
public sealed class Money
{
    public required decimal Amount { get; init; }   // must be set; cannot change after
    public required string Currency { get; init; }
}

var m = new Money { Amount = 9.99m, Currency = "USD" }; // ok
// m.Amount = 1m;   // compile error: init-only
```

Encapsulating collections: return `IReadOnlyList<T>`/`IReadOnlyDictionary<TKey,TValue>` (or call `.AsReadOnly()`), never the backing `List<T>`. Returning the live list lets callers mutate your state behind your back (see anti-patterns).

### 2. Abstraction

Expose intent, hide mechanism. A caller of `INotificationChannel.Send` should not know whether it is email, SMS, or a log line.

```csharp
public interface INotificationChannel        // pure contract: WHAT, not HOW
{
    void Send(string to, string message);
}

public sealed class EmailChannel : INotificationChannel
{
    public void Send(string to, string message) => /* SMTP detail hidden */ Log(to, message);
    private static void Log(string to, string m) => System.Console.WriteLine($"email {to}: {m}");
}
```

Use an `abstract class` when subtypes share implementation and state, not just a contract:

```csharp
public abstract class Shape
{
    public abstract double Area();                  // every shape MUST define this
    public string Describe() => $"{GetType().Name} area={Area():0.00}"; // shared default
}

public sealed class Circle(double r) : Shape
{
    public override double Area() => System.Math.PI * r * r;
}
```

ALWAYS depend on the abstraction (`Shape`, `INotificationChannel`) in calling code, not the concrete type. That is what makes Strategy, Dependency Injection, and the Open/Closed principle possible.

### 3. Inheritance

Model a true "is-a" relationship and share base behavior. `virtual` opens a member to overriding; `override` replaces it; `base` calls up; `sealed` stops further overriding; `abstract` forces it.

```csharp
public abstract class Employee(string name)
{
    public string Name => name;
    public virtual decimal MonthlyPay() => 0m;      // overridable default
    public abstract string Role { get; }            // each subtype supplies this
}

public class SalariedEmployee(string name, decimal annual) : Employee(name)
{
    public override decimal MonthlyPay() => annual / 12m;
    public override string Role => "Salaried";
}

public sealed class Manager(string name, decimal annual, decimal bonus)
    : SalariedEmployee(name, annual)
{
    // base.MonthlyPay() reuses the parent calculation, then adds to it.
    public override decimal MonthlyPay() => base.MonthlyPay() + bonus / 12m;
    public override string Role => "Manager";       // sealed class: no deeper override
}
```

Use inheritance ONLY for genuine "is-a" with substitutability (a `Manager` *is an* `Employee`). For "has-a" or swappable behavior, prefer composition. Keep hierarchies shallow; deep chains are fragile (see `dotnet-pattern-foundations-composition-over-inheritance`).

### 4. Polymorphism

One base reference, many runtime types. The call site names `Employee`; the runtime dispatches to the actual subtype's `override` (subtype / runtime polymorphism via virtual dispatch).

```csharp
using System;
using System.Collections.Generic;

var staff = new List<Employee>
{
    new SalariedEmployee("Ada", 120_000m),
    new Manager("Lin", 150_000m, 30_000m),
};

foreach (Employee e in staff)                       // static type Employee...
    Console.WriteLine($"{e.Role}: {e.MonthlyPay():0.00}"); // ...dynamic dispatch picks the override
```

Distinguish two compile-time-vs-runtime mechanisms:

- Method **overriding** (runtime): same signature, `virtual` base + `override` derived; chosen by the object's runtime type.
- Method **overloading** (compile-time): same name, *different* parameter lists; chosen by the compiler from the argument types.

```csharp
public sealed class Printer
{
    public void Print(int n) => System.Console.WriteLine($"int {n}");
    public void Print(string s) => System.Console.WriteLine($"str {s}"); // overload, not override
}
```

Generics are **parametric polymorphism**: one piece of code works over many types without inheritance. `List<T>`, `Span<T>`, and `Repository<TEntity>` are type-safe for every `T` from a single definition. Prefer a generic over an `object`-typed API or a copy-pasted class per type.

```csharp
public static T Max<T>(T a, T b) where T : System.IComparable<T>
    => a.CompareTo(b) >= 0 ? a : b;                 // works for int, string, DateTime, ...
```

## .NET in the wild

The BCL is the canonical worked example of all four pillars.

- Polymorphism : `object.ToString()`, `Equals`, and `GetHashCode` are `virtual`; every type overrides them and `Console.WriteLine(obj)` dispatches at runtime. `Stream` exposes `Read`/`Write` overridden by `FileStream`, `MemoryStream`, `NetworkStream`.
- Encapsulation : properties are everywhere — `List<T>.Count`, `string.Length`, `DateTime.Now` are get-only properties guarding hidden state, never public fields.
- Abstraction : `IDisposable` (one method, `Dispose`, hides cleanup) and `IEnumerable<T>` (iterate without knowing the backing structure) are pure contracts the whole framework depends on.
- Inheritance : the `Exception` hierarchy — `Exception` -> `SystemException` -> `ArgumentException` -> `ArgumentNullException` — lets `catch (ArgumentException)` handle a whole family via a true is-a relationship.

## Anti-patterns (summary)

Full detail in `references/anti-patterns.md`.

- NEVER expose `public` mutable fields; they bypass validation and break binary compatibility when you later need a property.
- NEVER return your backing `List<T>`/array from a property; callers mutate your internal state. Return `IReadOnlyList<T>` or a copy.
- NEVER build deep inheritance hierarchies (4+ levels) for code reuse; they are rigid and fragile. Use composition.
- NEVER use inheritance for "has-a"/"uses-a" relationships; that is not an is-a and violates Liskov.
- NEVER let an abstraction leak its implementation (e.g. an `IRepository` returning `IQueryable` or `SqlException`); callers then couple to the detail you tried to hide.
- NEVER confuse overloading (compile-time, different parameters) with overriding (runtime, `virtual`/`override`); and NEVER hide a base member with `new` when you meant to `override`.
- NEVER leave a base class open (unsealed, public virtuals) without intending it; default to `sealed`.

## Cross-references

- `dotnet-pattern-foundations-composition-over-inheritance` — when to favor composition over the inheritance pillar, and the Fragile Base Class problem.
- `dotnet-pattern-principles-solid-overview` — the SOLID principles that govern how to *use* inheritance and polymorphism safely.
- `dotnet-pattern-core-overview` — how the pillars underpin the whole pattern catalog and how to choose a pattern.

## Sources

- DotNetTutorials Object-Oriented Programming (OOPs) in C#: https://dotnettutorials.net/lesson/object-oriented-programming-csharp/
- DotNetTutorials Encapsulation in C#: https://dotnettutorials.net/lesson/encapsulation-csharp/
- DotNetTutorials Polymorphism in C#: https://dotnettutorials.net/lesson/polymorphism-csharp/
- Object-oriented programming (C#): https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/
- Access modifiers (C#): https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers
- Polymorphism (C#): https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/polymorphism

Verified 2026-06-20.
