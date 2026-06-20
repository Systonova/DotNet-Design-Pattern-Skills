# Composition over Inheritance: Anti-patterns

Each entry: the symptom, WRONG code, why it fails specifically in C# / .NET, and
the FIX with corrected code.

## 1. Inheriting solely to reuse code

Symptom: "I needed those methods, so I made my class extend the class that had
them," even though no is-a relationship exists.

WRONG:

```csharp
public class EmailSender
{
    public void Send(string to, string body) =>
        Console.WriteLine($"Mailing {to}: {body}");
}

// An OrderService is NOT an EmailSender. Inheritance abused for reuse.
public sealed class OrderService : EmailSender
{
    public void Place(string customer) => Send(customer, "Order confirmed.");
}
```

Why it fails in C#: `OrderService` now exposes `Send` as part of its own public
API, is welded to `EmailSender`'s implementation, cannot also inherit any other
helper (single inheritance), and any change to `EmailSender` ripples in. It also
breaks substitutability: nobody expects an `OrderService` to BE an email sender.

FIX: hold the collaborator and delegate.

```csharp
public interface IEmailSender { void Send(string to, string body); }

public sealed class EmailSender : IEmailSender
{
    public void Send(string to, string body) =>
        Console.WriteLine($"Mailing {to}: {body}");
}

public sealed class OrderService(IEmailSender email)
{
    public void Place(string customer) => email.Send(customer, "Order confirmed.");
}
```

## 2. Subclassing a BCL collection to add a hook

Symptom: extending `List<T>` or `Dictionary<TKey,TValue>` and overriding/hiding
a mutator to validate, count, or log; the hook is silently bypassed.

WRONG:

```csharp
public sealed class AuditedList<T> : List<T>
{
    public new void Add(T item)   // List<T>.Add is non-virtual; 'new' only hides
    {
        Console.WriteLine($"Added {item}.");
        base.Add(item);
    }
}

// var list = new AuditedList<int>();
// list.AddRange([1, 2]);          // no audit lines: AddRange bypasses our Add
// List<int> alias = list; alias.Add(3);  // no audit line either
```

Why it fails in C#: `List<T>` mutators are not `virtual` and call each other
through internal, non-virtual paths. Hiding `Add` with `new` is not
polymorphism; any reference typed as `List<T>`, and any internal call such as
`AddRange`, invokes the real `Add`. The audit invariant is unenforceable.

FIX: compose (wrap), or derive from `Collection<T>`, which provides
`protected virtual` hooks that ARE honored.

```csharp
using System.Collections.ObjectModel;

// Option A: compose and expose only a controlled surface.
public sealed class AuditedCollection<T>
{
    private readonly List<T> _items = [];
    public IReadOnlyList<T> Items => _items;
    public void Add(T item) { Console.WriteLine($"Added {item}."); _items.Add(item); }
}

// Option B: derive from Collection<T> whose hooks are not bypassed.
public sealed class AuditedList<T> : Collection<T>
{
    protected override void InsertItem(int index, T item)
    {
        Console.WriteLine($"Added {item}.");
        base.InsertItem(index, item);   // all inserts funnel here, including Add
    }
}
```

## 3. Forcing an is-a that breaks Liskov substitution

Symptom: two types share fields, so one inherits the other, but the subtype
cannot stand in for the base without surprising callers.

WRONG:

```csharp
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}

public sealed class Square : Rectangle
{
    public override int Width { set => base.Width = base.Height = value; }
    public override int Height { set => base.Width = base.Height = value; }
}

// void Stretch(Rectangle r) { r.Width = 4; r.Height = 5; }  // expects Area 20
// Stretch(new Square());   // Area is 25 — the contract is violated.
```

Why it fails in C#: `Square` overrides setters to mutate both dimensions, so it
is not substitutable for `Rectangle`. Code written against `Rectangle`'s
contract silently produces wrong results. This is a Liskov Substitution
violation rooted in a forced is-a.

FIX: model the shared abstraction explicitly with composition or a common
interface; do not inherit.

```csharp
public interface IShape { int Area { get; } }

public sealed class Rectangle(int width, int height) : IShape
{
    public int Area => width * height;
}

public sealed class Square(int side) : IShape
{
    public int Area => side * side;
}
```

## 4. Deep, brittle inheritance hierarchies

Symptom: `class A : B : C : D : E`; every base change forces edits and retests
across all descendants, and behavior is scattered across five files.

WRONG:

```csharp
public class Entity { protected int Id; }
public class Animal : Entity { public virtual void Move() => Console.WriteLine("Move."); }
public class Pet : Animal { public string Owner = ""; }
public class Dog : Pet { public override void Move() => Console.WriteLine("Run."); }
public sealed class GuideDog : Dog { /* now coupled to four ancestors */ }
```

Why it fails in C#: each level adds protected state and self-call assumptions
(the Fragile Base Class surface). A change in `Animal.Move`'s contract can
silently break `GuideDog` four levels down, and `GuideDog` can never inherit
behavior from any other branch.

FIX: flatten to one level (or zero) and compose capabilities as interfaces.

```csharp
public interface IMovable { void Move(); }
public interface IOwnable { string Owner { get; } }

public sealed class GuideDog(string owner) : IMovable, IOwnable
{
    public string Owner { get; } = owner;
    public void Move() => Console.WriteLine("Run.");
}
```

## 5. Leaving classes open and protected state public-by-default

Symptom: classes are unsealed with `protected` mutable fields, so every subclass
silently depends on internal representation and the base can never be refactored.

WRONG:

```csharp
public class Cache               // unsealed; invites accidental inheritance
{
    protected Dictionary<string, string> Store = new();   // exposed to all subclasses
    public string? Get(string key) => Store.GetValueOrDefault(key);
}
```

Why it fails in C#: `protected Store` is a binding contract with every present
and future subclass. You can never change the field type, switch to a different
backing store, or add invariants without risking subclass breakage — the
Fragile Base Class Problem by construction.

FIX: seal by default, keep state private, and expose intent through methods. If
extension is genuinely needed, design and document explicit `virtual` hooks.

```csharp
public sealed class Cache
{
    private readonly Dictionary<string, string> _store = new();
    public string? Get(string key) => _store.GetValueOrDefault(key);
    public void Set(string key, string value) => _store[key] = value;
}
```

## 6. Over-composing where a true is-a with a stable base was correct

Symptom: refusing all inheritance dogmatically, hand-forwarding a wide interface
even when Template Method with a stable base would be simpler and the is-a is
genuine.

WRONG (needless forwarding of an invariant skeleton):

```csharp
public interface IReportStep { string BuildBody(); }

public sealed class ReportRunner(IReportStep step)
{
    // Re-implements the SAME skeleton in every runner; the frame never varies.
    public string Generate() => $"--- Report ---\n{step.BuildBody()}\n--- End ---";
}
```

Why it is wrong here: when the algorithm skeleton is truly invariant and the
relationship is a real is-a, Template Method expresses it with less wiring and a
single owner of the frame. Composition adds indirection for no flexibility gain.

FIX: use inheritance for the stable skeleton; compose only the part that must be
swappable at runtime.

```csharp
public abstract class ReportGenerator
{
    public string Generate() => $"--- Report ---\n{BuildBody()}\n--- End ---";
    protected abstract string BuildBody();
}

public sealed class SalesReport : ReportGenerator
{
    protected override string BuildBody() => "Sales: 1,200 units.";
}
```

The rule is "favor composition," not "never inherit." Inherit when the is-a is
true, the base is stable and designed for it, and the subtype is fully
substitutable (see `dotnet-pattern-principles-liskov-substitution` and
`dotnet-pattern-behavioral-template-method`).

## Sources

- https://dotnettutorials.net/lesson/inheritance-vs-composition-in-csharp/
- https://dotnettutorials.net/lesson/composition-in-csharp/
- https://learn.microsoft.com/dotnet/api/system.collections.objectmodel.collection-1
- https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/inheritance
- https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/sealed

Verified 2026-06-20.
