# Template Method: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role               | Responsibility                                                                                       |
| ------------------ | --------------------------------------------------------------------------------------------------- |
| AbstractClass      | Defines the template method plus the abstract primitive operations and the optional hook methods. An `abstract class`. |
| Template method    | A concrete, non-`virtual` method that implements the algorithm by invoking the primitive operations and hooks in a fixed order. It is the single entry point and MUST NOT be overridden. |
| Primitive operation| A `protected abstract` method representing a mandatory "hole" in the algorithm; every ConcreteClass MUST implement it. |
| Hook method        | A `protected virtual` method with a sensible default body; a ConcreteClass MAY override it to influence the algorithm at a defined point. |
| ConcreteClass      | Implements the primitive operations (and optionally overrides hooks) to carry out subclass-specific steps. A `sealed class`. Never overrides the template method. |

The template method is the inversion-of-control hinge: it owns the algorithm's structure and
"calls down" into the subclass's steps. The subclass supplies *what* each step does; the base
class decides *when* and *in what order* the steps run.

## Text UML / ASCII class diagram

```
                 +-------------------------------------+
                 |          AbstractClass              |
                 +-------------------------------------+
                 | + TemplateMethod()  <-- non-virtual |
                 |   {                                 |
                 |     Step1();        (primitive)     |
                 |     if (Hook()) Step2();            |
                 |     Step3();        (primitive)     |
                 |   }                                 |
                 | # Step1() : abstract                |
                 | # Step3() : abstract                |
                 | # Hook()  : virtual (default true)  |
                 +------------------+------------------+
                                    ^ extends / overrides steps
                 +------------------+------------------+
                 |          ConcreteClass              |
                 +-------------------------------------+
                 | # Step1() { ... }                   |
                 | # Step3() { ... }                   |
                 | # Hook()  { ... }   (optional)      |
                 +-------------------------------------+

  Client ---> AbstractClass ref ---> calls TemplateMethod() only.
```

## Call flow (inversion of control)

```
 client.TemplateMethod()
        |
        v
 AbstractClass.TemplateMethod()   (fixed order lives HERE)
        |  calls down
        +--> ConcreteClass.Step1()        "don't call us,
        +--> AbstractClass.Hook()  -------- we'll call you"
        +--> ConcreteClass.Step3()
        |
        v
 control returns to TemplateMethod, which finishes the algorithm.
```

## API surface and framework hooks

| Hook / type                         | Signature / form                                                       | Role it plays           |
| ----------------------------------- | --------------------------------------------------------------------- | ----------------------- |
| Abstract base                       | `abstract class Processor`                                            | AbstractClass           |
| Template method                     | `public void Process() { ... }` (non-`virtual`)                      | Template method         |
| Primitive operation                 | `protected abstract void ReadData();`                                | Primitive operation     |
| Hook method                         | `protected virtual bool ShouldValidate() => true;`                   | Hook                    |
| Concrete subclass                   | `sealed class CsvProcessor : Processor`                              | ConcreteClass           |
| `Stream.CopyTo`                     | `public void CopyTo(Stream destination)`                            | Template method (BCL)   |
| `Stream.Read` / `Stream.Write`      | `public abstract int Read(byte[] buffer, int offset, int count);`   | Primitive operation (BCL) |
| `BackgroundService.ExecuteAsync`    | `protected abstract Task ExecuteAsync(CancellationToken ct);`        | Primitive operation (BCL) |
| `HttpMessageHandler.SendAsync`      | `protected abstract Task<HttpResponseMessage> SendAsync(...);`        | Primitive operation (BCL) |

### `Stream.CopyTo` as a Template Method

The abstract `Stream` owns the copy loop (the template) and calls the abstract `Read`/`Write`
primitive operations that each concrete stream implements. A subclass changes *how bytes move*,
never the *copy algorithm*.

```csharp
namespace System.IO
{
    public abstract class Stream : IDisposable
    {
        // Template method: fixed copy loop, defined once on the base.
        public void CopyTo(Stream destination)
        {
            byte[] buffer = new byte[81920];
            int read;
            while ((read = Read(buffer, 0, buffer.Length)) != 0)   // primitive operation
                destination.Write(buffer, 0, read);                 // primitive operation
        }

        public abstract int Read(byte[] buffer, int offset, int count);   // subclass fills in
        public abstract void Write(byte[] buffer, int offset, int count); // subclass fills in
    }
}
```

### `BackgroundService` as an async Template Method

```csharp
namespace Microsoft.Extensions.Hosting
{
    public abstract class BackgroundService : IHostedService, IDisposable
    {
        // Template: the host calls StartAsync, which launches ExecuteAsync.
        public virtual Task StartAsync(CancellationToken cancellationToken)
        {
            // ... stores the task returned by ExecuteAsync ...
            return Task.CompletedTask;
        }

        // Primitive operation: YOU implement the long-running work.
        protected abstract Task ExecuteAsync(CancellationToken stoppingToken);
    }
}
```

## Consequences (benefits and liabilities)

| Benefits                                                                 | Liabilities                                                                  |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------- |
| Removes duplication: the shared algorithm lives in exactly one place      | Locks behavior by inheritance — variants are fixed at compile time          |
| Enforces a fixed step order subclasses cannot break                       | Single-inheritance ceiling: a class can extend only one template            |
| Clear extension points (abstract = required, virtual hook = optional)      | Fragile base class: changing the template can break every subclass          |
| Inversion of control — the basis of framework "override this" hooks        | Deep hierarchies become hard to follow; combinations don't compose          |
| Subclasses stay small (only the differing steps)                          | Harder to unit-test a step in isolation than an injected Strategy/delegate  |

## Relationship to other patterns

- **Strategy**: solves the same "vary part of an algorithm" problem with *composition* instead of
  inheritance. Template Method binds the variant per subclass at compile time; Strategy injects a
  swappable object/delegate at runtime. In modern .NET prefer Strategy/delegates for single-step
  variation and testability.
- **Factory Method**: a Factory Method is frequently a *primitive operation* called by a Template
  Method — the template runs the algorithm and calls a subclass factory step to create a product.
- **Command**: a primitive operation can be modeled as a Command object that the template invokes.
- **Hollywood Principle / IoC**: Template Method is the structural root of "don't call us, we'll
  call you" — the engine for framework callbacks and lifecycle hooks across ASP.NET Core and the
  generic host.

## Sources

- DotNetTutorials, Template Method Design Pattern in C#:
  https://dotnettutorials.net/lesson/template-method-design-pattern/
- Microsoft Learn, `System.IO.Stream.CopyTo`:
  https://learn.microsoft.com/dotnet/api/system.io.stream.copyto
- Microsoft Learn, `System.IO.Stream`:
  https://learn.microsoft.com/dotnet/api/system.io.stream
- Microsoft Learn, `Microsoft.Extensions.Hosting.BackgroundService`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.hosting.backgroundservice
- Microsoft Learn, `System.Net.Http.HttpMessageHandler`:
  https://learn.microsoft.com/dotnet/api/system.net.http.httpmessagehandler

Verified 2026-06-20.
