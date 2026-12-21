# Super Robot Taisen L English v1.6

This update fixes dialogue that could disappear after renaming your team, restores missing letters and numbers in menus, and revises story and battle dialogue across the game.

## Updating from v1.5.2 or earlier

1. Back up your in-game save. Start with a clean Japanese **BRWJ revision 0** ROM.
2. Download **SRWL_English_v1.6.html**, open it locally in a browser and select your ROM. The patcher runs offline. If you use a vocal BGM pack, select your existing **Stereo** or **Mono** `.bgmpak` in the same step.
3. Boot the new ROM normally and load your in-game save. If your emulator uses matching filenames, give a copy of the save the same base name as the new ROM. Avoid loading a save state from an older patch.

Alternatively, apply **SRWL_English_v1.6.bps** to the clean canonical-header dump with a BPS patcher such as Flips. Use the HTML patcher for the zeroed-header variant. **CHECKSUMS.txt** lists both supported source hashes and the expected output. The output hash applies before adding optional music.

## Changes since v1.5.2

### Story and battle dialogue

- Fixed story text that could vanish when a custom team name was wider than LOTUS. VANGUARD was one example. Line wrapping now allows for custom first names, family names, full names, partner names, unit names and team names.
- Corrected how the game text is prepared for quoted dialogue, including the space needed for closing punctuation on the last line. Reflowed affected pages to keep the ends of sentences visible.
- Revised **399 story records and 112 battle pages** compared with the v1.5.2 translation files. These counts include wording, terminology, punctuation and line-break changes.
- Corrected Vladimir’s pronouns, Athrun’s reference to Jachin, the spelling of Chang Wufei and Yui Ikari, and the distinction between Michael Blanc’s formal name and the nickname Michel.
- Reworked repetitive praise, combat reactions, orders, stammers and lines that insert a player-chosen name. Made attack calls such as “Dan...cou...ken!!” consistent across speakers.
- Standardized terms including LOGOS, Drexler S.O.I.L., Machina Human, Synchro Rate, G Gunner, G Zero, ZAKU, GOUF and Nyan Nyan. Kept shorter labels where menu space is limited.
- Corrected the Stage 29 title to **Triangler**, the VF-25G objective to **Michael**, and the pilot reference in **Daikaengu (Ikima)**.

### Skills, abilities and Help

- Rewrote long descriptions that lost their last letters or words in the Help box. Fixed broken sentences across lines, including HP and EN recovery percentages.
- Restored **Potential** and **Concentrate** in the skill menus, including **Concentrate +1**. Adjusted ranked skill spacing so the level remains visible through **L9**.
- Clarified **Ignore Size**, support actions, resupply and its Will cost, ship recovery, barriers, evasion, damage reduction, terrain ratings, critical bonuses, transformation and God Combination restrictions.
- Matched search filters and Help text to their on-screen names, including **A.Combo**, **Status Immune** and **EN Absorb**. Corrected the punctuation after Combo.
- Fixed overlapping Spirit names on level-up screens, including panels with a full set of skills.

### Menus, formation and results

- Centered Kills, SP, HP, EN, level, unit number and combat-stat headings over their columns. Sort frames now follow the visible lettering. Short values stay right-aligned so the digits line up.
- Adjusted the Pilot Stats, Change Pilot, Skill Parts, Unit Stats, Upgrade Units and Assigned Units lists. Fixed spacing for Accuracy, Armor, Ammo, Will, support levels, mobility, Clear Count, long pilot names and the Lv label beside nicknames.
- Fixed stray lettering that could remain when switching between **Swap Unit** and **Confirm**. Shortened formation commands to **Auto Form**, **Balanced** and **Confirm** so they fit their buttons.
- Changed the counter option **No Counter** to **Never** so it stays visible. Its behavior is unchanged.
- Fixed the results screen hiding the sign on large rewards. **Funds Gained** now leaves room for the full amount. Reward calculations are unchanged.
- Shortened two clipped terrain labels to **EVA Power Station** and **Ruined Dannar Facility**.

### Battle forecasts, unit names and graphics

- Fixed long names disappearing or losing their final letter in attack lists and forecasts, including **VF-171EX Nightmare**. Corrected space widths that could push a forecast name beyond its allotted tiles.
- Synchronized the two copies of picture-based pilot names, restoring missing lettering such as the final “l” in **3rd Angel**.
- Vertically centered 22 picture-based names, including **Big Gold** and **Moon WILL**, while retaining their lettering and colors.
- Corrected **Armored Klan** and made the full EVA Unit 00, 01 and 02 names consistent with the compact EVA-00, EVA-01 and EVA-02 labels.

## Compatibility and testing

The offline patcher retains the Custom BGM Maker. Existing universal vocal packs can be reused. The game ROM and music packs are not included.

Testing included DeSmuME battle and dialogue captures through Stage 41, full-width values across six sortable lists, and checks of installed names, text widths and graphics. These were targeted checks. Please report any remaining problems with the stage, unit, emulator or hardware, and a screenshot if possible.
