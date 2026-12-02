# Super Robot Wars L — English Patch v1.5.2

## Highlights

- **Abilities & Skills Help Right-Edge Distortion Fixed:** Guarded `picture_string_check` in `pilot_picture_extension.s` (`obj[0x24] >= 16`) so 30-tile Help descriptions at `x = 8` are no longer promoted to full-height tab-label VRAM uploads, eliminating the right-edge character corruption (`Fi`, `] :`, `_ r`) across `Bronze Bell Power`, `Resupply Unit`, `Laplace Wall`, and other Abilities/Skills Help screens. Also fixed `pilot_embedded_picture_get` so original picture cells (`9 PM Don't Be Late`, `ICZER ROBO / COMBINE/SPLIT`) preserve archive ID `2` in `r0`, and updated `measure_vwf` / `measure_tagged_advance` tile rounding to `ceil(w / 8)` for `mode != 4` callers.
- **Option A Graphics Redrawn in NDS12:**
  - **`9 PM Don't Be Late`** BGM title repacked in the new NDS12 font (`128×16`, matching neighboring BGM titles).
  - **18 Uppercase Pilot Name Plates → Mixed-Case NDS12:** Redrew `WALTFELD` → **`Waltfeld`**, `BIG GOLD` → **`Big Gold`**, `SIR VIOLET` → **`Sir Violet`**, `MOON WILL` → **`Moon WILL`**, `3RD`–`8TH ANGEL` → **`3rd`–`8th Angel`**, `EVA UNIT 01` → **`EVA Unit 01`**, `NERV AGENT` / `STAFF` → **`NERV Agent` / `Staff`**, `KATOU ORG. SOLDIER` → **`Katou Org. Soldier`**, `MP MACHINA` → **`MP Machina`**, `NEOS GOLD` → **`Neos Gold`**, and `DARIUS XVII` → **`Darius XVII`** in crisp NDS12.
  - **`ICZER ROBO / COMBINE/SPLIT` Tab Fixed:** Redrawn in crisp 5 px capitals (`y=0..10`) lifted 4 px off the bottom so it no longer clips into the `SKL` header below.
- **Battle Forecast Full-Height NDS12 Graphics & 48 px Divider Fix:**
  - Added 6 forecast-only `48×16` full-height NDS12 picture plates for **`Lunamaria`**, **`Yamashita`**, **`Caretaker`**, **`Kagemaru`**, **`Mobile Doll`**, and **`Iron Beast`** so they show their full unabbreviated names in Battle Forecast with zero divider clipping while remaining live NDS12 text everywhere else.
  - Tightened `data/forecast_short_names.json` to `48 px` so every Battle Forecast pilot card stays completely clear of the center divider.
- **Restored Broken Multi-Line Skill/Ability Help Splices:** Fixed `Resupply Unit` (`- At turn start, partner EN / is restored by 10 percent.`), `Repair Unit`, `EN Regen`, and `Morale Limit Break` multi-line descriptions, updated `Shield Defense` Help (`Shield Equip.` → **`Shield.`**), and shortened `Laplace Wall` (`- Cuts Beam/special damage by 2000`).
- **Restored v1.5 Approved UI & Skill Names:** Restored `S. Attack`, `S. Defend`, `Infight`, `Gunfight`, `A.Combo`, `SKL difference`, `Anti-Beam Shield`, `Sword`, `Gun`, `Shield`, `Beam Shield`, `Death Match! General of Darkness`, `Godannar`, and `Move`.
- **Dialogue & Straggler Polish:** Fixed Miriallia's SEED faction line (`"from the Terminal!"` → `"from Terminal!"`) plus 55 proper-noun stragglers and recovery battle quotes (`Saviour`, `Iczelio`, `Susanoh`, `Darlian`, `Lou Liruri`, `Shokaengu`, `Jeeg Bazooka`, `Angelloni`, `Pixie Squad`, `G Gunner`, `Dvorak`, `Glain Neidr`, `Grandasher!!`, `Daiku-Maryu`, and Yajima's battle quote).
- **DeSmuME 0.9.13 JIT Vocal BGM Fix (Including Existing v1.5 `.bgmpak` Files):** Eliminated ARM9 self-modifying code in the vocal BGM streamer (`payload.s` / `payload_stereo.s`) and replaced it with build-time static trampolines (`0x02001614`, `0x02001660`). `SRWL_English_v1.5.2.html` and `tools/bgm_pack.py` also strip the 9 legacy runtime hook-writing instructions from existing v1.5 Stereo and Mono `.bgmpak` payloads at apply time, so vocal BGM works cleanly under DeSmuME Dynamic Recompiler (JIT) without re-downloading `.bgmpak` packs.

## Downloads & Checksums

| File | Size | SHA-256 | CRC32 |
|---|---:|---|---|
| `SRWL_English_v1.5.2.html` | `6,230,874` bytes | `aaf851e08f8a80422d2b67738832f50c0dd0c5a6efefe62e5823716cf1322625` | `228D05FA` |
| `SRWL_English_v1.5.2.bps` | `4,527,261` bytes | `1de0a84ba84f4f81d83263cfd3fff3174ac1c7876382f26aa721cce122bab9be` | `2144DF1C` |
| `SRWL_English_v1.5.2.nds` *(patched output)* | `128,461,372` bytes | `8bfa1d4767e46ca0036773001406e6fa0dca4680a6af048b89db2312fa584eae` | `A33BFB60` |

## Optional Vocal BGM Packs (Universal `.bgmpak`)

The universal `.bgmpak` vocal BGM packs from v1.5 work directly with `SRWL_English_v1.5.2.html` — no re-download needed if you already have them:

| Pack | Gofile | 1fichier | MEGA |
|---|---|---|---|
| **Stereo BGM** (`SRWL_StereoBGM.bgmpak`, 131 MB) | [Gofile](https://gofile.io/d/d8DkQTtJ) | [1fichier](https://1fichier.com/?75b2mtft24n9gxevm0ve) | [MEGA](https://mega.nz/file/eaBHhLQA#OPyZcIG3Bji9HfDd60e6qmsbjVbPl52-mE3_Ct9MChc) |
| **Mono BGM** (`SRWL_MonoBGM.bgmpak`, 65 MB) | [Gofile](https://gofile.io/d/rPVRdloF) | [1fichier](https://1fichier.com/?hsucl54q9puhqog2s9k9) | [MEGA](https://mega.nz/file/ee5kxJjK#iSNmuWw-EvII8u_mepwMupipWJqoqgPncCb3VjtD6wI) |
