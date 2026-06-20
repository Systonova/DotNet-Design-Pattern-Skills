# Proxy: Participants, Structure, and Framework Surface

## Participant roles and responsibilities

| Role (GoF) | Responsibility | C# realization |
| --- | --- | --- |
| Subject | Declares the common interface for RealSubject and Proxy so a Proxy can substitute for the real object anywhere it is expected | `interface IImage { void Display(); }` |
| RealSubject | The real object the proxy represents; does the actual (often expensive, remote, or sensitive) work | `sealed class HighResImage : IImage` |
| Proxy | Holds a reference to (or lazily creates) the RealSubject, implements the same Subject interface, and controls access — deferring, securing, caching, logging, synchronizing, or marshalling calls before forwarding | `sealed class ImageProxy : IImage` |
| Client | Uses the object through the Subject interface; cannot distinguish proxy from real | `IImage img = new ImageProxy(...)` |

The defining constraint: the Proxy implements the SAME interface as the RealSubject.
That is what makes it transparent to the Client and distinguishes it from an Adapter
(which changes the interface). Its INTENT is to control access, which distinguishes it
from a Decorator (which adds responsibilities).

## The seven proxy kinds

| Kind | Intent | Typical .NET realization |
| --- | --- | --- |
| Virtual | Defer creating an expensive RealSubject until first use | `Lazy<T>` field; EF Core lazy-loading proxies |
| Remote | Local stand-in for an object in another process/machine | gRPC/WCF client stub; `DispatchProxy` over a transport |
| Protection / Firewall | Authorize callers before forwarding | Wrapper checking a role/claim; ASP.NET Core authorization |
| Cache | Return cached results of expensive calls | Wrapper over a `Dictionary`/`IMemoryCache` |
| Logging | Record each invocation | Wrapper or `DispatchProxy` writing to `ILogger` |
| Synchronization | Serialize concurrent access to a non-thread-safe object | Wrapper using `Lock`/`lock`/`SemaphoreSlim` |
| Smart reference / Smart proxy | Extra bookkeeping: ref-counting, load-on-access, lifetime management | Wrapper counting/holding the real object; EF Core navigations |

## Text UML / structure diagram

```
        +-----------------+
        |   <<Subject>>   |   interface
        +-----------------+
        | + Request()     |
        +-----------------+
              ^        ^
              |        |  implements
   implements |        |
   +----------+        +-------------------------+
   |  Proxy   |  -ref->|       RealSubject       |
   +----------+        +-------------------------+
   | -real    |        | + Request()  (real work)|
   | + Request|        +-------------------------+
   +----------+
        ^  proxy.Request() does access control,
        |  then forwards to real.Request()
   +--------+
   | Client |  holds a Subject; unaware which it is
   +--------+
```

Remote-proxy variant (the work crosses a boundary):

```
  Client --IGreeter.Greet()--> [ GreeterRemoteProxy ]  (in this process)
                                       |  marshals request
                                       v
                          ====== process / network ======
                                       |
                                [ Real Greeter ]  (other process/machine)
```

## Consequences (benefits and liabilities)

| Benefits | Liabilities |
| --- | --- |
| Controls access transparently: the client is unaware (same interface) | Adds a level of indirection and one more type to maintain |
| Virtual proxy defers expensive creation; cost paid only if used | A naive hand-rolled virtual proxy can race on first concurrent access |
| Remote proxy hides marshalling/location from the client | Latency and failure modes of the remote call are now hidden behind a local call |
| Protection proxy keeps security out of the RealSubject | Authorization logic spread across many proxies can drift out of sync |
| Cache/logging/sync concerns stay separate from the real logic | Over-proxying turns one call into a deep wrapper stack that is hard to trace |
| Proxies stack (cache over logging over real) like Decorators | Easy to confuse with Decorator/Adapter and pick the wrong intent |

## Proxy vs Decorator vs Adapter (full comparison)

| Aspect | Proxy | Decorator | Adapter |
| --- | --- | --- | --- |
| Interface vs wrapped object | Same | Same | Different (changes it) |
| Primary intent | Control access to the object | Add responsibilities/behavior | Make incompatible interfaces work |
| Who decides the wrapped object | Often the proxy itself (e.g. creates the RealSubject) | The client composes decorators | The client wires the adaptee |
| Typical stacking | Can stack (cache+log+sync) | Designed to stack | Usually a single adapter |
| Knows about lifetime/creation | Often yes (virtual/smart proxy) | No | No |
| .NET examples | `Lazy<T>`, EF lazy proxies, gRPC stubs | `Stream`/`BufferedStream`, `DelegatingHandler` | `TextReader.Synchronized`-style shims |

A proxy and a decorator can look identical in code; the difference is INTENT. If the
wrapper exists to control or stand in for access, it is a Proxy; if it exists to add
new behavior the client opts into, it is a Decorator. If it changes the interface, it
is an Adapter regardless of intent.

## BCL / framework API surface

### `System.Lazy<T>` (virtual proxy primitive)

```csharp
public class Lazy<T>
{
    public Lazy(Func<T> valueFactory);                 // factory runs once, on first .Value
    public Lazy(Func<T> valueFactory, bool isThreadSafe);
    public bool IsValueCreated { get; }
    public T Value { get; }                            // triggers creation
}
```

A `Lazy<T>` field inside a proxy is the canonical .NET virtual proxy: it defers
construction of the RealSubject and guarantees a single, thread-safe initialization.

### `System.Reflection.DispatchProxy` (dynamic proxy primitive)

```csharp
public abstract class DispatchProxy
{
    protected DispatchProxy();
    // Generates a proxy implementing TInterface; calls route through Invoke.
    public static T Create<T, TProxy>() where TProxy : DispatchProxy;
    protected abstract object? Invoke(MethodInfo? targetMethod, object?[]? args);
}
```

Every interface call on the generated proxy is funnelled into `Invoke`, where the proxy
can log, authorize, cache, time, or marshal before invoking the real target. One
implementation covers every method of the interface — no per-member forwarder.

### EF Core lazy-loading proxies

```csharp
// Startup: enable proxy generation (Microsoft.EntityFrameworkCore.Proxies).
optionsBuilder.UseLazyLoadingProxies();

public class Blog
{
    public int Id { get; set; }
    public virtual ICollection<Post> Posts { get; set; } = new List<Post>(); // virtual => proxied
}
```

EF Core generates a runtime subclass (using `Castle.Core`) overriding the `virtual`
navigation so accessing `blog.Posts` lazily loads related rows: a virtual/smart proxy.
Navigations MUST be `virtual` for the proxy to intercept them.

### Remote-proxy stubs

- gRPC: the tooling generates a strongly typed client (e.g. `Greeter.GreeterClient`)
  that implements the contract and marshals calls over HTTP/2.
- WCF / CoreWCF: `ClientBase<TChannel>` and `ChannelFactory<T>` produce a channel proxy
  implementing the service contract.

### `System.Threading.Lock` (.NET 9+) for synchronization proxies

```csharp
public sealed class Lock
{
    public void Enter();
    public bool TryEnter();
    public Scope EnterScope();   // usable with `lock (myLock) { ... }`
    public void Exit();
}
```

A dedicated `Lock` (or classic `lock (object)`, or `SemaphoreSlim` for async) inside a
proxy serializes access to a non-thread-safe RealSubject.

## Relationship to other patterns

- Decorator has the same structure (an object that wraps and shares the interface) but
  a different intent: it adds behavior rather than controlling access.
- Adapter also wraps but deliberately changes the interface.
- Facade gives a simplified, different interface over a whole subsystem.
- Flyweight objects are sometimes accessed through a proxy that supplies extrinsic state.
- A remote proxy is the client half of the Broker architectural pattern.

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
- Microsoft Learn, `ClientBase<TChannel>`:
  https://learn.microsoft.com/dotnet/api/system.servicemodel.clientbase-1
- Microsoft Learn, `System.Threading.Lock`:
  https://learn.microsoft.com/dotnet/api/system.threading.lock
- Microsoft Learn, `HttpClient` message handlers (`DelegatingHandler`):
  https://learn.microsoft.com/dotnet/api/system.net.http.delegatinghandler

Verified 2026-06-20.
