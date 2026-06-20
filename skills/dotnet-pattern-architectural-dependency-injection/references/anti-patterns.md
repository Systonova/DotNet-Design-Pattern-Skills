# Dependency Injection / IoC: Anti-patterns

Each entry: the symptom, the WRONG code, why it fails specifically in C#/.NET, and the
FIX with corrected code.

## 1. Service Locator instead of injection

Symptom: a class is handed `IServiceProvider` and pulls its dependencies out of it inside
method bodies, instead of declaring them as constructor parameters.

WRONG:

```csharp
public sealed class OrderService(IServiceProvider provider)
{
    public void Place(string order)
    {
        // Hidden dependency: nothing in the signature says we need IMessageSink.
        var sink = provider.GetRequiredService<IMessageSink>();
        sink.Send($"Order placed: {order}");
    }
}
```

Why it fails in .NET: the dependency is invisible to callers and to the compiler. A unit
test cannot see that `IMessageSink` is required; you only discover it at runtime when
`GetRequiredService` throws. `ValidateOnBuild` cannot verify the graph because the
dependency is resolved dynamically. This is the Service Locator anti-pattern — it
re-couples you to the container everywhere.

FIX: declare the real dependency in the constructor.

```csharp
public sealed class OrderService(IMessageSink sink)
{
    public void Place(string order) => sink.Send($"Order placed: {order}");
}
```

Reserve `IServiceProvider` for the composition root and for genuine multi-implementation
factories — never for ordinary domain classes.

## 2. Captive dependency: Scoped/Transient captured by a Singleton

Symptom: a `DbContext` (Scoped) or other per-operation service is injected into a
Singleton; data leaks across requests, or a `DbContext` is used after disposal.

WRONG:

```csharp
services.AddScoped<IUnitOfWork, EfUnitOfWork>();   // Scoped: one per request
services.AddSingleton<ReportCache>();              // Singleton ctor takes IUnitOfWork

public sealed class ReportCache(IUnitOfWork uow)   // captures ONE uow forever
{
    public IUnitOfWork Uow { get; } = uow;
}
```

Why it fails in .NET: the Singleton is created once and lives for the app's lifetime, so
the `IUnitOfWork` it captured is also pinned for the app's lifetime — it is never
refreshed per request. A captured EF Core `DbContext` is not thread-safe and will be used
after its scope is disposed, throwing `ObjectDisposedException` or corrupting tracked
state. The ASP.NET Core host's `ValidateScopes` throws `InvalidOperationException` at
resolution to stop exactly this.

FIX: inject a scope factory (or a typed factory delegate) and create a fresh dependency
per operation.

```csharp
public sealed class ReportCache(IServiceScopeFactory scopeFactory)
{
    public void Refresh()
    {
        using IServiceScope scope = scopeFactory.CreateScope();
        var uow = scope.ServiceProvider.GetRequiredService<IUnitOfWork>();
        // use uow within this scope only
    }
}
```

Alternatively make the consumer Scoped too, or inject `Func<IUnitOfWork>`. Enable
`ValidateScopes`/`ValidateOnBuild` so the bug fails at startup, not in production.

## 3. Property/setter injection for a required dependency

Symptom: a mandatory collaborator is a settable property; the object compiles and
constructs, then throws a `NullReferenceException` the first time the property is used.

WRONG:

```csharp
public sealed class PaymentService
{
    public IMessageSink Sink { get; set; } = null!;   // "required" but not enforced

    public void Charge(decimal amount) => Sink.Send($"Charged {amount:C}");  // NRE if unset
}

var svc = new PaymentService();   // looks valid, isn't
svc.Charge(10m);                  // System.NullReferenceException
```

Why it fails in .NET: nothing forces the caller to set `Sink`. The `null!` silences the
nullable warning but does not provide a value, so the object is constructed in an invalid
state and the failure is deferred to a confusing call site far from the bug.

FIX: make required dependencies constructor parameters so the type cannot be built without
them.

```csharp
public sealed class PaymentService(IMessageSink sink)
{
    public void Charge(decimal amount) => sink.Send($"Charged {amount:C}");
}
```

Use property injection ONLY for optional dependencies that have a real no-op default
(e.g. `IAuditLog Audit { get; set; } = new NullAuditLog();`).

## 4. Newing up side-effecting dependencies inside domain classes

Symptom: a class constructs its own `HttpClient`, `DbContext`, or clock with `new`, so it
cannot be tested without real I/O and cannot be reconfigured.

WRONG:

```csharp
public sealed class WeatherService
{
    private readonly HttpClient _http = new();        // hard, untestable, leaks sockets

    public async Task<string> GetAsync() =>
        await _http.GetStringAsync("https://api.example/weather");
}
```

Why it fails in .NET: `new HttpClient()` per service causes socket exhaustion under load
(sockets sit in `TIME_WAIT`); a real DB or network call makes the class impossible to unit
test deterministically; and the dependency is invisible and unswappable.

FIX: inject the dependency. For `HttpClient`, use `IHttpClientFactory` typed clients so the
handler pool is reused.

```csharp
// Registration:
services.AddHttpClient<IWeatherService, WeatherService>(c =>
    c.BaseAddress = new Uri("https://api.example/"));

public interface IWeatherService { Task<string> GetAsync(); }

public sealed class WeatherService(HttpClient http) : IWeatherService   // injected, pooled
{
    public async Task<string> GetAsync() => await http.GetStringAsync("weather");
}
```

## 5. Confusing DIP, DI, and "we use an IoC container"

Symptom: a team claims "we follow IoC/DI" but every class still `new`s its collaborators;
or interfaces exist but the high-level module references the concrete type directly.

WRONG (interface present, but DIP still violated):

```csharp
public interface IMessageSink { void Send(string m); }
public sealed class SmtpSink : IMessageSink { public void Send(string m) => /*...*/; }

public sealed class OrderService
{
    private readonly SmtpSink _sink = new();   // depends on the CONCRETE, not IMessageSink
}
```

Why it fails: having an interface is not DIP. DIP requires the high-level module to depend
on the *abstraction*. Here `OrderService` still depends on `SmtpSink`, so it cannot be
swapped or mocked — the interface is dead weight. A container would not help because the
class never asks for the abstraction.

FIX: depend on the abstraction and let it be supplied (Pure DI or container).

```csharp
public sealed class OrderService(IMessageSink sink)   // depends on the abstraction
{
    public void Place(string order) => sink.Send($"Order placed: {order}");
}
```

Remember the layering: DIP is the rule (depend on abstractions), DI is the technique (pass
them in), the container is the optional tool (automates it). Using a container without
constructor-injecting abstractions buys you nothing.

## 6. Over-abstraction: an interface per class with one implementation

Symptom: every concrete type gets a mirror interface (`IFooService`/`FooService`) with a
single implementation and no test or swap ever uses the seam.

WRONG:

```csharp
public interface IStringReverser { string Reverse(string s); }      // only ever one impl
public sealed class StringReverser : IStringReverser
{
    public string Reverse(string s) => new string(s.Reverse().ToArray());
}
services.AddTransient<IStringReverser, StringReverser>();
```

Why it fails in .NET: pure, dependency-free, deterministic logic has nothing to fake or
swap. The interface and registration add indirection and ceremony with no payoff, and you
lose the ability to inline/devirtualize. DI is for *side-effecting or swappable*
collaborators, not for every function.

FIX: use the concrete type (or a `static` method) directly; introduce the abstraction only
when you actually need a seam (I/O, swapping, or a real test double).

```csharp
public static class StringOps
{
    public static string Reverse(string s) => new string(s.Reverse().ToArray());
}
```

## 7. Reaching for a container when Pure DI would do

Symptom: a small console tool or library takes a hard dependency on
`Microsoft.Extensions.DependencyInjection` to wire two or three objects.

WRONG (container ceremony for a trivial graph):

```csharp
var services = new ServiceCollection();
services.AddSingleton<IMessageSink, ConsoleSink>();
services.AddSingleton<OrderService>();
using var provider = services.BuildServiceProvider();
provider.GetRequiredService<OrderService>().Place("SKU-1");
```

Why it is wrong here: the container adds a NuGet dependency, runtime reflection, and a
layer of indirection to wire what is one line of `new`. Libraries especially should not
force a container choice on their consumers.

FIX: Pure DI — hand-wire in the composition root.

```csharp
var orders = new OrderService(new ConsoleSink());
orders.Place("SKU-1");
```

Adopt a container once lifetimes, plug-in discovery, or a large graph make manual wiring
genuinely tedious — not before.

## Sources

- DotNetTutorials, "Inversion of Control (IoC) in C#":
  https://dotnettutorials.net/lesson/inversion-of-control-design-pattern-csharp/
- DotNetTutorials, "Dependency Injection Design Pattern in C#":
  https://dotnettutorials.net/lesson/dependency-injection-design-pattern-csharp/
- DotNetTutorials, "Dependency Inversion Principle in C#":
  https://dotnettutorials.net/lesson/dependency-inversion-principle/
- Microsoft Learn, "Dependency injection guidelines":
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines
- Microsoft Learn, "Dependency injection in .NET":
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, `IHttpClientFactory`:
  https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory
- Microsoft Learn, `HttpClient` guidelines:
  https://learn.microsoft.com/dotnet/fundamentals/networking/http/httpclient-guidelines

Verified 2026-06-20.
