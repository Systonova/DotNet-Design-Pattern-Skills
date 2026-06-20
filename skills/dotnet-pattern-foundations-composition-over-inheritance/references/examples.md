# Composition over Inheritance: Complete Examples

Four complete, copy-ready programs. Each compiles against C# 13 / .NET 10 and
prints the commented expected output. Run each as its own console project
(`dotnet new console`, replace `Program.cs`, `dotnet run`).

## Example 1: Player has-a IWeapon (the canonical refactor)

Shows the WRONG inheritance design then the RIGHT composition design, including
runtime weapon swapping and combining multiple composed behaviors.

```csharp
namespace CompositionDemo.PlayerWeapon;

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

public interface IArmor
{
    int Mitigate(int incoming);
}

public sealed class Plate : IArmor
{
    public int Mitigate(int incoming) => Math.Max(0, incoming - 10);
}

// Player HAS-A weapon and HAS-A armor. It is not, and never was, a Weapon.
public sealed class Player(string name, IWeapon weapon, IArmor armor)
{
    private IWeapon _weapon = weapon;
    private readonly IArmor _armor = armor;

    public string Name { get; } = name;

    public void EquipWeapon(IWeapon weapon) => _weapon = weapon;
    public void Attack() => _weapon.Attack();
    public void TakeHit(int rawDamage) =>
        Console.WriteLine($"{Name} takes {_armor.Mitigate(rawDamage)} damage.");
}

internal static class Program
{
    private static void Main()
    {
        var hero = new Player("Aria", new Sword(), new Plate());
        hero.Attack();        // delegated to Sword
        hero.EquipWeapon(new Bow());
        hero.Attack();        // delegated to Bow at runtime
        hero.TakeHit(18);     // delegated to Plate armor
    }
}

// Expected output:
// Slash for 25.
// Shoot for 15.
// Aria takes 8 damage.
```

## Example 2: The List<T> subclassing trap, then the composition fix

Demonstrates the Fragile Base Class Problem concretely: the inheriting version
silently miscounts because `AddRange` and base-typed references bypass the
hidden `Add`. The composed version cannot be bypassed.

```csharp
namespace CompositionDemo.CollectionTrap;

// WRONG: inherit List<T> and hide Add. List<T>.Add is NOT virtual.
public sealed class CountingListWrong<T> : List<T>
{
    public int AddCount { get; private set; }
    public new void Add(T item)   // 'new' hides; it does not override
    {
        AddCount++;
        base.Add(item);
    }
}

// RIGHT: compose a List<T>. Every mutation routes through one Add chokepoint.
public sealed class CountingCollection<T>
{
    private readonly List<T> _items = [];
    public int AddCount { get; private set; }
    public IReadOnlyList<T> Items => _items;

    public void Add(T item)
    {
        AddCount++;
        _items.Add(item);
    }

    public void AddRange(IEnumerable<T> items)
    {
        foreach (var i in items) Add(i);
    }
}

internal static class Program
{
    private static void Main()
    {
        var wrong = new CountingListWrong<int>();
        wrong.Add(1);
        wrong.AddRange([2, 3, 4]);          // bypasses our Add
        ((List<int>)wrong).Add(9);          // base-typed call bypasses our Add
        Console.WriteLine($"Wrong elements: {wrong.Count}, counted: {wrong.AddCount}.");

        var right = new CountingCollection<int>();
        right.Add(1);
        right.AddRange([2, 3, 4]);
        Console.WriteLine($"Right elements: {right.Items.Count}, counted: {right.AddCount}.");
    }
}

// Expected output:
// Wrong elements: 5, counted: 1.
// Right elements: 4, counted: 4.
```

## Example 3: Self-call FBC, and combining behaviors a class hierarchy cannot

Part A reproduces the self-call Fragile Base Class Problem (a base refactor that
stops calling an overridden method silently breaks a subclass). Part B shows a
`Duck` composing swim and fly behavior that single inheritance could not supply.

```csharp
namespace CompositionDemo.SelfCallAndDiamond;

// --- Part A: self-call FBC ---
// Imagine the base was later "optimized" so ReportAll batches and no longer
// calls ReportOne per item. The subclass that counted in ReportOne now reads 0.
public class StatsReporterV2
{
    public virtual void ReportAll(IEnumerable<int> values)
    {
        // v2 "optimization": print a summary, DO NOT call ReportOne per item.
        Console.WriteLine($"Batched {values.Count()} values.");
    }
    public virtual void ReportOne(int value) => Console.WriteLine($"Report {value}.");
}

public sealed class CountingReporter : StatsReporterV2
{
    public int Count { get; private set; }
    public override void ReportOne(int value)   // never called by v2 ReportAll
    {
        Count++;
        base.ReportOne(value);
    }
}

// --- Part B: compose behaviors single inheritance cannot combine ---
public interface ISwimBehavior { void Swim(); }
public interface IFlyBehavior { void Fly(); }

public sealed class StrongSwim : ISwimBehavior { public void Swim() => Console.WriteLine("Swims fast."); }
public sealed class WingFly : IFlyBehavior { public void Fly() => Console.WriteLine("Flies high."); }
public sealed class NoFly : IFlyBehavior { public void Fly() => Console.WriteLine("Cannot fly."); }

public sealed class Duck(ISwimBehavior swim, IFlyBehavior fly)
{
    public void Swim() => swim.Swim();
    public void Fly() => fly.Fly();
}

internal static class Program
{
    private static void Main()
    {
        var reporter = new CountingReporter();
        reporter.ReportAll([10, 20, 30]);
        Console.WriteLine($"Counted by subclass: {reporter.Count} (expected 3 — FBC bug).");

        var mallard = new Duck(new StrongSwim(), new WingFly());
        mallard.Swim();
        mallard.Fly();

        var rubberDuck = new Duck(new StrongSwim(), new NoFly());  // swap behavior
        rubberDuck.Fly();
    }
}

// Expected output:
// Batched 3 values.
// Counted by subclass: 0 (expected 3 — FBC bug).
// Swims fast.
// Flies high.
// Cannot fly.
```

## Example 4: When inheritance IS right (Template Method) vs composing the step

Shows the legitimate inheritance case (a stable base owning an algorithm
skeleton via Template Method) alongside the composition alternative (inject the
varying step as a `Func<>`), so the trade-off is explicit.

```csharp
namespace CompositionDemo.TemplateVsCompose;

// Legitimate inheritance: a true is-a, stable skeleton, swappable only via subtype.
public abstract class ReportGenerator
{
    public string Generate()                  // invariant skeleton; not virtual
    {
        var body = BuildBody();
        return $"--- Report ---\n{body}\n--- End ---";
    }
    protected abstract string BuildBody();    // the one varying hook
}

public sealed class SalesReport : ReportGenerator
{
    protected override string BuildBody() => "Sales: 1,200 units.";
}

// Composition alternative: same skeleton, but the varying step is injected and
// swappable at runtime without a subclass.
public sealed class ComposableReport(Func<string> buildBody)
{
    public string Generate() => $"--- Report ---\n{buildBody()}\n--- End ---";
}

internal static class Program
{
    private static void Main()
    {
        ReportGenerator inherited = new SalesReport();
        Console.WriteLine(inherited.Generate());

        var composed = new ComposableReport(() => "Inventory: 340 SKUs.");
        Console.WriteLine(composed.Generate());
    }
}

// Expected output:
// --- Report ---
// Sales: 1,200 units.
// --- End ---
// --- Report ---
// Inventory: 340 SKUs.
// --- End ---
```

## Sources

- https://dotnettutorials.net/lesson/inheritance-vs-composition-in-csharp/
- https://dotnettutorials.net/lesson/composition-in-csharp/
- https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/inheritance
- https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1.add
- https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/inheritance

Verified 2026-06-20.
