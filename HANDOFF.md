# Handoff — Sci-Fi Frontier Catalog + Salvage Union Mechs

Date: 2026-12-29. Branch: `freebuff/5b82d81f78d2af66d231e644`. No git commits before this handoff.

This file bundles the planning, the conversation, the file inventory, and every link created during the work. Two projects are included.

## 1. Project A — Polygon Sci-Fi Frontier Regeneration Catalog

Static catalog of regeneration prompts for the 33 images on the Synty Store page for POLYGON Sci-Fi Frontier. Each entry has a long prompt, must-have details, palette, avoid list, and tags.

### Counts (v1.2)
- 33 plates (scene renders, character posters, decal sheet, vehicle sheet, building sheets, environment sheet, prop sheet)
- 627 individual asset targets
- 660 total catalog entries
- 8 categories: scenes 22, characters 94, vehicles 77, weapons 77, buildings 87, environment 83, props 117, decals 103

### Versions
- v1.0: plates plus observed assets.
- v1.1: 50 more observed assets (PR-28..PR-40, DX-15..DX-27, WP-21..WP-26, VH-22..VH-26, CH-37..CH-41, BL-32..BL-35, EN-29..EN-32).
- v1.2: 400 more assets. Most are extrapolations beyond the 33 plates. They reuse a plate as a style reference, but the asset is not observed in that plate.

### Files
- Viewer: `index.html`, `styles.css`, `app.js`
- Full text catalog: `CATALOG.md`
- Data: `data/catalog.json`, `data/catalog.js`, `data/parts/*.json` (45 source files)
- Reference plates: `assets/images/P01.jpg` .. `P33.jpg`
- Build script: `scripts/build_catalog.mjs`
- Package: `dist/sci-fi-frontier-catalog.zip` (top-level folder `sci-fi-frontier-catalog/`, 87 files)
- Conversation log: `CONVERSATION.md`
- README: `README.md`

### How to use
- Open `index.html` from a local folder (works on `file://`, e.g. on a `D:` drive). It reads `data/catalog.js`.
- Rebuild after editing `data/parts/`: `node scripts/build_catalog.mjs`.
- Export: Markdown (`CATALOG.md`) and JSON (`data/catalog.json`).

### Links
- Source gallery: https://syntystore.com/products/polygon-sci-fi-frontier
- Preview (owner view): https://sbi6upvfe2-3000.agent37.app
- Alternate preview host: https://pv-5b82d81f78d2-agent37-ae5ef3fe-56c3-44a6-b691-211842ad62ce.freebuff.site

### Notes
- Prompts only approximate the Synty look. Original art belongs to Synty Studios. This catalog is unofficial.
- The v1.2 wording marks those entries as extrapolations (README, CATALOG.md intro, build script meta note, index.html hero).

## 2. Project B — Salvage Union Chassis 3D Viewer

Procedural three.js models for 53 Salvage Union chassis. No build step, no packages. Needs internet for three.js from unpkg.

### Chassis count
- 51 original chassis (from the published site).
- 2 new: `strider` (4-legged walker, cannons + missiles, cockpit up top) and `raptor` (chicken-legged runner, no arms, gunpod under cockpit), both sourced as "Constructor Humanoid Series".

### Files
- `salvage-union-mechs/site/index.html`, `app.js`, `data.js`, `mech.js`, `styles.css`
- `salvage-union-mechs/art/*.webp` (51 chassis images) + `salvage-union-mechs/art/sheets/sheet1-5.png`
- `salvage-union-mechs/HANDOFF.md`, `build_data.py` (from the published handoff)

### How to use
- Serve `salvage-union-mechs/site/` over HTTP (or open `index.html`). Needs network for three.js.
- All 53 models build with 0 errors (verified in Node with three.js 0.160.0).

### Links
- Published site: https://salvage-union-mechs-41c7cb-preview.freebuff.site/
- Published handoff: https://salvage-union-mechs-41c7cb-preview.freebuff.site/HANDOFF.md
- Published zip: https://salvage-union-mechs-41c7cb-preview.freebuff.site/files/salvage-union-mechs-handoff.zip
- Source gallery (Synty? no — Salvage Union): chassis images from https://assets.salvageunion.io

### Changes made this session
- Added `strider` and `raptor` chassis to `data.js` (51 -> 53).
- Added SPEC entries and a new reusable `gunpod` gear function in `mech.js`. `raptor` uses `gear: ['gunpod']`.
- Updated `index.html` subtitle to "All 53 chassis".

### Known issue
- The info panel shows a remote illustration URL per chassis. `strider` and `raptor` have no official art, so that image is broken until art is added. The 3D model gallery works for both.

## 3. Planning and decisions

- Sci-fi catalog: 400 new v1.2 entries are extrapolations beyond the 33 plates. Wording fixed in README, CATALOG.md intro, build script meta note, and index.html hero to mark plates/v1.0/v1.1 as observed and v1.2 as extrapolations.
- Sci-fi catalog: conversation saved as `CONVERSATION.md` in repo and ZIP.
- Salvage Union: downloaded the published ZIP and extracted to `salvage-union-mechs/` (cross-chat file access is blocked, so this chat has its own copy).
- Salvage Union: models generated in code from hand-written profiles; no build step, no packages.
- Salvage Union: "constructor humanoid series" merge is aspirational; two new models added with source "Constructor Humanoid Series", plus a reusable `gunpod` gear. No broader component refactor beyond that.
- Dev server on port 3000 serves `salvage-union-mechs/site`; the earlier sci-fi server on port 3000 was killed and replaced.

## 4. Conversation summary

1. User asked to build a static "Sci-Fi Frontier Regeneration Catalog" for all 33 images at the Synty Store page, with a viewer, Markdown and JSON exports.
2. Built v1.0 (plates + observed assets), then v1.1 (+50), then v1.2 (+400 extrapolations). Total 660 entries.
3. Built `scripts/build_catalog.mjs`, `data/catalog.json`, `data/catalog.js`, `CATALOG.md`, packaged `dist/sci-fi-frontier-catalog.zip`.
4. Fixed wording so v1.2 entries are marked as extrapolations.
5. Saved conversation as `CONVERSATION.md` and included it in the ZIP.
6. User then asked to pull and extend the "Salvage Union Chassis 3D viewer" (51 chassis, procedural three.js): add a 4-legged walker with cannons and cockpit, and a chicken-legged runner with a gunpod, merging with a "constructor humanoid series" to grow the component library.
7. Downloaded the published ZIP, extracted to `salvage-union-mechs/`.
8. Added `strider` and `raptor` chassis + SPEC + `gunpod` gear. Updated count to 53. Verified all 53 build with 0 errors.
9. User asked for a handoff by repo or fully qualified links, including this conversation and links to every piece.

## 5. File inventory (this workspace)

Sci-fi catalog (root):
- `index.html`, `app.js`, `styles.css`, `README.md`, `CATALOG.md`, `CONVERSATION.md`
- `data/catalog.json`, `data/catalog.js`, `data/parts/*.json` (45 files)
- `assets/images/P01.jpg` .. `P33.jpg`
- `scripts/build_catalog.mjs`
- `dist/sci-fi-frontier-catalog.zip`
- `research/` (screenshots)

Salvage Union:
- `salvage-union-mechs/site/{index.html,app.js,data.js,mech.js,styles.css}`
- `salvage-union-mechs/art/*.webp` (51), `salvage-union-mechs/art/sheets/sheet1-5.png`
- `salvage-union-mechs/HANDOFF.md`, `build_data.py`

Handoff:
- `HANDOFF.md` (this file)

## 6. What is done / what is left

Done:
- Sci-fi catalog v1.2 complete and verified (660 entries, build passes, zip rebuilt).
- Salvage Union: 2 new chassis added and verified (53 total, 0 build errors).
- Conversation and handoff documentation.

Left / optional:
- Copy the sci-fi catalog to the user's `D:` drive (manual: download ZIP, extract with PowerShell `Expand-Archive`). Direct write to the user's PC is not possible from this VM.
- Add official art for `strider` and `raptor` (info panel images).
- Review the 38 unchecked Salvage Union models against `art/` and fix weak spots (suggested in the original handoff).
- Commit/push to a git remote if a repo is wanted (no remote configured here).

## 7. Environment notes
- Workspace: `/workspace/chats/5b82d81f78d2af66d231e644`, branch `freebuff/5b82d81f78d2af66d231e644`.
- User's PC: `SHADOW-6Q3386KP`; Blender MCP runs on a different PC (`DESKTOP-P9I8PJP`), so no direct file write to the user's PC.
- Preview proxy: `pv-5b82d81f78d2-agent37-...freebuff.site` serves stale sci-fi content at `/`; `/index.html` and `/mech.js` reach the salvage server on port 3000.
