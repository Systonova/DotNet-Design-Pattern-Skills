# Factory Method: Anti-patterns

Each entry: symptom, WRONG code, why it fails in C#/.NET, the FIX.

## 1. Hard-coded `new` at a call site that must vary

Symptom: the call site names a concrete type, so it cannot be swapped, mocked, or
chosen by configuration; the choice logic is copy-pasted.

WRONG:

```csharp
public sealed class CheckoutService
{
    public string Confirm(string customer)
    {
        // Concrete type welded into business logic.
        var notification = new EmailNotification();
        return notification.Send(customer, "Order confirmed");
    }
}
```

Why it fails: `CheckoutService` now depends on `EmailNotification`. You cannot unit
test it without sending email, cannot switch to SMS without editing this method, and
every other call site repeats the decision.

FIX: depend on the abstraction; inject a factory or the product.

```csharp
public sealed class CheckoutService(Func<INotification> notificationFactory)
{
    public string Confirm(string customer)
    {
        INotification notification = notificationFactory();
        return notification.Send(customer, "Order confirmed");
    }
}
```

## 2. Calling a Simple/Static Factory "Factory Method"

Symptom: a `static` method with a `switch` is described as the GoF Factory Method,
causing confusion about extensibility expectations.

WRONG (mislabelled):

```csharp
// Documented as "Factory Method pattern" — it is not.
public static class ShapeFactory
{
    public static IShape Create(string name) => name switch
    {
        "circle" => new Circle(),
        "square" => new Square(),
        _ => throw new ArgumentException("unknown", nameof(name))
    };
}
```

Why it fails: there is no polymorphic deferral to a subclass, so it is a
Simple/Static Factory idiom, not the GoF pattern. It is closed for extension (adding
a shape edits the switch). Mislabelling it sets the wrong mental model for reviewers.

FIX: name it correctly, and if you need open extension, use the GoF Factory Method
(abstract Creator) or keyed DI services so new products are registrations, not edits.

```csharp
public abstract class ShapeCreator
{
    protected abstract IShape CreateShape();   // genuine Factory Method
    public double Area() => CreateShape().Area();
}
public sealed class CircleCreator : ShapeCreator
{
    protected override IShape CreateShape() => new Circle();
}
```

## 3. Using Factory Method where you need a family (should be Abstract Factory)

Symptom: a single Factory Method is duplicated for each related product, and nothing
guarantees the products match (e.g. a Windows button paired with a macOS checkbox).

WRONG:

```csharp
public abstract class UiCreator
{
    public abstract IButton CreateButton();
    // Separate, uncoordinated creators for each control -> mismatched families.
}
```

Why it fails: Factory Method varies one product. When several products must come from
the same family and stay consistent, scattering independent factory methods lets
callers mix incompatible products at compile time with no guardrail.

FIX: use Abstract Factory — one factory interface creates the whole consistent family.

```csharp
public interface IUiFactory
{
    IButton   CreateButton();
    ICheckbox CreateCheckbox();   // all products come from one matched family
}
// See dotnet-pattern-creational-abstract-factory.
```

## 4. Subclassing a Creator just to return one object

Symptom: a Creator subclass exists solely to `return new X()`, adding a type with no
workflow to inherit.

WRONG:

```csharp
public abstract class WidgetCreator
{
    public abstract IWidget Create();
}
public sealed class ButtonCreator  : WidgetCreator { public override IWidget Create() => new Button(); }
public sealed class SliderCreator  : WidgetCreator { public override IWidget Create() => new Slider(); }
// Two classes whose only job is to call a constructor.
```

Why it fails: the inheritance buys nothing — there is no shared `Operation()` calling
the factory method. It is class bloat. C# delegates express "make one of these" in a
line.

FIX: pass a `Func<IWidget>`.

```csharp
public sealed class WidgetHost(Func<IWidget> create)
{
    public IWidget Build() => create();
}
var host = new WidgetHost(() => new Button());
```

## 5. `new HttpClient()` per call instead of `IHttpClientFactory`

Symptom: code constructs `HttpClient` on demand inside a factory or method.

WRONG:

```csharp
public sealed class ApiClient
{
    public async Task<string> GetAsync(string url)
    {
        using var http = new HttpClient();   // new socket pool each call
        return await http.GetStringAsync(url);
    }
}
```

Why it fails: each `new HttpClient()` opens its own connection pool. Disposing it
leaves sockets in `TIME_WAIT`; under load this causes socket exhaustion. `HttpClient`
is meant to be long-lived and shared, with DNS/rotation handled by the factory.

FIX: inject `IHttpClientFactory` and create named/typed clients.

```csharp
public sealed class ApiClient(IHttpClientFactory factory)
{
    public async Task<string> GetAsync(string url)
    {
        HttpClient http = factory.CreateClient("api");   // pooled, rotated handler
        return await http.GetStringAsync(url);
    }
}
```

## 6. Static factory that hides hard dependencies (untestable)

Symptom: a static factory `new`s concrete services internally, so consumers cannot
substitute fakes.

WRONG:

```csharp
public static class RepositoryFactory
{
    public static IOrderRepository Create() =>
        new SqlOrderRepository(new SqlConnection("Server=prod;..."));   // baked-in deps
}
```

Why it fails: the static call is a hidden global dependency. Tests cannot inject an
in-memory repository or a mock connection; the production connection string is welded
in. It also bypasses the container's lifetime and disposal management.

FIX: register the implementation and resolve through `IServiceProvider`.

```csharp
services.AddScoped<IOrderRepository, SqlOrderRepository>();
// Consumers receive IOrderRepository via constructor injection; tests register a fake.
```

## 7. Ever-growing `switch` in a Simple Factory

Symptom: every new product appends another `case`, so the factory violates
Open/Closed and becomes a merge-conflict hotspot.

WRONG:

```csharp
public static IExporter Create(string format) => format switch
{
    "csv"  => new CsvExporter(),
    "json" => new JsonExporter(),
    "xml"  => new XmlExporter(),
    // ... grows forever, edited by every team
    _ => throw new ArgumentException("unknown", nameof(format))
};
```

Why it fails: the factory is closed for extension. Adding a format means editing
shared code that everyone touches, with no compile-time guarantee all formats are
registered.

FIX: register implementations under keys; adding a product is an isolated
registration, and resolution is data-driven.

```csharp
services.AddKeyedTransient<IExporter, CsvExporter>("csv");
services.AddKeyedTransient<IExporter, JsonExporter>("json");
services.AddKeyedTransient<IExporter, XmlExporter>("xml");
// IExporter exporter = provider.GetRequiredKeyedService<IExporter>(format);
```

## Sources

- https://dotnettutorials.net/lesson/factory-design-pattern-csharp/
- https://dotnettutorials.net/lesson/factory-method-design-pattern-csharp/
- https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory
- https://learn.microsoft.com/dotnet/fundamentals/networking/http/httpclient-guidelines
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-keyed-services

Verified 2026-06-20.
