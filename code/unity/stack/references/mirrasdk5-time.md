# MirraSDK5 — Time (`MirraSDK.Time`)

> **Base path:** `Runtime/Common/Interfaces/Time/`, behaviour in `Runtime/Common/Wrappers/Time/CommonTimeScale.cs`, `Runtime/System/Time/SystemDateTime.cs`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-pause.md](mirrasdk5-pause.md), [mirrasdk5-audio.md](mirrasdk5-audio.md)

---

## API

| Member | Signature | Behaviour |
|--------|-----------|-----------|
| Time scale | `float Scale { get; set; }` | **Replaces `Time.timeScale` everywhere** |
| Current date | `DateTime CurrentDate { get; }` | `DateTime.Now` on device (`SystemDateTime`); `DateTime.MinValue` on error |
| Current holiday | `HolidayType CurrentHoliday { get; }` | `None`, `NewYear`, `Halloween`, `Easter` |

## How `Scale` Works

- The setter stores your value. It applies the value immediately unless the game is paused, and while paused it applies `0` and keeps your value for later.
- The getter returns the **live** `Time.timeScale`, which is `0` during any SDK pause (ads, focus loss, portal pause, registered pause sources).
- When the pause ends, the SDK writes your last stored value back.
- `UnityEngineTimeScale` has a `HandlePauseEvents` option (default `true`) in the Toolkit. Turning it off stops the SDK from touching time scale on pause.

```csharp
using MirraGames.SDK;

public sealed class SlowMotion
{
    private const float NormalSpeed = 1f;
    private const float SlowSpeed = 0.3f;

    public void Enter() => MirraSDK.Time.Scale = SlowSpeed;   // survives an ad shown mid-effect
    public void Exit() => MirraSDK.Time.Scale = NormalSpeed;
}
```

## Holidays

`SystemDateTime` matches exact calendar days of the **device clock**: 1 January → `NewYear`, 31 October → `Halloween`, 4 April → `Easter` (a fixed date, not the real Easter). Every other day is `None`. For a seasonal event lasting more than one day, compare `CurrentDate` with your own date range.

## Pitfalls

- **Writing `Time.timeScale` directly:** the SDK overwrites it on the next pause change, and your slow motion or freeze disappears after an ad.
- **Relative changes from the getter:** `MirraSDK.Time.Scale *= 0.5f` during a pause computes from 0. Store the speed you want in your own state.
- **Trusting `CurrentDate` for rewards:** it is the device's local clock and the player can change it. Do not use it as anti-cheat for daily rewards or timers.
- **Expecting `Easter` on the real date:** see Holidays.
