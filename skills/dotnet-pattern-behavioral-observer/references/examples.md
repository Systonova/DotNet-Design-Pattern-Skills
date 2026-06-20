# Observer: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.
Examples 1-4 use only the BCL — no NuGet packages required.

## Example 1: Classic GoF Observer (push model) — weather station

Demonstrates Subject/Observer/ConcreteSubject/ConcreteObserver, `Attach`/`Detach`/`Notify`,
and the **push** model (the changed value is passed into `Update`).

```csharp
namespace ObserverDemo.ClassicPush;

// Observer: push contract — the data comes in the call.
public interface IWeatherObserver
{
    void Update(float temperatureC, float humidity);
}

// Subject: registration contract.
public interface IWeatherSubject
{
    void Attach(IWeatherObserver observer);
    void Detach(IWeatherObserver observer);
    void Notify();
}

// ConcreteSubject.
public sealed class WeatherStation : IWeatherSubject
{
    private readonly List<IWeatherObserver> _observers = [];
    private float _temperatureC;
    private float _humidity;

    public void Attach(IWeatherObserver observer) => _observers.Add(observer);
    public void Detach(IWeatherObserver observer) => _observers.Remove(observer);

    public void SetMeasurements(float temperatureC, float humidity)
    {
        _temperatureC = temperatureC;
        _humidity = humidity;
        Notify();
    }

    public void Notify()
    {
        // snapshot: an observer may Detach inside Update
        foreach (var observer in _observers.ToArray())
            observer.Update(_temperatureC, _humidity);
    }
}

// ConcreteObservers.
public sealed class CurrentConditionsDisplay(string name) : IWeatherObserver
{
    public void Update(float temperatureC, float humidity) =>
        Console.WriteLine($"{name}: {temperatureC:0.0}C / {humidity:0}% humidity");
}

public sealed class HeatAlert : IWeatherObserver
{
    public void Update(float temperatureC, float humidity)
    {
        if (temperatureC >= 30f)
            Console.WriteLine($"HeatAlert: WARNING {temperatureC:0.0}C");
    }
}

public static class Program
{
    public static void Main()
    {
        var station = new WeatherStation();
        var phone = new CurrentConditionsDisplay("Phone");
        var alert = new HeatAlert();

        station.Attach(phone);
        station.Attach(alert);

        station.SetMeasurements(22.0f, 55f);
        station.SetMeasurements(31.5f, 40f);

        station.Detach(phone);            // phone stops observing
        station.SetMeasurements(33.0f, 35f);
    }
}

// Expected output:
// Phone: 22.0C / 55% humidity
// Phone: 31.5C / 40% humidity
// HeatAlert: WARNING 31.5C
// HeatAlert: WARNING 33.0C
```

## Example 2: Pull model + idiomatic C# `event` side by side — stock ticker

Demonstrates the **pull** model (subject passes itself; observers read what they need) and the
idiomatic `event`/`EventHandler<T>` form, including detaching the SAME handler instance to
avoid the lapsed-listener leak.

```csharp
namespace ObserverDemo.PullAndEvents;

// ---- Pull-model classic Observer ----
public interface IQuoteObserver { void Update(StockTicker source); }

public sealed class StockTicker
{
    private readonly List<IQuoteObserver> _observers = [];
    public string Symbol { get; }
    public decimal Price { get; private set; }
    public long Volume { get; private set; }

    public StockTicker(string symbol) => Symbol = symbol;

    public void Attach(IQuoteObserver o) => _observers.Add(o);
    public void Detach(IQuoteObserver o) => _observers.Remove(o);

    public void SetQuote(decimal price, long volume)
    {
        Price = price; Volume = volume;
        foreach (var o in _observers.ToArray()) o.Update(this); // pull: hand over source
    }
}

public sealed class PriceWatcher : IQuoteObserver
{
    public void Update(StockTicker s) => Console.WriteLine($"[pull] {s.Symbol} price={s.Price:0.00}");
}

public sealed class VolumeWatcher : IQuoteObserver
{
    public void Update(StockTicker s) => Console.WriteLine($"[pull] {s.Symbol} volume={s.Volume:n0}");
}

// ---- Idiomatic event-based Subject ----
public sealed class QuoteEventArgs(decimal price, long volume) : EventArgs
{
    public decimal Price { get; } = price;
    public long Volume { get; } = volume;
}

public sealed class EventTicker(string symbol)
{
    public string Symbol { get; } = symbol;
    public event EventHandler<QuoteEventArgs>? QuoteChanged;

    public void SetQuote(decimal price, long volume) =>
        QuoteChanged?.Invoke(this, new QuoteEventArgs(price, volume));
}

public static class Program
{
    public static void Main()
    {
        // Pull-model demo
        var ticker = new StockTicker("MSFT");
        ticker.Attach(new PriceWatcher());
        ticker.Attach(new VolumeWatcher());
        ticker.SetQuote(415.20m, 1_200_000);

        // Event-based demo
        var ev = new EventTicker("AAPL");
        void OnQuote(object? sender, QuoteEventArgs e)
            => Console.WriteLine($"[event] {((EventTicker)sender!).Symbol} price={e.Price:0.00}");

        ev.QuoteChanged += OnQuote;        // Attach
        ev.SetQuote(228.10m, 900_000);
        ev.QuoteChanged -= OnQuote;        // Detach SAME instance -> no leak
        ev.SetQuote(230.00m, 950_000);     // no handler -> no output
    }
}

// Expected output:
// [pull] MSFT price=415.20
// [pull] MSFT volume=1,200,000
// [event] AAPL price=228.10
```

## Example 3: `IObservable<T>` / `IObserver<T>` with `IDisposable` unsubscribe

Demonstrates the BCL Reactive interfaces: a stream source, the `OnNext`/`OnError`/`OnCompleted`
grammar, and disposing the subscription (`using`) to unsubscribe — the built-in cure for the
lapsed listener.

```csharp
namespace ObserverDemo.Reactive;

// Subject: a push stream of sensor readings.
public sealed class SensorStream : IObservable<int>
{
    private readonly List<IObserver<int>> _observers = [];

    public IDisposable Subscribe(IObserver<int> observer)
    {
        if (!_observers.Contains(observer)) _observers.Add(observer);
        return new Unsubscriber(_observers, observer);
    }

    public void Emit(int reading)
    {
        foreach (var o in _observers.ToArray()) o.OnNext(reading);
    }

    public void Complete()
    {
        foreach (var o in _observers.ToArray()) o.OnCompleted();
        _observers.Clear();
    }

    private sealed class Unsubscriber(List<IObserver<int>> observers, IObserver<int> observer)
        : IDisposable
    {
        public void Dispose() => observers.Remove(observer);
    }
}

// Observer: prints readings, warns on completion.
public sealed class ConsoleSensorObserver(string name) : IObserver<int>
{
    public void OnNext(int value) => Console.WriteLine($"{name}: {value}");
    public void OnError(Exception error) => Console.WriteLine($"{name}: error {error.Message}");
    public void OnCompleted() => Console.WriteLine($"{name}: done");
}

public static class Program
{
    public static void Main()
    {
        var stream = new SensorStream();

        using (stream.Subscribe(new ConsoleSensorObserver("A")))
        {
            stream.Emit(10);
            stream.Emit(20);
        } // subscription A disposed here -> auto-unsubscribe

        stream.Emit(30);  // A no longer subscribed -> no output

        var b = new ConsoleSensorObserver("B");
        using var sub = stream.Subscribe(b);
        stream.Emit(40);
        stream.Complete();
    }
}

// Expected output:
// A: 10
// A: 20
// B: 40
// B: done
```

## Example 4: `INotifyPropertyChanged` + `IProgress<T>` — model sync and progress

Demonstrates the two specialized .NET Observer forms: `INotifyPropertyChanged` (data-binding
notification used by WPF/MAUI/Blazor) and `IProgress<T>` (Observer for progress reporting).

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace ObserverDemo.NotifyAndProgress;

public sealed class CounterModel : INotifyPropertyChanged
{
    private int _count;
    public event PropertyChangedEventHandler? PropertyChanged;

    public int Count
    {
        get => _count;
        set
        {
            if (_count == value) return;
            _count = value;
            OnPropertyChanged();            // CallerMemberName supplies "Count"
        }
    }

    private void OnPropertyChanged([CallerMemberName] string? propertyName = null) =>
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}

public static class Program
{
    public static void Main()
    {
        // INotifyPropertyChanged: a "view" observes the model.
        var model = new CounterModel();
        model.PropertyChanged += (sender, e) =>
            Console.WriteLine($"View: {e.PropertyName} = {((CounterModel)sender!).Count}");

        model.Count = 1;
        model.Count = 1;   // unchanged -> no notification
        model.Count = 2;

        // IProgress<T>: a long task reports progress to an observer (the handler).
        IProgress<int> progress = new Progress<int>(percent =>
            Console.WriteLine($"Progress: {percent}%"));

        // Progress<T> raises on the captured context; on a console app with no
        // SynchronizationContext it dispatches on the thread pool, so flush deterministically.
        RunWork(progress);
        Thread.Sleep(100);   // give pooled callbacks time to print before exit
    }

    private static void RunWork(IProgress<int> progress)
    {
        for (var i = 1; i <= 3; i++) progress.Report(i * 33);
    }
}

// Expected output (Progress lines may interleave but each appears once):
// View: Count = 1
// View: Count = 2
// Progress: 33%
// Progress: 66%
// Progress: 99%
```

## Sources

- DotNetTutorials, Observer Design Pattern in C#:
  https://dotnettutorials.net/lesson/observer-design-pattern/
- Microsoft Learn, Observer design pattern (`IObservable<T>`/`IObserver<T>`):
  https://learn.microsoft.com/dotnet/standard/events/observer-design-pattern
- Microsoft Learn, How to implement a provider (observer pattern):
  https://learn.microsoft.com/dotnet/standard/events/how-to-implement-a-provider
- Microsoft Learn, Handle and raise events:
  https://learn.microsoft.com/dotnet/standard/events/
- Microsoft Learn, `System.ComponentModel.INotifyPropertyChanged`:
  https://learn.microsoft.com/dotnet/api/system.componentmodel.inotifypropertychanged
- Microsoft Learn, `System.IProgress<T>`:
  https://learn.microsoft.com/dotnet/api/system.iprogress-1

Verified 2026-06-20.
