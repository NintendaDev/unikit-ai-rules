# MirraSDK5 — Player Account (`MirraSDK.Player`)

> **Base path:** `Runtime/Common/Interfaces/Player/`, behaviour in `Runtime/Common/Wrappers/Player/CommonPlayerAccount.cs`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-achievements.md](mirrasdk5-achievements.md)

---

## API

| Member | Signature | Notes |
|--------|-----------|-------|
| Display name | `string DisplayName { get; }` | The docs call it guaranteed on every platform |
| First / last name | `string FirstName`, `string LastName` | Often empty |
| Handle / tag | `string Username { get; }` | Often empty |
| Unique id | `string UniqueId { get; }` | Platform user id |
| Logged in? | `bool IsLoggedIn { get; }` | Guest players are `false` |
| Ask to log in | `void InvokeLogin(Action onLoginSuccess = null, Action onLoginError = null)` | Opens the platform login flow |

Getter exceptions are logged and return `string.Empty` (or `false`). The **fallback provider returns `null`** for every string and `false` for `IsLoggedIn`, and `InvokeLogin` calls `onLoginError` immediately.

## Rules

- **Null-coalesce every string,** even `DisplayName`: `MirraSDK.Player.DisplayName ?? string.Empty`, plus your own placeholder ("Player") for empty values.
- **Gate account features on `IsLoggedIn`:** leaderboard scores require a logged-in player. Show a "log in to save your record" button that calls `InvokeLogin`, and re-read player fields and refresh the leaderboard in `onLoginSuccess`.
- **Treat login as optional.** The game must stay fully playable for guests. Treat `onLoginError` (closed dialog, unsupported platform) as "stay a guest", not as an error to show.
- **`UniqueId` is a platform id.** Do not show it in UI. It may be empty for guests and is `null` on fallback, so do not use it as a save key without a fallback.

```csharp
using MirraGames.SDK;

public sealed class ProfileBadge
{
    private const string GuestName = "Player";

    public string Name
    {
        get
        {
            string name = MirraSDK.Player.DisplayName;
            return string.IsNullOrWhiteSpace(name) ? GuestName : name;
        }
    }

    public void RequestLogin(System.Action refreshProfile)
    {
        if (MirraSDK.Player.IsLoggedIn) return;
        MirraSDK.Player.InvokeLogin(onLoginSuccess: refreshProfile, onLoginError: null);
    }
}
```

## Provider Differences

| Configuration | Provider |
|---------------|----------|
| `MirraWeb` | `MirraWebPlayerAccount`: values and login from the portal |
| `Editor`, `UnityEngine`, `Fallback` | `FallbackPlayerAccount`: `null` strings, guest, login always fails |

Test login and named profiles on a web build. The Editor always plays as a guest.

## Pitfalls

- `DisplayName.Length` or string interpolation without a null check on fallback configurations.
- Forcing `InvokeLogin` on startup: login is optional, so offer it from a button the player presses (for example next to the leaderboard).
- Caching player fields before login and never refreshing them after `onLoginSuccess`.
