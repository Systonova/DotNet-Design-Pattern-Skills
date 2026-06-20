# Abstract Factory: Participants, Structure, and API Surface

## Intent

Provide an interface for creating families of related or dependent objects
without specifying their concrete classes. The configured ConcreteFactory
determines the whole family; the Client stays decoupled from concrete products.

## Participants and responsibilities

| Participant | Responsibility |
| --- | --- |
| AbstractFactory | Declares one creation operation per AbstractProduct (`CreateButton`, `CreateCheckbox`). |
| ConcreteFactory | Implements every creation operation to produce products of ONE consistent family. |
| AbstractProduct | Declares the interface for a kind of product (`IButton`). |
| ConcreteProduct | Implements an AbstractProduct and belongs to exactly one family (`WindowsButton`). |
| Client | Uses only AbstractFactory and AbstractProduct interfaces; never references concrete classes. |

## Text UML / ASCII class diagram

```
                 +---------------------+
   Client ─────▶ |   IGuiFactory       |  (AbstractFactory)
                 |  CreateButton()     |
                 |  CreateCheckbox()   |
                 +----------+----------+
                            ▲
              +-------------+--------------+
              |                            |
   +--------------------+      +--------------------+
   | WindowsFactory     |      | MacFactory         |   (ConcreteFactory)
   | CreateButton()     |      | CreateButton()     |
   | CreateCheckbox()   |      | CreateCheckbox()   |
   +---------+----------+      +---------+----------+
             | creates                   | creates
             ▼                           ▼
   +-----------------+          +-----------------+
   | WindowsButton   |          | MacButton       |   (ConcreteProduct : IButton)
   | WindowsCheckbox |          | MacCheckbox     |   (ConcreteProduct : ICheckbox)
   +-----------------+          +-----------------+

   IButton, ICheckbox  ......................... AbstractProduct interfaces
```

Each `CreateXxx` method is one Factory Method; an Abstract Factory groups several
of them behind one interface so a whole family is chosen with a single object.

## Collaborations

- Normally a single ConcreteFactory instance is created at runtime (often a DI
  singleton). It must be configured to match the situation (platform, vendor).
- The ConcreteFactory creates products of its family. To use a different family,
  reconfigure the Client with a different ConcreteFactory.
- AbstractFactory defers product creation to its ConcreteFactory subclasses.

## Consequences (benefits and liabilities)

| Benefit | Liability |
| --- | --- |
| Isolates concrete classes from the Client. | Adding a new product *kind* requires changing the AbstractFactory and every ConcreteFactory. |
| Makes exchanging whole product families trivial (swap one object). | More types and indirection than direct construction. |
| Promotes consistency among products in a family. | Easy to over-apply when only one product exists (should be Factory Method). |
| The single configuration point is easy to test and mock. | Each new family is a full set of ConcreteProduct classes. |

## Abstract Factory vs Factory Method

| Aspect | Factory Method | Abstract Factory |
| --- | --- | --- |
| Scope | One product. | A family of related products. |
| Mechanism | One method, overridden via inheritance. | Several methods grouped behind one interface, selected via composition. |
| Variation point | Subclass of the creator. | Choice of injected ConcreteFactory object. |
| Relationship | Building block. | Composition of multiple Factory Methods. |

## Relationship to other patterns

- Abstract Factory is often implemented with Factory Methods (one per product),
  or with Prototype (a factory cloning prototype instances).
- A ConcreteFactory is frequently a Singleton (one per application).
- Builder focuses on assembling one complex product step by step; Abstract
  Factory emphasizes families of finished products created in one call.

## BCL / framework API surface

`System.Data.Common.DbProviderFactory` (abstract base = AbstractFactory):

```csharp
namespace System.Data.Common;

public abstract class DbProviderFactory
{
    public virtual DbConnection? CreateConnection();
    public virtual DbCommand? CreateCommand();
    public virtual DbParameter? CreateParameter();
    public virtual DbConnectionStringBuilder? CreateConnectionStringBuilder();
    public virtual DbDataAdapter? CreateDataAdapter();
}
```

`SqlClientFactory.Instance` is a ConcreteFactory; resolution by provider name:

```csharp
// DbProviderFactories acts as a registry/selector of ConcreteFactories.
DbProviderFactory f = DbProviderFactories.GetFactory("Microsoft.Data.SqlClient");
using DbConnection? cn = f.CreateConnection();   // matched family member
using DbCommand? cmd = f.CreateCommand();        // matched family member
```

Microsoft.Extensions.DependencyInjection surface used to host factory families:

```csharp
// Standard registration of an injected abstraction.
IServiceCollection AddSingleton<TService, TImplementation>() where TImplementation : class, TService;
IServiceCollection AddSingleton<TService>(Func<IServiceProvider, TService> factory);

// Keyed services (since .NET 8) for several coexisting families.
IServiceCollection AddKeyedSingleton<TService, TImplementation>(object? serviceKey);
T GetRequiredKeyedService<T>(this IServiceProvider provider, object? serviceKey) where T : notnull;
```

## Sources

- https://dotnettutorials.net/lesson/abstract-factory-design-pattern-csharp/
- https://learn.microsoft.com/dotnet/api/system.data.common.dbproviderfactory
- https://learn.microsoft.com/dotnet/api/system.data.common.dbproviderfactories
- https://learn.microsoft.com/dotnet/api/system.data.sqlclient.sqlclientfactory
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#keyed-services

Verified 2026-06-20.
