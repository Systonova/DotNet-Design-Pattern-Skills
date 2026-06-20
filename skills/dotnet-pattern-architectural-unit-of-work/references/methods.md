# Unit of Work: Participants, Structure, and Framework API Surface

This reference gives the formal structure of the Unit of Work pattern, the responsibilities
of each participant, the benefits/liabilities, the relationship to sibling patterns, and the
exact EF Core / `System.Transactions` API surface that embodies the pattern in .NET.

## Intent

Maintain a list of objects affected by a business transaction and coordinate the writing out
of changes and the resolution of concurrency problems, committing them as ONE atomic unit
(all changes succeed together or none are applied).

## Participant roles and responsibilities

| Participant            | Responsibility                                                                                  | Idiomatic .NET form                                                  |
| ---------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **IUnitOfWork**        | Declares the repositories taking part in the transaction and a single `SaveChanges`/`Commit`.   | `interface IUnitOfWork` with repository properties + `SaveChangesAsync` |
| **ConcreteUnitOfWork** | Holds ONE `DbContext`, exposes repositories bound to it, forwards commit to `SaveChanges`.       | `sealed class EfUnitOfWork(AppDbContext db) : IUnitOfWork`           |
| **Repository**         | Stages `Add`/`Update`/`Remove` for one aggregate; never commits on its own.                      | `IOrderRepository` over the SHARED `DbContext`                      |
| **Registrar of objects** | Tracks which loaded/new/removed objects are "dirty" and must be written.                       | EF Core change tracker (`db.ChangeTracker.Entries()`)               |
| **Commit operation**   | Writes the whole change set inside one database transaction; resolves concurrency.               | `DbContext.SaveChanges()` / `SaveChangesAsync()`                    |
| **Explicit transaction** | Spans multiple `SaveChanges` calls or resources under one commit/rollback boundary.            | `IDbContextTransaction`, `TransactionScope`                        |
| **Client**             | Stages work via repositories, then calls `SaveChanges`/`Commit` exactly once.                   | A service / command handler                                         |

## Text UML / structure diagram

```
            +------------------------+
 Client --> |     IUnitOfWork        |
            +------------------------+
            | + Orders   : IOrderRepository
            | + Customers: ICustomerRepository
            | + SaveChangesAsync() : Task<int>   <-- the atomic commit
            +-----------+------------+
                        ^ implements
            +-----------+------------+
            |     EfUnitOfWork       |---- holds ONE ---> +-----------------+
            +------------------------+                    |   DbContext     |
            | - db : AppDbContext    |                    +-----------------+
            +------------------------+                    | ChangeTracker   | <- list of affected objects
                 |            |                           | SaveChanges()   | <- one DB transaction
                 v            v                           +-----------------+
        OrderRepository  CustomerRepository                       ^
            (db)              (db)  <----- both share the SAME ----+
```

Key invariant: every repository the Unit of Work exposes is constructed over the SAME
`DbContext`, so their staged changes land in one change tracker and commit in one transaction.

## Consequences (benefits and liabilities)

| Benefits                                                                         | Liabilities                                                                       |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| One explicit, mockable commit boundary across many repositories.                 | Over EF Core it is usually redundant — `DbContext` already is a Unit of Work.      |
| All-or-nothing writes; a mid-way failure rolls back the whole business operation. | A wrapper that only forwards `SaveChanges` adds indirection with no new behavior.  |
| Repositories stay free of transaction/commit concerns (single responsibility).    | Forces correct lifetime management (Scoped); a Singleton UoW corrupts state.       |
| Batches writes into fewer round-trips than per-repository saves.                  | Encourages an over-generic abstraction that hides EF Core features you still need. |
| Centralizes concurrency handling (`DbUpdateConcurrencyException`) in one place.   | Tempts teams to add it reflexively ("we always use UoW") without a real need.      |

## Relationship to other patterns

- **Repository**: a Repository abstracts loading/querying ONE aggregate; a Unit of Work
  coordinates the COMMIT across many repositories. They are complementary: repositories stage,
  the UoW commits. EF Core ships both (`DbSet<T>` = repository, `DbContext` = UoW).
- **Dependency Injection**: the UoW depends on all repositories sharing one `DbContext`, which
  is achieved by registering `DbContext` Scoped (the default of `AddDbContext`) and resolving
  everything in the same DI scope (one per web request).
- **Identity Map** (Fowler): EF Core's change tracker also acts as an identity map — the same
  entity instance is returned for the same key within a context, which the UoW relies on.

## EF Core / framework API surface

### DbContext (the built-in Unit of Work)

```csharp
namespace Microsoft.EntityFrameworkCore;

public class DbContext : IDisposable, IAsyncDisposable
{
    public DbSet<TEntity> Set<TEntity>() where TEntity : class;

    // The atomic commit: writes every tracked change in ONE database transaction.
    public virtual int SaveChanges();
    public virtual Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);

    public virtual ChangeTracker ChangeTracker { get; }   // the list of affected objects
    public virtual DatabaseFacade Database { get; }       // transaction control lives here
}
```

### DatabaseFacade (transaction control)

```csharp
namespace Microsoft.EntityFrameworkCore.Infrastructure;

public class DatabaseFacade
{
    public virtual IDbContextTransaction BeginTransaction();
    public virtual Task<IDbContextTransaction> BeginTransactionAsync(
        CancellationToken cancellationToken = default);

    public virtual IExecutionStrategy CreateExecutionStrategy();
}
```

### IDbContextTransaction (explicit transaction object)

```csharp
namespace Microsoft.EntityFrameworkCore.Storage;

public interface IDbContextTransaction : IDisposable, IAsyncDisposable
{
    Guid TransactionId { get; }
    void Commit();
    Task CommitAsync(CancellationToken cancellationToken = default);
    void Rollback();
    Task RollbackAsync(CancellationToken cancellationToken = default);
}
```

### System.Transactions.TransactionScope (ambient transaction)

```csharp
namespace System.Transactions;

public sealed class TransactionScope : IDisposable
{
    public TransactionScope(TransactionScopeAsyncFlowOption asyncFlowOption);
    public void Complete();   // MUST be called or the scope rolls back on Dispose
    public void Dispose();
}

public enum TransactionScopeAsyncFlowOption { Suppress = 0, Enabled = 1 }
```

Use `TransactionScopeAsyncFlowOption.Enabled` so the ambient transaction flows across `await`
boundaries; without it, async continuations run outside the transaction.

### Idiomatic IUnitOfWork signature

```csharp
public interface IUnitOfWork : IAsyncDisposable
{
    IOrderRepository Orders { get; }
    ICustomerRepository Customers { get; }
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}
```

Returning `Task<int>` mirrors `SaveChangesAsync` (the count of affected rows) and keeps the
abstraction honest about what EF Core already provides.

## Sources

- DotNetTutorials, Unit of Work Design Pattern in C#:
  https://dotnettutorials.net/lesson/unit-of-work-csharp-mvc/
- Microsoft Learn, `DbContext` class:
  https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontext
- Microsoft Learn, Transactions in EF Core:
  https://learn.microsoft.com/ef/core/saving/transactions
- Microsoft Learn, `IDbContextTransaction` interface:
  https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.storage.idbcontexttransaction
- Microsoft Learn, `System.Transactions.TransactionScope`:
  https://learn.microsoft.com/dotnet/api/system.transactions.transactionscope
- Microsoft Learn, Change Tracking in EF Core:
  https://learn.microsoft.com/ef/core/change-tracking/

Verified 2026-06-20.
