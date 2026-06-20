# Prototype: Anti-patterns

Each entry: the symptom, WRONG code, why it fails in C#/.NET, and the FIX.

## 1. Shipping a shallow copy when the object owns mutable reference fields

**Symptom:** Editing a "copy" mysteriously changes the original. Two objects appear to share
a list or child object.

**WRONG:**

```csharp
public sealed class Cart
{
    public required string Owner { get; set; }
    public List<string> Items { get; set; } = [];

    // Looks like a clone, but MemberwiseClone copies the LIST reference.
    public Cart Clone() => (Cart)MemberwiseClone();
}

var a = new Cart { Owner = "Ana", Items = ["pen"] };
var b = a.Clone();
b.Items.Add("ink");
// a.Items is now ["pen", "ink"] too — they share ONE list.
```

**Why it fails:** `MemberwiseClone` is a shallow copy. Value-type fields are duplicated, but
reference-type fields (`List<string>`) copy the reference, so both carts point at the same
list. Any mutation through either object is visible from the other.

**FIX:** Deep-copy the mutable reference fields.

```csharp
public sealed class Cart
{
    public required string Owner { get; set; }
    public List<string> Items { get; set; } = [];

    public Cart Clone()
    {
        var copy = (Cart)MemberwiseClone();
        copy.Items = [.. Items]; // own list
        return copy;
    }
}
```

## 2. Implementing `ICloneable` (ambiguous depth, weak typing)

**Symptom:** Callers cannot tell whether `Clone()` is shallow or deep, and must cast the
`object` result.

**WRONG:**

```csharp
public sealed class Profile : ICloneable
{
    public required List<string> Roles { get; init; }
    public object Clone() => MemberwiseClone(); // shallow? deep? returns object
}

var copy = (Profile)((ICloneable)profile).Clone(); // cast required, depth unknown
```

**Why it fails:** `System.ICloneable.Clone` returns `object` and its contract does not specify
copy depth. A consumer holding `ICloneable` has no way to know what it gets. Microsoft's own
guidance discourages implementing it in new code for exactly this reason.

**FIX:** Expose a strongly-typed, explicitly-named clone (or a copy constructor / `record`).

```csharp
public sealed class Profile
{
    public required List<string> Roles { get; init; }
    public Profile DeepClone() => new() { Roles = [.. Roles] };
}

var copy = profile.DeepClone(); // typed, and the name states the depth
```

## 3. Assuming `record` `with` performs a deep copy

**Symptom:** Two records produced by `with` share a mutable nested object, and a change to one
leaks into the other.

**WRONG:**

```csharp
public sealed class Address { public required string City { get; set; } }
public sealed record Person(string Name, Address Address);

var p1 = new Person("Ana", new Address { City = "Lisbon" });
var p2 = p1 with { Name = "Bruno" };
p2.Address.City = "Porto";
// p1.Address.City is now "Porto" too — the Address reference was shared.
```

**Why it fails:** `with` invokes the compiler-generated copy constructor, which copies each
member by value — including reference values. It is a **shallow** copy. The mutable `Address`
class is shared between `p1` and `p2`.

**FIX:** Make nested data immutable (a record) and copy it explicitly in `with`, or deep-clone
the reference member.

```csharp
public sealed record Address(string City);
public sealed record Person(string Name, Address Address);

var p1 = new Person("Ana", new Address("Lisbon"));
var p2 = p1 with { Name = "Bruno", Address = p1.Address with { City = "Porto" } };
// p1.Address.City stays "Lisbon".
```

## 4. Using serialization deep-copy on a hot path or for non-serializable state

**Symptom:** Cloning is slow under load, or the clone is missing fields/behaviour that existed
on the original.

**WRONG:**

```csharp
using System.Text.Json;

// Called millions of times in a tight loop.
public static T Clone<T>(T x) =>
    JsonSerializer.Deserialize<T>(JsonSerializer.Serialize(x))!;

// Type has private state / no parameterless ctor / event handlers => lost or throws.
```

**Why it fails:** A serialize+deserialize round-trip allocates, runs reflection/metadata work,
and only reconstructs public, round-trippable members. Private fields, event subscriptions,
delegates, and non-serializable state are silently dropped. It is far slower than a hand-written
clone and unsuitable for hot paths.

**FIX:** Use a copy constructor or manual deep clone for hot paths and for types with state that
does not survive serialization. Reserve the JSON round-trip for occasional, convenience cloning
of simple DTO-like graphs.

```csharp
public sealed class Snapshot
{
    public required string Id { get; init; }
    public Dictionary<string, int> Counters { get; init; } = [];

    public Snapshot DeepClone() => new()
    {
        Id = Id,
        Counters = new Dictionary<string, int>(Counters)
    };
}
```

## 5. Naive deep clone of a graph with cycles (stack overflow)

**Symptom:** Cloning a graph where objects reference each other (e.g. parent <-> child)
recurses forever and crashes with a `StackOverflowException`.

**WRONG:**

```csharp
public sealed class Node
{
    public required string Name { get; set; }
    public List<Node> Neighbors { get; set; } = [];

    // If two nodes reference each other, this never terminates.
    public Node DeepClone() => new()
    {
        Name = Name,
        Neighbors = [.. Neighbors.Select(n => n.DeepClone())]
    };
}
```

**Why it fails:** With a cycle (`a.Neighbors` contains `b`, `b.Neighbors` contains `a`), the
recursion bounces between nodes and never bottoms out. `StackOverflowException` cannot even be
caught — it terminates the process.

**FIX:** Track already-cloned objects in a map keyed by reference identity, and reuse the existing
clone when a node is seen again.

```csharp
public sealed class Node
{
    public required string Name { get; set; }
    public List<Node> Neighbors { get; set; } = [];

    public Node DeepClone() =>
        CloneInternal(new Dictionary<Node, Node>(ReferenceEqualityComparer.Instance));

    private Node CloneInternal(Dictionary<Node, Node> seen)
    {
        if (seen.TryGetValue(this, out var existing))
            return existing;

        var copy = new Node { Name = Name };
        seen[this] = copy; // register BEFORE recursing so cycles resolve
        copy.Neighbors = [.. Neighbors.Select(n => n.CloneInternal(seen))];
        return copy;
    }
}
```

## 6. Cloning an immutable type for no reason

**Symptom:** Defensive `Clone()` calls on `string`, `record` values, or other immutable types,
adding allocation and noise with no benefit.

**WRONG:**

```csharp
string copy = new string(original.ToCharArray()); // pointless: string is immutable
```

**Why it fails:** `string` (and immutable records) cannot be mutated, so two references to the
same instance can never interfere. Copying just allocates garbage.

**FIX:** Reuse the reference directly.

```csharp
string copy = original; // safe: nobody can mutate a string
```

## Sources

- DotNetTutorials, Prototype Design Pattern in C#:
  https://dotnettutorials.net/lesson/prototype-design-pattern/
- DotNetTutorials, Shallow Copy and Deep Copy in C#:
  https://dotnettutorials.net/lesson/shallow-copy-and-deep-copy-in-csharp/
- Microsoft Learn, `Object.MemberwiseClone`:
  https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone
- Microsoft Learn, `ICloneable`:
  https://learn.microsoft.com/dotnet/api/system.icloneable
- Microsoft Learn, `ReferenceEqualityComparer`:
  https://learn.microsoft.com/dotnet/api/system.collections.generic.referenceequalitycomparer
- Microsoft Learn, Records (`with` expression):
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record
- Microsoft Learn, `System.Text.Json.JsonSerializer`:
  https://learn.microsoft.com/dotnet/api/system.text.json.jsonserializer

Verified 2026-06-20.
