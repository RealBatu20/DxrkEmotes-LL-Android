# DxrkEmotes

## Introduction

DxrkEmotes is an open-source native LeviLauncher mod that brings supported Java Emotecraft emotes to the local player in Minecraft Bedrock on Android. Version 1.0.5 plays emotes without a separate player resource pack. Other players do not see your emotes.

## Features

- Play supported `.emotecraft` and `.json` files on your own player in the world. Basic built-in emotes are included.
- Organize your emotes in searchable folders and preview animations before playing them.
- Customize an eight-slot wheel with as many pages as you need. Bind individual emotes to keys.
- Import individual files, ZIP collections, or compatible Emotecraft JARs. The JAR importer can extract bundled emotes and supported icons and sounds from a copy you supply.
- Open the wheel with the **B** key, the 56 dp Levi-style floating button, or Levi Mod Menu.
- Configure playback, movement cancellation, keybinds, and filtering in **Mod Options**.

## What's new in 1.0.5

- Removes the old **DxrkEmotes-Player** pack dependency and the missing geometry and animation errors associated with it.
- Corrects double rotation on torso-heavy emotes and keeps held items attached while playing.
- Preserves the visible player and outer skin layers while emoting, including with Actions & Stuff and 3D Skin Layers. Also supports View Model AS and AllBoneSpectralTools; other player-model packs may behave differently.
- Adds **Stop emote when walking / jumping**, including touch movement, and simplifies the Levi Mod Menu to one **Open Emote Wheel** command.

## System requirements

| Component | Requirement |
| --- | --- |
| Minecraft Bedrock | **1.26.70.3** |
| Launcher | **LeviLauncher Android 1.7.8** |
| Device architecture | **ARM64** (`arm64-v8a`) |
| Resource pack | None |

## Installation

1. Disable and remove the old **DxrkEmotes-Player** resource pack if you used it.
2. Import **DxrkEmotes_1.0.5.levipack** from the [v1.0.5 release](https://github.com/RealBatu20/DxrkEmotes-LL-Android/releases/tag/v1.0.5), or install via LeviMC Resources.
3. Enable DxrkEmotes in LeviLauncher and start Minecraft. Switch to third person yourself to see the full animation.

## How to use

| Action | Steps |
| --- | --- |
| Open the wheel | Press **B**, tap the floating emote button, or choose **Levi Mod Menu → DxrkEmotes → Open Emote Wheel**. |
| Play an emote | Tap a slot or choose an emote in **All Emotes**. On a keyboard, press **1–8** while the wheel is open, or use your assigned key. |
| Fill the wheel | Open **All Emotes → Config Emotes**, pick an emote, then tap a slot. Long-press a slot to clear it. |
| Import emotes | Go to **All Emotes → Config Emotes → Open Emotes Folder → Import emotes…** and select a supported file. |
| Stop playback | With movement cancellation enabled, walk or jump. You can also set a stop key in **Key Binds…**. |
| More actions | Long-press an emote or tap its menu to play without sound, add to the wheel, bind a key, or export it. |

You can find community emotes at [Emotecraft Emotes](https://emotes.redlance.org/emotes) (sign-in may be required). Import only assets you have permission to use.

## Not included

- Multiplayer emote visibility or cross-client synchronization.
- The newer emote format used by examples such as *Let's Groove*, *Rock Paper Scissors*, and the sword animation in *Spin the Sword*.
- In-world elbow and knee bending, or automatic third-person camera switching.
- Emotecraft's original bundled icons and songs. Import them from a compatible JAR you provide.

## Troubleshooting

If an emote previews but doesn't play in the world, check **Mod Options → Status**, verify the exact Minecraft version, and confirm the old player pack is disabled. If only one file fails, try a built-in emote to distinguish a file-format problem from an in-world playback problem. Mature emotes are hidden by default.

## Showcase

![DxrkEmotes playing an emote in a cherry grove](https://raw.githubusercontent.com/RealBatu20/DxrkEmotes-LL-Android/v1.0.5/cherry-grove.jpg)

## Open source and license

DxrkEmotes is maintained by **TheRealBatu (RealBatu20)**. The source is available under **GNU GPL v3.0 or later (GPL-3.0-or-later)**. Developers can study, modify, and redistribute the code under the terms of [LICENSE](LICENSE). See [NOTICE.md](NOTICE.md) for dependency and emote credits. Keep notices intact and provide corresponding source when distributing covered binaries as required by the license. Third-party emotes, sounds, and images may have their own terms.

Based on [Emotecraft](https://github.com/KosmX/emotes) by KosmX, dima_dencep, ZigyTheBird, and upstream contributors. DxrkEmotes is an independent project and is not affiliated with Mojang, Microsoft, or LiteLDev.


### Building from source

The [v1.0.5 source ZIP](https://github.com/RealBatu20/DxrkEmotes-LL-Android/releases/download/v1.0.5/DxrkEmotes_1.0.5_src.zip) contains the C++ core, Java bridge, HTML interface, assets, and build scripts. See ABI notes inside the ZIP for the pinned runtime target. For the release build you'll need Android NDK r28c, Build Tools 35 with `d8`, Android API 31 or newer, JDK 17, CMake, Ninja, Node.js, Python 3, Git, and a compatible LeviLauncher `libpreloader.so` for linking. The launcher supplies that library at runtime.

With the paths set, run `bash tools/build.sh release`. Run `bash tools/build.sh host` for host-side checks. The build workflow template inside the ZIP is provided as a reference; it requires a private, maintainer-supplied link-time dependency.
