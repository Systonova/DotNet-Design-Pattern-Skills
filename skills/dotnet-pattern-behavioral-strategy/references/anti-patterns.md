# Strategy: Anti-Patterns and Fixes

Each entry: the symptom, the WRONG code, why it fails specifically in C#/.NET, and the FIX.

---

## 1. The switch-on-algorithm that Strategy is supposed to delete

**Symptom:** the Context still decides the algorithm with a `switch`/`if-else`, so every
new variant edits a stable class and risks breaking the others (violates Open/Closed).

**WRONG:**

```csharp
public sealed class PriceCalculator
{
    public decimal Calculate(string customerType, decimal amount) => customerType switch
    {
        "regular" => amount,
        "silver"  => amount * 0.95m,
        "gold"    => amount * 0.90m,
        _ => throw new ArgumentOutOfRangeException(nameof(customerType))
    };
}
```

**Why it fails in .NET:** the branching logic is the conditional Strategy exists to
remove. Adding "platinum" reopens `Calculate`, re-tests everything, and grows a method
that should never change. You also cannot inject or unit-test a single rule in isolation.

**FIX:** map key -> strategy; the calculator delegates and never branches.

```csharp
public interface IPricingStrategy { decimal Apply(decimal amount); }

public sealed class RegularPricing : IPricingStrategy { public decimal Apply(decimal a) => a; }
public sealed class SilverPricing  : IPricingStrategy { public decimal Apply(decimal a) => a * 0.95m; }
public sealed class GoldPricing    : IPricingStrategy { public decimal Apply(decimal a) => a * 0.90m; }

public sealed class PriceCalculator(IReadOnlyDictionary<string, IPricingStrategy> strategies)
{
    public decimal Calculate(string customerType, decimal amount) =>
        strategies.TryGetValue(customerType, out var s)
            ? s.Apply(amount)
            : throw new ArgumentOutOfRangeException(nameof(customerType));
}
// Adding "platinum" = register one entry. Calculate never changes.
```

---

## 2. An interface + class per variant for a stateless one-liner

**Symptom:** a one-method interface with several `sealed` classes that each contain a
single expression and no state. Pure ceremony.

**WRONG:**

```csharp
public interface IRounding { decimal Round(decimal x); }
public sealed class RoundUp   : IRounding { public decimal Round(decimal x) => Math.Ceiling(x); }
public sealed class RoundDown : IRounding { public decimal Round(decimal x) => Math.Floor(x); }
public sealed class RoundNear : IRounding { public decimal Round(decimal x) => Math.Round(x); }
```

**Why it fails in .NET:** C# has first-class delegates. Three files of boilerplate model
what `Func<decimal, decimal>` expresses inline. The interface buys nothing here — no DI,
no state, no second method.

**FIX:** use the delegate form; the variants are lambdas or method groups.

```csharp
public sealed class Money(Func<decimal, decimal> rounding)
{
    public decimal Normalize(decimal x) => rounding(x);
}

// var up   = new Money(Math.Ceiling);
// var down = new Money(Math.Floor);
// var near = new Money(x => Math.Round(x, 2));
```

RULE: delegate for stateless single-method strategies; interface only when the strategy
needs DI, state, or multiple methods.

---

## 3. Using Strategy where the object should drive its own transitions (should be State)

**Symptom:** the "strategies" change one another, or the Context flips strategy based on
the result of the last call. That is State masquerading as Strategy.

**WRONG:**

```csharp
public interface IConnectionStrategy { IConnectionStrategy Open(); IConnectionStrategy Close(); }
// Strategies return the "next" strategy -> they are transitions, not independent peers.
```

**Why it fails in .NET:** Strategy variants must be independent peers chosen by the
client. When a variant decides the NEXT behavior, you have transition logic — the intent
of State. Forcing it into Strategy hides the state machine and scatters transitions.

**FIX:** model it as State (see `dotnet-pattern-behavioral-state`). The Context holds the
current state; states perform actions AND advance to the next state.

```csharp
public interface IConnectionState { IConnectionState Open(); IConnectionState Close(); }
public sealed class Closed : IConnectionState
{
    public IConnectionState Open() => new Opened();
    public IConnectionState Close() => this;
}
public sealed class Opened : IConnectionState
{
    public IConnectionState Open() => this;
    public IConnectionState Close() => new Closed();
}
```

---

## 4. Using Strategy where variants share a skeleton (should be Template Method)

**Symptom:** every strategy duplicates the same surrounding steps and differs in only
one inner step. The shared skeleton is copy-pasted across strategies.

**WRONG:**

```csharp
public interface IReportStrategy { string Build(Data d); }
public sealed class PdfReport : IReportStrategy
{
    public string Build(Data d)
    {
        var header = MakeHeader(d);       // duplicated
        var body   = RenderPdf(d);        // the only real difference
        var footer = MakeFooter(d);       // duplicated
        return header + body + footer;
    }
}
// HtmlReport repeats MakeHeader/MakeFooter verbatim, differing only in RenderHtml.
```

**Why it fails in .NET:** Strategy varies the WHOLE algorithm, so shared steps get
duplicated in each variant. When only a step varies, the skeleton belongs in one place.

**FIX:** Template Method (see `dotnet-pattern-behavioral-template-method`) — a base class
fixes the skeleton; subclasses override the one varying step.

```csharp
public abstract class ReportTemplate
{
    public string Build(Data d) => MakeHeader(d) + Render(d) + MakeFooter(d);  // skeleton
    protected abstract string Render(Data d);                                   // the hook
    private string MakeHeader(Data d) => "<<header>>";
    private string MakeFooter(Data d) => "<<footer>>";
}
public sealed class PdfReport : ReportTemplate { protected override string Render(Data d) => "[pdf]"; }
```

---

## 5. The Context `new`s its strategy internally

**Symptom:** the Context hard-codes the strategy with `new` deep inside, defeating the
whole point — you cannot swap or test it.

**WRONG:**

```csharp
public sealed class Compressor
{
    private readonly ICompression _strategy = new GzipCompression();   // hard-wired
    public byte[] Run(byte[] data) => _strategy.Compress(data);
}
```

**Why it fails in .NET:** the strategy is no longer pluggable. A unit test cannot
substitute a fake; switching to Brotli edits the Context. This is just a method call
wearing a Strategy costume.

**FIX:** inject the strategy (constructor / DI).

```csharp
public sealed class Compressor(ICompression strategy)
{
    public byte[] Run(byte[] data) => strategy.Compress(data);
}
// new Compressor(new GzipCompression());  // or resolve from DI / keyed services
```

---

## 6. Mutable, shared strategy state under a singleton lifetime

**Symptom:** a strategy registered as a singleton (or stored in a static dictionary)
carries mutable fields, so concurrent requests corrupt each other.

**WRONG:**

```csharp
public sealed class RunningTotalStrategy : IPricingStrategy
{
    private decimal _accumulated;                       // mutable, shared if singleton
    public decimal Apply(decimal amount)
    {
        _accumulated += amount;                         // race under concurrency
        return _accumulated;
    }
}
// services.AddKeyedSingleton<IPricingStrategy, RunningTotalStrategy>("running");
```

**Why it fails in .NET:** a singleton strategy is shared across all threads/requests.
Mutable instance state introduces a data race and nondeterministic results.

**FIX:** keep strategies stateless (ideal — they double as flyweights); pass any needed
state in as a parameter, or register a per-request lifetime if state is unavoidable.

```csharp
public sealed class PricingStrategy : IPricingStrategy   // stateless, safe as singleton
{
    public decimal Apply(decimal amount) => amount * 0.9m;
}
// If per-call accumulation is needed, return it; don't store it:
//   public decimal Apply(decimal running, decimal amount) => running + amount;
```

---

## Sources

- https://dotnettutorials.net/lesson/strategy-design-pattern-csharp/
- https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#keyed-services
- https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines
- https://learn.microsoft.com/en-us/dotnet/api/system.func-2

Verified 2026-06-20.
