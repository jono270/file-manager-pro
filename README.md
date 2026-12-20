# File Manager Pro

A standalone file manager application (FAP) for **Flipper Zero running Momentum firmware**.
It installs as its own app under *Apps → Tools* and leaves the stock Momentum file browser
and every other system app untouched.

Built against Momentum firmware `dev` @ `d3f89df` (2026-08-18, API 87.1). The FAP in
[`dist/file_manager_pro.fap`](dist/file_manager_pro.fap) is compiled, packed and passes
`APPCHK` (API version and exported-symbol check).

| | |
|---|---|
| App ID | `file_manager_pro` |
| Entry point | `file_manager_app` |
| Category | Tools |
| Requires | `gui`, `storage`, `notification` |
| Stack | 8 KB |
| Binary | 129,224 bytes (ARM 32-bit, stripped FAP) |
| App data | `/ext/.file_manager_pro/` (hidden folder on the SD card) |

![Main menu](docs/screenshots/01_main_menu.png)
![Browse](docs/screenshots/02_browse_root.png)
![Duplicate finder](docs/screenshots/27_dup_group.png)
![Settings](docs/screenshots/52_settings.png)

All 59 screens are in [`docs/screenshots/`](docs/screenshots) (index at the bottom of this file).

---

## Install

### Option A — copy the FAP (no toolchain needed)

1. Put the SD card in the Flipper (or connect the Flipper by USB and open qFlipper's file manager).
2. Copy `dist/file_manager_pro.fap` to **`SD Card/apps/Tools/file_manager_pro.fap`**
   (any folder under `apps/` works; `Tools` matches the category).
3. On the Flipper: **Apps → Tools → File Manager Pro**.

The stock Momentum browser is not modified or replaced.

### Option B — build and install with `fbt` (SDK)

```sh
# 1. copy the app into the firmware tree as a user app
cp -R file_manager_pro/src file_manager_pro/application.fam file_manager_pro/icon.png \
      <Momentum-Firmware>/applications_user/file_manager_pro/

# 2. build only this app
cd <Momentum-Firmware>
./fbt fap_file_manager_pro
#    -> build/f7-firmware-C/.extapps/file_manager_pro.fap

# 3. (optional) install straight to a connected Flipper
./fbt launch APPSRC=applications_user/file_manager_pro
```

`file_manager_pro/tests/` is host-only and is not needed for the firmware build.

---

## What it does

**Main menu:** Browse Files · Quick Access · Search Files · Storage Analyzer · Duplicate
Finder · Recycle Bin · Favorites · Recent Files · Clipboard · Operation History · Settings · About.

### Browse files
- Double-panel-style workflow: open a folder, copy/cut, walk to another folder with Left/Back
  (the scroll position, filter and sort of every folder are remembered per visit), paste.
- Pixel-art type icons (folder, NFC, IR, Sub-GHz, app, text, config, image), hidden-file toggle,
  sort by name / size / type / modified, ascending or descending (folders always first).
- Extension filter (All / NFC / IR / Sub-GHz / Apps / Text / Config / Image / custom extension
  such as `txt,md,csv,log`). Folders stay visible while a filter is active.
- Multiple selection: *Select Mode*, *Select All*, *Deselect All*, *Invert*, *Select by
  extension* (nfc, ir, sub, fap, txt, config, image or custom), then batch Copy / Cut / Trash /
  Delete / Add to Favorites.
- Page menu (Hold OK): New Folder, New File, Paste here, Select Mode, Select All, Sort submenu,
  Filter submenu, Refresh.
- Item menu (Hold OK on an item): Open, Copy, Cut, Add to Quick Access (folders), Rename,
  Delete (only if the item is not protected), Add to Favorites, Select Mode, Info, Page Menu.
- Recycle bin on by default: Delete moves items to `/ext/.file_manager_pro/recycle/`; switch it
  off in Settings to make Delete permanent.

### Quick access
- Built-in shortcuts that are detected on the card when the folders exist: Applications,
  NFC Files, Infrared Remotes, Sub-GHz Files, Text Files, Notes, Music.
- Up to 6 custom folder shortcuts with a custom label (Hold OK on a shortcut to open / remove).

### Search
- Name search (case-insensitive, substring) across the whole card or the current folder, with
  optional type filter (all, folders, files, NFC, IR, Sub-GHz, apps, text, config, image, other),
  minimum size (0, 4 KB, 64 KB, 1 MB) and age (any, today, 7 days, 30 days, older).
- Depth-limited recursive scan driven by the UI tick; cancellable at any moment; up to 32
  results with a "more matches" notice. Results have their own item menu (open, open folder,
  copy, cut, rename, delete, favorite, info).

### Storage analyzer
- Streaming scan of `/ext`: used / free / capacity, per-category usage (Apps, NFC, Infrared,
  Sub-GHz, Other), scanned bytes and entries.
- Largest files (12), largest folders (8), usage per extension (16). Each list is browsable and
  its items can be opened or inspected from a menu. Cancellable; reports an error state when
  the card is unavailable.

### Duplicate finder
- Finds files with identical size, hashes them in a streaming pass and confirms each candidate
  group **byte-by-byte** before showing it. Up to 8 groups of up to 6 members; shows the
  recoverable space.
- In a group: toggle members (one copy is always kept selected-out by default), Hold OK for
  Open / Info / Trash / Delete, with a confirmation that names the number of copies.

### Recycle bin
- Every trashed item keeps its original path, deletion time, size and type in a `meta` file.
- Restore, Restore All, Delete (permanently), Empty Bin; conflicts are handled with
  "keep both under a new name". Corrupt, missing or escaping entries are never listed or trusted.
- The bin summary shows entry count and bytes; per-item menu and page menu.

### Viewers and editor
- **Text viewer**: streaming preview of text files up to 256 KB, with lines / wrap / info and
  "Open in Editor" when the file is editable.
- **Editor** (files up to 8 KB and 256 lines): insert / edit line, delete line, save with
  confirmation, optional `.bak` copy of the previous version, discard confirmation when there
  are unsaved edits. Save is atomic: a failed write leaves the original byte-identical.
- **Hex viewer**: 16 bytes per row, offset, hex and ASCII columns (ASCII can be toggled),
  paging and a menu to jump to a page / toggle ASCII.

### Information
- File info: path, name, size, type, modified time, read-only flag, writable status.
- Folder info: entry count, total size, writability, path.

### Favorites, Recent, History, Clipboard
- Favorites (up to 10), Recent files (up to 8, only files actually opened), Operation History
  (up to 16 operations with time, item count and success mark; OK shows details).
- Clipboard screen shows what is on the clipboard (paths + copy/cut) with Clear.

### Settings
Hidden files · Sort by (Name / Size / Type / Modified) · Order · Recycle bin on/off ·
Confirm deletes · History on/off · Recent files on/off · Editor `.bak` on/off · Vibration.
Settings, favorites, shortcuts, recent, history, recycle metadata and clipboard are persisted
under `/ext/.file_manager_pro/`.

---

## Controls

| Screen | Keys |
|---|---|
| Menus / lists | Up/Down move, OK select, Back leave; scroll indicator on the right |
| Highlighted row | OK = open, **Hold OK** = item / page menu |
| Browse | Left = parent folder (at `/ext` = back to main menu); Right on a folder = enter |
| Select mode | OK toggles the mark, Left exits select mode, hold OK = batch menu |
| Confirm | Up/Down choose, OK confirm; destructive confirmations start on **Cancel** |
| Text input | Native Flipper keyboard; **Back** cancels the prompt |
| Progress / scanning | Back cancels; the job finishes the current chunk before stopping |
| Conflict dialog | Keep Both (new name, default) · Skip This Item · Replace Existing… · Cancel Operation · Apply to All |
| Viewers | Up/Down scroll, Left/Right page, OK toggles ASCII (hex), Hold OK = menu |

---

## Safety model

- **Never silently overwrites.** Existing destinations raise the conflict dialog. *Replace*
  needs a second confirmation, moves the old file to a `.fmp-replaced*` backup, verifies the
  new copy, and only then removes the backup; on failure or cancel the old file is restored.
- **Atomic copies.** Files are written to `.fmp-part*` in the destination folder, flushed,
  read back and compared (size + FNV-1a 64 hash), then renamed into place. A failed copy never
  publishes a truncated file and never touches the source.
- **Interrupted operations.** A `.fmp-part*` left behind by a power cut or card pull is hidden
  from listings and reclaimed the next time its folder is opened (a live job's temp file is
  never touched). Re-running the copy converges to a correct file.
- **Move, trash and delete** finish the complete copy phase before the first source is removed;
  a failure in the copy phase leaves every source in place.
- **Protected paths.** These are refused for delete, trash, cut, overwrite, rename, restore into
  and as job destinations: `/ext` itself, the whole `/int` volume, `/ext/.file_manager_pro`,
  `/ext/.fseventsd`, `/ext/.Trashes`, `/ext/System Volume Information`, and `/ext/apps` itself
  (apps inside it can still be managed individually). New folders/files can be created in
  `/ext` and `/ext/apps`, but neither can be renamed or removed.
- **Path validation.** All paths must be clean absolute `/ext...` or `/int...` paths; `.`/`..`
  segments, double slashes, trailing slashes, backslashes and control bytes are rejected, and
  file names cannot contain `/ \ : * ? " < > |`. Copying or moving a folder into itself is
  refused. The fake storage in the tests enforces the same rule, so a buggy path can never
  reach the host filesystem outside the throwaway tree.
- **Corrupt persisted state** (settings, favorites, shortcuts, recent, history, recycle `meta`)
  is validated field by field; bad lines are skipped or clamped and bad recycle entries are
  never listed or restorable. Persisted files are read into fixed buffers and written
  atomically (temp file + rename) under `/ext/.file_manager_pro/`.
- **Bounded memory.** Fixed tables and hard caps everywhere: directory cache grows on demand
  up to 2,048 entries / 256 KB of names (a folder is never loaded without limit), selection 64,
  search results 32, duplicate table 64 files / 8 groups, scan depth 10, job roots 64, copy
  chunk 4 KB. Large files are streamed, never loaded whole (text preview is
  capped at 256 KB, editor at 8 KB).
- **Cancellable and responsive.** Every long operation is a state machine advanced in small
  slices from the 33 ms UI tick; drawing and input stay responsive and Back cancels promptly.
- **SD card vanished.** Browse, search, storage, duplicates, recycle bin, viewers, folder
  creation and jobs all fail with a readable message or an explicit error state and recover
  when the card is back.

---

## Verification status

**Verified here**
- Firmware build with the real Momentum `dev` SDK: `./fbt fap_file_manager_pro` → success,
  `APPCHK` passed, FAP written to `dist/file_manager_pro.fap`.
- Host test suite (AddressSanitizer + UndefinedBehaviorSanitizer): **3,569 checks, 0 failures**
  across 77 test functions in 5 groups (util & persistence 300, scan/viewers 427, operations
  & job engine 571, UI flows 1,606, robustness 665). See [docs/TESTING.md](docs/TESTING.md).
- All 59 screenshots were rendered by the same UI draw code through the fake 128×64 canvas.

**Not verified — no Flipper hardware was connected**
- Real-device runtime (timing, stack depth, vibration, actual SD-card behaviour, real SD
  removal, screenshots of the physical LCD). Everything above was verified against the real
  SDK for compilation/API checks and against host fakes for behaviour. Please treat the first
  on-device run as a smoke test.

See [Known limitations](#known-limitations) below.

---

## Repository layout

```
file_manager_pro/
├── application.fam          FAP manifest
├── icon.png                 10x10 1-bit app icon
├── dist/file_manager_pro.fap  compiled, packed, APPCHK-clean FAP
├── src/
│   ├── fmp.h                all types, constants, prototypes (single source of truth)
│   ├── file_manager.c       app entry, View wiring, text-input callback, host alloc hooks
│   ├── fmp_util.c           paths, names, sizes, time, settings & list persistence
│   ├── fmp_scan.c           directory cache, search, storage, duplicates, viewers, editor load
│   ├── fmp_ops.c            single operations, recycle bin, job engine, conflict handling
│   ├── fmp_ui.c             26 screen draw routines, 5x7 font, 9x9 icons
│   ├── fmp_ui_flow.c        input handlers, navigation, menus, actions, tick
│   ├── fmp_font.h           generated 5x7 pixel font
│   └── fmp_icons.h          generated 9x9 XBM icons
├── tests/                   host test harness (fake storage + fake GUI), see docs/TESTING.md
├── tools/gen_assets.py      regenerates fmp_font.h, fmp_icons.h and icon.png (stdlib only)
└── docs/
    ├── TECHNICAL.md         architecture, data formats, job engine, design decisions
    ├── TESTING.md           test report: scope, counts, coverage, gaps
    ├── screenshots/         59 PNGs (3x scale of the 128x64 frames)
    └── screenshots_pbm/     raw 128x64 P4 bitmaps
```

## Known limitations

- **No on-device run yet** (see above). Host tests use a fake SD card; real card latency, a
  physically removed card mid-write, and low-battery brown-outs are handled by design
  (temp files, read-back, backup + restore) but not observed on hardware.
- **Storage numbers in the screenshots** come from the host disk's `statvfs`, so they look
  large (hundreds of GB); on the Flipper they show the SD card's real capacity.
- **Text search is by name only**, not file contents.
- **Text viewer preview is capped at 256 KB**; larger files show the first 256 KB with a notice.
- **Editor is line based**, limited to 8 KB / 256 lines and to `/ext` files (not `/int`).
- **Duplicate finder** keeps at most 64 candidate files (same-size groups) and 8 verified
  groups; very large duplicate sets report "more" instead of listing everything. Only files
  are compared (not folders).
- **Recycle bin** holds up to 32 entries shown at once; unlisted junk folders in the recycle
  directory (not created by the app) are ignored and must be removed manually.
- **Selection** is capped at 64 items per batch.
- **Clipboard does not survive closing the app** (it is session state); favorites, shortcuts,
  recent, history, settings and recycle metadata do persist.
- `/int` can be browsed and inspected, but nothing in it can be modified, copied into or moved.
- **Favorites and custom quick shortcuts are restricted to `/ext` paths.**
- Not translated: English only.
- Timing, stack usage and RAM headroom on the device are estimates (8 KB stack configured);
  they have not been profiled on hardware.

---

## Screenshot index

| # | Screen | # | Screen | # | Screen |
|---|---|---|---|---|---|
| 01 | Main menu | 21 | Storage: folders | 41 | Hex view |
| 02 | Browse root | 22 | Storage: extensions | 42 | Hex view, ASCII off |
| 03 | Browse, select mode | 23 | Duplicate finder, start | 43 | Hex viewer menu |
| 04 | Batch actions menu | 24 | Duplicate finder, scanning | 44 | File info |
| 05 | File item menu | 25 | Duplicate finder, summary | 45 | Folder info |
| 06 | Folder item menu | 26 | Duplicate group menu | 46 | Favorites |
| 07 | Page menu | 27 | Duplicate group | 47 | Favorites menu |
| 08 | Select by extension | 28 | Duplicate item menu | 48 | Recent files |
| 09 | Filter menu | 29 | Duplicate delete confirm | 49 | Recent menu |
| 10 | Quick access | 30 | Recycle bin | 50 | Operation history |
| 11 | Quick item menu | 31 | Recycle item menu | 51 | History details |
| 12 | Search form | 32 | Recycle page menu | 52 | Settings |
| 13 | Search in progress | 33 | Recycle delete confirm | 53 | About, page 1 |
| 14 | Search results | 34 | Text viewer | 54 | About, page 2 |
| 15 | Result item menu | 35 | Text viewer lines | 55 | Progress |
| 16 | Storage analyzer, start | 36 | Text viewer menu | 56 | Conflict dialog |
| 17 | Storage analyzer, scanning | 37 | Editor | 57 | Replace confirmation |
| 18 | Storage summary | 38 | Editor menu | 58 | Message |
| 19 | Storage: largest files | 39 | Editor save confirm | 59 | Clipboard menu |
| 20 | Largest file menu | 40 | Editor discard confirm | | |
