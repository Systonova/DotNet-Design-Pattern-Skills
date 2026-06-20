# UML Examples: Diagram-to-C# Mappings

Three worked examples. Because UML is notation, each "example" is a diagram plus
the C# it maps to (the C# compiles against C# 13 / .NET 10). Example 1 contrasts
aggregation and composition in one model; Example 2 is a full Observer pattern
diagram with its code; Example 3 shows the same designs rendered in Mermaid.

## Example 1: Aggregation vs Composition in one diagram

A `University` is COMPOSED of `Department`s (a department cannot exist without
its university and is destroyed with it). A `Department` AGGREGATES
`Professor`s (professors are hired independently, can move departments, and
outlive the department). This single picture shows the two diamonds side by side.

ASCII diagram (`<#>` = filled diamond = composition, `<>` = hollow diamond =
aggregation):

```
+----------------+ <#>------- 1..* +----------------+ <>------- 0..* +-------------+
|  University    |                 |  Department    |                | Professor   |
+----------------+                 +----------------+                +-------------+
| - name : string|                 | - title : string|               | - name :string|
+----------------+                 +----------------+                +-------------+
| + AddDept(...) |                 | + Hire(p)      |                | + Name : string|
+----------------+                 +----------------+                +-------------+
   composition:                       aggregation:
   University CREATES its              Department is HANDED
   Departments and owns them           Professors from outside
```

Matching C#:

```csharp
namespace UmlExamples.Composition;

public sealed class Professor                     // a free-standing entity
{
    public required string Name { get; init; }
}

public sealed class Department
{
    private readonly List<Professor> _staff;
    public string Title { get; }

    // Aggregation: professors are passed in. The department does not own them;
    // disposing the department leaves the Professor objects alive.
    public Department(string title, List<Professor> staff)
    {
        Title = title;
        _staff = staff;
    }

    public IReadOnlyList<Professor> Staff => _staff;
}

public sealed class University
{
    private readonly List<Department> _departments = [];
    public string Name { get; }

    public University(string name) => Name = name;

    // Composition: the university CREATES each department internally. No outside
    // code holds a Department reference before this; the parts live and die here.
    public Department AddDepartment(string title, List<Professor> staff)
    {
        var dept = new Department(title, staff);   // owned, created here
        _departments.Add(dept);
        return dept;
    }

    public IReadOnlyList<Department> Departments => _departments;
}

public static class Program
{
    public static void Main()
    {
        // Professors exist independently of any department (aggregation).
        var ada = new Professor { Name = "Ada" };
        var alan = new Professor { Name = "Alan" };

        var uni = new University("Systonova Tech");
        uni.AddDepartment("Computer Science", [ada, alan]);

        Console.WriteLine($"{uni.Name} has {uni.Departments.Count} department(s).");
        Console.WriteLine($"First dept staff: {string.Join(", ", uni.Departments[0].Staff.Select(p => p.Name))}");
        // Output:
        // Systonova Tech has 1 department(s).
        // First dept staff: Ada, Alan
    }
}
```

Why the diamonds differ: `University` calls `new Department(...)` itself, so the
lifetime is exclusive (filled diamond, composition). `Department` receives an
existing `List<Professor>`, so those parts are shared/independent (hollow
diamond, aggregation). The code makes the distinction concrete: who runs `new`.

## Example 2: Full pattern diagram with its C# (Observer)

The Observer pattern lets a `Subject` notify many `IObserver` objects when its
state changes. Diagram (association + realization + dependency all appear):

```
+-----------------------+ 1      0..* +------------------+
|     WeatherStation     |<>--------->|   «interface»    |
|       (Subject)        |            |   IObserver      |
+-----------------------+            +------------------+
| - observers : list    |            | + Update(t:int)  |
| - temp : int          |            +------------------+
+-----------------------+                    ^
| + Subscribe(o)        |                    ¦ (realization, dashed triangle)
| + Unsubscribe(o)      |          +---------+----------+
| + SetTemp(t)          |          |                    |
| - Notify()            |  +----------------+   +-----------------+
+-----------------------+  | PhoneDisplay   |   | WindowDisplay   |
                           +----------------+   +-----------------+
                           | + Update(t:int)|   | + Update(t:int) |
                           +----------------+   +-----------------+
```

Read it: `WeatherStation` AGGREGATES `0..*` `IObserver` (hollow diamond, the
observers are subscribed from outside). `PhoneDisplay` and `WindowDisplay`
REALIZE `IObserver` (dashed triangle). `Subscribe`/`Unsubscribe` take an
`IObserver` parameter, a DEPENDENCY on the interface.

Matching C# (classic GoF form):

```csharp
namespace UmlExamples.ObserverPattern;

public interface IObserver
{
    void Update(int temperature);
}

public sealed class WeatherStation                 // the Subject
{
    private readonly List<IObserver> _observers = [];
    private int _temperature;

    public void Subscribe(IObserver observer) => _observers.Add(observer);
    public void Unsubscribe(IObserver observer) => _observers.Remove(observer);

    public void SetTemperature(int temperature)
    {
        _temperature = temperature;
        Notify();
    }

    private void Notify()
    {
        foreach (var observer in _observers)
            observer.Update(_temperature);
    }
}

public sealed class PhoneDisplay : IObserver       // realizes IObserver
{
    public void Update(int temperature) =>
        Console.WriteLine($"Phone: it is now {temperature}C");
}

public sealed class WindowDisplay : IObserver      // realizes IObserver
{
    public void Update(int temperature) =>
        Console.WriteLine($"Window: temperature changed to {temperature}C");
}

public static class Program
{
    public static void Main()
    {
        var station = new WeatherStation();
        station.Subscribe(new PhoneDisplay());
        station.Subscribe(new WindowDisplay());

        station.SetTemperature(21);
        station.SetTemperature(19);
        // Output:
        // Phone: it is now 21C
        // Window: temperature changed to 21C
        // Phone: it is now 19C
        // Window: temperature changed to 19C
    }
}
```

The diagram and the code agree member-for-member: that agreement is the whole
point of drawing UML. The idiomatic .NET form replaces the observer list with a
C# `event` or `IObservable<T>`; see dotnet-pattern-behavioral-observer for that
variant and its diagram.

## Example 3: The same designs in Mermaid

Mermaid `classDiagram` renders in GitHub, VS Code, and most docs sites, so the
diagram can live next to the code and be reviewed in PRs. The aggregation /
composition model from Example 1:

```mermaid
classDiagram
    class University {
        -string name
        +AddDepartment(title, staff) Department
    }
    class Department {
        -string title
        +Staff IReadOnlyList~Professor~
    }
    class Professor {
        +string Name
    }
    University "1" *-- "1..*" Department : owns
    Department "1" o-- "0..*" Professor : employs
```

The Observer model from Example 2:

```mermaid
classDiagram
    class WeatherStation {
        -List~IObserver~ observers
        -int temperature
        +Subscribe(IObserver) void
        +Unsubscribe(IObserver) void
        +SetTemperature(int) void
        -Notify() void
    }
    class IObserver {
        <<interface>>
        +Update(int) void
    }
    WeatherStation "1" o-- "0..*" IObserver : notifies
    IObserver <|.. PhoneDisplay
    IObserver <|.. WindowDisplay
```

Mermaid relationship operators used above: `*--` composition (filled diamond),
`o--` aggregation (hollow diamond), `<|..` realization (dashed triangle). Other
operators: `<|--` generalization, `-->` association, `..>` dependency. Note the
diamond/triangle sits on the side of the operator nearest the whole/base type.

## Sources

- https://dotnettutorials.net/lesson/uml-class-diagrams/
- https://dotnettutorials.net/lesson/observer-design-pattern/
- https://learn.microsoft.com/dotnet/csharp/fundamentals/types/interfaces
- https://learn.microsoft.com/dotnet/standard/events/

Verified 2026-06-20.
