---
version: 1.0.1
---

# MirraSDK5

> **Scope**: MirraSDK5 (UPM package `com.romanlee17.mirrasdk5`, v5.2.6, namespaces `MirraGames.SDK` and `MirraGames.SDK.Common`) — a cross-platform Unity facade that sends ads, in-game purchases, saves, analytics, achievements and leaderboards, remote flags, localization, platform, player, device, asset loading, audio, time scale and pause through one static `MirraSDK` API backed by per-platform providers. This rule covers how initialization and provider configurations work, which Unity globals the SDK takes over, how its callbacks behave, where the official docs disagree with the shipped code, and which per-module reference to open.
> **Load when**: integrating MirraSDK5 into a web or mobile game, calling any `MirraSDK.*` member, showing interstitial, rewarded or banner ads, selling or restoring in-game purchases, saving progress through the SDK, reporting game-ready or gameplay start and stop, reading leaderboards, achievements, remote flags, the platform language or player data, replacing Time.timeScale or AudioListener calls, reacting to platform pause, choosing the Editor or Build provider configuration in the Toolkit, installing SDK extensions (Appodeal, XSolla, Playgama Bridge), configuring the MirraGames WebGL template, debugging a callback that never fires or an ad that closes instantly.
> **References**: `.unikit/memory/code/stack/references/mirrasdk5-setup.md` (install, asmdef, Toolkit, configurations), `.unikit/memory/code/stack/references/mirrasdk5-achievements.md` (achievements, leaderboards), `.unikit/memory/code/stack/references/mirrasdk5-ads.md` (banner, interstitial, rewarded), `.unikit/memory/code/stack/references/mirrasdk5-analytics.md` (game-ready, gameplay and custom events), `.unikit/memory/code/stack/references/mirrasdk5-assets.md` (Addressables, AssetBundles, StreamingAssets), `.unikit/memory/code/stack/references/mirrasdk5-audio.md` (master volume and audio pause), `.unikit/memory/code/stack/references/mirrasdk5-data.md` (progress saves), `.unikit/memory/code/stack/references/mirrasdk5-device.md` (device info, cursor, browser), `.unikit/memory/code/stack/references/mirrasdk5-flags.md` (experiments and remote flags), `.unikit/memory/code/stack/references/mirrasdk5-language.md` (platform language), `.unikit/memory/code/stack/references/mirrasdk5-pause.md` (pause sources and listeners), `.unikit/memory/code/stack/references/mirrasdk5-payments.md` (purchases, restore, supply counters), `.unikit/memory/code/stack/references/mirrasdk5-platform.md` (platform, deployment, share, rate), `.unikit/memory/code/stack/references/mirrasdk5-player.md` (player account and login), `.unikit/memory/code/stack/references/mirrasdk5-time.md` (time scale, date, holidays), `.unikit/memory/code/stack/references/mirrasdk5-extensions.md` (Appodeal, XSolla, Playgama Bridge), `.unikit/memory/code/stack/references/mirrasdk5-webgl-template.md` (MirraGames WebGL template settings)

---

## Core Concepts

- **One static facade.** `MirraSDK` (namespace `MirraGames.SDK`) exposes one property per module: `Achievements`, `Ads`, `Analytics`, `Assets`, `Audio`, `Data`, `Device`, `Flags`, `Language`, `Pause`, `Payments`, `Platform`, `Player`, `Time`. A `Bootstrap` module exists internally and has no public members.
- **Modules are interfaces, providers are implementations.** Every module is an interface in `MirraGames.SDK.Common` (for example `IAds` = `IBanner` + `IInterstitial` + `IRewarded`). A *configuration* picks one provider class per interface — `MirraWebAds`, `FallbackAds`, `PrototypeAds` and so on.
- **Configurations shipped in 5.2.6:** `Editor` (in-editor simulators plus fallbacks), `UnityEngine` (built-in Unity features, everything else falls back), `Fallback` (logs a warning and does nothing), `MirraWeb` (web portals through `mirraSDK.js`), `YouTubePlayables`, `Android`, `iOS`.
- **Two active configurations.** `Assets/Resources/MirraSDK5/Preferences.json` stores one configuration for the `Editor` group (Play Mode) and one for the `Build` group (players). Edit it through the Toolkit window (`MirraSDK5 > Open Toolkit`), not by hand. Provider options (for example `HandlePauseEvents`, `RewardsSuccess`, simulated language or platform) are saved there too.
- **Generated surface.** The static members (`MirraSDK.WaitForProviders`, `MirraSDK.IsInitialized`, module accessors) and the per-module readiness members (`Is<Module>Initialized`, `Is<Module>Available`, `WaitFor<Module>(Action)` on awaitable modules) are emitted by Roslyn source generators shipped as DLLs. The output is not on disk. Confirm an exact generated name with IDE completion before you rely on it. 5.2.6 has no manual code-generation step.
- **Self-starting.** The SDK instance is created before the first scene loads (`RuntimeInitializeLoadType.BeforeSceneLoad`). No prefab, scene object or bootstrap scene is required. On MirraWeb the bootstrap provider creates the JS SDK instance from the platform settings in `Preferences.json`.
- **Source of truth.** When the GitBook docs and the code disagree, the interfaces under `Library/PackageCache/com.romanlee17.mirrasdk5@*/Runtime/Common/Interfaces/` win. See [Docs vs shipped code](#docs-vs-shipped-code-v526).

## Initialization Gate

Touch no module before the providers report ready. `WaitForProviders` invokes the callback immediately when the SDK is already initialized. Otherwise it queues the callback. If any module is still pending after 15 s of real time, the SDK logs a warning that lists those modules.

```csharp
using MirraGames.SDK;
using UnityEngine;

public sealed class SdkStartup : MonoBehaviour
{
    private void Start() => MirraSDK.WaitForProviders(OnProvidersReady);

    private void OnProvidersReady()
    {
        int bestLevel = MirraSDK.Data.GetInt("progress.best_level"); // saves are loaded now
        Debug.Log($"Language: {MirraSDK.Language.Current}, best level: {bestLevel}");

        // Restore undelivered purchases, apply the language, build the first screen...
        // ...and only when the player can interact:
        MirraSDK.Analytics.GameIsReady();
    }
}
```

- Use `MirraSDK.IsInitialized` only for a cheap synchronous check, for example to guard a button handler. Use `WaitForProviders` for startup flow.
- Do not cache module references before the gate. Always go through `MirraSDK.<Module>`.

## Critical Rules

1. **The SDK owns three Unity globals.** Replace `Time.timeScale` with `MirraSDK.Time.Scale`, `AudioListener.volume` with `MirraSDK.Audio.Volume`, and `AudioListener.pause` with `MirraSDK.Audio.Pause`. The SDK zeroes these globals while the game is paused (ads, tab switch, platform pause). When the pause ends it restores the value last set through the SDK, so a direct write is lost.
2. **Getters return the live value.** During a pause `MirraSDK.Time.Scale` and `MirraSDK.Audio.Volume` read `0`. Keep the value you want in your own field and assign it. Never do `MirraSDK.Time.Scale *= 0.5f`.
3. **Callbacks may run synchronously, late or never.** Fallback providers and failed preconditions call the result callback inside the call itself (an unavailable interstitial calls `onClose(false)` before `InvokeInterstitial` returns). A provider exception is logged and swallowed, and then no callback fires at all. Write callbacks that are safe to run re-entrantly, and never block game flow on a callback without a timeout or a way out for the player.
4. **Your exceptions are swallowed too.** MirraWeb invokes your callbacks from JS inside `try/catch`. If your code throws, the SDK logs the error and the rest of your callback is skipped. Watch the console for `MirraWeb*` errors.
5. **Gate UI by capability, not by platform name.** Hide or disable features whose availability flag is false: `IsRewardedAvailable`, `IsInterstitialAvailable`, `IsBannerAvailable`, `MirraSDK.Ads.IsAvailable`, `MirraSDK.Payments.IsAvailable`, `MirraSDK.Analytics.IsGameplayReporterAvailable` / `IsEventsReporterAvailable`.
6. **Know the active Build configuration.** With `Fallback` (or `UnityEngine`) as the Build configuration, ads, payments, leaderboards and player login silently become no-ops. Rewarded ads return the configured `RewardsSuccess` (default `false`), and `Purchase` calls `onError` immediately. Check the Build configuration before every release build.
7. **The Editor simulates, it does not reproduce.** The `Editor` configuration shows UI Toolkit overlays for ads and purchases, takes language, platform and device values from the Toolkit, and stores data and purchases in `PlayerPrefs`. Some behaviour differs from MirraWeb, purchase supply counting in particular. Do final verification on a web build.
8. **Null-check provider results.** Fallback providers return `default` for reference types: `Leaderboard`, `IRestoreData`, `ProductData` and player name strings can be `null`.
9. **Bind localization to `MirraSDK.Language.Current`.** Most web portals reject games that ignore the platform language at moderation.
10. **Report `GameIsReady` exactly once**, at the moment the game becomes interactive. Report it after loading screens and unskippable intros, not when the scene starts loading.
11. **Use the SDK log when debugging.** Every facade call is logged. Toggle categories with `MirraSDK5 > Logger > EnableTextMessages / EnableWarningMessages / EnableErrorMessages`.

## Module Router

| Area | Facade | Covers | Reference |
|------|--------|--------|-----------|
| Install and configure | — | UPM, namespaces, asmdef references, Toolkit, configurations, tarball, EDM | `mirrasdk5-setup.md` |
| Achievements | `MirraSDK.Achievements` | unlock, Happy Time effect, leaderboard score and table | `mirrasdk5-achievements.md` |
| Ads | `MirraSDK.Ads` | banner, interstitial with frequency cap, rewarded with tags | `mirrasdk5-ads.md` |
| Analytics | `MirraSDK.Analytics` | `GameIsReady`, gameplay start/stop/restart, custom events | `mirrasdk5-analytics.md` |
| Assets | `MirraSDK.Assets` | Addressables, AssetBundles, StreamingAssets loading | `mirrasdk5-assets.md` |
| Audio | `MirraSDK.Audio` | master volume and audio pause that survive SDK pause | `mirrasdk5-audio.md` |
| Saves | `MirraSDK.Data` | typed key-value saves, objects, autosave, deletion | `mirrasdk5-data.md` |
| Device | `MirraSDK.Device` | mobile check, OS type, cursor, opening URLs | `mirrasdk5-device.md` |
| Experiments | `MirraSDK.Flags` | read-only remote flags with defaults | `mirrasdk5-flags.md` |
| Localization | `MirraSDK.Language` | current platform language | `mirrasdk5-language.md` |
| Pause | `MirraSDK.Pause` | pause sources, `IsPaused`, listeners | `mirrasdk5-pause.md` |
| Purchases | `MirraSDK.Payments` | purchase, product data, restore, supply counters | `mirrasdk5-payments.md` |
| Platform | `MirraSDK.Platform` | platform type, deployment, app id, share, rate | `mirrasdk5-platform.md` |
| Player | `MirraSDK.Player` | names, unique id, login | `mirrasdk5-player.md` |
| Time | `MirraSDK.Time` | time scale, current date, holiday | `mirrasdk5-time.md` |
| Extensions | — | Appodeal, XSolla, Playgama Bridge providers | `mirrasdk5-extensions.md` |
| WebGL page | — | MirraGames WebGL template images and settings | `mirrasdk5-webgl-template.md` |

## Docs vs Shipped Code (v5.2.6)

| Docs say | 5.2.6 code | Do this |
|----------|------------|---------|
| `MirraSDK.Device.OpenURL(url)` | `IDeviceBrowser.OpenUrl(string url)` | Call `MirraSDK.Device.OpenUrl(url)` |
| `MirraSDK.Remote.ReleaseAddressable(key)` | No `Remote` module; release lives on `IAddressables` | Call `MirraSDK.Assets.ReleaseAddressable(key)` |
| StreamingAssets methods take a "relative path" | The string goes to `UnityWebRequest` unchanged; `Application.streamingAssetsPath` is never prepended | Build the full URL yourself (see `mirrasdk5-assets.md`) |
| `LoadStreamingAudioClip("….ogg", AudioType.MPEG, …)` | `AudioType` must match the codec | `AudioType.OGGVORBIS` for `.ogg`, `AudioType.MPEG` for `.mp3` |
| "Pause" page is a broken link | `MirraSDK.Pause` exists: `IsPaused`, `Register`, `AddListener`, `RemoveListener` | See `mirrasdk5-pause.md` |
| Interstitial and rewarded take only callbacks | Overloads with `InterstitialParameters` (`PlacementId`, `AdsIntervalSeconds`) and `RewardedParameters` | See `mirrasdk5-ads.md` |
| Supply API undocumented; third-party autodocs call `SupplyProduct` inside `Purchase` `onSuccess` | MirraWeb already wraps `onSuccess` in `SupplyProduct(tag, onSuccess, true)` | Grant in `onSuccess` only; never call `SupplyProduct` there |
| `Analytics.Report(...)` documented as a general analytics call | The `MirraWeb` configuration maps the events reporter to `FallbackEventsReporter` (no-op) | Check `IsEventsReporterAvailable`; do not count on `Report` reaching a dashboard on web |
| Extension pages: "Regenerate Scripts and Assemblies", "extension for MirraSDK 4" | No such Toolkit command in 5.2.6 (source generators run automatically) | Confirm that an extension supports SDK5 before installing it |
| — | `INoAds` exists in `Common` but is not part of `IAds` and has no provider | Implement "no ads" in game logic |
| Samples with `TimeSpan = DateTime.Now - …`, `LoadStreamingJSON<LevelData>` next to `class Example`, a trailing comma in `Purchase(...)` | Typos | Never paste doc samples verbatim |

## Reference Lookup Workflow

1. Before writing any MirraSDK call, apply the **Critical Rules** above.
2. Open the reference for the facade property you are about to call (Module Router). Each reference lists signatures, provider differences and pitfalls for that module only.
3. Installing, updating, adding asmdef references or switching configurations → `mirrasdk5-setup.md`.
4. Preparing a web build → `mirrasdk5-webgl-template.md`, and the Build configuration check in `mirrasdk5-setup.md`.
5. Connecting a third-party ad or payment provider → `mirrasdk5-extensions.md`.
6. If a member is not in a reference, read the interface under `Runtime/Common/Interfaces/` of the installed package. Do not guess from the docs.

## Anti-patterns

- Writing `Time.timeScale`, `AudioListener.volume` or `AudioListener.pause` directly in a project that uses MirraSDK.
- Calling any module before `WaitForProviders` fired.
- Granting a reward in `onOpen`, or without checking `isSuccess` in `onClose`.
- Resuming game flow only in `onOpen`: fallbacks and frequency caps skip `onOpen` and call `onClose(false)` directly.
- Calling `MirraSDK.Payments.SupplyProduct` inside a `Purchase` success callback.
- Using `MirraSDK.Data.DeleteAll()` as "reset progress": it also deletes purchase supply counters.
- Registering pauses with `new object()` sources: every plain object shares one key.
- Shipping with `Fallback` as the Build configuration.
- Copying GitBook samples verbatim (see the table above).

## Source Map

| Source | Used for |
|--------|----------|
| https://romanlee17.gitbook.io/mirrasdk (MirraSDK5 section, via `llms-full.txt`) | Module list, documented API calls, GameIsReady, language and audio/time replacement rules, payments restore, template, extensions, setup pages |
| `Library/PackageCache/com.romanlee17.mirrasdk5@862b897a66b3/Runtime/Common/Interfaces/` | Exact signatures, the Pause module, parameter types, enums |
| `Library/PackageCache/com.romanlee17.mirrasdk5@862b897a66b3/Runtime/Common/Wrappers/` | Callback semantics, exception swallowing, pause effect on time and audio, data save throttling, supply counters |
| `Library/PackageCache/com.romanlee17.mirrasdk5@862b897a66b3/Runtime/{MirraWeb,Fallback,Prototype,UnityEngine,SDK}/` | Provider differences, configurations, Preferences.json groups, BeforeSceneLoad startup |
| `…/Runtime/Common/Editor/MirraGames.SDK.Common.SourceGenerator.dll` (string templates) | Generated `WaitForProviders` / `IsInitialized` / readiness members, 15 s startup warning |
| Context7 `/mirrasdk/sdk5` (repository autodocs) | Cross-check of pause, ads parameters and payments supply; its `SupplyProduct`-in-`onSuccess` sample is rejected in favour of the provider code |
