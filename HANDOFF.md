# Sci-Fi Frontier Catalog + Salvage Union Mechs — Handoff

Date: December 29, 2026 (updated December 31, 2026)

## Resource links

| Resource | Link | Notes |
| --- | --- | --- |
| **Sci-Fi Catalog — production (stable link)** | https://sci-fi-frontier-catalog-5hh7d3.freebuff.site | Viewer + ZIP on one host; published 2026-12-31 00:12 UTC |
| **Sci-Fi Catalog — ZIP** | https://sci-fi-frontier-catalog-5hh7d3.freebuff.site/files/sci-fi-frontier-catalog.zip | 986,383 bytes; 54 files; sha256 `1c4942a6f02e9205fe559611c8c56424159355cc886259495a97f521d38211d3` |
| Sci-Fi Catalog — preview | https://sci-fi-frontier-catalog-5hh7d3-preview.freebuff.site | Same files as production |
| **GitHub handoff repo** | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff | Public; docs, build script, Salvage Union 53-chassis site files |
| Repo ZIP download | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/archive/refs/heads/main.zip | Whole repo (no art, no catalog data) |
| This handoff on GitHub | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/blob/main/HANDOFF.md | Same text as this file |
| Salvage Union 3D viewer (live, 51 chassis) | https://salvage-union-mechs-41c7cb-preview.freebuff.site/ | Public viewer; 51-chassis state |
| Salvage Union handoff note (live) | https://salvage-union-mechs-41c7cb-preview.freebuff.site/HANDOFF.md | Older 51-chassis note |
| Salvage Union ZIP (live, 51 chassis) | https://salvage-union-mechs-41c7cb-preview.freebuff.site/files/salvage-union-mechs-handoff.zip | 12,538,332 bytes; 63 entries; 51-chassis viewer, code, art, docs |
| Salvage Union 53-chassis source (not deployed) | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/tree/main/salvage-union-mechs/site | Strider, Raptor and gunpod are in these files and in the workspace |
| Source gallery | https://syntystore.com/products/polygon-sci-fi-frontier | Catalog source; curl check got HTTP 429 (rate limit) |

Links checked with curl on 2026-12-31: all HTTP 200 except the Synty Store page (HTTP 429, rate limit). The older `salvage-union-g5m0ei.freebuff.site` and `salvage-union-g5m0ei-preview.freebuff.site` URLs now serve a different app ("Salvage Union — Play Table"), not the 3D viewer.

## Summary

1. **Sci-Fi Frontier Regeneration Catalog** — static viewer plus Markdown and JSON exports for the 33 plates on the Synty Store page for POLYGON Sci-Fi Frontier. Grew to 660 entries (33 plates + 627 assets) at v1.2, with 400 extrapolated assets beyond the 33 plates.
2. **Salvage Union Chassis 3D Viewer** — no-build-step three.js viewer with procedural models. Grew from 51 to 53 chassis by adding Strider (4-legged walker), Raptor (chicken-legged runner with gunpod) and a reusable gunpod gear component.

## Sci-Fi Frontier Regeneration Catalog

- **Counts (v1.2)**: 33 plates + 627 asset targets = 660 entries. Categories: scenes 22, characters 94, vehicles 77, weapons 77, buildings 87, environment 83, props 117, decals 103. Assets through v1.1 are observed in the plates; the 400 v1.2 assets are extrapolations.
- **Public copy is links-only for plate art**: the 33 plate JPGs are not in the public site, the ZIP or `deploy/`. Plates link to the original Synty Store CDN images. The JPGs remain only in the workspace root `assets/images/` and the local MECHA-PLANNING project. Do not redistribute them.
- **Site**: production https://sci-fi-frontier-catalog-5hh7d3.freebuff.site and preview https://sci-fi-frontier-catalog-5hh7d3-preview.freebuff.site (site id `efc3dd27-074b-4ec6-8d09-0569c8422968`). "Download full ZIP" (hero) and "Full ZIP package (0.9 MB)" (footer) point to `/files/sci-fi-frontier-catalog.zip`.
- **ZIP**: 986,383 bytes, 54 files, top-level folder `sci-fi-frontier-catalog/`, sha256 `1c4942a6f02e9205fe559611c8c56424159355cc886259495a97f521d38211d3`. Self-contained: its `index.html` has no ZIP links, its `README.md` omits the `files/...zip` row, and all relative links resolve inside the ZIP.
- **Files**: `deploy/public/` is the public copy (55 files: viewer, docs, `data/`, `scripts/build_catalog.mjs`, `files/sci-fi-frontier-catalog.zip`; no `assets/images/`). Workspace root is the local working copy with the 33 JPGs in `assets/images/`. `dist/` and `files/` hold copies of the public ZIP.
- **Run**: open the workspace root `index.html` for the local copy, or serve `deploy/public/` (or the unzipped ZIP) with `python3 -m http.server 8000`. Rebuild exports with `node scripts/build_catalog.mjs` in the copy you are rebuilding (`deploy/public/` for the public copy, or the root for the local copy).
- **Changes (Dec 30–31)**: public copy switched to links-only plates; ZIP rebuilt so its own `index.html` does not link to the missing ZIP file; preview redeployed 00:09 UTC and production deployed/published 00:11–00:12 UTC on Dec 31; v1.2 wording fix marks v1.2 assets as extrapolations.
- **Checks (Dec 31)**: public build script in a temp copy reproduces `catalog.json`, `catalog.js` and `CATALOG.md` byte for byte (660 entries); `node --check` passes on `app.js` and the build script. Production and preview `/` 200 (16,463 bytes, 2 ZIP links); ZIP 200, 986,383 bytes, sha256 matches; ZIP `testzip()` OK, 54 entries, no `.zip` link inside; `/assets/images/P01.jpg` 404; docs/data/scripts 200. Not checked in a browser.

## Salvage Union Chassis 3D Viewer

- **Live public viewer (51 chassis)**: https://salvage-union-mechs-41c7cb-preview.freebuff.site/ — also serves the older `/HANDOFF.md` and the 51-chassis ZIP (12,538,332 bytes, 63 entries, `testzip()` OK; its `site/index.html` says "All 51 chassis"; `data.js` has no Strider/Raptor).
- **53-chassis version (not deployed)**: in the GitHub repo `salvage-union-mechs/site/` (`index.html` says "All 53 chassis"; `data.js` has 53 records) and in the local workspace `salvage-union-mechs/site/`. Files: `index.html`, `app.js`, `data.js`, `mech.js`, `style.css`.
- **New models (Dec 30)**: **Strider** — quad rig, tower body, cab head, no arms, gear cannon + missiles, heavy, height 3.17; **Raptor** — reverse rig, wedge body, cab head, no arms, gear gunpod, sleek, height 3.07. Both source "Constructor Humanoid Series". **gunpod** — new reusable gear function hung under the body.
- **Component library**: gear (rifle, sword, cannon, missiles, hammer, saw, drill, gunpod); rigs (biped, reverse, quad, spider, tank, hover, walker); bodies (box, dome, wedge, tower, slab, pod); heads (cab, bubble, visor, turret, sensor, none); arms (none, fists, claws, blades, guns, manipulators).
- **Run**: open the live viewer (needs internet for three.js from unpkg), or serve `salvage-union-mechs/site/` with `python3 -m http.server 8000` for the 53-chassis copy. The viewer exports single `.glb` files and "Download all as .zip" (uncompressed).
- **Checks**: all 53 models build with 0 errors (three.js 0.160.0; repo note adds a 0.186.0 check); `node --input-type=module --check` passes on `mech.js`, `app.js`, `data.js`; one Colossus `.glb` export read back valid.
- **Open gaps**: Strider and Raptor have no official art yet (info panel image is broken until art is added). Only 13 of the original 51 models were checked by eye; the other 38 and the new models were checked to build/export only. The all-models zip run (51 `.glb` entries) and Colossus export test predate Strider/Raptor. The 53-chassis page and all-models zip were not run in a browser in the Dec 30 pass. The public 51-chassis site and ZIP were not changed.
- **Rights**: the official illustrations belong to Leyline Press; credits are in the page footer. Ask Leyline Press before publishing the site with the art.

## GitHub Repository (public)

- **Repo**: https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff — account `teretzdev` (`github_unbled-torpid`), branch `main`.
- **In the repo**: `README.md` (links-only catalog overview), `CONVERSATION.md`, `HANDOFF.md` (this file), `.gitignore`, `scripts/build_catalog.mjs`, `salvage-union-mechs/HANDOFF.md`, and `salvage-union-mechs/site/` (53-chassis viewer: `index.html`, `app.js`, `data.js`, `mech.js`, `style.css`). Commit `7c6dd66` (Dec 30) added the 53-chassis files.
- **Not in the repo**: Salvage Union art (51 illustrations in `salvage-union-mechs/art/*.webp` and 5 contact sheets in `art/sheets/`), the Salvage Union ZIP, the sci-fi viewer/data/exports and ZIP, and the plate JPGs. Use the links above or the workspace.
- Note: `salvage-union-mechs/HANDOFF.md` now matches the verified 51-chassis live site/ZIP and the current `salvage-union-mechs/` layout. It also covers the separate 53-chassis source.

## Workspace Files

Workspace root: `/workspace/chats/5b82d81f78d2af66d231e644/` (branch `freebuff/5b82d81f78d2af66d231e644`).

- **Sci-Fi (root)**: `index.html`, `styles.css`, `app.js`, `README.md`, `CATALOG.md`, `CONVERSATION.md`, `data/` (45 parts + exports), `scripts/build_catalog.mjs`, `assets/images/P01.jpg` … `P33.jpg`, `deploy/`, `dist/sci-fi-frontier-catalog.zip`, `files/sci-fi-frontier-catalog.zip`.
- **Salvage Union (`salvage-union-mechs/`)**: `site/index.html`, `site/app.js`, `site/data.js`, `site/mech.js`, `site/style.css` (53 chassis), `HANDOFF.md` (updated Dec 31: live 51-chassis site/ZIP and 53-chassis source), `build_data.py`, `art/*.webp` (51), `art/sheets/sheet1-5.png`.

## Conversation History

1. Built the 33-plate sci-fi catalog (prompts, must-have details, palette, avoid lists, tags).
2. Expanded to 660 entries (v1.2) with 400 extrapolated assets.
3. Added the viewer (search, filter, Markdown/JSON exports).
4. Packaged the catalog as a ZIP with a top-level folder.
5. Built the Salvage Union chassis viewer (51 chassis, procedural three.js models).
6. Added Strider and Raptor (51 → 53 chassis) and the gunpod gear component.
7. Committed the 53-chassis site files, docs and handoff to GitHub (commit `7c6dd66`, Dec 30).
8. Published the catalog as a public preview site so the ZIP is visible; added ZIP links.
9. Rebuilt the public ZIP without the missing-ZIP link inside and redeployed the preview (Dec 31 00:09 UTC).
10. Published the production site (Dec 31 00:12 UTC) and updated this handoff; checked all resource links.
11. Corrected `salvage-union-mechs/HANDOFF.md` on GitHub to match the verified 51-chassis ZIP and the current layout (Dec 31).

---

🤖 Generated with Freebuff
Co-Authored-By: Freebuff <noreply@freebuff.com>
