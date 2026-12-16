# DxrkEmotes — notices and credits

DxrkEmotes is a Minecraft **Bedrock** (Android, LeviLauncher) port of
[Emotecraft](https://github.com/KosmX/emotes) and is distributed under the
**GNU General Public License v3.0 or later** (see `LICENSE`), the license of Emotecraft.

## Ported / derived work

| Component | Upstream | License | Used for |
|---|---|---|---|
| Emotecraft 3.6.0 (KosmX, dima_dencep, ZigyTheBird) | https://github.com/KosmX/emotes | GPL-3.0 | `.emotecraft` container + sub-packet layout, header/icon packets, UI layout and strings (`assets/lang/en_us.json`), built-in emote animations (`assets/emotes/*.json`), folder/library icons (`web/img/`) |
| playerAnimator 2.0.4 (KosmX) | https://github.com/KosmX/minecraftPlayerAnimator | MIT | Ported to C++/JS: `Ease`/`Easing`, `KeyframeAnimation`, `AnimationBinary` (legacy v1–v4), `AnimationJson` (v1–v3), `KeyframeAnimationPlayer`, bend/pivot rules |
| bendy-lib 4.0.0 (KosmX) | https://github.com/KosmX/bendy-lib | CC-BY-4.0 | Limb/torso bend behaviour reproduced in `web/model.js` |
| nlohmann/json 3.11.3 | https://github.com/nlohmann/json | MIT | JSON parsing (`third_party/nlohmann/json.hpp`) |
| {fmt} 11.2.0 | https://github.com/fmtlib/fmt | MIT (see `third_party/fmt/LICENSE`) | Required by the Preloader SDK logger header |

Java sources were recovered from the supplied jars with Vineflower 1.12.0 only to read the
algorithms; no Java code or Minecraft classes are shipped.

Built-in emote credits are kept inside each emote file (`author` field): KosmX, Kale Ko,
SPEmotes, 3APA3EH, Wah0o.

## Not bundled on purpose

* Emotecraft's built-in emote **icons** (they depict Mojang's default skin) and **music clips**
  (third-party songs). Icons and `.opus` sounds placed next to user emotes are still used.
* The Minecraft font: the UI copies it at runtime from the installed game's own assets.
* Preloader SDK headers (LiteLDev/preloader-android ships no license file); `tools/fetch_sdk.sh`
  downloads the pinned commit at build time.
* `libpreloader.so` is provided by LeviLauncher at runtime and is only linked against.

Minecraft is a trademark of Mojang AB. DxrkEmotes is not affiliated with Mojang, Microsoft,
KosmX/Emotecraft or LiteLDev.
