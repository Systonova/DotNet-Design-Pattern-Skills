# Interface Segregation Principle: Complete Runnable Programs

Each program is self-contained. Save as `Program.cs` in a `net10.0` console project
(`<Nullable>enable</Nullable>`, `<LangVersion>13</LangVersion>`) and run with `dotnet run`.
Expected console output is shown as a trailing comment block.

---

## Example 1 — The fat interface (WRONG) vs role interfaces (RIGHT)

Shows the smell — a `SimplePrinter` forced to throw for `Scan`/`Fax` — then the
segregated version where each type implements only the roles it supports.

```csharp
using System;

namespace IspPrinterDemo;

// ---- WRONG: fat interface forces unsupported members ----
public interface IMachine
{
    void Print(string doc);
    void Scan(string doc);
    void Fax(string doc);
}

public sealed class FatSimplePrinter : IMachine
{
    public void Print(string doc) => Console.WriteLine($"[fat] Printing {doc}");
    public void Scan(string doc) => throw new NotSupportedException("No scanner");
    public void Fax(string doc) => throw new NotSupportedException("No fax");
}

// ---- RIGHT: role interfaces; implement only what you support ----
public interface IPrinter { void Print(string doc); }
public interface IScanner { void Scan(string doc); }
public interface IFax { void Fax(string doc); }

public sealed class SimplePrinter : IPrinter
{
    public void Print(string doc) => Console.WriteLine($"Printing {doc}");
}

public sealed class MultiFunctionMachine : IPrinter, IScanner, IFax
{
    public void Print(string doc) => Console.WriteLine($"Printing {doc}");
    public void Scan(string doc) => Console.WriteLine($"Scanning {doc}");
    public void Fax(string doc) => Console.WriteLine($"Faxing {doc}");
}

// A client depends on the narrowest role it needs.
public sealed class PrintJob(IPrinter printer)
{
    public void Run(string doc) => printer.Print(doc);
}

public static class Program
{
    public static void Main()
    {
        // The fat design crashes at runtime when a capability is missing.
        IMachine fat = new FatSimplePrinter();
        fat.Print("invoice.pdf");
        try { fat.Scan("invoice.pdf"); }
        catch (NotSupportedException ex) { Console.WriteLine($"FAT FAILED: {ex.Message}"); }

        // The segregated design: no stubs, no surprises.
        new PrintJob(new SimplePrinter()).Run("report.pdf");
        new PrintJob(new MultiFunctionMachine()).Run("photo.png");

        var mfp = new MultiFunctionMachine();
        mfp.Scan("contract.pdf");
        mfp.Fax("contract.pdf");
    }
}

/* Expected output:
[fat] Printing invoice.pdf
FAT FAILED: No scanner
Printing report.pdf
Printing photo.png
Scanning contract.pdf
Faxing contract.pdf
*/
```

---

## Example 2 — Composing role interfaces for a multi-capability workflow

A copy workflow needs both scan and print. It depends on the two narrow roles
(constructor composition), and a composed `ICopier` role is shown for the case where
"copier" is a genuine, reused abstraction.

```csharp
using System;

namespace IspComposition;

public interface IPrinter { void Print(string doc); }
public interface IScanner { void Scan(string doc); }

// Needs two roles -> ask for two roles. Accepts any types that supply them.
public sealed class CopyMachine(IScanner scanner, IPrinter printer)
{
    public void Copy(string doc)
    {
        scanner.Scan(doc);
        printer.Print(doc);
        Console.WriteLine($"Copied {doc}");
    }
}

// Composed role interface — define ONLY when the union is itself meaningful/reused.
public interface ICopier : IScanner, IPrinter { }

public sealed class OfficeCopier : ICopier
{
    public void Scan(string doc) => Console.WriteLine($"Scanning {doc}");
    public void Print(string doc) => Console.WriteLine($"Printing {doc}");
}

public sealed class StandaloneScanner : IScanner
{
    public void Scan(string doc) => Console.WriteLine($"[scanner] {doc}");
}

public sealed class StandalonePrinter : IPrinter
{
    public void Print(string doc) => Console.WriteLine($"[printer] {doc}");
}

public static class Program
{
    public static void Main()
    {
        // Compose two separate single-role devices.
        var copy1 = new CopyMachine(new StandaloneScanner(), new StandalonePrinter());
        copy1.Copy("page1.pdf");

        // An ICopier is BOTH an IScanner and an IPrinter, so it satisfies both params.
        ICopier copier = new OfficeCopier();
        var copy2 = new CopyMachine(copier, copier);
        copy2.Copy("page2.pdf");
    }
}

/* Expected output:
[scanner] page1.pdf
[printer] page1.pdf
Copied page1.pdf
Scanning page2.pdf
Printing page2.pdf
Copied page2.pdf
*/
```

---

## Example 3 — Segregating a fat repository into read and write roles

A read-only reporting service must not depend on `Add`/`Update`/`Delete`. Splitting
`IReadRepository<T>` from `IWriteRepository<T>` keeps the reporting client minimal and
its test double tiny.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace IspRepository;

public sealed record Order(int Id, decimal Total);

public interface IReadRepository<T>
{
    T? GetById(int id);
    IReadOnlyList<T> GetAll();
}

public interface IWriteRepository<T>
{
    void Add(T entity);
    void Delete(int id);
}

// One concrete store can implement both roles...
public sealed class OrderRepository : IReadRepository<Order>, IWriteRepository<Order>
{
    private readonly List<Order> _orders = [];

    public Order? GetById(int id) => _orders.FirstOrDefault(o => o.Id == id);
    public IReadOnlyList<Order> GetAll() => _orders;
    public void Add(Order entity) => _orders.Add(entity);
    public void Delete(int id) => _orders.RemoveAll(o => o.Id == id);
}

// ...but a reporting client depends ONLY on the read role and can never mutate.
public sealed class SalesReport(IReadRepository<Order> orders)
{
    public decimal Total() => orders.GetAll().Sum(o => o.Total);
    public int Count() => orders.GetAll().Count;
}

public static class Program
{
    public static void Main()
    {
        var repo = new OrderRepository();
        repo.Add(new Order(1, 100m));
        repo.Add(new Order(2, 250m));
        repo.Add(new Order(3, 50m));

        var report = new SalesReport(repo);     // sees only GetById/GetAll
        Console.WriteLine($"Orders: {report.Count()}");
        Console.WriteLine($"Total:  {report.Total():0.00}");

        repo.Delete(3);                         // write role used elsewhere
        Console.WriteLine($"After delete: {report.Count()}");
    }
}

/* Expected output:
Orders: 3
Total:  350.00
After delete: 2
*/
```

---

## Example 4 — Segregated BCL collection interfaces and default interface methods

Shows the idiomatic .NET ISP ladder (`IEnumerable<T>` vs `IReadOnlyList<T>` vs `IList<T>`):
each method asks for exactly the capability it needs. Also shows a CORRECT default
interface method (a convenience overload on an already-cohesive interface).

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace IspCollections;

// Correct default interface method: optional convenience on a cohesive interface.
public interface IPrinter
{
    void Print(string doc);
    void PrintAll(IEnumerable<string> docs)       // default body; implementers may override
    {
        foreach (var d in docs) Print(d);
    }
}

public sealed class ConsolePrinter : IPrinter
{
    public void Print(string doc) => Console.WriteLine($"Printing {doc}");
}

public static class Program
{
    // Needs only to iterate -> ask for the narrowest interface. Accepts array, List, LINQ.
    static int SumAll(IEnumerable<int> values) => values.Sum();

    // Needs the count but not mutation -> read-only role.
    static string Describe(IReadOnlyCollection<int> values) => $"{values.Count} items";

    // Needs index mutation -> the widest role, used deliberately.
    static void DoubleFirst(IList<int> values)
    {
        if (values.Count > 0) values[0] *= 2;
    }

    public static void Main()
    {
        int[] array = [1, 2, 3];
        List<int> list = [10, 20, 30];

        Console.WriteLine(SumAll(array));         // accepts an array
        Console.WriteLine(SumAll(list.Where(x => x > 10)));  // accepts a LINQ pipeline
        Console.WriteLine(Describe(list));        // read-only role
        DoubleFirst(list);                        // mutation role
        Console.WriteLine(string.Join(",", list));

        IPrinter printer = new ConsolePrinter();
        printer.PrintAll(["a.pdf", "b.pdf"]);     // default interface method
    }
}

/* Expected output:
6
50
3 items
20,20,30
Printing a.pdf
Printing b.pdf
*/
```

## Sources

- https://dotnettutorials.net/lesson/interface-segregation-principle/
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1
- https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/default-interface-methods-versions

Verified 2026-06-20.
