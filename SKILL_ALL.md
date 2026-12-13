# Consolidated workflow / 使用入口

Upload all three Markdown files together. Current workflow below takes precedence over historical instructions; old paths refer to archived logical filenames. Read CASES_ALL.md for details and TOOLS_ALL.md for original code. Extract fenced code into original filenames before execution. Historical instructions are retained, not current upload instructions.


---
## Current package: SKILL.md

---
name: cg-recollection-unlocker
description: Analyze offline game gallery/recollection gates and make minimal, version-specific, validated save copies or explicitly authorized runtime patches. Original MV tools; other engines require format-specific inspection.
version: 2026-12-12
summary: Game-specific CG/recollection unlocks, minimal save edits, version-specific runtime patches, structurally validated backups, and user-confirmed feedback.
---
# CG / Recollection / Offline Game Save Unlocker

## Priority workflow (READ FIRST)
1. **Identify the exact game, engine, and target UI**. “All CG,” “scene replay,” “ending,” “history,” “cards,” and “video” can be *different* unlock systems. Ask for a screenshot of locked entries when necessary; do not infer successful unlock from thumbnails alone.
2. **Inventory the real data**: original save and global/system saves; game metadata, events or title-gallery scripts; Unity Mono DLL/IL2CPP metadata and game-specific config where relevant. Use supplied exact version, never transplant other games' IDs, offsets, filenames or keys.
3. **Trace every gate** (catalog inclusion → category/character entry → thumbnail state → click eligibility → actual playback). For RPG Maker events inspect all pages, page precedence, item/variable/switch/self-switch conditions, branches, common events, consumed items and script/plugin checks. For resource-based catalogs, obtain the actual full item ID, including any suffix.
4. **Prefer the smallest adequate intervention**: dedicated whole-gallery flag; otherwise only explicit list entries and individual flags; finally user-authorized exact-version code-gate patch if storage cannot safely be edited. Do not blindly set every switch, zero all prices, or forge unknown IDs. Preserve story, saves and map position; only transfer when specifically requested, with actual map and walkable spawn evidence.
5. **Create a copy and reproducible report**; preserve install filename/slot on user's PC. Verify decode→edit→encode→decode and semantic diff for serializers, or exact original hash, modified method/bytes, file length and rollback for binary patch. Compression/encryption changes whole-file bytes even if one semantic field changed.
6. **Track evidence levels**: static validated ≠ launched in game ≠ user reports visible unlock ≠ all entries individually played. When a user reports partial unlock, isolate the missing category instead of claiming success or repeating broad guessing. Confirm they truly replaced the file (path, basename, extension, slot, Steam Cloud).
7. **Protect secrets and proprietary data**: never add master keys, registration secrets, CG assets, full games or raw copyrighted resource bundles to Sources. Do not ask user to publicly paste credentials. Registry encryption values are sensitive; reference method, not bytes. Only edit binaries supplied/owned with explicit user approval and a rollback.

## Engines / storage shortcuts
- **RPG Maker MV** `.rpgsave` often LZString/Base64 JsonEx; bundled `scripts/{mv_codec,analyze_events,unlock_save,validate_save}.py` support *MV only*. Some electron-packaged apps use MV saves, not Electron-only storage. For transfers prefer reviewed pending-transfer fields rather than changing cached map/coordinates.
- **VX** `.rvdata`; **VX Ace** `.rvdata2` Ruby Marshal 4.8, often consecutive header+contents; extract game data from `.rgss3a` where necessary. **MZ** `.rmmzsave` has a different codec; no bundled writer.
- **WOLF** `.sav` binary and `.wolf` archives require exact database mapping. WolfSave JSON can expose `SavePart` entries; confirm database type/field index and valid JSON→SAV roundtrip. No generalized switch-all method.
- **Unity/Mono** `Assembly-CSharp.dll`: first search local/global saves; if eligibility patch required inspect actual CLR/CIL method and stack behavior. Different gallery levels may have independent gates. Use version-specific CIL patches, original SHA and rollback; no generic offsets.
- **Unity/IL2CPP** `GameAssembly.dll` + `*_Data/il2cpp_data/Metadata/global-metadata.dat` are *not* Mono IL. Game saves can use AES/HMAC and a PlayerPrefs registry-wrapped key; never put sensitive key values in source/docs. Resource bundles may hold mostly Spine `*.skel`/`*.atlas`, not shop JSON; avoid endless asset search when data is absent.
- **Naninovel** `.nson`: ordinary `GameSave*.nson` versus `GlobalSave.nson`; some samples are raw DEFLATE-compressed JSON, not AES. Edit exact `GlobalVariableMap` entries, re-compress in original framing, preserve other variables.
- **Utage** `system` (no extension) can store `AdvGallerySaveData` **separate scene and CG lists**; `save1` is ordinary story save. Scene names can include crucial suffixes and an event syntax `*` prefix not stored in the unlock list. Use actual `StreamingAssets/.../*.scenarios.asset` gallery table (e.g. `DateMenuTbl`) to map missing entries.
- **Easy Save 3** `.es3` sometimes plain JSON with `cgData`/`CGFullOpen`, sometimes binary/encrypted; inspect before patch. **Unreal Engine GVAS** `.sav` has binary Boolean properties, possible per-role and per-CG locks; only patch located values, verify byte diff. **SRPG Studio** `.dts` title scripts might have three separately gated galleries; use verified version-specific equal-length UTF-16LE expression patches. **Pixel Game Maker MV** `.json` and other formats need engine-specific analysis.
- **SQLite** `.db` game config does not prove active runtime price/AP usage. If setting cost→0 fails in-game, inspect the real consumption method (e.g. `TryUse_AP`) and independent branches. Do not freeze current stamina unless asked.

## Where detailed cases live
Read `references/CASES.md` for legacy cases and the index to grouped case notes. New grouped references:
- `references/cases/15_unity_mono_gallery_methods.md` — category-specific eligibility and stamina functions.
- `references/cases/16_unity_save_gallery_formats.md` — JSON, ES3 and multi-key global gallery records.
- `references/cases/17_naninovel_utage_galleries.md` — compressed global records; scene/CG separation; exact suffixed IDs.
- `references/cases/18_unreal_electron_and_mv.md` — GVAS, Electron-wrapped MV, and map transfers.
- `references/cases/19_il2cpp_encrypted_save.md` — Fallen Elf Freya authenticated encryption, **user-confirmed successful gold edit** (no secret keys).
- `references/cases/20_other_formats_and_open_issues.md` — WOLF and miscellaneous examples, failures and unconfirmed hypotheses.

## Original MV scripts (unchanged)
`python scripts/analyze_events.py MapXXX.json --output events.json` extracts requirements but is not proof of complete unlock.
`python scripts/unlock_save.py fileN.rpgsave plan.json --output patched.rpgsave` uses reviewed `{ "switches": {"80": true}, "variables": {}, "items": {"141": 1} }` plan. Verify with `python scripts/validate_save.py patched.rpgsave`. All game-specific IDs are examples only.


---
## Current package: README.md

# CG/Recollection Unlocker — consolidated sources 2026-12-12

Read `SKILL.md` first. The original historical cases are retained in `references/CASES.md`, which now indexes grouped references 15–20. **Never copy per-game IDs, binary offsets, hashes, maps, or encryption secrets into another game.**

`references/cases/19_il2cpp_encrypted_save.md` records a **user-confirmed** encrypted-save gold modification without including the user's protected key. Other entries clearly distinguish user-positive feedback, partial game test, static validation and unverified experiments.

Four MV-only scripts and two example plans are preserved unchanged. No universal VX/WOLF/Unity/Unreal/Naninovel/IL2CPP writer is included.

See `README_中文.md` for installation/update instructions; this bundle contains no copyrighted game assets or private user saves.


---
## Current package: README_中文.md

# CG / Gallery Unlocker — 2026-12-12 全 Session 来源合并版

这是供下一次 ChatGPT session 读取的**项目 Source 文件更新包**，不是游戏补丁。已经把当前 Source 的历史 Case 01–14 以及这一 session 中新增的引擎、成功与失败经验纳入同一结构。

## 替换/上传方式
1. **先备份**项目 Sources 中原有的 `SKILL.md`、`CASES.md` 及 `references/cases/`。
2. 将 ZIP 根目录的 `SKILL.md` 上传/替换项目中的技能说明。
3. 将 `references/CASES.md` 上传/替换项目已有的 `CASES.md`（如果项目里直接放 `CASES.md`，使用本文件即可）。
4. 将 `references/cases/` 内 `10_...` 到 `20_...` 的 Markdown 案例文件加入项目 Sources。若你已有比本快照更新的文件，应人工合并，**不要盲目覆盖新版**。
5. `scripts/` 里的四个 Python 文件和 `examples/` 的两个 JSON 示例是保留的原版 MV 工具；可用于恢复原有结构，它们**没有扩展到别的引擎**。
6. 如果项目 Sources 的文件数或大小有限，**优先上传 `SKILL.md`、`references/CASES.md` 和 15–20 这六个新案例文件**；历史 10–14 现有可保留不重复上传。新 session 提问时让助手读取相关案例。

## 最重要的可复用结论
- 标题菜单的 **CG、场景、结局、卡片、视频、风流史** 可能是六套不同锁；必须针对用户指定的页面建立解锁链。
- 首先检查 **全局系统存档**；许多游戏的普通剧情槽位并不控制标题画廊。
- `Single By Choice` 的 Utage 画廊，场景 ID 需要完整 `_2H` / `_4H` 后缀；`V4` 的效果在本 Session 未获回报，因此不要把 V4 写成“已实机确认全部解锁”。
- `Love Confessions` 通过数据库把 21 个 AP 消耗设 0 **被用户实测证明采集和聊天仍扣 AP**；之后 V2 DLL 绕过 `TryUse_AP` 分支，静态验证通过但未获后续用户测试。
- `Fallen Elf Freya` 用游戏注册表上的受保护密钥材料、HMAC 验证、AES-128-CBC 解密/重新加密，将 **2922 → 2922000**，**用户明确确认成功**。Source **不含密钥内容**。
- 检查**是否成功安装与替换原文件**与技术定位同样重要。`Blazing Aries` 最初方案实际上有效，用户最初只是未成功替换目标存档。
- 每个案例严格区分静态验证、用户正面反馈、用户明确测试成功和逐项完整播放验证。

## 文件结构
- `SKILL.md` — 精简的主操作规则和引擎速查。
- `references/CASES.md` — 历史案例+新增案例索引。
- `references/cases/10_...` 至 `20_...` — 详细案例，新的 15–20 按机制分组，避免一个文件无限增长。
- `scripts/` — MV codec / validate / analyze / unlock 脚本，保持原样。
- `examples/` — 两个历史 JSON 补丁示例，不是通用解锁 IDs。

本包不包含任何商业游戏本体、图片、音频、DLL 修改成品、用户存档或秘密注册表密钥。更新的是经验及已有的通用工具。


---
## Current package: CHANGELOG.md

# Update notes — 2026-12-12

- Retained legacy historical Cases 01–10 plus pre-existing details 11–14, without reclassifying their success claims.
- Refactored the main skill into an engine-agnostic, short workflow with strict outcome/evidence levels and explicit user-installation verification.
- Added grouped references 15–20 covering Unity Mono gallery and stamina, Unity global JSON/ES3, Naninovel/Utage, Unreal GVAS/Electron MV/VX Ace/Pixel Game Maker, IL2CPP authenticated encrypted saves, WOLF and unresolved tests.
- Added exact V4 Utage suffixed IDs P108_2H, P208_2H, P304_4H as game-specific and **runtime-unconfirmed**.
- Marked the first SQLite AP-zero patch as **user-confirmed ineffective** for collection and chat, and the V2 CIL patch as **runtime-unverified**.
- Marked Fallen Elf Freya gold x1000 AES/HMAC save patch as **user-confirmed successful**; omitted all private registry key bytes and any key derivation parameters derived from secret contents.
- Noted that Blazing Aries initial save was functional but the user did not successfully replace the file at first.
- Original MV scripts and two sample plans copied without behavior changes.


---
## Historical source: SKILL.md

---
name: cg-recollection-unlocker
description: Inspect game-specific recollection gates and make minimal validated save or authorized runtime patches. MV tools included; other engines require custom review.
---
# CG/Recollection Unlocker

## Mandatory workflow
1. Preserve originals. Identify engine from actual files, not extension alone. Request save, system metadata, map list, common events, recollection map, and any referenced items, scripts, databases or plugins. For packed games request only necessary extracted metadata, not CG assets.
2. Trace gallery access by map names, dialogue and transfer commands (including unnamed event rooms). Inspect every event page and its precedence: item/switch/variable/self-switch conditions, branches (MV code 111), common events, scripts and item consumption. Chapter-specific maps and IDs must never be generalized.
3. Prefer a verified full-unlock switch; otherwise change only evidenced flags, variables or items. Do not bulk-set flags, change story endings or relocate a player already in the room. Position/transfer edits require a demonstrated need and walkability review.
4. Patch a COPY using the correct engine serializer. MV only: `python scripts/analyze_events.py MapXXX.json --output events.json`; `python scripts/unlock_save.py fileN.rpgsave plan.json --output unlocked.rpgsave`; `python scripts/validate_save.py unlocked.rpgsave`. Plan example: `{"switches":{"80":true},"variables":{},"items":{"141":1}}` (illustrative, not universal). The event scanner is only a first pass.
5. Re-decode output; compare every non-target field, intended flags, map and position. Preserve slot name when installing locally. State that structural verification is NOT in-game verification. Ask user to back up and test; distinguish user-confirmed access from exhaustive scene playback.
6. Never redistribute copyrighted assets or modify game binaries without explicit authorization. For binary patches validate original hash/size/bytes, keep a backup, verify exact changes, and provide rollback.

## Format-specific cautions
- **RPG Maker MV** `.rpgsave`: usually LZString/Base64 JsonEx; included Python codec/patcher is MV-only. Custom save plugins can change format.
- **RPG Maker VX** `.rvdata`: Ruby Marshal; not MV. **VX Ace** `.rvdata2`: Ruby Marshal 4.8, often two consecutive objects (header + content), requiring compatible engine class serialization (`Table`, `Color`, `Tone`, `Game_Interpreter`). Extract relevant `.rvdata2` metadata from `Game.rgss3a` if packed. A pending transfer may use `@transferring`, `@new_map_id`, `@new_x`, `@new_y`, `@new_direction`, but only with reviewed game evidence and testing.
- **RPG Maker MZ** `.rmmzsave`: different compression; no bundled writer.
- **WOLF RPG Editor** `.sav` / `.wolf`: game-specific encrypted/binary saves and DXArchive data; WolfSave may need the exact game databases. Require a no-op semantic roundtrip, correct checksum, and field-level comparison.
- **Unity/Mono** `Assembly-CSharp.dll`: investigate actual gallery data first. If authorized, inspect real CIL eligibility predicates and patch exact methods only; never reuse offsets from another version. A runtime bypass does not persist gallery flags.
- **SRPG Studio** `data.dts`, `runtime.rts`, `environment.evs`, `saveNN.sav`: title gallery may use globally executed event marks. Inspect all gallery script categories. For authorized script patches verify hash/encoding/original bytes and use equal-length replacements where required, with rollback. Runtime access bypass is not persistent watched-state modification.

## Historical evidence
Read `references/CASES.md` before reusing any case-specific method or reporting outcomes. Game IDs, byte offsets, hashes and flag counts are historical observations, never portable defaults.


---
## Historical source: README.md

# Consolidated CG Unlocker

Read `SKILL.md` for workflow and engine cautions. `references/CASES.md` contains all nine unique historical game cases, including the position recovery lesson. `scripts/` contains the four original MV tools; `examples/` contains two game-specific sample plans.

For MV run scripts from the scripts directory or place that directory on PYTHONPATH. Always back up original saves, review game-specific conditions, and test copies in game. No general VX Ace, WOLF, Unity or SRPG writer is bundled.


---
## Historical source: README_中文.md

# 两次经验合并版 · RPG Maker CG Unlocker Source 更新

本包把“群青孤儿战记 / Azure Orphanage”（SRPG Studio）和“月之镜：欲望之馆 / Lunar Mirror”（Unity/Mono）纳入一套 Source。

防止编号冲突：
- Case 12 保留已有的 Yusetsu（Unity/Mono）
- Case 13 群青孤儿战记（从此前单独包的 Case 12 重新编号）
- Case 14 月之镜：欲望之馆（新增）

更新方法：
1. 备份项目 Sources 中现有 SKILL.md / CASES.md。
2. 将本包根目录 SKILL.md 和 CASES.md 替换/更新到对应项目位置（通常 CASES.md 在 references/CASES.md）。
3. 将 references/cases/ 中三个案例文件放入同名 cases 目录。如果你已有 Yusetsu Case 12，可保留原件；本包附带其内容便于核对。
4. 如果项目里已有后来新增的其他案例，应先合并，而非盲目覆盖。本包是对当前可用版本的整合快照，不能自动同步项目 Sources。

来源与验证范围：
- Azure Orphanage：对该版本 data.dts 的 3 类鉴赏判定做精确补丁；用户明确表示成功，未独立测试所有 CG。
- Lunar Mirror：对该版本 DLL 的 2 处初始化常量做精确补丁；用户表示“做的好”，未独立逐项测试所有 CG。
- Yusetsu：保留已有案例和验证措辞；不把不同游戏的字节偏移复用。
- 不含任何游戏资产、完整商业 data.dts、或 CG 图片。


## Historical version coverage
Earlier SKILL versions are subsets of the historical workflow except their historical-evidence lines, retained here:

Read `references/CASES.md` before reusing any case-specific method or reporting outcomes. Game IDs, byte offsets, hashes and flag counts are historical observations, never portable defaults.

Read `references/CASES.md` before reusing any case-specific method or reporting outcomes. See Case 11 (Blazing Aries) for WOLF JSON gallery-flag editing and the save-installation verification failure mode. Game IDs, byte offsets, hashes and flag counts are historical observations, never portable defaults.
