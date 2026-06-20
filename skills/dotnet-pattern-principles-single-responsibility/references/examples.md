# Single Responsibility Principle — Complete Examples

Each program is copy-ready. Target C# 13 / .NET 10. Expected console output is shown as
a trailing comment block.

---

## Example 1: The WRONG monolith, then the RIGHT split (classic SRP refactor)

This single program shows the god class and the decomposed version side by side so the
contrast is concrete. The decomposed version wires collaborators by hand (no container)
to keep the SRP idea front and center.

```csharp
using System;
using System.Collections.Generic;

namespace SrpExamples.Refactor;

// ---------- WRONG: one class, four reasons to change ----------
public sealed class GodInvoice
{
    public required string Customer { get; init; }
    public required IReadOnlyList<(string Item, decimal Price, int Qty)> Lines { get; init; }

    public decimal Total()                      // accounting
    {
        decimal sub = 0m;
        foreach (var l in Lines) sub += l.Price * l.Qty;
        return sub * 1.20m;
    }
    public string Format() => $"Invoice for {Customer}: {Total():C}"; // design
    public void Save() => Console.WriteLine($"[god] DB <- {Format()}"); // DBA
    public void Email() => Console.WriteLine($"[god] SMTP -> {Customer}"); // ops
}

// ---------- RIGHT: one responsibility each ----------
public sealed record InvoiceLine(string Item, decimal Price, int Qty);
public sealed record Invoice(string Customer, IReadOnlyList<InvoiceLine> Lines);

public sealed class InvoiceCalculator
{
    private const decimal TaxRate = 0.20m;
    public decimal Total(Invoice invoice)
    {
        decimal subtotal = 0m;
        foreach (var line in invoice.Lines)
            subtotal += line.Price * line.Qty;
        return subtotal * (1m + TaxRate);
    }
}

public interface IInvoiceFormatter { string Format(Invoice invoice, decimal total); }
public sealed class TextInvoiceFormatter : IInvoiceFormatter
{
    public string Format(Invoice invoice, decimal total) =>
        $"Invoice for {invoice.Customer}: {total:C}";
}

public interface IInvoiceRepository { void Save(Invoice invoice, string rendered); }
public sealed class FileInvoiceRepository : IInvoiceRepository
{
    public void Save(Invoice invoice, string rendered) =>
        Console.WriteLine($"[split] DB <- {rendered}");
}

public interface IInvoiceNotifier { void Notify(Invoice invoice, string rendered); }
public sealed class EmailInvoiceNotifier : IInvoiceNotifier
{
    public void Notify(Invoice invoice, string rendered) =>
        Console.WriteLine($"[split] SMTP -> emailed {invoice.Customer}");
}

public sealed class InvoiceService(
    InvoiceCalculator calculator,
    IInvoiceFormatter formatter,
    IInvoiceRepository repository,
    IInvoiceNotifier notifier)
{
    public void Process(Invoice invoice)
    {
        decimal total = calculator.Total(invoice);
        string rendered = formatter.Format(invoice, total);
        repository.Save(invoice, rendered);
        notifier.Notify(invoice, rendered);
    }
}

public static class Program
{
    public static void Main()
    {
        // WRONG
        var god = new GodInvoice
        {
            Customer = "Acme",
            Lines = [("Widget", 10m, 3)]
        };
        god.Save();
        god.Email();

        // RIGHT (manual composition)
        var invoice = new Invoice("Acme", [new InvoiceLine("Widget", 10m, 3)]);
        var service = new InvoiceService(
            new InvoiceCalculator(),
            new TextInvoiceFormatter(),
            new FileInvoiceRepository(),
            new EmailInvoiceNotifier());
        service.Process(invoice);
    }
}

// Expected output (currency symbol depends on machine culture; shown for en-US):
// [god] DB <- Invoice for Acme: $36.00
// [god] SMTP -> Acme
// [split] DB <- Invoice for Acme: $36.00
// [split] SMTP -> emailed Acme
```

---

## Example 2: Idiomatic .NET — focused classes wired by the DI container

The same split, but assembled at a composition root with
`Microsoft.Extensions.DependencyInjection`. Swapping a repository or formatter is a
one-line registration change; no business class is touched.

Requires `Microsoft.Extensions.DependencyInjection` (in the shared framework /
available as a NuGet package).

```csharp
using System;
using System.Collections.Generic;
using Microsoft.Extensions.DependencyInjection;

namespace SrpExamples.Di;

public sealed record InvoiceLine(string Item, decimal Price, int Qty);
public sealed record Invoice(string Customer, IReadOnlyList<InvoiceLine> Lines);

public sealed class InvoiceCalculator
{
    private const decimal TaxRate = 0.20m;
    public decimal Total(Invoice invoice)
    {
        decimal subtotal = 0m;
        foreach (var line in invoice.Lines)
            subtotal += line.Price * line.Qty;
        return subtotal * (1m + TaxRate);
    }
}

public interface IInvoiceFormatter { string Format(Invoice invoice, decimal total); }
public sealed class JsonInvoiceFormatter : IInvoiceFormatter
{
    public string Format(Invoice invoice, decimal total) =>
        $"{{\"customer\":\"{invoice.Customer}\",\"total\":{total}}}";
}

public interface IInvoiceRepository { void Save(Invoice invoice, string rendered); }
public sealed class SqlInvoiceRepository : IInvoiceRepository
{
    public void Save(Invoice invoice, string rendered) =>
        Console.WriteLine($"SQL INSERT for {invoice.Customer}: {rendered}");
}

public interface IInvoiceNotifier { void Notify(Invoice invoice, string rendered); }
public sealed class ConsoleInvoiceNotifier : IInvoiceNotifier
{
    public void Notify(Invoice invoice, string rendered) =>
        Console.WriteLine($"notify {invoice.Customer}: {rendered}");
}

public sealed class InvoiceService(
    InvoiceCalculator calculator,
    IInvoiceFormatter formatter,
    IInvoiceRepository repository,
    IInvoiceNotifier notifier)
{
    public void Process(Invoice invoice)
    {
        decimal total = calculator.Total(invoice);
        string rendered = formatter.Format(invoice, total);
        repository.Save(invoice, rendered);
        notifier.Notify(invoice, rendered);
    }
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddSingleton<InvoiceCalculator>();
        services.AddSingleton<IInvoiceFormatter, JsonInvoiceFormatter>();
        services.AddSingleton<IInvoiceRepository, SqlInvoiceRepository>();
        services.AddSingleton<IInvoiceNotifier, ConsoleInvoiceNotifier>();
        services.AddSingleton<InvoiceService>();

        using var provider = services.BuildServiceProvider();
        var service = provider.GetRequiredService<InvoiceService>();

        var invoice = new Invoice("Globex", [
            new InvoiceLine("Gadget", 25m, 2),
            new InvoiceLine("Cable", 5m, 4)
        ]);
        service.Process(invoice);
    }
}

// Expected output:
// SQL INSERT for Globex: {"customer":"Globex","total":84.0}
// notify Globex: {"customer":"Globex","total":84.0}
```

---

## Example 3: SRP unlocks testability — pure logic with zero I/O

Because the calculation responsibility is isolated, it is a pure function asserted with
plain `if` checks — no database, network, or clock. This mini "test harness" prints
PASS/FAIL so the program is runnable without a test framework.

```csharp
using System;
using System.Collections.Generic;

namespace SrpExamples.Testability;

public sealed record InvoiceLine(string Item, decimal Price, int Qty);
public sealed record Invoice(string Customer, IReadOnlyList<InvoiceLine> Lines);

public sealed class InvoiceCalculator
{
    private const decimal TaxRate = 0.20m;
    public decimal Total(Invoice invoice)
    {
        decimal subtotal = 0m;
        foreach (var line in invoice.Lines)
            subtotal += line.Price * line.Qty;
        return subtotal * (1m + TaxRate);
    }
}

public static class Program
{
    public static void Main()
    {
        var calc = new InvoiceCalculator();

        Check("empty invoice is zero",
            calc.Total(new Invoice("A", [])) == 0m);

        Check("single line applies 20% tax",
            calc.Total(new Invoice("A", [new InvoiceLine("X", 100m, 1)])) == 120m);

        Check("multiple lines sum then tax",
            calc.Total(new Invoice("A", [
                new InvoiceLine("X", 10m, 2),
                new InvoiceLine("Y", 5m, 4)
            ])) == 48m);
    }

    private static void Check(string name, bool ok) =>
        Console.WriteLine($"{(ok ? "PASS" : "FAIL")}: {name}");
}

// Expected output:
// PASS: empty invoice is zero
// PASS: single line applies 20% tax
// PASS: multiple lines sum then tax
```

---

## Example 4: Over-splitting — anemic shrapnel, and the cohesive correction

The first half shows SRP taken too far: one class per arithmetic step that always change
together. The second half merges the shrapnel back into one cohesive `OrderTotaller`.

```csharp
using System;
using System.Collections.Generic;

namespace SrpExamples.OverSplit;

public sealed record OrderLine(decimal Price, int Qty);

// ---------- WRONG: anemic shrapnel (these always change together) ----------
public sealed class LineMultiplier { public decimal Apply(OrderLine l) => l.Price * l.Qty; }
public sealed class Accumulator { public decimal Add(decimal a, decimal b) => a + b; }
public sealed class TaxApplier { public decimal Apply(decimal x) => x * 1.20m; }

// ---------- RIGHT: one cohesive responsibility ("compute the order total") ----------
public sealed class OrderTotaller
{
    private const decimal TaxRate = 0.20m;
    public decimal Total(IReadOnlyList<OrderLine> lines)
    {
        decimal subtotal = 0m;
        foreach (var line in lines)
            subtotal += line.Price * line.Qty;
        return subtotal * (1m + TaxRate);
    }
}

public static class Program
{
    public static void Main()
    {
        List<OrderLine> lines = [new OrderLine(10m, 2), new OrderLine(5m, 4)];

        // shrapnel version: ceremony, three objects, one concept
        var mult = new LineMultiplier();
        var acc = new Accumulator();
        var tax = new TaxApplier();
        decimal sub = 0m;
        foreach (var l in lines) sub = acc.Add(sub, mult.Apply(l));
        Console.WriteLine($"shrapnel total: {tax.Apply(sub)}");

        // cohesive version: one focused class
        Console.WriteLine($"cohesive total: {new OrderTotaller().Total(lines)}");
    }
}

// Expected output:
// shrapnel total: 48.0
// cohesive total: 48.0
```

## Sources

- DotNetTutorials — Single Responsibility Principle in C#:
  https://dotnettutorials.net/lesson/single-responsibility-principle/
- DotNetTutorials — SOLID Design Principles in C#:
  https://dotnettutorials.net/lesson/solid-design-principles/
- Microsoft Learn — Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn — Architectural principles:
  https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/architectural-principles

Verified 2026-06-20.
