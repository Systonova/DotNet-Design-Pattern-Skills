---
name: dotnet-pattern-creational-builder
description: >
  Use when you must construct a complex object step by step, when you have a
  constructor with too many parameters (especially many optional ones), or when
  you describe "I keep adding overloads for every combination of optional fields"
  or "I want a readable, chainable configuration API that ends in a finished
  object".
  Prevents confusing Builder with Factory (Builder assembles one product over
  many steps; a Factory returns a product in one call) and prevents mistaking a
  generic Fluent Interface for the Builder pattern.
  Covers the GoF Builder (Director, Builder, ConcreteBuilder, Product), the
  Fluent Interface (method chaining returning this), the telescoping-constructor
  problem, and idiomatic .NET (record + required/init, the staged/step builder,
  when to skip the Director). Targets C# 13 / .NET 10.
  Keywords: Builder pattern, Builder design pattern, Fluent Interface, fluent
  builder, method chaining, telescoping constructor, too many constructor
  parameters, optional parameters, step builder, staged builder, immutable
  object construction, StringBuilder, WebApplicationBuilder, ConfigurationBuilder,
  how do I build an object with many optional fields, how do I make a chainable
  configuration API.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Builder Design Pattern

Separate the construction of a complex object from its representation so that the
same construction process can create different representations.

## Quick Reference

| GoF role | Responsibility | C# construct |
| --- | --- | --- |
| Product | The complex object being built | `record`/`sealed class` (e.g. `Report`) |
| Builder | Abstract step interface | `interface IReportBuilder` |
| ConcreteBuilder | Implements steps, holds partial state, exposes `Build()` | `sealed class PdfReportBuilder : IReportBuilder` |
| Director | Knows the recipe (the order of steps) | `sealed class ReportDirector` |
| Client | Picks a builder, drives or hands it to the Director | `Main` |

Use when / avoid when:

| Use Builder when | Avoid Builder when |
| --- | --- |
| Construction takes many steps, some optional | The object has 1-3 required fields and no variation |
| Many parameters, several optional → telescoping constructors | A simple object initializer or primary constructor suffices |
| You need several representations from one build process | One representation only and no step ordering |
| The product should be immutable but assembled gradually | The product is naturally mutable and trivially constructed |

## Decision Tree

```
Should I use Builder here?
├─ Is the object trivial (<= 3 fields, all required)?
│   └─ YES → use a record / primary constructor. STOP.
├─ Do you have a constructor exploding into overloads for optional args?
│   └─ YES → Builder (or record + init) solves the telescoping problem.
├─ Do you need the SAME steps to yield DIFFERENT representations
│   (e.g. PDF vs HTML report)?
│   └─ YES → classic Builder with a Director.
├─ Do you only need one representation but a readable config API?
│   └─ YES → fluent builder, SKIP the Director.
└─ Are some fields REQUIRED and order matters at compile time?
    └─ YES → staged/step builder (interface per step).

Builder vs Factory Method
├─ One call returns a finished product, you pick WHICH type → Factory Method.
└─ Many calls assemble ONE product over steps → Builder.

Builder vs Fluent Interface
├─ Method chaining that mutates and returns `this`/a new value → Fluent Interface
│   (a coding STYLE; can apply to any API, e.g. LINQ).
└─ Chaining specifically to assemble a product ending in Build() → fluent BUILDER.
```

## Structure

- Product → the immutable or complex target type (`Report`).
- Builder → the abstract recipe of steps (`IReportBuilder`).
- ConcreteBuilder → one implementation per representation; accumulates state and
  returns the finished Product from `Build()`.
- Director → optional; encapsulates a fixed construction sequence so clients do
  not repeat it.
- Client → chooses a ConcreteBuilder, optionally passes it to a Director.

## Patterns

### 1. Classic GoF Builder (Director + Builder + ConcreteBuilder + Product)

The Director owns the recipe; ConcreteBuilders own the representation.

```csharp
namespace Patterns.Builder.Classic;

// Product
public sealed class Report
{
    public string Header { get; set; } = "";
    public string Body { get; set; } = "";
    public string Footer { get; set; } = "";
    public override string ToString() => $"{Header}\n{Body}\n{Footer}";
}

// Builder (abstract steps)
public interface IReportBuilder
{
    void BuildHeader(string title);
    void BuildBody(string content);
    void BuildFooter(string note);
    Report GetResult();
}

// ConcreteBuilder
public sealed class PlainTextReportBuilder : IReportBuilder
{
    private readonly Report _report = new();
    public void BuildHeader(string title) => _report.Header = $"=== {title} ===";
    public void BuildBody(string content) => _report.Body = content;
    public void BuildFooter(string note) => _report.Footer = $"-- {note} --";
    public Report GetResult() => _report;
}

// Director (knows the recipe)
public sealed class ReportDirector
{
    public Report Construct(IReportBuilder builder, string title, string content)
    {
        builder.BuildHeader(title);
        builder.BuildBody(content);
        builder.BuildFooter("End of report");
        return builder.GetResult();
    }
}
```

Client: `new ReportDirector().Construct(new PlainTextReportBuilder(), "Sales", "Q1 numbers");`

### 2. The telescoping-constructor problem (what Builder solves)

NEVER grow a chain of constructor overloads for optional fields:

```csharp
// ANTI-PATTERN: telescoping constructors.
public sealed class HttpRequestBad
{
    public HttpRequestBad(string url) : this(url, "GET") { }
    public HttpRequestBad(string url, string method) : this(url, method, null) { }
    public HttpRequestBad(string url, string method, string? body)
        : this(url, method, body, 30) { }
    public HttpRequestBad(string url, string method, string? body, int timeout)
    { /* ... call sites become new HttpRequestBad(url, "GET", null, 30) -- unreadable */ }
}
```

Call sites lose meaning (`new(url, "GET", null, 30)`), and every new optional
field doubles the overloads. A builder names each step.

### 3. Fluent Interface (method chaining returning `this`)

A Fluent Interface is a STYLE: each setter returns the builder so calls chain.
It is not, by itself, the Builder pattern, but it is the most common shape of a
.NET fluent builder.

```csharp
namespace Patterns.Builder.Fluent;

public sealed class HttpRequest
{
    public required string Url { get; init; }
    public string Method { get; init; } = "GET";
    public string? Body { get; init; }
    public int TimeoutSeconds { get; init; } = 30;
}

public sealed class HttpRequestBuilder
{
    private string _url = "";
    private string _method = "GET";
    private string? _body;
    private int _timeout = 30;

    public HttpRequestBuilder Url(string url) { _url = url; return this; }
    public HttpRequestBuilder Method(string method) { _method = method; return this; }
    public HttpRequestBuilder Body(string body) { _body = body; return this; }
    public HttpRequestBuilder Timeout(int seconds) { _timeout = seconds; return this; }

    public HttpRequest Build() => new()
    {
        Url = _url, Method = _method, Body = _body, TimeoutSeconds = _timeout
    };
}
```

Usage: `new HttpRequestBuilder().Url("/api").Method("POST").Body("{}").Build();`
The Director is gone because there is one representation and the client owns the
order.

### 4. Idiomatic .NET: immutable target via `record` + `required`/`init`

When every consumer can supply all values at once, you often need NO builder at
all. C# object initializers plus `required`/`init` give compile-time safety:

```csharp
namespace Patterns.Builder.Idiomatic;

public sealed record EmailMessage
{
    public required string To { get; init; }
    public required string Subject { get; init; }
    public string Body { get; init; } = "";
    public IReadOnlyList<string> Cc { get; init; } = [];
}

// The compiler ENFORCES that To and Subject are set; Body/Cc are optional.
// var m = new EmailMessage { To = "a@x.com", Subject = "Hi" };
```

ALWAYS prefer this over a builder when construction is a single expression. Reach
for a builder when values arrive across multiple steps, need validation, or must
yield multiple representations.

### 5. Staged / step builder (compile-time required-step enforcement)

A plain fluent builder cannot force the caller to set required fields. A staged
builder splits the API into interfaces, one per step, so the type system makes
illegal call orders unrepresentable:

```csharp
namespace Patterns.Builder.Staged;

public sealed record Pizza(string Size, string Crust, IReadOnlyList<string> Toppings);

public interface ISizeStep { ICrustStep Size(string size); }
public interface ICrustStep { IToppingStep Crust(string crust); }
public interface IToppingStep
{
    IToppingStep AddTopping(string topping);
    Pizza Build();
}

public sealed class PizzaBuilder : ISizeStep, ICrustStep, IToppingStep
{
    private string _size = "", _crust = "";
    private readonly List<string> _toppings = [];

    public static ISizeStep Start() => new PizzaBuilder();
    public ICrustStep Size(string size) { _size = size; return this; }
    public IToppingStep Crust(string crust) { _crust = crust; return this; }
    public IToppingStep AddTopping(string topping) { _toppings.Add(topping); return this; }
    public Pizza Build() => new(_size, _crust, _toppings);
}

// PizzaBuilder.Start().Size("L").Crust("thin").AddTopping("cheese").Build();
// You CANNOT call Build() before Size and Crust -- it won't compile.
```

## .NET in the wild

- `System.Text.StringBuilder` — the canonical mutable builder; `Append`/`Insert`
  steps then `ToString()` produces the immutable `string` product.
- `Microsoft.AspNetCore.Builder.WebApplicationBuilder` and `HostBuilder` /
  `HostApplicationBuilder` — assemble services, configuration, and logging, then
  `Build()` returns the configured app/host.
- `Microsoft.Extensions.Configuration.ConfigurationBuilder` — chained `AddJsonFile`,
  `AddEnvironmentVariables`, then `Build()` returns an `IConfiguration`.
- `Microsoft.EntityFrameworkCore.DbContextOptionsBuilder` — fluent `UseSqlServer`,
  `EnableSensitiveDataLogging`, then `Options`.
- EF Core `ModelBuilder` — fluent entity configuration inside `OnModelCreating`.
- `System.UriBuilder` — set `Scheme`/`Host`/`Path`/`Query`, read back a `Uri`.
- `System.Collections.Immutable.ImmutableArray<T>.Builder` — mutable staging area
  that produces an immutable array via `ToImmutable()`.

These are fluent builders; almost none ship a separate Director, confirming that
in .NET the Director is usually omitted.

## Anti-patterns (summary)

- NEVER grow telescoping constructor overloads for optional fields; use a builder
  or `record` + `init`.
- NEVER build a Builder for a trivial object — a `record` with `required`/`init`
  is shorter and compiler-checked.
- NEVER let a fluent `Build()` silently return a half-built product; validate
  required state and throw `InvalidOperationException`.
- NEVER share one builder instance across threads or reuse it after `Build()`
  without resetting; its accumulated state is mutable.
- NEVER forget to `return this` from a chaining method — it returns `void` and
  breaks the chain.
- NEVER confuse Builder with Factory Method; a factory returns a product in one
  call without step accumulation.
- NEVER expose mutable collection fields on the product; copy into an
  `IReadOnlyList<T>` in `Build()`.

Full detail with fixes in `references/anti-patterns.md`.

## Cross-references

- dotnet-pattern-creational-factory-method
- dotnet-pattern-creational-prototype
- dotnet-pattern-core-overview

## Sources

- https://dotnettutorials.net/lesson/builder-design-pattern/
- https://learn.microsoft.com/dotnet/api/system.text.stringbuilder
- https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.builder.webapplicationbuilder
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.configuration.configurationbuilder
- https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontextoptionsbuilder
- https://learn.microsoft.com/dotnet/api/system.uribuilder
- https://learn.microsoft.com/dotnet/api/system.collections.immutable.immutablearray-1.builder
- https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/required

Verified 2026-06-20.
