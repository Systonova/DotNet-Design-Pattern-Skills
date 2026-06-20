# Repository and Generic Repository: Complete Programs

Each program is copy-ready. Examples 1 and 2 use a plain in-memory `List<T>` so they
run with `dotnet run` on a bare console project. Examples 3 and 4 use EF Core's
in-memory provider; add the package first:

```
dotnet add package Microsoft.EntityFrameworkCore.InMemory
```

---

## Example 1: Classic Repository over an in-memory list (no dependencies)

Shows the collection-like interface hiding the store. Swapping the store later
(to EF Core) does not change `CatalogService`.

```csharp
namespace RepoDemo.Classic;

public sealed class Product
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public decimal Price { get; set; }
}

// Collection-like abstraction. Reads return materialized lists, never IQueryable.
public interface IProductRepository
{
    void Add(Product product);
    Product? GetById(int id);
    IReadOnlyList<Product> GetAll();
    void Update(Product product);
    void Delete(Product product);
}

// Concrete repository backed by a list. The domain never sees this type.
public sealed class InMemoryProductRepository : IProductRepository
{
    private readonly Dictionary<int, Product> _store = new();
    private int _nextId = 1;

    public void Add(Product product)
    {
        product.Id = _nextId++;
        _store[product.Id] = product;
    }

    public Product? GetById(int id) => _store.GetValueOrDefault(id);

    public IReadOnlyList<Product> GetAll() => _store.Values.ToList();

    public void Update(Product product) => _store[product.Id] = product;

    public void Delete(Product product) => _store.Remove(product.Id);
}

// Domain service depends only on the abstraction.
public sealed class CatalogService(IProductRepository repository)
{
    public void Seed()
    {
        repository.Add(new Product { Name = "Pen", Price = 2m });
        repository.Add(new Product { Name = "Notebook", Price = 5m });
    }

    public decimal TotalCatalogValue() => repository.GetAll().Sum(p => p.Price);
}

public static class Program
{
    public static void Main()
    {
        IProductRepository repo = new InMemoryProductRepository();
        var service = new CatalogService(repo);
        service.Seed();

        Console.WriteLine($"Products: {repo.GetAll().Count}");
        Console.WriteLine($"Total value: {service.TotalCatalogValue():C}");

        Product? pen = repo.GetById(1);
        if (pen is not null)
        {
            pen.Price = 3m;
            repo.Update(pen);
        }
        Console.WriteLine($"Pen price after update: {repo.GetById(1)!.Price:C}");
    }
}

// Expected console output (CurrentCulture en-US):
// Products: 2
// Total value: $7.00
// Pen price after update: $3.00
```

---

## Example 2: Mocking the repository in a unit-style test (testability benefit)

The repository seam lets domain logic be exercised with a hand-written fake — no
database, no framework. Demonstrates the central reason to introduce the pattern.

```csharp
namespace RepoDemo.Testable;

public sealed record Order(int Id, decimal Amount, bool IsPaid);

public interface IOrderRepository
{
    IReadOnlyList<Order> GetAll();
}

// System under test: pure domain logic over the repository abstraction.
public sealed class RevenueCalculator(IOrderRepository orders)
{
    public decimal PaidRevenue() => orders.GetAll().Where(o => o.IsPaid).Sum(o => o.Amount);
}

// Test double: an in-memory fake standing in for the real data store.
public sealed class FakeOrderRepository(IReadOnlyList<Order> seed) : IOrderRepository
{
    public IReadOnlyList<Order> GetAll() => seed;
}

public static class Program
{
    public static void Main()
    {
        var fake = new FakeOrderRepository(
        [
            new Order(1, 100m, IsPaid: true),
            new Order(2, 50m, IsPaid: false),
            new Order(3, 25m, IsPaid: true),
        ]);

        var calculator = new RevenueCalculator(fake);
        decimal revenue = calculator.PaidRevenue();

        Console.WriteLine($"Paid revenue: {revenue:C}");
        Console.WriteLine(revenue == 125m ? "PASS" : "FAIL");
    }
}

// Expected console output (en-US):
// Paid revenue: $125.00
// PASS
```

---

## Example 3: Generic Repository over EF Core (in-memory provider)

`IRepository<T>` / `Repository<T>` over `DbContext.Set<T>()`, with an
`Expression<Func<T,bool>>` filter that EF Core translates to a query.

```csharp
using System.Linq.Expressions;
using Microsoft.EntityFrameworkCore;

namespace RepoDemo.Generic;

public sealed class Product
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public decimal Price { get; set; }
}

public sealed class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
    public DbSet<Product> Products => Set<Product>();
}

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
    protected DbSet<T> Set => Db.Set<T>();

    public async Task AddAsync(T entity) => await Set.AddAsync(entity);
    public async Task<T?> GetByIdAsync(int id) => await Set.FindAsync(id);
    public async Task<IReadOnlyList<T>> GetAllAsync() =>
        await Set.AsNoTracking().ToListAsync();
    public async Task<IReadOnlyList<T>> FindAsync(Expression<Func<T, bool>> predicate) =>
        await Set.AsNoTracking().Where(predicate).ToListAsync();
    public void Update(T entity) => Set.Update(entity);
    public void Delete(T entity) => Set.Remove(entity);
}

public static class Program
{
    public static async Task Main()
    {
        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseInMemoryDatabase("repo-demo-generic")
            .Options;

        await using var db = new AppDbContext(options);
        IRepository<Product> repo = new Repository<Product>(db);

        await repo.AddAsync(new Product { Name = "Pen", Price = 2m });
        await repo.AddAsync(new Product { Name = "Desk", Price = 120m });
        await repo.AddAsync(new Product { Name = "Notebook", Price = 5m });
        await db.SaveChangesAsync();   // DbContext is the Unit of Work

        IReadOnlyList<Product> cheap = await repo.FindAsync(p => p.Price < 10m);
        Console.WriteLine($"Cheap products: {cheap.Count}");
        foreach (Product p in cheap.OrderBy(p => p.Price))
            Console.WriteLine($"  {p.Name} = {p.Price:C}");

        Console.WriteLine($"Total products: {(await repo.GetAllAsync()).Count}");
    }
}

// Expected console output (en-US):
// Cheap products: 2
//   Pen = $2.00
//   Notebook = $5.00
// Total products: 3
```

---

## Example 4: Specific repository extending the generic base, wired with DI

Combines the generic base, a specific repository adding a domain query, and the
`IServiceCollection` container registering the open generic plus the specific type.

```csharp
using System.Linq.Expressions;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

namespace RepoDemo.Specific;

public sealed class Product
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public decimal Price { get; set; }
    public required string Category { get; set; }
}

public sealed class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
    public DbSet<Product> Products => Set<Product>();
}

public interface IRepository<T> where T : class
{
    Task AddAsync(T entity);
    Task<IReadOnlyList<T>> GetAllAsync();
    Task<IReadOnlyList<T>> FindAsync(Expression<Func<T, bool>> predicate);
}

public class Repository<T>(AppDbContext db) : IRepository<T> where T : class
{
    protected readonly AppDbContext Db = db;
    protected DbSet<T> Set => Db.Set<T>();

    public async Task AddAsync(T entity) => await Set.AddAsync(entity);
    public async Task<IReadOnlyList<T>> GetAllAsync() =>
        await Set.AsNoTracking().ToListAsync();
    public async Task<IReadOnlyList<T>> FindAsync(Expression<Func<T, bool>> predicate) =>
        await Set.AsNoTracking().Where(predicate).ToListAsync();
}

// Specific repository: extends the generic base, adds a strongly named domain query.
public interface IProductRepository : IRepository<Product>
{
    Task<IReadOnlyList<Product>> GetByCategoryAsync(string category);
}

public sealed class ProductRepository(AppDbContext db)
    : Repository<Product>(db), IProductRepository
{
    public async Task<IReadOnlyList<Product>> GetByCategoryAsync(string category) =>
        await Set.AsNoTracking()
                 .Where(p => p.Category == category)
                 .OrderBy(p => p.Name)
                 .ToListAsync();
}

public static class Program
{
    public static async Task Main()
    {
        var services = new ServiceCollection();
        services.AddDbContext<AppDbContext>(o => o.UseInMemoryDatabase("repo-demo-specific"));
        services.AddScoped(typeof(IRepository<>), typeof(Repository<>)); // open generic
        services.AddScoped<IProductRepository, ProductRepository>();

        await using ServiceProvider provider = services.BuildServiceProvider();
        using IServiceScope scope = provider.CreateScope();

        var repo = scope.ServiceProvider.GetRequiredService<IProductRepository>();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();

        await repo.AddAsync(new Product { Name = "Pen", Price = 2m, Category = "Office" });
        await repo.AddAsync(new Product { Name = "Stapler", Price = 8m, Category = "Office" });
        await repo.AddAsync(new Product { Name = "Mouse", Price = 25m, Category = "Tech" });
        await db.SaveChangesAsync();

        IReadOnlyList<Product> office = await repo.GetByCategoryAsync("Office");
        Console.WriteLine($"Office products: {office.Count}");
        foreach (Product p in office)
            Console.WriteLine($"  {p.Name}");

        IReadOnlyList<Product> all = await repo.GetAllAsync();   // inherited from generic base
        Console.WriteLine($"All products: {all.Count}");
    }
}

// Expected console output:
// Office products: 2
//   Pen
//   Stapler
// All products: 3
```

---

## Sources

- https://dotnettutorials.net/lesson/repository-design-pattern-csharp/
- https://dotnettutorials.net/lesson/generic-repository-pattern-csharp/
- https://learn.microsoft.com/ef/core/providers/in-memory/
- https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbset-1
- https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontext
- https://learn.microsoft.com/dotnet/api/system.linq.expressions.expression-1
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.servicecollectionserviceextensions

Verified 2026-06-20.
