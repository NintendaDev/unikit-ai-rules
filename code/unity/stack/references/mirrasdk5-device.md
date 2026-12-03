# MirraSDK5 — Device (`MirraSDK.Device`)

> **Base path:** `Runtime/Common/Interfaces/Device/`
> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-platform.md](mirrasdk5-platform.md)

`IDevice` = `IDeviceInfo` + `IDeviceCursor` + `IDeviceBrowser`.

---

## API

| Member | Signature | Notes |
|--------|-----------|-------|
| Mobile device? | `bool IsMobile { get; }` | On MirraWeb, detected by the JS layer from the browser |
| Operating system | `SystemType SystemType { get; }` | `Unknown`, `Android`, `iOS`, `Windows`, `Linux`, `Mac` |
| Cursor visibility | `bool CursorVisible { get; set; }` | Replaces `Cursor.visible` |
| Cursor lock | `CursorLockMode CursorLock { get; set; }` | Replaces `Cursor.lockState` |
| Open a page | `void OpenUrl(string url)` | The docs spell it `OpenURL`; the 5.2.6 member is `OpenUrl` |

## Rules

- Choose input schemes and UI layout (touch controls, button sizes) from `MirraSDK.Device.IsMobile`, not from `Application.platform`. A WebGL build always reports `WebGLPlayer` whether it runs on a phone or a desktop.
- Use `SystemType` only for OS-specific quirks (for example an iOS-only audio hint). It can be `Unknown`, so always keep a default branch.
- Route cursor changes through `MirraSDK.Device.CursorVisible` / `CursorLock`, so the SDK's cursor provider stays the single writer.
- Open external links with `MirraSDK.Device.OpenUrl`. On MirraWeb the call goes through `mirraSDK.js` (`device.openUrl`) instead of Unity's `Application.OpenURL`, so the JS layer handles the portal environment.

```csharp
using MirraGames.SDK;
using MirraGames.SDK.Common;

public static class InputSchemeSelector
{
    public static bool UseTouchControls() => MirraSDK.Device.IsMobile;

    public static bool IsApplePlatform() =>
        MirraSDK.Device.SystemType is SystemType.iOS or SystemType.Mac;
}
```

## Simulating in the Editor

The `Editor` configuration uses `PrototypeDeviceInfo`. Set `IsMobile` and `SystemTypeName` in the Toolkit to test the mobile layout without a build. The `UnityEngine` configuration reads the real Unity values instead.

## Pitfalls

- Expecting `OpenURL` from the docs: it does not compile against 5.2.6.
- Treating `IsMobile == false` as "has a keyboard": tablets with a keyboard and touch laptops exist. Allow both inputs where possible.
- Forgetting to restore the cursor (`CursorVisible = true`, `CursorLock = None`) when leaving a mouse-look mode or opening a menu.
