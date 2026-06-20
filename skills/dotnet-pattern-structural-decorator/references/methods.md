# Decorator: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role               | Responsibility                                                                                  |
| ------------------ | ----------------------------------------------------------------------------------------------- |
| Component          | Declares the interface shared by core objects and decorators, so they are interchangeable. In C#: an `interface` (preferred) or an `abstract` class. |
| ConcreteComponent  | The object to which extra responsibilities can be attached; provides the base behavior. A `sealed class`. |
| Decorator          | Maintains a reference to a Component (`inner`) and conforms to the Component interface, forwarding calls to it by default. An `abstract class`. |
| ConcreteDecorator  | Adds responsibilities to the component by overriding the operation and doing work before, after, or around the forwarded call. A `sealed class`. |
| Client             | Composes the wrap stack and depends only on the Component interface, unaware of decoration depth. |

The Decorator base exists so each ConcreteDecorator only writes the *added* behavior and
inherits transparent forwarding. The Client never knows whether it holds a bare
ConcreteComponent or a five-deep wrap — both satisfy the Component contract.

## Text UML / ASCII class diagram

```
            +---------------------------+
            |     <<interface>>         |
            |      Component            |
            +---------------------------+
            | + Operation()             |
            +-------------+-------------+
                          ^ implements
        +-----------------+------------------+
        |                                    |
+-------+-----------+            +-----------+-----------------+
| ConcreteComponent |            |   Decorator (abstract)      |
+-------------------+            +-----------------------------+
| + Operation()     |            | - inner : Component         |
+-------------------+            | + Operation() -> inner.Op() |  forwards
                                 +-------------+---------------+
                                               ^ implements
                                 +-------------+---------------+
                                 |     ConcreteDecorator       |
                                 +-----------------------------+
                                 | + Operation() {             |
                                 |     base.Operation();       |  forward
                                 |     AddedBehavior();        |  augment
                                 |   }                         |
                                 +-----------------------------+

  Client ---> Component   (holds a wrap stack: new DecB(new DecA(new Concrete())))
```

## The wrap chain (runtime object graph)

```
 client ref : Component
      |
      v
 +------------------+     inner    +------------------+   inner   +-------------------+
 | ConcreteDecB     | -----------> | ConcreteDecA     | --------> | ConcreteComponent |
 | (outermost)      |              |                  |           | (core work)       |
 +------------------+              +------------------+           +-------------------+

 Call enters at the outermost decorator and unwinds inward to the core, then results
 propagate back out. Wrap order = call order; for transforming decorators it changes output.
```

## API surface and framework hooks

| Hook / type                       | Signature / form                                                       | Role it plays |
| --------------------------------- | --------------------------------------------------------------------- | ------------- |
| Component interface               | `interface IService { TResult Op(TArg a); }`                          | Component     |
| Decorator base (primary ctor)     | `abstract class Decorator(IService inner) : IService`                 | Decorator     |
| Forwarding default                | `public virtual TResult Op(TArg a) => inner.Op(a);`                   | transparent forward |
| Concrete decorator                | `sealed class LogDecorator(IService inner) : Decorator(inner)`        | ConcreteDecorator |
| Manual DI wrap                    | `services.AddSingleton<IService>(sp => new Dec(sp.GetRequiredService<Core>()));` | DI composition |
| Scrutor decorate                  | `services.Decorate<IService, Dec>();`                                 | DI composition |
| `System.IO.Stream`                | `Stream(Stream inner)`-style wrapping ctors                          | BCL Decorator |
| `DelegatingHandler`               | `HttpMessageHandler InnerHandler { get; set; }`                      | BCL Decorator |

### `System.IO.Stream` as a Decorator

The abstract `Stream` is the Component. `FileStream`, `MemoryStream`, and `NetworkStream`
are ConcreteComponents (real sinks/sources). `BufferedStream`, `GZipStream`, `CryptoStream`,
and `DeflateStream` are decorators: each takes an inner `Stream` and adds buffering,
compression, or encryption while still being a `Stream`.

```csharp
namespace System.IO
{
    public abstract class Stream : IDisposable, IAsyncDisposable
    {
        public abstract int Read(byte[] buffer, int offset, int count);
        public abstract void Write(byte[] buffer, int offset, int count);
        // ...
    }

    public sealed class BufferedStream : Stream
    {
        public BufferedStream(Stream stream, int bufferSize) { /* wraps stream */ }
        // forwards Read/Write through an internal buffer
    }
}
```

```csharp
namespace System.Security.Cryptography
{
    public sealed class CryptoStream : Stream
    {
        public CryptoStream(Stream stream, ICryptoTransform transform, CryptoStreamMode mode);
        // transforms bytes on the way through to the inner stream
    }
}
```

### Scrutor `Decorate`

Scrutor extends `IServiceCollection`; `Decorate<TService, TDecorator>()` re-registers
`TService` so resolving it yields `new TDecorator(previousRegistration)`. Calls compose, and
the most recently registered decorator becomes the outermost wrapper.

```csharp
// signature (Scrutor)
public static IServiceCollection Decorate<TService, TDecorator>(this IServiceCollection services)
    where TDecorator : TService;
```

## Consequences (benefits and liabilities)

| Benefits                                                              | Liabilities                                                              |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Adds/removes responsibilities at runtime, per instance                | Many small look-alike classes can make the design harder to grasp       |
| Avoids the subclass explosion of feature combinations                 | A decorator and its component are not identical (`ReferenceEquals` fails) |
| Keeps the same interface — clients stay decoupled and transparent     | Long wrap chains are hard to debug; stack traces are deep               |
| Composes features in any order; supports conditional layering         | Order-sensitive transforming decorators are easy to wire backwards      |
| Single-responsibility per decorator (one concern each)                | Forgetting to forward to `inner` silently drops core behavior           |

## Relationship to other patterns

- **Proxy**: identical wrapper shape and same interface, but Proxy controls *access* to the
  subject (lazy, remote, protection, cache-as-stand-in) rather than adding responsibilities.
- **Adapter**: also wraps one object, but *changes* the interface; Decorator deliberately
  keeps it identical.
- **Composite**: Decorator is a degenerate Composite with exactly one child and added
  behavior; both recurse over a tree/chain of Components.
- **Chain of Responsibility**: a chain of wrappers where each link may *stop* the call;
  Decorator always forwards (transparency) while CoR may short-circuit. ASP.NET Core
  middleware blends both.
- **Strategy**: changes the *guts* of an object via a plugged-in algorithm; Decorator changes
  the *skin* around it without touching the object's internals.

## Sources

- DotNetTutorials, Decorator Design Pattern in C#:
  https://dotnettutorials.net/lesson/decorator-design-pattern/
- Microsoft Learn, `System.IO.Stream`:
  https://learn.microsoft.com/dotnet/api/system.io.stream
- Microsoft Learn, `System.IO.BufferedStream`:
  https://learn.microsoft.com/dotnet/api/system.io.bufferedstream
- Microsoft Learn, `System.Security.Cryptography.CryptoStream`:
  https://learn.microsoft.com/dotnet/api/system.security.cryptography.cryptostream
- Microsoft Learn, `System.Net.Http.DelegatingHandler`:
  https://learn.microsoft.com/dotnet/api/system.net.http.delegatinghandler
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
