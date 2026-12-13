# All historical cases and grouped references

## Legacy master and grouped index

# Historical cases (game-specific, not universal)

Position-recovery lesson from former Case 05 is incorporated in Case 03 and the master workflow.


---

# 赤环的少女：奴隶斗技场 — RPG Maker VX
- Format: `Save3.rvdata` (Ruby Marshal); **not** `.rpgsave`.
- Prior case notes indicate switches in range 282–295 were relevant to unlocking content.
- Reported outcome: user confirmed success in prior discussion.
- Caution: this ZIP does **not** implement `.rvdata` editing. The original event/flag mapping must be rechecked before reuse. Do not set an entire switch range blindly.


---

# Deceived by the Host — RPG Maker MV
- Format: `file2.rpgsave`.
- Prior case: switch 80 (`回想室全部开放`) set to true; preserved map 12 and player location.
- Validation: save-format verification reported; no separate recorded in-game confirmation.
- Lesson: look for a dedicated all-unlock switch first.


---

# Shy Girl's Makeover — RPG Maker MV
- Format: `file1.rpgsave`.
- Recollection room: Map051. Switch 80 (`回想部屋_全開放した`) unlocked recollections.
- First transfer into recollection room left player stuck at a central tile. Follow-up adjusted spawn from (14,17) to (14,19).
- Outcome: user confirmed successful fix.
- Lesson: validate accessible spawn coordinates; never change position when already in recollection room unless necessary.


---

# 榨精恶魔酱的五日寸止游戏 — RPG Maker MV (Steam CN 1.10)
- Format: `file5.rpgsave`; user already in recollection room Map036.
- `Map036.json` page conditions require items: 141–150 and 156–173 (28 IDs).
- Previous output: `Full_Recollection_Map036_file5.rpgsave`; supplied by adding required items while preserving location.
- Validation: structural decode/re-encode verified; no independent user in-game confirmation recorded.
- Lesson: unlock mechanisms may use **item possession**, not switches. Check whether replay consumes an item and whether nested events have other conditions.


---

# 弥赛亚骑士团 (Knights of Messiah) — RPG Maker VX Ace

## Observed outcome
- User supplied `Save01.rvdata2` (initial save), `Save03.rvdata2` (already inside recollection room), and a `Data.zip` extracted locally from a ~987 MB `Game.rgss3a` archive.
- A patched `Save03.rvdata2` was produced and delivered; the user subsequently said “做的很好！” (positive feedback). This is user-reported success, **not** independently confirmed exhaustive playback of every scene.
- Do not distribute CG images, music, or the game's proprietary asset archive.

## Actual game-data mapping
- Engine/save format: VX Ace `.rvdata2` using Ruby Marshal **4.8**; unlike RPG Maker VX `.rvdata` or MV `.rpgsave`.
- Recollection map: `Map333.rvdata2` (`シーン回想部屋`).
- A number of recollection event pages depend on variables named `CG-*`; page conditions use `variable_valid` / `variable_id` / `variable_value`. Verify conditions and event-command branches rather than inferring from names alone.
- System metadata yielded **152** `CG-*`-named variable IDs in analysis; patching run identified **151** variables that needed their value set to at least 1. Treat these counts as case-specific and confirm again if game version/data differ.
- Used `Save03.rvdata2` as the input, preserving original location **Map333 (25,28)**, as user was already in the recollection room.

## VX Ace binary patch method (review before reuse)
1. Obtain an unmodified backup and the game's own `System.rvdata2`, `MapInfos.rvdata2`, `CommonEvents.rvdata2`, and the recollection map. When the `Data` directory is missing, it may be packaged in `Game.rgss3a`; extract only relevant data locally, with permission and without distributing proprietary assets.
2. Read Ruby Marshal files with an appropriate Ruby interpreter. Beware of classes required by VX Ace saves (e.g. `Table`, `Color`, `Tone`, `Game_Interpreter`): missing classes/custom marshal methods can break re-encoding. Use `vx_reader.rb` and `vx_patch.rb` from this case only as reviewed references, *not* a generic verified editor.
3. Read the actual system variable-name array; derive IDs explicitly identified as `CG-*`, cross-check their use in the recollection map and common event conditions. Do **not** set every game variable/switch.
4. `Save03.rvdata2` consists of two concatenated Marshal objects (save header and save contents). Preserve both, decode and encode them separately, and modify only the reviewed `:variables` object (`@data`). Set identified unlock variables to `max(current,1)` if the actual game predicates justify that threshold.
5. Round-trip reload the output, verify each target variable, compare all non-target fields and original map/position, and keep the original untouched. Ruby Marshal decode/re-encode validation **is not game-runtime verification**.
6. Ask user to test the copy in game. Note if only room visibility (not every scene's playback) was confirmed.

## Pitfalls and portability
- `.rgss3a` can contain game data when an unpacked `Data/` folder does not exist; the archive in this case was ~987 MB, but only a small extracted `Data.zip` was needed.
- Loading VX Ace engine objects in plain Ruby can require surrogate classes with faithful `_load`/`_dump` and `marshal_load`/`marshal_dump`. Validate round-trip without changing non-target fields.
- Some games use independent event flags, self-switches, inventory, scripts, or plugin conditions; the `CG-*` convention is not universal.
- This case does **not** justify assuming all VX Ace games require 152 CG variables or that 1 always unlocks a scene.


---

# 龙姬饿坏了 (Dragon Princess is Hungry) — WOLF RPG Editor

## Observed outcome
- User provided `SaveData03.sav` (saved just outside recollection room), encrypted `BasicData.wolf`, `MapData.wolf`, and `SystemFile.wolf`, then locally extracted ZIPs for these archives, plus `WolfSave-main.zip` (Sinflower/WolfSave source).
- A patched `SaveData03.sav` was produced. User replied “做得很好！” after receipt. This is **positive user feedback**, not independent proof that all 160 scene entries play without issue.
- Original game binaries and copyrighted images/audio were not distributed or edited.

## Game-specific discovery
- Engine: WOLF RPG Editor. `.sav` is a binary/encrypted save, **not** RPG Maker `.rpgsave`/`.rvdata2`.
- The archives used DXArchive v8 (`.wolf`). Game metadata and event resources came from extracted `BasicData.zip`, `MapData.zip`, `SystemFile.zip`; `MapData` contained `kaisou.mps` (recollection room), `BasicData` contained `CommonEvent.dat`.
- Relevant common events included `■回想部屋に行く` (go to recollection room) and `└■回想解放` (unlock recollections).
- WolfSave-derived reader identified saved game name `Dragon Princess is Hungry`, format version **0x80** (within reader's supported range).
- Parsed saved `16VariableDatabase` → `■地図用画像_#1`: **80 records**, each with `1シーン目フラグ` and `2シーン目フラグ` (160 candidate scene flags). The original had 8 entries already equal to 1; **152** were changed to **1** in the experimental copy. These numbers/field names are *exclusive to the analyzed game/version*.

## Validated file workflow (game-specific; verify before reuse)
1. Preserve the original `.sav` and proprietary archives. Extract needed `.wolf` metadata/event files locally, without uploading CG asset archives.
2. Adapt/review WolfSave C++ source for the execution environment. The native project contains Windows-dependent code; when porting its cipher/reader/writer, preserve version-specific cryptography, field semantics, and serialization.
3. Successfully decrypt and **fully parse** the save into structured JSON using the *correct game databases*. Earlier validation differences were due to missing database context. Test a no-op parse-and-rewrite before changing flags; output byte length alone is not a validity guarantee.
4. Find actual named candidate scene fields (this case: `16VariableDatabase` → `■地図用画像_#1`, 80 × 2 flags). Modify **only** the reviewed scene fields; do not set all variables at random even if user accepts changing progress.
5. Re-encode using the same game-aware reader/writer, recalculate file checksum, and reparse the new save. Verify exactly 160 scene flags equal 1 and compare every unrelated decoded field against the input. Original and output may differ in encrypted bytes/checksum despite equal decoded non-target content.
6. Return a separate experimental `.sav`, tell the user to back up/rename it for the correct slot, and have the user test actual recollection access. Distinguish serialization validation from in-game playback.

## Pitfalls and portability
- `SystemFile.wolf` predominantly contained GUI/system resources; the key event/database logic came from `BasicData` and `MapData` in this particular case.
- The WolfSave conversion can produce malformed or misleading results if database paths are missing. A read+write that produces a file is insufficient; confirm semantic roundtrip.
- The 80 × 2 scene flags are **not universal** across WOLF RPG games. Other games may use global `System.sav`, common event flags, scene scripts, or different database layout.
- Source/porting references used during the case were experimental, not a broadly supported one-click WOLF save editor.


---

# Case 08 — Magical Swordmaiden (Unity/Mono gallery runtime patch)

## Objective and inputs
User wanted every CG accessible directly from the title screen. The user ultimately authorized modification of game binaries, with no requirement to preserve story or gameplay position. Inputs supplied were the original `Assembly-CSharp.dll`, a save-directory ZIP including `GalleryData`, `SaveData`, `ConfigData`, and a `Managed.zip` folder. `GalleryData` was opaque rather than a simple serialized JSON switch array.

## Findings
- The game was Unity/Mono, **not RPG Maker**.
- Saved gallery data was stored in opaque `GalleryData` (3,184 bytes); general game `SaveData` was 38,160 bytes and `ConfigData` was 816 bytes. Encryption/signature were not reliably reversed, so **no direct gallery save patch was delivered**.
- In the supplied `Assembly-CSharp.dll`, gallery predicates were `GalleryManager.IsUnlockCGView` and `GalleryManager.IsUnlockReplay`.
- These were patched at the CIL method-body level to return `true` immediately (`ldc.i4.1` followed by `ret`, with method header size adjusted). This bypasses *runtime access checks* rather than actually writing unlock flags to `GalleryData`.

## Verified scope of delivered patch
- Original and delivered DLL were each **2,097,152 bytes**.
- Exactly **8 bytes** differed at offsets `0x5D508`, `0x5D50C`, `0x5D514`, `0x5D515`, `0x5D5DC`, `0x5D5E0`, `0x5D5E8`, and `0x5D5E9`.
- The delivered artifact contained `Assembly-CSharp.dll` plus installation/rollback instructions.
- Historical artifact: `Magical_Swordmaiden_All_CG_Experimental_Patch.zip`.

## Actual outcome
After replacing the managed DLL and trying the title-screen gallery, **the user reported “成功了！”**. Classify as **user-reported successful runtime unlock**. We did not independently launch the game, verify every gallery entry, or establish persistence without the patch.

## Lessons and cautions
1. Detect engine before choosing tools. Unity assemblies and encrypted gallery save data are unlike MV/MZ save files.
2. Do not randomly flip or bulk overwrite encrypted storage; look for an appropriate runtime eligibility check if binary changes are acceptable.
3. Patch actual method definitions only after metadata/CIL inspection. Adjust method header and body consistently; avoid altering unrelated methods.
4. **Never reuse literal offsets or bytes on a different version.** Compare input file identity, recalculate metadata/method addresses, and verify diffs.
5. Back up the DLL. Steam file validation/game updates can undo the change. User test is the only confirmation of in-game functionality.
6. Do not claim saved/gallery flags were permanently modified; this approach bypassed checks while running patched code.


---

# Case 09 — Hero's Party R (SRPG Studio title-screen recollection patch)

## Objective and user-provided inputs
The user wanted all title-screen recollections available and confirmed that neither `save01.sav` nor `save02.sav` had any recollections unlocked. They supplied `environment.evs`, `game.exe`, `runtime.rts`, and finally `data.dts` from the installed game. The user preferred an immediately usable patch and did not request changing character position.

## Engine identification and investigation
- This title uses **SRPG Studio**, not RPG Maker MV/MZ, VX Ace, WOLF, or Unity. Do not process `.sav`/`.evs` with RPG Maker codecs.
- Ordinary saves (`save01.sav`, `save02.sav`) were not the best candidate for persistent title-menu recollection state. The environment file `environment.evs` was investigated as a likely location for viewing/completion records but its exact serialization was not reversed.
- `runtime.rts` was found to be primarily a resource container, not the easiest point for modifying recollection access checks.
- The game's `data.dts` packaged project data and scripts. The project portion was encoded/encrypted, but JavaScript script contents were available for inspection in the supplied game version.
- **Do not conflate the existence of an `environment.evs` record with a documented, decoded scene-flag layout.** The delivered solution bypassed gallery *eligibility tests at runtime*; it did not write scene flags to `environment.evs`.

## Exact patch found in the submitted `data.dts`
Two title-menu recollection eligibility checks were located within the bundled scripts:

1. `screen\\screen-recollection.js`, UTF-16LE byte offset `339268998`:
   - Original: `return object.getExecutedMark() === EventExecutedType.EXECUTED;`
   - Replacement: `return true;` padded with spaces to preserve the old string's character and byte length.
2. `screen\\screen-support.js`, UTF-16LE byte offset `339500474`:
   - Original: `return root.getStoryPreference().isTestPlayPublic() || event.getExecutedMark() === EventExecutedType.EXECUTED;`
   - Replacement: `return true;` padded with spaces to preserve length.

In both cases the patch targets the **eligibility predicate** controlling display/playback access, rather than indiscriminately modifying all project data or claiming the scenes have been permanently watched.

The original submitted `data.dts` was **356,813,286 bytes**, with SHA-256:
`8aa446ae193a50c366e07e48275fe9cc4278d0e2024d6522d6cd72a6fd345492`.

**Important: These offsets and hash describe only this exact historical file.** Do not reuse offsets on a different game or game version. Reparse the supplied script content and verify method context for any new patch.

## Patch delivery and safety checks
A small ZIP (`Heros_Party_R_All_Recollections_Experimental_Patch.zip`, approximately 3 KB) was delivered with:
- `unlock_all_recollections.ps1`: checks exact file length, original SHA-256, and both expected UTF-16LE byte sequences **before changing anything**; creates `data.dts.original.bak`; overwrites just the two equal-length expressions and reads them back to verify.
- `Install_Unlock.bat`: launches the patch from the installation folder next to `game.exe` and `data.dts`.
- `Restore_Original.bat`: restores the original `data.dts` from the backup.
- `README_中文.txt`: Chinese installation, validation and rollback instructions.

The patch does **not** distribute game images or a re-packed commercial `data.dts`; the user applies the targeted changes to their own installed game. As implemented, the batch/PowerShell installer is Windows-specific.

## Outcome and evidence level
- **Static checks reported:** data container/script extraction, two predicate locations, JavaScript syntax, patch package checks. The installer also performs hash, original-byte, and post-write-byte verification on the user's machine.
- **User response after delivery:** “做的很棒！把这次经验也写道skill里”. This is positive feedback, **but is not an explicit report that the patched game was launched and all recollections played successfully**. Classify as *user positive feedback; in-game all-unlocked outcome not independently verified*.
- The patch does not permanently mark all scenes in `environment.evs`; removing/restoring the patch may restore normal locked states.

## Reusable workflow
1. Identify SRPG Studio from `game.exe`, `data.dts`, `runtime.rts`, `.sav`, `environment.evs`.
2. Determine whether the title menu relies on global viewing marks (`getExecutedMark` / `EventExecutedType.EXECUTED`) instead of save-slot progress.
3. Inventory actual scripts and identify *all* relevant gallery types (ordinary and support recollections in this case). Some versions may add custom script checks or scene playback constraints.
4. Prefer a named full-unlock mechanism or well-understood record patch where available. If the user authorizes game-file modification, patch the **minimal gating predicates** in their version's script data.
5. Validate exact original bytes, encoding, file size and hash; back up, patch equal-length text, and re-read patched bytes. Supply rollback instructions.
6. State that opening gallery items may still depend on scripts/assets not covered by those two predicates. Only user gameplay testing can establish runtime success.


---

# Case 10 — Country Girl Keiko (懵懂少女惠子), Game1–Game3 — RPG Maker VX Ace

## Input and format
- User supplied three distinct chapter archives (`Game.rgss3a`, `Game(1).rgss3a`, `Game(2).rgss3a`) and a chapter-specific `Save1.rvdata2` for each.
- These are VX Ace Ruby Marshal 4.8 saves. Each save holds a Marshal header followed by Marshal save contents; **do not use MV `.rpgsave` codec**.
- The archives and save slots are chapter-specific. Never reuse map IDs or flags across Game1, Game2, and Game3 without inspecting that chapter's metadata.

## Game1 — actual recollection map; user-confirmed access
- Map152 is named `回想部屋`. A reviewed entrance target was Map152 **(28,42)**.
- In the analyzed version, switches **42, 43, 44** control additional scene entrances; many other room event pages had no direct page-level switch condition. Lack of page conditions is not proof that all scenes play.
- Original save: Map045 (12,10). An experimental save was created by setting switches 42–44 and a pending game transfer to Map152 (28,42), preserving cached original map data and remaining save state.
- User specifically reported **“版本A成功了”** (Game1 version A worked). This confirms successful user-side operation of the version A solution; exhaustive verification of every CG was not reported.

## Game2 — no confirmed independent recollection room
- Game2 contained **98 maps**; no independent `回想部屋` / gallery room was identified from the examined data. This does **not** prove absence of all access methods.
- Original save: Map072 (9,7). A classroom branching event on Map010 referenced separate end routes.
- Two experimental pending-transfer saves were made: **Map064 (4,6)** for ending route 1 and **Map068 (4,6)** for ending route 2, following the chapter's observed routing; no indiscriminate CG-flag patch.
- The user said **“还可以”** before proceeding to Game3. Treat as modest positive feedback, not confirmation that both endings or all CG were tested.

## Game3 — hidden recollection/event room; positive user feedback
- An initial search using only explicit room/gallery names missed the recollection location.
- Following transfer commands and surrounding narrative found Map192 Event 12: warning that entering the recollection room prevents returning to the previous map, then a transfer to **Map286 (20,8)**.
- Map286 is named **`イベント部屋`** (event room), not `回想部屋`. It contained around 97 events; many event pages had no direct page prerequisites.
- Original save: Map192 (21,4). The delivered experimental save set only pending transfer state (`@transferring`, `@new_map_id`, `@new_x`, `@new_y`, `@new_direction`) to Map286 (20,8), rather than altering plot switches.
- The user replied **“做的好”**. This is positive user feedback; do not claim each CG was independently verified, or that an explicit all-CG completion flag was set.

## Technical method and validation
1. Extract necessary `System.rvdata2`, `MapInfos.rvdata2`, `CommonEvents.rvdata2`, maps and scripts from each chapter's `Game.rgss3a`, without redistributing game assets.
2. Search map names **and** all transfer commands / dialogue mentions of recollections, events, memories and irreversible entry; inspect both source and target map event pages, branch commands, coordinates and walkability.
3. Read the original save as two consecutive Marshal objects using compatible Ruby class stubs and faithful custom `_load`/`_dump` or `marshal_load`/`marshal_dump` handling.
4. For pending transfer, change only `player` fields `@transferring`, `@new_map_id`, `@new_x`, `@new_y`, `@new_direction`; preserve saved map cache so the engine is expected to load the target map on transfer. **This behavior must be tested in game**, not assumed valid for every VX Ace title.
5. Output to a new path. Re-read both Marshal objects, ensure no trailing bytes, verify target fields, and compare all other data against the original. Preserve original files.
6. Distinguish **round-trip structural validation**, **user-reported successful access**, and **all-scenes playback verification**.

## Generalizable lesson
**Do not use map names alone to find recollection rooms.** Follow transfer destinations and event dialogue, especially labels such as `イベント部屋`; different chapters of a single game may use fundamentally different recollection or ending mechanisms. Never transplant chapter-specific map IDs, switch IDs, transfer coordinates, or patch bytes to unrelated versions.

---

# Newly consolidated session cases (2026-12-12)

The legacy case descriptions above are retained without changing their evidence levels. **Additional cases are in separate grouped files** to prevent this master file and `SKILL.md` from becoming too large; read the matching file before reusing any case-specific observation:

| New reference | Games / experience | Evidence level |
|---|---|---|
| `cases/15_unity_mono_gallery_methods.md` | CYANBRAIN, 风流刀客, FEMBOY MASSAGE, Colony City 27 Lambda, Love Confessions stamina | Positive user feedback for CYANBRAIN and 风流刀客 V2; failed database-only AP patch; others untested |
| `cases/16_unity_save_gallery_formats.md` | Naughty Vampires ES3, Futa Zone global IDs, FUTA FIGHT & FUCK, ELFxNINJA | Static tests; FUTA FIGHT & FUCK V1 user-reported one remaining item |
| `cases/17_naninovel_utage_galleries.md` | Sex of Thrones Video/Card, Single By Choice V1–V4 | User reported V3 near-complete; V4 exact 3 IDs statically validated but untested |
| `cases/18_unreal_electron_and_mv.md` | LoserIsekaieSJT Unreal GVAS, smyn Electron+MV, Memeris MV, Minako VX Ace, Hitsuji | Static experiments; smyn and Hitsuji carry explicit unconfirmed caveats |
| `cases/19_il2cpp_encrypted_save.md` | Fallen Elf Freya authenticated save → gold 2922 to 2922000 | **User explicitly confirmed successful in-game result** |
| `cases/20_other_formats_and_open_issues.md` | Blazing Aries WOLF, user replacement failure diagnosis, known open issues | User found initial working save; installation had failed |

**Key rule:** All IDs, map coordinates, IL offsets, field names, asset bundle paths, cryptographic methods, hashes and counts are case/version observations, not portable constants. Never embed private game encryption key material in Sources.


---
## Original reference: references/cases/11_blazing_aries_wolf.md

# Case 11 — 闪红的艾丽丝 / Blazing Aries — WOLF RPG Editor

## Outcome and correction
- User ultimately reported **the first modified SaveData03 file worked**. Earlier apparent failure was caused by **not successfully replacing the active save file**, not by a missing SystemData flag.
- Do not classify this as independently verified playback of every scene. It is **user-reported successful unlocking after correct installation**.
- Later V3 experiments targeting a putative `HCG全開放フラグ` and `SystemData` are **not required by this observed successful result**, and their necessity/effectiveness was not established. Do not promote a guessed system-array index to a portable rule.

## Inputs and observed mapping
- WOLF RPG Editor; `SaveData03.sav`, locally extracted `BasicData.zip`/`MapData.zip`, `SaveData03.json` converted with WolfSave.
- Game metadata contains `SENKO_NO_ARIES(Chinese)`. No `SystemFile.wolf` was needed for the confirmed successful route.
- Game-specific `CDataBase` group 53 (`回想状態`), field `閲覧可能` contained **100 record positions**. Retain index 0 as a placeholder; set records 1–99 to `1` when the game's actual database mapping supports that operation.
- The original recorded 4 already-unlocked entries; the **first successful patch changed 95 values from 0 to 1**.
- File-level comparison of original `SaveData03.json` with the initial patched `Blazing_Aries_All_Recollections_SaveData03.json` found **exactly 95 leaf-value differences**, all under `SavePart6_#1 / SavePart6_1_#53 / SavePart6_1_1_#... / var_#0 / value / 0`. This is specific to the parsed save format and game version, not a general WOLF path.
- `SystemData.sav` and `SystemData.json` were investigated later, but the user's revised feedback indicates **the original single-save patch was sufficient**.

## Recommended procedure
1. Back up the original slot and identify the **actual active save directory** and correct slot filename; verify the game is fully closed while replacing.
2. Extract only relevant game metadata/events from `.wolf` archives; use WolfSave or a compatible game-aware reader to convert `.sav` to structured JSON.
3. Match actual named database fields, not integer offsets guessed from another title. Make a copy and change only the known gallery records.
4. Diff the resulting JSON against the input; verify the expected 95 changes (for this specific original), no other values changed, and that JSON remains well-formed.
5. Convert the modified JSON back to `.sav` with a compatible writer. Verify the output is really `.sav`, not accidentally `.sav.json` or a file in a different directory. Re-decode if supported.
6. **Installation verification is mandatory before debugging flags:** fully exit game; back up original save; move the modified `.sav` to the correct `save/` directory; rename to the exact slot (`SaveData03.sav` here); confirm Windows extensions are visible, target path, last-modified time and file size; then launch/load that slot. If it appears unchanged, ask user to confirm active file replacement before revising the patch.
7. Record separately (a) structural verification, (b) save actually installed/read, (c) user-observed gallery unlock and (d) exhaustive scene playback. Never conflate these.

## General lesson
**An unchanged in-game gallery does not prove the unlock conditions were wrong.** First establish that the modified file was written back, renamed, placed in the correct active save folder, and actually loaded. Avoid needless global-flag or system-save changes before this test. Preserve unrelated progression whenever possible.


---
## Original reference: references/cases/12_yusetsu_unity_mono.md

# Case 12 — Yusetsu (Unity/Mono, title CG and recollection bypass)

## Request and source files
- User wanted all CG/recollections unlocked and provided `Admin.sav`, the game's `Assembly-CSharp.dll`, and `SystemFileData.sav`.
- The screenshot showed `AppData/LocalLow/DSGame/Yusetsu/Admin/Admin.sav` as a game save location. Do **not** treat this path as a universal Unity save path.
- The reported save examination identified .NET BinaryFormatter-style classes/fields, including `DSFramework.SaveObject`, `StoryDatas`, `StoryIDs`, `Integers`, and `Strings`. Other title-wide records were found in `SystemFileData.sav`, including `RecallLocks` and names `Fuka1`, `Fuka2`, `Fuka3` in the original record. These are observations, **not** a complete validated ID list for all CGs.

## Unlock logic and approach
- The user's `Assembly-CSharp.dll` contained three observed eligibility methods:
  - `PhotoConfig.get_IsUnLock` — gallery/photo unlock state.
  - `EventConfig.get_IsUnLock` — event unlock state.
  - `SystemFileData.HasRecall` — recollection unlock state.
- The persistent storage format/complete CG ID enumeration was not established. Therefore **no edited `Admin.sav` or `SystemFileData.sav`** was issued.
- Instead, after user permitted runtime modification in the preceding workflow, a copy of the submitted Mono assembly was patched so each of these three Boolean functions immediately returns `true` (`ldc.i4.1; ret`), with trailing `nop` padding. This is a **runtime eligibility bypass**, not permanent writing of viewed/unlock markers.

## Auditable patch detail — historical submitted DLL ONLY
- Original DLL size: **1,577,472 bytes**; patched DLL size identical.
- Original SHA-256: `83147ef0f7a16c370f458c5a306fe978a8c97fe45e8fc13f3fc2f6`
- Patched SHA-256: `601bcafb6a3e6502e32e8882ae8fd95ed21296873418d76d726e547314ae2038`
- `PhotoConfig.get_IsUnLock` at **0xA47**: `1e027b690000042a` → `1e172a0000000000` (tiny CIL body: 7 bytes).
- `EventConfig.get_IsUnLock` at **0xA58**: `1e027b6c0000042a` → `1e172a0000000000` (tiny CIL body: 7 bytes).
- `SystemFileData.HasRecall` at **0x86E0F**: `5e027bec1900042d02162a027bec190004036f6f0a000a2a` → `5e172a000000000000000000000000000000000000000000` (tiny CIL body: 23 bytes).
- The patch creation script verified original byte sequences and tiny-method header/code length, preserved exact DLL size, checked the diff was limited to the three bodies, and checked the zipped DLL matched its patched bytes.
- Historical output: `Yusetsu_All_CG_Experimental_Patch.zip` with patched `Assembly-CSharp.dll`, Chinese readme, `patch_report.json`.
- **Do not copy the literal offsets/bytes to any other DLL/version.** First parse target CLR metadata and method boundaries, verify original bytes/hash, and generate a patch for that exact version.

## Installation, rollback, and outcome
- Game must be closed. Back up original `Yusetsu_Data/Managed/Assembly-CSharp.dll` and replace it with the version-specific patched DLL, then test gallery/recollections. Revert by restoring backup or game-file verification.
- No original copyrighted CG/game assets were redistributed; original saves were not modified.
- Static checks were completed. After delivery, user responded **“做得很好！把这次经历更新至source”**. This is *positive user feedback*, **not explicit independent confirmation that every CG was accessed or every recollection played**. Record runtime testing as user-positive feedback with exhaustive playback unverified.

## Transferable lessons
1. Unity games may distribute unlocking across a local save and a global system save; discover both before patching.
2. Avoid overwriting BinaryFormatter or opaque binary blobs with arbitrary values. If serialization is not fully understood, runtime predicate patching is an option **only with user authorization**.
3. Some games have **multiple separate gates** (photo, event, recollection); patching one does not establish that the others are open.
4. Keep CIL method sizes and metadata valid, audit exact differences, and provide rollback. Runtime bypass does not imply permanent gallery flags were saved.
5. Report static verification and user response separately from exhaustive in-game success.


---
## Original reference: references/cases/13_azure_orphanage_srpg_studio.md

# Case 13 — 群青孤儿战记 / Azure Orphanage — SRPG Studio

## User goal and outcome
- User wanted all CG available through the title-screen CG appreciation/gallery interface; supplied `save01.sav`, `environment.evs`, and a ZIP of the game's own `data.dts`.
- The assistant delivered `Azure_Orphanage_All_CG_Experimental_Patch.zip` and the user responded **“做的非常好！把这次成功也记录进skill”**. Classify as **user-reported successful unlock**, not independently observed runtime testing or proof that every CG was played.
- The patch changes **gallery access checks at runtime**; it does **not** persist permanent watched/unlocked marks into `save01.sav` or `environment.evs`.

## Investigation and exact game-specific mapping
- Engine: **SRPG Studio**. The title-screen gallery is not necessarily controlled by chapter save progress.
- The user-supplied `data.dts` contained script text encoded in **UTF-16LE**. The analyzed original was **556,270,014 bytes** with SHA-256:
  `1c7610ce5eaa3c3f3dcc8cd06c8480fedc8b35eeb38a153a73cb3a6cb3005bb4`.
- Found **three distinct** access predicates (byte offsets within this exact analyzed file):
  1. **CG image gallery** (gallery/page access) at byte offset **2,323,060**:
     `return root.getStoryPreference().isGalleryPublic() || object.isPageEnabled(index);`
  2. **Story recollections** at byte offset **2,611,316**:
     `return object.getExecutedMark() === EventExecutedType.EXECUTED;`
  3. **Support recollections** at byte offset **2,842,900**:
     `return root.getStoryPreference().isTestPlayPublic() || event.getExecutedMark() === EventExecutedType.EXECUTED;`
- The three exact expression spans were replaced by `return true;` followed by spaces up to each **original character length**, preserving UTF-16LE byte lengths and all following offsets.
- Expected patched file SHA-256 from local test: `57d24406f388689ca17596213055e8446c69bcdf2bdb1d5b741bc804f1b85125`.
- **Offsets and both hashes are case- and version-specific. Never reuse without re-extracting/rechecking the target's scripts.**

## Delivered approach and validation
1. User-authorized patch of user's installed `data.dts` via `Install_Unlock.bat` and `unlock_cg.ps1`, rather than distributing the copyrighted game container.
2. Installer checks **exact original file size, SHA-256, and all three original UTF-16LE source expressions** before any write. It declines mismatched versions.
3. A verified backup `data.dts.original.bak` is created; an existing backup is accepted only if its hash equals the expected original hash.
4. Patch writes only the three equal-length expression spans; checks the complete patched file SHA-256. The script attempts rollback from the verified backup on failed validation. `Restore_Original.bat` / `restore_original.ps1` provide manual restoration.
5. Local test simulated the three replacements on a copy and verified the expected full-file hash and unchanged file size; **no independent in-game launch was performed**.
6. User feedback after installing/testing was strongly positive and explicitly requested that “this success” be recorded, supporting classification as **user-reported success**; there was no exhaustive scene-by-scene verification report.

## Generalizable lessons
- **CG image gallery, story recollections, and support recollections can have separate eligibility predicates.** Searching only `getExecutedMark()` may leave the actual picture gallery locked; look for page checks such as `isPageEnabled(index)` and any customized gallery code.
- When the title menu provides gallery access, a save-slot `.sav` may be irrelevant. Examine `data.dts` script conditions and any global environment records before assuming a save flag patch is needed.
- Favor exact, narrow, backup-and-restore patches when runtime bypass is authorized. Verify exact input hash/bytes and output hash; never generalize literal offsets or predicate text.
- Validate installation: game closed; files alongside `game.exe` and `data.dts`; installer explicitly reports `SUCCESS`; Steam verification/update may restore originals. If still locked, verify the patched container is the one loaded before broadening modifications.
- Report static validation, successful installation, user-observed unlock, and exhaustive playback separately. Do not claim an unlocked gallery permanently sets CG-viewed records.


---
## Original reference: references/cases/14_lunar_mirror_unity_mono.md

# Case 14 — 月之镜：欲望之馆 / Lunar Mirror: The Pavilion of Desire — Unity/Mono

## User goal and outcome
- User wanted **all CG and recollections**, regardless of story progress. The previous third-party full-CG save links were unavailable. User provided `Save1.sav`, screenshots of `AppData/LocalLow/DSGame/Lunar MirrorThe Pavilion of Desire/SaveData`, and the game's own `Assembly-CSharp.dll`.
- The delivered `Lunar_Mirror_All_CG_Experimental_Patch.zip` contained a game-version-specific patched DLL, Chinese usage notes and a machine-readable patch report.
- The user replied **“做的好!”** and requested that this result be combined with the previous Source update. Record as **positive user feedback / apparent successful unlock**, **not** independently observed exhaustive scene playback. No report enumerated every CG.

## Game-specific findings
- Engine: **Unity/Mono** (`MonoBleedingEdge`, `GameName_Data/Managed/Assembly-CSharp.dll`). The ordinary `Save1.sav` was readable as JSON but contained progress, tasks and story state, not a confirmed complete gallery unlock mapping. No separate gallery file was visible in the supplied save directory.
- In this exact DLL, `RoleHandBook.InitData` initializes two distinct locks:
  - `RoleCGObject.IsUnLock` — per-CG/per-story gallery entry initially locked.
  - `RoleHandBook.IsUnlockRole` — per-role gallery access initially locked.
- UI access conditions were inspected: role buttons consult `RoleHandBook.IsUnlockRole`, individual CG/story buttons consult `RoleCGObject.IsUnLock`. This motivated changing **initialization values** (not a universal `get_IsUnLock()` getter replacement).

## Exact experimental patch — for the submitted DLL only
- Original `Assembly-CSharp.dll` size: **963,584 bytes**. SHA-256: `7248d0af74c9f5744692dda903e3907b8c128648370a655e7f8bd914e1af3d96`.
- Patched SHA-256: `600c59ea8aa97e9eff2ec359f0d43c96b93a870265f6334acf39059275d5ef59`. File size unchanged; exactly **two** byte differences within `RoleHandBook.InitData`, each changing CIL `ldc.i4.0` (`16`) to `ldc.i4.1` (`17`):
  1. `RoleCGObject.IsUnLock`, file offset `0x151B6`, IL offset `0x000E`.
  2. `RoleHandBook.IsUnlockRole`, file offset `0x152E5`, IL offset `0x013D`.
- Original byte patterns, method ownership, exact patch positions, byte-level diff, patched ZIP payload and hashes were verified. **No independent game-runtime test was performed.** Initialization-based bypass can be overridden later by other game logic; retest after updates.
- This method modifies runtime gallery eligibility only while patched DLL is installed; it does not promise permanent viewed/unlock records or rewrite story progress.

## Installation and rollback
1. Fully exit the game. Back up `Lunar MirrorThe Pavilion of Desire_Data/Managed/Assembly-CSharp.dll`.
2. Extract the **patched DLL** into the actual `Managed` directory, replacing the original. Confirm filename, full path and file size; do not copy just the ZIP.
3. Restart game and check the CG/gallery interface, including playback rather than just thumbnails. If still locked, confirm the patched DLL was actually loaded before changing logic.
4. Restore the original backed-up DLL or verify game files in Steam to undo. Updates and file verification may replace the patch.

## Transferable lessons
- In Unity/Mono games with separate role navigation and per-entry gates, patching only CG-item visibility may leave the role entry locked. Inspect **both levels** of the UI dependency chain.
- When flags initialize to false and save data only opens seen entries, a narrow **CIL Boolean initialization patch** may be simpler than forging an opaque or insufficiently mapped save.
- Distinguish the precise IL instruction change (`ldc.i4.0` → `ldc.i4.1`) from method-body bypass; each requires different structural checks. **Never copy these literal offsets or hashes to another title/version.**
- No CG artwork, image assets or game packages were redistributed; the patch was made using the user-supplied DLL.


---
## Original reference: references/cases/15_unity_mono_gallery_methods.md

# 15 — Unity/Mono: multiple gallery gates and non-gallery runtime effects

## CYANBRAIN — title “记忆” (user-positive feedback after V2)
- Ordinary `data0.sav` held story/map progress, whereas `GameCollection.clc` contained global flags in distinct categories `EXECUTE`, `CG`, `DEAD_CARD`, `DEAD_CARD_EX` (also possible item record). The first experiment added `EXECUTE 12–26` and `CG 2–3`; **user said only some items unlocked** and sent screenshots of remaining character cards, CG and story entries.
- In original `Assembly-CSharp.dll`, identified `GLCgBtn.SetLock`, `GLDeadCardBtn.SetLock`, `GLDeadCardExBtn.SetLock`, `GLExecuteDisplayBtn.Init/SetLock`, `GLItemBtn.SetLock`; V2 changed just these relevant lock/button eligibility paths. Verified 14 byte differences in 6 methods, input SHA-256 and file size in `CYANBRAIN_All_Gallery_V2_Experimental_Patch.zip` report. The user's subsequent “做的好” is positive feedback, not a counted 100% playback audit.
- **Lesson**: broadening *collection ID lists* is not equivalent to covering each category's UI gates. Inspect visible locks, clickability and actual playback; runtime bypass does not permanently mark items viewed.

## 风流刀客 / FengLiuDaoKe — “结局CG” is NOT “风流史” (user-positive feedback on V2)
- Initial patch targeted `ZhuanJiUI.SetJieJu` / `endResult` and opened endings but **did not solve actual request**: the distinct `HistoryUI` / `OpenHistory` / `HistoryPoint` interface “风流史” with only two entries available.
- Specific missing gate in `HistoryUI.InitChu`: it checked `alreadyAccessBoss` and could skip entries and read absent per-boss records. V2 bypassed missing-entry skip and guarded the absent-record path; preserved initial ending-CG edits. Static patch report `FengLiuDaoKe_History_FengLiuShi_V2_Experimental_Patch.zip` records 14 modified bytes relative to source; user said “做的好”.
- **Lesson**: ask *which screen* is requested, not just which game. Patch the *matching* UI, avoid null/missing record reads when bypassing visibility checks, and preserve earlier validated patches on subsequent versions.

## FEMBOY called it “MASSAGE” — custom Naninovel-style CG service (experimental)
- `GlobalSave.nson` contained `CGGalleryService` records, but `UnlockedCG` initially empty; item names were not in the save. `GameplayModules.CGGallery.CGGalleryService.IsUnlocked` was version-specifically patched to return true, keeping method size and other bytes fixed (43 changed bytes within one method); details in corresponding ZIP. **No recorded in-game test**. Do not assume 18+ independently counted images.

## Colony City 27 Lambda — separate title/free/ending checks (experimental)
- Unity/Mono `Assembly-CSharp.dll`; patched `SceneFlowTitle.Awake`, `SceneFlowFreeMode.RefreshStoryBtnList` and `RefreshStoryState`, covering `hasClearGameBefore`, `hasClearEndings`, `hasWatchDefeatH` and `hasReadScenarioRecord`. No save rewrite; no verified in-game outcome. Ensure category buttons and locked-label checks are both covered.

## 冒险途中全员告白 / Love Confessions on the Adventure — zero AP cost
- User requested **consumption 1→0**, not freezing stamina at 9/9. SQLite `dynamicDatabase.db` had `apCostList.*` with 24 actions (21 nonzero). A first patch zeroed these entries but **user explicitly reported that collection and chat still deducted 1 AP**: this is a *confirmed failed approach for those actions*.
- Tracing Mono methods showed real consumer `TryUse_AP` and extra exploration checks `DialogWanderI`, `DialogWanderM`. V2 patched checks to follow existing unlimited-AP branches: 12 changed bytes over three method sites, no changes to current AP or max; **no later user test of V2 recorded**.
- **Lesson**: catalog/config values may be copied, overridden, or never read at the action site. Negative user feedback outranks a database integrity check. Only report V2 as statically verified, not proven zero stamina.

## Cross-case
- Exact byte offsets and method tokens from prior DLLs are not portable. Always reparse PE/CLI metadata and verify original hash, CIL header, instruction lengths, control-flow targets and stack behavior. Preserve other previous patches, backup, close game, and test access **and playback** separately.


---
## Original reference: references/cases/16_unity_save_gallery_formats.md

# 16 — Unity gallery flags in global saves, JSON and Easy Save 3

## Naughty Vampires and the Moaning Forest — Easy Save 3 JSON (static only)
- `SaveFile.es3` was directly parseable JSON despite the extension. `cgData` contained 32 independent CG booleans, plus `CGFullOpen` global boolean. Initially 9 individual CG flags true, 23 false, and global `CGFullOpen=false`.
- Patched those **23 locked entries** and the global flag, 24 actual false→true changes; 33 booleans true afterward (32 + global). Other JSON data unchanged; DLL untouched. ZIP `Naughty_Vampires_All_CG_Unlock.zip` includes verification. **No user result about this particular patch was reported.**
- Lesson: check both catalog entries and named all-open control; not every `.es3` is encrypted, and a total boolean count can include the master switch.

## Futa Zone Lewd Control — global save gallery list (static only)
- Unity game with `AppData/LocalLow/DefaultCompany/Futa Zone_ Lewd Control/Global.save`. Exact JSON path `gallery.unlockedIds`; user had 5 of 9 apparent items. Existing IDs across `sarah_argo`, `delora_vale`, `luxie_sweeton` with suffixes 1–3. Added four inferred candidate IDs (`sarah_argo_3`, `delora_vale_3`, `luxie_sweeton_2`, `luxie_sweeton_3`) based on DLL three-items-per-role and observed save scheme.
- These four names are **inferred not directly enumerated from the live CG catalog**, and no subsequent user test recorded. Do not present as verified exact catalog IDs for other versions.

## FUTA FIGHT & FUCK — JSON `OpenedImages` pairs, extra special gallery slot (PARTIAL user result)
- `save.dat` was JSON with Newtonsoft type metadata, `OpenedImages` entries `(EnemyID, SlotType)`. First patch: 23→31 entries, filling 8 absent pairs across EnemyID 4–5 with SlotType 0–5. After test user said **the sixth group still had 2 entries with only 1 unlocked**: first patch did *not* fully complete gallery.
- Existing `IsIntroDone=true`, `IsOutroDone=false`. V2 retained 31 entries and experimentally set `IsOutroDone=true`. **No feedback on V2's actual effect**. This boolean is an unverified hypothesis as a gate, not demonstrated relationship to sixth item.
- Lesson: infer carefully; grouped CG categories may include independent intro/outro or special entries unrelated to regular enemy slots. User feedback controls classification.

## ELFxNINJA / Flee My Elven Ninja — one named full-unlock switch (static only)
- Global save `Saves/Global.json`, **not** Naninovel's `NaninovelData/Saves`. Set only `IsUnLockAll=false → true`, preserving `UnLockCG_List`, `GlobalHistoryScripts` and all other fields. `ELFxNINJA_All_Gallery_Test.zip` includes report; no definite user runtime confirmation.

## Yusetsu and Lunar Mirror
- Existing individual Cases 12 and 14 document user-positive, version-specific Mono predicate/initializer patches. Do not copy any offsets or claim saved flags changed; sometimes both role navigation and CG entry initialization require unlocking.


---
## Original reference: references/cases/17_naninovel_utage_galleries.md

# 17 — Naninovel and Utage: independent global gallery categories

## Sex of Thrones — Naninovel `.nson` GlobalSave (static only)
- User supplied `GameSave002.nson` (ordinary save), `GlobalSave.nson` (gallery) and `Assembly-CSharp.dll`. Original global file was **raw DEFLATE compressed JSON**, not automatically AES despite `.nson` suffix. Found actual `GlobalVariableMap` strings `"False"` / `"True"` for separate Video/scene and Card classes.
- Changed **139** already-existing Video/scene flags and **19** already-existing Card flags from string `"False"` to `"True"` (158 target records), preserving other global variables. Verified decompress/recompress/reparse and semantic diff. `Sex_of_Thrones_All_Video_Card_Unlock.zip` has report. Counts are **flag counts, not necessarily unique videos/cards**. No game-side test after delivery recorded.
- Lesson: never assume standard filenames or data layout alone; differentiate global vs slot-specific state and quoted string booleans from JSON bool types. Ensure both Video and Card are included.

## Single By Choice — Utage system, BOTH CG and scene galleries (partially confirmed V3, V4 untested)
- File path `.../Utage/SaveProfessionalSingle/system` (no extension), plus normal `save1`. Framework Global `AdvGallerySaveData` has **two distinct lists**: first scenario/scene IDs, second CG image references; also `Live2DGallery` and additional menu/ending flags.
- Initial `system` had scenario list `P105`, `P303`, CG second list `Bk`. V1 added 49 candidate root scenario IDs and **user confirmed only 6 scene-gallery entries became available, CG gallery unchanged**. V2 flipped 11 `Live2DGallery` entries to 1; user said it looked like V1 (no new CG).
- V3 broadened **scene-list to 51**, CG second-list from `Bk` to 52 entries using 51 candidate labels (these were still not a proven item-level CG catalog), set 47 `CharacterMenuTbl` and 10 `DateMenuTbl` entries to 1, 11 Live2D states to 1, `P701–P711` and `sf.END=true`. **User then reported only 3 scene-gallery entries locked**, implying material success of combined V3 state including CG gallery; do not claim which V3 field alone caused it.
- Screenshot confirmed ten scene-gallery slots over two pages. Actual game `StreamingAssets/ProfessionalSingle/Windows/professionalsingle.scenarios.asset` contained `DateMenuTbl` with actual order:
  1 `P105`, 2 `P106`, 3 `P107`, 4 `P108_2H`, 5 `P205`, 6 `P206`, 7 `P207`, 8 `P208_2H`, 9 `P303`, 10 `P304_4H`.
- V4 retained all of V3 and added exactly **three full scene IDs** to `AdvGallerySaveData` first list: `P108_2H`, `P208_2H`, `P304_4H`. In scene script syntax they appear as `*P108_2H` etc, but the literal `*` **must not be saved** as part of ID. JSON/serialization diff validated; **no subsequent user verification of V4** in this conversation.
- Lesson: gallery catalog **full IDs with `_2H`/`_4H` suffixes** are not equivalent to root `P108`, `P208`, `P304`. Read the actual catalog before guessing. V3 is a bundled experimental intervention with uncertain causal contribution, V4 is targeted and statically validated. Separate CG, Live2D, scenario and menu flags.

## Other Naninovel / similar custom use
- `FEMBOY called it “MASSAGE”` has separate custom `CGGalleryService` and empty global `UnlockedCG`; see Case 15. Do not treat every Naninovel project as identically persisted.


---
## Original reference: references/cases/18_unreal_electron_and_mv.md

# 18 — Unreal binary saves, Electron-wrapped MV, and MV room transfers

## LoserIsekaieSJT — Unreal Engine GVAS (static only)
- UE5.4 `.sav` files `新存档1.sav` and `自动存档1.sav`, Unreal `GVAS` binary format. Searched exact `IsLock` for 21 CGs (1 open, 20 locked) **and** `Gallery_IsLock` for 7 character entries (5 open, 2 locked). Version-specific byte patch cleared the 22 locked booleans in both saves; size 744,242 bytes each, exactly 22 byte differences per relevant file. Other bytes unchanged. No game test recorded.
- Lesson: both role-navigation and per-image locks must be removed. Confirm each byte is the intended serialized property, and do not assume offsets across saves/game versions. Keep `Saved/SaveGames` slot names.

## smyn — Electron Chromium shell over RPG Maker MV (unconfirmed hypothesis)
- `resources/app` contained `js`, `data` and `resources/save`, and underlying saves were MV `common.rpgsave`, `file2.rpgsave`, `config.rpgsave`; Electron does **not** imply standard Electron user-data-only saves.
- `common` switches 11–19 set, switches 20 and 31 unset, while config `t1–t10` true. A test patch set switch 20 and 31 in `common` and `file2`. **No script/event evidence proved either switch controls final two CGs, and there is no test feedback.** Treat this as a guess, not verified unlocking. Always request `resources/app/js` and `/data` if it fails, and inspect actual event conditions.

## 梅梅莉丝的RPG ～抽卡、圣女与危险迷宫～ — RPG Maker MV (static only)
- Actual source map data confirmed Map027 `回想房间` and Map089 `坏结局回想`. Set game-specific switches `13`, `148` (room availability) and `164` normal, `165` bad, `166` true-ending gates. For user who **requested teleport**, original Map037 (40,23), set pending transfer to Map027 **(11,9)**, verified no occupied event tile; kept map cache and other save contents. `Memeris_All_CG_Recollection_Room_Package.zip` had semantic diff and roundtrip. No user in-game test recorded.
- Lesson: different ending routes may need separate switches; pending transfer avoids directly altering cached map ID. Never transplant Map027 coordinates into another version/game. This does *not* verify every replay event's scripts.

## Minako — VX Ace global state NOT ordinary slot (static only)
- Title `回想モード` controlled by root-level `system_data.rvdata2`, not `Save01.rvdata2`. `Game_System_Data.@data[event_id]` held public-event view flags. Script and CommonEvents showed **28 eligible events 11–38**; a fresh Marshal-compatible system file set these flags. Game-root file placement matters. No user runtime result recorded. If replacing an existing system file, preserve additional records; don't blindly recreate unless acceptable.

## Hitsuji — Pixel Game Maker MV extra menu (experimental with known caveat)
- Title `おまけ` availability found switch 2258 (`ゲームクリア`); V1 save patch also variable 2310 to 100 for `play_0.json`/`play_1.json`. However title initialization **resets switch 2258**, so saved state may not persist to title menu. No runtime verification recorded. Do not claim successful full recollection or teleport to scene 67.


---
## Original reference: references/cases/19_il2cpp_encrypted_save.md

# 19 — Fallen Elf Freya: authenticated encrypted Unity IL2CPP save (USER-CONFIRMED SUCCESS)

## User goal and outcome
- Original request: lower shop purchase prices by factor 100 without changing sale prices. `Fallen Elf Freya` used **Unity IL2CPP**, not Mono: `GameAssembly.dll` and `global-metadata.dat` (metadata v31). No safely identified common shop price function was proven; no price patch was made.
- AssetRipper successfully opened `StreamingAssets/windows.ab` (large ~1.2 GB bundle); shown asset classes mostly `TextAsset`/`MonoBehaviour` named for Spine graphics, CG, `.skel`, `.atlas`, `SkeletonData`, not identifiable shop price tables. **Do not infer missing resource configs are present or recommend exporting GB of art.**
- User changed objective: multiply current 2,922 gold by 1,000 to **2,922,000**, preserve everything else. Saved file `%USERPROFILE%/AppData/LocalLow/Playmeow/Fallen Elf Freya/748afdd0-e970-4e00-9d31-6600b9e6f176-sys.dat` (~221,312 bytes) was encrypted. Original search for common int/float 2922 representations failed.
- After user supplied a game-specific registry value for a wrapped master key, source-derived decryption and re-encryption succeeded; user explicitly stated **“成功了！”** after applying delivered patch. This is **user-confirmed success** for the money edit, not evidence that shop price files or every game subsystem were modified.

## Technical facts supported by the original patch report
- Unity PlayerPrefs under `HKEY_CURRENT_USER\Software\Playmeow\Fallen Elf Freya` included a versioned `_LOCAL_MASTER_KEY_V2_`-named REG_BINARY entry (exact Windows suffix is game/version dependent). Its content was Base64-like bytes storing protected/key-derivation material. The user pasted its contents in the conversation. **NEVER put the key, Base64 data, key bytes, or reproducible user secret into any Source file.**
- Relevant IL2CPP identifiers during analysis: `AesHmacEncryptor`, `KeyDerivationUtil`, `LoadOrCreateWrappedMasterKeyFromPlayerPrefs`, `TryReadAllTextEncryptedToJson`. These are breadcrumbs to *confirm* in another version, not universal method signatures.
- File authentication with **HMAC-SHA256** was successfully verified using a derived key. Actual encryption **AES-128-CBC** with PKCS#7 padding. The authenticated encrypted data was decrypted to parseable JSON; generate a **fresh random IV** for new encryption and a valid new MAC. Never change ciphertext bytes in place.
- This specific save's target field was in latest save: `save[3].app.db.base[0].db_field_1723793810159`: integer **2922 → 2922000**. This generated field name is only an observation for this version/snapshot; don't copy it blindly into another save. Fields in other save slots did not match.
- Final verification report: original and modified files **both 221,312 bytes**; original HMAC PASS, output HMAC PASS; output AES decrypt / PKCS#7 / JSON parse PASS; target sole semantic JSON difference PASS. Due to fresh IV, ciphertext has widespread byte differences even when one data field changed. Original `SHA256 c6f5a358e2ff0d1c1036bb704edccc0b2c0e67cf309ee639e9b8f5375086a7ec`; output `17404792cd8c619b40942280e76be345ef7ed7625a680710e788e9696a955b73` (historical verification only, never general signatures).
- `Fallen_Elf_Freya_Gold_2922000_Save_Patch.zip` contained only the modified encrypted save, installation notes and report, **not** the secret registry value or CG resources.

## Reusable security-conscious workflow
1. When plaintext search fails, identify encrypted file layout and **confirm** HMAC and AES modes from *that* game's code/metadata; high entropy and block alignment alone do not establish AES.
2. Check whether game-owned local key material exists in PlayerPrefs or another game-specific key store; **avoid collecting whole registry exports or asking the user to expose key bytes publicly**. A local script run on the user's machine is preferable when user secrets are needed; otherwise process only with consent and handle secrets ephemerally.
3. Prove cryptographic authentication **before** decrypting; parse JSON and map the displayed value to the correct game/save slot with plausible context. The same numeric value could occur multiple times—don't select by matching alone.
4. Modify precisely one identified semantic field, reserialize with game's expected schema, encrypt with fresh IV and correct padding, regenerate HMAC.
5. Verify new HMAC, decrypt/read-back, compare all JSON fields except target, preserve original and give explicit game-close, install and rollback instructions.
6. Only user test confirms runtime. Here, user explicitly confirmed success. Never publish/copy the registry key into case documentation, code or examples.

## Boundary: other tasks
- This result is evidence for editing *the authenticated save*; it does not provide a proven IL2CPP shop-price patch or a general game-key extraction algorithm. Any future request to lower shop prices still requires exact purchase logic/resource proof.


---
## Original reference: references/cases/20_other_formats_and_open_issues.md

# 20 — Additional cases, installation lessons and open hypotheses

## 闪红的艾丽丝 / Blazing Aries — WOLF RPG Editor
- The user's game did **not** have a `SystemFile.wolf` file; `BasicData.wolf` and `MapData.wolf` were available, plus locally extracted databases. With WolfSave, converted SaveData03 `.sav` to JSON and inspected actual `BasicData` CDataBase project type **52** (`回想状態`) / field `閲覧可能`.
- Case-specific mapped JSON region `SavePart6_#1 → SavePart6_1_#53` covered 100 entries: kept index 0 sentinel, set indexes 1–99 to 1 (4 already true, **95 changed**). JSON semantic validation completed; `Blazing_Aries_All_Recollections_JSON_Package.zip` required user-side WolfSave JSON→SAV conversion.
- **Critical user outcome**: after a second attempted patch, user discovered *the first SaveData03 was already working*; actual issue was **not successfully replacing the save file on the user's PC**. This is user-confirmed usefulness of the first solution, **not** proof all 99 entries were individually played. Always verify target slot/name/path, whether game was closed, and that generated `.sav` was truly installed before adding more flags.
- See existing `11_blazing_aries_wolf.md` for additional grounded observations. WOLF `.sav` is not MV `.rpgsave`; type/field numbering is per-game.

## Global case learnings from this session
- “It didn't unlock” sometimes means **wrong file installed or overwritten by cloud sync**, not a wrong gate. Check extension visibility, actual input/output names, timestamp, save slot number, and correct game install vs LocalLow paths.
- The user often wants title-screen Gallery without story progress changes; always check *global* or root-level files before editing ordinary story saves.
- Positive user phrases (“做的好”, “做的非常好”) support positive feedback, but only explicit reports of working unlock/play are user-confirmed runtime success. “Success” for one screen does not mean success on all screens.
- Avoid overreaching: CYANBRAIN first ID list was **partial**; FengLiuDaoKe initial ending patch missed `风流史`; Single By Choice V1/V2 missed CG, V3 left three scene slots, and V4 lacked a follow-up report; FUTA FIGHT & FUCK V1 left one last special gallery item; Love Confessions config zero-AP **failed** real user test; smyn guessed flags 20/31 remain unconfirmed.
- User-requested coordinate transfer is allowed only after examining map, walkability and transfer logic; do not move a player already in their desired room.
- Don't package or redistribute commercial proprietary source archives, CG images or personal encryption keys. Prefer small patches and exact instructions.


## Editorial discrepancy notes
- Case 11 uses saved group 53; grouped reference 20 also names project database type 52. These may be different numbering layers; not independently reconciled.
- Historical hashes and outcome wording are retained as supplied, not independently revalidated.
