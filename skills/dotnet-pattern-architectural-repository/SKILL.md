---
name: dotnet-pattern-architectural-repository
description: >
  Use when you want to hide a data store behind a collection-like seam so the
  domain talks to an interface instead of EF Core, ADO.NET, Dapper, or an HTTP
  client directly — for example "I want to swap or mock the database in tests",
  "my LINQ queries are copy-pasted across services", or "I keep newing up a
  DbContext in my controllers and it is hard to test".
  Prevents wrapping EF Core in a redundant layer when `DbContext` is already a
  Unit of Work and `DbSet<T>` is already a repository, and prevents leaking
  `IQueryable<T>` so the data store bleeds back into callers.
  Covers the Repository pattern (collection-like `IProductRepository` with
  Add/GetById/GetAll/Update/Delete), the Generic Repository pattern
  (`IRepository<T>` / `Repository<T>` over `DbContext` and `DbSet<T>` with
  `Expression<Func<T,bool>>` filters), specific repositories that extend a
  generic base, the IQueryable leaky-abstraction debate, and the honest
  "DbContext is already UoW + repository" critique with use-it / skip-it
  guidance. Targets C# 13 / .NET 10.
  Keywords: repository pattern, generic repository, IRepository of T,
  IProductRepository, data access layer, DAL, persistence abstraction,
  how do I mock the database in unit tests, how do I swap the data source,
  centralize my LINQ queries, hide EF Core behind an interface,
  DbContext DbSet abstraction, Expression Func filter, specific repository,
  is repository over EF Core redundant, IQueryable leaky abstraction.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Repository Design Pattern

Mediate between the domain and the data-mapping layer using a collection-like
interface for accessing domain objects, so the rest of the application is unaware
of how (and where) the data is stored.

## Quick Reference

| Role | Responsibility | C# construct |
| --- | --- | --- |
| Repository (abstraction) | Collection-like API over one aggregate/entity | `interface IProductRepository` |
| Concrete repository | Implements the API against a real store | `sealed class ProductRepository : IProductRepository` |
| Generic repository | Reusable CRUD over any entity `T` | `interface IRepository<T> where T : class` |
| Data store | The thing being hidden | EF Core `DbContext` + `DbSet<T>`, list, ADO.NET, HTTP |
| Client | Domain/service code that depends only on the abstraction | a service injected with `IProductRepository` |

Use when / avoid when:

| Use a Repository when | Avoid / skip when |
| --- | --- |
| You must unit-test domain logic without a real database | You are already mocking `DbContext` via the EF Core in-memory or SQLite provider |
| The same queries are duplicated across services | The app is a thin CRUD layer and EF Core *is* your repository |
| You may swap the data source (EF Core -> Dapper -> HTTP) | You only ever use EF Core and never plan to swap it |
| You want one place for query/specification logic | The abstraction would just forward 1:1 to `DbSet<T>` (pure ceremony) |
| You want to forbid arbitrary `IQueryable` queries leaking out | You need full `IQueryable` composition at the call site anyway |

## Decision Tree

Should I add a Repository over EF Core?

```
Is EF Core (or another ORM) your only data access, now and likely forever?
  yes -> Do you need to unit-test domain logic WITHOUT a database?
           no  -> SKIP the repository. DbContext is your Unit of Work,
                  DbSet<T> is your repository. Inject DbContext directly.
           yes -> Can the EF Core in-memory / SQLite provider stand in for tests?
                    yes -> usually SKIP; test against the provider.
                    no  -> add a thin repository interface to enable mocking.
  no  -> You may swap stores or mix ORMs (EF Core + Dapper + HTTP).
           -> ADD a repository to hide the store behind one seam.

Do you have many entities with identical CRUD?
  yes -> add a Generic Repository IRepository<T>; extend it with specific
         repositories for domain queries.
  no  -> a few hand-written specific repositories are clearer.
```

Repository vs Unit of Work:

```
Are you abstracting reads/writes of ONE entity type?      -> Repository
Are you coordinating SaveChanges across MANY repositories
in a single transaction?                                  -> Unit of Work
                                                  (see dotnet-pattern-architectural-unit-of-work)
```

## Structure

- Repository abstraction -> `IProductRepository` (interface). The only type the
  domain depends on. Exposes `Add`, `GetByIdAsync`, `GetAllAsync`, `Update`,
  `Delete` — a collection-like surface, NOT a query language.
- Concrete repository -> `ProductRepository` (sealed) holding the `DbContext` and
  translating method calls into `DbSet<T>` / LINQ operations.
- Generic repository -> `IRepository<T>` / `Repository<T>` providing reusable CRUD
  plus `Expression<Func<T,bool>>` filtering over `DbSet<T>`.
- Specific repository -> `ProductRepository : Repository<Product>,
  IProductRepository` adding domain-specific queries on top of the generic base.
- Data store -> EF Core `DbContext` (the Unit of Work) owning `DbSet<Product>`
  (the built-in repository).

## Patterns

### 1. Why not use the data store directly (the motivation)

Calling EF Core (or ADO.NET) straight from a service couples the domain to a
specific store and query language. Tests need a real database, and identical
queries get copy-pasted.

```csharp
// Coupled: the service knows it is EF Core and embeds the query everywhere.
public sealed class CheckoutService(AppDbContext db)
{
    public async Task<decimal> TotalAsync(int productId)
    {
        Product? p = await db.Products.FirstOrDefaultAsync(x => x.Id == productId);
        return p?.Price ?? 0m;   // this LINQ is repeated in 6 other services
    }
}
```

A repository moves that behind a seam so the domain depends on an interface.

### 2. Repository pattern: a collection-like interface

The interface reads like an in-memory collection. The concrete class hides the
store. Adding/Update/Delete mutate; reads return materialized results, NOT
`IQueryable<T>` (see anti-patterns for why).

```csharp
public sealed class Product
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public decimal Price { get; set; }
}

// Collection-like abstraction the domain depends on.
public interface IProductRepository
{
    Task AddAsync(Product product);
    Task<Product?> GetByIdAsync(int id);
    Task<IReadOnlyList<Product>> GetAllAsync();
    void Update(Product product);
    void Delete(Product product);
}
```

### 3. Concrete repository over EF Core (`DbContext` + `DbSet<T>`)

Inject the `DbContext`, operate on its `DbSet<Product>`. Note this repository does
NOT call `SaveChanges` itself in the multi-repository case — that belongs to the
Unit of Work. For a single-aggregate repository you may save here.

```csharp
using Microsoft.EntityFrameworkCore;

public sealed class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
    public DbSet<Product> Products => Set<Product>();
}

public sealed class ProductRepository(AppDbContext db) : IProductRepository
{
    public async Task AddAsync(Product product) => await db.Products.AddAsync(product);

    public async Task<Product?> GetByIdAsync(int id) =>
        await db.Products.FindAsync(id);

    public async Task<IReadOnlyList<Product>> GetAllAsync() =>
        await db.Products.AsNoTracking().ToListAsync();   // materialize, don't leak IQueryable

    public void Update(Product product) => db.Products.Update(product);

    public void Delete(Product product) => db.Products.Remove(product);
}
```

### 4. Generic Repository: `IRepository<T>` over `DbSet<T>`

When many entities share identical CRUD, a single generic base removes the
boilerplate. `GetDbSet()` uses `context.Set<T>()`; filtering takes an
`Expression<Func<T,bool>>` so EF Core translates it to SQL server-side.

```csharp
using System.Linq.Expressions;
using Microsoft.EntityFrameworkCore;

public interface IRepository<T> where T : class
{
    Task AddAsync(T entity);
    Task<T?> GetByIdAsync(int id);
    Task<IReadOnlyList<T>> GetAllAsync();
    Task<IReadOnlyList<T>> FindAsync(Expression<Func<T, bool>> predicate);
    void Update(T entity);
    void Delete(T entity);
}

public class Repository<T>(AppDbContext db) : IRepository<T> where T : class
{
    protected readonly AppDbContext Db = db;
    protected DbSet<T> Set => Db.Set<T>();   // DbSet<T> is itself a repository

    public async Task AddAsync(T entity) => await Set.AddAsync(entity);

    public async Task<T?> GetByIdAsync(int id) => await Set.FindAsync(id);

    public async Task<IReadOnlyList<T>> GetAllAsync() =>
        await Set.AsNoTracking().ToListAsync();

    public async Task<IReadOnlyList<T>> FindAsync(Expression<Func<T, bool>> predicate) =>
        await Set.AsNoTracking().Where(predicate).ToListAsync();   // translated to SQL

    public void Update(T entity) => Set.Update(entity);

    public void Delete(T entity) => Set.Remove(entity);
}
```

### 5. Specific repository extending the generic base

Pure generic repositories cannot express domain queries (`GetCheapProducts`).
Derive a specific repository from `Repository<T>` and add those methods. This
keeps shared CRUD generic while domain queries stay strongly named.

```csharp
public interface IProductSpecificRepository : IRepository<Product>
{
    Task<IReadOnlyList<Product>> GetBelowPriceAsync(decimal max);
}

public sealed class ProductSpecificRepository(AppDbContext db)
    : Repository<Product>(db), IProductSpecificRepository
{
    public async Task<IReadOnlyList<Product>> GetBelowPriceAsync(decimal max) =>
        await Set.AsNoTracking()
                 .Where(p => p.Price < max)
                 .OrderBy(p => p.Price)
                 .ToListAsync();
}
```

### 6. Generic Repository: pros and cons

| Pros | Cons |
| --- | --- |
| Eliminates duplicated CRUD across entities. | Encourages a lowest-common-denominator API that hides EF Core power (`Include`, projections, split queries). |
| One place to add cross-cutting behavior (logging, `AsNoTracking`). | A purely generic API often needs leaky escape hatches (`IQueryable`) anyway. |
| Easy to mock `IRepository<T>` in tests. | Over-abstracts when each entity actually needs different queries. |
| Specific repositories can extend it for domain queries. | Adds a layer that may forward 1:1 to `DbSet<T>` (ceremony). |

ALWAYS combine a generic base with specific repositories for real domain queries.
NEVER expose a generic repository that just re-implements `DbSet<T>` with no added
value.

### 7. The critique: EF Core is already Repository + Unit of Work

EF Core's `DbSet<T>` already IS a repository (`Add`, `Find`, `Remove`, LINQ
queries) and `DbContext` already IS a Unit of Work (it tracks changes and commits
them atomically with `SaveChanges`). Wrapping them in another repository can be
redundant ceremony.

```csharp
// EF Core out of the box — no custom repository needed.
await db.Products.AddAsync(new Product { Name = "Pen", Price = 2m });  // DbSet = repository
await db.SaveChangesAsync();                                           // DbContext = unit of work
Product? p = await db.Products.FindAsync(1);
```

Use it when / skip it when:

- USE a custom repository when: you must hide the ORM for swappability, you need to
  forbid arbitrary `IQueryable` queries, you centralize complex query/specification
  logic, or your test strategy requires mocking without any DB provider.
- SKIP it when: EF Core is your only store, you can test with the in-memory/SQLite
  provider, and the repository would forward 1:1 to `DbSet<T>`. Inject `DbContext`
  directly — it is already both patterns.

## .NET in the wild

- EF Core `DbSet<T>` — the framework's built-in repository: `Add`, `AddAsync`,
  `Find`/`FindAsync`, `Remove`, `Update`, plus LINQ `Where`/`FirstOrDefaultAsync`.
- EF Core `DbContext` — the framework's built-in Unit of Work: change tracking +
  `SaveChanges`/`SaveChangesAsync` committing everything in one transaction.
- `IQueryable<T>` — the deferred, provider-translated query abstraction repositories
  decide whether to expose (the leaky-abstraction debate) or to materialize into
  `IReadOnlyList<T>` before returning.
- `Microsoft.Extensions.Identity` `UserManager<TUser>` / `RoleManager<TRole>` —
  repository-like facades over an underlying `IUserStore<TUser>`.

## Anti-patterns (summary)

- NEVER return `IQueryable<T>` from a repository method — it leaks EF Core back to
  callers, who can then run un-reviewed N+1 or client-eval queries. Return
  materialized `IReadOnlyList<T>` (or expose a vetted specification API).
- NEVER add a repository whose every method forwards 1:1 to `DbSet<T>` — that is
  pure ceremony; inject `DbContext` directly.
- NEVER let a generic `IRepository<T>` be your ONLY data API — domain queries belong
  in specific repositories that extend it.
- NEVER call `SaveChanges` inside each repository when several repositories share one
  `DbContext` — coordinate the commit in a Unit of Work
  (see dotnet-pattern-architectural-unit-of-work).
- NEVER `new` a `DbContext` inside a repository — inject it so its scoped lifetime
  and disposal are managed by DI.
- NEVER pass `Func<T,bool>` where the method should take `Expression<Func<T,bool>>` —
  a `Func` forces client-side evaluation (loads the whole table); an `Expression`
  is translated to SQL.
- NEVER claim a repository makes you "database independent" while leaking
  EF-specific types (`DbSet`, `IQueryable`, tracking semantics) through the seam.

See `references/anti-patterns.md` for symptom, wrong code, why it fails, and the fix.

## Cross-references

- dotnet-pattern-architectural-unit-of-work — coordinates `SaveChanges` across many repositories in one transaction.
- dotnet-pattern-architectural-dependency-injection — how repositories and the `DbContext` are registered and injected.
- dotnet-pattern-creational-factory-method — when a repository needs to construct different concrete entities.
- dotnet-pattern-core-overview — how the architectural patterns relate.

## Sources

- https://dotnettutorials.net/lesson/repository-design-pattern-csharp/
- https://dotnettutorials.net/lesson/generic-repository-pattern-csharp/
- https://learn.microsoft.com/ef/core/
- https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbset-1
- https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontext
- https://learn.microsoft.com/dotnet/api/system.linq.iqueryable-1
- https://learn.microsoft.com/aspnet/core/data/ef-mvc/crud

Verified 2026-06-20.
