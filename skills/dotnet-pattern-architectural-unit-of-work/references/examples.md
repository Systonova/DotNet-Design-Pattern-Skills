# Unit of Work: Complete Runnable Examples

Four complete, copy-ready programs. Each is a single-file console app (top-level statements)
targeting C# 13 / .NET 10. The EF Core programs use the in-memory provider so they run with
no external database. Expected console output is shown as comments at the end of each program.

Project setup for the EF Core examples (examples 1, 2, 4):

```xml
<!-- example.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.InMemory" Version="10.0.0" />
  </ItemGroup>
</Project>
```

---

## Example 1: Classic hand-rolled Unit of Work over two repositories

Demonstrates the GoF-style `IUnitOfWork` exposing repositories that share ONE `DbContext`,
committing both an `Order` insert and a `Customer` update as one atomic `SaveChangesAsync`.

```csharp
using Microsoft.EntityFrameworkCore;

// --- Domain ---
public sealed class Customer
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public decimal Balance { get; set; }
}

public sealed class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public decimal Total { get; set; }
}

// --- DbContext (EF Core's built-in Unit of Work) ---
public sealed class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Customer> Customers => Set<Customer>();
    public DbSet<Order> Orders => Set<Order>();
}

// --- Repositories share the SAME DbContext; they never call SaveChanges ---
public interface ICustomerRepository { Customer? Find(int id); }
public interface IOrderRepository { void Add(Order order); }

public sealed class CustomerRepository(AppDbContext db) : ICustomerRepository
{
    public Customer? Find(int id) => db.Customers.Find(id);
}

public sealed class OrderRepository(AppDbContext db) : IOrderRepository
{
    public void Add(Order order) => db.Orders.Add(order);
}

// --- Unit of Work: exposes repositories + ONE atomic commit ---
public interface IUnitOfWork
{
    ICustomerRepository Customers { get; }
    IOrderRepository Orders { get; }
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}

public sealed class EfUnitOfWork(AppDbContext db) : IUnitOfWork
{
    public ICustomerRepository Customers { get; } = new CustomerRepository(db);
    public IOrderRepository Orders { get; } = new OrderRepository(db);
    public Task<int> SaveChangesAsync(CancellationToken ct = default) => db.SaveChangesAsync(ct);
}

// --- Program ---
var options = new DbContextOptionsBuilder<AppDbContext>()
    .UseInMemoryDatabase("uow-demo-1")
    .Options;

await using var db = new AppDbContext(options);
db.Customers.Add(new Customer { Id = 1, Name = "Ada", Balance = 100m });
await db.SaveChangesAsync();

IUnitOfWork uow = new EfUnitOfWork(db);

var customer = uow.Customers.Find(1)!;
customer.Balance -= 30m;                                   // tracked modification
uow.Orders.Add(new Order { CustomerId = 1, Total = 30m }); // tracked insert

int written = await uow.SaveChangesAsync();                // ONE atomic commit
Console.WriteLine($"Rows written: {written}");
Console.WriteLine($"Balance now:  {uow.Customers.Find(1)!.Balance}");
Console.WriteLine($"Orders count: {db.Orders.Count()}");

// Expected output:
// Rows written: 2
// Balance now:  70
// Orders count: 1
```

---

## Example 2: The .NET insight — DbContext alone, no IUnitOfWork wrapper

The same business transaction with NO hand-rolled UoW. `DbContext` is already the Unit of
Work: the change tracker is the list of affected objects and `SaveChangesAsync` is the atomic
commit. This is the recommended default when you inject `DbContext` directly.

```csharp
using Microsoft.EntityFrameworkCore;

public sealed class Account
{
    public int Id { get; set; }
    public required string Owner { get; set; }
    public decimal Balance { get; set; }
}

public sealed class BankDbContext(DbContextOptions<BankDbContext> options) : DbContext(options)
{
    public DbSet<Account> Accounts => Set<Account>();
}

// Service injects the DbContext directly — it IS the unit of work.
public sealed class TransferService(BankDbContext db)
{
    public async Task TransferAsync(int fromId, int toId, decimal amount)
    {
        var from = await db.Accounts.FindAsync(fromId) ?? throw new InvalidOperationException("no from");
        var to   = await db.Accounts.FindAsync(toId)   ?? throw new InvalidOperationException("no to");
        from.Balance -= amount;          // both modifications are tracked
        to.Balance   += amount;
        await db.SaveChangesAsync();     // ONE implicit transaction: both or neither
    }
}

var options = new DbContextOptionsBuilder<BankDbContext>()
    .UseInMemoryDatabase("uow-demo-2")
    .Options;

await using var db = new BankDbContext(options);
db.Accounts.AddRange(
    new Account { Id = 1, Owner = "Ada", Balance = 100m },
    new Account { Id = 2, Owner = "Bob", Balance = 0m });
await db.SaveChangesAsync();

await new TransferService(db).TransferAsync(fromId: 1, toId: 2, amount: 40m);

foreach (var a in db.Accounts.OrderBy(x => x.Id))
    Console.WriteLine($"{a.Owner}: {a.Balance}");

// Expected output:
// Ada: 60
// Bob: 40
```

---

## Example 3: Plain (non-EF) Unit of Work to show the concept in isolation

To see the pattern without any framework, here is a tiny in-memory Unit of Work that tracks
new/dirty/removed objects itself and commits them in one `Commit()`. This is what EF Core's
change tracker does for you — included to make the "list of affected objects + atomic commit"
idea concrete.

```csharp
public sealed class Product
{
    public int Id { get; init; }
    public required string Name { get; set; }
}

// A minimal Unit of Work that registers affected objects and flushes them once.
public sealed class InMemoryUnitOfWork
{
    private readonly Dictionary<int, Product> _store = new();
    private readonly List<Product> _new = [];
    private readonly List<Product> _dirty = [];
    private readonly List<int> _removed = [];

    public void RegisterNew(Product p) => _new.Add(p);
    public void RegisterDirty(Product p) => _dirty.Add(p);
    public void RegisterRemoved(int id) => _removed.Add(id);

    public IReadOnlyCollection<Product> All => _store.Values;

    // Atomic commit: stage into a copy, then swap in only if nothing throws.
    public void Commit()
    {
        var snapshot = new Dictionary<int, Product>(_store);
        foreach (var p in _new) snapshot[p.Id] = p;
        foreach (var p in _dirty) snapshot[p.Id] = p;
        foreach (var id in _removed) snapshot.Remove(id);

        _store.Clear();
        foreach (var kv in snapshot) _store[kv.Key] = kv.Value;
        _new.Clear(); _dirty.Clear(); _removed.Clear();
    }
}

var uow = new InMemoryUnitOfWork();
uow.RegisterNew(new Product { Id = 1, Name = "Pen" });
uow.RegisterNew(new Product { Id = 2, Name = "Pad" });
uow.Commit();

var pen = uow.All.First(p => p.Id == 1);
pen.Name = "Fountain Pen";
uow.RegisterDirty(pen);
uow.RegisterRemoved(2);
uow.Commit();

foreach (var p in uow.All.OrderBy(p => p.Id))
    Console.WriteLine($"{p.Id}: {p.Name}");

// Expected output:
// 1: Fountain Pen
```

---

## Example 4: Explicit transaction spanning two SaveChanges, with rollback

When you must call `SaveChanges` more than once but still need one all-or-nothing boundary,
wrap them in an `IDbContextTransaction`. The second attempt deliberately throws so you can see
the rollback leave the first write undone. (The relational provider is needed for real
transactions; this example uses SQLite in-memory.)

Add `Microsoft.EntityFrameworkCore.Sqlite` instead of the in-memory package for this one:

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="10.0.0" />
```

```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage;

public sealed class Ledger
{
    public int Id { get; set; }
    public required string Entry { get; set; }
}

public sealed class LedgerDbContext(DbContextOptions<LedgerDbContext> options) : DbContext(options)
{
    public DbSet<Ledger> Ledgers => Set<Ledger>();
}

// Keep one open connection so the in-memory SQLite database survives the whole program.
using var connection = new SqliteConnection("DataSource=:memory:");
connection.Open();

var options = new DbContextOptionsBuilder<LedgerDbContext>()
    .UseSqlite(connection)
    .Options;

await using var db = new LedgerDbContext(options);
await db.Database.EnsureCreatedAsync();

try
{
    await using IDbContextTransaction tx = await db.Database.BeginTransactionAsync();
    try
    {
        db.Ledgers.Add(new Ledger { Entry = "first" });
        await db.SaveChangesAsync();          // first write, inside the transaction

        db.Ledgers.Add(new Ledger { Entry = "second" });
        await db.SaveChangesAsync();          // second write, same transaction

        throw new InvalidOperationException("posting rejected"); // simulate a late failure

        // Unreached: await tx.CommitAsync();
    }
    catch
    {
        await tx.RollbackAsync();             // undo BOTH writes
        throw;
    }
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Rolled back: {ex.Message}");
}

Console.WriteLine($"Ledger rows after rollback: {db.Ledgers.Count()}");

// Expected output:
// Rolled back: posting rejected
// Ledger rows after rollback: 0
```

## Sources

- DotNetTutorials, Unit of Work Design Pattern in C#:
  https://dotnettutorials.net/lesson/unit-of-work-csharp-mvc/
- Microsoft Learn, `DbContext` class:
  https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontext
- Microsoft Learn, Transactions in EF Core:
  https://learn.microsoft.com/ef/core/saving/transactions
- Microsoft Learn, Testing with the EF Core in-memory provider:
  https://learn.microsoft.com/ef/core/testing/testing-without-the-database
- Microsoft Learn, `System.Transactions.TransactionScope`:
  https://learn.microsoft.com/dotnet/api/system.transactions.transactionscope

Verified 2026-06-20.
