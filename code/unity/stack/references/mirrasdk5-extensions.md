# MirraSDK5 — Extensions (Appodeal, XSolla, Playgama Bridge)

> See also: [../mirrasdk5.md](../mirrasdk5.md), [mirrasdk5-setup.md](mirrasdk5-setup.md), [mirrasdk5-payments.md](mirrasdk5-payments.md), [mirrasdk5-ads.md](mirrasdk5-ads.md)

Extensions are separate UPM packages from the `MirraSDK` GitHub organization. Each one adds providers (and sometimes a configuration profile) that connect a third-party SDK to the MirraSDK module interfaces. Game code keeps calling `MirraSDK.Ads` / `MirraSDK.Payments`. Only the provider selected in the Toolkit changes.

---

## Read This First

- **The extension pages in the SDK5 docs are written for MirraSDK4.** They say "extension for MirraSDK 4" and tell you to press "Regenerate Scripts and Assemblies" and "Regenerate Resources". Those Toolkit actions do not exist in 5.2.6, where source generators run on every compile. Before installing, confirm that the extension's repository or release supports SDK5.
- **`git@github.com:MirraSDK/…` URLs need SSH access** to the MirraSDK GitHub organization (an SSH key registered with an account that has access). Without it, Package Manager fails to resolve the package.
- After installing, open the Toolkit, select the new provider or profile for the relevant module in the configuration you build with, and check that the `Build` configuration points at it.

## Appodeal (mobile ads)

| Step | Action |
|------|--------|
| 1 | Install External Dependency Manager first, unless another package already bundles it (see `mirrasdk5-setup.md`) |
| 2 | Add the official Appodeal UPM package by Git URL: `https://github.com/appodeal/appodeal-unity-plugin-upm.git#v3.5.2` |
| 3 | Add the MirraSDK extension by Git URL: `git@github.com:MirraSDK/Appodeal.git` |
| 4 | In the Toolkit, open the mobile store configuration (for example Google Play), expand **Ads**, choose the **Appodeal** provider |
| 5 | Fill in the **AppKey**. Ads do not work without it |

## XSolla (payments)

| Step | Action |
|------|--------|
| 1 | Add the official XSolla store SDK by Git URL: `https://github.com/xsolla/store-unity-sdk.git?path=Assets/Xsolla` |
| 2 | Add the MirraSDK extension by Git URL: `git@github.com:MirraSDK/XSolla.git` |
| 3 | Create the XSolla settings asset (the XSolla config) |
| 4 | **CrazyGames:** fill in **Project ID**, **Login ID** and **OAuthClient ID** from the XSolla Publisher Account (the project draft) |
| 5 | **CrazyGames:** in the Toolkit choose the **CrazyGamesXSolla** provider for **Payments** |
| 6 | Declare products either with your own `IProducts` implementation or with the callback approach, where every product is delivered through delegates passed to the restore call |

The supply-counter and restore rules from `mirrasdk5-payments.md` still apply. Grant products only in success and restore callbacks.

## Playgama Bridge (web portals)

| Step | Action |
|------|--------|
| 1 | Add the extension by Git URL: `git@github.com:MirraSDK/PlaygamaBridge.git`. It adds a new Web profile and its providers |
| 2 | (SDK4 docs: regenerate scripts and resources. Not applicable to 5.2.6; just let Unity recompile) |
| 3 | Download and install Playgama's own WebGL template from their Unity setup guide (`https://wiki.playgama.com/playgama/sdk/engines/unity/setup`), then select it in **Player Settings > Resolution and Presentation > WebGL Template** |
| 4 | If the game sells products, fill in the Playgama Bridge configuration file as their guide describes |
| 5 | In the Toolkit **Web** section select the **Playgama Bridge** profile and build |

With Playgama Bridge you use **Playgama's** WebGL template, not the MirraGames template (`mirrasdk5-webgl-template.md`). `MirraSDK.Platform.Current` can report `PlaygamaBridge` / `Playgama`.

## Pitfalls

- Installing EDM twice (duplicate DLL errors).
- Installing the extension without the vendor's official package (compile errors in the extension).
- Leaving the old provider selected in the `Build` configuration after installing an extension.
- Following SDK4 "regenerate" steps on 5.2.6 and looking for buttons that do not exist.
