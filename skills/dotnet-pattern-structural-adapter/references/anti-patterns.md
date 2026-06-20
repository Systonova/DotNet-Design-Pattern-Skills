# Adapter: Anti-patterns

Each entry: the symptom, WRONG code, why it fails in C#/.NET, and the FIX.

## 1. Adding an Adapter when you own both sides

**Symptom:** A permanent translation layer exists purely because two interfaces you
both control do not line up, and every change now requires editing the adapter too.

**WRONG:**

```csharp
// You own BOTH of these. They differ only by method name.
public interface IReport { string Build(); }

public sealed class ReportEngine
{
    public string Generate() => "report"; // your own class
}

// Pointless glue you must maintain forever.
public sealed class ReportEngineAdapter(ReportEngine engine) : IReport
{
    public string Build() => engine.Generate();
}
```

**Why it fails:** Adapter exists to reconcile code you *cannot* change. When you own
both sides, the adapter is dead weight: an extra type, an extra hop, and two names
for one concept that drift apart over time. C# makes the right fix trivial.

**FIX:** Make the class implement the interface directly and delete the adapter.

```csharp
public interface IReport { string Build(); }

public sealed class ReportEngine : IReport
{
    public string Build() => "report";
}
```

## 2. Putting business logic in the Adapter (it is secretly a Decorator)

**Symptom:** The "adapter" retries, caches, validates, or logs. It has grown a second
job beyond translation, and its behavior is hard to test in isolation.

**WRONG:**

```csharp
public sealed class WeatherApiAdapter(LegacyWeatherApi api) : IWeatherService
{
    public async Task<int> GetTempAsync(string city)
    {
        for (int attempt = 0; attempt < 3; attempt++) // retry logic does NOT belong here
        {
            try { return (int)await api.FetchAsync(city); }
            catch { await Task.Delay(100); }
        }
        throw new InvalidOperationException("gave up");
    }
}
```

**Why it fails:** Mixing translation with policy (retry/cache/validation) violates the
single-responsibility of an adapter and hides cross-cutting behavior where nobody
looks for it. You cannot reuse the retry policy elsewhere, and you cannot test the
translation without exercising the retries.

**FIX:** Keep the adapter pure translation; layer the policy as a Decorator over the
same Target interface.

```csharp
public sealed class WeatherApiAdapter(LegacyWeatherApi api) : IWeatherService
{
    public async Task<int> GetTempAsync(string city) =>
        (int)await api.FetchAsync(city); // translate only
}

public sealed class RetryingWeatherService(IWeatherService inner) : IWeatherService
{
    public async Task<int> GetTempAsync(string city)
    {
        for (int attempt = 0; attempt < 3; attempt++)
        {
            try { return await inner.GetTempAsync(city); }
            catch when (attempt < 2) { await Task.Delay(100); }
        }
        return await inner.GetTempAsync(city);
    }
}
```

## 3. Reaching for a Class Adapter when an Object Adapter would do

**Symptom:** The adapter inherits the adaptee, then the vendor marks the adaptee
`sealed` (or you need to wrap a subclass) and the code no longer compiles.

**WRONG:**

```csharp
// Vendor type; today it is inheritable, tomorrow it may be sealed.
public class VendorClient
{
    public string Send(string raw) => $"sent:{raw}";
}

// Class Adapter: bound to the exact VendorClient type by inheritance.
public sealed class VendorAdapter : VendorClient, IMessageSender
{
    public bool Deliver(string message) => Send(message).StartsWith("sent");
}
```

**Why it fails:** Inheritance hard-couples the adapter to the adaptee's concrete type
and its entire public surface. The moment the adaptee becomes `sealed` — common for
BCL and third-party types — inheritance is impossible, and you cannot adapt a *subtype*
instance you were handed.

**FIX:** Compose the adaptee (Object Adapter). It works for sealed types and any
subtype instance.

```csharp
public sealed class VendorAdapter(VendorClient client) : IMessageSender
{
    public bool Deliver(string message) =>
        client.Send(message).StartsWith("sent", StringComparison.Ordinal);
}
```

## 4. Leaking the Adaptee's types through the Target interface

**Symptom:** The "domain" interface mentions vendor types (their result objects,
enums, or exceptions), so every caller now references the SDK and the isolation is
gone.

**WRONG:**

```csharp
// Target signature exposes the vendor's own result type.
public interface IPaymentGateway
{
    AcmeChargeResult Pay(decimal dollars, string token); // AcmeChargeResult is the SDK's type
}
```

**Why it fails:** If the Target returns or throws the Adaptee's types, every consumer
must reference the SDK assembly, and swapping vendors changes the interface — defeating
the whole reason for the adapter. The seam leaks.

**FIX:** Map the Adaptee's types to your own domain types at the adapter boundary.

```csharp
public sealed record PaymentResult(bool Succeeded, string Reference);

public interface IPaymentGateway
{
    PaymentResult Pay(decimal dollars, string token); // only domain types
}
```

## 5. The "god adapter" that is really a Facade

**Symptom:** One adapter constructor takes five unrelated subsystems and exposes a
grab-bag of methods that orchestrate them. It is not translating one interface; it is
fronting a whole system.

**WRONG:**

```csharp
public sealed class EverythingAdapter(
    InventoryApi inventory,
    PricingApi pricing,
    TaxApi tax,
    ShippingApi shipping) : ICheckout
{
    public Receipt Checkout(Cart cart)
    {
        // orchestrates four subsystems: this is a Facade, not an Adapter.
        ...
    }
}
```

**Why it fails:** An Adapter reconciles *one* incompatible interface. Bundling many
subsystems behind one type hides genuine coupling and gives the false impression they
are a single dependency. The intent (simplify a subsystem) is Facade's, not Adapter's.

**FIX:** Adapt each subsystem to its own focused interface, and compose them in a
Facade if you also want a simplified front door.

```csharp
public sealed class InventoryAdapter(InventoryApi api) : IInventory { /* ... */ }
public sealed class PricingAdapter(PricingApi api) : IPricing { /* ... */ }

public sealed class CheckoutFacade(IInventory inventory, IPricing pricing) : ICheckout
{
    public Receipt Checkout(Cart cart) => /* coordinate the focused interfaces */;
}
```

## 6. Swallowing Adaptee exceptions instead of mapping them

**Symptom:** The adapter catches everything and returns a default, so real failures
vanish and callers cannot distinguish "no data" from "the gateway is down".

**WRONG:**

```csharp
public sealed class GeoAdapter(VendorGeoSdk sdk) : IGeocoder
{
    public Coordinate Locate(string address)
    {
        try { return Convert(sdk.Resolve(address)); }
        catch { return default; } // every failure becomes (0,0) silently
    }
}
```

**Why it fails:** Blanket `catch` erases the failure signal. A network outage and a
genuinely empty result both return `(0, 0)`, so the Client cannot react correctly and
bugs surface far from their cause.

**FIX:** Catch the *specific* vendor exceptions you understand and translate them into
your domain's error model; let unknown exceptions propagate.

```csharp
public sealed class GeocodingException(string message) : Exception(message);

public sealed class GeoAdapter(VendorGeoSdk sdk) : IGeocoder
{
    public Coordinate Locate(string address)
    {
        try
        {
            return Convert(sdk.Resolve(address));
        }
        catch (VendorTimeoutException ex)
        {
            throw new GeocodingException("Geocoding service timed out.");
        }
    }
}
```

## 7. An Adapter that only renames one method on a type you control

**Symptom:** A whole class exists so that `DoWork()` can be called as `Execute()`,
with no incompatibility to absorb.

**WRONG:**

```csharp
public sealed class RenameAdapter(MyService service)
{
    public void Execute() => service.DoWork(); // adds nothing but a synonym
}
```

**Why it fails:** With no foreign interface and no incompatibility, the adapter is pure
ceremony — an indirection that obscures the call site and adds a type to maintain. You
control `MyService`, so you can simply rename or add the method.

**FIX:** Rename or add the method on the class itself, or call it directly.

```csharp
public sealed class MyService
{
    public void Execute() { /* the actual work */ }
}
```

## Sources

- DotNetTutorials, Adapter Design Pattern in C#:
  https://dotnettutorials.net/lesson/adapter-design-pattern/
- Microsoft Learn, `StreamReader`:
  https://learn.microsoft.com/dotnet/api/system.io.streamreader
- Microsoft Learn, `Enumerable.Cast`:
  https://learn.microsoft.com/dotnet/api/system.linq.enumerable.cast
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, Exceptions and exception handling:
  https://learn.microsoft.com/dotnet/csharp/fundamentals/exceptions/

Verified 2026-06-20.
