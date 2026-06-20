# Proxy: Anti-patterns and Fixes

Each entry: the symptom, the WRONG code, why it fails specifically in C#/.NET, and the
FIX with corrected code.

## 1. Calling it a "proxy" while actually adding behavior (it is a Decorator)

Symptom: a wrapper named `...Proxy` enriches or transforms the result instead of just
controlling access; reviewers argue about whether it is a proxy.

WRONG:

```csharp
public interface IReport { string Render(); }

public sealed class HtmlReportProxy(IReport inner) : IReport
{
    // This does not CONTROL access — it ADDS new behavior to the output.
    public string Render() => $"<html><body>{inner.Render()}</body></html>";
}
```

Why it fails in .NET: nothing here defers, secures, caches, logs, or synchronizes
access. It augments the result, which is the Decorator intent. Mislabeling it hides the
real design and confuses maintainers about whether the wrapper is optional.

FIX — name and reason by INTENT. If you add behavior, it is a Decorator:

```csharp
public sealed class HtmlReportDecorator(IReport inner) : IReport
{
    public string Render() => $"<html><body>{inner.Render()}</body></html>";
}
```

If instead you only want to control access (e.g. defer rendering), make it a proxy that
forwards unchanged:

```csharp
public sealed class LazyReportProxy(Func<IReport> factory) : IReport
{
    private readonly Lazy<IReport> _real = new(factory);
    public string Render() => _real.Value.Render();   // controls WHEN, not WHAT
}
```

## 2. A "proxy" that changes the interface (it is an Adapter)

Symptom: the wrapper does not implement the same interface as the wrapped object;
clients written against the real type cannot use it interchangeably.

WRONG:

```csharp
public interface IModernLogger { void Log(string message); }

public sealed class LegacyWriter { public void WriteLine(string s) { } }

// Claims to be a proxy but exposes a DIFFERENT interface than LegacyWriter.
public sealed class LoggerProxy(LegacyWriter writer) : IModernLogger
{
    public void Log(string message) => writer.WriteLine(message);
}
```

Why it fails in .NET: a proxy must share the Subject interface so the client cannot tell
proxy from real. Here the wrapper translates `IModernLogger` to `LegacyWriter` — it
makes two incompatible types interoperate, which is the Adapter pattern.

FIX — recognise it as an Adapter and name it so; a true proxy keeps the interface:

```csharp
// Adapter: bridges an incompatible interface (correct name for this code).
public sealed class LegacyLoggerAdapter(LegacyWriter writer) : IModernLogger
{
    public void Log(string message) => writer.WriteLine(message);
}
```

## 3. Hand-rolled virtual proxy with a racing null-check

Symptom: under concurrent first access, the RealSubject is constructed more than once;
expensive setup runs twice, or two "single" resources exist.

WRONG:

```csharp
public sealed class ConnectionProxy(string conn) : IDb
{
    private RealDb? _real;
    public void Query(string sql)
    {
        _real ??= new RealDb(conn);   // RACE: two threads can both see null
        _real.Query(sql);
    }
}
```

Why it fails in .NET: `_real ??= new RealDb(conn)` is read-test-then-write with no
synchronization. Two threads on the first call can both observe `_real` as null and both
run the (expensive) constructor. The `??=` operator is not atomic.

FIX — use `Lazy<T>`, whose default mode runs the factory at most once even under
concurrency:

```csharp
public sealed class ConnectionProxy(string conn) : IDb
{
    private readonly Lazy<RealDb> _real = new(() => new RealDb(conn));
    public void Query(string sql) => _real.Value.Query(sql);
}
```

## 4. One bespoke proxy per type for a cross-cutting concern

Symptom: dozens of near-identical `LoggingXProxy`, `LoggingYProxy` classes; adding a new
service means writing yet another forwarder; logging format drifts between them.

WRONG:

```csharp
public sealed class LoggingOrderProxy(IOrderService inner) : IOrderService
{
    public void Place(Order o) { Console.WriteLine("Place"); inner.Place(o); }
    public void Cancel(int id) { Console.WriteLine("Cancel"); inner.Cancel(id); }
    // ...repeat for every method, then repeat the whole class for every service...
}
```

Why it fails in .NET: hand-forwarding every method of every interface is boilerplate that
rots. A new method silently misses logging; the duplication multiplies maintenance.

FIX — intercept all calls once with `DispatchProxy` (or Castle DynamicProxy), or use a
framework pipeline (`DelegatingHandler`, ASP.NET Core middleware) for app-wide concerns:

```csharp
using System.Reflection;

public sealed class LoggingProxy<T> : DispatchProxy where T : class
{
    private T _target = default!;
    public static T Wrap(T target)
    {
        object p = Create<T, LoggingProxy<T>>()!;
        ((LoggingProxy<T>)p)._target = target;
        return (T)p;
    }
    protected override object? Invoke(MethodInfo? m, object?[]? a)
    {
        Console.WriteLine(m?.Name);
        return m?.Invoke(_target, a);
    }
}
// IOrderService logged = LoggingProxy<IOrderService>.Wrap(real);  // works for ANY interface
```

## 5. Unbounded or wrongly scoped cache proxy

Symptom: memory grows without limit under varied input; or one user sees another user's
cached, per-user data.

WRONG:

```csharp
public sealed class CacheProxy(IUserService inner) : IUserService
{
    private static readonly Dictionary<int, UserProfile> _cache = new();   // static + unbounded
    public UserProfile Get(int userId)
    {
        if (_cache.TryGetValue(userId, out var hit)) return hit;
        return _cache[userId] = inner.Get(userId);   // never evicted; shared across requests
    }
}
```

Why it fails in .NET: a `static Dictionary` keeps every entry forever (a memory leak) and
is shared by all requests, so a stale or per-tenant profile can be served to the wrong
caller. Plain `Dictionary` is also not thread-safe under concurrent web requests.

FIX — use `IMemoryCache` with a size/expiration policy and cache only non-sensitive,
correctly keyed data:

```csharp
using Microsoft.Extensions.Caching.Memory;

public sealed class CacheProxy(IUserService inner, IMemoryCache cache) : IUserService
{
    public UserProfile Get(int userId) =>
        cache.GetOrCreate($"user:{userId}", entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            entry.Size = 1;
            return inner.Get(userId);
        })!;
}
```

## 6. Synchronization proxy that holds a lock across slow or remote calls

Symptom: throughput collapses under load; threads pile up waiting on one lock while a
single request makes a slow network/database call inside it.

WRONG:

```csharp
public sealed class SyncProxy(IInventory inner) : IInventory
{
    private readonly object _gate = new();
    public int CheckStock(string sku)
    {
        lock (_gate)
        {
            return inner.CheckStock(sku);   // a SLOW remote call, serialized for everyone
        }
    }
}
```

Why it fails in .NET: the lock is held for the entire duration of a remote call, so every
caller is serialized behind the slowest one. A synchronization proxy should protect a
short critical section, not gate I/O. It also blocks threads instead of using async.

FIX — only synchronize what genuinely needs it, prefer per-key locks or
`SemaphoreSlim` with `await`, and keep the protected region tiny:

```csharp
using System.Collections.Concurrent;

public sealed class SyncProxy(IInventory inner) : IInventory
{
    private readonly ConcurrentDictionary<string, SemaphoreSlim> _locks = new();
    public async Task<int> CheckStockAsync(string sku)
    {
        var gate = _locks.GetOrAdd(sku, _ => new SemaphoreSlim(1, 1));
        await gate.WaitAsync();
        try { return await inner.CheckStockAsync(sku); }   // async, per-key, not global
        finally { gate.Release(); }
    }
}
```

## 7. Using a Proxy where DI lifetime management already solves the problem

Symptom: a hand-written proxy exists only to make "one shared instance" or to construct a
dependency, duplicating what the DI container does for free.

WRONG:

```csharp
public sealed class SharedServiceProxy : IService
{
    private static readonly IService _instance = new RealService();   // reinventing Singleton
    public void Do() => _instance.Do();
}
```

Why it fails in .NET: "one shared instance" is a lifetime concern the container owns. The
static proxy hard-wires a global, blocks substitution in tests, and adds an indirection
that buys nothing the container does not already provide.

FIX — register the real type with the appropriate lifetime and inject the interface; add
a proxy only when you genuinely need to control access (cache/log/secure/defer):

```csharp
using Microsoft.Extensions.DependencyInjection;

services.AddSingleton<IService, RealService>();   // container owns the single instance
// Add a proxy ONLY for a real access-control concern:
// services.AddSingleton<IService>(sp =>
//     new CachingServiceProxy(sp.GetRequiredService<RealService>()));
```

## Sources

- DotNetTutorials, "Proxy Design Pattern in C#":
  https://dotnettutorials.net/lesson/proxy-design-pattern/
- Microsoft Learn, `Lazy<T>`: https://learn.microsoft.com/dotnet/api/system.lazy-1
- Microsoft Learn, `System.Reflection.DispatchProxy`:
  https://learn.microsoft.com/dotnet/api/system.reflection.dispatchproxy
- Microsoft Learn, `IMemoryCache` (caching in .NET):
  https://learn.microsoft.com/dotnet/core/extensions/caching
- Microsoft Learn, `SemaphoreSlim`:
  https://learn.microsoft.com/dotnet/api/system.threading.semaphoreslim
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
