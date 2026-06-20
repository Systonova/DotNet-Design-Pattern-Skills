# Observer: Anti-patterns and Fixes

Each entry lists the symptom, the WRONG code, why it fails in C#/.NET, and the FIX.

## 1. The lapsed-listener memory leak (subscribe, never unsubscribe)

**Symptom**: memory grows over time; observers (and everything they reference) are never
garbage-collected even after they are logically "done". A profiler shows them rooted by the
subject's event/observer list.

**WRONG**
```csharp
public sealed class PriceLabel
{
    public PriceLabel(EventTicker ticker) =>
        ticker.QuoteChanged += OnQuote;     // subscribed forever, no -=

    private void OnQuote(object? sender, QuoteEventArgs e) { /* update label */ }
}
```

**Why it fails in .NET**: a multicast event holds a delegate whose `Target` is the subscriber.
While the long-lived `EventTicker` lives, every `PriceLabel` it ever saw stays reachable, so the
GC cannot collect them — the classic *lapsed listener*. This is the single most common Observer
bug in .NET.

**FIX**: own the subscription lifetime and unsubscribe in `Dispose` (or a teardown method).
```csharp
public sealed class PriceLabel : IDisposable
{
    private readonly EventTicker _ticker;
    public PriceLabel(EventTicker ticker)
    {
        _ticker = ticker;
        _ticker.QuoteChanged += OnQuote;
    }

    private void OnQuote(object? sender, QuoteEventArgs e) { /* update label */ }

    public void Dispose() => _ticker.QuoteChanged -= OnQuote;  // detach -> collectable
}
```
For `IObservable<T>`, keep the `IDisposable` returned by `Subscribe` and dispose it (often with
`using`). Where the subscriber must outlive uncertain teardown, consider a weak-event pattern.

## 2. Detaching a different delegate instance than you attached

**Symptom**: you call `-=` but the handler keeps firing; the leak/duplicate persists.

**WRONG**
```csharp
ticker.QuoteChanged += (s, e) => Console.WriteLine(e.Price);   // lambda instance A
// ... later, intending to detach:
ticker.QuoteChanged -= (s, e) => Console.WriteLine(e.Price);   // lambda instance B != A
```

**Why it fails in .NET**: each lambda expression creates a distinct delegate object. Event
`-=` removes by delegate equality, and instance B does not equal instance A, so nothing is
removed. The same trap hits `(s,e) => handler(s,e)` wrappers and method-group conversions
created twice.

**FIX**: store the exact delegate you attached and detach that instance.
```csharp
EventHandler<QuoteEventArgs> handler = (s, e) => Console.WriteLine(e.Price);
ticker.QuoteChanged += handler;
// ...
ticker.QuoteChanged -= handler;   // same instance -> removed
```

## 3. Mutating the observer list while notifying

**Symptom**: `InvalidOperationException: Collection was modified` during `Notify`, or an
observer is skipped, when a handler attaches/detaches during the callback.

**WRONG**
```csharp
public void Notify()
{
    foreach (var o in _observers)     // live list
        o.Update(this);               // an observer may call Detach(this) here -> throws
}
```

**Why it fails in .NET**: enumerating a `List<T>` that is structurally modified during the
loop throws. Observers legitimately self-detach (e.g. "notify me once"), so this is not rare.

**FIX**: iterate a snapshot.
```csharp
public void Notify()
{
    foreach (var o in _observers.ToArray())   // copy is stable during the loop
        o.Update(this);
}
```
C# `event`s avoid this automatically: invoking a multicast delegate enumerates an immutable
snapshot of the invocation list.

## 4. One throwing observer aborts notification for the rest

**Symptom**: a single buggy subscriber throws and the remaining observers never get notified;
the subject's own code after `Notify` is skipped too.

**WRONG**
```csharp
public void Notify()
{
    foreach (var o in _observers.ToArray())
        o.Update(this);   // first observer throws -> loop dies, later observers starved
}
```

**Why it fails in .NET**: an unhandled exception from one handler propagates out of `Notify`,
so the broadcast is partial and non-deterministic in who got notified.

**FIX**: isolate each callback and aggregate failures.
```csharp
public void Notify()
{
    List<Exception>? errors = null;
    foreach (var o in _observers.ToArray())
    {
        try { o.Update(this); }
        catch (Exception ex) { (errors ??= []).Add(ex); }
    }
    if (errors is { Count: > 0 }) throw new AggregateException(errors);
}
```
For `IObserver<T>`, route per-observer failures through `OnError` rather than letting them
escape the loop. Do not swallow silently — log or aggregate.

## 5. Hand-rolling an observer list where `event` or `IObservable<T>` fits

**Symptom**: a bespoke `List<IObserver>` with manual `Attach`/`Detach`/locking that re-invents
multicast delegates and gets thread-safety subtly wrong.

**WRONG**
```csharp
public sealed class Bell
{
    private readonly List<Action> _handlers = [];   // re-implementing events badly
    public void Subscribe(Action h) => _handlers.Add(h);   // not thread-safe
    public void Ring() { foreach (var h in _handlers) h(); }
}
```

**Why it fails in .NET**: you lose the compiler-generated thread-safe `+=`/`-=`, snapshot
invocation, and the standard `(sender, args)` shape that tooling and frameworks expect. The
naive `Add` races with `Ring` under concurrency.

**FIX**: use the language `event`, or `IObservable<T>` when you need a composable stream.
```csharp
public sealed class Bell
{
    public event EventHandler? Rang;
    public void Ring() => Rang?.Invoke(this, EventArgs.Empty);  // thread-safe add/remove, snapshot invoke
}
```

## 6. Using in-process Observer for cross-process / durable delivery

**Symptom**: events raised in one service "vanish" for another service or after a restart;
no retry, no ordering, no persistence — but the design assumed reliable delivery.

**WRONG**
```csharp
// OrderService raises an in-memory event...
orderService.OrderPlaced += emailService.SendConfirmation;
// ...expecting EmailService in ANOTHER process / after a crash to receive it. It will not.
```

**Why it fails in .NET**: `event`s and `IObservable<T>` are in-memory and best-effort. They do
not cross process boundaries, survive crashes, retry, or guarantee ordering — that is a message
bus's job. Treating Observer as a reliable integration channel loses messages.

**FIX**: use Observer only for in-process notification; use a real broker for integration.
```csharp
// In-process: react locally.
orderService.OrderPlaced += (_, e) => _localCache.Invalidate(e.OrderId);

// Cross-process / durable: publish to a bus (MassTransit, Azure Service Bus, RabbitMQ).
await _publishEndpoint.Publish(new OrderPlaced(e.OrderId));
```
Rule: same process and best-effort -> Observer; across processes or must-not-lose -> message bus.

## 7. Push-overload: sending a fat payload every change when observers want little

**Symptom**: every notification carries a large object graph; observers ignore most of it;
serialization/allocation costs spike on a hot path.

**WRONG**
```csharp
// push model forces the whole snapshot on every observer, every change
public void Update(EntireWorldState state) { /* most observers use one field */ }
```

**Why it fails in .NET**: the push model couples the notification shape to the largest
observer's appetite and allocates a heavy payload even for observers that need one number.

**FIX**: use the pull model (pass the subject, observers read what they need) or push a minimal
event args / changed-property name.
```csharp
public void Update(ISubject source) { var v = ((Sensor)source).Value; /* read just this */ }
// or event-style: raise PropertyChanged with only the changed property name (INotifyPropertyChanged).
```

## Sources

- DotNetTutorials, Observer Design Pattern in C#:
  https://dotnettutorials.net/lesson/observer-design-pattern/
- Microsoft Learn, Observer design pattern (`IObservable<T>`/`IObserver<T>`):
  https://learn.microsoft.com/dotnet/standard/events/observer-design-pattern
- Microsoft Learn, Observer design pattern best practices:
  https://learn.microsoft.com/dotnet/standard/events/observer-design-pattern-best-practices
- Microsoft Learn, Handle and raise events:
  https://learn.microsoft.com/dotnet/standard/events/
- Microsoft Learn, Weak event patterns:
  https://learn.microsoft.com/dotnet/desktop/wpf/events/weak-event-patterns

Verified 2026-06-20.
