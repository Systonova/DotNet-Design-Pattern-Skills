# Mediator: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role              | Responsibility                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------------- |
| Mediator          | Declares the interface colleagues use to communicate (e.g. `Notify`, `Send`, `Receive`). Knows nothing concrete. |
| ConcreteMediator  | Implements cooperative behavior by coordinating the colleagues. Holds references to every colleague and knows which to drive in response to each message. ALL interaction logic lives here. |
| Colleague         | Each participant knows its mediator and routes all communication that would otherwise go to a peer through the mediator instead. |
| ConcreteColleague | A specific participant. References ONLY the mediator, never sibling colleagues. Sends messages to the mediator and reacts to messages the mediator delivers. |
| Client            | Constructs the mediator, registers colleagues, and starts the interaction.                                  |

The key property: instead of N colleagues each referencing the other N-1 (many-to-many,
O(N^2) links), every colleague references one mediator (many-to-one), and the mediator
references every colleague (one-to-many). The web of links collapses to a hub.

## Text UML / ASCII class diagram

```
           +------------------+
           |   <<interface>>  |
           |     Mediator     |
           |  + Notify(c, ev) |
           +------------------+
                   ^
                   | implements
           +------------------+        knows all
           | ConcreteMediator |--------------------+
           | (coordinates)    |                    |
           +------------------+                    |
              ^   drives   ^                       |
              |            |                       |
   each colleague holds a Mediator reference       |
              |            |                       v
     +-----------+   +-----------+   ...   +-----------+
     | Colleague |   | Colleague |         | Colleague |   <- ConcreteColleagues
     |    A      |   |    B      |         |    C      |      talk ONLY to the mediator,
     +-----------+   +-----------+         +-----------+      NEVER to each other
```

Communication flow for "A wants something to happen to B and C":

```
A.Send(msg) ---> Mediator.Notify(A, msg) ---> Mediator decides ---> B.Receive(...), C.Receive(...)
       (many)              (one)                                            (many)
```

## Idiomatic .NET request/notification API surface (MediatR-shaped)

The modern in-process mediator splits messages into two kinds:

```csharp
// Request: exactly one handler, returns a response.
public interface IRequest<out TResponse>;
public interface IRequestHandler<in TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    Task<TResponse> Handle(TRequest request, CancellationToken cancellationToken);
}

// Notification: zero-to-many handlers, returns nothing.
public interface INotification;
public interface INotificationHandler<in TNotification>
    where TNotification : INotification
{
    Task Handle(TNotification notification, CancellationToken cancellationToken);
}

// The mediator the sender depends on.
public interface IMediator
{
    Task<TResponse> Send<TResponse>(IRequest<TResponse> request, CancellationToken ct = default);
    Task Publish(INotification notification, CancellationToken ct = default);
}
```

| Method     | Cardinality                | Returns          | Pattern role                              |
| ---------- | -------------------------- | ---------------- | ----------------------------------------- |
| `Send`     | one request -> one handler | `Task<TResponse>`| Command/Query dispatch (CQRS)             |
| `Publish`  | one notification -> N handlers | `Task`        | Observer-style fan-out via the mediator   |

Registration is by assembly scan; the container resolves handlers at dispatch time:

```csharp
// MediatR
services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(Program).Assembly));
```

Cross-cutting concerns hook in via the pipeline, NOT inside handlers:

```csharp
public interface IPipelineBehavior<in TRequest, TResponse>
{
    Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct);
}
// e.g. a ValidationBehavior runs FluentValidation before next(), a LoggingBehavior wraps it,
// a TransactionBehavior opens/commits a DbContext transaction around next().
```

This pipeline is the real justification for a mediator over direct service calls: every
request flows through the same composable cross-cutting stages.

## Consequences (benefits and liabilities)

| Benefits                                                              | Liabilities                                                            |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Decouples colleagues: they reference the mediator, not each other     | The ConcreteMediator can become a monolithic god-object                |
| Centralizes interaction logic in one place (easy to find and change)  | That central class can grow hard to maintain as rules accumulate       |
| Replaces many-to-many links with many-to-one (simpler object graph)   | Indirection makes the actual control flow harder to follow at a glance  |
| Colleagues become reusable (no peer dependencies)                     | For simple 1:1 dispatch it is indirection with little payoff            |
| New interaction rules added by editing only the mediator              | A `Send` that maps to one handler is "just a method call" in disguise   |
| With MediatR, cross-cutting behaviors apply uniformly via the pipeline| Assembly-scan registration hides where handlers come from               |

## Relationship to other patterns

- **Observer**: Observer is one-way broadcast — a subject notifies subscribers that do not
  reply, and the subject need not know who they are. Mediator is two-way coordination —
  colleagues send messages that cause the mediator to drive other colleagues. MediatR's
  `Publish` is Observer-style fan-out implemented THROUGH a mediator.
- **Facade**: both centralize, but Facade is one-directional (clients call in; the subsystem
  never calls back) and exists to SIMPLIFY access. Mediator's colleagues call back into it and
  it coordinates them as peers (many-to-many through a hub).
- **Command**: MediatR requests ARE Commands/Queries; the mediator dispatches each Command to
  its handler. The two patterns combine: Command names the action, Mediator routes it.
- **Colleagues vs Observers**: a Mediator and its colleagues can be implemented with the
  Observer pattern (colleagues observe the mediator and vice versa) — but classically the
  mediator holds explicit references and calls colleagues directly.

## Sources

- DotNetTutorials, Mediator Design Pattern in C#:
  https://dotnettutorials.net/lesson/mediator-design-pattern/
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, `IServiceProvider`:
  https://learn.microsoft.com/dotnet/api/system.iserviceprovider
- Microsoft Learn, Logging in .NET (`ILogger`):
  https://learn.microsoft.com/dotnet/core/extensions/logging

Verified 2026-06-20.
