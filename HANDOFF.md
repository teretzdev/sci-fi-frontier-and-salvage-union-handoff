# Sci-Fi Frontier Catalog + Salvage Union Mechs — Handoff

Date: December 29, 2026 (updated December 31, 2026)

## Resource links

| Resource | Link | Notes |
| --- | --- | --- |
| **Sci-Fi Catalog — production (stable link)** | https://sci-fi-frontier-catalog-5hh7d3.freebuff.site | Viewer + ZIP on one host; published 2026-12-31 00:12 UTC |
| **Sci-Fi Catalog — ZIP** | https://sci-fi-frontier-catalog-5hh7d3.freebuff.site/files/sci-fi-frontier-catalog.zip | 986,383 bytes; 54 files; sha256 `1c4942a6f02e9205fe559611c8c56424159355cc886259495a97f521d38211d3` |
| Sci-Fi Catalog — preview | https://sci-fi-frontier-catalog-5hh7d3-preview.freebuff.site | Same files as production |
| **GitHub handoff repo** | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff | Public; docs, build script, Salvage Union 53-chassis site files, deploy config |
| Repo ZIP download | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/archive/refs/heads/main.zip | Whole repo (source and docs; no art, no catalog data) |
| This handoff on GitHub | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/blob/main/HANDOFF.md | Same text as this file |
| Sci-Fi Catalog — live files | https://sci-fi-frontier-catalog-5hh7d3.freebuff.site/CATALOG.md | Also `/data/catalog.json`, `/data/catalog.js`, `/scripts/build_catalog.mjs`, `/README.md` |
| **Salvage Union 3D viewer — production (53 chassis)** | https://salvage-union-chassis-3d-p56rpu.freebuff.site/ | Published 2026-12-31 01:33 UTC; 53-chassis state |
| Salvage Union 3D viewer — preview (53 chassis) | https://salvage-union-chassis-3d-p56rpu-preview.freebuff.site/ | Same files as production |
| Salvage Union handoff note (live) | https://salvage-union-chassis-3d-p56rpu.freebuff.site/HANDOFF.md | Updated 53-chassis note with the non-mech split |
| **Salvage Union ZIP (live, 53 chassis)** | https://salvage-union-chassis-3d-p56rpu.freebuff.site/files/salvage-union-mechs-handoff.zip | 12,541,646 bytes; 63 entries; sha256 `505939c3e8c3e808bf98615c8f9c6e76b36c346eb37b28ede3182a8fb7eb9575`; 53-chassis viewer, code, art, docs (48 mechs + 5 support units) |
| Salvage Union 53-chassis source (repo) | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/tree/main/salvage-union-mechs/site | Matches production; Strider, Raptor and gunpod are in these files |
| Salvage Union deploy config (repo) | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/tree/main/salvage-union-mechs/deploy | Sites manifest, worker, site id |
| Salvage Union data builder (repo) | https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff/blob/main/salvage-union-mechs/build_data.py | Original 51-record builder |
| Old Salvage Union preview (still 51 chassis) | https://salvage-union-mechs-41c7cb-preview.freebuff.site/ | Not on this account; not changed |
| Source gallery | https://syntystore.com/products/polygon-sci-fi-frontier | Catalog source; curl check got HTTP 429 (rate limit) |

Links checked with curl on 2026-12-31: all listed HTTP 200 except the Synty Store page (HTTP 429, rate limit). All 56 Salvage Union art files return 200; all key Sci-Fi Catalog files return 200; the new Salvage Union production site is published; the old preview still serves the 51-chassis copy. The older `salvage-union-g5m0ei.freebuff.site` and `salvage-union-g5m0ei-preview.freebuff.site` URLs serve a different app ("Salvage Union — Play Table"), not the 3D viewer.

## Summary

1. **Sci-Fi Frontier Regeneration Catalog** — static viewer plus Markdown and JSON exports for the 33 plates on the Synty Store page for POLYGON Sci-Fi Frontier. Grew to 660 entries (33 plates + 627 assets) at v1.2, with 400 extrapolated assets beyond the 33 plates.
2. **Salvage Union Chassis 3D Viewer** — no-build-step three.js viewer with procedural models. Grew from 51 to 53 chassis by adding Strider (4-legged walker), Raptor (chicken-legged runner with gunpod) and a reusable gunpod gear component. The gallery shows 48 mechs in the main grid and 5 non-mech support units (Mazona, Spectrum, Carrier, Iron Wyrm, Kelpie) off to the side.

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

- **Live production (53 chassis)**: https://salvage-union-chassis-3d-p56rpu.freebuff.site/ — published Dec 31 01:33 UTC; site id `91199947-8e73-4b3f-884a-327c5d36a298` in `salvage-union-mechs/deploy/site-id.txt`. Also serves the updated `/HANDOFF.md`, `build_data.py`, `art/`, and the 53-chassis ZIP (12,541,646 bytes, 63 entries, sha256 `505939c3e8c3e808bf98615c8f9c6e76b36c346eb37b28ede3182a8fb7eb9575`, `testzip()` OK; its `site/index.html` says "All 53 chassis"; `site/data.js` has Strider/Raptor).
- **Preview (53 chassis)**: https://salvage-union-chassis-3d-p56rpu-preview.freebuff.site/ — same files as production.
- **53-chassis source**: in the GitHub repo `salvage-union-mechs/site/` (`index.html` says "All 53 chassis"; `data.js` has 53 records) and in the local workspace `salvage-union-mechs/site/`. Files: `index.html`, `app.js`, `data.js`, `mech.js`, `style.css`.
- **New models (Dec 30)**: **Strider** — quad rig, tower body, cab head, no arms, gear cannon + missiles, heavy, height 3.17; **Raptor** — reverse rig, wedge body, cab head, no arms, gear gunpod, sleek, height 3.07. Both source "Constructor Humanoid Series". **gunpod** — new reusable gear function hung under the body.
- **Non-mech split (Dec 31)**: the main gallery grid holds 48 mechs (8 columns × 6 rows). Five non-mech support units sit in a separate column to the right with a floor sign `SUPPORT · NOT MECHS`: **Mazona** (hover drone), **Spectrum** (mobile data centre), **Carrier** (mobile mech carrier), **Iron Wyrm** (tunnelling machine), **Kelpie** (aquatic pod). The sidebar groups `Mechs 48` and `Support · not mechs 5`; search and tech filters apply to both groups.
- **Component library**: gear (rifle, sword, cannon, missiles, hammer, saw, drill, gunpod); rigs (biped, reverse, quad, spider, tank, hover, walker); bodies (box, dome, wedge, tower, slab, pod); heads (cab, bubble, visor, turret, sensor, none); arms (none, fists, claws, blades, guns, manipulators).
- **Deploy**: bundle is `salvage-union-mechs/deploy/` (`manifest.json`, `worker.js`, `site-id.txt`, `public/`). To redeploy, copy changed site/handoff files into `public/`, rebuild `public/files/salvage-union-mechs-handoff.zip`, deploy `manifest.json`, and publish.
- **Run**: open the live viewer (needs internet for three.js from unpkg), or serve `salvage-union-mechs/site/` with `python3 -m http.server 8000` for the 53-chassis copy. The viewer exports single `.glb` files and "Download all as .zip" (uncompressed).
- **Checks (Dec 31)**: production `published: true`; preview and production `/` 200 (2,104 bytes, "All 53 chassis"); the browser list shows 53 items, including Strider and Raptor, split into `Mechs 48` and `Support · not mechs 5`; all five support units sit in the side annex; both focus views open; `/data.js` 200 (52,985 bytes; Strider/Raptor present); `/mech.js` 200 (113,751 bytes; gunpod present); ZIP 200, 12,541,646 bytes, 63 entries, sha256 matches, `testzip()` OK, 53-chassis page/data inside; all 56 art files 200. All 53 models build with 0 errors (three.js 0.160.0; repo note adds a 0.186.0 check); `node --input-type=module --check` passes on `mech.js`, `app.js`, `data.js`; one Colossus `.glb` export read back valid.
- **Old 51-chassis preview**: https://salvage-union-mechs-41c7cb-preview.freebuff.site/ still serves the old 51-chassis viewer, older `/HANDOFF.md`, and old 51-chassis ZIP (12,538,332 bytes, 63 entries). It is not on this Freebuff account, so it was not changed. The older `salvage-union-g5m0ei.freebuff.site` and `salvage-union-g5m0ei-preview.freebuff.site` URLs serve a different app ("Salvage Union — Play Table").
- **Open gaps**: Strider and Raptor have no official art yet (the remote info panel image returns 404 until art is added). Only 13 of the original 51 models were checked by eye; the other 38 and the new models were checked to build/export only. The all-models zip run (51 `.glb` entries) and Colossus export test predate Strider/Raptor. The 53-model all-models `.glb` zip export was not run to the end in a browser on the new site.
- **Rights**: the official illustrations belong to Leyline Press; credits are in the page footer. Ask Leyline Press before publishing the site with the art.

## GitHub Repository (public)

- **Repo**: https://github.com/teretzdev/sci-fi-frontier-and-salvage-union-handoff — account `teretzdev` (`github_unbled-torpid`), branch `main`.
- **In the repo**: `README.md` (links-only catalog overview), `CONVERSATION.md`, `HANDOFF.md` (this file), `.gitignore`, `scripts/build_catalog.mjs`, `salvage-union-mechs/HANDOFF.md`, `salvage-union-mechs/build_data.py`, `salvage-union-mechs/deploy/` (`manifest.json`, `worker.js`, `site-id.txt`), and `salvage-union-mechs/site/` (53-chassis viewer: `index.html`, `app.js`, `data.js`, `mech.js`, `style.css`). Commits through Dec 31 hold the current source and docs.
- **Large public packages (served by the live sites, not duplicated in the repo)**: Salvage Union art (51 illustrations and 5 contact sheets), the Salvage Union ZIP, and the Sci-Fi Catalog viewer, data, exports and ZIP. All are public at the links above.
- **Not public by design**: the 33 Sci-Fi plate JPGs (`assets/images/P01.jpg` … `P33.jpg`) stay local only until Synty Studios agrees; the public catalog links to the original CDN images.
- Note: `salvage-union-mechs/HANDOFF.md` matches the published 53-chassis production site and ZIP, and the current `salvage-union-mechs/` layout. The repo site files match the deployed bundle byte for byte.

## Workspace Files

Workspace root: `/workspace/chats/5b82d81f78d2af66d231e644/` (branch `freebuff/5b82d81f78d2af66d231e644`).

- **Sci-Fi (root)**: `index.html`, `styles.css`, `app.js`, `README.md`, `CATALOG.md`, `CONVERSATION.md`, `data/` (45 parts + exports), `scripts/build_catalog.mjs`, `assets/images/P01.jpg` … `P33.jpg`, `deploy/`, `dist/sci-fi-frontier-catalog.zip`, `files/sci-fi-frontier-catalog.zip`.
- **Salvage Union (`salvage-union-mechs/`)**: `site/index.html`, `site/app.js`, `site/data.js`, `site/mech.js`, `site/style.css` (53 chassis), `HANDOFF.md` (updated Dec 31: live 53-chassis site/ZIP), `build_data.py`, `art/*.webp` (51), `art/sheets/sheet1-5.png`, `deploy/` (manifest, worker, site id, public bundle and ZIP).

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
12. Published the 53-chassis Salvage Union viewer and ZIP on a new production site (Dec 31 01:33 UTC); updated both handoffs.
13. Verified all public resources return 200 (sites, 56 art files, ZIPs); committed `build_data.py` and Salvage Union deploy config, removed an Actions workflow that could not run, and refreshed this handoff (Dec 31).
14. Split non-mech units out of the main gallery: 48 mechs stay in the main grid, and 5 support units (Mazona, Spectrum, Carrier, Iron Wyrm, Kelpie) sit in a side annex and a separate sidebar group (Dec 31).

---

🤖 Generated with Freebuff
Co-Authored-By: Freebuff <noreply@freebuff.com>
