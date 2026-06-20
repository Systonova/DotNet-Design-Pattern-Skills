---
name: dotnet-pattern-architectural-unit-of-work
description: >
  Use when you need several repository writes to commit together as one all-or-nothing
  transaction, e.g. "I update an Order and a Customer and an Inventory row and they must
  all save or none save" or "how do I share one DbContext/transaction across multiple
  repositories and commit once".
  Prevents the common mistake of hand-rolling a Unit of Work over EF Core when the
  DbContext IS ALREADY a Unit of Work (its change tracker + SaveChanges is the atomic
  commit), and prevents calling SaveChanges per repository so a mid-way failure leaves
  half-written data.
  Covers the Unit of Work intent (track affected objects, coordinate the write, commit
  atomically), the IUnitOfWork participant exposing repositories plus SaveChanges/Commit,
  sharing one DbContext across repositories, the "DbContext is already a UoW" insight with
  honest use-it/skip-it guidance, and explicit transactions via BeginTransaction /
  IDbContextTransaction / TransactionScope. Targets C# 13 / .NET 10.
  Keywords: unit of work pattern, IUnitOfWork, SaveChanges, commit transaction, atomic
  transaction, all or nothing, coordinate multiple repositories, share one DbContext,
  one transaction across repositories, BeginTransaction, IDbContextTransaction,
  TransactionScope, rollback, business transaction, DbContext is a unit of work,
  how do I save multiple repositories in one transaction, how do I roll back if one save fails.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Unit of Work Design Pattern

Maintain a list of objects affected by a business transaction and coordinate the writing
out of changes and the resolution of concurrency problems, committing them as one atomic
unit.

## Quick Reference

| Pattern role          | C# / .NET construct                                                        |
| --------------------- | ------------------------------------------------------------------------- |
| Unit of Work          | `interface IUnitOfWork` exposing repositories + `SaveChangesAsync()`       |
| ConcreteUnitOfWork    | `sealed class EfUnitOfWork(AppDbContext db) : IUnitOfWork`                 |
| Tracked objects       | EF Core change tracker entries inside the shared `DbContext`              |
| Repositories          | `IOrderRepository`, `ICustomerRepository` — all share the SAME `DbContext` |
| Commit                | `SaveChanges()` / `SaveChangesAsync()` — the single atomic write          |
| Explicit transaction  | `IDbContextTransaction` from `db.Database.BeginTransaction()`, `TransactionScope` |
| Client                | Calls repository methods, then ONE `uow.SaveChangesAsync()`               |

| Use a hand-rolled UoW when                                              | Skip it (DbContext already is one) when                          |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------- |
| You hide EF Core behind repositories and want ONE commit seam to mock   | You inject `DbContext` directly and call `SaveChangesAsync` once |
| Multiple repositories must share one `DbContext` and commit together    | A single repository owns the whole transaction already           |
| You want `IUnitOfWork` as the explicit transactional boundary in tests  | Adding `IUnitOfWork` only re-wraps `SaveChanges` with no value   |
| You span multiple `SaveChanges` calls under one explicit transaction    | One `SaveChanges` covers the whole change set (it is atomic)     |

## Decision Tree

```
Should I add a Unit of Work over EF Core?
|
+-- Do I call EF Core's DbContext directly in my handlers/services?
|     YES -> DbContext IS the Unit of Work. SaveChangesAsync already commits
|            every tracked change atomically. Do NOT add IUnitOfWork.
|     NO (you hide EF behind repositories) -> continue
|
+-- Do MULTIPLE repositories need to participate in ONE commit?
|     NO  -> a single repository can own SaveChanges; no UoW needed.
|     YES -> continue
|
+-- Do those repositories already share ONE DbContext instance (scoped DI)?
|     NO  -> make them share it FIRST (that is the real fix), then continue.
|     YES -> A thin IUnitOfWork exposing the repositories + SaveChangesAsync()
|            gives one explicit commit seam. Use it.
|
+-- Do I need to span MULTIPLE SaveChanges calls, or multiple contexts/resources,
    in one all-or-nothing transaction?
      YES -> wrap them in db.Database.BeginTransaction() (IDbContextTransaction)
             or a TransactionScope, and Commit once.
```

```
Unit of Work vs Repository vs DbContext?
|
+-- Repository  -> abstracts QUERYING/loading one aggregate type (a collection facade).
+-- Unit of Work-> abstracts the COMMIT BOUNDARY across many repositories (one transaction).
+-- DbContext   -> EF Core's built-in implementation of BOTH (DbSet<T> = repository,
                   change tracker + SaveChanges = unit of work).
```

## Structure

- **IUnitOfWork** -> an `interface` that exposes the repositories taking part in the
  business transaction (`Orders`, `Customers`, ...) plus a single `SaveChangesAsync()`
  (a.k.a. `Commit()`). It is the transactional boundary the client depends on.
- **ConcreteUnitOfWork** -> a `sealed class` holding ONE shared `DbContext`. It creates or
  hands out the repositories, all bound to that same context, and forwards
  `SaveChangesAsync()` to `DbContext.SaveChangesAsync()`.
- **Repository** -> each repository (`IOrderRepository`, ...) is constructed over the SAME
  `DbContext` so their `Add`/`Update`/`Remove` calls register into one change tracker.
- **Tracked objects** -> the EF Core change tracker holds every added/modified/deleted
  entity; this is the "list of objects affected by the business transaction".
- **Commit** -> `SaveChanges()`/`SaveChangesAsync()` writes the whole change set inside a
  single database transaction: all rows succeed or all roll back.
- **Client** -> calls repository methods to stage work, then calls `uow.SaveChangesAsync()`
  exactly once.

## Patterns

### 1. Classic hand-rolled Unit of Work over repositories

The classic form: `IUnitOfWork` exposes the repositories and a single commit method.
All repositories share ONE `DbContext`, so one `SaveChanges` is the atomic boundary.

```csharp
using Microsoft.EntityFrameworkCore;

public sealed class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Customer> Customers => Set<Customer>();
}

public sealed class Order { public int Id { get; set; } public int CustomerId { get; set; } public decimal Total { get; set; } }
public sealed class Customer { public int Id { get; set; } public required string Name { get; set; } public decimal Balance { get; set; } }

public interface IOrderRepository { void Add(Order order); }
public interface ICustomerRepository { Customer? Find(int id); }

// Repositories take the SHARED DbContext; they do NOT call SaveChanges themselves.
public sealed class OrderRepository(AppDbContext db) : IOrderRepository
{
    public void Add(Order order) => db.Orders.Add(order);
}

public sealed class CustomerRepository(AppDbContext db) : ICustomerRepository
{
    public Customer? Find(int id) => db.Customers.Find(id);
}

public interface IUnitOfWork
{
    IOrderRepository Orders { get; }
    ICustomerRepository Customers { get; }
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}

public sealed class EfUnitOfWork(AppDbContext db) : IUnitOfWork
{
    public IOrderRepository Orders { get; } = new OrderRepository(db);
    public ICustomerRepository Customers { get; } = new CustomerRepository(db);

    // The ONE atomic commit: every tracked change saves together or none do.
    public Task<int> SaveChangesAsync(CancellationToken ct = default) => db.SaveChangesAsync(ct);
}
```

```csharp
// Client stages work across repositories, then commits ONCE.
public async Task PlaceOrderAsync(IUnitOfWork uow, int customerId, decimal total)
{
    var customer = uow.Customers.Find(customerId) ?? throw new InvalidOperationException("No customer");
    customer.Balance -= total;                       // tracked modification
    uow.Orders.Add(new Order { CustomerId = customerId, Total = total }); // tracked insert
    await uow.SaveChangesAsync();                     // atomic: both rows or neither
}
```

### 2. The key .NET insight: DbContext is ALREADY a Unit of Work

EF Core's `DbContext` is a textbook Unit of Work: its change tracker is the list of
affected objects, and `SaveChanges()`/`SaveChangesAsync()` writes them all inside one
database transaction. So `DbSet<T>` is the repository and the context is the UoW already.

```csharp
// No IUnitOfWork wrapper needed: inject the DbContext and call SaveChanges once.
public sealed class OrderService(AppDbContext db)
{
    public async Task PlaceOrderAsync(int customerId, decimal total)
    {
        var customer = await db.Customers.FindAsync(customerId)
                       ?? throw new InvalidOperationException("No customer");
        customer.Balance -= total;                    // tracked
        db.Orders.Add(new Order { CustomerId = customerId, Total = total }); // tracked
        await db.SaveChangesAsync();                  // ONE implicit transaction, all-or-nothing
    }
}
```

A hand-rolled `IUnitOfWork` that only forwards to `SaveChanges` adds a layer with no new
behavior. ADD it only for a deliberate reason (Pattern 1's "use it when" column): hiding
EF behind repositories, a single mockable commit seam, or a domain that already speaks in
repositories. Otherwise PREFER injecting `DbContext` directly.

### 3. Sharing one DbContext across repositories (the part that actually matters)

The UoW only works if every repository uses the SAME `DbContext`. With the .NET DI
container, register `DbContext` as Scoped (the default of `AddDbContext`) so all
repositories resolved in one scope receive the same instance.

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddDbContext<AppDbContext>(o => o.UseSqlite("Data Source=app.db")); // Scoped by default
services.AddScoped<IUnitOfWork, EfUnitOfWork>();      // one UoW per scope, one DbContext per scope
// Repositories built inside EfUnitOfWork all share that scope's AppDbContext.
```

NEVER inject a new `DbContext` per repository (or register it Transient) — each gets its own
change tracker, `SaveChanges` on one does not commit the others, and atomicity is lost.

### 4. Explicit transaction across multiple SaveChanges (IDbContextTransaction)

One `SaveChanges` is already atomic. When you must call `SaveChanges` MORE THAN ONCE (e.g.
you need the first insert's generated key before staging the second) and still want one
all-or-nothing boundary, open an explicit `IDbContextTransaction` and `Commit` once.

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage;

public async Task TransferAsync(AppDbContext db, int fromId, int toId, decimal amount)
{
    await using IDbContextTransaction tx = await db.Database.BeginTransactionAsync();
    try
    {
        var from = await db.Customers.FindAsync(fromId) ?? throw new InvalidOperationException();
        from.Balance -= amount;
        await db.SaveChangesAsync();                  // first write inside the transaction

        var to = await db.Customers.FindAsync(toId) ?? throw new InvalidOperationException();
        to.Balance += amount;
        await db.SaveChangesAsync();                  // second write inside the SAME transaction

        await tx.CommitAsync();                        // both writes commit together
    }
    catch
    {
        await tx.RollbackAsync();                       // any failure rolls back everything
        throw;
    }
}
```

`await using` (or `RollbackAsync` in `catch`) guarantees the transaction is rolled back if
`CommitAsync` is never reached.

### 5. TransactionScope across multiple contexts or resources

When the atomic unit spans more than one `DbContext` (or a `DbContext` plus another
transactional resource), use `TransactionScope`. Enlisted operations commit only when
`scope.Complete()` is called; leaving the scope without it rolls everything back.

```csharp
using System.Transactions;

public async Task ReserveAndBillAsync(OrdersDbContext orders, BillingDbContext billing)
{
    using var scope = new TransactionScope(
        TransactionScopeAsyncFlowOption.Enabled);     // REQUIRED to flow across await

    orders.Add(new Reservation { Seats = 2 });
    await orders.SaveChangesAsync();

    billing.Add(new Invoice { Amount = 50m });
    await billing.SaveChangesAsync();

    scope.Complete();                                  // omit this and BOTH roll back
}
```

Crossing two databases may escalate to a distributed transaction (MSDTC), which has limited
platform support; PREFER a single `DbContext` + `SaveChanges` whenever the data lives in
one database.

## .NET in the wild

- **EF Core `DbContext`**: the canonical Unit of Work. The change tracker is the list of
  affected objects; `SaveChanges()` / `SaveChangesAsync()` wraps the entire change set in one
  database transaction (begin / commit / rollback handled for you). This is why a separate
  hand-rolled UoW over EF Core is usually redundant.
- **`IDbContextTransaction`** (from `db.Database.BeginTransaction()` /
  `BeginTransactionAsync()`): the explicit transaction object that lets multiple `SaveChanges`
  calls share one commit/rollback boundary.
- **`System.Transactions.TransactionScope`**: an ambient transaction spanning multiple
  contexts or transactional resources; enlisted work commits only on `scope.Complete()`.
- **`DbContext.Database.CreateExecutionStrategy()`**: pairs with explicit transactions so
  retrying providers (e.g. SQL Server with retry-on-failure) wrap the whole transaction in
  one retriable unit.

## Anti-patterns (summary)

- NEVER wrap EF Core in an `IUnitOfWork` that only forwards `SaveChanges` — `DbContext` is
  already a Unit of Work, so the wrapper adds a layer with zero new behavior.
- NEVER give each repository its own `DbContext` (or register `DbContext` as Transient) —
  separate change trackers mean `SaveChanges` no longer commits them together.
- NEVER call `SaveChanges` inside each repository method — that commits piecemeal and a later
  failure leaves half-written data; commit ONCE at the unit-of-work boundary.
- NEVER assume two `SaveChanges` calls are atomic on their own — they are two transactions
  unless you wrap them in one `IDbContextTransaction` or `TransactionScope`.
- NEVER forget `scope.Complete()` (or `tx.CommitAsync()`) — without it the work silently
  rolls back; and NEVER forget `TransactionScopeAsyncFlowOption.Enabled` with `await`.
- NEVER make `IUnitOfWork` a long-lived singleton — it must be Scoped, matching the
  per-request `DbContext` lifetime, or trackers and transactions bleed across requests.
- NEVER expose `IQueryable` leakage plus a UoW and still call it "abstracted" — if EF leaks
  everywhere, the UoW is decoration, not isolation.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-architectural-repository` — the per-aggregate collection facade that a Unit
  of Work coordinates; repositories share the UoW's `DbContext`.
- `dotnet-pattern-architectural-dependency-injection` — how `AddDbContext` Scoped lifetimes
  make all repositories share one `DbContext` per request, the precondition for the UoW.
- `dotnet-pattern-core-overview` — the catalog and how the architectural patterns relate.

## Sources

- DotNetTutorials, Unit of Work Design Pattern in C#:
  https://dotnettutorials.net/lesson/unit-of-work-csharp-mvc/
- Microsoft Learn, `DbContext` class:
  https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontext
- Microsoft Learn, Transactions in EF Core:
  https://learn.microsoft.com/ef/core/saving/transactions
- Microsoft Learn, `System.Transactions.TransactionScope`:
  https://learn.microsoft.com/dotnet/api/system.transactions.transactionscope
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
