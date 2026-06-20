# Abstract Factory: Anti-patterns

Each entry: symptom, WRONG code, why it fails in C#/.NET, the FIX.

## 1. Client news up concrete products (family guarantee lost)

Symptom: the Client references concrete product classes directly, so families can
no longer be swapped or kept consistent.

WRONG:

```csharp
public sealed class Dialog
{
    public string Paint()
    {
        IButton button = new WindowsButton();   // hard-coded family
        ICheckbox checkbox = new WindowsCheckbox();
        return $"{button.Render()} {checkbox.Render()}";
    }
}
```

Why it fails: the whole point of Abstract Factory is to decouple the Client from
concrete classes. Hard-coding `WindowsButton` makes the Client untestable and
unportable; the Mac family can never be substituted without editing the Client.

FIX: inject the AbstractFactory and create through it.

```csharp
public sealed class Dialog(IGuiFactory factory)
{
    public string Paint() =>
        $"{factory.CreateButton().Render()} {factory.CreateCheckbox().Render()}";
}
```

## 2. Mixing products from different families

Symptom: products from two factories are combined, breaking the consistency the
pattern exists to enforce.

WRONG:

```csharp
IGuiFactory win = new WindowsFactory();
IGuiFactory mac = new MacFactory();
IButton button = win.CreateButton();
ICheckbox checkbox = mac.CreateCheckbox();   // mismatched family!
```

Why it fails: a Windows button next to a Mac checkbox is exactly the inconsistency
Abstract Factory prevents. The compiler allows it because both satisfy the product
interfaces, so the bug is silent.

FIX: create every product of a request from one factory instance, then pass that
single factory around.

```csharp
IGuiFactory factory = new WindowsFactory();
IButton button = factory.CreateButton();
ICheckbox checkbox = factory.CreateCheckbox();   // same family, guaranteed
```

## 3. Using Abstract Factory for a single product

Symptom: an `IGuiFactory` with one `CreateButton()` and one implementation,
introduced "for flexibility" that never arrives.

WRONG:

```csharp
public interface IButtonFactory { IButton CreateButton(); }      // only ever one product
public sealed class ButtonFactory : IButtonFactory               // only ever one impl
{
    public IButton CreateButton() => new WindowsButton();
}
```

Why it fails: with one product kind and one family this is not Abstract Factory at
all; it is ceremony. If subclasses should decide the product, that is Factory
Method; if there is genuinely one type, just call `new`.

FIX: use Factory Method (one creation method, varied by subclass) or plain
construction.

```csharp
// Factory Method: one product, the subclass decides which.
public abstract class ButtonCreator
{
    public abstract IButton CreateButton();   // single factory method
}
public sealed class WindowsButtonCreator : ButtonCreator
{
    public override IButton CreateButton() => new WindowsButton();
}
```

See `dotnet-pattern-creational-factory-method`.

## 4. Adding product kinds carelessly (interface explosion breaks families)

Symptom: a new `CreateMenu()` is added to `IGuiFactory`; every ConcreteFactory now
fails to compile until updated, and external implementers break.

WRONG:

```csharp
public interface IGuiFactory
{
    IButton CreateButton();
    ICheckbox CreateCheckbox();
    IMenu CreateMenu();   // every existing ConcreteFactory must change
}
```

Why it fails: this is the pattern's documented liability. Widening the
AbstractFactory is a breaking change for all families, including third-party ones.

FIX: keep the family interface small and stable. If new kinds are added often,
prefer a registry/DI approach where products are resolved by type, or accept a
default-implemented extension point so existing factories keep compiling.

```csharp
public interface IGuiFactory
{
    IButton CreateButton();
    ICheckbox CreateCheckbox();
    // Non-breaking extension: default returns null/empty until a family overrides it.
    IMenu? CreateMenu() => null;
}
```

## 5. Branching on platform inside product logic instead of in the factory

Symptom: a `switch` on platform appears scattered through product methods rather
than being resolved once when the family is chosen.

WRONG:

```csharp
public sealed class Button(Platform platform) : IButton
{
    public string Render() => platform switch   // selection logic leaked into product
    {
        Platform.Windows => "[ Windows Button ]",
        Platform.Mac => "( Mac Button )",
        _ => throw new ArgumentOutOfRangeException(nameof(platform))
    };
}
```

Why it fails: the platform branch repeats in every product, so adding a family
means editing many `switch` statements. The selection point is no longer single.

FIX: select the ConcreteFactory once; each ConcreteProduct stays branch-free.

```csharp
public sealed class WindowsButton : IButton { public string Render() => "[ Windows Button ]"; }
public sealed class MacButton : IButton { public string Render() => "( Mac Button )"; }
// One switch in the selector / DI registration picks the family.
```

## 6. Registering the concrete factory as the injected type

Symptom: DI consumers depend on `WindowsFactory` directly, so the family can no
longer be swapped at composition root.

WRONG:

```csharp
services.AddSingleton<WindowsFactory>();
public sealed class Dialog(WindowsFactory factory) { /* ... */ }   // concrete dependency
```

Why it fails: injecting the concrete factory recreates the coupling Abstract
Factory removes. Tests cannot substitute a fake family, and switching platforms
means editing every consumer.

FIX: register and inject the `IGuiFactory` abstraction; bind the concrete family
once at the composition root.

```csharp
services.AddSingleton<IGuiFactory, WindowsFactory>();
public sealed class Dialog(IGuiFactory factory) { /* ... */ }       // abstract dependency
```

See `dotnet-pattern-architectural-dependency-injection`.

## Sources

- https://dotnettutorials.net/lesson/abstract-factory-design-pattern-csharp/
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- https://learn.microsoft.com/dotnet/csharp/language-reference/proposals/csharp-8.0/default-interface-methods

Verified 2026-06-20.
