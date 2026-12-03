# MirraSDK5 — Pause (`MirraSDK.Pause`)

> **Base path:** `Runtime/Common/Interfaces/Pause/IPause.cs`, behaviour in `Runtime/Common/Wrappers/Pause/CommonPause.cs`, `Runtime/MirraWeb/Pause/MirraWebPause.cs`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-time.md](mirrasdk5-time.md), [mirrasdk5-audio.md](mirrasdk5-audio.md), [mirrasdk5-ads.md](mirrasdk5-ads.md)

The GitBook "Pause" page is a broken link. Everything below comes from the 5.2.6 source.

---

## API

| Member | Signature | Behaviour |
|--------|-----------|-----------|
| Paused? | `bool IsPaused { get; }` | True while **any** source holds a pause |
| Hold / release | `void Register(object source, bool value)` | `true` adds the source, `false` removes it |
| Listen | `void AddListener(Action<bool> onPauseChange)` | Called with the new state on every **change**; duplicates and `null` ignored |
| Stop listening | `void RemoveListener(Action<bool> onPauseChange)` | Safe to call from inside the listener |

## Model

- A pause is a **set of sources**. The game is paused while the set is non-empty, so overlapping pauses (ad + tab switch + your menu) resolve correctly.
- **Source key:** a `string` source is used as-is. Any other object is keyed by `source.GetType().ToString()`. Two instances of the same class share one key, and every `new object()` is the key `System.Object`.
- **Effect of a pause** (default provider settings): `MirraSDK.Time.Scale` is forced to 0, `MirraSDK.Audio.Volume` to 0, and `MirraSDK.Audio.Pause` to true. When the last source releases, the values last set through the SDK come back. Turn this off per provider with `HandlePauseEvents` (`UnityEngineTimeScale`, `UnityEngineAudio`) in the Toolkit.
- **Listeners** fire only when `IsPaused` actually flips. Platform pauses arrive synchronously, so the game can react before its main loop stops. A throwing listener is logged and does not stop the others.

## Built-in Sources

| Source key | Raised by |
|------------|-----------|
| `InvokeInterstitial`, `InvokeRewarded` | Ads, from open to close |
| `OnApplicationFocus` | Window lost focus (Editor/UnityEngine and MirraWeb) |
| `OnApplicationPause` | Unity's `OnApplicationPause(true)` callback |
| `OnExternalPauseChange` | MirraWeb: the portal asked the game to pause (portal overlays, platform events) |

MirraWeb specifics:

- An ad iframe can steal focus and never give it back. Closing an ad therefore also releases the focus pause.
- A key press or touch releases a stale focus pause **only when the legacy Input Manager is enabled** (`ENABLE_LEGACY_INPUT_MANAGER`). Projects set to Input System only do not get this release, and a lost focus event then keeps the game paused until the window regains focus or an ad closes.

## Patterns

**Pause from your own UI with a unique string key.**

```csharp
using MirraGames.SDK;
using UnityEngine;

public sealed class PauseMenuWindow : MonoBehaviour
{
    private const string PauseSource = "ui.pause_menu";

    private void OnEnable() => MirraSDK.Pause.Register(PauseSource, true);
    private void OnDisable() => MirraSDK.Pause.Register(PauseSource, false);
}
```

**React to any pause (for example, stop a real-time countdown).**

```csharp
public sealed class RoundTimer : System.IDisposable
{
    private bool _isFrozen;

    public RoundTimer() => MirraSDK.Pause.AddListener(OnPauseChanged);

    public void Dispose() => MirraSDK.Pause.RemoveListener(OnPauseChanged);

    private void OnPauseChanged(bool isPaused) => _isFrozen = isPaused;
}
```

## Pitfalls

- **Shared keys:** `Register(this, …)` from two instances of one class collapses them into one source. The first `false` unpauses while the other still wants the pause. Use distinct strings.
- **Unbalanced calls:** every `Register(key, true)` needs a matching `Register(key, false)`, including when the object is destroyed (`OnDisable` / `Dispose`).
- **Unscaled time keeps running:** the pause works through time scale and the audio listener. `Time.unscaledDeltaTime`, `WaitForSecondsRealtime`, and UI animations that ignore time scale keep going. Freeze them through a pause listener.
- **Your own `Time.timeScale = 0` menu pause:** it fights the SDK. Register a pause source instead.
- **Leaked listeners:** `AddListener` holds a strong reference. Remove the listener when its owner is destroyed.
