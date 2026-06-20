---
name: dotnet-pattern-creational-prototype
description: >
  Use when you need to create new objects by copying an existing configured
  instance instead of constructing one from scratch, e.g. "I have an expensive-to-build
  object and want a duplicate I can tweak" or "I need to snapshot/duplicate an object
  with all its current state".
  Prevents the classic shallow-vs-deep copy bug where the clone silently shares
  mutable reference fields with the original, and prevents reaching for the ambiguous
  ICloneable interface.
  Covers the Prototype pattern (Prototype/ConcretePrototype/Client), Shallow Copy vs
  Deep Copy, Object.MemberwiseClone, copy constructors, manual and serialization-based
  deep copy, why ICloneable is discouraged, and the idiomatic record `with` expression
  and struct value semantics. Targets C# 13 / .NET 10.
  Keywords: prototype pattern, clone, cloning, copy object, duplicate object,
  shallow copy, deep copy, MemberwiseClone, ICloneable, copy constructor, record with
  expression, non-destructive mutation, value semantics, how do I copy an object in C#,
  how do I duplicate an object without sharing references.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Prototype Design Pattern

Specify the kinds of objects to create using a prototypical instance, and create new
objects by copying this prototype.

## Quick Reference

| GoF role          | C# construct                                              |
| ----------------- | -------------------------------------------------------- |
| Prototype         | `interface IPrototype<T> { T Clone(); }`                 |
| ConcretePrototype | `sealed class Document : IPrototype<Document>`           |
| Client            | Code that calls `prototype.Clone()` instead of `new`     |
| Clone operation   | `MemberwiseClone` (shallow) or copy ctor / deep clone    |

| Use when                                                  | Avoid when                                       |
| --------------------------------------------------------- | ------------------------------------------------ |
| Constructing an object is expensive (DB/IO/computed init) | A plain `new` with a few args is cheap and clear |
| You must duplicate an object with its current runtime state | The type is immutable already (`string`, records you never mutate) |
| The concrete type is decided at runtime and you hold an instance | You only ever need one shape known at compile time |
| You want many near-identical objects from one template    | The object graph is huge and deep-copy cost dwarfs construction |

## Decision Tree

```
Should I use Prototype here?
|
+-- Do I already hold a fully-configured instance I want to duplicate?
|     NO  -> use a Factory Method / Builder; there is nothing to copy.
|     YES -> continue
|
+-- Is the object immutable (no mutable reference fields)?
|     YES -> copying is trivial; a record + `with` (or just reuse it) is enough.
|     NO  -> continue
|
+-- Does the object hold mutable reference-type fields (lists, child objects)?
      NO  -> shallow copy (MemberwiseClone / `with`) is correct and cheapest.
      YES -> you need a DEEP copy. Pick: copy constructor, manual deep clone,
             or serialization round-trip. Do NOT ship a shallow copy here.
```

```
Shallow vs Deep copy?
|
+-- Are all fields value types or immutable (int, DateOnly, string, readonly record)?
|     YES -> shallow == deep in effect. MemberwiseClone is safe.
|
+-- Are there mutable reference fields (List<T>, arrays, nested classes)?
      Shallow copy -> original and clone SHARE those objects (a mutation leaks).
      Deep copy    -> clone gets its OWN copies of every reachable object.
```

## Structure

- **Prototype** -> `IPrototype<T>` (or `ICloneable`, discouraged): declares `Clone()`.
- **ConcretePrototype** -> a `sealed class` implementing `Clone()` with the correct
  shallow/deep semantics for its fields.
- **Client** -> obtains new objects by calling `Clone()` on a held prototype instead
  of invoking a constructor; it does not know the concrete type.

## Patterns

### 1. Classic GoF Prototype (ConcretePrototype implements Clone)

```csharp
public interface IPrototype<out T>
{
    T Clone();
}

public sealed class Address
{
    public required string City { get; set; }
}

public sealed class Employee : IPrototype<Employee>
{
    public required string Name { get; set; }
    public required Address Address { get; set; }

    // Deep clone: copy the reference-type field too, so clones don't share Address.
    public Employee Clone() => new()
    {
        Name = Name,
        Address = new Address { City = Address.City }
    };
}
```

```csharp
var template = new Employee
{
    Name = "Ana",
    Address = new Address { City = "Lisbon" }
};

Employee copy = template.Clone();   // Client copies, never calls `new Employee`
copy.Name = "Bruno";
copy.Address.City = "Porto";

Console.WriteLine(template.Name);          // Ana   (independent)
Console.WriteLine(template.Address.City);  // Lisbon (deep copy => not shared)
```

### 2. Shallow copy with `Object.MemberwiseClone` (protected)

`MemberwiseClone` is a `protected` member of `object`: it copies each field bit-for-bit.
Value-type fields are duplicated; reference-type fields copy the **reference**, so the
clone shares the pointed-to object. Because it is `protected`, you must call it from an
instance method of the class itself.

```csharp
public sealed class ShallowEmployee
{
    public required string Name { get; set; }
    public required Address Address { get; set; } // reference type: WILL be shared

    public ShallowEmployee ShallowCopy() => (ShallowEmployee)MemberwiseClone();
}
```

```
Original ──┐                  ShallowCopy ──┐
  Name:"Ana"(own string)        Name:"Ana"(own ref to same string)
  Address ───────────────► [ Address{City} ] ◄─────────────── Address
                              (ONE shared object: a mutation through
                               either reference is visible from both)
```

Mutating `copy.Address.City` would change the original's city too. Use shallow copy ONLY
when reference fields are immutable or intentionally shared.

### 3. Deep copy via a copy constructor (recommended, explicit)

A copy constructor is the clearest, most testable deep-copy technique: each constructor
deep-copies the fields it knows about. No reflection, no boxing, AOT-friendly.

```csharp
public sealed class Order
{
    public required string Id { get; init; }
    public List<string> Lines { get; init; } = [];

    public Order() { }

    // Copy constructor: own list, own elements (strings are immutable).
    public Order(Order other)
    {
        Id = other.Id;
        Lines = [.. other.Lines]; // collection expression makes a NEW list
    }

    public Order DeepClone() => new(this);
}
```

### 4. Deep copy via serialization round-trip (`System.Text.Json`)

For deep object graphs, serialize then deserialize. It is generic and removes per-field
clone code, but it is slower, ignores non-serialized state, and requires public,
round-trippable members. Use it for convenience, not hot paths.

```csharp
using System.Text.Json;

public static class DeepClone
{
    public static T Clone<T>(T source) =>
        JsonSerializer.Deserialize<T>(JsonSerializer.Serialize(source))!;
}
```

```csharp
var original = new Order { Id = "A-1", Lines = ["pen", "ink"] };
Order copy = DeepClone.Clone(original);
copy.Lines.Add("paper");
Console.WriteLine(original.Lines.Count); // 2  (graph fully duplicated)
```

### 5. `ICloneable` and why it is discouraged

The BCL ships `ICloneable { object Clone(); }`, but its contract does NOT say whether the
clone is shallow or deep. A caller holding `ICloneable` cannot know what it gets, and the
`object` return forces a cast. ALWAYS prefer a typed `IPrototype<T>.Clone()`, a copy
constructor, or a `record` instead.

```csharp
// DISCOURAGED: ambiguous depth, returns object.
public sealed class Legacy : ICloneable
{
    public required List<int> Data { get; init; }
    public object Clone() => MemberwiseClone(); // shallow? deep? caller can't tell
}

// PREFER: typed and explicit about depth.
public sealed class Modern
{
    public required List<int> Data { get; init; }
    public Modern DeepClone() => new() { Data = [.. Data] };
}
```

### 6. Idiomatic .NET: `record` and the `with` expression (shallow, non-destructive)

A `record` gives a compiler-generated copy constructor and the `with` expression for
**non-destructive mutation**: it produces a new instance with selected members changed.
This is the idiomatic Prototype for immutable data — but note it is a **shallow** copy:
reference-type members are shared with the source.

```csharp
public sealed record Customer(string Name, Address Address);

var a = new Customer("Ana", new Address { City = "Lisbon" });
var b = a with { Name = "Bruno" }; // new record; Address reference is SHARED

Console.WriteLine(a.Name); // Ana
Console.WriteLine(b.Name); // Bruno
Console.WriteLine(ReferenceEquals(a.Address, b.Address)); // True (shallow!)
```

For a deep copy of a record, copy the nested reference members explicitly:
`a with { Address = a.Address with { City = "Porto" } }` (make `Address` a record too).

### 7. Idiomatic .NET: `struct` value-copy semantics

A `struct` (and `record struct`) is copied by value on assignment, argument passing, and
return. Every copy is independent for its value-type fields — assignment IS the clone, so
no `Clone()` method is needed. Beware: a `struct` containing a reference field still shares
that reference (same shallow caveat).

```csharp
public record struct Point(int X, int Y);

var p1 = new Point(1, 2);
var p2 = p1;          // value copy: fully independent
p2.X = 99;
Console.WriteLine(p1.X); // 1  (unchanged)
```

## .NET in the wild

- **`ICloneable`** (`System`): the BCL's prototype interface; implemented by `Array`,
  `string`-adjacent types, and many legacy types — but deliberately under-used in new code
  because of its ambiguous shallow/deep contract.
- **`Array.Clone()`**: returns a **shallow** copy of an array (elements that are references
  still point at the same objects). Classic Prototype on the BCL's most-used collection.
- **`record` `with` expressions**: the compiler-generated, language-level Prototype for
  immutable data — a shallow, non-destructive clone.
- **`Object.MemberwiseClone`**: the `protected` shallow-clone primitive every reference
  type inherits; the building block beneath most hand-written `Clone()` methods.
- **`string` immutability**: because `string` is immutable, "copying" one just copies the
  reference safely — the canonical case where shallow and deep copy are indistinguishable.

## Anti-patterns (summary)

- NEVER return a shallow copy when the object owns mutable reference fields — the clone and
  original silently share state and mutations leak between them.
- NEVER implement `ICloneable` in new code; its `object Clone()` hides whether the copy is
  shallow or deep. Prefer a typed `Clone()`, copy constructor, or `record`.
- NEVER assume `record` `with` deep-copies; it is shallow — nested reference members are
  shared.
- NEVER use a serialization round-trip on a hot path or for graphs with non-serializable
  state; it is slow and silently drops fields without public round-trippable members.
- NEVER clone an immutable type (`string`, a record you never mutate) — reuse the instance.
- NEVER forget cycles: a naive manual deep clone of a cyclic graph stack-overflows; track
  visited references.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-creational-builder` — construct complex objects step by step when there
  is no existing instance to copy.
- `dotnet-pattern-behavioral-memento` — capture and restore an object's state; Memento
  often relies on cloning to snapshot.
- `dotnet-pattern-core-overview` — the catalog and how the creational patterns relate.

## Sources

- DotNetTutorials, Prototype Design Pattern in C#:
  https://dotnettutorials.net/lesson/prototype-design-pattern/
- DotNetTutorials, Shallow Copy and Deep Copy in C#:
  https://dotnettutorials.net/lesson/shallow-copy-and-deep-copy-in-csharp/
- Microsoft Learn, `Object.MemberwiseClone`:
  https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone
- Microsoft Learn, `ICloneable`:
  https://learn.microsoft.com/dotnet/api/system.icloneable
- Microsoft Learn, `Array.Clone`:
  https://learn.microsoft.com/dotnet/api/system.array.clone
- Microsoft Learn, Records (`with` expression):
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record
- Microsoft Learn, `System.Text.Json.JsonSerializer`:
  https://learn.microsoft.com/dotnet/api/system.text.json.jsonserializer

Verified 2026-06-20.
