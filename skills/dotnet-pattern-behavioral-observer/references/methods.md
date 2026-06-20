# Observer: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role             | Responsibility                                                                                       |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| Subject          | Knows its observers and provides registration. Any number of observers may observe a subject. In C#: an `interface` with `Attach`/`Detach`/`Notify`, OR a type exposing an `event` / `IObservable<T>`. |
| Observer         | Defines the updating interface for objects that must be notified of a subject's change. In C#: `interface IObserver { void Update(...); }`, OR an `EventHandler<T>` delegate, OR `IObserver<T>`. |
| ConcreteSubject  | Stores the state of interest to ConcreteObservers; sends a notification when its state changes. A `sealed class`. |
| ConcreteObserver | Holds a reference to a ConcreteSubject (or receives data), implements `Update`, and keeps its state consistent with the subject's. A `sealed class`. |
| Subscription     | The link created at registration. Idiomatic .NET returns it as an `IDisposable`; disposing detaches the observer and prevents the lapsed-listener leak. |

The Subject does not know the concrete types of its observers — only that they satisfy the
observer contract. This decoupling is the point: subject and observers vary independently.

## Text UML / ASCII class diagram

```
        +----------------------------+           +--------------------------+
        |        <<interface>>       | observers |       <<interface>>      |
        |          Subject           |<>-------->|         Observer         |
        +----------------------------+   0..*    +--------------------------+
        | + Attach(Observer)         |           | + Update()               |
        | + Detach(Observer)         |           +-------------+------------+
        | + Notify()                 |                         ^ implements
        +-------------+--------------+                         |
                      ^ implements                +------------+-------------+
                      |                            |     ConcreteObserver     |
        +-------------+--------------+             +--------------------------+
        |       ConcreteSubject      | subject     | - observerState          |
        +----------------------------+<------------| + Update() {             |
        | - state                    |             |    observerState =       |
        | + GetState() / SetState()  |             |      subject.GetState(); |  (pull)
        | + Notify() {               |             |   }                      |
        |    foreach o: o.Update();  |             +--------------------------+
        |   }                        |
        +----------------------------+

  SetState() -> Notify() -> for each Observer: Update()  (push passes data in Update(data))
```

## Notification flow (sequence)

```
 client            ConcreteSubject            ConcreteObserver(s)
   |  SetState(v)        |                            |
   |------------------->| state = v                   |
   |                    | Notify()                    |
   |                    |---- Update(v) ------------->|  (push: data sent)
   |                    |                             | react / or pull: subject.GetState()
   |                    |<--------- return -----------|
   |<-------------------|                             |
```

## API surface and framework hooks

| Hook / type                    | Signature / form                                                              | Role it plays      |
| ------------------------------ | ---------------------------------------------------------------------------- | ------------------ |
| Classic observer contract      | `interface IObserver { void Update(T data); }`                               | Observer           |
| Classic subject contract       | `interface ISubject { void Attach(IObserver o); void Detach(IObserver o); void Notify(); }` | Subject |
| C# event declaration           | `public event EventHandler<TEventArgs>? Changed;`                            | Subject surface    |
| Raise event (race-safe)        | `Changed?.Invoke(this, args);`                                               | Notify             |
| Attach / detach                | `subject.Changed += handler; subject.Changed -= handler;`                    | Attach / Detach    |
| Property-change notification   | `interface INotifyPropertyChanged { event PropertyChangedEventHandler? PropertyChanged; }` | Subject (binding) |
| Collection-change notification | `INotifyCollectionChanged` / `ObservableCollection<T>`                        | Subject (binding)  |
| Push stream source             | `interface IObservable<out T> { IDisposable Subscribe(IObserver<T> observer); }` | Subject (Rx)   |
| Push stream sink               | `interface IObserver<in T> { void OnNext(T value); void OnError(Exception e); void OnCompleted(); }` | Observer (Rx) |
| Progress reporting             | `interface IProgress<in T> { void Report(T value); }` / `Progress<T>`        | Subject (progress) |

### `IObservable<T>` / `IObserver<T>` (BCL, namespace `System`)

These are the .NET-canonical Observer interfaces. `Subscribe` returns an `IDisposable` so the
caller controls the subscription lifetime; the three observer methods model a grammar of
`OnNext* (OnError | OnCompleted)?` — zero-or-more values, then at most one terminal signal.

```csharp
namespace System
{
    public interface IObservable<out T>
    {
        IDisposable Subscribe(IObserver<T> observer);
    }

    public interface IObserver<in T>
    {
        void OnNext(T value);          // a new value was produced
        void OnError(Exception error); // terminal: the stream failed
        void OnCompleted();            // terminal: the stream ended normally
    }
}
```

### `EventHandler<T>` and `EventArgs`

```csharp
namespace System
{
    public delegate void EventHandler<TEventArgs>(object? sender, TEventArgs e);

    public class EventArgs
    {
        public static readonly EventArgs Empty;
    }
}
```

Convention: event signature is `(object? sender, TEventArgs e)`; custom payloads derive from
`EventArgs`; the event name is a verb in past tense for "already happened" (`Changed`) or
present for "about to happen" (`Closing`).

### `INotifyPropertyChanged` (namespace `System.ComponentModel`)

```csharp
namespace System.ComponentModel
{
    public interface INotifyPropertyChanged
    {
        event PropertyChangedEventHandler? PropertyChanged;
    }

    public delegate void PropertyChangedEventHandler(object? sender, PropertyChangedEventArgs e);

    public class PropertyChangedEventArgs(string? propertyName) : EventArgs
    {
        public virtual string? PropertyName { get; } = propertyName;
    }
}
```

### `IProgress<T>` / `Progress<T>` (namespace `System`)

```csharp
namespace System
{
    public interface IProgress<in T> { void Report(T value); }

    public class Progress<T> : IProgress<T>
    {
        public Progress();
        public Progress(Action<T> handler);
        public event EventHandler<T>? ProgressChanged;  // raised on the captured context
    }
}
```

## Consequences (benefits and liabilities)

| Benefits                                                                  | Liabilities                                                                 |
| ------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Loose coupling: subject knows only the observer contract, not concrete types | Lapsed-listener leak: subject pins observers that never unsubscribe        |
| Observers attach/detach dynamically at runtime                            | Unexpected update cascades: one change can trigger a chain of notifications |
| Supports broadcast (one-to-many) without the source enumerating types     | Notification order is usually unspecified — do not rely on it              |
| Idiomatic .NET forms give thread-safe add/remove and rich composition (Rx) | A throwing observer can abort `Notify` for the rest if not isolated        |
| Models values changing over time as composable streams (`IObservable<T>`) | Debugging is harder: control flow jumps across decoupled handlers          |

## Relationship to other patterns

- **Mediator**: a mediator centralizes complex many-to-many communication; Observer is the
  one-to-many broadcast primitive. A mediator may use Observer internally to publish events.
- **Command**: an event handler frequently invokes a Command in response to a notification; the
  notification says *what happened*, the command says *what to do*.
- **Chain of Responsibility / middleware**: also forwards along a chain, but each link may stop;
  Observer broadcasts to all observers without a single handler "consuming" the event.
- **Publish-subscribe message bus**: the cross-process, durable generalization of Observer;
  Observer is its in-process, best-effort, in-memory counterpart.
- **Singleton**: an application-wide event aggregator/subject is often a Singleton (or DI
  singleton), but that is an orthogonal lifetime choice.

## Sources

- DotNetTutorials, Observer Design Pattern in C#:
  https://dotnettutorials.net/lesson/observer-design-pattern/
- Microsoft Learn, Observer design pattern (`IObservable<T>`/`IObserver<T>`):
  https://learn.microsoft.com/dotnet/standard/events/observer-design-pattern
- Microsoft Learn, Handle and raise events:
  https://learn.microsoft.com/dotnet/standard/events/
- Microsoft Learn, `System.IObservable<T>`:
  https://learn.microsoft.com/dotnet/api/system.iobservable-1
- Microsoft Learn, `System.IObserver<T>`:
  https://learn.microsoft.com/dotnet/api/system.iobserver-1
- Microsoft Learn, `System.ComponentModel.INotifyPropertyChanged`:
  https://learn.microsoft.com/dotnet/api/system.componentmodel.inotifypropertychanged
- Microsoft Learn, `System.IProgress<T>`:
  https://learn.microsoft.com/dotnet/api/system.iprogress-1

Verified 2026-06-20.
