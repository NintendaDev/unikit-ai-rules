# MirraSDK5 — Experiments and Remote Flags (`MirraSDK.Flags`)

> **Base path:** `Runtime/Common/Interfaces/Flags/IFlags.cs`, provider `Runtime/MirraWeb/Flags/MirraWebFlags.cs`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-data.md](mirrasdk5-data.md)

Flags are **read-only** values that the platform delivers to the game: experiment groups (A/B tests) and remote configuration set in the portal console.

---

## API

| Member | Signature |
|--------|-----------|
| Read | `bool GetBool(string key, bool defaultValue = false)`, `int GetInt(string key, int defaultValue = 0)`, `float GetFloat(string key, float defaultValue = 0f)`, `string GetString(string key, string defaultValue = "")` |
| Exists? | `bool HasKey(string key)` |
| Readiness (generated, awaitable module) | `IsFlagsInitialized`, `IsFlagsAvailable`, `WaitForFlags(Action)` |

Every getter returns `defaultValue` when the key is missing or the provider throws. There are no setters.

## Rules

- **Always pass an explicit default equal to the control behaviour.** The Editor, UnityEngine and Fallback configurations use `FallbackFlags`, which returns defaults, and a flag missing on the portal does the same. The game must be correct with defaults alone.
- **Read after `MirraSDK.WaitForProviders`.**
- **Read once per session and cache.** Apply flag values when the session starts, not mid-level, so a player never sees the rules change during play.
- **Keep keys in one place.** Define constants for flag keys and defaults together, so the console setup and the code cannot drift apart.
- Use `HasKey` to tell "experiment not running" from "experiment running with a value equal to the default", for example before reporting which group the player is in.

```csharp
using MirraGames.SDK;

public readonly struct BalanceFlags
{
    private const string StartCoinsKey = "start_coins";
    private const int StartCoinsDefault = 100;
    private const string ShowHintsKey = "show_hints";
    private const bool ShowHintsDefault = true;

    public readonly int StartCoins;
    public readonly bool ShowHints;

    private BalanceFlags(int startCoins, bool showHints)
    {
        StartCoins = startCoins;
        ShowHints = showHints;
    }

    public static BalanceFlags Read() => new(
        MirraSDK.Flags.GetInt(StartCoinsKey, StartCoinsDefault),
        MirraSDK.Flags.GetBool(ShowHintsKey, ShowHintsDefault));
}
```

## Pitfalls

- Using `MirraSDK.Flags` to store anything: use `MirraSDK.Data` for saves.
- Relying on the type-default (`0`, `false`, `""`) instead of a deliberate default.
- Testing experiments only in the Editor: the fallback provider never returns remote values. Verify on a web build with the experiment configured on the portal.
