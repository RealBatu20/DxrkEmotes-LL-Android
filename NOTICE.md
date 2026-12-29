# DxrkEmotes — notices and credits

DxrkEmotes is a Minecraft **Bedrock** (Android, LeviLauncher) port of
[Emotecraft](https://github.com/KosmX/emotes) and is distributed under the
**GNU General Public License v3.0 or later** (see `LICENSE`), the license of Emotecraft.

## Ported / derived work

| Component | Upstream | License | Used for |
|---|---|---|---|
| Emotecraft 3.6.0 (KosmX, dima_dencep, ZigyTheBird) | https://github.com/KosmX/emotes | GPL-3.0 | `.emotecraft` container + sub-packet layout, header/icon packets, UI layout and strings and translations (`assets/lang/*.json`), built-in emote animations (`assets/emotes/*.json`; *Let's Groove* and *Rock Paper Scissors* baked from their PlayerAnimationLibrary files), folder/library icons (`web/img/`) |
| playerAnimator 2.0.4 (KosmX) | https://github.com/KosmX/minecraftPlayerAnimator | MIT | Ported to C++/JS: `Ease`/`Easing`, `KeyframeAnimation`, `AnimationBinary` (legacy v1–v4), `AnimationJson` (v1–v3), `KeyframeAnimationPlayer`, bend/pivot rules |
| bendy-lib 4.0.0 (KosmX) | https://github.com/KosmX/bendy-lib | CC-BY-4.0 | Limb/torso bend behaviour reproduced in `web/model.js` and `src/game/PoseSolver.cpp` |
| PlayerAnimationLibrary core (ZigyTheBird) | https://github.com/ZigyTheBird/PlayerAnimationLibrary | MIT (`third_party/pal/LICENSE`) | Bundled in the dex (`third_party/pal/java`, small Android changes listed in `third_party/pal/README.txt`): reads and samples newer-format emotes |
| PAL runtime dependencies | see `third_party/pal/DEPS.txt` | Apache-2.0 / MIT | gson, fastutil, netty-buffer/common, JOML, slf4j-api, mocha (Molang), smalt (notices in `licenses/`) — only classes reachable from the mod are dexed |
| LeviLauncher (LiteLDev) | https://github.com/LiteLDev/LeviLaunchroid | Apache-2.0 | Keycap images of its built-in buttons (`packaging/button_src/ic_zoom_*.png`), glyph replaced by `tools/make_button.py` |
| concentus 1.0.0 (com.plasmoverse) | https://github.com/lostromb/concentus | BSD-3-Clause (`licenses/concentus-LICENSE.txt`) | Decodes Opus songs; the copy Emotecraft itself ships |
| Name tables | https://github.com/Mojang/bedrock-samples, https://github.com/PrismarineJS/minecraft-data (MIT) | names only | `assets/props.json`, `tools/palette.txt`: which vanilla texture belongs to which item, and block colours; no texture is included |
| nlohmann/json 3.11.3 | https://github.com/nlohmann/json | MIT | JSON parsing (`third_party/nlohmann/json.hpp`) |
| {fmt} 11.2.0 | https://github.com/fmtlib/fmt | MIT (see `third_party/fmt/LICENSE`) | Required by the Preloader SDK logger header |

Java sources of Emotecraft/playerAnimator were recovered with Vineflower 1.12.0 only to read the
algorithms; no Emotecraft or Minecraft classes are shipped. PlayerAnimationLibrary is shipped as
source and compiled into the dex (MIT).

Built-in emote credits are kept inside each emote file (`author` field): KosmX, Kale Ko,
SPEmotes, 3APA3EH, Wah0o.

## Not bundled on purpose

* Emotecraft's built-in emote **icons** (they depict Mojang's default skin) and **music clips**
  (third-party songs). The mod can fetch them
  from the official Emotecraft download to the player's own device when the player agrees.
* The Minecraft font: the UI copies it at runtime from the installed game's own assets.
* Preloader SDK headers (LiteLDev/preloader-android ships no license file); `tools/fetch_sdk.sh`
  downloads the pinned commit at build time.
* `libpreloader.so` is provided by LeviLauncher at runtime and is only linked against.

Minecraft is a trademark of Mojang AB. DxrkEmotes is not affiliated with Mojang, Microsoft,
KosmX/Emotecraft or LiteLDev.
