---
name: dotnet-pattern-creational-abstract-factory
description: >
  Use when you need to create families of related objects that must vary
  together and stay compatible, e.g. "I have to swap a whole set of related
  components at once" or "my code keeps newing up a Windows button next to a Mac
  scrollbar and they don't match" or "I want one switch to pick a whole provider
  family (UI kit, DB provider, cloud vendor) at runtime".
  Prevents confusing Abstract Factory with Factory Method (one product vs a
  family), and prevents leaking concrete product types into client code.
  Covers families of related/dependent products, the AbstractFactory /
  ConcreteFactory / AbstractProduct / ConcreteProduct / Client participants,
  Abstract Factory vs Factory Method, and idiomatic .NET DI registration of
  factory families with runtime selection and keyed services. Targets C# 13 / .NET 10.
  Keywords: abstract factory, kit, factory of factories, family of objects,
  related products, product family, cross-platform widget kit, theme,
  swap whole provider, vary together, DbProviderFactory, keyed services,
  how do I create matching sets of objects, how do I pick a provider family at runtime,
  how do I make related objects come from the same source.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Abstract Factory Design Pattern

Provide an interface for creating families of related or dependent objects without specifying their concrete classes.

## Quick Reference

| GoF role | Responsibility | C# construct |
| --- | --- | --- |
| AbstractFactory | Declares creation methods, one per product | `interface IGuiFactory` |
| ConcreteFactory | Creates one coherent family of products | `sealed class WindowsFactory : IGuiFactory` |
| AbstractProduct | Interface for one kind of product | `interface IButton`, `interface ICheckbox` |
| ConcreteProduct | A product belonging to one family | `WindowsButton`, `MacButton` |
| Client | Uses only abstract factory + product interfaces | code that takes `IGuiFactory` |

Use when:

- A system must be independent of how its products are created and composed.
- You ship multiple product families and want exactly one configured at a time.
- Products in a family are designed to work together and MUST stay consistent.

Avoid when:

- You only ever create one product type (use Factory Method instead).
- The family rarely changes and a `new` is clearer (do not pre-abstract).
- New product *kinds* are added often: adding a method to `IGuiFactory` breaks
  every ConcreteFactory (the pattern's main liability).

## Decision Tree

```
Should I use Abstract Factory here?
├─ Do I create a SET of related objects that must match each other?
│   ├─ No  → one product only? → use Factory Method.
│   └─ Yes → continue.
├─ Will I have 2+ interchangeable families (Windows/Mac, SQL/Postgres, Stripe/PayPal)?
│   ├─ No  → a single Builder or plain construction is enough.
│   └─ Yes → continue.
└─ Must the client stay ignorant of concrete product classes?
    └─ Yes → Abstract Factory.

Abstract Factory vs Factory Method?
├─ ONE product, subclass decides which → Factory Method (inheritance, one method).
└─ A FAMILY of products, composed object decides → Abstract Factory
    (composition of several factory methods behind one interface).
```

## Structure

- AbstractFactory → `interface IGuiFactory` with `CreateButton()`, `CreateCheckbox()`.
- ConcreteFactory → `sealed class WindowsFactory : IGuiFactory`, `MacFactory`.
- AbstractProduct → `interface IButton`, `interface ICheckbox`.
- ConcreteProduct → `WindowsButton`/`MacButton`, `WindowsCheckbox`/`MacCheckbox`.
- Client → depends only on `IGuiFactory` and the product interfaces.

An Abstract Factory is literally a bundle of Factory Methods: each `CreateXxx`
is one factory method, grouped behind a single interface so a whole family is
selected at once.

## Patterns

### 1. Classic GoF Abstract Factory (cross-platform widget kit)

```csharp
public interface IButton { string Render(); }
public interface ICheckbox { string Render(); }

public sealed class WindowsButton : IButton { public string Render() => "[ Windows Button ]"; }
public sealed class WindowsCheckbox : ICheckbox { public string Render() => "[x] Windows Checkbox"; }
public sealed class MacButton : IButton { public string Render() => "( Mac Button )"; }
public sealed class MacCheckbox : ICheckbox { public string Render() => "(x) Mac Checkbox"; }

// AbstractFactory: one creation method per product kind in the family.
public interface IGuiFactory
{
    IButton CreateButton();
    ICheckbox CreateCheckbox();
}

public sealed class WindowsFactory : IGuiFactory
{
    public IButton CreateButton() => new WindowsButton();
    public ICheckbox CreateCheckbox() => new WindowsCheckbox();
}

public sealed class MacFactory : IGuiFactory
{
    public IButton CreateButton() => new MacButton();
    public ICheckbox CreateCheckbox() => new MacCheckbox();
}

// Client depends ONLY on abstractions; it cannot mix a WindowsButton with a MacCheckbox.
public sealed class Dialog(IGuiFactory factory)
{
    public string Paint() => $"{factory.CreateButton().Render()} {factory.CreateCheckbox().Render()}";
}
```

The Client never names a concrete product. Swapping `WindowsFactory` for
`MacFactory` changes the entire family at once and guarantees consistency.

### 2. Selecting the family at runtime

```csharp
public enum Platform { Windows, Mac }

public static class GuiFactorySelector
{
    public static IGuiFactory For(Platform platform) => platform switch
    {
        Platform.Windows => new WindowsFactory(),
        Platform.Mac => new MacFactory(),
        _ => throw new ArgumentOutOfRangeException(nameof(platform))
    };
}
```

The `switch` expression is exhaustive over the enum; the discard arm guards
future additions. This is the single decision point that picks the family.

### 3. Idiomatic .NET: register factory families in DI

In modern .NET you rarely hand-roll the selector. Register each ConcreteFactory
and resolve the configured one. `IGuiFactory` is the injected abstraction.

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<WindowsFactory>();
services.AddSingleton<MacFactory>();

// Bind the active family from configuration / options.
services.AddSingleton<IGuiFactory>(sp =>
    OperatingSystem.IsWindows()
        ? sp.GetRequiredService<WindowsFactory>()
        : sp.GetRequiredService<MacFactory>());

services.AddTransient<Dialog>();

using var provider = services.BuildServiceProvider();
Console.WriteLine(provider.GetRequiredService<Dialog>().Paint());
```

ALWAYS inject `IGuiFactory`, NEVER a concrete factory, so the family stays swappable.

### 4. Idiomatic .NET: keyed services (multiple families coexist)

When several families must be available at once, register them keyed and pick by key.

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddKeyedSingleton<IGuiFactory, WindowsFactory>("windows");
services.AddKeyedSingleton<IGuiFactory, MacFactory>("mac");

using var provider = services.BuildServiceProvider();
IGuiFactory mac = provider.GetRequiredKeyedService<IGuiFactory>("mac");
Console.WriteLine(new Dialog(mac).Paint());
```

`AddKeyedSingleton` / `GetRequiredKeyedService` (built in since .NET 8) replaces a
hand-written dictionary of factories. Prefer keyed services when the family is
chosen per request rather than once at startup.

## .NET in the wild

- `System.Data.Common.DbProviderFactory` is the canonical BCL Abstract Factory:
  `CreateConnection()`, `CreateCommand()`, `CreateParameter()` produce a matched
  family (`DbConnection`/`DbCommand`/`DbParameter`). `SqlClientFactory` and the
  Npgsql/SQLite factories are ConcreteFactories selected via
  `DbProviderFactories.GetFactory(...)`.
- A UI toolkit (the historical `System.Drawing` / WinForms vs WPF split, and
  cross-platform kits) is the textbook analogy: each platform supplies a coherent
  family of widgets.
- ASP.NET Core options-driven provider selection: bind `IOptions<T>` to choose
  which family of services (e.g. an email or storage provider) the container
  resolves, exactly like Pattern 3 above.

## Anti-patterns (summary)

- NEVER let the Client `new` a concrete product or cast to one; that defeats the family guarantee.
- NEVER mix products from different families (Windows button + Mac checkbox).
- NEVER use Abstract Factory for a single product; that is Factory Method.
- NEVER add a new product *kind* to the interface lightly; it breaks every ConcreteFactory.
- NEVER stuff unrelated creation methods into one factory (low cohesion, not a family).
- NEVER build a `switch` on platform type *inside* a product method; centralize selection in the factory.
- NEVER register concrete factories as the injected type; inject the `IGuiFactory` abstraction.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-creational-factory-method` — the single-product sibling; an Abstract Factory composes several.
- `dotnet-pattern-creational-builder` — use when one complex product is assembled step by step, not a family.
- `dotnet-pattern-architectural-dependency-injection` — the modern host for registering and selecting factory families.
- `dotnet-pattern-core-overview` — pattern catalog and category map.

## Sources

- https://dotnettutorials.net/lesson/abstract-factory-design-pattern-csharp/
- https://learn.microsoft.com/dotnet/api/system.data.common.dbproviderfactory
- https://learn.microsoft.com/dotnet/api/system.data.common.dbproviderfactories
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#keyed-services

Verified 2026-06-20.
