---
name: dotnet-pattern-behavioral-observer
description: >
  Use when one object's state change must automatically notify many dependents,
  e.g. "I need to notify multiple services/UI elements when X happens", "publish
  events to subscribers", "keep a view in sync with a model", or "react to a stream
  of changes over time" — without the source knowing its listeners' concrete types.
  Prevents tight coupling between source and listeners, the lapsed-listener memory
  leak from never unsubscribing, and confusing a one-process Observer with a
  cross-process message bus.
  Covers the Observer pattern (Subject/Observer/ConcreteSubject/ConcreteObserver,
  attach/detach/notify), push vs pull models, idiomatic .NET via `event`/
  `EventHandler<T>` and `INotifyPropertyChanged`, the `IObservable<T>`/`IObserver<T>`
  (Reactive) interfaces, `IDisposable` subscriptions, and events vs IObservable vs
  message bus. Targets C# 13 / .NET 10.
  Keywords: observer pattern, publish subscribe, pub/sub, listener, subscriber,
  notify dependents, event, EventHandler, raise an event, INotifyPropertyChanged,
  ObservableCollection, IObservable IObserver, Reactive Extensions Rx, IProgress,
  lapsed listener, memory leak unsubscribe, how do I notify multiple objects when
  state changes, how do I keep a view in sync with a model, react to a stream of events.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Observer Design Pattern

Define a one-to-many dependency between objects so that when one object (the Subject)
changes state, all its dependents (Observers) are notified and updated automatically.

## Quick Reference

| GoF role         | C# construct                                                          |
| ---------------- | -------------------------------------------------------------------- |
| Subject          | `interface ISubject` with `Attach`/`Detach`/`Notify` (classic), or a type exposing an `event` / `IObservable<T>` |
| Observer         | `interface IObserver` with `Update(...)` (classic), or `EventHandler<T>` / `IObserver<T>` |
| ConcreteSubject  | `sealed class` holding state + an observer list; raises notifications |
| ConcreteObserver | `sealed class` reacting in `Update` / an event handler / `OnNext`     |
| Subscription     | the registration; idiomatically an `IDisposable` you dispose to detach |

| Use when                                                        | Avoid when                                                      |
| --------------------------------------------------------------- | -------------------------------------------------------------- |
| Many objects must react to one object's state changes           | Exactly one fixed dependent — just call it directly            |
| The source must NOT know listeners' concrete types              | The relationship is a simple synchronous return value          |
| Listeners come and go at runtime (attach/detach dynamically)    | You need cross-process/durable delivery — use a message bus    |
| You model a value/event changing over time (a stream)           | A single one-shot `await` result suffices (use a `Task`)       |
| UI/view must stay in sync with a model (data binding)           | Ordering/transaction guarantees across services are required   |

## Decision Tree

```
Should I use Observer here?
|
+-- Does ONE object's change need to reach MANY reactive dependents?
|     NO  -> one dependent -> call it directly; zero -> no pattern needed.
|     YES -> continue
|
+-- Must the source stay ignorant of the listeners' concrete types?
|     NO  -> a direct method call or injected callback may be simpler.
|     YES -> continue
|
+-- Is delivery in-process and best-effort (no durability/transactions)?
      NO  -> cross-process/durable -> use a message bus (MassTransit, Azure Service Bus).
      YES -> use Observer. Pick the .NET form below.
```

```
Which .NET form of Observer?
|
+-- A single notification "this happened" with handlers? -> C# `event` / `EventHandler<T>`.
+-- A property/collection changed, for data binding/UI?  -> `INotifyPropertyChanged` / `ObservableCollection<T>`.
+-- A push STREAM you compose/filter/throttle over time? -> `IObservable<T>` (System.Reactive / Rx).
+-- Progress reporting from a long task back to caller?  -> `IProgress<T>` / `Progress<T>`.
```

## Structure

- **Subject** -> the contract that lets observers register and unregister. Classic:
  `interface ISubject { void Attach(IObserver o); void Detach(IObserver o); void Notify(); }`.
  Idiomatic .NET: a type exposing an `event` or returning an `IDisposable` from `Subscribe`.
- **Observer** -> the contract the subject calls back. Classic: `interface IObserver { void Update(...); }`.
  Idiomatic: an `EventHandler<TEventArgs>` delegate, or `IObserver<T>` (`OnNext`/`OnError`/`OnCompleted`).
- **ConcreteSubject** -> holds the observable state and the observer list; on change it
  iterates the list and calls each observer (push or pull).
- **ConcreteObserver** -> reacts to the notification; in pull mode it reads back from the subject.
- **Subscription** -> the link between subject and observer. Idiomatic .NET represents it as an
  `IDisposable`; disposing detaches and prevents the lapsed-listener leak.

## Patterns

### 1. Classic GoF Observer (Subject/Observer interfaces, push model)

The subject keeps a list of observers and pushes the changed data to each on `Notify`.

```csharp
// Observer: the callback contract.
public interface IObserver
{
    void Update(float temperature);   // push: data passed in
}

// Subject: registration contract.
public interface ISubject
{
    void Attach(IObserver observer);
    void Detach(IObserver observer);
    void Notify();
}

// ConcreteSubject: holds state and the observer list.
public sealed class WeatherStation : ISubject
{
    private readonly List<IObserver> _observers = [];
    private float _temperature;

    public void Attach(IObserver observer) => _observers.Add(observer);
    public void Detach(IObserver observer) => _observers.Remove(observer);

    public float Temperature
    {
        get => _temperature;
        set { _temperature = value; Notify(); }   // state change triggers notification
    }

    public void Notify()
    {
        // iterate a copy so an observer detaching during Update cannot corrupt iteration
        foreach (var observer in _observers.ToArray())
            observer.Update(_temperature);
    }
}

// ConcreteObserver: reacts to the pushed value.
public sealed class PhoneDisplay(string name) : IObserver
{
    public void Update(float temperature) =>
        Console.WriteLine($"{name} shows {temperature:0.0}C");
}
```

```csharp
var station = new WeatherStation();
var phone = new PhoneDisplay("Phone");
station.Attach(phone);
station.Temperature = 21.5f;   // Phone shows 21.5C
station.Detach(phone);
station.Temperature = 30.0f;   // (no output: phone detached)
```

ALWAYS iterate a snapshot (`_observers.ToArray()`) when notifying, because an observer may
`Detach` itself inside `Update` and mutate the list mid-iteration.

### 2. Push vs pull models

In the **push** model (above) the subject sends the changed data with the notification. In
the **pull** model the subject sends only a "something changed" signal and each observer pulls
exactly the state it needs back from the subject. Pull decouples the notification shape from
each observer's data appetite, at the cost of an extra read.

```csharp
public interface IObserver { void Update(ISubject subject); }  // pull: no data, gets the source

public sealed class StockTicker : ISubject
{
    private readonly List<IObserver> _observers = [];
    public string Symbol { get; private set; } = "MSFT";
    public decimal Price { get; private set; }
    public long Volume { get; private set; }

    public void Attach(IObserver o) => _observers.Add(o);
    public void Detach(IObserver o) => _observers.Remove(o);

    public void SetQuote(decimal price, long volume)
    {
        Price = price; Volume = volume;
        Notify();
    }

    public void Notify()
    {
        foreach (var o in _observers.ToArray()) o.Update(this); // hand over the source
    }
}

public sealed class PriceOnlyObserver : IObserver
{
    // pulls only what it cares about
    public void Update(ISubject subject)
    {
        if (subject is StockTicker t) Console.WriteLine($"{t.Symbol}: {t.Price:0.00}");
    }
}
```

PREFER push when all observers need the same small payload; PREFER pull when observers need
different or large subsets of the subject's state.

### 3. Idiomatic .NET: C# `event` + `EventHandler<T>`

In .NET, prefer a multicast `event` over a hand-rolled observer list for discrete "this
happened" notifications: the compiler gives you thread-safe `+=`/`-=` add/remove, and
`EventHandler<TEventArgs>` is the standard signature. This IS the Observer pattern; the
delegate invocation list replaces the explicit `List<IObserver>`.

```csharp
public sealed class TemperatureChangedEventArgs(float celsius) : EventArgs
{
    public float Celsius { get; } = celsius;
}

public sealed class Thermostat
{
    private float _current;

    // the Subject's registration surface: subscribers do += / -=
    public event EventHandler<TemperatureChangedEventArgs>? TemperatureChanged;

    public float Current
    {
        get => _current;
        set
        {
            if (_current.Equals(value)) return;
            _current = value;
            // ?.Invoke handles "no subscribers"; the local copy is race-safe
            TemperatureChanged?.Invoke(this, new TemperatureChangedEventArgs(value));
        }
    }
}
```

```csharp
var thermostat = new Thermostat();
void Handler(object? sender, TemperatureChangedEventArgs e)
    => Console.WriteLine($"Heater reacts to {e.Celsius:0.0}C");

thermostat.TemperatureChanged += Handler;   // Attach
thermostat.Current = 19.0f;                 // Heater reacts to 19.0C
thermostat.TemperatureChanged -= Handler;   // Detach (prevents the lapsed-listener leak)
thermostat.Current = 25.0f;                 // (no output)
```

### 4. Idiomatic .NET: `INotifyPropertyChanged` for data binding

`INotifyPropertyChanged` is the Observer specialization the BCL/UI stacks (WPF, WinUI, MAUI,
Blazor) bind to. Raising `PropertyChanged` with the changed property name notifies bound views
automatically. `ObservableCollection<T>` does the same for add/remove via `INotifyCollectionChanged`.

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;

public sealed class PersonViewModel : INotifyPropertyChanged
{
    private string _name = "";
    public event PropertyChangedEventHandler? PropertyChanged;

    public string Name
    {
        get => _name;
        set
        {
            if (_name == value) return;
            _name = value;
            OnPropertyChanged();             // [CallerMemberName] supplies "Name"
        }
    }

    private void OnPropertyChanged([CallerMemberName] string? propertyName = null) =>
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

### 5. Idiomatic .NET: `IObservable<T>` / `IObserver<T>` (Reactive)

For a *stream* of pushed values over time, .NET defines `IObservable<T>` (the Subject) and
`IObserver<T>` (the Observer) in the BCL. `Subscribe` returns an `IDisposable` — disposing it
unsubscribes, which is how the pattern bakes in detach. With System.Reactive (Rx) you compose
streams with `Where`, `Select`, `Throttle`, etc.

```csharp
// IObserver<T> contract: OnNext (value), OnError (terminal failure), OnCompleted (terminal end).
public sealed class PrintObserver : IObserver<decimal>
{
    public void OnNext(decimal price) => Console.WriteLine($"Price: {price:0.00}");
    public void OnError(Exception error) => Console.WriteLine($"Error: {error.Message}");
    public void OnCompleted() => Console.WriteLine("Stream completed.");
}

// A minimal hand-rolled IObservable<T> (Rx's Subject<T> does this for you).
public sealed class PriceFeed : IObservable<decimal>
{
    private readonly List<IObserver<decimal>> _observers = [];

    public IDisposable Subscribe(IObserver<decimal> observer)
    {
        _observers.Add(observer);
        return new Unsubscriber(_observers, observer);   // dispose => detach
    }

    public void Publish(decimal price)
    {
        foreach (var o in _observers.ToArray()) o.OnNext(price);
    }

    private sealed class Unsubscriber(List<IObserver<decimal>> observers, IObserver<decimal> observer)
        : IDisposable
    {
        public void Dispose() => observers.Remove(observer);
    }
}
```

```csharp
var feed = new PriceFeed();
using (feed.Subscribe(new PrintObserver()))   // using => auto-unsubscribe at scope end
{
    feed.Publish(10.0m);   // Price: 10.00
    feed.Publish(10.5m);   // Price: 10.50
}
feed.Publish(99.0m);       // (no output: subscription disposed)
```

### 6. Avoiding the lapsed-listener leak with `IDisposable`

The classic Observer bug is the **lapsed listener**: a long-lived subject keeps a reference to
a short-lived observer that forgot to detach, so the GC can never collect the observer (and
its graph). Always pair subscribe with unsubscribe. The idiomatic remedy is to return an
`IDisposable` from subscription and dispose it (often with `using`).

```csharp
// NEVER: subscribe and walk away — subject pins the handler forever.
// publisher.DataReceived += observer.Handle;   // and no matching -=

// PREFER: own the subscription lifetime; dispose detaches.
public sealed class Worker(PriceFeed feed) : IDisposable
{
    private readonly IDisposable _subscription = feed.Subscribe(new PrintObserver());
    public void Dispose() => _subscription.Dispose();   // unsubscribe on teardown
}
```

For `event`s, keep the handler in a field and `-=` the SAME delegate instance in `Dispose`;
detaching a different lambda instance silently does nothing.

## .NET in the wild

- **C# `event` + `EventHandler`/`EventHandler<T>`**: the language-level Observer. The delegate
  invocation list is the observer list; `+=`/`-=` are attach/detach. Used everywhere (`Button.Click`,
  `AppDomain.ProcessExit`, `Timer.Elapsed`).
- **`INotifyPropertyChanged` / `INotifyCollectionChanged` / `ObservableCollection<T>`**: the
  Observer contracts that WPF, WinUI, .NET MAUI, and Blazor data binding subscribe to so views
  refresh when models change.
- **`IObservable<T>` / `IObserver<T>`**: BCL Observer interfaces (`System`). `Subscribe` returns
  an `IDisposable`. `System.Reactive` (Rx.NET) builds composable push streams on them; ASP.NET
  Core and EF Core expose diagnostics via `DiagnosticListener` (an `IObservable`).
- **`IProgress<T>` / `Progress<T>`**: Observer for progress reporting — a long-running operation
  calls `Report(value)` and `Progress<T>` raises `ProgressChanged` (and marshals to the captured
  `SynchronizationContext`, e.g. the UI thread).

## Anti-patterns (summary)

- NEVER subscribe without a matching unsubscribe on a long-lived subject — that is the
  lapsed-listener memory leak; own the subscription as an `IDisposable` and dispose it.
- NEVER `-=` a different lambda instance than you `+=`'d — delegate equality fails and the
  handler stays attached; store the handler in a field.
- NEVER iterate the live observer/handler list while observers may detach during notification —
  snapshot with `ToArray()` first.
- NEVER let one throwing observer abort `Notify` for the rest — isolate or aggregate exceptions
  so one bad listener does not starve the others.
- NEVER use in-process Observer for cross-process, durable, or transactional delivery — that is
  a message bus's job; Observer is best-effort and in-memory.
- NEVER hand-roll an observer list when a C# `event` or `IObservable<T>` fits — you lose
  thread-safe add/remove and standard tooling.
- NEVER notify synchronously on a hot path with heavy observers — consider async dispatch or Rx
  to avoid blocking the subject.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-behavioral-mediator` — centralizes many-to-many communication through a hub;
  Observer is the one-to-many notification primitive a mediator often uses internally.
- `dotnet-pattern-behavioral-command` — notifications often carry or trigger commands; an event
  handler frequently executes a command in response.
- `dotnet-pattern-core-overview` — the catalog and how the behavioral patterns relate.

## Sources

- DotNetTutorials, Observer Design Pattern in C#:
  https://dotnettutorials.net/lesson/observer-design-pattern/
- Microsoft Learn, Observer design pattern (`IObservable<T>`/`IObserver<T>`):
  https://learn.microsoft.com/dotnet/standard/events/observer-design-pattern
- Microsoft Learn, Handle and raise events:
  https://learn.microsoft.com/dotnet/standard/events/
- Microsoft Learn, `System.ComponentModel.INotifyPropertyChanged`:
  https://learn.microsoft.com/dotnet/api/system.componentmodel.inotifypropertychanged
- Microsoft Learn, `System.IObservable<T>`:
  https://learn.microsoft.com/dotnet/api/system.iobservable-1
- Microsoft Learn, `System.IProgress<T>`:
  https://learn.microsoft.com/dotnet/api/system.iprogress-1

Verified 2026-06-20.
