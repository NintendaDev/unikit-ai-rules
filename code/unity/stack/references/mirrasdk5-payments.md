# MirraSDK5 — In-Game Purchases (`MirraSDK.Payments`)

> **Base path:** `Runtime/Common/Interfaces/Payments/`, behaviour in `Runtime/Common/Wrappers/Payments/CommonPayments.cs`, `Runtime/Common/Interfaces/Payments/Types/RestoreData.cs`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-data.md](mirrasdk5-data.md), [mirrasdk5-extensions.md](mirrasdk5-extensions.md)

---

## API

| Member | Signature | Notes |
|--------|-----------|-------|
| Module available | `bool MirraSDK.Payments.IsAvailable` | Hide the shop when false |
| Buy | `void Purchase(string productTag, Action onSuccess, Action onError = null)` | Grant inside `onSuccess` |
| Product info | `ProductData GetProductData(string productTag)` | Can be `null` on fallback |
| Bought at least once | `bool IsAlreadyPurchased(string productTag)` | For permanent unlocks |
| Fetch purchase history | `void RestorePurchases(Action<IRestoreData> onRestoreData)` | Async; `null` on failure or fallback |
| Supply key | `string GetSupplyId(string productTag)` | `"consume-count-{productTag}"` |
| Supply count | `int GetSupplyCount(string productTag)` / `void SetSupplyCount(string productTag, int count)` | Stored in `MirraSDK.Data` |
| Supply helper | `void SupplyProduct(string productTag, Action productSupply, bool countProduct = true)` | Runs `productSupply`, then increments the count |

`ProductData` (record): `Tag`, `PriceInteger`, `PriceFloat`, `Currency`, `GetFullPriceInteger(int addition = 0)` → `"100 RUB"`, `GetFullPriceFloat(float addition = 0f)` → `"99.9 RUB"`. MirraWeb builds it from a float price, so `PriceInteger` is the truncated value.

`IRestoreData`: `string[] AllPurchases` (every successful purchase, repeats included), `string[] PendingProducts` (unique tags that were paid but not supplied), `void RestoreProduct(string productTag, Action onProductRestore)`.

## How Delivery Tracking Works

- Every product has a **supply counter** in `MirraSDK.Data` under `consume-count-{tag}`.
- On MirraWeb a successful `Purchase` runs `SupplyProduct(tag, onSuccess, countProduct: true)`. Your `onSuccess` runs first, then the counter increments and data is saved.
- `RestorePurchases` asks the platform for every purchase and compares, per tag, *purchases count* with *supply counter*. Tags with fewer supplies than purchases go to `PendingProducts`.
- `RestoreProduct(tag, callback)` calls `callback` once per missing delivery (0..N times) and then sets the counter to the purchase count. Calling it again for the same tag does nothing.

A purchase that was paid but never reached `onSuccess` (crash, lost connection, tab closed) therefore shows up as pending on the next launch. Portal moderators check this case. "No consumption" in a moderation report means a paid product was still missing after a restart, so call restore on every launch.

## Patterns

**Buy: grant in `onSuccess`, do nothing else there.**

```csharp
using MirraGames.SDK;

public sealed class CoinShop
{
    public void BuyCoinPack(System.Action<int> addCoins, System.Action showError)
    {
        if (!MirraSDK.Payments.IsAvailable) { showError(); return; }

        MirraSDK.Payments.Purchase(
            productTag: "coins_500",
            onSuccess: () => addCoins(500),   // the SDK counts this delivery itself
            onError: showError);
    }
}
```

**Restore on every launch, after `WaitForProviders` and before the shop opens.**

```csharp
public void RestoreUndelivered(System.Action<string> grantProduct)
{
    MirraSDK.Payments.RestorePurchases(restoreData =>
    {
        if (restoreData == null) return;   // fallback provider or platform error

        foreach (string productTag in restoreData.PendingProducts)
        {
            string tag = productTag;       // capture per iteration
            restoreData.RestoreProduct(tag, () => grantProduct(tag));
        }
    });
}
```

**Price label with a null-safe fallback.**

```csharp
ProductData product = MirraSDK.Payments.GetProductData("coins_500");
string priceLabel = product != null ? product.GetFullPriceInteger() : "—";
```

**Permanent unlock (for example "no ads").** Grant in `onSuccess` and in restore like any product. On startup also check `IsAlreadyPurchased("no_ads")` and keep the result in your own state.

## Provider Differences

| Provider | `Purchase` | `RestorePurchases` | Supply counting on success |
|----------|-----------|--------------------|---------------------------|
| `MirraWebPayments` (MirraWeb) | Portal payment dialog | Async from the platform | Yes, automatic |
| `PrototypePayments` (Editor) | Overlay: *Success with supply* (calls `onSuccess`), *Success without supply* (records payment only, to test restore), *Close* (`onError`) | Synchronous from `PlayerPrefs` | **No** in 5.2.6 — after restarting Play Mode, an Editor purchase shows as pending and is granted again |
| `FallbackPayments` | `onError` immediately | Callback with `null` | — |

Verify restore behaviour on a web build; the Editor double grant is a simulator artifact.

## Pitfalls

- **`SupplyProduct` inside `onSuccess`:** samples outside the official docs do this. On MirraWeb it counts the delivery twice. The counter then runs ahead of real deliveries and a later lost delivery is never detected. Use `SupplyProduct` only for custom flows that bypass `Purchase`.
- **`MirraSDK.Data.DeleteAll()` or deleting `consume-count-*` keys:** counters drop to 0, and the next restore grants every purchase again.
- **Granted items stored outside `MirraSDK.Data`:** the counter is saved through `MirraSDK.Data`. Keep entitlements and currency in the same store so both persist in one flush.
- **No null check on `restoreData` or `ProductData`:** both are `null` on fallback and when the provider throws.
- **Shop shown before restore:** the player can buy again what is already pending. Restore first.
- **Product tags:** a tag must match the product id configured on the portal. A mismatch fails at payment time, not at compile time.
- **XSolla on CrazyGames:** products are declared through your own `IProducts` or delivered through callbacks passed to restore; see `mirrasdk5-extensions.md`.
