---
name: dotnet-pattern-structural-proxy
description: >
  Use when you need a stand-in object that controls access to a real object while
  keeping the SAME interface, e.g. "I want to defer creating an expensive object until
  it is actually used", "I need to add caching/logging/authorization/thread-safety
  around an existing service without changing it", or "I need a local object that
  talks to something in another process". Prevents confusing Proxy (control access,
  same interface) with Decorator (add behavior, same interface) and Adapter (change
  the interface). Covers virtual, remote, protection/firewall, cache, logging,
  synchronization, and smart-reference proxies, the Subject/RealSubject/Proxy/Client
  participants, and idiomatic .NET realizations with Lazy<T>, DispatchProxy, Castle
  DynamicProxy, EF Core lazy-loading proxies, and DI-registered wrappers.
  Targets C# 13 / .NET 10.
  Keywords: proxy pattern, surrogate, placeholder, stand-in, wrapper same interface,
  virtual proxy, lazy load expensive object, remote proxy, client stub, protection
  proxy, firewall proxy, authorization wrapper, cache proxy, caching wrapper, logging
  proxy, interception, synchronization proxy thread-safe wrapper, smart reference,
  smart proxy ref counting, DispatchProxy, Castle DynamicProxy, EF Core lazy loading
  proxies, Lazy<T>, proxy vs decorator vs adapter, how do I add caching without
  changing a class, how do I defer creating an expensive object.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Proxy Design Pattern

Provide a surrogate or placeholder for another object to control access to it.

## Quick Reference

| Role (GoF) | C# construct |
| --- | --- |
| Subject | An `interface` (or abstract base) shared by the real object and the proxy |
| RealSubject | The class that does the real work, often expensive or remote |
| Proxy | A class implementing the Subject, holding a reference to the RealSubject and controlling access to it |
| Client | Code that depends on the Subject interface and cannot tell proxy from real |

| Use when | Avoid when |
| --- | --- |
| Creating the real object is expensive and may be skipped (virtual) | The wrapper changes the interface — that is Adapter |
| The real object lives in another process/machine (remote) | The wrapper adds new responsibilities to the result — that is Decorator |
| Access must be authorized before reaching the object (protection) | You only need DI lifetime management — let the container do it |
| Results should be cached, calls logged, or access synchronized | A single concern fits naturally inside the real object itself |
| You need bookkeeping (ref-counting, lazy-load on access) around an object | A cross-cutting concern is better handled by a pipeline/middleware |

## Decision Tree

```
Should I use Proxy here?
├─ Does the wrapper keep the SAME interface as the wrapped object?
│  ├─ NO  → It changes the interface → Adapter, not Proxy.
│  └─ YES → continue.
├─ What is the wrapper's INTENT?
│  ├─ Control/limit/defer access to the real object → Proxy.
│  │   ├─ Defer expensive creation until used            → Virtual proxy.
│  │   ├─ Talk to an object in another process/machine   → Remote proxy.
│  │   ├─ Check permissions before forwarding            → Protection/firewall proxy.
│  │   ├─ Return cached results of expensive calls       → Cache proxy.
│  │   ├─ Record each invocation                         → Logging proxy.
│  │   ├─ Serialize concurrent access                    → Synchronization proxy.
│  │   └─ Extra bookkeeping (ref-count, load-on-access)  → Smart reference proxy.
│  └─ ADD new behavior/responsibilities to the result   → Decorator, not Proxy.
└─ Is the cross-cutting concern app-wide (auth, logging on every call)?
   └─ Prefer a pipeline (ASP.NET Core middleware, DelegatingHandler, DI interceptor)
      over hand-writing one proxy per type.
```

```
Proxy vs Decorator vs Adapter (same shape, different intent):
├─ Same interface, controls access (defer/secure/cache/log/sync)  → Proxy.
├─ Same interface, adds responsibilities you can stack            → Decorator.
└─ Different interface, makes incompatible types work together    → Adapter.
```

## Structure

- Subject (role) → `interface IImage { void Display(); }` shared by both sides.
- RealSubject (role) → `sealed class HighResImage : IImage` — does the real, costly work.
- Proxy (role) → `sealed class ImageProxy : IImage` — holds (or lazily creates) the
  RealSubject and forwards calls, adding access control.
- Client (role) → depends on `IImage`; calls `proxy.Display()` unaware it is a proxy.

The proxy implements the SAME interface as the RealSubject (unlike Adapter, which
changes the interface) and its purpose is to CONTROL access (unlike Decorator, which
adds behavior). A client written against the Subject is interchangeable between them.

## Patterns

### 1. Classic GoF Proxy (virtual proxy, hand-rolled)

The textbook form: a shared Subject interface, an expensive RealSubject, and a Proxy
that defers creating the RealSubject until the first real call.

```csharp
public interface IImage { void Display(); }

public sealed class HighResImage : IImage           // RealSubject (expensive)
{
    private readonly string _file;
    public HighResImage(string file)
    {
        _file = file;
        Console.WriteLine($"Loading {_file} from disk...");   // costly work
    }
    public void Display() => Console.WriteLine($"Displaying {_file}");
}

public sealed class ImageProxy(string file) : IImage          // Proxy
{
    private HighResImage? _real;
    public void Display()
    {
        _real ??= new HighResImage(file);   // create on first use only
        _real.Display();
    }
}

// Client depends on IImage and cannot tell the difference:
IImage image = new ImageProxy("photo.raw");   // nothing loaded yet
image.Display();                              // loads, then displays
image.Display();                              // reuses the loaded image
```

### 2. Idiomatic virtual proxy with `Lazy<T>`

In .NET, prefer `Lazy<T>` for deferred, thread-safe, one-time creation rather than a
hand-written null-check. The `Lazy<T>` IS the virtual-proxy machinery.

```csharp
public sealed class LazyImageProxy(string file) : IImage
{
    private readonly Lazy<HighResImage> _real = new(() => new HighResImage(file));
    public void Display() => _real.Value.Display();   // constructs on first .Value
}
```

ALWAYS prefer `Lazy<T>` over a manual `_real ??= new(...)` when the proxy may be touched
concurrently: `Lazy<T>`'s default mode guarantees the factory runs at most once.

### 3. Protection / firewall proxy (access control)

The proxy checks authorization before forwarding. The RealSubject stays free of
security concerns.

```csharp
public interface IDocument { string Read(); void Write(string text); }

public sealed class Document(string content) : IDocument
{
    private string _content = content;
    public string Read() => _content;
    public void Write(string text) => _content = text;
}

public sealed class ProtectedDocument(IDocument inner, string role) : IDocument
{
    public string Read() => inner.Read();             // everyone may read
    public void Write(string text)
    {
        if (role != "Editor")
            throw new UnauthorizedAccessException("Write requires the Editor role.");
        inner.Write(text);
    }
}
```

### 4. Cache proxy (memoize expensive calls)

The proxy returns a cached result instead of re-invoking the RealSubject.

```csharp
public interface IPriceService { decimal GetPrice(string symbol); }

public sealed class CachingPriceProxy(IPriceService inner) : IPriceService
{
    private readonly Dictionary<string, decimal> _cache = new(StringComparer.OrdinalIgnoreCase);
    public decimal GetPrice(string symbol)
    {
        if (_cache.TryGetValue(symbol, out var cached)) return cached;
        var price = inner.GetPrice(symbol);     // expensive call only on a miss
        _cache[symbol] = price;
        return price;
    }
}
```

### 5. Logging proxy (record invocations)

The proxy logs each call and forwards it unchanged.

```csharp
public sealed class LoggingPriceProxy(IPriceService inner) : IPriceService
{
    public decimal GetPrice(string symbol)
    {
        Console.WriteLine($"[log] GetPrice({symbol})");
        var result = inner.GetPrice(symbol);
        Console.WriteLine($"[log] -> {result}");
        return result;
    }
}
```

### 6. Synchronization proxy (thread-safe access)

The proxy serializes concurrent access so a non-thread-safe RealSubject is safe to share.

```csharp
public interface ICounter { int Increment(); }

public sealed class UnsafeCounter : ICounter
{
    private int _n;
    public int Increment() => ++_n;          // NOT atomic on its own
}

public sealed class SynchronizedCounter(ICounter inner) : ICounter
{
    private readonly Lock _gate = new();      // .NET 9+ System.Threading.Lock
    public int Increment()
    {
        lock (_gate) { return inner.Increment(); }
    }
}
```

### 7. Smart reference / smart proxy (extra bookkeeping)

The proxy does extra work on access: here, reference counting and load-on-first-access.
A smart reference can also release the real object when the count reaches zero.

```csharp
public interface IResource { void Use(); }

public sealed class FileHandle(string path) : IResource
{
    public void Use() => Console.WriteLine($"Using {path}");
}

public sealed class SmartResourceProxy(string path) : IResource
{
    private FileHandle? _real;
    public int RefCount { get; private set; }
    public void Use()
    {
        _real ??= new FileHandle(path);   // load on first access
        RefCount++;                       // bookkeeping on every access
        _real.Use();
    }
}
```

### 8. Remote proxy (local stand-in for a remote object)

A local object implementing the Subject forwards calls across a process/machine
boundary. In modern .NET this is normally a generated client stub (gRPC, WCF) rather
than hand-written; the shape below shows the role.

```csharp
public interface IGreeter { string Greet(string name); }

// Local stand-in: same interface, but the work happens elsewhere.
public sealed class GreeterRemoteProxy(Func<string, string> transport) : IGreeter
{
    public string Greet(string name) => transport(name);   // marshals to the remote endpoint
}

// In real apps the proxy is generated: a gRPC client, a WCF ClientBase<T>,
// or a DispatchProxy that turns calls into HTTP/RPC requests (see Pattern 9).
```

### 9. Idiomatic dynamic proxy with `DispatchProxy`

For interception across MANY methods without hand-writing a forwarder per member, use
`System.Reflection.DispatchProxy`. It generates a proxy at runtime whose every interface
call routes through one `Invoke` method — ideal for logging, remoting, or timing.

```csharp
using System.Reflection;

public sealed class LoggingDispatchProxy<T> : DispatchProxy where T : class
{
    private T _target = default!;

    public static T Create(T target)
    {
        var proxy = Create<T, LoggingDispatchProxy<T>>();   // generates the proxy type
        ((LoggingDispatchProxy<T>)(object)proxy!)._target = target;
        return (T)(object)proxy!;
    }

    protected override object? Invoke(MethodInfo? method, object?[]? args)
    {
        Console.WriteLine($"[dispatch] {method?.Name}");
        return method?.Invoke(_target, args);   // forward to the real object
    }
}

// Usage: IPriceService logged = LoggingDispatchProxy<IPriceService>.Create(real);
```

For richer interception (virtual-method proxies on classes, mixins) use a library such
as Castle DynamicProxy (`Castle.Core`). EF Core's lazy-loading proxies are built on it.

### 10. DI-registered proxy (the idiomatic wiring)

In a DI app, register the RealSubject and wrap it with a proxy via a factory so consumers
inject the Subject interface and never see the proxy. Proxies stack like an onion.

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<RealPriceService>();
services.AddSingleton<IPriceService>(sp =>
{
    IPriceService real = sp.GetRequiredService<RealPriceService>();
    return new LoggingPriceProxy(new CachingPriceProxy(real));   // proxy chain
});
```

## .NET in the wild

- `Lazy<T>` — the BCL virtual proxy: defers expensive creation to first `.Value` access,
  thread-safely. Pattern 2 builds directly on it.
- EF Core lazy-loading proxies — `UseLazyLoadingProxies()` generates runtime subclasses
  (via `Castle.Core`) whose navigation properties load related data on first access; a
  textbook virtual/smart proxy. Requires the entities' navigations to be `virtual`.
- gRPC and WCF client stubs — generated local objects (`ClientBase<T>`, gRPC clients)
  that implement the service contract and marshal calls to a remote endpoint: remote
  proxies you never hand-write.
- `System.Reflection.DispatchProxy` — the BCL primitive for runtime dynamic proxies;
  the basis for lightweight remoting and interception (Pattern 9).
- `System.Runtime.Remoting.Proxies.RealProxy` (legacy .NET Framework) — the original
  transparent-proxy mechanism; superseded by `DispatchProxy` and gRPC/WCF in .NET 10.
- `HttpClient` `DelegatingHandler` pipeline — handlers wrap the inner handler to add
  logging, auth headers, retries: proxy-style access control over each HTTP call.
- `Castle.DynamicProxy` (`Castle.Core`) — the standard library for class/interface
  dynamic proxies used by EF Core, Moq, and AOP interception frameworks.

## Anti-patterns (summary)

- NEVER add NEW responsibilities to the result in a proxy — that intent is Decorator;
  a proxy only controls access while preserving behavior.
- NEVER change the interface in a proxy — that is Adapter; the proxy MUST match the
  Subject so the client is unaware.
- NEVER hand-roll `_real ??= new(...)` for a concurrently used virtual proxy — the
  null-check races; use `Lazy<T>`.
- NEVER scatter the same cross-cutting concern (auth, logging) into a per-type proxy
  when a pipeline/middleware or one `DispatchProxy` covers all calls.
- NEVER let a cache proxy grow unbounded or cache mutable/per-user data globally — it
  leaks memory and crosses tenants; bound it and key it correctly.
- NEVER let a synchronization proxy hold a lock while calling out to slow/remote code —
  it serializes the whole system on one lock.
- NEVER use a Proxy where the DI container's lifetime management already solves the
  problem (e.g. "one shared instance" is `AddSingleton`, not a proxy).

See `references/anti-patterns.md` for symptoms, wrong code, the .NET reason, and fixes.

## Cross-references

- dotnet-pattern-structural-decorator — same shape (wraps, same interface) but adds
  behavior; contrast with Proxy's intent of controlling access.
- dotnet-pattern-structural-adapter — also wraps, but CHANGES the interface to make
  incompatible types interoperate.
- dotnet-pattern-structural-facade — a simplified entry point over a subsystem; unlike
  Proxy it deliberately presents a different, smaller interface.
- dotnet-pattern-core-overview — where Proxy sits among the structural patterns.

## Sources

- DotNetTutorials, "Proxy Design Pattern in C#":
  https://dotnettutorials.net/lesson/proxy-design-pattern/
- Microsoft Learn, `Lazy<T>`: https://learn.microsoft.com/dotnet/api/system.lazy-1
- Microsoft Learn, `System.Reflection.DispatchProxy`:
  https://learn.microsoft.com/dotnet/api/system.reflection.dispatchproxy
- Microsoft Learn, EF Core lazy loading (proxies):
  https://learn.microsoft.com/ef/core/querying/related-data/lazy
- Microsoft Learn, gRPC client (generated stubs):
  https://learn.microsoft.com/aspnet/core/grpc/client
- Microsoft Learn, `HttpClient` message handlers (`DelegatingHandler`):
  https://learn.microsoft.com/dotnet/api/system.net.http.delegatinghandler
- Microsoft Learn, `System.Threading.Lock`:
  https://learn.microsoft.com/dotnet/api/system.threading.lock

Verified 2026-06-20.
