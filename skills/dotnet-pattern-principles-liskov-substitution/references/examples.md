# Liskov Substitution Principle: Complete Examples

Four complete, copy-ready programs. Each is a single file with top-level statements or a
`Main`, compiles on C# 13 / .NET 10, and lists its expected console output as a trailing
comment. They show WRONG-then-RIGHT for the two classic smells, the behavioral contract,
and variance.

---

## Example 1: Rectangle/Square — the violation and the fix

Demonstrates how a mutable `Square : Rectangle` breaks a caller written against
`Rectangle`, then the immutable-value redesign that removes the broken invariant.

```csharp
using System;

namespace Lsp.RectangleSquare;

// --- WRONG hierarchy ---------------------------------------------------------
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}

public class Square : Rectangle
{
    public override int Width  { set => base.Width = base.Height = value; }
    public override int Height { set => base.Width = base.Height = value; }
}

// --- RIGHT redesign ----------------------------------------------------------
public interface IShape { int Area { get; } }
public sealed record RectangleShape(int Width, int Height) : IShape
{
    public int Area => Width * Height;
}
public sealed record SquareShape(int Side) : IShape
{
    public int Area => Side * Side;
}

public static class Program
{
    // A caller written against the base Rectangle contract.
    static int ResizeThenArea(Rectangle r)
    {
        r.Width = 5;
        r.Height = 4;          // expects independent sides -> 5 * 4 = 20
        return r.Area;
    }

    public static void Main()
    {
        Console.WriteLine("WRONG hierarchy:");
        Console.WriteLine($"Rectangle area: {ResizeThenArea(new Rectangle())}");
        Console.WriteLine($"Square as Rectangle area: {ResizeThenArea(new Square())}");

        Console.WriteLine("RIGHT redesign (substitutable via IShape):");
        IShape[] shapes = { new RectangleShape(5, 4), new SquareShape(4) };
        foreach (IShape s in shapes)
            Console.WriteLine($"{s.GetType().Name} area: {s.Area}");
    }
}

// Expected console output:
// WRONG hierarchy:
// Rectangle area: 20
// Square as Rectangle area: 16
// RIGHT redesign (substitutable via IShape):
// RectangleShape area: 20
// SquareShape area: 16
```

---

## Example 2: The throwing override (Bird/Ostrich) and the segregated fix

Shows that a promised method which throws `NotSupportedException` breaks a base-typed
loop, then segregates the capability so callers only ever invoke `Fly()` on real fliers.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Lsp.BirdFlight;

// --- WRONG: every Bird promises Fly(), Ostrich can't keep the promise --------
public abstract class BadBird
{
    public abstract void Fly();
}
public sealed class BadSparrow : BadBird
{
    public override void Fly() => Console.WriteLine("Sparrow flying");
}
public sealed class BadOstrich : BadBird
{
    public override void Fly() => throw new NotSupportedException("Ostriches cannot fly");
}

// --- RIGHT: segregate the flying capability ----------------------------------
public abstract class Bird
{
    public abstract string Name { get; }
    public abstract void Eat();
}
public interface IFlyingBird { void Fly(); }

public sealed class Sparrow : Bird, IFlyingBird
{
    public override string Name => "Sparrow";
    public override void Eat() => Console.WriteLine($"{Name} eating");
    public void Fly() => Console.WriteLine($"{Name} flying");
}
public sealed class Ostrich : Bird   // no IFlyingBird
{
    public override string Name => "Ostrich";
    public override void Eat() => Console.WriteLine($"{Name} eating");
}

public static class Program
{
    public static void Main()
    {
        Console.WriteLine("WRONG: base-typed loop must defend against a throw:");
        var bad = new BadBird[] { new BadSparrow(), new BadOstrich() };
        foreach (BadBird b in bad)
        {
            try { b.Fly(); }
            catch (NotSupportedException ex) { Console.WriteLine($"Caught: {ex.Message}"); }
        }

        Console.WriteLine("RIGHT: every bird eats; only fliers expose Fly():");
        var birds = new Bird[] { new Sparrow(), new Ostrich() };
        foreach (Bird b in birds) b.Eat();
        foreach (IFlyingBird f in birds.OfType<IFlyingBird>()) f.Fly();
    }
}

// Expected console output:
// WRONG: base-typed loop must defend against a throw:
// Sparrow flying
// Caught: Ostriches cannot fly
// RIGHT: every bird eats; only fliers expose Fly():
// Sparrow eating
// Ostrich eating
// Sparrow flying
```

---

## Example 3: The behavioral contract — preconditions, postconditions, exceptions

Demonstrates that an override may LOOSEN inputs and STRENGTHEN guarantees, but breaks LSP
the moment it strengthens a precondition or throws a new exception type.

```csharp
using System;
using System.Collections.Generic;

namespace Lsp.Contract;

public class AccountValidator
{
    // Contract: accepts any non-null string; returns true when it looks like a code.
    public virtual bool IsValid(string code)
    {
        ArgumentNullException.ThrowIfNull(code);
        return code.Length >= 3;
    }
}

// VIOLATION: strengthens the precondition (rejects long codes the base accepted)
public sealed class StrictValidator : AccountValidator
{
    public override bool IsValid(string code)
    {
        ArgumentNullException.ThrowIfNull(code);
        if (code.Length > 6)
            throw new ArgumentException("too long");   // new exception the base never threw
        return code.Length >= 3;
    }
}

// COMPLIANT: loosens the precondition (also accepts null) and keeps the postcondition.
public sealed class LenientValidator : AccountValidator
{
    public override bool IsValid(string? code) => code is { Length: >= 3 };
}

public static class Program
{
    // A client written purely against the base contract.
    static void Run(AccountValidator v, string label)
    {
        foreach (var input in new[] { "AB", "ABC", "ABCDEFGH" })
        {
            try
            {
                Console.WriteLine($"{label}: IsValid(\"{input}\") = {v.IsValid(input)}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"{label}: IsValid(\"{input}\") THREW {ex.GetType().Name}");
            }
        }
    }

    public static void Main()
    {
        Run(new AccountValidator(), "Base    ");
        Run(new StrictValidator(),  "Strict  ");   // breaks on the long input
        Run(new LenientValidator(), "Lenient ");   // behaves like the base
    }
}

// Expected console output:
// Base    : IsValid("AB") = False
// Base    : IsValid("ABC") = True
// Base    : IsValid("ABCDEFGH") = True
// Strict  : IsValid("AB") = False
// Strict  : IsValid("ABC") = True
// Strict  : IsValid("ABCDEFGH") THREW ArgumentException
// Lenient : IsValid("AB") = False
// Lenient : IsValid("ABC") = True
// Lenient : IsValid("ABCDEFGH") = True
```

---

## Example 4: Covariance and contravariance — LSP in the type system

Shows the C# variance keywords that let the compiler enforce substitutability, plus the
unsafe-array-covariance wart that motivated the rule.

```csharp
using System;
using System.Collections.Generic;

namespace Lsp.Variance;

public abstract class Animal { public abstract string Sound(); }
public sealed class Cat : Animal { public override string Sound() => "Meow"; }
public sealed class Dog : Animal { public override string Sound() => "Woof"; }

public static class Program
{
    public static void Main()
    {
        // Covariance (out T): IEnumerable<Cat> substitutes for IEnumerable<Animal>.
        IEnumerable<Cat> cats = new List<Cat> { new(), new() };
        IEnumerable<Animal> animals = cats;            // legal
        Console.WriteLine($"Covariant count: {Count(animals)}");

        // Contravariance (in T): IComparer<Animal> substitutes for IComparer<Cat>.
        IComparer<Animal> bySound =
            Comparer<Animal>.Create((a, b) => string.CompareOrdinal(a!.Sound(), b!.Sound()));
        IComparer<Cat> catComparer = bySound;          // legal
        Console.WriteLine($"Contravariant compare: {catComparer.Compare(new Cat(), new Cat())}");

        // Arrays are covariant but UNSAFE — caught only at runtime.
        Animal[] zoo = new Cat[2];                     // compiles
        try
        {
            zoo[0] = new Dog();                        // wrong element type
        }
        catch (ArrayTypeMismatchException)
        {
            Console.WriteLine("Array covariance is unsafe: ArrayTypeMismatchException");
        }
    }

    static int Count(IEnumerable<Animal> items)
    {
        int n = 0;
        foreach (var _ in items) n++;
        return n;
    }
}

// Expected console output:
// Covariant count: 2
// Contravariant compare: 0
// Array covariance is unsafe: ArrayTypeMismatchException
```

## Sources

- https://dotnettutorials.net/lesson/liskov-substitution-principle/
- https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/
- https://learn.microsoft.com/en-us/dotnet/api/system.array.icollection-add
- https://learn.microsoft.com/en-us/dotnet/api/system.io.stream.canseek
- https://learn.microsoft.com/en-us/dotnet/api/system.notsupportedexception

Verified 2026-06-20.
