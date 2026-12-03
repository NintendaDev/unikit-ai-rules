# MirraSDK5 — Platform (`MirraSDK.Platform`)

> **Base path:** `Runtime/Common/Interfaces/Platform/`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-device.md](mirrasdk5-device.md), [mirrasdk5-setup.md](mirrasdk5-setup.md)

`IPlatform` = `IPlatformInfo` + `IPlatformInteractions`.

---

## API

| Member | Signature | Notes |
|--------|-----------|-------|
| Platform | `PlatformType Current { get; }` | Which store or portal hosts the game |
| Deployment | `DeploymentType Deployment { get; }` | `Unknown`, `Editor`, `Web`, `Mobile`, `Standalone`, `Console` |
| App id | `string AppId { get; }` | The game's id on that platform |
| Share | `void ShareGame(string messageText = "")` | Platform share dialog |
| Rate | `void RateGame()` | Platform rating prompt |

`PlatformType` (5.2.6) groups:

| Group | Values |
|-------|--------|
| Special | `Localhost`, `Editor`, `Unknown`, `QATool` |
| Mobile stores | `AmazonAppStore`, `AppleAppStore`, `Aptoide`, `HuaweiAppGallery`, `GooglePlay`, `MiAppMall`, `OneStore`, `RuStore`, `SamsungGalaxyStore`, `XiaomiGames` |
| Desktop / console | `Steam`, `VKPlay`, `NintendoSwitch` |
| Web portals | `UniversalWeb`, `CrazyGames`, `GameDistribution`, `Poki`, `Y8`, `YandexGames`, `OK`, `VK`, `PlayDeck`, `Telegram`, `CoolMath`, `Lagged`, `Zygomatic`, `MSN`, `GamePix`, `MirraHub`, `PlaygamaBridge`, `LumixGames`, `WelwiseGames`, `Playgama`, `Facebook`, `Discord`, `GamePush`, `WgPlayground`, `YouTubePlayables` |

## Rules

- **Prefer capability flags over platform checks.** Decide whether to show ads, a shop or a leaderboard from the module's availability flags (`IsRewardedAvailable`, `Payments.IsAvailable`, …). Branch on `PlatformType` only for real platform requirements that no flag expresses, and keep those branches in one place.
- **Always handle `Unknown`.** On MirraWeb the platform name from JS is parsed into the enum, and a name the enum does not know becomes `PlatformType.Unknown`. `Deployment` is always `Web` there.
- **Share and Rate are requests.** They have no callback and may do nothing on platforms without the feature. Never gate rewards on them.
- **Do not hard-code per-portal ids.** `AppId` gives the platform's own identifier at runtime.

```csharp
using MirraGames.SDK;
using MirraGames.SDK.Common;

public static class PlatformDiagnostics
{
    // Attach to bug reports and logs: which provider environment the player was in.
    public static string Describe() =>
        $"{MirraSDK.Platform.Current}/{MirraSDK.Platform.Deployment} " +
        $"app={MirraSDK.Platform.AppId} mobile={MirraSDK.Device.IsMobile} lang={MirraSDK.Language.Current}";

    public static bool IsKnownPortal() =>
        MirraSDK.Platform.Deployment == DeploymentType.Web && MirraSDK.Platform.Current != PlatformType.Unknown;
}
```

## Testing

| Configuration | Value source |
|---------------|--------------|
| `Editor` | `PrototypePlatformInfo`: set `PlatformTypeName`, `DeploymentTypeName`, `AppId` in the Toolkit to simulate a portal |
| `MirraWeb` | `mirraSDK.js`; `Framework > Force Platform Type` in the Toolkit forces a platform for test builds |
| `Fallback` / `UnityEngine` | Fallback defaults |

Clear **Force Platform Type** before a release build.

## Pitfalls

- Writing `if (Current == PlatformType.YandexGames)` all over the code base: ads and payments already route through providers.
- Treating `Deployment == Web` as "desktop": use `MirraSDK.Device.IsMobile` for form factor.
- Shipping a build with a forced platform type.
