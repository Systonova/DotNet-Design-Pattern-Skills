# Repository and Generic Repository: Anti-patterns

Each entry: the symptom, the WRONG code, why it fails specifically in C#/.NET and
EF Core, then the FIX.

---

## 1. Returning `IQueryable<T>` from the repository (the leaky abstraction)

Symptom: repository methods return `IQueryable<T>`. The whole point — hiding the
data store — is defeated, because callers compose store-specific queries.

WRONG:

```csharp
public interface IProductRepository
{
    IQueryable<Product> Query();   // leaks EF Core back to the caller
}

public sealed class ProductRepository(AppDbContext db) : IProductRepository
{
    public IQueryable<Product> Query() => db.Products;
}

// Caller now owns the query — and can write an N+1 or a non-translatable one.
var names = repo.Query().Where(p => SomeLocalMethod(p)).Select(p => p.Name).ToList();
```

Why it fails in .NET: `IQueryable<T>` carries the EF Core provider. Callers can build
queries the repository never reviewed, including client-evaluated predicates
(`SomeLocalMethod`) that load the whole table, or expressions EF Core cannot
translate (runtime exception). The abstraction is now leaky: you cannot swap EF Core
for Dapper or HTTP without breaking every caller.

FIX: materialize inside the repository, or accept a vetted `Expression`/specification
and return `IReadOnlyList<T>`.

```csharp
public interface IProductRepository
{
    Task<IReadOnlyList<Product>> FindAsync(System.Linq.Expressions.Expression<Func<Product, bool>> predicate);
}

public sealed class ProductRepository(AppDbContext db) : IProductRepository
{
    public async Task<IReadOnlyList<Product>> FindAsync(
        System.Linq.Expressions.Expression<Func<Product, bool>> predicate) =>
        await db.Products.AsNoTracking().Where(predicate).ToListAsync();
}
```

---

## 2. `Func<T,bool>` where an `Expression<Func<T,bool>>` is needed

Symptom: filtering takes a `Func<T,bool>`. The database returns every row and .NET
filters in memory.

WRONG:

```csharp
public async Task<IReadOnlyList<Product>> FindAsync(Func<Product, bool> predicate) =>
    (await db.Products.ToListAsync())   // loads the ENTIRE table into memory
        .Where(predicate)               // then filters client-side
        .ToList();
```

Why it fails: a compiled `Func<>` is opaque IL; EF Core cannot inspect or translate
it, so `Where(Func<>)` binds to `Enumerable.Where`, forcing `ToListAsync()` to pull
the whole table first. On a large table this is a performance and memory disaster.

FIX: take an `Expression<Func<T,bool>>`. EF Core reads the expression tree and emits a
SQL `WHERE`.

```csharp
using System.Linq.Expressions;

public async Task<IReadOnlyList<Product>> FindAsync(Expression<Func<Product, bool>> predicate) =>
    await db.Products.AsNoTracking().Where(predicate).ToListAsync();   // translated to SQL
```

---

## 3. The redundant 1:1 wrapper over `DbSet<T>`

Symptom: every repository method is a one-liner that forwards to `DbSet<T>` and you
also use EF Core nowhere else. You have added a layer with zero value.

WRONG:

```csharp
public sealed class ProductRepository(AppDbContext db)
{
    public Task<Product?> GetByIdAsync(int id) => db.Products.FindAsync(id).AsTask();
    public Task AddAsync(Product p) => db.Products.AddAsync(p).AsTask();
    public void Remove(Product p) => db.Products.Remove(p);
    // ...identical to what DbSet<T> already exposes
}
```

Why it fails in .NET: `DbSet<T>` already IS a repository and `DbContext` already IS a
Unit of Work. A pass-through repository adds indirection, more files, and a false
sense of "database independence" while still leaking EF semantics. The
dotnettutorials critique is explicit about this redundancy.

FIX (when EF Core is your only store and you can test with the in-memory/SQLite
provider): inject `DbContext` directly.

```csharp
public sealed class CatalogService(AppDbContext db)
{
    public Task<Product?> GetAsync(int id) => db.Products.FindAsync(id).AsTask();
}
```

Keep a custom repository only when you genuinely need a swappable store, a guarded
query surface, or centralized specification logic.

---

## 4. Each repository calls `SaveChanges`, breaking the transaction

Symptom: multiple repositories share one `DbContext` and each commits itself. A
multi-step operation is no longer atomic.

WRONG:

```csharp
public sealed class OrderRepository(AppDbContext db)
{
    public async Task AddAsync(Order o)
    {
        await db.Orders.AddAsync(o);
        await db.SaveChangesAsync();   // commits HERE
    }
}

public sealed class InventoryRepository(AppDbContext db)
{
    public async Task DecrementAsync(int productId, int qty)
    {
        var item = await db.Inventory.FindAsync(productId);
        item!.Stock -= qty;
        await db.SaveChangesAsync();   // commits SEPARATELY
    }
}
// If DecrementAsync throws, the order is already committed -> inconsistent state.
```

Why it fails: `DbContext` is already a Unit of Work; committing per-repository defeats
its atomic boundary. A partial failure leaves the database inconsistent.

FIX: let repositories only stage changes; commit once via a Unit of Work (or the
shared `DbContext`). See dotnet-pattern-architectural-unit-of-work.

```csharp
public sealed class OrderRepository(AppDbContext db)
{
    public async Task AddAsync(Order o) => await db.Orders.AddAsync(o); // stage only
}

// Caller / Unit of Work commits both repositories together:
await orderRepo.AddAsync(order);
await inventoryRepo.DecrementAsync(productId, qty);
await db.SaveChangesAsync();   // ONE atomic commit
```

---

## 5. `new`-ing a `DbContext` inside the repository

Symptom: the repository constructs its own `DbContext` instead of receiving one.

WRONG:

```csharp
public sealed class ProductRepository
{
    private readonly AppDbContext _db = new(
        new DbContextOptionsBuilder<AppDbContext>().UseSqlServer("...").Options);
    // owns a context nobody can share, mock, or scope correctly
}
```

Why it fails: the hard-coded context cannot be shared with sibling repositories (so
no shared Unit of Work / transaction), cannot be mocked, and ignores DI's scoped
lifetime and disposal. You also hard-code the connection string.

FIX: inject the `DbContext`; register it and the repository as scoped.

```csharp
public sealed class ProductRepository(AppDbContext db) : IProductRepository { /* ... */ }

// Composition root:
services.AddDbContext<AppDbContext>(o => o.UseSqlServer(connectionString));
services.AddScoped<IProductRepository, ProductRepository>();
```

---

## 6. A generic repository as the ONLY API (no domain queries)

Symptom: every entity is accessed through `IRepository<T>` and domain queries are
expressed by callers passing raw predicates or, worse, by exposing `IQueryable`.

WRONG:

```csharp
// Caller must know the query shape and rebuild it everywhere.
var overdue = repo.Find(o => o.DueDate < DateTime.UtcNow && !o.IsPaid);
// ...the same predicate is duplicated across the codebase.
```

Why it fails: the generic API is a lowest-common-denominator; domain intent
(`GetOverdueOrders`) is scattered and duplicated, and it tempts you to leak
`IQueryable` to express anything non-trivial.

FIX: extend the generic base with a specific repository that names the domain query.

```csharp
public sealed class OrderRepository(AppDbContext db)
    : Repository<Order>(db), IOrderRepository
{
    public async Task<IReadOnlyList<Order>> GetOverdueAsync(DateTime asOf) =>
        await Set.AsNoTracking()
                 .Where(o => o.DueDate < asOf && !o.IsPaid)
                 .ToListAsync();
}
```

---

## 7. Claiming "database independence" while leaking EF types

Symptom: the team justifies the repository as making the app database-independent,
but methods return EF entities with tracking semantics, expose `IQueryable`, or
surface EF-specific exceptions.

WRONG:

```csharp
public interface IProductRepository
{
    IQueryable<Product> Products { get; }      // EF query provider leaks
    void AttachTracked(Product p);             // EF change-tracking leaks
}
```

Why it fails: the seam still exposes EF Core concepts. Swapping to Dapper or an HTTP
backend would break callers, so the promised independence is illusory — the worst of
both worlds (extra layer, no real decoupling).

FIX: keep the interface in plain domain terms — materialized results, intent-named
methods, no `IQueryable`, no tracking concepts.

```csharp
public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id);
    Task<IReadOnlyList<Product>> GetAllAsync();
    Task AddAsync(Product product);
    void Update(Product product);
    void Delete(Product product);
}
```

---

## Sources

- https://dotnettutorials.net/lesson/repository-design-pattern-csharp/
- https://dotnettutorials.net/lesson/generic-repository-pattern-csharp/
- https://learn.microsoft.com/ef/core/querying/client-eval
- https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbset-1
- https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontext.savechanges
- https://learn.microsoft.com/dotnet/api/system.linq.expressions.expression-1
- https://learn.microsoft.com/dotnet/api/system.linq.iqueryable-1

Verified 2026-06-20.
