---
name: dotnet-pattern-principles-single-responsibility
description: >
  Use when one class is doing several jobs at once — for example a type that
  calculates numbers AND formats a report AND saves to a database AND sends email,
  and a change to any one concern forces you to edit and re-test the whole class.
  Use when you hear "this class is a god object", "this file keeps changing for
  unrelated reasons", "I can't unit-test the math without spinning up the database",
  or "how do I split a class that does too much".
  Prevents both the god-class smell and the opposite over-correction (anemic
  shrapnel — dozens of one-line classes that add ceremony without cohesion).
  Covers the "one reason to change" and "one actor" framings of SRP, cohesion vs
  coupling, the WRONG monolith then the RIGHT split (calculator, repository,
  formatter, notifier) wired via composition/DI, and how SRP motivates Facade,
  Strategy, and Factory. Targets C# 13 / .NET 10.
  Keywords: Single Responsibility Principle, SRP, the S in SOLID, one reason to
  change, one responsibility, separation of concerns, god class, god object,
  class doing too much, mixing concerns, cohesion, coupling, split a class,
  how do I break up a large class, why is this class so hard to test, fat class,
  swiss-army-knife class, actor, reason to change.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Single Responsibility Principle (SRP)

> A class should have only one reason to change.

SRP is the **S** in SOLID. It says each module should be responsible to **one, and
only one, actor** — one group of stakeholders that can demand a change. When two
unrelated concerns live in the same class, a change requested by one stakeholder
risks breaking the other, and the class becomes hard to understand, test, and reuse.

## Quick Reference

| Term | Meaning |
| --- | --- |
| Responsibility | A reason the class might be asked to change. |
| Actor (Uncle Bob's framing) | The role / stakeholder that requests that change (accounting, ops, marketing). |
| One reason to change (classic framing) | If you can name two distinct reasons the class would be edited, it has two responsibilities. |
| Cohesion | How focused a class is. SRP maximizes cohesion. |
| Coupling | How dependent classes are on each other. Splitting by responsibility lowers coupling between concerns. |

| Use when | Avoid when |
| --- | --- |
| A class mixes business logic, persistence, formatting, and I/O. | The "responsibilities" are really one cohesive concept (splitting yields anemic shrapnel). |
| Different stakeholders keep editing the same file for unrelated reasons. | A tiny value object or DTO that already has one job. |
| You cannot test the core logic without a database, network, or clock. | You would introduce indirection no caller benefits from. |
| Reuse is blocked because the logic you want is welded to I/O you do not. | Premature splitting before a second reason-to-change actually exists. |

## Decision Tree

```
Should I split this class?
|
+-- Can I name TWO distinct actors / stakeholders who would request a change?
|     (e.g. accounting changes tax math; ops changes the DB; design changes the report)
|     NO  -> leave it; one responsibility, do not over-split.
|     YES -> continue.
|
+-- Do those concerns change at DIFFERENT times for DIFFERENT reasons?
|     NO  -> they are cohesive; keep together.
|     YES -> extract each concern into its own class.
|
+-- After splitting, does each new class still do something meaningful?
      NO  -> you created anemic shrapnel; merge cohesive pieces back.
      YES -> wire the focused classes together via composition / DI.
```

```
SRP vs "just make smaller classes"
|
+-- SRP groups by REASON-TO-CHANGE / actor, not by line count.
+-- A 200-line class with one responsibility is fine.
+-- A 20-line class answering to two actors violates SRP.
```

## Structure

SRP is a principle, not a pattern, so its "participants" are the focused classes you
extract and the object that composes them:

- **Cohesive class** -> one C# `class` / `record` with a single reason to change.
- **Collaborator** -> another focused class it depends on through an `interface`.
- **Composition root** -> the DI container (`IServiceCollection`) or a factory that
  wires the focused classes together so callers see one entry point.

## Patterns

### 1. The smell: a god class with many reasons to change

The WRONG monolith. `Invoice` here answers to four different actors: accounting (the
totals math), the DBA (persistence), design/marketing (the report layout), and ops
(the email channel). A change from any one forces a recompile and re-test of all.

```csharp
// WRONG: four responsibilities, four reasons to change, in one class.
public sealed class Invoice
{
    public required string Customer { get; init; }
    public required IReadOnlyList<(string Item, decimal Price, int Qty)> Lines { get; init; }

    // Reason to change #1: accounting tweaks the tax/total rules.
    public decimal Total()
    {
        decimal sub = 0m;
        foreach (var l in Lines) sub += l.Price * l.Qty;
        return sub * 1.20m; // 20% tax baked in
    }

    // Reason to change #2: design wants a different report layout.
    public string Format() => $"Invoice for {Customer}: {Total():C}";

    // Reason to change #3: the DBA changes the storage mechanism.
    public void Save() => File.WriteAllText($"{Customer}.txt", Format());

    // Reason to change #4: ops switches the email provider.
    public void Email() => Console.WriteLine($"SMTP -> sent invoice to {Customer}");
}
```

### 2. The fix: split by responsibility, wire via composition

The RIGHT split. Each class has exactly one reason to change. They collaborate through
interfaces, so each can be tested and reused independently. The model (`Invoice`)
becomes a plain data record with no behavior welded to I/O.

```csharp
public sealed record InvoiceLine(string Item, decimal Price, int Qty);

public sealed record Invoice(string Customer, IReadOnlyList<InvoiceLine> Lines);

// Responsibility 1: the math. Answers to accounting. Pure, trivially testable.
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

// Responsibility 2: presentation. Answers to design.
public interface IInvoiceFormatter
{
    string Format(Invoice invoice, decimal total);
}

public sealed class TextInvoiceFormatter : IInvoiceFormatter
{
    public string Format(Invoice invoice, decimal total) =>
        $"Invoice for {invoice.Customer}: {total:C}";
}

// Responsibility 3: persistence. Answers to the DBA.
public interface IInvoiceRepository
{
    void Save(Invoice invoice, string rendered);
}

public sealed class FileInvoiceRepository : IInvoiceRepository
{
    public void Save(Invoice invoice, string rendered) =>
        Console.WriteLine($"DB <- saved invoice for {invoice.Customer}: {rendered}");
}

// Responsibility 4: notification. Answers to ops.
public interface IInvoiceNotifier
{
    void Notify(Invoice invoice, string rendered);
}

public sealed class EmailInvoiceNotifier : IInvoiceNotifier
{
    public void Notify(Invoice invoice, string rendered) =>
        Console.WriteLine($"SMTP -> emailed {invoice.Customer}: {rendered}");
}

// Composition: a thin coordinator. Its single reason to change is the workflow order.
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
```

Wiring at the composition root with the .NET container:

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<InvoiceCalculator>();
services.AddSingleton<IInvoiceFormatter, TextInvoiceFormatter>();
services.AddSingleton<IInvoiceRepository, FileInvoiceRepository>();
services.AddSingleton<IInvoiceNotifier, EmailInvoiceNotifier>();
services.AddSingleton<InvoiceService>();

using var provider = services.BuildServiceProvider();
var svc = provider.GetRequiredService<InvoiceService>();
svc.Process(new Invoice("Acme", [new InvoiceLine("Widget", 10m, 3)]));
```

### 3. Cohesion, coupling, testability, and reuse

SRP is the principle that maximizes **cohesion** (each class is about one thing) and,
by hiding collaborators behind interfaces, lowers **coupling** between concerns.

- **Testability:** `InvoiceCalculator.Total` is a pure function — assert on a number
  with no database, network, or clock. In the monolith you could not test the math
  without triggering `File.WriteAllText` and email.
- **Reuse:** `TextInvoiceFormatter` can render quotes, receipts, or invoices. Welded
  inside `Invoice.Format()`, it was reusable nowhere.
- **Swappability:** replace `FileInvoiceRepository` with a `SqlInvoiceRepository` and
  nothing else changes — the seam is the interface.

### 4. The over-splitting risk: anemic shrapnel

SRP does NOT mean "one method per class". Over-splitting yields **anemic shrapnel** —
a swarm of one-line classes (`AddOperation`, `TaxRateProvider`, `SubtotalAccumulator`)
that adds indirection and ceremony with no cohesion gain. If two pieces always change
together for the same reason, they belong together. Split by **actor**, not by line.

### 5. How SRP motivates the patterns

SRP is the design pressure that produces many GoF and architectural patterns:

- **Repository** separates persistence (one actor: the DBA) from domain logic.
- **Facade** gives a single, focused entry point over a subsystem whose parts each
  have their own responsibility.
- **Strategy** extracts a varying algorithm so the host class is not also responsible
  for every algorithm variant.
- **Factory** separates the responsibility of *creating* an object from *using* it.

## .NET in the wild

- **ASP.NET Core** is built on SRP: a **controller** handles HTTP, a **handler /
  service** holds business logic, and a **repository** handles persistence — three
  actors, three classes. Mixing EF Core queries into a controller action is the
  monolith smell.
- **`ILogger<T>`** is logging as its own responsibility, injected into business
  classes rather than each class formatting and writing its own log lines.
- **`System.Text.Json.JsonSerializer`** keeps serialization separate from your model:
  your POCO holds data; the serializer owns the JSON-shaping responsibility. The model
  does not have a `ToJson()` welded onto it.
- **`IOptions<T>`** isolates configuration binding from the components that consume it.

## Anti-patterns (summary)

- NEVER let a domain model also save itself, format itself, and email itself — split
  into model + calculator + repository + formatter + notifier.
- NEVER mix EF Core / `DbContext` access into a controller or a domain entity.
- NEVER measure SRP by line count; measure by **reasons to change / actors**.
- NEVER over-split into one-method classes that always change together (anemic shrapnel).
- NEVER put logging, caching, and retry logic inside the business method — inject them.
- NEVER give a class both a policy decision and the I/O that carries it out.
- NEVER keep "and" in a class's description ("calculates **and** persists"): that is two
  responsibilities.

See `references/anti-patterns.md` for WRONG/FIX code on each.

## Cross-references

- `dotnet-pattern-principles-solid-overview` — how SRP ties into the other four principles.
- `dotnet-pattern-architectural-repository` — extracting the persistence responsibility.
- `dotnet-pattern-structural-facade` — one focused entry point over many responsibilities.
- `dotnet-pattern-core-overview` — the catalog and how principles relate to patterns.

## Sources

- DotNetTutorials — Single Responsibility Principle in C#:
  https://dotnettutorials.net/lesson/single-responsibility-principle/
- DotNetTutorials — SOLID Design Principles in C#:
  https://dotnettutorials.net/lesson/solid-design-principles/
- Microsoft Learn — Architectural principles (separation of concerns, SRP):
  https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/architectural-principles
- Microsoft Learn — Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
