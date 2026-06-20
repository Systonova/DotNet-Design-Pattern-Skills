# Interface Segregation Principle: Anti-patterns

Each entry: the symptom, the WRONG code, why it fails in C#/.NET, and the FIX.

---

## 1. The throwing stub (fat interface forces unsupported members)

**Symptom:** An implementer satisfies interface members with `throw new NotImplementedException()` / `NotSupportedException` because the type cannot honor them.

**WRONG:**

```csharp
public interface IMachine
{
    void Print(string doc);
    void Scan(string doc);
    void Fax(string doc);
}

public sealed class SimplePrinter : IMachine
{
    public void Print(string doc) => Console.WriteLine(doc);
    public void Scan(string doc) => throw new NotSupportedException();  // lie
    public void Fax(string doc) => throw new NotSupportedException();   // lie
}
```

**Why it fails in .NET:** The compiler is satisfied, but the type's public surface now advertises `Scan`/`Fax`. Any caller holding an `IMachine` (or a `SimplePrinter`) can call them and crash at runtime. It is also a Liskov violation: the base contract says "this works," the subtype throws.

**FIX:** Split into role interfaces; implement only what the type supports.

```csharp
public interface IPrinter { void Print(string doc); }
public interface IScanner { void Scan(string doc); }
public interface IFax { void Fax(string doc); }

public sealed class SimplePrinter : IPrinter
{
    public void Print(string doc) => Console.WriteLine(doc);
}
```

---

## 2. The 20-method god interface (`IRepository` for everything)

**Symptom:** One interface accumulates every operation any client could want; read-only consumers depend on write methods they must not call.

**WRONG:**

```csharp
public interface IRepository<T>
{
    T? GetById(int id);
    IReadOnlyList<T> GetAll();
    void Add(T entity);
    void Update(T entity);
    void Delete(int id);
    void BulkInsert(IEnumerable<T> items);
    void SaveChanges();
    // ... and a dozen more
}

// A reporting service is forced to depend on Add/Update/Delete/SaveChanges.
public sealed class SalesReport(IRepository<Order> repo) { /* only reads */ }
```

**Why it fails in .NET:** The reporting service can accidentally call `Delete`, its mock must stub a dozen unused methods, and a change to `BulkInsert` recompiles every read-only consumer.

**FIX:** Segregate by client need.

```csharp
public interface IReadRepository<T> { T? GetById(int id); IReadOnlyList<T> GetAll(); }
public interface IWriteRepository<T> { void Add(T entity); void Delete(int id); }

public sealed class SalesReport(IReadRepository<Order> repo) { /* cannot mutate */ }
```

---

## 3. Asking for `IList<T>` when you only iterate

**Symptom:** A method parameter is typed to a wide interface though the method only enumerates, forcing callers to pass a mutable list and blocking arrays / LINQ results.

**WRONG:**

```csharp
public decimal Total(IList<Order> orders)   // demands index + mutation it never uses
{
    decimal sum = 0;
    foreach (var o in orders) sum += o.Total;
    return sum;
}

// Total(ordersArray);                  // does not compile: array is not IList<Order>-friendly here
// Total(query.Where(o => o.Paid));     // does not compile: LINQ returns IEnumerable<T>
```

**Why it fails in .NET:** It needlessly narrows the callers. The BCL deliberately splits `IEnumerable<T>` / `IReadOnlyCollection<T>` / `IReadOnlyList<T>` / `IList<T>` so each consumer depends on the least it needs.

**FIX:** Ask for the narrowest interface the method actually uses.

```csharp
public decimal Total(IEnumerable<Order> orders)
{
    decimal sum = 0;
    foreach (var o in orders) sum += o.Total;
    return sum;
}
// Now accepts arrays, List<T>, and LINQ pipelines alike.
```

---

## 4. Throwing default interface methods to keep a fat interface alive

**Symptom:** Using C# default interface methods to give unsupported members a default (often throwing) body, so implementers "don't have to" implement them — keeping the fat interface.

**WRONG:**

```csharp
public interface IMachine
{
    void Print(string doc);
    void Scan(string doc) => throw new NotSupportedException();  // smell preserved
    void Fax(string doc) => throw new NotSupportedException();
}

public sealed class SimplePrinter : IMachine
{
    public void Print(string doc) => Console.WriteLine(doc);
    // inherits throwing Scan/Fax
}
```

**Why it fails in .NET:** The printer still claims to be an `IMachine`; `Scan`/`Fax` are still callable through the interface and still throw. The capability still leaks into the abstraction. Default methods are for non-breaking interface evolution, not for masking missing capabilities.

**FIX:** Split the interface (see entry 1). Reserve default interface methods for genuinely optional, sensibly-defaulted members on an already-cohesive interface.

```csharp
public interface IPrinter
{
    void Print(string doc);
    void PrintAll(IEnumerable<string> docs)   // legitimate default: a convenience overload
    {
        foreach (var d in docs) Print(d);
    }
}
```

---

## 5. Over-segregation (fragmenting a cohesive interface)

**Symptom:** Splitting one cohesive capability into a separate interface per method, so every implementer must declare and wire up several interfaces that always travel together.

**WRONG:**

```csharp
public interface IHasId { int Id { get; } }
public interface IHasName { string Name { get; } }
public interface IHasEmail { string Email { get; } }

// Every consumer must juggle three interfaces for one cohesive concept.
public sealed class User : IHasId, IHasName, IHasEmail
{
    public int Id { get; init; }
    public string Name { get; init; } = "";
    public string Email { get; init; } = "";
}
```

**Why it fails in .NET:** ISP says split along *client needs*, not along *individual members*. These three are one cohesive identity always used together; fragmenting them adds ceremony and obscures the model without any client benefit.

**FIX:** Keep cohesive members in one interface; split only when clients genuinely use disjoint subsets.

```csharp
public interface IUser
{
    int Id { get; }
    string Name { get; }
    string Email { get; }
}
```

---

## 6. Typing the client to the fat interface

**Symptom:** Even after splitting, a client constructor still depends on the fat type (or the union of all roles) when it uses only one role.

**WRONG:**

```csharp
public sealed class PrintJob(MultiFunctionMachine machine)   // depends on the concrete fat type
{
    public void Run(string doc) => machine.Print(doc);       // only needs Print
}
```

**Why it fails in .NET:** The job is now coupled to a scanner+fax device, cannot accept a `SimplePrinter`, and its test double must be a full `MultiFunctionMachine`.

**FIX:** Depend on the narrowest role interface.

```csharp
public sealed class PrintJob(IPrinter printer)
{
    public void Run(string doc) => printer.Print(doc);
}
// Accepts SimplePrinter, MultiFunctionMachine, or a one-line mock of IPrinter.
```

## Sources

- https://dotnettutorials.net/lesson/interface-segregation-principle/
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ilist-1
- https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/default-interface-methods-versions

Verified 2026-06-20.
