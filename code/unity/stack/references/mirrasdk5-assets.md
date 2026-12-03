# MirraSDK5 — Asset Loading (`MirraSDK.Assets`)

> **Base path:** `Runtime/Common/Interfaces/Assets/`, providers in `Runtime/Addressables/Assets/`, `Runtime/UnityEngine/Assets/`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-setup.md](mirrasdk5-setup.md)

`IAssets` = `IAddressables` + `IAssetBundles` + `IStreamingAssets`. All three are callback-based wrappers over Unity APIs (`Addressables.LoadAssetAsync`, `UnityWebRequestAssetBundle`, `UnityWebRequest*`).

---

## API

| Area | Member | Signature |
|------|--------|-----------|
| Addressables | Load | `void LoadAddressable<T>(string addressableKey, Action<T> onSuccess, Action onError = null)` |
| Addressables | Release | `void ReleaseAddressable(string addressableKey)` |
| AssetBundles | Load | `void LoadBundle(string bundleTag, string bundleURL, Action<AssetBundle> onSuccess, Action onError = null)` |
| AssetBundles | Release | `void ReleaseBundle(string bundleTag, bool unloadAllObjects)` |
| StreamingAssets | Audio | `void LoadStreamingAudioClip(string relativePath, AudioType audioType, Action<AudioClip> onSuccess, Action onError = null)` |
| StreamingAssets | Text | `void LoadStreamingText(string relativePath, Action<string> onSuccess, Action onError = null)` |
| StreamingAssets | Texture | `void LoadStreamingTexture2D(string relativePath, Action<Texture2D> onSuccess, Action onError = null)` |
| StreamingAssets | JSON | `void LoadStreamingJSON<T>(string relativePath, Action<T> onSuccess, Action onError = null)` |

The GitBook sample `MirraSDK.Remote.ReleaseAddressable` is wrong. Use `MirraSDK.Assets.ReleaseAddressable`.

## Addressables

- The provider stores **one handle per key**. Loading the same key twice overwrites the stored handle, so only the last load can be released and the earlier handle leaks.
- Load each key once, cache the result yourself, and call `ReleaseAddressable(key)` once when every user of the asset is done.
- A failed load removes the handle and calls `onError`.
- The package depends on `com.unity.addressables`. Addressable groups and content builds are configured in Unity's Addressables tooling, not in MirraSDK.

```csharp
using System.Collections.Generic;
using MirraGames.SDK;
using UnityEngine;

public sealed class AddressablePrefabCache
{
    private readonly Dictionary<string, GameObject> _loaded = new();
    private readonly HashSet<string> _pending = new();

    public void Get(string key, System.Action<GameObject> onReady, System.Action onFailed)
    {
        if (_loaded.TryGetValue(key, out GameObject prefab)) { onReady(prefab); return; }
        if (!_pending.Add(key)) return;   // a load is already running; extend with a waiter list if needed

        MirraSDK.Assets.LoadAddressable<GameObject>(key,
            loadedPrefab => { _pending.Remove(key); _loaded[key] = loadedPrefab; onReady(loadedPrefab); },
            () => { _pending.Remove(key); onFailed(); });
    }

    public void Release(string key)
    {
        if (_loaded.Remove(key)) MirraSDK.Assets.ReleaseAddressable(key);
    }
}
```

## AssetBundles

- `bundleTag` is your own name for the loaded bundle. Release uses it.
- Release before loading the same bundle again. Unity refuses to load a bundle whose files are already loaded.
- `unloadAllObjects: true` destroys every asset loaded from the bundle, including ones still referenced in the scene. Use `false` when objects must survive.
- On web builds the URL must be reachable from the game page (same origin or CORS enabled).

## StreamingAssets

- **The path is not resolved for you.** In 5.2.6 the provider passes the string straight to `UnityWebRequest`. A bare `"levels/01.json"` resolves against the page URL on web, not against the `StreamingAssets` folder. Build the full location from `Application.streamingAssetsPath`.
- **Match `AudioType` to the file:** `AudioType.OGGVORBIS` for `.ogg`, `AudioType.MPEG` for `.mp3`, `AudioType.WAV` for `.wav`. The GitBook sample pairs `.ogg` with `MPEG`.
- **`LoadStreamingJSON` never reports download failures.** It calls `onError` only when parsing throws. If the request fails, no callback fires. Use `LoadStreamingText` plus your own `JsonUtility.FromJson` when you need a failure path.
- JSON is parsed with `JsonUtility`, so the target type must be `[Serializable]` with public fields.

```csharp
using MirraGames.SDK;
using UnityEngine;

public static class StreamingPaths
{
    public static string Url(string relativePath) =>
        Application.streamingAssetsPath.TrimEnd('/') + "/" + relativePath.TrimStart('/');
}

// usage
MirraSDK.Assets.LoadStreamingAudioClip(
    StreamingPaths.Url("music/menu.ogg"), AudioType.OGGVORBIS,
    clip => musicSource.clip = clip,
    () => Debug.LogWarning("Menu music failed to load"));
```

## Provider Differences

| Configuration | Addressables | AssetBundles | StreamingAssets |
|---------------|-------------|--------------|-----------------|
| `Editor`, `UnityEngine`, `MirraWeb` | `UnityEngineAddressables` | `UnityEngineAssetBundles` | `UnityEngineStreamingAssets` |
| `Fallback` | Fallback (no-op) | Fallback (no-op) | Fallback (no-op) |

## Pitfalls

- Waiting forever on a callback: a wrapper exception logs and skips both callbacks. Add a timeout for loading screens.
- Calling `ReleaseAddressable` per instance when several objects share one key: the first release frees the asset for everyone.
- Testing StreamingAssets only in the Editor: local file paths behave differently from web URLs. Verify on a web build.
