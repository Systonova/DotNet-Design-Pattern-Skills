# Adapter: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role    | Responsibility                                                                                      |
| ------- | -------------------------------------------------------------------------------------------------- |
| Target  | Defines the domain-specific interface the Client uses. In C#: an `interface` (e.g. `ITemperatureSensor`). |
| Adaptee | The existing class with the needed behavior but an incompatible interface; usually third-party/legacy and not editable. |
| Adapter | Implements `Target` and translates its calls into calls on the Adaptee. Object Adapter holds the Adaptee; Class Adapter inherits it. |
| Client  | Collaborates with objects conforming to `Target`. It never references the Adaptee, so the Adapter is the only seam aware of the foreign type. |

The Adapter is the single place that knows both the Target and the Adaptee. All
incompatibility — naming, units, parameter order, result shape, error model — is
absorbed there, so the Client and the Adaptee stay independent.

## Text UML / ASCII class diagram

### Object Adapter (composition — preferred in C#)

```
   Client ----uses----> +-------------------+
                        |  <<interface>>    |
                        |     Target        |
                        +-------------------+
                        | + Request()       |
                        +---------+---------+
                                  ^ implements
                                  |
                        +---------+---------+        holds        +----------------+
                        |     Adapter       |------------------->|    Adaptee     |
                        +-------------------+   (composition)    +----------------+
                        | - adaptee : Adaptee|                    | + SpecificReq()|
                        | + Request()        |                    +----------------+
                        |    => adaptee       |
                        |       .SpecificReq()|
                        +-------------------+
```

### Class Adapter (inheritance)

```
   Client ----uses----> +-------------------+        +----------------+
                        |  <<interface>>    |        |    Adaptee     |
                        |     Target        |        +----------------+
                        +-------------------+        | + SpecificReq()|
                        | + Request()       |        +-------+--------+
                        +---------+---------+                ^ extends
                                  ^ implements               |
                                  |          +---------------+
                        +---------+----------+----+
                        |        Adapter          |
                        +-------------------------+
                        | + Request()             |
                        |    => SpecificReq()     |  (inherited member)
                        +-------------------------+
```

C# allows the Class Adapter only because `Target` is an interface: a class may
extend one base class (the Adaptee) and implement any number of interfaces.

### Two-way adapter

```
   ClientA --uses--> ICelsius ─┐
                                ├──► +---------------------+
   ClientB --uses--> IFahrenheit┘    |  TwoWayTemperature  |  (implements BOTH)
                                     +---------------------+
                                     | + Celsius           |
                                     | + Fahrenheit        |
                                     +---------------------+
```

## Object Adapter vs Class Adapter

| Dimension                  | Object Adapter (composition)                 | Class Adapter (inheritance)                       |
| -------------------------- | -------------------------------------------- | ------------------------------------------------- |
| Mechanism                  | Holds an Adaptee instance, forwards calls    | Extends the Adaptee, implements the Target        |
| Works if Adaptee is sealed | Yes                                          | No (cannot inherit a `sealed` class)              |
| Can adapt subclasses too   | Yes — wrap any instance, including subtypes  | No — bound to the one Adaptee type at compile time |
| Override Adaptee virtuals  | No (it is composed, not a subtype)           | Yes — can override `virtual`/`protected` members  |
| Coupling                   | Looser; depends only on the Adaptee's API    | Tighter; inherits the Adaptee's whole surface     |
| Recommended in C#          | Default choice                               | Only when you must override the Adaptee's members |

## BCL / framework API surface that embodies Adapter

### `System.IO.StreamReader` adapts `Stream` to `TextReader`

```csharp
namespace System.IO
{
    public abstract class TextReader        // Target
    {
        public virtual string? ReadLine();
        public virtual int Read();
    }

    public class StreamReader : TextReader  // Adapter
    {
        public StreamReader(Stream stream);  // Adaptee passed in (composition)
        // translates byte reads on Stream into decoded char reads
    }

    public abstract class Stream { /* Adaptee: byte-oriented */ }
}
```

`StreamReader` is an Object Adapter: it composes a `Stream` and presents the
character-oriented `TextReader` interface the Client expects.

### `System.Data.Common.DbDataAdapter`

```csharp
namespace System.Data.Common
{
    public abstract class DbDataAdapter : DataAdapter
    {
        public override int Fill(DataSet dataSet);     // pulls from a DbCommand into a DataSet
        public override int Update(DataSet dataSet);   // pushes DataSet changes back
        public DbCommand? SelectCommand { get; set; }
    }
}
```

Adapts the connected command/reader model (`DbCommand`, `DbDataReader`) into the
disconnected `DataSet`/`DataTable` model.

### `System.Linq.Enumerable.Cast` / `OfType` adapt non-generic to generic

```csharp
namespace System.Linq
{
    public static class Enumerable
    {
        public static IEnumerable<TResult> Cast<TResult>(this IEnumerable source);
        public static IEnumerable<TResult> OfType<TResult>(this IEnumerable source);
    }
}
```

Adapts a legacy non-generic `IEnumerable` (e.g. `ArrayList`) into the typed
`IEnumerable<T>` that the LINQ Target requires. `Cast` throws on a bad element;
`OfType` filters to matching elements.

### COM interop / `Marshal`

The CLR generates a Runtime Callable Wrapper that adapts a COM interface into a
.NET object; `System.Runtime.InteropServices.Marshal` provides primitives
(`Marshal.GetObjectForIUnknown`, `Marshal.PtrToStructure`, etc.) that adapt between
managed and unmanaged representations.

## Consequences (benefits and liabilities)

| Benefits                                                          | Liabilities                                                          |
| ---------------------------------------------------------------- | ------------------------------------------------------------------- |
| Reuse an existing class whose interface does not match            | Adds an indirection layer and one more type to maintain             |
| Isolates the Client from third-party/legacy types (one seam)      | Object Adapter cannot override the Adaptee's behavior               |
| Lets unrelated classes present a single common interface          | Class Adapter is tightly coupled and fails on `sealed` Adaptees     |
| Makes vendor SDKs mockable for tests via your own interface        | Translating rich result/error models can be lossy or verbose        |
| A future vendor swap touches only the Adapter                      | Over-use produces a maze of thin pass-through wrappers              |

## Relationship to other patterns

- **Facade**: defines a *new, simpler* interface over a whole subsystem; Adapter
  makes an *existing* class fit an *existing* interface. Facade reduces complexity;
  Adapter reconciles incompatibility.
- **Decorator**: keeps the *same* interface and adds responsibilities; Adapter
  changes the interface and (ideally) adds none.
- **Proxy**: keeps the *same* interface and controls access (lazy, remote,
  protection); Adapter changes the interface.
- **Bridge**: separates an abstraction from its implementation by *design, up front*;
  Adapter is applied *after the fact* to make unrelated code cooperate.

## Sources

- DotNetTutorials, Adapter Design Pattern in C#:
  https://dotnettutorials.net/lesson/adapter-design-pattern/
- Microsoft Learn, `StreamReader`:
  https://learn.microsoft.com/dotnet/api/system.io.streamreader
- Microsoft Learn, `TextReader`:
  https://learn.microsoft.com/dotnet/api/system.io.textreader
- Microsoft Learn, `System.Data.Common.DbDataAdapter`:
  https://learn.microsoft.com/dotnet/api/system.data.common.dbdataadapter
- Microsoft Learn, `Enumerable.Cast`:
  https://learn.microsoft.com/dotnet/api/system.linq.enumerable.cast
- Microsoft Learn, `Enumerable.OfType`:
  https://learn.microsoft.com/dotnet/api/system.linq.enumerable.oftype
- Microsoft Learn, `System.Runtime.InteropServices.Marshal`:
  https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshal

Verified 2026-06-20.
