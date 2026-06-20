# Abstract Factory: Complete Runnable Examples

Each program is self-contained. Save as `Program.cs` in a `net10.0` console
project (`<LangVersion>13</LangVersion>`) and run with `dotnet run`. Programs 3
and 4 also need a `PackageReference` to `Microsoft.Extensions.DependencyInjection`.

## Example 1: Classic GoF widget kit (families that must vary together)

```csharp
namespace AbstractFactory.Classic;

public interface IButton { string Render(); }
public interface ICheckbox { string Render(); }

public sealed class WindowsButton : IButton { public string Render() => "[ Windows Button ]"; }
public sealed class WindowsCheckbox : ICheckbox { public string Render() => "[x] Windows Checkbox"; }
public sealed class MacButton : IButton { public string Render() => "( Mac Button )"; }
public sealed class MacCheckbox : ICheckbox { public string Render() => "(x) Mac Checkbox"; }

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

// Client: depends only on abstractions, so it cannot mix families.
public sealed class Dialog(IGuiFactory factory)
{
    public string Paint() => $"{factory.CreateButton().Render()} {factory.CreateCheckbox().Render()}";
}

public static class Program
{
    public static void Main()
    {
        IGuiFactory windows = new WindowsFactory();
        IGuiFactory mac = new MacFactory();

        Console.WriteLine(new Dialog(windows).Paint());
        Console.WriteLine(new Dialog(mac).Paint());
    }
}

// Expected output:
// [ Windows Button ] [x] Windows Checkbox
// ( Mac Button ) (x) Mac Checkbox
```

## Example 2: Runtime family selection (Abstract Factory vs Factory Method note)

```csharp
namespace AbstractFactory.RuntimeSelect;

public interface IButton { string Render(); }
public interface ICheckbox { string Render(); }

public sealed class WindowsButton : IButton { public string Render() => "[ Windows Button ]"; }
public sealed class WindowsCheckbox : ICheckbox { public string Render() => "[x] Windows Checkbox"; }
public sealed class MacButton : IButton { public string Render() => "( Mac Button )"; }
public sealed class MacCheckbox : ICheckbox { public string Render() => "(x) Mac Checkbox"; }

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

public enum Platform { Windows, Mac }

public static class GuiFactorySelector
{
    // The ONE decision point that selects an entire family.
    public static IGuiFactory For(Platform platform) => platform switch
    {
        Platform.Windows => new WindowsFactory(),
        Platform.Mac => new MacFactory(),
        _ => throw new ArgumentOutOfRangeException(nameof(platform))
    };
}

public static class Program
{
    public static void Main()
    {
        foreach (Platform p in Enum.GetValues<Platform>())
        {
            IGuiFactory factory = GuiFactorySelector.For(p);
            // Abstract Factory composes two factory methods; a Factory Method
            // would expose only one CreateXxx and rely on a subclass instead.
            Console.WriteLine($"{p}: {factory.CreateButton().Render()} {factory.CreateCheckbox().Render()}");
        }
    }
}

// Expected output:
// Windows: [ Windows Button ] [x] Windows Checkbox
// Mac: ( Mac Button ) (x) Mac Checkbox
```

## Example 3: Idiomatic .NET DI — register and resolve the active family

```csharp
// Requires: <PackageReference Include="Microsoft.Extensions.DependencyInjection" Version="10.0.0" />
using Microsoft.Extensions.DependencyInjection;

namespace AbstractFactory.DiSingle;

public interface IButton { string Render(); }
public interface ICheckbox { string Render(); }

public sealed class WindowsButton : IButton { public string Render() => "[ Windows Button ]"; }
public sealed class WindowsCheckbox : ICheckbox { public string Render() => "[x] Windows Checkbox"; }
public sealed class MacButton : IButton { public string Render() => "( Mac Button )"; }
public sealed class MacCheckbox : ICheckbox { public string Render() => "(x) Mac Checkbox"; }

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

public sealed class Dialog(IGuiFactory factory)
{
    public string Paint() => $"{factory.CreateButton().Render()} {factory.CreateCheckbox().Render()}";
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddSingleton<WindowsFactory>();
        services.AddSingleton<MacFactory>();

        // Bind the active family once. Here we force Mac for deterministic output.
        const bool runningOnMac = true;
        services.AddSingleton<IGuiFactory>(sp =>
            runningOnMac
                ? sp.GetRequiredService<MacFactory>()
                : sp.GetRequiredService<WindowsFactory>());

        services.AddTransient<Dialog>();

        using ServiceProvider provider = services.BuildServiceProvider();
        Dialog dialog = provider.GetRequiredService<Dialog>();
        Console.WriteLine(dialog.Paint());
    }
}

// Expected output:
// ( Mac Button ) (x) Mac Checkbox
```

## Example 4: Idiomatic .NET — keyed services for coexisting families

```csharp
// Requires: <PackageReference Include="Microsoft.Extensions.DependencyInjection" Version="10.0.0" />
using Microsoft.Extensions.DependencyInjection;

namespace AbstractFactory.DiKeyed;

public interface IButton { string Render(); }
public interface ICheckbox { string Render(); }

public sealed class WindowsButton : IButton { public string Render() => "[ Windows Button ]"; }
public sealed class WindowsCheckbox : ICheckbox { public string Render() => "[x] Windows Checkbox"; }
public sealed class MacButton : IButton { public string Render() => "( Mac Button )"; }
public sealed class MacCheckbox : ICheckbox { public string Render() => "(x) Mac Checkbox"; }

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

public sealed class Dialog(IGuiFactory factory)
{
    public string Paint() => $"{factory.CreateButton().Render()} {factory.CreateCheckbox().Render()}";
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddKeyedSingleton<IGuiFactory, WindowsFactory>("windows");
        services.AddKeyedSingleton<IGuiFactory, MacFactory>("mac");

        using ServiceProvider provider = services.BuildServiceProvider();

        foreach (string key in (string[])["windows", "mac"])
        {
            IGuiFactory factory = provider.GetRequiredKeyedService<IGuiFactory>(key);
            Console.WriteLine($"{key}: {new Dialog(factory).Paint()}");
        }
    }
}

// Expected output:
// windows: [ Windows Button ] [x] Windows Checkbox
// mac: ( Mac Button ) (x) Mac Checkbox
```

## Sources

- https://dotnettutorials.net/lesson/abstract-factory-design-pattern-csharp/
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#keyed-services
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.serviceprovider

Verified 2026-06-20.
