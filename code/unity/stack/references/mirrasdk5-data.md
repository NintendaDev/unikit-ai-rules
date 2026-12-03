# MirraSDK5 — Progress Saves (`MirraSDK.Data`)

> **Base path:** `Runtime/Common/Interfaces/Data/`, behaviour in `Runtime/Common/Wrappers/Data/CommonData.cs`, `Runtime/MirraWeb/Data/MirraWebData.cs`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-payments.md](mirrasdk5-payments.md)

---

## API

| Member | Signature |
|--------|-----------|
| Read | `bool GetBool(string key, bool defaultValue = false)`, `int GetInt(string key, int defaultValue = 0)`, `float GetFloat(string key, float defaultValue = 0f)`, `string GetString(string key, string defaultValue = "")` |
| Write | `void SetBool/SetInt/SetFloat/SetString(string key, T value, bool important = true)` |
| Objects | `T GetObject<T>(string key, T defaultValue = default)`, `void SetObject<T>(string key, T value, bool important = true)` |
| Flush request | `void Save()` |
| Query / delete | `bool HasKey(string key)`, `void DeleteKey(string key)`, `void DeleteAll()` |
| Readiness (generated, awaitable module) | `IsDataInitialized`, `IsDataAvailable`, `WaitForData(Action)` |

- `important = true` (the default) requests a save right after the write. Pass `false` while you batch several writes, then call `Save()` once.
- Read saves only after `MirraSDK.WaitForProviders` (or `WaitForData`). The common data provider loads the JSON asynchronously and is not ready earlier.

## Storage Model

| Aspect | Behaviour |
|--------|-----------|
| Where | MirraWeb: the portal's cloud or local storage through `mirraSDK.js`. Editor / UnityEngine: one JSON string in `PlayerPrefs` key `MirraGames.SDK.Data` |
| Types | Four separate dictionaries (bool, int, float, string). `SetInt("x")` and `SetBool("x")` are two different values. `HasKey` and `DeleteKey` cover all four |
| Objects | Serialized with `JsonUtility` into the **string** dictionary. `SetString("k")` and `SetObject("k")` overwrite each other |
| Write timing (common provider) | A requested save is written at the end of the frame, then the writer waits 3 s of real time before it writes again. Writes made inside that window are flushed afterwards. MirraWeb delegates timing to JS; do not assume a write is durable in the same frame |
| Errors | Every call is wrapped: failures log an error and return the `defaultValue` |

## Patterns

**One serializable save object per aggregate, written in one flush.**

```csharp
using System;
using System.Collections.Generic;
using MirraGames.SDK;

[Serializable]
public sealed class ProgressSave
{
    public int Version = 1;
    public int CurrentLevel;
    public int Coins;
    public List<string> UnlockedSkins = new();   // List<T> works with JsonUtility, Dictionary does not
}

public sealed class ProgressStore
{
    private const string Key = "progress";

    public ProgressSave Load() => MirraSDK.Data.GetObject(Key, new ProgressSave());

    public void Store(ProgressSave save) => MirraSDK.Data.SetObject(Key, save); // important: true → saves
}
```

**Batch primitive writes.**

```csharp
MirraSDK.Data.SetInt("stats.games_played", gamesPlayed, important: false);
MirraSDK.Data.SetFloat("stats.best_time", bestTime, important: false);
MirraSDK.Data.Save();
```

**Reset progress without touching purchase counters.**

```csharp
foreach (string key in new[] { "progress", "stats.games_played", "stats.best_time" })
{
    MirraSDK.Data.DeleteKey(key);
}
```

## Pitfalls

- **`DeleteAll()` as "reset progress":** it also deletes `consume-count-*` purchase counters. The next `RestorePurchases` then grants every purchase again. Delete your own keys explicitly.
- **Reserved prefix:** do not name your keys `consume-count-…`. That namespace belongs to the payments supply counters.
- **`JsonUtility` limits:** only `[Serializable]` classes and structs with serializable fields. No `Dictionary`, no properties, no top-level primitives or arrays (wrap them in a class), no polymorphism. Unsupported members are silently dropped.
- **Missing `[Serializable]` on nested types:** their fields are skipped with no error, and the data is gone after a reload. Mark every nested class or struct.
- **Schema changes:** add a version field and migrate on load. `JsonUtility` ignores JSON fields the class no longer has, and fields absent from old JSON keep their initializer values.
- **Reading before the gate:** you get the `defaultValue` and may overwrite real progress with it.
- **Writing every frame:** the common provider throttles to one write per 3 s, so per-frame `Set*` calls waste work. Write on meaningful events (level end, purchase, settings change).
- **Testing a first launch in the Editor:** delete the `PlayerPrefs` key `MirraGames.SDK.Data` (or call `DeleteAll()` in the Editor only).
