# MirraSDK5 — MirraGames WebGL Template

> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-setup.md](mirrasdk5-setup.md), [mirrasdk5-extensions.md](mirrasdk5-extensions.md)

The MirraGames template is the HTML page around a WebGL build for the `MirraWeb` configuration: loading screen, background, icon, orientation prompts and aspect-ratio lock.

---

## Installing

| Source | How |
|--------|-----|
| GitHub releases | Download *Source code (zip)* of the latest release from `https://github.com/mirrasdk/MirraGamesTemplate/releases`, unpack it so that the template folder sits at `Assets/WebGLTemplates/MirraGamesTemplate/` (create `Assets/WebGLTemplates/` if missing) |
| Shipped with 5.2.6 | The package contains `Editor/WebGLTemplates/MirraWebTemplate.unitypackage` and `MirraYoutubeTemplate.unitypackage`, imported through the Toolkit ("Import Unity Package") |

Then select the template in **Player Settings > Resolution and Presentation > WebGL Template**.

## Images

| File in the template folder | Recommended | Shown |
|-----------------------------|-------------|-------|
| `gameBackground.png` | 1280×720 PNG | Behind the loader and in the letterbox when the aspect ratio is locked. In portrait only the vertical centre strip is visible, and the sides are cropped |
| `gameIcon.png` | 256×256 or 512×512 PNG | In the frame above the loading progress |

Keep the **same file name and format**. Switching to JPG means editing the image paths in the template CSS as well.

## Template Settings (Player Settings, Resolution and Presentation)

**Values are whitespace-sensitive:** `"true "` reads as false, and `"1.777 "` throws "not a number". Leave a field empty for the default.

| Setting | Values | Recommendation |
|---------|--------|----------------|
| **Run in Background** (Unity player setting) | on/off | **Always on** |
| Show diagnostics | `true` / `false` / empty | Unity 2022+ only. Also enable *Show diagnostics overlay* in Publishing Settings. Debug builds only |
| Portrait Only | `true` / `false` / empty | Asks mobile players to rotate to portrait. **Never together with Landscape Only** |
| Landscape Only | `true` / `false` / empty | The same for landscape |
| Mobile aspect ratio | `16/9`, `1.777`, … or empty | Locks the aspect ratio on mobile; empty = no lock |
| Desktop aspect ratio | `16/9`, `1.777`, … or empty | The same for desktop |
| Worker filename | — | Leave empty. If the field appears, the editor is older than the template expects |
| Match webgl to canvas size | `true` / `false` / empty | Leave empty (Unity default `true`) |
| Auto sync persistent data path | `true` / `false` / empty | Leave empty. Some projects crash with it enabled |
| Device pixel ratio | number or empty | Empty or `1.0`. `0.6–0.9` trades sharpness for FPS on heavy (post-processed) scenes; `2.0` is sharp but very expensive |

In Unity 2021.3 the inspector lists extra fields that are directives from newer Unity versions and have no effect there.

## Pitfalls

- A trailing space in any value silently changes or breaks the setting.
- Portrait Only and Landscape Only both set to `true`.
- Replacing `gameBackground.png` with a differently named or formatted file without editing the CSS (blank background).
- Using the MirraGames template together with Playgama Bridge, which requires Playgama's own template.
- Run in Background off: the template docs require it on. Pausing on focus loss is the SDK's job (`mirrasdk5-pause.md`).
