# Builder: Complete Runnable Examples

Each program is self-contained: copy into a `Program.cs` of a .NET 10 console
project (`dotnet new console`) and run with `dotnet run`. Expected console output
is shown as a trailing comment.

## Example 1: Classic GoF Builder with a Director (two representations)

Demonstrates Product, Builder, two ConcreteBuilders, and a Director driving the
same recipe to produce different representations.

```csharp
using System;

namespace Builder.Classic;

// Product
public sealed class Report
{
    public string Header { get; set; } = "";
    public string Body { get; set; } = "";
    public string Footer { get; set; } = "";
    public override string ToString() => $"{Header}\n{Body}\n{Footer}";
}

// Builder
public interface IReportBuilder
{
    void BuildHeader(string title);
    void BuildBody(string content);
    void BuildFooter(string note);
    Report GetResult();
}

// ConcreteBuilder A
public sealed class PlainTextReportBuilder : IReportBuilder
{
    private readonly Report _report = new();
    public void BuildHeader(string title) => _report.Header = $"=== {title} ===";
    public void BuildBody(string content) => _report.Body = content;
    public void BuildFooter(string note) => _report.Footer = $"-- {note} --";
    public Report GetResult() => _report;
}

// ConcreteBuilder B
public sealed class HtmlReportBuilder : IReportBuilder
{
    private readonly Report _report = new();
    public void BuildHeader(string title) => _report.Header = $"<h1>{title}</h1>";
    public void BuildBody(string content) => _report.Body = $"<p>{content}</p>";
    public void BuildFooter(string note) => _report.Footer = $"<footer>{note}</footer>";
    public Report GetResult() => _report;
}

// Director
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

public static class Program
{
    public static void Main()
    {
        var director = new ReportDirector();

        Report text = director.Construct(new PlainTextReportBuilder(), "Sales", "Q1 up 10%");
        Console.WriteLine(text);

        Console.WriteLine();

        Report html = director.Construct(new HtmlReportBuilder(), "Sales", "Q1 up 10%");
        Console.WriteLine(html);
    }
}

// Expected output:
// === Sales ===
// Q1 up 10%
// -- End of report --
//
// <h1>Sales</h1>
// <p>Q1 up 10%</p>
// <footer>End of report</footer>
```

## Example 2: Idiomatic fluent builder with validation (no Director)

Demonstrates the .NET-preferred shape: a fluent builder that returns `this`,
validates required state in `Build()`, and produces an immutable `record`.

```csharp
using System;
using System.Collections.Generic;

namespace Builder.Fluent;

public sealed record HttpRequest
{
    public required string Url { get; init; }
    public string Method { get; init; } = "GET";
    public string? Body { get; init; }
    public int TimeoutSeconds { get; init; } = 30;
    public IReadOnlyList<string> Headers { get; init; } = [];

    public override string ToString() =>
        $"{Method} {Url} timeout={TimeoutSeconds}s headers=[{string.Join(", ", Headers)}] body={Body ?? "<none>"}";
}

public sealed class HttpRequestBuilder
{
    private string? _url;
    private string _method = "GET";
    private string? _body;
    private int _timeout = 30;
    private readonly List<string> _headers = [];

    public HttpRequestBuilder Url(string url) { _url = url; return this; }
    public HttpRequestBuilder Method(string method) { _method = method; return this; }
    public HttpRequestBuilder Body(string body) { _body = body; return this; }
    public HttpRequestBuilder Timeout(int seconds) { _timeout = seconds; return this; }
    public HttpRequestBuilder Header(string header) { _headers.Add(header); return this; }

    public HttpRequest Build()
    {
        if (string.IsNullOrWhiteSpace(_url))
            throw new InvalidOperationException("Url is required before Build().");

        return new HttpRequest
        {
            Url = _url,
            Method = _method,
            Body = _body,
            TimeoutSeconds = _timeout,
            Headers = _headers.ToArray() // copy into an immutable snapshot
        };
    }
}

public static class Program
{
    public static void Main()
    {
        HttpRequest request = new HttpRequestBuilder()
            .Url("https://api.example.com/orders")
            .Method("POST")
            .Header("Accept: application/json")
            .Header("Authorization: Bearer xyz")
            .Body("{ \"id\": 1 }")
            .Timeout(60)
            .Build();

        Console.WriteLine(request);

        try
        {
            _ = new HttpRequestBuilder().Method("GET").Build(); // no Url set
        }
        catch (InvalidOperationException ex)
        {
            Console.WriteLine($"Rejected: {ex.Message}");
        }
    }
}

// Expected output:
// POST https://api.example.com/orders timeout=60s headers=[Accept: application/json, Authorization: Bearer xyz] body={ "id": 1 }
// Rejected: Url is required before Build().
```

## Example 3: Staged / step builder (compile-time required-step enforcement)

Demonstrates splitting the fluent API into per-step interfaces so the type system
forbids calling `Build()` before required steps. The telescoping-constructor
alternative is shown for contrast.

```csharp
using System;
using System.Collections.Generic;

namespace Builder.Staged;

public sealed record Pizza(string Size, string Crust, IReadOnlyList<string> Toppings)
{
    public override string ToString() =>
        $"{Size} {Crust}-crust pizza with [{string.Join(", ", Toppings)}]";
}

public interface ISizeStep { ICrustStep Size(string size); }
public interface ICrustStep { IToppingStep Crust(string crust); }
public interface IToppingStep
{
    IToppingStep AddTopping(string topping);
    Pizza Build();
}

public sealed class PizzaBuilder : ISizeStep, ICrustStep, IToppingStep
{
    private string _size = "";
    private string _crust = "";
    private readonly List<string> _toppings = [];

    private PizzaBuilder() { }

    public static ISizeStep Start() => new PizzaBuilder();

    public ICrustStep Size(string size) { _size = size; return this; }
    public IToppingStep Crust(string crust) { _crust = crust; return this; }
    public IToppingStep AddTopping(string topping) { _toppings.Add(topping); return this; }
    public Pizza Build() => new(_size, _crust, _toppings.ToArray());
}

public static class Program
{
    public static void Main()
    {
        // The compiler forces Size() then Crust() before AddTopping()/Build().
        Pizza pizza = PizzaBuilder.Start()
            .Size("Large")
            .Crust("Thin")
            .AddTopping("Cheese")
            .AddTopping("Mushroom")
            .Build();

        Console.WriteLine(pizza);

        // PizzaBuilder.Start().Build();          // DOES NOT COMPILE: no Build() on ISizeStep
        // PizzaBuilder.Start().Crust("Thin");    // DOES NOT COMPILE: no Crust() on ISizeStep
    }
}

// Expected output:
// Large Thin-crust pizza with [Cheese, Mushroom]
```

## Example 4: BCL fluent builders in action (StringBuilder + ImmutableArray.Builder)

Demonstrates that the pattern is already in the framework: a mutable
`StringBuilder` producing an immutable `string`, and an
`ImmutableArray<T>.Builder` producing an immutable array.

```csharp
using System;
using System.Collections.Immutable;
using System.Text;

namespace Builder.InTheWild;

public static class Program
{
    public static void Main()
    {
        // StringBuilder: fluent steps, then ToString() yields the immutable product.
        string message = new StringBuilder()
            .Append("Order ")
            .Append(42)
            .Append(" shipped")
            .ToString();
        Console.WriteLine(message);

        // ImmutableArray<T>.Builder: staged mutation, then ToImmutable().
        ImmutableArray<string>.Builder builder = ImmutableArray.CreateBuilder<string>();
        builder.Add("apple");
        builder.Add("banana");
        builder.Add("cherry");
        ImmutableArray<string> fruits = builder.ToImmutable();

        Console.WriteLine(string.Join(", ", fruits));
        Console.WriteLine($"Count: {fruits.Length}");
    }
}

// Expected output:
// Order 42 shipped
// apple, banana, cherry
// Count: 3
```

## Sources

- https://dotnettutorials.net/lesson/builder-design-pattern/
- https://learn.microsoft.com/dotnet/api/system.text.stringbuilder
- https://learn.microsoft.com/dotnet/api/system.collections.immutable.immutablearray-1.builder
- https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/required
- https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/init

Verified 2026-06-20.
