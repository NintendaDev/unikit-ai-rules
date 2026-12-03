# MirraSDK5 — Ads (`MirraSDK.Ads`)

> **Base path:** `Runtime/Common/Interfaces/Ads/`, behaviour in `Runtime/Common/Wrappers/Ads/CommonAds.cs`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-pause.md](mirrasdk5-pause.md), [mirrasdk5-payments.md](mirrasdk5-payments.md)

---

## API

| Member | Signature | Notes |
|--------|-----------|-------|
| Module available | `bool MirraSDK.Ads.IsAvailable` | Generated module flag; still check the per-format flag |
| Banner ready / visible / available | `bool IsBannerReady`, `IsBannerVisible`, `IsBannerAvailable` | |
| Show banner | `void InvokeBanner()` | Fire-and-forget, no callback |
| Reload banner content | `void RefreshBanner()` | |
| Hide banner | `void DisableBanner()` | |
| Interstitial ready / visible / available | `bool IsInterstitialReady`, `IsInterstitialVisible`, `IsInterstitialAvailable` | |
| Last interstitial success | `DateTime? GetLastInterstitialSuccess()` | `null` until one closes successfully this session |
| Show interstitial | `void InvokeInterstitial(Action onOpen = null, Action<bool> onClose = null)` | No frequency cap (interval 0) |
| Show interstitial with options | `void InvokeInterstitial(InterstitialParameters parameters)` | `OnOpen`, `OnClose`, `PlacementId`, `AdsIntervalSeconds` |
| Rewarded ready / visible / available | `bool IsRewardedReady`, `IsRewardedVisible`, `IsRewardedAvailable` | |
| Last rewarded success | `DateTime? GetLastRewardedSuccess(string rewardTag = null)` | No tag = any rewarded; with tag = that tag only |
| Show rewarded | `void InvokeRewarded(Action onOpen = null, Action<bool> onClose = null, string rewardTag = null)` | `rewardTag` is stored as `PlacementId` |
| Show rewarded with options | `void InvokeRewarded(RewardedParameters parameters)` | `OnOpen`, `OnClose`, `PlacementId`; no interval field |

`InterstitialParameters` and `RewardedParameters` are plain classes with public fields. Defaults: `OnOpen = null`, `OnClose = null`, `PlacementId = string.Empty`, and for interstitial only, `AdsIntervalSeconds = 0`.

## Call Semantics (from `CommonAds`)

`InvokeInterstitial(parameters)` runs these checks in order. The first failure logs an error and calls `OnClose(false)` **synchronously**, and `OnOpen` is never called:

1. `IsInterstitialAvailable == false`
2. `IsInterstitialVisible == true`
3. Last successful interstitial is newer than `AdsIntervalSeconds`
4. Last successful **rewarded** is newer than `AdsIntervalSeconds` — rewarded views count toward the interstitial cap

`InvokeRewarded(parameters)` checks availability and visibility the same way. It has no frequency cap.

When the ad really opens:

- `OnOpen` runs first, then the SDK registers a pause source (`InvokeInterstitial` / `InvokeRewarded`). Time scale goes to 0 and audio is muted and paused (see `mirrasdk5-pause.md`).
- On close, `OnClose(isSuccess)` runs **before** the pause is released. Inside `OnClose` the game is still paused.
- Only a successful close updates `GetLastInterstitialSuccess()` / `GetLastRewardedSuccess()`. The timestamps are in-memory `DateTime.Now` values and reset every session.

## Patterns

**Rewarded: grant only on success, disable the button when unavailable.**

```csharp
using MirraGames.SDK;
using MirraGames.SDK.Common;

public sealed class ExtraLifeOffer
{
    private const string RewardTag = "extra_life";
    private bool _isWaitingForAd;

    public bool CanOffer => MirraSDK.Ads.IsRewardedAvailable && !_isWaitingForAd;

    public void Show(System.Action grantExtraLife, System.Action continueWithoutReward)
    {
        _isWaitingForAd = true;
        MirraSDK.Ads.InvokeRewarded(new RewardedParameters
        {
            PlacementId = RewardTag,
            OnClose = isSuccess =>
            {
                _isWaitingForAd = false;
                if (isSuccess) grantExtraLife();
                else continueWithoutReward();
            }
        });
    }
}
```

**Interstitial: continue the flow in `OnClose`, always.**

```csharp
public void FinishLevel(System.Action openNextLevel)
{
    MirraSDK.Ads.InvokeInterstitial(new InterstitialParameters
    {
        PlacementId = "level_complete",
        AdsIntervalSeconds = 60,                // at most one per minute, counting rewarded views
        OnClose = _ => openNextLevel()          // runs even when nothing was shown
    });
}
```

**Per-tag cooldown for a rewarded offer.**

```csharp
DateTime? last = MirraSDK.Ads.GetLastRewardedSuccess("daily_chest");
bool isOnCooldown = last.HasValue && (DateTime.Now - last.Value).TotalMinutes < 5;
```

## Provider Differences

| Provider (configuration) | Banner | Interstitial | Rewarded |
|--------------------------|--------|--------------|----------|
| `MirraWebAds` (MirraWeb) | JS portal banner | Real ad; flags read from JS | Real ad; flags read from JS |
| `PrototypeAds` (Editor) | Not implemented (warning) | Overlay with a Close button → `OnClose(true)` | Overlay with Success (`true`) and Close (`false`) buttons |
| `FallbackAds` (Fallback, UnityEngine) | Not implemented | Unavailable → `OnClose(false)` immediately | Always "available", returns the `RewardsSuccess` setting (default `false`) synchronously, with no `OnOpen` |

## Pitfalls

- **Flow stuck after an interstitial:** the next step lived in `OnOpen` or behind `IsInterstitialReady`. Put it in `OnClose`, which fires for every outcome that reaches the wrapper.
- **Reward granted without watching:** you ignored `isSuccess`.
- **Interstitial "never shows" right after a rewarded:** that is the `AdsIntervalSeconds` cap counting the rewarded view.
- **Resetting `Time.timeScale = 1` in `OnClose`:** the SDK restores time itself when the pause ends. Write only `MirraSDK.Time.Scale`, and only if you changed it yourself.
- **Banner reacts to nothing:** banner methods have no callbacks and no-op outside MirraWeb. Poll `IsBannerVisible` if the layout depends on it.
- **"No ads" purchase:** `INoAds` is not wired into `IAds` in 5.2.6. Keep a purchased flag yourself (see `mirrasdk5-payments.md`) and skip `InvokeInterstitial` / `InvokeBanner` when it is set.
- **Docs sample text:** the GitBook comment on `GetLastRewardedSuccess` says "interstitial". It returns rewarded timestamps.
