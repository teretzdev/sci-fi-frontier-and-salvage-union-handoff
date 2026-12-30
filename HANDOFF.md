# Sci-Fi Frontier Catalog + Salvage Union Mechs — Handoff

Date: December 29, 2026 (updated December 30, 2026)

## Summary

Two projects were built in this conversation:

1. **Sci-Fi Frontier Regeneration Catalog** — a static viewer plus Markdown and JSON exports for 33 image plates from syntystore.com/products/polygon-sci-fi-frontier. Grew to 660 entries (33 plates + 627 assets) at v1.2. Includes 400 extrapolated asset entries beyond the 33 plates.

2. **Salvage Union Chassis 3D Viewer** — a no-build-step, three.js procedural 3D model viewer for all Salvage Union mech chassis. Grew from 51 to 53 chassis by adding two new models (Strider: 4-legged walker with cannons and cockpit; Raptor: chicken-legged runner with gunpod). Added a reusable gunpod gear component.

## GitHub Repository (public)

- **Repo**: https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff
- **Account**: teretzdev (github_unbled-torpid)
- **Branch**: main

### Files committed to GitHub:
- `README.md` — project overview
- `CONVERSATION.md` — full conversation log
- `HANDOFF.md` — this combined handoff document
- `.gitignore` — ignores node_modules, dist, assets, research, catalog outputs
- `scripts/build_catalog.mjs` — catalog build script (v1.2)
- `salvage-union-mechs/HANDOFF.md` — Salvage Union handoff document (53 chassis)
- `salvage-union-mechs/site/index.html` — salvage union viewer HTML (53 chassis)
- `salvage-union-mechs/site/app.js` — viewer logic (full 21,628-byte file, 53-chassis state)
- `salvage-union-mechs/site/data.js` — 53 chassis data entries (51 original + Strider + Raptor)
- `salvage-union-mechs/site/mech.js` — procedural model builder + 53 SPEC entries + gunpod gear function
- `salvage-union-mechs/site/style.css` — viewer styles (full 10KB version committed)

### Files NOT committed to GitHub (available in workspace and published sites):
- Salvage Union art: `salvage-union-mechs/art/*.webp` (51 illustrations) and `art/sheets/*.png` (5 contact sheets)
- Sci-fi catalog viewer: `index.html`, `app.js`, `styles.css`
- Sci-fi catalog data: `data/parts/*.json` (45 files), `data/catalog.json`, `data/catalog.js`
- Sci-fi catalog exports: `CATALOG.md`

## Published Sites (public URLs)

### Salvage Union Chassis 3D Viewer
- **Production**: https://salvage-union-g5m0ei.freebuff.site
- **Preview**: https://salvage-union-g5m0ei-preview.freebuff.site
- **Handoff doc**: https://salvage-union-mechs-41c7cb-preview.freebuff.site/HANDOFF.md
- **Download ZIP**: https://salvage-union-mechs-41c7cb-preview.freebuff.site/files/salvage-union-mechs-handoff.zip

Note: The published preview site and its handoff ZIP still serve the earlier 51-chassis state. The 53-chassis version (Strider + Raptor and the gunpod component) is committed in this repo under `salvage-union-mechs/site/`, with the updated handoff note at `salvage-union-mechs/HANDOFF.md`.

**53-chassis push (commit `7c6dd66` on `main`)**:
- `salvage-union-mechs/site/data.js` — full 53-chassis data (replaces the 75-byte stub).
- `salvage-union-mechs/site/app.js` — full 21,628-byte file (replaces the partial base64 copy).
- `salvage-union-mechs/site/mech.js` — new file with Strider, Raptor and gunpod.
- `salvage-union-mechs/HANDOFF.md` — updated 53-chassis handoff note.
- `HANDOFF.md` — updated file list and notes for the new files.
- Checks: syntax passed for all three JS files; raw files on GitHub match the SHA-256 hashes of the files in `Temp/handoff-drop/`.
- The public preview site and its old 51-chassis ZIP were not changed.
- Links: [data.js](https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/blob/main/salvage-union-mechs/site/data.js), [mech.js](https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/blob/main/salvage-union-mechs/site/mech.js), [app.js](https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/blob/main/salvage-union-mechs/site/app.js), [Salvage Union handoff](https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/blob/main/salvage-union-mechs/HANDOFF.md), [root handoff](https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/blob/main/HANDOFF.md).

### Sci-Fi Frontier Catalog
- **Public site (preview environment, published)**: https://sci-fi-frontier-catalog-5hh7d3-preview.freebuff.site
- **ZIP package (public download, 15 MB)**: https://sci-fi-frontier-catalog-5hh7d3-preview.freebuff.site/files/sci-fi-frontier-catalog.zip
- **Site ID**: efc3dd27-074b-4ec6-8d09-0569c8422968
- The viewer has a "Download full ZIP" button in the hero and a "Full ZIP package (15 MB)" link in the footer.
- Local copy: `dist/sci-fi-frontier-catalog.zip` (87 files, 14,888,325 bytes)

## Workspace Files

### Sci-Fi Frontier Catalog (`/workspace/chats/5b82d81f78d2af66d231e644/`)
- `index.html`, `app.js`, `styles.css` — static viewer
- `README.md` — project docs
- `CATALOG.md` — Markdown export (925KB, 660 entries)
- `CONVERSATION.md` — conversation log
- `data/catalog.json` — JSON export (1.1MB, 660 entries)
- `data/catalog.js` — JS bundle for file:// access
- `data/parts/*.json` — 45 source files
- `scripts/build_catalog.mjs` — build/validate script (v1.2)
- `dist/sci-fi-frontier-catalog.zip` — packaged download
- `files/sci-fi-frontier-catalog.zip` — copy of the ZIP for the viewer's download link
- `deploy/` — static site deploy bundle (`worker.js`, `manifest.json`, `public/` with viewer + ZIP + data + images)

### Salvage Union Mechs (`/workspace/chats/5b82d81f78d2af66d231e644/salvage-union-mechs/`)
- `site/index.html` — viewer HTML (53 chassis)
- `site/app.js` — viewer logic (gallery, focus, download, ZIP export)
- `site/style.css` — viewer styles
- `site/data.js` — 53 chassis data entries (51 original + Strider + Raptor)
- `site/mech.js` — procedural model builder + SPEC profiles + gear functions (including new gunpod)
- `HANDOFF.md` — salvage union handoff doc
- `build_data.py` — data build script
- `art/*.webp` — 51 chassis illustrations
- `art/sheets/sheet1-5.png` — sprite sheets

## Key Changes Made

### Sci-Fi Catalog v1.2
- 660 total entries: 33 plates + 627 assets
- 400 new asset entries extrapolated beyond the 33 plates
- Categories: scenes 22, characters 94, vehicles 77, weapons 77, buildings 87, environment 83, props 117, decals 103
- Wording updated to mark plates/v1.0/v1.1 as observed and v1.2 as extrapolations
- Build script validates all entries (unique IDs, consecutive numbering, schema check)

### Salvage Union — New Models
- **Strider**: 4-legged walker (quad rig, tower body, cab head, no arms, gear: cannon + missiles, heavy). Height 3.17. Source: "Constructor Humanoid Series".
- **Raptor**: chicken-legged runner (reverse rig, wedge body, cab head, no arms, gear: gunpod, sleek). Height 3.07. Source: "Constructor Humanoid Series".
- **gunpod**: new reusable gear function hung under the body (extends component library).
- Total chassis: 51 → 53. All 53 models verified to build with 0 errors (three.js 0.160.0).
- Info panel shows remote illustration URL per chassis; Strider and Raptor have no official art (broken image until art added).

### Salvage Union — Component Library
- Reusable gear functions: rifle, sword, cannon, missiles, hammer, saw, drill, and new gunpod.
- Rig types: biped, reverse, quad, spider, tank, hover, walker.
- Body types: box, dome, wedge, tower, slab, pod.
- Head types: cab, bubble, visor, turret, sensor, none.
- Arm types: none, fists, claws, blades, guns, manipulators.

## How to Run

### Sci-Fi Catalog
Open `index.html` in any browser (works from file://). Or run a static server:
```
cd /workspace/chats/5b82d81f78d2af66d231e644
python3 -m http.server 8000
```

### Salvage Union Viewer
Open `salvage-union-mechs/site/index.html` in any browser (needs internet for three.js from unpkg). Or run a static server:
```
cd /workspace/chats/5b82d81f78d2af66d231e644/salvage-union-mechs/site
python3 -m http.server 8000
```

## Verification

- Sci-fi catalog: `node scripts/build_catalog.mjs` (no validation errors), `node --check app.js`, `node --check scripts/build_catalog.mjs`
- Salvage union: `node --input-type=module --check` on mech.js, app.js, data.js (all pass)
- All 53 salvage union models build with 0 errors (tested with three.js 0.160.0 from npm in /tmp/testsite)
- ZIP integrity: `testzip()` OK, 87 files, 14,888,325 bytes
- Public sci-fi site checked with curl: `/` 200, ZIP 200 (14,888,325 bytes, sha256 b015d2e0cb9112522eff1de274f2e52651423626b532dcbbf71fdef252aab50b, matches local), catalog.json 200, images 200

## Conversation History

This conversation covered:
1. Initial request to build a static catalog of 33 sci-fi image plates with prompts, must-have details, palette, avoid lists, tags
2. Expansion to 660 entries (v1.2) with 400 extrapolated assets
3. Static viewer with search, filter, export (Markdown + JSON)
4. Packaging as ZIP with top-level folder
5. Salvage Union chassis viewer (51 chassis, procedural three.js models)
6. Adding Strider (4-legged walker) and Raptor (chicken-legged runner) models
7. Merging with "constructor humanoid series" to extend component library
8. Adding gunpod gear component
9. Handoff via GitHub repo and published links
10. Publishing the sci-fi catalog as a public site so the ZIP is visible to others

## All Links

| Resource | URL |
|----------|-----|
| GitHub repo | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff |
| Sci-Fi Catalog (public site) | https://sci-fi-frontier-catalog-5hh7d3-preview.freebuff.site |
| Sci-Fi Catalog ZIP (public download) | https://sci-fi-frontier-catalog-5hh7d3-preview.freebuff.site/files/sci-fi-frontier-catalog.zip |
| Salvage Union (prod) | https://salvage-union-g5m0ei.freebuff.site |
| Salvage Union (preview) | https://salvage-union-g5m0ei-preview.freebuff.site |
| Salvage Union (old deploy, with handoff) | https://salvage-union-mechs-41c7cb-preview.freebuff.site |
| Salvage Union handoff doc | https://salvage-union-mechs-41c7cb-preview.freebuff.site/HANDOFF.md |
| Salvage Union download ZIP | https://salvage-union-mechs-41c7cb-preview.freebuff.site/files/salvage-union-mechs-handoff.zip |

---

🤖 Generated with Freebuff
Co-Authored-By: Freebuff <noreply@freebuff.com>
