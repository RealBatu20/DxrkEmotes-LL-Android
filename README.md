# DxrkEmotes

## Introduction

DxrkEmotes brings supported Java Emotecraft animations to Minecraft Bedrock as a client-side, open-source native mod. Version 1.1.8 adds newer animation support, limb bending, room-based emote sharing, emote tags, camera switching, and more without a separate resource pack.

## Requirements

- Minecraft Bedrock 1.26.70–1.26.71.1 (`1.26.7*` manifest range)
- LeviLauncher Android 1.7.8, ARM64 (`arm64-v8a`)
- No resource pack required.

Play the same emote files Java players use (`.emotecraft` and Emotecraft `.json`), from an
emote wheel, an emote list and a config screen modelled on Emotecraft's Java screens.

## Installation

1. Import [`DxrkEmotes_1.1.8.levipack`](https://github.com/RealBatu20/DxrkEmotes-LL-Android/releases/download/v1.1.8/DxrkEmotes_1.1.8.levipack) in LeviLauncher and enable it. No resource pack is needed
   (remove the old *DxrkEmotes-Player* pack if you still have it).
2. Start the game. Open the wheel with **B** (keyboard), the floating emote button (touch), or
   *Mod Menu → DxrkEmotes → Open Emote Wheel*.
3. Add emotes: *All Emotes → Config Emotes → Open Emotes Folder → Import emotes...* (`.emotecraft`,
   `.json`, a `.zip` of emotes, or an Emotecraft `.jar` for its built-in emotes, icons and sounds).

## Features (1.1.8)

| Area | What works |
|---|---|
| Formats | `.emotecraft` (legacy track and the newer PlayerAnimationLibrary 0x99 track), Emotecraft JSON v1–v3, PlayerAnimationLibrary JSON (Molang, bezier easing, custom bones), export to JSON v3 |
| Newer format | The real PlayerAnimationLibrary core runs in the mod's dex and bakes the emote into classic keyframes at import / load time (cached). Bundled: *Let's Groove*, *Rock Paper Scissors* |
| In-world | Your player animates in the world, on the paperdoll and in the inventory: Molang injected into whichever player entity is loaded (vanilla, Actions & Stuff and similar packs); held items follow the hand |
| Bending | Elbows, knees and torso bend like bendy-lib: the skin geometry is split at mid height as the game loads it (`dxrk_<bone>_bend` child bones), including the voxel models 3D Skin Layers builds; visibility rules of render controllers are extended to the new bones |
| Play with friends | Players with the same room code see (and hear) each other's emotes, over local UDP broadcast and an MQTT relay; messages are AES-256-GCM encrypted with a key derived from the room code. Peers are matched to player entities by world position |
| Random + props | Emotes that pick something at random (Rock Paper Scissors) get a new outcome per play; items, blocks and custom models an emote brings along are drawn on the body part they belong to |
| Camera | Emotecraft's *Camera type*: switches from first person to third person (back / front) while emoting and back afterwards |
| UI | Emote wheel, emote list, Config Emotes, Mod Options with every Emotecraft setting; Java (own dex) + HTML, blurred background |
| Songs | `.opus` (loop point, volume normalization), `.nbs`, `.ogg`; beside the emote file or inside a `.emotecraft` |
| Tags | several per emote, found automatically (author's category, name, contents) or chosen by the player; *Movement* emotes are not stopped by walking |
| Languages | Emotecraft's own translations, language files inside emote packs (`lang/*.json`, `*.lang`), and automatic translation of the rest into the language chosen in Mod Options. Automatic translation sends UI texts, emote names and descriptions (and the optional e-mail address) to the [MyMemory](https://mymemory.translated.net) service; it can be turned off, and results are saved on the device |
| Input | Keyboard B (configurable), Levi floating button (launcher Keycap template, 56dp), one Mod Menu button |

### Limits

* Friends need the mod and the same room code; players without it see nothing.
* Up to 15 other players can emote around you at once.
* Emote props: any item or block (its vanilla Bedrock texture), one at a time. An item seen for the first time shows after the next game start. *Custom 3D models in emotes* (experimental, off) adds three at once and custom models as up to 64 coloured boxes; it adds a lot to the player model.
* Armor bends with the limb under it. Models from packs that replace the skin's model bend only if they have standard limbs.
* **Emotecraft's built-in icons and songs** are not part of this repository or its releases (Mojang skin renders, copyrighted music). The mod offers to download the official Emotecraft file from Modrinth to the player's device and imports them from there (Mod Options, or a `.jar` you pick).

### Rooms and privacy

Room-sync data is not sent unless a room code is set. Automatic translation is a separate optional network feature. While you emote, the mod sends the emote, your position
and your facing to the room (that is how friends' games find your character), encrypted with the room
code. A relay can see that a room is active and the players' IP addresses, not the content.

The default relay, `broker.emqx.io`, is a free public MQTT broker meant for testing, with no uptime
promise. For anything serious run your own: `python3 relay/dxrk_relay.py` (Python 3.8+, no
dependencies) and set *Relay server* to `tcp://your-address:1883`; any MQTT 3.1.1 broker works too.

## Showcase

![DxrkEmotes in a cherry grove](https://raw.githubusercontent.com/RealBatu20/DxrkEmotes-LL-Android/v1.0.5/cherry-grove.jpg)

## Build

Requirements: Android NDK r28c, build-tools 35 (`d8`), an `android.jar` (API ≥ 31), JDK 21,
CMake ≥ 3.22, Ninja, clang (host tests), Node 18+ (JS parity test), Python 3, git, and the
LeviLauncher 1.7.8 arm64 `libpreloader.so` (link-time only, not redistributed).

```sh
export ANDROID_NDK=/path/to/android-ndk-r28c
export ANDROID_BUILD_TOOLS=/path/to/build-tools/35.0.0
export ANDROID_JAR=/path/to/android.jar
export PRELOADER_LIB=/path/to/libpreloader.so
export PALDEPS=/path/to/pal-deps          # jars listed in third_party/pal/DEPS.txt
export ANDROID_API28_JAR=/path/to/android-28/android.jar   # optional: API audit of the dex
tools/build.sh release     # tests + arm64 build + dex + dist/ (three release files)
```

`tools/build.sh host` runs only the host tests (decoder tests, C++ and JS players vs the Java
reference dumps in `tests/java_parity/`).

## Layout

```
src/core      Ease, Animation model, Codec (.emotecraft / JSON), AnimationPlayer
src/library   emote folder scanning, UI JSON model, import/export
src/config    persistent config (wheel pages, keybinds, options)
src/game      20 TPS emote runtime, game binary identification
src/ui        JNI bridge: dex loading, native<->Java<->HTML calls, document import
src/mod       lifecycle (PL_REGISTER_MOD), Mod Menu module, floating button, keys
src/platform  logging, SDK ABI static_asserts
java/         DxrkUi (overlay dialog, blur, HUD, sound), JsApi, ImportFragment
web/          index.html, style.css, app.js (screens), player.js, model.js (WebGL), keys.js
assets/       built-in emotes (JSON), en_us.json, textures
tests/        host C++ tests, Java parity harness + expected dumps, JS parity test
docs/         ABI notes, in-world hook procedure
```

## License

Maintained by **TheRealBatu (RealBatu20)**. GPL-3.0-or-later (Emotecraft's license). See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for third-party credits. Contributions are accepted under the same license. Developers may modify and redistribute under GPL-3.0-or-later, keeping required notices and providing corresponding source as required. Third-party assets may have separate terms.

[Download the corresponding source ZIP](https://github.com/RealBatu20/DxrkEmotes-LL-Android/releases/download/v1.1.8/DxrkEmotes_1.1.8_src.zip).
