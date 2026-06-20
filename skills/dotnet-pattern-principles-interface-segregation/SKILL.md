---
name: dotnet-pattern-principles-interface-segregation
description: >
  Use when a class is forced to implement methods it does not need — you find
  yourself writing `throw new NotImplementedException()` or `NotSupportedException`
  for interface members a type cannot honor, or when one "do-everything" interface
  (Print + Scan + Fax, or a 20-method `IRepository`) drags unrelated dependencies
  and fake implementations into clients that only use a slice of it.
  Prevents the "fat interface" smell where every implementer pays for every member,
  and prevents confusing a one-method violation (ISP) with a base-type contract
  violation (Liskov).
  Covers the ISP definition, the fat-interface smell, the WRONG-then-RIGHT split into
  role interfaces (`IPrinter`/`IScanner`/`IFax`), composing small interfaces, default
  interface methods caveats, how ISP relates to LSP and SRP, and how role interfaces
  enable DI. Targets C# 13 / .NET 10.
  Keywords: interface segregation principle, ISP, SOLID I, fat interface, role
  interface, client-specific interface, NotImplementedException in interface,
  NotSupportedException stub, split a big interface, too many methods on one interface,
  IRepository god interface, IMachine print scan fax, segregate interface,
  how do I avoid implementing methods I don't need, small focused interfaces.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Interface Segregation Principle

No client should be forced to depend on methods it does not use; prefer many small role-specific interfaces over one fat general-purpose interface.

## Quick Reference

| Concept             | Meaning                                                              | C# construct                                                |
| ------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------- |
| Fat interface       | One interface bundling unrelated members many implementers can't honor | A big `interface` whose stubs `throw NotImplementedException` |
| Role interface      | A small interface for ONE capability / client need                  | `interface IPrinter { void Print(...); }`                   |
| Client              | The code that depends on a capability                               | A consumer typed to the narrow role interface, not the fat one |
| Composition         | A type that supports several roles implements several interfaces    | `class Mfp : IPrinter, IScanner, IFax`                      |

| Apply ISP when...                                               | It's NOT an ISP problem when...                                 |
| --------------------------------------------------------------- | -------------------------------------------------------------- |
| An implementer leaves some members empty / throwing             | Every implementer meaningfully implements every member         |
| Clients use only a subset of an interface's members             | All clients call the whole interface                           |
| Unrelated capabilities are bolted onto one interface            | The members form one cohesive responsibility (that's fine)     |
| A mock/test double must stub members the test never exercises   | The interface is already minimal (1-3 cohesive methods)        |

## Decision Tree

```
Is this interface too fat?
├─ Do any implementers throw NotImplementedException / NotSupportedException
│  for a member they cannot honor?
│   ├─ Yes -> SPLIT: extract that member into its own role interface.
│   └─ No  -> continue
├─ Do different clients use disjoint subsets of the members?
│   ├─ Yes -> SPLIT along client needs (one role interface per need).
│   └─ No  -> continue
└─ Are the members one cohesive capability that all implementers honor?
    └─ Yes -> leave it; splitting now would be fragmentation, not segregation.
```

```
ISP vs LSP vs SRP
├─ A subtype throws/no-ops to fake a base member it can't honor?
│   ├─ The member came from a FAT interface the type shouldn't implement -> ISP (split the interface).
│   └─ The type IS-A genuine subtype but breaks the contract  -> LSP (fix the hierarchy / model).
└─ One class/interface does several unrelated jobs?
    ├─ A CLASS with several reasons to change -> SRP.
    └─ An INTERFACE forcing unrelated members on implementers -> ISP (the interface-level SRP).
```

## Structure

- **Fat interface** -> the smell: one `interface` (e.g. `IMachine`) bundling `Print`, `Scan`, `Fax`. A simple printer must implement `Scan`/`Fax` it cannot do.
- **Role interface** -> one small `interface` per capability: `IPrinter`, `IScanner`, `IFax`. Each declares only the members of one role.
- **Implementer** -> a class implements ONLY the roles it supports: `SimplePrinter : IPrinter`; `MultiFunctionMachine : IPrinter, IScanner, IFax`.
- **Client** -> depends on the narrowest role it needs (`IPrinter print`), so it is unaffected by `IScanner`/`IFax` changes and is trivial to mock.

## Patterns

### 1. The smell: a fat interface with stubbed members (WRONG)

A printer that can only print is forced to implement scanning and faxing. The stubs lie about the type's capabilities and blow up at runtime.

```csharp
public interface IMachine
{
    void Print(string doc);
    void Scan(string doc);
    void Fax(string doc);
}

// A basic office printer cannot scan or fax — but the interface forces it to.
public sealed class SimplePrinter : IMachine
{
    public void Print(string doc) => Console.WriteLine($"Printing {doc}");

    // These exist ONLY to satisfy the fat interface. This is the ISP violation.
    public void Scan(string doc) => throw new NotSupportedException("No scanner");
    public void Fax(string doc)  => throw new NotSupportedException("No fax");
}

// Worse: a client that only needs printing still depends on Scan/Fax via IMachine,
// and any caller can call printer.Scan(...) and crash at runtime.
```

Why it fails in .NET: the compiler is satisfied, but the runtime is not. Callers see `Scan`/`Fax` on the type, a test double must stub them, and `NotSupportedException` turns a design error into a production crash — also an LSP break (a subtype that throws where the contract says "works").

### 2. The fix: split into role interfaces (RIGHT)

One interface per capability. A type implements only the roles it truly supports.

```csharp
public interface IPrinter { void Print(string doc); }
public interface IScanner { void Scan(string doc); }
public interface IFax     { void Fax(string doc); }

// Implements only what it supports — no stubs, no lies, no runtime surprises.
public sealed class SimplePrinter : IPrinter
{
    public void Print(string doc) => Console.WriteLine($"Printing {doc}");
}

// A device that supports several roles composes several interfaces.
public sealed class MultiFunctionMachine : IPrinter, IScanner, IFax
{
    public void Print(string doc) => Console.WriteLine($"Printing {doc}");
    public void Scan(string doc)  => Console.WriteLine($"Scanning {doc}");
    public void Fax(string doc)   => Console.WriteLine($"Faxing {doc}");
}
```

### 3. Clients depend on the narrowest role they need

A client typed to `IPrinter` cannot accidentally call `Scan`, is unaffected by changes to `IFax`, and is trivial to substitute in tests.

```csharp
// Depends on exactly one capability. Accepts SimplePrinter OR MultiFunctionMachine.
public sealed class PrintJob(IPrinter printer)
{
    public void Run(string doc) => printer.Print(doc);
}

// var job = new PrintJob(new SimplePrinter());          // works
// var job = new PrintJob(new MultiFunctionMachine());   // also works
```

### 4. Composing role interfaces when a client genuinely needs two roles

If a client needs print + scan together, ask for both — either as two parameters, or via a small composed interface. Compose ONLY when the combination is itself a meaningful, reused role.

```csharp
// Combine via constructor when a workflow needs both capabilities.
public sealed class CopyMachine(IScanner scanner, IPrinter printer)
{
    public void Copy(string doc) { scanner.Scan(doc); printer.Print(doc); }
}

// Or define a composed role interface ONLY if "copier" is a real, reused abstraction.
public interface ICopier : IScanner, IPrinter { }

public sealed class OfficeCopier : ICopier
{
    public void Scan(string doc)  => Console.WriteLine($"Scanning {doc}");
    public void Print(string doc) => Console.WriteLine($"Printing {doc}");
}
```

### 5. Splitting a fat `IRepository` along read/write roles

The same smell appears in data access: a 20-method `IRepository<T>` forces read-only consumers to depend on `Add`/`Update`/`Delete`. Segregate by client need.

```csharp
// WRONG: one interface; a read-only query service is forced to depend on writes.
public interface IRepository<T>
{
    T? GetById(int id);
    IReadOnlyList<T> GetAll();
    void Add(T entity);
    void Update(T entity);
    void Delete(int id);
    void SaveChanges();
    // ... 14 more members
}

// RIGHT: split into role interfaces; clients depend on the slice they use.
public interface IReadRepository<T>
{
    T? GetById(int id);
    IReadOnlyList<T> GetAll();
}

public interface IWriteRepository<T>
{
    void Add(T entity);
    void Update(T entity);
    void Delete(int id);
}

// A reporting service takes IReadRepository<Order>; it can never mutate, and its
// mock stubs two methods instead of twenty.
public sealed class SalesReport(IReadRepository<Order> orders)
{
    public int Count() => orders.GetAll().Count;
}

public sealed record Order(int Id, decimal Total);
```

### 6. Default interface methods: a caveat, not a license to keep fat interfaces

C# 8+ allows default implementations in interfaces. They are useful for evolving an interface without breaking implementers — but using them to give `Scan`/`Fax` a default body so a printer "doesn't have to" implement them re-creates the fat-interface smell: the printer still claims to be `IMachine` and still has `Scan` in its public surface.

```csharp
// TEMPTING BUT WRONG as an ISP fix: defaults that throw still expose the capability.
public interface IMachine
{
    void Print(string doc);
    void Scan(string doc) => throw new NotSupportedException();  // smell remains
    void Fax(string doc)  => throw new NotSupportedException();
}

// CORRECT use of a default method: a genuinely optional, sensibly-defaulted member
// on an ALREADY cohesive interface — e.g. a convenience overload.
public interface IPrinter
{
    void Print(string doc);
    void PrintAll(IEnumerable<string> docs)   // default = call Print per item
    {
        foreach (var d in docs) Print(d);
    }
}
```

ALWAYS prefer splitting the interface over papering over a fat one with throwing defaults.

## .NET in the wild

- **Segregated collection interfaces** — the BCL exposes the same collection as a ladder of small interfaces so each client depends on the least it needs: `IEnumerable<T>` (iterate), `IReadOnlyCollection<T>` (+ `Count`), `IReadOnlyList<T>` (+ indexer), `ICollection<T>` (+ `Add`/`Remove`), `IList<T>` (+ index mutation). A method taking `IEnumerable<T>` is the canonical ISP win — it accepts arrays, `List<T>`, LINQ pipelines, and never forces mutation.
- **`IServiceProvider` vs `IServiceScopeFactory`** — resolving a service (`GetService`) and creating a DI scope (`CreateScope`) are separate role interfaces, so most consumers depend only on `IServiceProvider`.
- **Small ASP.NET Core abstractions** — `IActionFilter`, `IAsyncActionFilter`, `IResultFilter`, `IExceptionFilter` are split so a filter implements only the stage it cares about, rather than one fat `IFilter` with empty hooks.
- **`Stream` capability queries** — `Stream` exposes `CanRead`/`CanWrite`/`CanSeek`; the BCL's preferred newer designs (e.g. `System.IO.Pipelines` `PipeReader`/`PipeWriter`) instead segregate read and write into separate types, the modern ISP approach.
- **`IHostedService` / `IHostedLifecycleService`** — a background service implements the minimal lifecycle role it needs rather than a fat lifecycle interface.

## Anti-patterns (summary)

- NEVER satisfy an interface member with `throw new NotImplementedException()` / `NotSupportedException` — if a type can't honor it, the member doesn't belong on an interface that type implements.
- NEVER grow one interface to serve every client; split it into role interfaces along client needs (the interface-level SRP).
- NEVER force read-only consumers to depend on write methods — segregate `IReadRepository<T>` from `IWriteRepository<T>`.
- NEVER use throwing default interface methods to keep a fat interface alive — that re-creates the smell and still leaks the capability into the public surface.
- NEVER over-segment: one method per interface for members that are always implemented together is fragmentation, not segregation.
- NEVER type a client to a fat interface when it uses one slice — accept the narrowest role (`IPrinter`, `IEnumerable<T>`) so changes and mocks stay small.
- NEVER ignore that a stubbed/throwing member is ALSO an LSP break — fix the interface, not just the symptom.

## Cross-references

- `dotnet-pattern-principles-liskov-substitution` — throwing stubs that satisfy a fat interface are also LSP violations; ISP removes the cause.
- `dotnet-pattern-principles-dependency-inversion` — role interfaces are the abstractions clients depend on; ISP keeps those abstractions narrow.
- `dotnet-pattern-principles-solid-overview` — how the five principles fit together.
- `dotnet-pattern-core-overview` — pattern and principle catalog with selection guidance.

## Sources

- https://dotnettutorials.net/lesson/interface-segregation-principle/
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1
- https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface
- https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/default-interface-methods-versions

Verified 2026-06-20.
