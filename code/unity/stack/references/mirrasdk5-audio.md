# MirraSDK5 — Audio Settings (`MirraSDK.Audio`)

> **Base path:** `Runtime/Common/Interfaces/Audio/IAudio.cs`, behaviour in `Runtime/Common/Wrappers/Audio/CommonAudio.cs`, `Runtime/UnityEngine/Audio/UnityEngineAudio.cs`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-pause.md](mirrasdk5-pause.md), [mirrasdk5-time.md](mirrasdk5-time.md)

---

## API

| Member | Signature | Replaces |
|--------|-----------|----------|
| Master volume | `float Volume { get; set; }` | `AudioListener.volume` |
| Master audio pause | `bool Pause { get; set; }` | `AudioListener.pause` |

## Behaviour

- **Setters buffer.** `Volume = v` stores `v` and applies it unless the game is paused or muted. During a pause the listener volume stays at `0`. `Pause = p` applies `sdkPaused || p`.
- **Getters are live.** `Volume` returns `AudioListener.volume`, which reads `0` during an SDK pause, and `Pause` returns `AudioListener.pause`.
- **Pause handling** is on by default (`HandlePauseEvents` in `UnityEngineAudio`). On pause the SDK sets volume to 0 and pauses the listener. On resume it restores your buffered volume and pause flag.
- **Scope:** only the global `AudioListener` is controlled. `AudioMixer` groups and per-source volumes are untouched but still go silent, because the listener is the master.
- YouTube Playables uses its own audio provider, where the platform controls sound. Treat the values you set as requests there.

## Patterns

**Sound toggle that survives ads and tab switches.**

```csharp
using MirraGames.SDK;
using UnityEngine;

public sealed class SoundSettings
{
    private const string VolumeKey = "settings.master_volume";

    public float MasterVolume { get; private set; } = 1f;

    public void Load()
    {
        MasterVolume = MirraSDK.Data.GetFloat(VolumeKey, 1f);
        MirraSDK.Audio.Volume = MasterVolume;
    }

    public void SetVolume(float value)
    {
        MasterVolume = Mathf.Clamp01(value);
        MirraSDK.Audio.Volume = MasterVolume;              // applied now or after the current pause
        MirraSDK.Data.SetFloat(VolumeKey, MasterVolume);
    }
}
```

Show `MasterVolume` in the settings UI, not `MirraSDK.Audio.Volume`. The getter reads 0 while an ad is on screen.

## Pitfalls

- **Writing `AudioListener.volume` or `AudioListener.pause`:** the SDK overwrites them on the next pause change, and the player's mute setting is lost after an ad.
- **Using the getter as the stored setting:** saving `MirraSDK.Audio.Volume` during a pause stores 0.
- **Your own pause menu calling `MirraSDK.Audio.Pause = true`:** it works, but prefer `MirraSDK.Pause.Register(...)` so time and audio stop together.
