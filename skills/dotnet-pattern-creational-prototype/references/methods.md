# Prototype: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role               | Responsibility                                                                 |
| ------------------ | ------------------------------------------------------------------------------ |
| Prototype          | Declares the cloning interface (`Clone()`). In C#: `IPrototype<T>`, or the BCL `ICloneable` (discouraged). |
| ConcretePrototype  | Implements the cloning operation, choosing shallow or deep semantics correctly for its fields. |
| Client             | Creates new objects by asking a prototype to clone itself, instead of calling a constructor. Decoupled from concrete types. |

The Client holds a reference to a Prototype, possibly obtained from a registry, and calls
`Clone()`. It never depends on the concrete class, so new prototype variants can be added
without changing client code.

## Text UML / ASCII class diagram

```
        +-----------------------+
        |   <<interface>>       |
        |   IPrototype<T>       |
        +-----------------------+
        | + Clone() : T         |
        +-----------+-----------+
                    ^ implements
                    |
   +----------------+----------------+
   |                                 |
+--+---------------------+   +-------+----------------+
| ConcretePrototypeA     |   | ConcretePrototypeB     |
+------------------------+   +------------------------+
| - field : Address      |   | - data : List<int>     |
+------------------------+   +------------------------+
| + Clone() : T          |   | + Clone() : T          |
|   (deep or shallow)    |   |   (deep or shallow)    |
+------------------------+   +------------------------+

   Client ---- holds ----> IPrototype<T>
   Client calls prototype.Clone()  (never `new ConcretePrototype...`)
```

## Shallow copy vs deep copy: the reference model

A shallow copy duplicates the top-level object only; reference-type fields are copied as
references, so both objects point at the same nested objects:

```
Shallow:                          Deep:
 original                          original
   |-- intField  : 5 (own)           |-- intField  : 5 (own)
   |-- listField ─┐                  |-- listField ──► [ new List copy ]
 clone            │                 clone
   |-- intField  : 5 (own)           |-- intField  : 5 (own)
   |-- listField ─┴► [ ONE List ]    |-- listField ──► [ separate List copy ]
        (mutating via either side     (each side mutates independently)
         is seen by both)
```

Rule: a copy is **deep** only if every reachable mutable object is itself duplicated. A
single shared mutable reference anywhere makes the copy shallow at that point.

## Cloning techniques in C# (API surface)

| Technique                         | Signature / form                                              | Depth      | Notes |
| --------------------------------- | ------------------------------------------------------------ | ---------- | ----- |
| `Object.MemberwiseClone`          | `protected object MemberwiseClone()`                         | Shallow    | Inherited by every reference type; callable only from within the class. |
| Copy constructor                  | `public T(T other) { ... }`                                  | Your choice | Most explicit and testable; deep-copy each reference field by hand. |
| Manual `Clone()`                  | `public T Clone() => new() { ... }`                          | Your choice | Full control; you write the field-by-field copy. |
| Serialization round-trip          | `JsonSerializer.Deserialize<T>(JsonSerializer.Serialize(x))` | Deep       | Generic, slower, needs public round-trippable members. |
| `ICloneable.Clone`                | `object Clone()`                                             | Unspecified | Discouraged: ambiguous depth, returns `object`. |
| `record` `with` expression        | `var b = a with { Member = value };`                         | Shallow    | Compiler-generated copy ctor; non-destructive mutation. |
| `struct` / `record struct` assign | `var b = a;`                                                 | Value copy | Each field copied by value; reference fields still shared. |
| `Array.Clone`                     | `object Array.Clone()`                                       | Shallow    | New array, same element references. |

### `Object.MemberwiseClone`

```csharp
namespace System
{
    public class Object
    {
        protected object MemberwiseClone();
    }
}
```

Creates a new object, then copies the non-static fields of the current object into it. For
value-type fields, a bit-by-bit copy is performed. For reference-type fields, the reference
is copied — the referent is shared, not cloned.

### `ICloneable`

```csharp
namespace System
{
    public interface ICloneable
    {
        object Clone();
    }
}
```

The interface intentionally leaves shallow-vs-deep unspecified, which is exactly why Microsoft's
own guidance steers new code away from it. Prefer a strongly-typed clone contract.

### `record` `with` (compiler-generated)

For `record R(...)`, the C# compiler emits a protected copy constructor and a public `Clone`
method (the "clone method"), and `with` calls them. The copy is shallow: each field's value
(including reference values) is copied as-is.

```csharp
public sealed record Customer(string Name, Address Address);
// roughly emits: protected Customer(Customer original) { Name = original.Name; Address = original.Address; }
// var b = a with { Name = "x" };  // new Customer, same Address reference
```

## Consequences (benefits and liabilities)

| Benefits                                                         | Liabilities                                                            |
| --------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Add/remove product types at runtime by registering prototypes    | Deep-cloning a complex graph with circular references is hard          |
| Avoids expensive re-construction; copy configured state directly | Each ConcretePrototype must implement `Clone` correctly (shallow/deep) |
| Reduces subclassing compared to Factory Method                   | Easy to ship a shallow copy by accident and leak shared mutable state  |
| Hides concrete classes from the client                           | Serialization-based deep copy is slow and drops non-serialized state   |
| Records/structs give the idiomatic copy for free                 | `record` `with` is shallow — a trap for nested mutable members         |

## Relationship to other patterns

- **Builder**: Builder assembles a complex object step by step when there is nothing to copy;
  Prototype copies an already-assembled instance. They can combine: a Builder can produce the
  prototype that is later cloned.
- **Abstract Factory**: can store a set of prototypes and return clones rather than `new`-ing
  concrete products.
- **Memento**: capturing an object's state for later restore frequently uses cloning to take
  the snapshot.
- **Factory Method**: an alternative when the concrete type is chosen by code rather than by
  copying a held instance.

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
- Microsoft Learn, Records:
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record
- Microsoft Learn, `System.Text.Json.JsonSerializer`:
  https://learn.microsoft.com/dotnet/api/system.text.json.jsonserializer

Verified 2026-06-20.
