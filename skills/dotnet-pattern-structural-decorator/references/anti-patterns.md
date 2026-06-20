# Decorator: Anti-patterns and Fixes

Each entry lists the symptom, the WRONG code, why it fails in C#/.NET, and the FIX.

## 1. The decorator changes the interface (it is really an Adapter)

**Symptom**: clients can no longer treat the decorated object like the original; they must
know which "decorator" they hold and call different methods.

**WRONG**
```csharp
public interface INotifier { void Send(string message); }

public sealed class EmailNotifier : INotifier
{
    public void Send(string message) => Console.WriteLine($"Email: {message}");
}

// "Decorator" that exposes a different method shape.
public sealed class BatchNotifier(INotifier inner)
{
    public void SendMany(IEnumerable<string> messages) // NOT INotifier!
    {
        foreach (var m in messages) inner.Send(m);
    }
}
```

**Why it fails in .NET**: `BatchNotifier` does not implement `INotifier`, so it cannot be
substituted into a chain or injected where `INotifier` is expected. Changing the interface is
the *Adapter* pattern's job, not Decorator's. The whole value of Decorator — transparency —
is gone.

**FIX**: keep the Component interface; if you genuinely need a new shape, name it an Adapter.
```csharp
public sealed class BatchNotifier(INotifier inner) : INotifier
{
    public void Send(string message) => inner.Send(message); // same contract, can add behavior
}
```

## 2. Forgetting to forward to the inner component

**Symptom**: the core behavior silently disappears; only the decorator's added side-effect runs.

**WRONG**
```csharp
public sealed class LoggingRepository(IProductRepository inner) : IProductRepository
{
    private readonly IProductRepository _inner = inner;
    public string GetName(int id)
    {
        Console.WriteLine($"[log] GetName({id})");
        return $"id={id}";  // BUG: never calls _inner.GetName(id) — real data lost
    }
}
```

**Why it fails in .NET**: the decorator is supposed to be *transparent* — augment, then
delegate. Returning a fabricated value (or `default`) breaks the contract; the real repository
is never consulted and every caller gets wrong data with no compile error.

**FIX**: always forward to the inner component.
```csharp
public sealed class LoggingRepository(IProductRepository inner) : IProductRepository
{
    public string GetName(int id)
    {
        Console.WriteLine($"[log] GetName({id})");
        return inner.GetName(id);   // delegate to the wrapped component
    }
}
```

## 3. A subclass per feature combination (the explosion Decorator removes)

**Symptom**: every new optional concern doubles the number of classes; `LogCacheRetryRepo`
appears next to `CacheRetryRepo`, `LogRetryRepo`, and so on.

**WRONG**
```csharp
public class SqlRepo : IRepo { /* ... */ }
public class LoggingSqlRepo : SqlRepo { /* ... */ }
public class CachingLoggingSqlRepo : LoggingSqlRepo { /* ... */ }
public class RetryingCachingLoggingSqlRepo : CachingLoggingSqlRepo { /* ... */ }
// ...and every other ordering and subset, by hand.
```

**Why it fails in .NET**: N concerns produce up to 2^N (and with ordering, N!) classes, all
fixed at compile time. You cannot enable caching conditionally at runtime, and maintenance
is hopeless.

**FIX**: one decorator per concern, composed at runtime in the order you choose.
```csharp
IRepo repo = new SqlRepo();
if (config.UseLogging) repo = new LoggingRepo(repo);
if (config.UseCache)   repo = new CachingRepo(repo);
if (config.UseRetry)   repo = new RetryRepo(repo);
```

## 4. Using a Decorator where you mean a Proxy

**Symptom**: the "decorator" decides *whether* the real call runs (lazy init, access guard,
remote stand-in) rather than adding behavior around a call that always happens.

**WRONG**
```csharp
// Called a "CachingDecorator" but it replaces the subject and may never call it.
public sealed class CachingDecorator(IImage inner) : IImage
{
    private byte[]? _cached;
    public byte[] Load() => _cached ??= inner.Load(); // controls IF inner runs -> Proxy intent
}
```

**Why it fails in .NET**: this is a *cache Proxy* — it governs access to the subject. Labeling
access-control as decoration hides the design intent and misleads maintainers about whether
`inner` is always invoked. (The structure is identical; the *intent* is what is mislabeled.)

**FIX**: name it for its intent. If it controls access, it is a Proxy; reserve "decorator" for
augmenting a call that always forwards. See `dotnet-pattern-structural-proxy`.

## 5. Ignoring order for transforming decorators

**Symptom**: data is corrupted because compression/encryption (or encode/escape) layers were
wrapped in the wrong order on one side of the round-trip.

**WRONG**
```csharp
// Write: encrypt THEN compress. Read: decrypt THEN decompress (mismatched order).
var write = new GZipStream(new CryptoStream(file, encryptor, CryptoStreamMode.Write), level);
// ... later, reading ...
var read  = new CryptoStream(new GZipStream(file, CompressionMode.Decompress), decryptor, CryptoStreamMode.Read);
```

**Why it fails in .NET**: encrypted bytes are high-entropy and do not compress; worse, the read
side must *invert* the write order exactly (decompress then decrypt if you compressed then
encrypted). A mismatched order yields garbage or throws.

**FIX**: fix one canonical order and mirror it on read. Compress *then* encrypt on write;
decrypt *then* decompress on read.
```csharp
// Write: compress THEN encrypt.
var write = new CryptoStream(new GZipStream(file, level, leaveOpen: true), encryptor, CryptoStreamMode.Write);
// Read: decrypt THEN decompress (inverse order).
var read  = new GZipStream(new CryptoStream(file, decryptor, CryptoStreamMode.Read), CompressionMode.Decompress);
```

## 6. Shared mutable state in a singleton decorator

**Symptom**: data from one request/thread leaks into another because a decorator registered as
a singleton holds per-call state.

**WRONG**
```csharp
// Registered AddSingleton, but caches per-request data on an instance field.
public sealed class CachingService(IService inner) : IService
{
    private string? _lastUserResult;             // shared across ALL callers!
    public string Run(string user) => _lastUserResult ??= inner.Run(user);
}
```

**Why it fails in .NET**: a singleton decorator is shared by every scope and thread. An instance
field becomes global state — user B sees user A's result, and concurrent access races on the
field. The bug is silent until production load.

**FIX**: key the cache (and use a thread-safe store), or register the decorator with a matching
scoped/transient lifetime so its state is per-request.
```csharp
public sealed class CachingService(IService inner) : IService
{
    private readonly ConcurrentDictionary<string, string> _cache = new();
    public string Run(string user) => _cache.GetOrAdd(user, inner.Run);
}
```

## 7. Relying on reference identity through the wrap

**Symptom**: `ReferenceEquals`, type checks, or equality against the inner object fail once it
is decorated.

**WRONG**
```csharp
INotifier core = new EmailNotifier();
INotifier wrapped = new SmsNotifier(core);
if (ReferenceEquals(wrapped, core)) { /* never true */ }
if (wrapped is EmailNotifier email) { /* never matches */ } // it's an SmsNotifier
```

**Why it fails in .NET**: a decorator is a *different object* of a *different type* than its
component. Code that pattern-matches on the concrete type or compares identity breaks the moment
decoration is introduced — and decoration is exactly what you want to be free to add later.

**FIX**: depend only on the Component interface and its behavior, never on the concrete type or
identity of the wrapped object. If you must reach the inner instance, expose it intentionally
(e.g. an `Unwrap()` method) rather than relying on `is`/`ReferenceEquals`.

## Sources

- DotNetTutorials, Decorator Design Pattern in C#:
  https://dotnettutorials.net/lesson/decorator-design-pattern/
- Microsoft Learn, `System.IO.Stream`:
  https://learn.microsoft.com/dotnet/api/system.io.stream
- Microsoft Learn, `System.Security.Cryptography.CryptoStream`:
  https://learn.microsoft.com/dotnet/api/system.security.cryptography.cryptostream
- Microsoft Learn, Dependency injection service lifetimes:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#service-lifetimes
- Microsoft Learn, `System.Collections.Concurrent.ConcurrentDictionary{TKey,TValue}`:
  https://learn.microsoft.com/dotnet/api/system.collections.concurrent.concurrentdictionary-2

Verified 2026-06-20.
