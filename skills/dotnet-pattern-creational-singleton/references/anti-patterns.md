# Singleton: Anti-patterns and Fixes

Each entry: the symptom, the WRONG code, why it fails specifically in C#/.NET, and the
FIX with corrected code.

## 1. Naive lazy init that can create two instances

Symptom: rare, hard-to-reproduce bugs where "the singleton" appears to have lost state,
or two caches/pools exist at once under load.

WRONG:

```csharp
public sealed class Cache
{
    private static Cache? _instance;
    private Cache() { }
    public static Cache Instance => _instance ??= new Cache();   // RACE
}
```

Why it fails in .NET: `_instance ??= new Cache()` is read-test-then-write with no
synchronization. Two threads can both evaluate `_instance` as null, both run the
constructor, and the invariant "exactly one instance" is broken. The `??=` operator is
NOT atomic.

FIX — use `Lazy<T>` (default `ExecutionAndPublication` mode runs the factory once):

```csharp
public sealed class Cache
{
    private static readonly Lazy<Cache> _lazy = new(() => new Cache());
    private Cache() { }
    public static Cache Instance => _lazy.Value;
}
```

## 2. Double-checked locking without `volatile`

Symptom: on first concurrent access, a thread occasionally receives a non-null but
partially initialized instance (fields still at defaults).

WRONG:

```csharp
public sealed class Config
{
    private static Config? _instance;            // missing volatile
    private static readonly object _gate = new();
    public int Port { get; } = 8080;
    private Config() { }
    public static Config Instance
    {
        get
        {
            if (_instance is null)
                lock (_gate)
                    if (_instance is null)
                        _instance = new Config();
            return _instance;
        }
    }
}
```

Why it fails in .NET: without `volatile`, the runtime/CPU memory model permits the write
that publishes `_instance` to become visible before the constructor's field writes. A
second thread on the lock-free fast path can read a non-null reference to an object whose
`Port` is still 0.

FIX — mark the field `volatile`, or better, drop hand-rolled DCL for `Lazy<T>`:

```csharp
public sealed class Config
{
    private static volatile Config? _instance;   // volatile fixes the publish ordering
    private static readonly object _gate = new();
    public int Port { get; } = 8080;
    private Config() { }
    public static Config Instance
    {
        get
        {
            if (_instance is null)
                lock (_gate)
                    if (_instance is null)
                        _instance = new Config();
            return _instance;
        }
    }
}
```

## 3. Non-sealed Singleton (subclass defeats the single instance)

Symptom: a "singleton" type has more than one live instance because a derived type was
created.

WRONG:

```csharp
public class Logger                              // NOT sealed
{
    protected Logger() { }                       // protected => reachable by subclasses
    public static Logger Instance { get; } = new();
}

public sealed class AuditLogger : Logger { }     // a second, separate instance now exists
```

Why it fails in .NET: a `protected` constructor is callable from any derived class, and a
type nested inside the singleton can even reach a `private` one. Inheritance reopens the
construction path the pattern is supposed to seal, and also splits type identity.

FIX — `sealed` class, `private` constructor:

```csharp
public sealed class Logger
{
    private Logger() { }
    public static Logger Instance { get; } = new();
}
```

## 4. Singleton as a global mutable god-object

Symptom: distant components mutate shared state through a static instance; tests are
order-dependent and flaky; data bleeds between operations.

WRONG:

```csharp
public sealed class AppState
{
    public static AppState Instance { get; } = new();
    public string? CurrentUser { get; set; }     // mutable global, written from anywhere
    public List<string> Errors { get; } = new();
}

// Anywhere in the codebase:
AppState.Instance.CurrentUser = "alice";
AppState.Instance.Errors.Add("boom");            // unsynchronized, process-wide
```

Why it fails in .NET: this is shared mutable state with no ownership. It is not
thread-safe (`List<T>` is not), it hides dependencies (callers look pure but mutate a
global), and it makes tests interfere because the state survives across them.

FIX — model the data as a dependency with the correct lifetime; keep singletons
immutable or internally synchronized. For per-request data use Scoped:

```csharp
public interface IRequestContext { string? CurrentUser { get; } }

public sealed class RequestContext : IRequestContext
{
    public string? CurrentUser { get; init; }    // immutable after construction
}

// In startup:
services.AddScoped<IRequestContext>(_ => new RequestContext { CurrentUser = ResolveUser() });
```

## 5. Hand-rolling the GoF static form when DI is available

Symptom: a class with a private constructor and `static Instance` is referenced directly
throughout the code; unit tests cannot substitute it, so they hit real I/O.

WRONG:

```csharp
public sealed class EmailSender
{
    public static EmailSender Instance { get; } = new();
    private EmailSender() { }
    public void Send(string to, string body) { /* real SMTP */ }
}

public sealed class SignupService
{
    public void Register(string email)
        => EmailSender.Instance.Send(email, "Welcome");   // hard dependency on a global
}
```

Why it fails in .NET: `EmailSender.Instance` is a compile-time-bound global. A test of
`SignupService` cannot replace it with a fake, so the test sends real email or fails.
There is no seam.

FIX — define an interface, register it `AddSingleton`, inject it:

```csharp
public interface IEmailSender { void Send(string to, string body); }

public sealed class EmailSender : IEmailSender
{
    public void Send(string to, string body) { /* real SMTP */ }
}

public sealed class SignupService(IEmailSender email)
{
    public void Register(string e) => email.Send(e, "Welcome");
}

// Startup:
services.AddSingleton<IEmailSender, EmailSender>();
// Test:
// var svc = new SignupService(new FakeEmailSender());
```

## 6. Storing per-request / per-user data on a Singleton

Symptom: user A occasionally sees user B's data; values "randomly" change between
requests in a web app.

WRONG:

```csharp
public sealed class TenantHolder
{
    public static TenantHolder Instance { get; } = new();
    public string? TenantId { get; set; }        // ONE field shared by ALL requests
}
```

Why it fails in .NET: a Singleton lives for the whole process and is shared by every
concurrent request. Writing request-specific data to it lets concurrent requests
overwrite each other's values.

FIX — register the type as `Scoped` (one instance per request scope) instead of as a
Singleton, and make it `init`-only or otherwise write-once per scope:

```csharp
public interface ITenantContext { string TenantId { get; } }

public sealed class TenantContext(string tenantId) : ITenantContext
{
    public string TenantId { get; } = tenantId;
}

services.AddScoped<ITenantContext>(sp => new TenantContext(ResolveTenant(sp)));
```

## 7. Choosing a static class when you actually need an instance

Symptom: you wrote a static class, then discover you cannot mock it, cannot pass it where
an interface is expected, and cannot defer or vary its construction.

WRONG:

```csharp
public static class Metrics                      // cannot implement IMetrics, cannot be mocked
{
    public static void Increment(string name) { /* writes to a global sink */ }
}

public sealed class Worker
{
    public void Run() => Metrics.Increment("runs");   // untestable coupling
}
```

Why it fails in .NET: a static class has no instance, cannot implement an interface,
cannot be injected, and cannot be substituted in tests. As soon as you need polymorphism,
lazy init, or test seams, the static class is a dead end.

FIX — an interface plus a DI singleton gives you the "one instance" benefit AND testability:

```csharp
public interface IMetrics { void Increment(string name); }

public sealed class Metrics : IMetrics
{
    public void Increment(string name) { /* writes to a sink */ }
}

public sealed class Worker(IMetrics metrics)
{
    public void Run() => metrics.Increment("runs");
}

services.AddSingleton<IMetrics, Metrics>();
```

## Sources

- DotNetTutorials, "Singleton Design Pattern in C#":
  https://dotnettutorials.net/lesson/singleton-design-pattern/
- DotNetTutorials, "Thread Safe Singleton Design Pattern in C#":
  https://dotnettutorials.net/lesson/thread-safe-singleton-design-pattern/
- DotNetTutorials, "Singleton vs Static Class in C#":
  https://dotnettutorials.net/lesson/singleton-vs-static-class-in-csharp/
- Microsoft Learn, `Lazy<T>`: https://learn.microsoft.com/dotnet/api/system.lazy-1
- Microsoft Learn, `volatile` keyword:
  https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/volatile
- Microsoft Learn, Dependency injection service lifetimes:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#service-lifetimes
- Microsoft Learn, Dependency injection guidelines:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines

Verified 2026-06-20.
