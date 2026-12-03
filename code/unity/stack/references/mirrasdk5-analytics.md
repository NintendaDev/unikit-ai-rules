# MirraSDK5 — Analytics (`MirraSDK.Analytics`)

> **Base path:** `Runtime/Common/Interfaces/Analytics/`, behaviour in `Runtime/Common/Wrappers/Analytics/`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-platform.md](mirrasdk5-platform.md)

`IAnalytics` = `IGameplayReporter` (platform lifecycle signals) + `IEventsReporter` (custom events).

---

## API

| Member | Signature | Purpose |
|--------|-----------|---------|
| Gameplay reporter available | `bool MirraSDK.Analytics.IsGameplayReporterAvailable` | Lifecycle signals supported here |
| Game ready | `void GameIsReady()` | The game finished loading and is interactive |
| Gameplay active | `void GameplayStart(int level = 0)` | The player is actually playing |
| Gameplay restarted | `void GameplayRestart(int level = 0)` | A new attempt after a loss or a level restart |
| Gameplay passive | `void GameplayStop(int level = 0)` | Main menu, pause, or any screen where the player is not playing |
| Events reporter available | `bool MirraSDK.Analytics.IsEventsReporterAvailable` | Custom events supported here |
| Event | `void Report(string eventName)` | |
| Event with value | `void Report(string eventName, string eventValue)` | |
| Event with parameters | `void Report(string eventName, Dictionary<string, object> eventParameters)` | |

All calls are fire-and-forget. Exceptions are logged and swallowed.

## Game Ready Rules

- Call `GameIsReady()` **once**, at the exact moment the player can press interactive elements. That is after every progress bar, engine logo and start screen.
- If an unskippable story text or tutorial plays first, call it after that sequence ends.
- The portal takes this signal as "loading finished". A call at scene start (too early) or no call at all tells the platform the wrong thing.

## Gameplay Start / Stop

| Situation | Call |
|-----------|------|
| Level or run begins, the player controls the game | `GameplayStart(level)` |
| Player retries after a loss, or restarts the level | `GameplayRestart(level)` |
| Main menu, pause menu, result screen, shop | `GameplayStop(level)` |
| Returning from menu or pause into play | `GameplayStart(level)` |

Keep the calls balanced: every passive phase starts with `GameplayStop` and every return to play with `GameplayStart`. The `level` argument is optional (0). Pass your level index when the game has levels.

The SDK pauses time automatically during ads and focus loss, but it does **not** send `GameplayStop` for those pauses. The docs do not say whether a portal expects a stop signal around ads. Check that portal's requirements.

```csharp
using MirraGames.SDK;

public sealed class LevelFlow
{
    private int _levelIndex;

    public void StartLevel(int levelIndex)
    {
        _levelIndex = levelIndex;
        MirraSDK.Analytics.GameplayStart(_levelIndex);
    }

    public void OpenPauseMenu() => MirraSDK.Analytics.GameplayStop(_levelIndex);
    public void ClosePauseMenu() => MirraSDK.Analytics.GameplayStart(_levelIndex);
    public void RetryAfterLoss() => MirraSDK.Analytics.GameplayRestart(_levelIndex);
    public void ShowResults() => MirraSDK.Analytics.GameplayStop(_levelIndex);
}
```

## Custom Events

```csharp
using System.Collections.Generic;
using MirraGames.SDK;

if (MirraSDK.Analytics.IsEventsReporterAvailable)
{
    MirraSDK.Analytics.Report("tutorial_complete", new Dictionary<string, object>
    {
        ["seconds"] = 94,
        ["skipped_steps"] = false
    });
}
```

- Use stable snake_case event names and primitive parameter values (`int`, `float`, `bool`, `string`).
- Report on discrete events (level complete, purchase opened), not per frame.

## Provider Differences

| Configuration | Gameplay reporter | Events reporter |
|---------------|------------------|-----------------|
| `MirraWeb` | `MirraWebGameplayReporter` (sent to the portal) | `FallbackEventsReporter` — `Report` only logs "not implemented" |
| `Editor`, `UnityEngine`, `Fallback` | Fallback (logs only) | Fallback (logs only) |

In 5.2.6 `Report` reaches no dashboard on MirraWeb. Treat custom events as best effort, and use a separate analytics provider if you need them.

## Pitfalls

- `GameIsReady()` in `Awake` of the first scene: reported before the game is interactive.
- Calling `GameIsReady()` on every scene load: it is a one-time startup signal.
- Unbalanced `GameplayStart`/`GameplayStop` around menus and results.
- Building analytics dashboards on `Report` for the MirraWeb configuration.
