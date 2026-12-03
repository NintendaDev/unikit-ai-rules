# MirraSDK5 — Achievements and Leaderboards (`MirraSDK.Achievements`)

> **Base path:** `Runtime/Common/Interfaces/Achievements/`, behaviour in `Runtime/Common/Wrappers/Achievements/CommonAchievements.cs`, `Runtime/MirraWeb/Achievements/MirraWebAchievements.cs`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-player.md](mirrasdk5-player.md)

---

## API

| Member | Signature | Notes |
|--------|-----------|-------|
| Celebration effect | `void HappyTime()` | Asks the platform for its "happy time" effect, for example after a record or a big win |
| Unlock achievement | `void Unlock(string achievementId)` | Fire-and-forget |
| Read own score | `void GetScore(string boardId, Action<int> onScore)` | Async |
| Submit score | `void SetScore(string boardId, int score)` | Fire-and-forget |
| Read board | `void GetLeaderboard(string boardId, Action<Leaderboard> onLeaderboard)` | Async |

Types (namespace `MirraGames.SDK.Common`):

| Type | Members (public fields) |
|------|------------------------|
| `Leaderboard` (record) | `PlayerScore[] players` |
| `PlayerScore` (record, `[Serializable]`) | `string displayName`, `int position`, `int score`, `string profilePictureUrl` |

Scores are `int`. Convert times or fractional values to a fixed-point integer (for example milliseconds) before `SetScore`.

## Rules

- **Leaderboard scores need a logged-in player.** Reading and saving a score works only when `MirraSDK.Player.IsLoggedIn` is true. Offer `MirraSDK.Player.InvokeLogin(...)` first (see `mirrasdk5-player.md`).
- **Board size depends on the provider.** On MirraWeb, `players` holds between 0 and 50 entries. Render an empty state for 0.
- **Null-check the result.** Fallback providers call `onLeaderboard(null)` and `onScore(0)`. A provider exception means no callback at all, so do not block UI waiting for it.
- **Submit records, not every result.** Compare with the score you already know and call `SetScore` only when the new score is better. Whether the platform keeps the best or the last value is not documented.

## Patterns

**Submit a record and celebrate.**

```csharp
using MirraGames.SDK;

public sealed class RecordSubmitter
{
    private const string BoardId = "best_score";

    public void Submit(int score, int knownBest)
    {
        if (!MirraSDK.Player.IsLoggedIn || score <= knownBest) return;

        MirraSDK.Achievements.SetScore(BoardId, score);
        MirraSDK.Achievements.HappyTime();
    }
}
```

**Show the table defensively.**

```csharp
using MirraGames.SDK;
using MirraGames.SDK.Common;

public void LoadTable(System.Action<PlayerScore[]> show, System.Action showEmpty)
{
    MirraSDK.Achievements.GetLeaderboard("best_score", leaderboard =>
    {
        PlayerScore[] rows = leaderboard?.players;
        if (rows == null || rows.Length == 0) { showEmpty(); return; }
        show(rows);   // rows[i].position, displayName, score, profilePictureUrl
    });
}
```

`profilePictureUrl` is a remote image URL. Load it asynchronously and keep a placeholder avatar for failures.

## Provider Differences

| Provider | `Unlock` / `SetScore` / `HappyTime` | `GetScore` | `GetLeaderboard` |
|----------|-------------------------------------|------------|------------------|
| `MirraWebAchievements` (MirraWeb) | Sent to the portal | Async from the portal | Async, 0–50 players |
| `FallbackAchievements` (Editor, UnityEngine, Fallback) | Warning only | `onScore(0)` synchronously | `onLeaderboard(null)` synchronously |

The Editor configuration uses the fallback. Test leaderboards on a web build with a logged-in account.

## Pitfalls

- Treating `GetScore` returning `0` as "no record": it is also the fallback and logged-out result.
- Dereferencing `leaderboard.players` without a null check.
- Submitting a score for a guest and expecting it to appear in the table.
- Achievement ids and board ids must match the ids configured on the portal. Typos fail silently.
