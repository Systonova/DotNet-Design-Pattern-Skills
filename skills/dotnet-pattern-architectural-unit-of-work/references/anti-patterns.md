# Unit of Work: Anti-patterns

Each entry: the symptom, the WRONG code, why it fails specifically in C# / .NET with EF Core,
and the FIX with corrected code. The recurring theme: EF Core's `DbContext` is ALREADY a Unit
of Work, so most failures come from re-implementing it badly or breaking the one invariant
that makes it work (all repositories share one `DbContext` and commit once).

---

## 1. Redundant UoW that only forwards SaveChanges

**Symptom**: A new `IUnitOfWork` interface and class are added over EF Core, but they contain
nothing except a pass-through to `SaveChangesAsync` and a property per `DbSet`.

**WRONG**

```csharp
public interface IUnitOfWork
{
    DbSet<Order> Orders { get; }
    DbSet<Customer> Customers { get; }
    Task<int> SaveChangesAsync();
}

public sealed class UnitOfWork(AppDbContext db) : IUnitOfWork
{
    public DbSet<Order> Orders => db.Orders;          // already public on DbContext
    public DbSet<Customer> Customers => db.Customers;  // already public on DbContext
    public Task<int> SaveChangesAsync() => db.SaveChangesAsync(); // already on DbContext
}
```

**Why it fails in .NET**: `DbContext` already exposes `DbSet<T>` properties and an atomic
`SaveChangesAsync`. This wrapper re-declares the same surface, leaks `DbSet<T>` (still fully
EF-coupled), and adds a layer with zero new behavior. It is pure indirection.

**FIX**: Inject the `DbContext` directly — it IS the Unit of Work. Add a real `IUnitOfWork`
ONLY when you also hide EF behind repositories and need one mockable commit seam.

```csharp
public sealed class OrderService(AppDbContext db)   // the DbContext is the unit of work
{
    public async Task PlaceAsync(Order order)
    {
        db.Orders.Add(order);
        await db.SaveChangesAsync();                 // atomic commit, no wrapper needed
    }
}
```

---

## 2. Each repository owns its own DbContext

**Symptom**: Repositories are registered Transient or each `new`s up a `DbContext`, so the
"unit of work" spans multiple contexts that cannot commit together.

**WRONG**

```csharp
public sealed class OrderRepository : IOrderRepository
{
    private readonly AppDbContext _db = new(/* its own options */); // separate context!
    public void Add(Order o) => _db.Orders.Add(o);
    public Task SaveAsync() => _db.SaveChangesAsync();
}

public sealed class CustomerRepository : ICustomerRepository
{
    private readonly AppDbContext _db = new(/* another context */); // separate again!
    public Customer? Find(int id) => _db.Customers.Find(id);
}
```

**Why it fails in .NET**: Each `DbContext` has its OWN change tracker and OWN transaction.
`order.SaveChangesAsync()` commits the order; the customer change lives in a different tracker
and is never committed with it. Atomicity is impossible and entities loaded from one context
cannot be saved through another.

**FIX**: Register `DbContext` Scoped (the `AddDbContext` default) and inject the SAME instance
into every repository, so all changes share one tracker and one commit.

```csharp
services.AddDbContext<AppDbContext>(o => o.UseSqlite("Data Source=app.db")); // Scoped
services.AddScoped<IOrderRepository, OrderRepository>();      // ctor takes AppDbContext
services.AddScoped<ICustomerRepository, CustomerRepository>();// SAME AppDbContext instance
services.AddScoped<IUnitOfWork, EfUnitOfWork>();              // commits both, once
```

---

## 3. SaveChanges called inside every repository method

**Symptom**: Each repository `Add`/`Update`/`Remove` ends with `SaveChanges`, so a multi-step
business operation commits piecemeal and a later failure leaves half-written data.

**WRONG**

```csharp
public sealed class OrderRepository(AppDbContext db) : IOrderRepository
{
    public void Add(Order o)
    {
        db.Orders.Add(o);
        db.SaveChanges();          // commits immediately, before the rest of the business op
    }
}

// Caller:
orderRepo.Add(order);              // committed
customer.Balance -= order.Total;
customerRepo.Update(customer);     // throws here -> order already persisted, balance is not
```

**Why it fails in .NET**: Per-method `SaveChanges` makes each call its own transaction. If a
later step throws, the earlier writes are already durable — the operation is no longer
all-or-nothing, which is the entire point of a Unit of Work.

**FIX**: Repositories only STAGE changes; the Unit of Work (or the service holding the
`DbContext`) commits ONCE at the end.

```csharp
public sealed class OrderRepository(AppDbContext db) : IOrderRepository
{
    public void Add(Order o) => db.Orders.Add(o);   // stage only — no SaveChanges
}

// Caller commits once at the boundary:
orderRepo.Add(order);
customer.Balance -= order.Total;
customerRepo.Update(customer);
await uow.SaveChangesAsync();        // both succeed together or both roll back
```

---

## 4. Assuming two SaveChanges calls are atomic together

**Symptom**: A method calls `SaveChanges` twice expecting them to roll back as a unit; they do
not, because each `SaveChanges` is its own transaction.

**WRONG**

```csharp
from.Balance -= amount;
await db.SaveChangesAsync();   // transaction 1 commits here

to.Balance += amount;
await db.SaveChangesAsync();   // transaction 2 — if THIS throws, the debit is already durable
```

**Why it fails in .NET**: Each `SaveChangesAsync` opens, commits, and closes its own database
transaction. There is no implicit outer transaction joining them, so a crash between the two
leaves money debited but not credited.

**FIX**: Wrap the multiple saves in one explicit `IDbContextTransaction` and commit once.

```csharp
await using var tx = await db.Database.BeginTransactionAsync();
try
{
    from.Balance -= amount;
    await db.SaveChangesAsync();
    to.Balance += amount;
    await db.SaveChangesAsync();
    await tx.CommitAsync();          // both writes commit together
}
catch
{
    await tx.RollbackAsync();        // or rely on dispose-without-commit to roll back
    throw;
}
```

If a SINGLE `SaveChanges` can cover the whole change set, prefer that — it is already atomic
and needs no explicit transaction.

---

## 5. Forgetting Complete() / async flow on TransactionScope

**Symptom**: A `TransactionScope` is used across `await`, but `scope.Complete()` is missing or
`TransactionScopeAsyncFlowOption.Enabled` is not set, so changes silently vanish or escape the
transaction.

**WRONG**

```csharp
using var scope = new TransactionScope();   // no async flow option
orders.Add(new Reservation());
await orders.SaveChangesAsync();            // continuation runs OUTSIDE the ambient transaction
billing.Add(new Invoice());
await billing.SaveChangesAsync();
// no scope.Complete()  -> everything rolls back on Dispose
```

**Why it fails in .NET**: Without `TransactionScopeAsyncFlowOption.Enabled`, the ambient
transaction does not flow across the `await`, so the second operation is not enlisted. And
without `Complete()`, `Dispose` rolls the whole scope back — the writes silently disappear.

**FIX**: Enable async flow and call `Complete()` as the last statement.

```csharp
using var scope = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled);
orders.Add(new Reservation());
await orders.SaveChangesAsync();
billing.Add(new Invoice());
await billing.SaveChangesAsync();
scope.Complete();                            // commit both enlisted operations
```

Crossing two databases may escalate to MSDTC (limited platform support); prefer one
`DbContext` + one `SaveChanges` when the data lives in a single database.

---

## 6. Singleton Unit of Work

**Symptom**: `IUnitOfWork` (or its `DbContext`) is registered as a Singleton, so one tracker
and transaction are shared across all concurrent requests.

**WRONG**

```csharp
services.AddSingleton<IUnitOfWork, EfUnitOfWork>();   // shared across every request
services.AddDbContext<AppDbContext>(o => ..., ServiceLifetime.Singleton); // also wrong
```

**Why it fails in .NET**: `DbContext` is NOT thread-safe and is designed to be short-lived.
A singleton tracker accumulates every entity from every request, leaks memory, throws on
concurrent use, and lets one request's pending changes commit inside another's `SaveChanges`.

**FIX**: Register the Unit of Work and `DbContext` as Scoped, so each web request gets a fresh
tracker and transactional boundary.

```csharp
services.AddDbContext<AppDbContext>(o => o.UseSqlite("Data Source=app.db")); // Scoped default
services.AddScoped<IUnitOfWork, EfUnitOfWork>();                              // one per request
```

---

## 7. UoW abstraction that still leaks IQueryable everywhere

**Symptom**: The team adds `IUnitOfWork` "to abstract the database," but repositories return
`IQueryable<T>` and callers write EF-specific LINQ, so nothing is actually abstracted.

**WRONG**

```csharp
public interface IOrderRepository { IQueryable<Order> Query(); }   // leaks EF query provider

// Caller still depends on EF Core translation rules:
var recent = uow.Orders.Query()
    .Where(o => o.Total > 100)
    .Include(o => o.Customer)        // EF-specific; the "abstraction" is a fiction
    .ToList();
```

**Why it fails in .NET**: If `IQueryable` (and `Include`, change tracking, lazy loading)
leak through, the UoW does not isolate EF Core at all — swapping providers or unit-testing
without a database is still impossible. The abstraction is decoration, not isolation, and you
pay its cost with none of its benefit.

**FIX**: Either commit to the leaky-but-honest approach (inject `DbContext` directly, no UoW),
or make the repository return materialized results / accept explicit specifications so the
boundary is real.

```csharp
public interface IOrderRepository
{
    Task<IReadOnlyList<Order>> GetHighValueAsync(decimal min, CancellationToken ct = default);
}

public sealed class OrderRepository(AppDbContext db) : IOrderRepository
{
    public async Task<IReadOnlyList<Order>> GetHighValueAsync(decimal min, CancellationToken ct = default) =>
        await db.Orders.Where(o => o.Total > min).ToListAsync(ct);   // EF stays inside
}
```

If you are not going to keep EF inside the boundary, do not add the UoW at all — inject the
`DbContext`, which is already the Unit of Work.

## Sources

- DotNetTutorials, Unit of Work Design Pattern in C#:
  https://dotnettutorials.net/lesson/unit-of-work-csharp-mvc/
- Microsoft Learn, `DbContext` class:
  https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontext
- Microsoft Learn, Transactions in EF Core:
  https://learn.microsoft.com/ef/core/saving/transactions
- Microsoft Learn, DbContext lifetime, configuration, and initialization:
  https://learn.microsoft.com/ef/core/dbcontext-configuration/
- Microsoft Learn, `System.Transactions.TransactionScope`:
  https://learn.microsoft.com/dotnet/api/system.transactions.transactionscope

Verified 2026-06-20.
