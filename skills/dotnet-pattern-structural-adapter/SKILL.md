---
name: dotnet-pattern-structural-adapter
description: >
  Use when you must make an existing class work with code that expects a
  different interface, e.g. "I have a third-party SDK / legacy class I cannot
  change but my code calls a different method shape" or "I need to plug an
  incompatible API into my interface so dependency injection can swap it".
  Prevents confusing Adapter with Facade (simplify a subsystem), Decorator (add
  behavior, same interface), and Proxy (control access, same interface) — all
  look like wrappers but differ in intent.
  Covers the Adapter pattern (Target/Adaptee/Adapter/Client), Object Adapter
  (composition, preferred in C#) vs Class Adapter (inheritance), the two-way
  adapter, adapting legacy/third-party APIs you cannot modify, and wrapping a
  vendor SDK behind your own interface for DI/testing. Targets C# 13 / .NET 10.
  Keywords: adapter pattern, wrapper, interface mismatch, incompatible interface,
  convert interface, legacy API, third-party SDK, vendor lock-in, object adapter,
  class adapter, two-way adapter, glue code, shim, how do I make an existing class
  fit an interface it does not implement, how do I wrap a library I cannot change.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Adapter Design Pattern

Convert the interface of a class into another interface clients expect; Adapter
lets classes work together that could not otherwise because of incompatible
interfaces.

## Quick Reference

| GoF role | C# construct                                                          |
| -------- | -------------------------------------------------------------------- |
| Target   | `interface IReportSource` — the interface the Client already calls   |
| Adaptee  | `sealed class LegacyXmlApi` — the existing/foreign class to reuse     |
| Adapter  | `sealed class XmlToReportAdapter : IReportSource` — translates calls  |
| Client   | Code that depends only on `IReportSource`, unaware of the Adaptee     |

| Use when                                                       | Avoid when                                                  |
| -------------------------------------------------------------- | ----------------------------------------------------------- |
| You must reuse a class whose interface does not match yours     | You own both sides — just change one interface to match     |
| The Adaptee is third-party/legacy and you cannot edit it        | You want to add behavior, not translate (use Decorator)     |
| You want to hide a vendor SDK behind your own DI-friendly type  | You want to simplify a whole subsystem (use Facade)         |
| Several incompatible classes must present one common interface  | You want to control access/lifetime (use Proxy)             |

## Decision Tree

```
Should I use Adapter here?
|
+-- Does a class with the behavior I need already exist?
|     NO  -> nothing to adapt; write the implementation directly.
|     YES -> continue
|
+-- Does its interface match what my client code expects?
|     YES -> just call it; no adapter needed.
|     NO  -> continue
|
+-- Can I change the existing class (it is mine)?
|     YES -> prefer changing it to match; an adapter is glue you would not need.
|     NO  (third-party / legacy / shared) -> Adapter is the right tool. Continue.
|
+-- Do I have an instance, or only a type/closed hierarchy?
      INSTANCE held at runtime -> Object Adapter (composition). Preferred in C#.
      Need to override/extend the Adaptee's virtuals -> Class Adapter (inheritance).
```

```
Adapter vs Facade vs Decorator vs Proxy (all are wrappers)?
|
+-- Goal is to CHANGE the interface to a different one the client wants -> Adapter.
+-- Goal is to give a SIMPLER interface over a complex subsystem        -> Facade.
+-- Goal is to ADD behavior while keeping the SAME interface            -> Decorator.
+-- Goal is to CONTROL access (lazy/remote/protect) same interface      -> Proxy.
```

## Structure

- **Target** -> `interface IReportSource`: the domain interface the Client uses.
- **Adaptee** -> `sealed class LegacyXmlApi`: the existing class with the useful
  behavior but the wrong method shape; you cannot (or will not) modify it.
- **Adapter** -> `sealed class XmlToReportAdapter : IReportSource`: implements
  Target, holds (Object Adapter) or extends (Class Adapter) the Adaptee, and
  translates each Target call into one or more Adaptee calls.
- **Client** -> depends only on `IReportSource`; it never names the Adaptee, so the
  Adapter is the single seam that absorbs the incompatibility.

## Patterns

### 1. Object Adapter via composition (classic GoF, preferred in C#)

The Adapter *holds* an Adaptee instance and forwards translated calls. Composition
works even when the Adaptee is `sealed` (most BCL/third-party types are), and lets
one adapter wrap many different concrete Adaptees. ALWAYS prefer this in C#.

```csharp
// Target: what the client wants to call.
public interface ITemperatureSensor
{
    double GetCelsius();
}

// Adaptee: existing class, wrong units and method name. We cannot change it.
public sealed class FahrenheitProbe
{
    public double ReadFahrenheit() => 98.6;
}

// Adapter: implements Target, composes the Adaptee, translates.
public sealed class FahrenheitProbeAdapter(FahrenheitProbe probe) : ITemperatureSensor
{
    public double GetCelsius() => (probe.ReadFahrenheit() - 32) * 5 / 9;
}
```

```csharp
ITemperatureSensor sensor = new FahrenheitProbeAdapter(new FahrenheitProbe());
Console.WriteLine($"{sensor.GetCelsius():F1}"); // 37.0
```

### 2. Class Adapter via inheritance

The Adapter *inherits* the Adaptee and *implements* the Target. C# has no multiple
class inheritance, so this only works because Target is an interface. Use it when
you must override the Adaptee's `virtual`/`protected` members. It is more coupled
and impossible when the Adaptee is `sealed`, so it is the second choice.

```csharp
public interface ITemperatureSensor
{
    double GetCelsius();
}

// Adaptee is NOT sealed and exposes a virtual we want to keep accessible.
public class FahrenheitProbe
{
    public virtual double ReadFahrenheit() => 98.6;
}

// Class Adapter: extends the Adaptee, implements the Target.
public sealed class FahrenheitProbeClassAdapter : FahrenheitProbe, ITemperatureSensor
{
    public double GetCelsius() => (ReadFahrenheit() - 32) * 5 / 9; // calls inherited member
}
```

### 3. Adapting a legacy / third-party API you cannot change

The headline use: a vendor or legacy class gives you behavior in the wrong shape.
The Adapter is the only place that knows the foreign type, so a future vendor swap
touches exactly one class.

```csharp
// Adaptee: a sealed third-party type with its own naming and result shape.
public sealed class AcmePaymentSdk
{
    public string Charge(decimal amountCents, string token) => $"ACME-OK-{amountCents}";
}

// Target: your domain interface.
public interface IPaymentGateway
{
    bool Pay(decimal dollars, string customerToken);
}

// Adapter: dollars -> cents, string result -> bool; isolates the SDK.
public sealed class AcmePaymentAdapter(AcmePaymentSdk sdk) : IPaymentGateway
{
    public bool Pay(decimal dollars, string customerToken)
    {
        string result = sdk.Charge(dollars * 100, customerToken);
        return result.StartsWith("ACME-OK", StringComparison.Ordinal);
    }
}
```

### 4. Two-way adapter

A two-way adapter implements *both* interfaces, so it is usable as either type. This
lets two clients — each expecting a different interface — share one object. In C# you
implement both interfaces on one class.

```csharp
public interface ICelsius { double Celsius { get; } }
public interface IFahrenheit { double Fahrenheit { get; } }

// One object, usable as ICelsius by one client and IFahrenheit by another.
public sealed class TwoWayTemperature(double celsius) : ICelsius, IFahrenheit
{
    public double Celsius => celsius;
    public double Fahrenheit => celsius * 9 / 5 + 32;
}
```

```csharp
var t = new TwoWayTemperature(100);
ICelsius asC = t;
IFahrenheit asF = t;
Console.WriteLine($"{asC.Celsius} / {asF.Fahrenheit}"); // 100 / 212
```

### 5. Idiomatic .NET: wrap a vendor SDK behind your own interface for DI

The modern .NET form is the SDK-wrapping adapter registered in the DI container.
Your code depends on the abstraction; tests inject a fake; production injects the
adapter. This is the same pattern, made testable. PREFER this whenever you take a
dependency on a third-party SDK.

```csharp
using Microsoft.Extensions.DependencyInjection;

public interface IEmailSender
{
    Task SendAsync(string to, string subject, string body);
}

public sealed class SendGridClient // pretend vendor SDK type
{
    public Task<int> DeliverAsync(string recipient, string text) => Task.FromResult(202);
}

public sealed class SendGridEmailAdapter(SendGridClient client) : IEmailSender
{
    public async Task SendAsync(string to, string subject, string body) =>
        await client.DeliverAsync(to, $"{subject}\n\n{body}");
}

// Registration: the rest of the app sees only IEmailSender.
// services.AddSingleton<SendGridClient>();
// services.AddSingleton<IEmailSender, SendGridEmailAdapter>();
```

### 6. Idiomatic .NET: a delegate / lambda as a lightweight adapter

When the Target is a single-method interface or a delegate, a lambda *is* the
adapter — no class needed. `Enumerable.Select` adapting one element shape to another
is exactly this. Use it for trivial, one-call translations.

```csharp
Func<string, int> lengthAdapter = s => s.Length; // adapts string -> int

string[] words = ["adapter", "pattern"];
int[] lengths = [.. words.Select(lengthAdapter)];
Console.WriteLine(string.Join(",", lengths)); // 7,7
```

## .NET in the wild

- **`StreamReader` / `StreamWriter` over `Stream`**: `StreamReader` adapts the
  byte-oriented `Stream` (the Adaptee) into the character-oriented `TextReader`
  Target, so `ReadLine()` works on raw bytes. The textbook Object Adapter in the BCL.
- **`System.Data` `DbDataAdapter` / `SqlDataAdapter`**: adapts a `DbCommand` /
  result set into a `DataSet`/`DataTable`, bridging the connected ADO.NET model to
  the disconnected one — the type literally named *Adapter*.
- **COM interop / `System.Runtime.InteropServices.Marshal`**: Runtime Callable
  Wrappers adapt COM interfaces into .NET-callable objects; `Marshal` adapts managed
  and unmanaged representations.
- **`Enumerable.Cast<T>()` / `OfType<T>()`**: adapt a non-generic `IEnumerable`
  (e.g. legacy `ArrayList`) into a typed `IEnumerable<T>` the LINQ Target expects.
- **Wrapping any vendor SDK behind your own DI interface**: the ubiquitous modern
  Adapter — `IEmailSender`, `IPaymentGateway`, `IClock` over `DateTime.UtcNow`.

## Anti-patterns (summary)

- NEVER reach for Adapter when you own both sides — change one interface to match
  instead of adding permanent glue.
- NEVER put business logic, retries, or validation in an Adapter; its only job is
  translation. Extra behavior means you wanted a Decorator.
- NEVER use a Class Adapter when an Object Adapter works — inheritance couples you to
  the Adaptee's type and breaks the moment it is `sealed`.
- NEVER let Adaptee types leak through the Target's signatures (return the SDK's own
  result/exception types) — that defeats the isolation the Adapter exists to provide.
- NEVER build a "god adapter" that fans out to many unrelated subsystems — that is a
  Facade, and bundling them hides real coupling.
- NEVER swallow or re-wrap Adaptee exceptions without mapping them to your domain's
  error shape; callers of the Target must not have to catch vendor exceptions.
- NEVER add an Adapter just to rename one method on a type you control — that is
  ceremony, not abstraction.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-structural-facade` — simplify a whole subsystem behind one easy
  interface (Adapter changes shape; Facade reduces complexity).
- `dotnet-pattern-structural-decorator` — add behavior while keeping the same
  interface (Adapter changes the interface; Decorator preserves it).
- `dotnet-pattern-structural-proxy` — control access to an object behind the same
  interface (lazy, remote, protection).
- `dotnet-pattern-structural-bridge` — separate an abstraction from its
  implementation up front (Bridge is designed-in; Adapter is retrofitted).
- `dotnet-pattern-core-overview` — the catalog and how the structural patterns relate.

## Sources

- DotNetTutorials, Adapter Design Pattern in C#:
  https://dotnettutorials.net/lesson/adapter-design-pattern/
- Microsoft Learn, `StreamReader`:
  https://learn.microsoft.com/dotnet/api/system.io.streamreader
- Microsoft Learn, `System.Data.Common.DbDataAdapter`:
  https://learn.microsoft.com/dotnet/api/system.data.common.dbdataadapter
- Microsoft Learn, `Enumerable.Cast`:
  https://learn.microsoft.com/dotnet/api/system.linq.enumerable.cast
- Microsoft Learn, `System.Runtime.InteropServices.Marshal`:
  https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshal
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
