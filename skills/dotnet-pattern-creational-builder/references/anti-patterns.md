# Builder: Anti-patterns and Fixes

Each entry lists the symptom, the WRONG code, why it fails specifically in
C# / .NET, and the FIX.

## 1. Telescoping constructors instead of a builder

Symptom: a class with a ladder of constructor overloads, one per optional field,
and unreadable call sites like `new Foo(url, "GET", null, 30, false)`.

WRONG:

```csharp
public sealed class HttpRequest
{
    public HttpRequest(string url) : this(url, "GET") { }
    public HttpRequest(string url, string method) : this(url, method, null) { }
    public HttpRequest(string url, string method, string? body)
        : this(url, method, body, 30) { }
    public HttpRequest(string url, string method, string? body, int timeout) { /* ... */ }
}

var r = new HttpRequest("/api", "GET", null, 30); // what do null and 30 mean?
```

Why it fails in C#: each new optional field multiplies overloads; positional
arguments lose meaning at the call site; you cannot tell `null` (no body) from a
defaulted body. Optional parameters help but bake defaults into the call site and
cannot express validation.

FIX: a fluent builder (named steps) or a `record` with `required`/`init`.

```csharp
public sealed record HttpRequest
{
    public required string Url { get; init; }
    public string Method { get; init; } = "GET";
    public string? Body { get; init; }
    public int TimeoutSeconds { get; init; } = 30;
}

var r = new HttpRequest { Url = "/api", TimeoutSeconds = 60 }; // self-documenting
```

## 2. Over-engineering a builder for a trivial object

Symptom: a Director, an interface, and a ConcreteBuilder for an object with three
required fields and no variation.

WRONG:

```csharp
public interface IPointBuilder { IPointBuilder X(int x); IPointBuilder Y(int y); Point Build(); }
public sealed class PointBuilder : IPointBuilder { /* 20 lines of ceremony */ }
var p = new PointBuilder().X(1).Y(2).Build();
```

Why it fails in C#: the builder adds indirection and mutable state for zero
benefit; the compiler already enforces required positional/init members.

FIX: a `record` (positional or with `required`).

```csharp
public sealed record Point(int X, int Y);
var p = new Point(1, 2);
```

## 3. `Build()` returns a half-built, invalid product

Symptom: `Build()` constructs the product even when required state was never set,
deferring the failure to a confusing `NullReferenceException` later.

WRONG:

```csharp
public HttpRequest Build() => new() { Url = _url! /* _url may be null */ };
```

Why it fails in C#: the `null!` suppression silences the warning but ships an
invalid object; the failure surfaces far from the cause.

FIX: validate in `Build()` and throw `InvalidOperationException`, or use a staged
builder so the compiler enforces order.

```csharp
public HttpRequest Build()
{
    if (string.IsNullOrWhiteSpace(_url))
        throw new InvalidOperationException("Url is required before Build().");
    return new HttpRequest { Url = _url };
}
```

## 4. Forgetting `return this` (or returning `void`) in a fluent step

Symptom: the chain does not compile, or a step returns `void` and breaks chaining.

WRONG:

```csharp
public void Url(string url) => _url = url;   // returns void
// new Builder().Url("/api").Method("POST"); // ERROR: void has no Method()
```

Why it fails in C#: a `void` method cannot be chained; the compiler reports
"'void' does not contain a definition for 'Method'".

FIX: return the builder type.

```csharp
public HttpRequestBuilder Url(string url) { _url = url; return this; }
```

## 5. Reusing a mutable builder across calls or threads

Symptom: one builder instance is cached and reused, leaking state between products,
or shared across threads and corrupting state.

WRONG:

```csharp
private static readonly HttpRequestBuilder Shared = new();
public HttpRequest Make(string url) => Shared.Url(url).Build(); // accumulates across calls
```

Why it fails in C#: a builder holds mutable fields and (for collections) the same
backing `List<T>`; concurrent or repeated use produces cross-contaminated or
torn results. Builders are not thread-safe.

FIX: create a fresh builder per product (they are cheap), or add an explicit
`Reset()`. Prefer a new instance.

```csharp
public HttpRequest Make(string url) => new HttpRequestBuilder().Url(url).Build();
```

## 6. Exposing a mutable collection on the product

Symptom: the product holds the builder's `List<T>` directly, so callers can mutate
the "finished" object.

WRONG:

```csharp
public sealed record Pizza(string Size, List<string> Toppings);
var p = new PizzaBuilder()...Build();
p.Toppings.Add("hacked"); // mutates a supposedly-finished product
```

Why it fails in C#: `record` value equality and the "immutable" contract are
broken because the referenced list is still mutable and shared with the builder.

FIX: copy into a read-only snapshot inside `Build()` and expose `IReadOnlyList<T>`.

```csharp
public sealed record Pizza(string Size, IReadOnlyList<string> Toppings);
public Pizza Build() => new(_size, _toppings.ToArray());
```

## 7. Confusing Builder with Factory Method

Symptom: a "builder" with a single `Build(type)` call that just news up a type by
a switch, doing no step-by-step assembly.

WRONG:

```csharp
public Animal Build(string kind) => kind switch
{
    "dog" => new Dog(),
    "cat" => new Cat(),
    _ => throw new ArgumentException(nameof(kind))
}; // this is selection, not assembly
```

Why it fails conceptually: there is no incremental construction; this is Factory
Method's job (choose WHICH type to instantiate in one call).

FIX: use Factory Method for type selection; reserve Builder for multi-step
assembly of one product. See dotnet-pattern-creational-factory-method.

## 8. Calling a non-fluent BCL builder fluently (e.g. `List<T>.Add`)

Symptom: assuming every "Add" method chains.

WRONG:

```csharp
var list = new List<string>().Add("a").Add("b"); // ERROR: Add returns void
```

Why it fails in C#: `List<T>.Add` returns `void` by design; only types that opt
into fluency (e.g. `StringBuilder.Append`, `ImmutableArray<T>.Builder` via
`ToImmutable`) chain. Do not assume fluency.

FIX: use a collection initializer, or the type's actual fluent/staged API.

```csharp
var list = new List<string> { "a", "b" };
var arr = ImmutableArray.CreateBuilder<string>();
arr.Add("a"); arr.Add("b");
ImmutableArray<string> result = arr.ToImmutable();
```

## Sources

- https://dotnettutorials.net/lesson/builder-design-pattern/
- https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/required
- https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/init
- https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1.add
- https://learn.microsoft.com/dotnet/api/system.collections.immutable.immutablearray-1.builder

Verified 2026-06-20.
