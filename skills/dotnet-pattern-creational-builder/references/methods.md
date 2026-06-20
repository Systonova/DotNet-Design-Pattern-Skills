# Builder: Participants, Structure, and Framework Surface

Formal reference for the Builder design pattern in C# 13 / .NET 10.

## Participant roles and responsibilities

| Participant | Responsibility |
| --- | --- |
| Product | The complex object under construction. May have many parts and require step-by-step assembly. Often immutable once built. |
| Builder | Declares the abstract step operations (`BuildPartA`, `BuildPartB`) and a result accessor (`GetResult`/`Build`). Defines the construction interface. |
| ConcreteBuilder | Implements the Builder steps for one representation. Keeps track of the representation it creates and provides the assembled Product. |
| Director | Constructs an object using the Builder interface. Encapsulates the recipe (the order and selection of steps). Optional in idiomatic .NET. |
| Client | Creates a ConcreteBuilder, optionally associates it with a Director, then triggers construction and retrieves the Product. |

## Text UML / ASCII class diagram

```
        +-------------------+        uses        +------------------+
        |     Director      |------------------->|  IReportBuilder  |
        +-------------------+                    +------------------+
        | Construct(b): P   |                    | BuildHeader()    |
        +-------------------+                    | BuildBody()      |
                                                 | BuildFooter()    |
                                                 | GetResult(): P   |
                                                 +--------+---------+
                                                          ^ implements
                                          +---------------+---------------+
                                          |                               |
                              +-----------------------+      +-----------------------+
                              | PlainTextReportBuilder|      |  PdfReportBuilder     |
                              +-----------------------+      +-----------------------+
                              | builds Report         |      | builds Report         |
                              +-----------------------+      +-----------------------+
                                          |                               |
                                          +--------------+----------------+
                                                         v creates
                                                  +--------------+
                                                  |   Report     |  (Product)
                                                  +--------------+
```

The Director depends only on the abstract `IReportBuilder`; swapping a
ConcreteBuilder changes the representation without changing the recipe.

## Builder vs Fluent Interface (precise distinction)

- Fluent Interface is a method-chaining STYLE: each operation returns a value
  (usually `this`, or a new immutable value) so calls compose left to right.
  Martin Fowler coined the term; it applies to any API (LINQ, `StringBuilder`,
  ASP.NET Core minimal-API configuration), not only object construction.
- The Builder PATTERN is about separating construction from representation.
- A fluent builder is the intersection: a Builder whose step methods are fluent
  and that terminates in a `Build()` returning the Product.

## Director: keep or drop

| Keep the Director when | Drop the Director when |
| --- | --- |
| Multiple representations share one construction recipe | One representation only |
| The recipe is reused across many call sites | The client naturally owns the order |
| You want to vary the recipe independently of the builder | Steps are simple/optional and self-describing |

Most .NET framework builders drop the Director (the caller chains the steps),
which is why `WebApplicationBuilder`, `ConfigurationBuilder`, and friends have no
Director type.

## Consequences (benefits and liabilities)

| Benefits | Liabilities |
| --- | --- |
| Lets you vary a product's internal representation | More moving parts than a constructor for simple objects |
| Isolates construction code from representation code | Requires a separate ConcreteBuilder per representation |
| Finer control over the construction process (step by step) | Mutable builder state is not thread-safe; not reusable after `Build()` unless reset |
| Supports immutable products assembled gradually | A plain fluent builder cannot enforce required fields at compile time (use a staged builder) |
| Produces readable, self-documenting call sites | Easy to confuse with Factory Method / Abstract Factory |

## Relationship to other patterns

- Factory Method / Abstract Factory: a factory returns a product in a single call
  and decides WHICH type; Builder assembles ONE product across multiple steps.
  Abstract Factory builds families of products; Builder builds one complex product.
- Prototype: an alternative to step-by-step construction; clone a configured
  prototype instead of rebuilding. A Builder can use a Prototype as its template.
- Composite: Builders are often used to construct Composite trees node by node.
- Singleton: a Director or builder is sometimes a Singleton, but this is incidental.

## BCL / framework API surface

```csharp
// System.Text.StringBuilder (mutable builder -> immutable string product)
public sealed class StringBuilder
{
    public StringBuilder Append(string? value);   // fluent step (returns this)
    public StringBuilder Insert(int index, string? value);
    public StringBuilder AppendLine(string? value);
    public override string ToString();            // produces the Product
}

// Microsoft.Extensions.Configuration.ConfigurationBuilder
public interface IConfigurationBuilder
{
    IConfigurationBuilder Add(IConfigurationSource source); // fluent step
    IConfigurationRoot Build();                             // produces IConfiguration
}

// Microsoft.AspNetCore.Builder.WebApplicationBuilder (no Director; caller drives)
public sealed class WebApplicationBuilder
{
    public IServiceCollection Services { get; }
    public ConfigurationManager Configuration { get; }
    public WebApplication Build();                          // produces the app
}

// System.Collections.Immutable: staged mutable builder -> immutable product
public struct ImmutableArray<T>
{
    public sealed class Builder
    {
        public void Add(T item);
        public ImmutableArray<T> ToImmutable();             // produces the Product
    }
    public static Builder CreateBuilder<T>();               // factory for the builder
}

// System.UriBuilder
public class UriBuilder
{
    public string Scheme { get; set; }
    public string Host { get; set; }
    public string Path { get; set; }
    public Uri Uri { get; }                                 // the Product
}
```

`StringBuilder.Append` returning `StringBuilder` is the BCL's textbook Fluent
Interface; `ImmutableArray<T>.CreateBuilder` + `ToImmutable` is the BCL's textbook
staged-builder-to-immutable-product flow.

## Sources

- https://dotnettutorials.net/lesson/builder-design-pattern/
- https://learn.microsoft.com/dotnet/api/system.text.stringbuilder
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.configuration.iconfigurationbuilder
- https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.builder.webapplicationbuilder
- https://learn.microsoft.com/dotnet/api/system.collections.immutable.immutablearray-1.builder
- https://learn.microsoft.com/dotnet/api/system.uribuilder

Verified 2026-06-20.
