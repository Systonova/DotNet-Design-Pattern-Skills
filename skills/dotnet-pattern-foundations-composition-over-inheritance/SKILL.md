---
name: dotnet-pattern-foundations-composition-over-inheritance
description: >
  Use when you are building a class hierarchy and feel tempted to subclass to
  reuse code, when you have a deep inheritance tree that breaks every time the
  base class changes, when a base-class change silently breaks subclasses, or
  when you ask "should this be a base class or a field?", "how do I share
  behavior without inheriting?", or "why is my inheritance hierarchy so
  fragile?".
  Prevents the Fragile Base Class Problem, brittle deep hierarchies, Liskov
  violations from forced is-a relationships, and reaching for inheritance when
  has-a delegation is the right tool.
  Covers composition vs inheritance, has-a vs is-a, the Fragile Base Class
  Problem, single-inheritance / interface-only multiple inheritance in C#,
  delegating to injected collaborators, programming to interfaces, and when
  inheritance IS still appropriate. Targets C# 13 / .NET 10.
  Keywords: composition over inheritance, favor composition, has-a vs is-a,
  fragile base class problem, FBC, inheritance abuse, deep class hierarchy,
  brittle base class, override breaks invariant, single inheritance C#,
  multiple inheritance, diamond problem, delegate to collaborator, program to
  interface, prefer composition, how do I reuse code without subclassing,
  why is my base class breaking subclasses, when to use inheritance.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Composition over Inheritance

Intent: Favor object composition (has-a, delegating to collaborators held as
fields) over class inheritance (is-a, extending a base class) to reuse behavior,
because composition keeps coupling low and survives change, whereas inheritance
welds a subclass to its base class's implementation details.

## Quick Reference

| Concept | Inheritance (is-a) | Composition (has-a) |
| --- | --- | --- |
| Relationship | `class Car : Vehicle` | `class Car { private readonly IEngine _engine; }` |
| Reuse mechanism | Inherit base members | Delegate to a held collaborator |
| Coupling | Tight: subclass binds to base internals | Loose: depends only on an interface |
| Flexibility | Fixed at compile time | Swappable at runtime via injection |
| Multiple sources | Single base class only (C#) | Any number of collaborators |
| Change blast radius | Base change ripples to all subclasses | Change isolated behind interface |

| Use inheritance when | Use composition when |
| --- | --- |
| A genuine, permanent is-a holds (`Square` is a `Shape`) | The relationship is "uses" or "has" |
| The base is stable and designed for extension | The base would change for unrelated reasons |
| Template Method: base owns the algorithm skeleton | You want to swap behavior at runtime |
| Subtype is fully substitutable (LSP holds) | You only want to borrow some methods |

## Decision Tree

```
Should I inherit from this type?
|
+-- Is "subclass IS-A base" true for the WHOLE lifetime, with no exceptions?
|     NO  -> compose. Hold the type as a field; delegate.
|     YES -> continue
|
+-- Can the subclass be used ANYWHERE the base is, without surprises (LSP)?
|     NO  -> compose. Forced is-a will break callers.
|     YES -> continue
|
+-- Is the base designed for inheritance (sealed? virtual hooks? documented)?
|     NO  -> compose, or the base author will break you later (FBC).
|     YES -> continue
|
+-- Do I need behavior from MORE than one type?
      YES -> compose (C# has single inheritance) or use interfaces.
      NO  -> inheritance is acceptable; prefer Template Method shape.
```

```
"I just want to reuse these methods"  -> that is NOT a reason to inherit.
   Reuse via inheritance imports the base's invariants and bugs too.
   Compose: hold an instance, call the methods you want.
```

## Structure

- Component interface: the abstraction the client programs against (`IWeapon`,
  `IEngine`, `ILogger`). Maps to a C# `interface`.
- Concrete collaborator: a class implementing the interface (`Sword`,
  `V8Engine`). Maps to a `sealed class : IInterface`.
- Composite host: the class that HAS-A collaborator, stored as a `private
  readonly` field, usually injected via the constructor. Delegates work to it.
- Client: constructs the host with a chosen collaborator (or lets DI do it).

The host never says `class Player : Sword`. It says
`class Player(IWeapon weapon)` and calls `weapon.Attack()`.

## Patterns

### 1. WRONG: inheritance for reuse (Player extends Weapon)

```csharp
// Anti-design: a Player IS-NOT-A Weapon. Inheritance is abused for reuse.
public class Weapon
{
    public int Damage { get; protected set; } = 10;
    public virtual void Attack() => Console.WriteLine($"Hit for {Damage}.");
}

public sealed class Player : Weapon // WRONG: Player is-a Weapon? No.
{
    public string Name { get; init; } = "Hero";
    // Player cannot also be a Mage AND a Healer: single inheritance.
    // Swapping to a Bow at runtime is impossible; the weapon is welded in.
}
```

Problems: the is-a is a lie, the weapon cannot be swapped at runtime, and a
`Player` can only ever extend ONE such base (C# forbids multiple inheritance).

### 2. RIGHT: composition (Player has-a IWeapon)

```csharp
public interface IWeapon
{
    int Damage { get; }
    void Attack();
}

public sealed class Sword : IWeapon
{
    public int Damage => 25;
    public void Attack() => Console.WriteLine($"Slash for {Damage}.");
}

public sealed class Bow : IWeapon
{
    public int Damage => 15;
    public void Attack() => Console.WriteLine($"Shoot for {Damage}.");
}

public sealed class Player(string name, IWeapon weapon)
{
    private IWeapon _weapon = weapon;          // HAS-A, not IS-A
    public string Name { get; } = name;

    public void EquipWeapon(IWeapon weapon) => _weapon = weapon; // swap at runtime
    public void Attack() => _weapon.Attack();  // delegate
}

// var hero = new Player("Aria", new Sword());
// hero.Attack();              // Slash for 25.
// hero.EquipWeapon(new Bow());
// hero.Attack();              // Shoot for 15.
```

The `Player` borrows attack behavior without inheriting it, can hold multiple
collaborators (`IWeapon`, `IArmor`, `IHealer`), and swaps them at runtime.

### 3. The Fragile Base Class Problem (base change breaks subclass)

A subclass depends on HOW the base is implemented, not just its contract. When
the base author refactors internals, subclasses silently break.

```csharp
public class StatsReporter
{
    public virtual void ReportAll(IEnumerable<int> values)
    {
        foreach (var v in values) ReportOne(v);   // v1 looped and called ReportOne
    }
    public virtual void ReportOne(int value) => Console.WriteLine($"Report {value}.");
}

public sealed class CountingReporter : StatsReporter
{
    public int Count { get; private set; }
    // Subclass assumes ReportAll calls ReportOne once per item, so it counts here.
    public override void ReportOne(int value)
    {
        Count++;
        base.ReportOne(value);
    }
}
```

Now the base author "optimizes" `ReportAll` to batch internally and STOP calling
`ReportOne`. The base's public contract looks unchanged, but `CountingReporter`
silently reports `Count == 0`. The subclass was coupled to a private
implementation detail it could not see.

### 4. The Fragile Base Class Problem (override breaks a base invariant)

The classic case: extending a collection and overriding `Add`.

```csharp
// WRONG: inherit List<T> and override insertion to count adds.
public sealed class CountingList<T> : List<T>
{
    public int AddCount { get; private set; }
    public new void Add(T item)        // 'new', not override: List<T>.Add is not virtual
    {
        AddCount++;
        base.Add(item);
    }
}

// var list = new CountingList<int>();
// list.Add(1);                 // AddCount == 1
// list.AddRange([2, 3, 4]);    // AddCount STILL 1: AddRange does NOT call our Add.
// ((List<int>)list).Add(9);    // AddCount STILL 1: the base Add ran via the base type.
```

`List<T>.Add` is non-virtual, so `CountingList<T>.Add` only hides it. `AddRange`
and any reference typed as `List<T>` bypass the override entirely. The invariant
"AddCount equals the number of elements added" is unenforceable through
inheritance.

```csharp
// RIGHT: compose. Wrap a List<T>, expose only the surface you control.
public sealed class CountingCollection<T>
{
    private readonly List<T> _items = [];
    public int AddCount { get; private set; }
    public IReadOnlyList<T> Items => _items;

    public void Add(T item)
    {
        AddCount++;             // single chokepoint; no bypass exists
        _items.Add(item);
    }
    public void AddRange(IEnumerable<T> items)
    {
        foreach (var i in items) Add(item: i);   // routes through Add
    }
}
```

Because nothing inherits `List<T>`, there is no hidden path around `Add`. This is
why the BCL guidance is to wrap collections, not subclass them.

### 5. Single inheritance and the diamond limitation

C# allows a class to inherit from exactly ONE base class. It allows implementing
ANY number of interfaces (which may carry default implementations since C# 8).
There is no multiple class inheritance, so the C++ "diamond problem" cannot
arise for state. Composition is how you combine behavior from several sources.

```csharp
public interface ISwimmer { void Swim(); }
public interface IFlyer { void Fly(); }

// A Duck needs both. You cannot inherit Swimmer AND Flyer as classes.
public sealed class Duck(ISwimmer swimmer, IFlyer flyer) : ISwimmer, IFlyer
{
    public void Swim() => swimmer.Swim();   // delegate to composed behavior
    public void Fly() => flyer.Fly();
}
```

### 6. LSP violations from forced is-a

Inheriting because two types share fields, not behavior, breaks the Liskov
Substitution Principle: a subtype that cannot stand in for its base is a design
error. The canonical case is `Square : Rectangle`.

```csharp
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}

public sealed class Square : Rectangle   // WRONG: a Square is-NOT-substitutable
{
    public override int Width { set => base.Width = base.Height = value; }
    public override int Height { set => base.Width = base.Height = value; }
}

// Code written against Rectangle assumes setting Width leaves Height alone:
// Rectangle r = new Square(); r.Width = 4; r.Height = 5; // Area is 25, not 20.
```

The fix is composition or a shared abstraction (`IShape` with `Area`), not a
forced is-a. See `dotnet-pattern-principles-liskov-substitution`.

### 7. When inheritance IS appropriate

Inheritance earns its keep when ALL hold: a true, permanent is-a; a stable base
designed for extension; and full substitutability. The cleanest form is the
Template Method, where the base owns an invariant algorithm skeleton and exposes
`protected abstract`/`virtual` hooks for the variant steps.

```csharp
public abstract class ReportGenerator
{
    public string Generate()                 // stable skeleton; not virtual
    {
        var body = BuildBody();              // the one varying step
        return $"--- Report ---\n{body}\n--- End ---";
    }
    protected abstract string BuildBody();   // subclass fills only this
}

public sealed class SalesReport : ReportGenerator
{
    protected override string BuildBody() => "Sales: 1,200 units.";
}
```

Even here, prefer composition (inject a `Func<string>` or strategy) when the
varying part should be swappable at runtime. See
`dotnet-pattern-behavioral-template-method` and
`dotnet-pattern-behavioral-strategy`.

## .NET in the wild

- `Stream` decorators are pure composition: `GZipStream`, `BufferedStream`,
  `CryptoStream` each WRAP an inner `Stream` passed to the constructor and
  delegate to it, rather than inheriting a concrete `FileStream`. You stack them
  (`new GZipStream(new BufferedStream(fileStream), ...)`) to combine behavior.
- ASP.NET Core builds request behavior by COMPOSING middleware in a pipeline and
  by COMPOSING services through dependency injection, not by deep controller
  hierarchies. A controller HAS-A `ILogger`, `IMediator`, and repositories
  injected via its constructor.
- Dependency injection IS composition over inheritance at framework scale:
  `IServiceProvider` constructs each object by injecting its collaborators, so a
  class declares the interfaces it HAS rather than a base class it IS.
- `HttpClient` composes a chain of `DelegatingHandler` instances (each holds an
  inner handler) to add retry, logging, and auth, mirroring the Decorator shape.

## Anti-patterns (summary)

- NEVER inherit purely to reuse code; that imports the base's invariants and
  bugs. Hold an instance and delegate instead.
- NEVER subclass `List<T>`, `Dictionary<TKey,TValue>`, or other BCL collections
  to "add a hook"; their methods are non-virtual and callers bypass you. Wrap
  and expose `IReadOnlyList<T>`.
- NEVER force an is-a when the subtype cannot substitute for the base (LSP
  violation), e.g. `Square : Rectangle`.
- NEVER build hierarchies more than two or three levels deep; each level
  multiplies the FBC blast radius.
- NEVER leave a base class open for inheritance by default; mark classes
  `sealed` unless they are deliberately designed and documented for extension.
- NEVER assume a base method calls your override; that coupling to internal call
  order is the Fragile Base Class Problem.
- AVOID `protected` mutable state; it is a public contract with every subclass.

## Cross-references

- `dotnet-pattern-behavioral-strategy` — composition to swap algorithms at runtime.
- `dotnet-pattern-structural-decorator` — composition to add behavior by wrapping.
- `dotnet-pattern-structural-bridge` — composition to split abstraction from implementation.
- `dotnet-pattern-principles-liskov-substitution` — when is-a is and is not valid.
- `dotnet-pattern-foundations-oop-pillars` — inheritance and polymorphism in depth.
- `dotnet-pattern-core-overview` — how these foundations underpin the GoF catalog.

## Sources

- https://dotnettutorials.net/lesson/inheritance-vs-composition-in-csharp/
- https://dotnettutorials.net/lesson/inheritance-in-csharp/
- https://dotnettutorials.net/lesson/composition-in-csharp/
- https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/inheritance
- https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/

Verified 2026-06-20.
