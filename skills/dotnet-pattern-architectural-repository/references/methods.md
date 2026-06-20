# Repository and Generic Repository: Participants, Structure, and API Surface

## Participants and responsibilities

| Role | Responsibility |
| --- | --- |
| Repository (abstraction) | Declares a collection-like interface (`Add`, `GetById`, `GetAll`, `Update`, `Delete`) for one entity/aggregate. Callers depend only on this. |
| Concrete Repository | Implements the abstraction against a real data store (EF Core `DbContext`/`DbSet<T>`, ADO.NET, Dapper, an in-memory list, or an HTTP API). Translates collection operations into store operations. |
| Generic Repository | `IRepository<T>` / `Repository<T>` — reusable CRUD plus `Expression<Func<T,bool>>` filtering over any `T` via `DbContext.Set<T>()`. |
| Specific Repository | Extends the generic base (`Repository<T>`) to add strongly named domain queries the generic API cannot express. |
| Data store | The hidden detail. EF Core: `DbContext` is the Unit of Work, `DbSet<T>` is the built-in repository. |
| Client | Domain/service/controller code injected with the repository interface; never references the store. |

The Repository pattern is a Domain-Driven Design / Patterns of Enterprise
Application Architecture pattern (Fowler/Evans), not a Gang of Four pattern. Its
intent: "Mediates between the domain and data mapping layers using a collection-like
interface for accessing domain objects."

## Text UML / ASCII class diagram

```
        +---------------------------+        +-----------------------------+
        | IProductRepository        |        | IRepository<T>              |
        | <<interface>>             |        | <<interface>>               |
        | + AddAsync(p)             |        | + AddAsync(T)               |
        | + GetByIdAsync(id)        |        | + GetByIdAsync(id)          |
        | + GetAllAsync()           |        | + GetAllAsync()             |
        | + Update(p)               |        | + FindAsync(Expression)     |
        | + Delete(p)               |        | + Update(T) / Delete(T)     |
        +-------------+-------------+        +--------------+--------------+
                      ^                                     ^
                      | implements                          | implements
        +-------------+-------------+        +--------------+--------------+
        | ProductRepository         |        | Repository<T>               |
        | - AppDbContext db         |        | # AppDbContext Db           |
        +-------------+-------------+        | # DbSet<T> Set => Db.Set<T> |
                      |                      +--------------+--------------+
                      | uses                                ^
                      v                                     | extends
        +---------------------------+        +--------------+--------------+
        | AppDbContext : DbContext  |        | ProductSpecificRepository   |
        | + DbSet<Product> Products | <------| : Repository<Product>,      |
        | (Unit of Work)            |  uses  |   IProductSpecificRepository |
        +---------------------------+        | + GetBelowPriceAsync(max)   |
                                             +-----------------------------+
```

`DbSet<T>` is itself a concrete repository and `DbContext` is itself a concrete Unit
of Work; a custom repository wraps them to add a domain-shaped seam.

## Consequences (benefits / liabilities)

| Benefits | Liabilities |
| --- | --- |
| Decouples domain/business logic from the data store and query language. | Over EF Core it can be redundant: `DbSet<T>` already is a repository, `DbContext` already is a Unit of Work. |
| Testability: mock the interface instead of standing up a database. | A generic-only API hides EF Core power (`Include`, projections, split queries). |
| Centralizes queries/specifications in one place; no copy-paste LINQ. | Risk of a leaky abstraction if `IQueryable<T>` is exposed. |
| Swap the data source (EF Core -> Dapper -> HTTP) behind one seam. | Adds a layer and indirection; 1:1 forwarders are pure ceremony. |
| Generic base removes CRUD boilerplate across many entities. | "Database independence" is a myth if EF-specific types leak through. |

## `Expression<Func<T,bool>>` vs `Func<T,bool>`

| Aspect | `Expression<Func<T,bool>>` | `Func<T,bool>` |
| --- | --- | --- |
| Represents | A data structure (expression tree) EF Core inspects | Compiled IL EF Core cannot inspect |
| EF Core behavior | Translated to SQL `WHERE`, filtered server-side | Forces client evaluation: the full table is loaded, then filtered in memory |
| Use in repository | ALWAYS for predicates that hit the database | Only for in-memory collections |

```csharp
// Correct: translated to SQL.
Task<IReadOnlyList<T>> FindAsync(System.Linq.Expressions.Expression<Func<T, bool>> predicate);

// Wrong for a DB repository: loads everything, filters in RAM.
Task<IReadOnlyList<T>> FindAsync(Func<T, bool> predicate);
```

## BCL / EF Core API surface that embodies the pattern

`DbSet<T>` (the built-in repository) — selected members:

```csharp
public abstract class DbSet<TEntity> : IQueryable<TEntity> where TEntity : class
{
    public virtual EntityEntry<TEntity> Add(TEntity entity);
    public virtual ValueTask<EntityEntry<TEntity>> AddAsync(
        TEntity entity, CancellationToken cancellationToken = default);
    public virtual TEntity? Find(params object?[]? keyValues);
    public virtual ValueTask<TEntity?> FindAsync(params object?[]? keyValues);
    public virtual EntityEntry<TEntity> Update(TEntity entity);
    public virtual EntityEntry<TEntity> Remove(TEntity entity);
    public virtual IQueryable<TEntity> AsNoTracking();   // extension in EF Core
}
```

`DbContext` (the built-in Unit of Work) — selected members:

```csharp
public class DbContext : IDisposable, IAsyncDisposable
{
    public virtual DbSet<TEntity> Set<TEntity>() where TEntity : class;
    public virtual int SaveChanges();
    public virtual Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
    public virtual ChangeTracker ChangeTracker { get; }
}
```

`IQueryable<T>` (the deferred query abstraction the repository decides to expose or
hide):

```csharp
public interface IQueryable<out T> : IEnumerable<T>, IQueryable
{
    Type ElementType { get; }
    System.Linq.Expressions.Expression Expression { get; }
    IQueryProvider Provider { get; }
}
```

## DI registration surface

Repositories are registered as scoped (the same lifetime as `DbContext`):

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

services.AddDbContext<AppDbContext>(o => o.UseSqlServer(connectionString)); // scoped
services.AddScoped<IProductRepository, ProductRepository>();
services.AddScoped(typeof(IRepository<>), typeof(Repository<>));            // open generic
services.AddScoped<IProductSpecificRepository, ProductSpecificRepository>();
```

`AddScoped(typeof(IRepository<>), typeof(Repository<>))` registers the OPEN generic
so any `IRepository<Product>`, `IRepository<Order>`, etc. resolves automatically.

## Relationship to other patterns

- Unit of Work coordinates `SaveChanges` across multiple repositories sharing one
  `DbContext` so they commit in a single transaction. See
  dotnet-pattern-architectural-unit-of-work.
- Dependency Injection supplies the `DbContext` and the repositories to clients with
  correct (scoped) lifetimes. See dotnet-pattern-architectural-dependency-injection.
- Factory Method can build the concrete entities a repository persists. See
  dotnet-pattern-creational-factory-method.
- Specification pattern is the usual companion that lets a generic repository accept
  reusable, composable query objects instead of leaking `IQueryable<T>`.

## Sources

- https://dotnettutorials.net/lesson/repository-design-pattern-csharp/
- https://dotnettutorials.net/lesson/generic-repository-pattern-csharp/
- https://learn.microsoft.com/ef/core/
- https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbset-1
- https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontext
- https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontext.savechanges
- https://learn.microsoft.com/dotnet/api/system.linq.iqueryable-1
- https://learn.microsoft.com/dotnet/api/system.linq.expressions.expression-1

Verified 2026-06-20.
