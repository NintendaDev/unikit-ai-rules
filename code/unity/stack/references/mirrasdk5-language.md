# MirraSDK5 — Localization Language (`MirraSDK.Language`)

> **Base path:** `Runtime/Common/Interfaces/Language/`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-platform.md](mirrasdk5-platform.md)

---

## API

| Member | Signature | Notes |
|--------|-----------|-------|
| Current language | `LanguageType MirraSDK.Language.Current { get; }` | Returns `English` if the provider throws |

`LanguageType` (5.2.6, in declaration order): `English`, `Russian`, `Japanese`, `Chinese`, `Turkish`, `Hindi`, `Korean`, `Portuguese`, `Indonesian`, `German`, `Spanish`, `Italian`, `Ukrainian`, `Polish`, `French`, `Danish`, `Czech`, `Afrikaans`, `Icelandic`, `Norwegian`, `Swedish`, `Dutch`, `Slovak`, `Thai`, `Vietnamese`.

## Rules

- **Bind the game language to `MirraSDK.Language.Current`.** Most web portals check at moderation that the game shows the platform's language. Do not use `Application.systemLanguage` or a browser setting instead.
- Read it after `MirraSDK.WaitForProviders` and apply it before the first localized screen is shown.
- Map `LanguageType` to your own locale identifiers in **one table**, and fall back to a supported language (usually English) for values you have not translated. New enum members can appear in SDK updates.
- An in-game language switcher may let the player override the platform language. Start from the platform value on first launch and persist the player's choice through `MirraSDK.Data`.

```csharp
using System.Collections.Generic;
using MirraGames.SDK;
using MirraGames.SDK.Common;

public static class GameLocale
{
    private const string Fallback = "en";

    private static readonly Dictionary<LanguageType, string> Codes = new()
    {
        [LanguageType.English] = "en",
        [LanguageType.Russian] = "ru",
        [LanguageType.Turkish] = "tr",
    };

    public static string FromPlatform() =>
        Codes.TryGetValue(MirraSDK.Language.Current, out string code) ? code : Fallback;
}
```

## Provider Differences

| Configuration | Provider | Source of the value |
|---------------|----------|---------------------|
| `MirraWeb` | `MirraWebLanguageInfo` | Portal language from `mirraSDK.js` |
| `Editor` | `PrototypeLanguageInfo` | `CurrentName` chosen in the Toolkit; switch it to test translations |
| `UnityEngine` | `UnityEngineLanguageInfo` | `Application.systemLanguage`, mapped for 14 non-English languages; everything else → `English` |
| `Fallback` | `FallbackLanguageInfo` | Always `English` (enum default) |

## Pitfalls

- Casting `LanguageType` to `int` and storing it: the order is SDK-defined. Store your own locale code instead.
- Checking the language before the providers are ready: you get the default value and show the wrong language on the first frame.
