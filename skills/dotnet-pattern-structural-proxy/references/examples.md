# Proxy: Complete Runnable Examples

Each program is self-contained: a full file with a namespace and an entry point. Build
with `dotnet run` in a console project targeting `net10.0`. Expected console output is
shown as a trailing comment. Examples needing a NuGet package note it above the code.

## Example 1: Classic GoF virtual proxy (basics)

The textbook form: shared Subject, expensive RealSubject, Proxy that defers creation.
Proves the RealSubject is built only on first real use, and reused thereafter.

```csharp
using System;

namespace ProxyVirtualClassic;

public interface IImage { void Display(); }

// RealSubject: construction is expensive.
public sealed class HighResImage : IImage
{
    private readonly string _file;
    public HighResImage(string file)
    {
        _file = file;
        Console.WriteLine($"Loading {_file} from disk...");
    }
    public void Display() => Console.WriteLine($"Displaying {_file}");
}

// Proxy: same interface, defers creating the RealSubject.
public sealed class ImageProxy(string file) : IImage
{
    private HighResImage? _real;
    public void Display()
    {
        _real ??= new HighResImage(file);   // first use only
        _real.Display();
    }
}

public static class Program
{
    public static void Main()
    {
        Console.WriteLine("Creating proxy (nothing loaded yet)");
        IImage image = new ImageProxy("photo.raw");

        Console.WriteLine("First Display:");
        image.Display();        // loads then displays

        Console.WriteLine("Second Display:");
        image.Display();        // reuses loaded image
    }
}

// Expected output:
// Creating proxy (nothing loaded yet)
// First Display:
// Loading photo.raw from disk...
// Displaying photo.raw
// Second Display:
// Displaying photo.raw
```

## Example 2: Idiomatic .NET — Lazy<T> virtual proxy plus a stacked cache + logging chain

Shows the idiomatic `Lazy<T>` virtual proxy AND how cache, logging, and synchronization
proxies stack like an onion while sharing one Subject interface.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;

namespace ProxyIdiomaticChain;

public interface IPriceService { decimal GetPrice(string symbol); }

// RealSubject: pretend each call is an expensive remote lookup.
public sealed class RealPriceService : IPriceService
{
    public int Calls { get; private set; }
    public decimal GetPrice(string symbol)
    {
        Calls++;
        return symbol switch { "AAPL" => 200m, "MSFT" => 400m, _ => 0m };
    }
}

// Virtual proxy via Lazy<T>: the RealSubject is built on first GetPrice call.
public sealed class LazyPriceProxy(Func<IPriceService> factory) : IPriceService
{
    private readonly Lazy<IPriceService> _real = new(factory);
    public decimal GetPrice(string symbol) => _real.Value.GetPrice(symbol);
}

// Cache proxy: memoize results.
public sealed class CachingPriceProxy(IPriceService inner) : IPriceService
{
    private readonly Dictionary<string, decimal> _cache = new(StringComparer.OrdinalIgnoreCase);
    public decimal GetPrice(string symbol)
    {
        if (_cache.TryGetValue(symbol, out var hit)) return hit;
        var price = inner.GetPrice(symbol);
        _cache[symbol] = price;
        return price;
    }
}

// Logging proxy: record each call.
public sealed class LoggingPriceProxy(IPriceService inner) : IPriceService
{
    public decimal GetPrice(string symbol)
    {
        Console.WriteLine($"[log] GetPrice({symbol})");
        return inner.GetPrice(symbol);
    }
}

// Synchronization proxy: serialize concurrent access.
public sealed class SynchronizedPriceProxy(IPriceService inner) : IPriceService
{
    private readonly Lock _gate = new();
    public decimal GetPrice(string symbol)
    {
        lock (_gate) { return inner.GetPrice(symbol); }
    }
}

public static class Program
{
    public static void Main()
    {
        var real = new RealPriceService();

        // Onion: sync -> logging -> caching -> lazy(virtual) -> real.
        IPriceService service =
            new SynchronizedPriceProxy(
                new LoggingPriceProxy(
                    new CachingPriceProxy(
                        new LazyPriceProxy(() => real))));

        Console.WriteLine($"AAPL = {service.GetPrice("AAPL")}");
        Console.WriteLine($"AAPL = {service.GetPrice("AAPL")}");   // served from cache
        Console.WriteLine($"MSFT = {service.GetPrice("MSFT")}");
        Console.WriteLine($"Real calls made: {real.Calls}");      // 2, not 3
    }
}

// Expected output:
// [log] GetPrice(AAPL)
// AAPL = 200
// [log] GetPrice(AAPL)
// AAPL = 200
// [log] GetPrice(MSFT)
// MSFT = 400
// Real calls made: 2
```

## Example 3: Protection proxy and smart-reference proxy

Combines the protection/firewall proxy (role-based access control) with a
smart-reference proxy (ref-counting plus load-on-first-access).

```csharp
using System;

namespace ProxyProtectionSmart;

public interface IDocument { string Read(); void Write(string text); }

// RealSubject: holds the document content; no security of its own.
public sealed class Document(string content) : IDocument
{
    private string _content = content;
    public string Read() => _content;
    public void Write(string text) => _content = text;
}

// Protection/firewall proxy: enforce a role before forwarding writes.
public sealed class ProtectedDocument(IDocument inner, string role) : IDocument
{
    public string Read() => inner.Read();
    public void Write(string text)
    {
        if (role != "Editor")
        {
            Console.WriteLine($"[denied] role '{role}' cannot write");
            return;
        }
        inner.Write(text);
        Console.WriteLine($"[ok] wrote as '{role}'");
    }
}

// Smart-reference proxy: load on first access and count accesses.
public sealed class SmartDocumentProxy(Func<IDocument> factory) : IDocument
{
    private IDocument? _real;
    public int AccessCount { get; private set; }
    private IDocument Real()
    {
        _real ??= factory();          // load on first access
        AccessCount++;                // bookkeeping
        return _real;
    }
    public string Read() => Real().Read();
    public void Write(string text) => Real().Write(text);
}

public static class Program
{
    public static void Main()
    {
        var smart = new SmartDocumentProxy(() =>
        {
            Console.WriteLine("[smart] creating real document");
            return new Document("v1");
        });

        var viewer = new ProtectedDocument(smart, role: "Viewer");
        var editor = new ProtectedDocument(smart, role: "Editor");

        Console.WriteLine($"Viewer reads: {viewer.Read()}");
        viewer.Write("hack");                          // denied
        editor.Write("v2");                            // allowed
        Console.WriteLine($"Editor reads: {editor.Read()}");
        Console.WriteLine($"Smart access count: {smart.AccessCount}");
    }
}

// Expected output:
// [smart] creating real document
// Viewer reads: v1
// [denied] role 'Viewer' cannot write
// [ok] wrote as 'Editor'
// Editor reads: v2
// Smart access count: 3
```

## Example 4: Dynamic logging proxy with DispatchProxy, and a remote-proxy stand-in

Idiomatic interception: one `DispatchProxy.Invoke` logs and times every interface call
without a per-method forwarder. Also shows a remote-proxy stand-in marshalling a call to
a simulated "remote" endpoint through the same interface.

```csharp
using System;
using System.Reflection;

namespace ProxyDispatchAndRemote;

public interface IGreeter
{
    string Greet(string name);
    string Farewell(string name);
}

// RealSubject (could be local or, via the remote proxy below, elsewhere).
public sealed class Greeter : IGreeter
{
    public string Greet(string name) => $"Hello, {name}";
    public string Farewell(string name) => $"Goodbye, {name}";
}

// Dynamic logging proxy: every call routes through Invoke.
public sealed class LoggingDispatchProxy<T> : DispatchProxy where T : class
{
    private T _target = default!;

    public static T Create(T target)
    {
        object proxy = Create<T, LoggingDispatchProxy<T>>()!;   // generate proxy type
        ((LoggingDispatchProxy<T>)proxy)._target = target;
        return (T)proxy;
    }

    protected override object? Invoke(MethodInfo? method, object?[]? args)
    {
        Console.WriteLine($"[dispatch] -> {method?.Name}({string.Join(", ", args ?? [])})");
        var result = method?.Invoke(_target, args);
        Console.WriteLine($"[dispatch] <- {result}");
        return result;
    }
}

// Remote proxy: same interface, but forwards across a (simulated) boundary.
public sealed class GreeterRemoteProxy(Func<string, string, string> transport) : IGreeter
{
    public string Greet(string name) => transport(nameof(Greet), name);
    public string Farewell(string name) => transport(nameof(Farewell), name);
}

public static class Program
{
    public static void Main()
    {
        // Dynamic interception over the real object.
        IGreeter logged = LoggingDispatchProxy<IGreeter>.Create(new Greeter());
        Console.WriteLine(logged.Greet("Ada"));

        // Remote stand-in: marshal the call name + arg to a "remote" Greeter.
        var remoteImpl = new Greeter();
        IGreeter remote = new GreeterRemoteProxy((op, name) =>
        {
            Console.WriteLine($"[remote] marshalling {op} across the wire");
            return op == nameof(IGreeter.Greet) ? remoteImpl.Greet(name) : remoteImpl.Farewell(name);
        });
        Console.WriteLine(remote.Farewell("Ada"));
    }
}

// Expected output:
// [dispatch] -> Greet(Ada)
// [dispatch] <- Hello, Ada
// Hello, Ada
// [remote] marshalling Farewell across the wire
// Goodbye, Ada
```

## Sources

- DotNetTutorials, "Proxy Design Pattern in C#":
  https://dotnettutorials.net/lesson/proxy-design-pattern/
- Microsoft Learn, `Lazy<T>`: https://learn.microsoft.com/dotnet/api/system.lazy-1
- Microsoft Learn, `System.Reflection.DispatchProxy`:
  https://learn.microsoft.com/dotnet/api/system.reflection.dispatchproxy
- Microsoft Learn, `System.Threading.Lock`:
  https://learn.microsoft.com/dotnet/api/system.threading.lock
- Microsoft Learn, EF Core lazy loading (proxies):
  https://learn.microsoft.com/ef/core/querying/related-data/lazy
- Microsoft Learn, gRPC client (generated stubs):
  https://learn.microsoft.com/aspnet/core/grpc/client

Verified 2026-06-20.
