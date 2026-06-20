# Interface Segregation Principle: Structure and Framework Surface

## Definition

Clients should not be forced to depend on methods they do not use. Many client-specific (role) interfaces are better than one general-purpose (fat) interface. ISP is the interface-level expression of the Single Responsibility Principle: an interface should have one cohesive reason to exist.

## Participant roles and responsibilities

| Role             | Responsibility                                                                 | Notes for C#/.NET                                                        |
| ---------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| Fat interface    | (The smell) Bundles members from several capabilities into one contract.       | A large `interface`; implementers stub members they can't honor.        |
| Role interface   | Declares the members of exactly one capability / client need.                  | A small `interface` (often 1-3 members), e.g. `IPrinter`.               |
| Implementer      | Implements only the role interfaces matching its real capabilities.            | `class : IPrinter` or `class : IPrinter, IScanner` — never empty stubs. |
| Client           | Depends on the narrowest role interface it actually calls.                     | Constructor parameter typed to the role, resolved via DI.               |
| Composed role    | (Optional) A role that is itself the union of smaller roles, when meaningful.  | `interface ICopier : IScanner, IPrinter { }`.                           |

The defining trait: no implementer is forced to provide a member it cannot meaningfully fulfill, and no client sees members it never calls.

## Text UML / ASCII diagram

```
WRONG — one fat interface; SimplePrinter is forced to fake Scan/Fax:

                 +------------------------+
                 |       IMachine         |
                 +------------------------+
                 | + Print(doc)           |
                 | + Scan(doc)            |
                 | + Fax(doc)             |
                 +-----------+------------+
                             ^  implements (all members forced)
              +--------------+---------------+
              |                              |
     +--------+---------+         +----------+------------+
     | SimplePrinter    |         | MultiFunctionMachine  |
     | Print: real      |         | Print/Scan/Fax: real  |
     | Scan: THROWS     |         +-----------------------+
     | Fax:  THROWS     |
     +------------------+

RIGHT — split into role interfaces; each type implements only what it supports:

   +-----------+   +-----------+   +-----------+
   | IPrinter  |   | IScanner  |   |   IFax    |
   +-----------+   +-----------+   +-----------+
   | +Print    |   | +Scan     |   | +Fax      |
   +-----+-----+   +-----+-----+   +-----+-----+
         ^               ^               ^
         |               |               |
   +-----+--------+   (MultiFunctionMachine implements all three)
   | SimplePrinter|   +----------------------------------------+
   +--------------+   | MultiFunctionMachine : IPrinter,       |
                      |                        IScanner, IFax  |
                      +----------------------------------------+
```

## Consequences (benefits and liabilities)

| Benefits                                                                  | Liabilities                                                                  |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Implementers never stub members they can't honor (no runtime throws).     | More interface types to name, organize, and discover.                        |
| Clients depend only on what they use; changes ripple less.                | Over-segmentation fragments cohesive contracts into noise.                   |
| Test doubles stub a few members, not dozens.                              | A client needing several roles must compose them (more constructor params).  |
| Removes a class of LSP violations (throwing/no-op overrides).             | Composed role interfaces can re-introduce fatness if widened over time.      |
| Smaller interfaces are easier to evolve and to apply DIP against.         | Splitting an established fat interface is a breaking change to implementers. |

## Relationship to other principles and patterns

- **SRP (Single Responsibility)**: ISP is SRP applied to interfaces. A fat interface has several reasons to change; splitting it gives each role one reason.
- **LSP (Liskov Substitution)**: a fat interface forces implementers to write `throw new NotSupportedException()` for members they can't honor, which violates the base contract — an LSP break. ISP removes the cause by not putting the member on the interface in the first place.
- **DIP (Dependency Inversion)**: clients depend on abstractions; ISP ensures those abstractions are narrow role interfaces, so the dependency is precise and easy to substitute.
- **OCP (Open/Closed)**: small role interfaces are easier to extend with new implementers without touching existing clients.
- **Adapter pattern**: when a client needs a narrow role but only a fat type is available, an adapter can expose just the role interface.
- **Strategy / DI**: role interfaces are exactly the small abstractions injected as strategies and registered in the container.

## ISP variants in this skill (coverage map)

1. The fat-interface smell with throwing stubs (`IMachine` -> `SimplePrinter` throws).
2. The fix: split into `IPrinter` / `IScanner` / `IFax` role interfaces.
3. Clients depending on the narrowest role they need.
4. Composing role interfaces (constructor composition and composed `ICopier`).
5. Splitting a fat `IRepository<T>` into `IReadRepository<T>` / `IWriteRepository<T>`.
6. Default interface methods caveat — not a substitute for splitting.

## Framework / BCL API surface that embodies ISP

### Segregated collection interfaces (the canonical .NET ISP ladder)

```csharp
namespace System.Collections.Generic
{
    public interface IEnumerable<out T> : IEnumerable
    {
        IEnumerator<T> GetEnumerator();                  // iterate only
    }

    public interface IReadOnlyCollection<out T> : IEnumerable<T>
    {
        int Count { get; }                               // + size
    }

    public interface IReadOnlyList<out T> : IReadOnlyCollection<T>
    {
        T this[int index] { get; }                       // + random read access
    }

    public interface ICollection<T> : IEnumerable<T>
    {
        int Count { get; }
        bool IsReadOnly { get; }
        void Add(T item);                                // + mutation
        bool Remove(T item);
        void Clear();
        bool Contains(T item);
        void CopyTo(T[] array, int arrayIndex);
    }

    public interface IList<T> : ICollection<T>
    {
        T this[int index] { get; set; }                  // + indexed mutation
        int IndexOf(T item);
        void Insert(int index, T item);
        void RemoveAt(int index);
    }
}
```

A method that needs only to iterate should accept `IEnumerable<T>`; one that needs the count but not mutation should accept `IReadOnlyCollection<T>`. Asking for `IList<T>` when you only iterate is the ISP violation.

### DI: resolution vs scope creation are separate roles

```csharp
namespace System
{
    public interface IServiceProvider
    {
        object? GetService(Type serviceType);            // resolve a service
    }
}

namespace Microsoft.Extensions.DependencyInjection
{
    public interface IServiceScopeFactory
    {
        IServiceScope CreateScope();                     // create a DI scope — a different role
    }
}
```

### ASP.NET Core filter roles (split lifecycle hooks)

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters
{
    public interface IActionFilter : IFilterMetadata
    {
        void OnActionExecuting(ActionExecutingContext context);
        void OnActionExecuted(ActionExecutedContext context);
    }

    public interface IResultFilter : IFilterMetadata
    {
        void OnResultExecuting(ResultExecutingContext context);
        void OnResultExecuted(ResultExecutedContext context);
    }

    public interface IExceptionFilter : IFilterMetadata
    {
        void OnException(ExceptionContext context);      // implement only the stage you need
    }
}
```

## Sources

- https://dotnettutorials.net/lesson/interface-segregation-principle/
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlycollection-1
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ilist-1
- https://learn.microsoft.com/en-us/dotnet/api/system.iserviceprovider

Verified 2026-06-20.
