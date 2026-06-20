# Template Method: Complete, Runnable Examples

Each program is self-contained: full `namespace`, types, and a `Main`. Expected console
output is shown as a trailing comment block. All target C# 13 / .NET 10.

## Example 1: Classic GoF Template Method with primitive operations and hooks

A data-processing pipeline. The base class owns the `Process()` template; subclasses fill in
the read/transform/save primitive operations and may override the `ShouldLog` hook.

```csharp
namespace TemplateMethod.Classic;

using System;
using System.Collections.Generic;

// AbstractClass: owns the algorithm skeleton.
public abstract class DataProcessor
{
    // Template method: non-virtual, so the step ORDER is fixed and cannot be overridden.
    public void Process()
    {
        var raw = ReadData();                 // primitive operation
        var transformed = Transform(raw);     // primitive operation
        if (ShouldLog())                      // boolean hook (default true)
            Console.WriteLine($"Transformed {transformed.Count} record(s).");
        Save(transformed);                    // primitive operation
        OnCompleted();                        // void hook (default empty)
    }

    protected abstract IReadOnlyList<string> ReadData();
    protected abstract IReadOnlyList<string> Transform(IReadOnlyList<string> input);
    protected abstract void Save(IReadOnlyList<string> output);

    // Hooks: optional override points with defaults.
    protected virtual bool ShouldLog() => true;
    protected virtual void OnCompleted() { }
}

// ConcreteClass: supplies the differing steps.
public sealed class CsvProcessor : DataProcessor
{
    protected override IReadOnlyList<string> ReadData()
    {
        Console.WriteLine("Reading CSV.");
        return ["alice,30", "bob,25"];
    }

    protected override IReadOnlyList<string> Transform(IReadOnlyList<string> input)
    {
        var result = new List<string>();
        foreach (var line in input)
            result.Add(line.ToUpperInvariant());
        return result;
    }

    protected override void Save(IReadOnlyList<string> output)
        => Console.WriteLine($"Saved: {string.Join(" | ", output)}");

    protected override void OnCompleted() => Console.WriteLine("CSV job complete.");
}

// ConcreteClass that opts out of the logging hook.
public sealed class QuietJsonProcessor : DataProcessor
{
    protected override IReadOnlyList<string> ReadData()
    {
        Console.WriteLine("Reading JSON.");
        return ["{\"x\":1}"];
    }

    protected override IReadOnlyList<string> Transform(IReadOnlyList<string> input) => input;

    protected override void Save(IReadOnlyList<string> output)
        => Console.WriteLine($"Saved {output.Count} JSON doc(s).");

    protected override bool ShouldLog() => false;   // suppress the optional log step
}

public static class Program
{
    public static void Main()
    {
        DataProcessor csv = new CsvProcessor();
        csv.Process();

        Console.WriteLine("---");

        DataProcessor json = new QuietJsonProcessor();
        json.Process();
    }
}

// Expected output:
// Reading CSV.
// Transformed 2 record(s).
// Saved: ALICE,30 | BOB,25
// CSV job complete.
// ---
// Reading JSON.
// Saved 1 JSON doc(s).
```

## Example 2: Template Method vs Strategy, side by side

The same export skeleton is built twice: once with Template Method (variant per subclass,
compile-time), once with Strategy (variant injected, runtime-swappable). The program proves the
template's structure is identical while only the body step differs.

```csharp
namespace TemplateMethod.VsStrategy;

using System;
using System.Collections.Generic;

// --- Template Method form: variation baked into subclasses ---
public abstract class Exporter
{
    // Template method: fixed BEGIN/END frame, varying body.
    public string Export(IReadOnlyList<string> rows) => $"BEGIN|{FormatBody(rows)}|END";
    protected abstract string FormatBody(IReadOnlyList<string> rows);
}

public sealed class CsvExporter : Exporter
{
    protected override string FormatBody(IReadOnlyList<string> rows) => string.Join(",", rows);
}

public sealed class PipeExporter : Exporter
{
    protected override string FormatBody(IReadOnlyList<string> rows) => string.Join("/", rows);
}

// --- Strategy form: same frame, body injected as a delegate, swappable at runtime ---
public sealed class StrategyExporter(Func<IReadOnlyList<string>, string> formatBody)
{
    public string Export(IReadOnlyList<string> rows) => $"BEGIN|{formatBody(rows)}|END";
}

public static class Program
{
    public static void Main()
    {
        IReadOnlyList<string> data = ["x", "y", "z"];

        // Template Method: pick the subclass.
        Exporter csv = new CsvExporter();
        Exporter pipe = new PipeExporter();
        Console.WriteLine(csv.Export(data));
        Console.WriteLine(pipe.Export(data));

        // Strategy: pick (and re-pick) the step at runtime, no new type required.
        var dynamic = new StrategyExporter(r => string.Join("-", r));
        Console.WriteLine(dynamic.Export(data));

        // Swap the strategy on a fresh instance to show runtime flexibility.
        var dynamic2 = new StrategyExporter(r => string.Join(" ", r));
        Console.WriteLine(dynamic2.Export(data));
    }
}

// Expected output:
// BEGIN|x,y,z|END
// BEGIN|x/y/z|END
// BEGIN|x-y-z|END
// BEGIN|x y z|END
```

## Example 3: Hollywood Principle with an async template (BackgroundService-style)

Mirrors how `BackgroundService` works: a base class owns `RunAsync` (the template) and calls
down into the subclass's `ExecuteAsync` primitive operation and an optional `OnStartingAsync`
hook. The subclass never drives the lifecycle — the base "calls it".

```csharp
namespace TemplateMethod.AsyncHollywood;

using System;
using System.Threading;
using System.Threading.Tasks;

public abstract class JobBase
{
    // Async template method: non-virtual, guarantees order start -> execute -> done.
    public async Task RunAsync(CancellationToken ct)
    {
        await OnStartingAsync(ct);     // hook (default no-op)
        await ExecuteAsync(ct);        // primitive operation
        Console.WriteLine($"{Name} done.");
    }

    protected abstract string Name { get; }
    protected abstract Task ExecuteAsync(CancellationToken ct);
    protected virtual Task OnStartingAsync(CancellationToken ct) => Task.CompletedTask;
}

public sealed class EmailJob : JobBase
{
    protected override string Name => "EmailJob";

    protected override Task OnStartingAsync(CancellationToken ct)
    {
        Console.WriteLine("EmailJob warming up.");
        return Task.CompletedTask;
    }

    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await Task.Yield();
        Console.WriteLine("Sending 3 emails.");
    }
}

public sealed class CleanupJob : JobBase
{
    protected override string Name => "CleanupJob";

    // No hook override -> uses the default no-op OnStartingAsync.
    protected override Task ExecuteAsync(CancellationToken ct)
    {
        Console.WriteLine("Deleting temp files.");
        return Task.CompletedTask;
    }
}

public static class Program
{
    public static async Task Main()
    {
        using var cts = new CancellationTokenSource();
        JobBase[] jobs = [new EmailJob(), new CleanupJob()];
        foreach (var job in jobs)
            await job.RunAsync(cts.Token);
    }
}

// Expected output:
// EmailJob warming up.
// Sending 3 emails.
// EmailJob done.
// Deleting temp files.
// CleanupJob done.
```

## Example 4: Idiomatic .NET delegate "template" (composition over inheritance)

When only one step varies, skip the class hierarchy entirely: pass the varying step as a
`Func<>`. The fixed skeleton stays in one static method; callers supply the differing transform.

```csharp
namespace TemplateMethod.DelegateForm;

using System;
using System.Collections.Generic;

public static class ImportPipeline
{
    // The "template" as a method: fixed read/write, injected transform.
    public static IReadOnlyList<TOut> Run<TIn, TOut>(
        Func<IReadOnlyList<TIn>> read,
        Func<TIn, TOut> transform,
        Action<IReadOnlyList<TOut>> write)
    {
        var input = read();                       // fixed step
        var output = new List<TOut>(input.Count); // fixed step
        foreach (var item in input)
            output.Add(transform(item));          // varying step (injected)
        write(output);                            // fixed step
        return output;
    }
}

public static class Program
{
    public static void Main()
    {
        var result = ImportPipeline.Run(
            read: () => (IReadOnlyList<string>)["1", "2", "3"],
            transform: int.Parse,
            write: nums => Console.WriteLine($"Wrote {nums.Count} numbers, sum = {Sum(nums)}"));

        Console.WriteLine($"First parsed value: {result[0]}");
    }

    private static int Sum(IReadOnlyList<int> values)
    {
        var total = 0;
        foreach (var v in values)
            total += v;
        return total;
    }
}

// Expected output:
// Wrote 3 numbers, sum = 6
// First parsed value: 1
```

## Sources

- DotNetTutorials, Template Method Design Pattern in C#:
  https://dotnettutorials.net/lesson/template-method-design-pattern/
- Microsoft Learn, `System.IO.Stream.CopyTo`:
  https://learn.microsoft.com/dotnet/api/system.io.stream.copyto
- Microsoft Learn, `Microsoft.Extensions.Hosting.BackgroundService`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.hosting.backgroundservice

Verified 2026-06-20.
