# Handoff — Salvage Union Chassis 3D viewer

Updated: December 31, 2026

The live public site and ZIP hold **51 chassis**. The workspace and GitHub source hold **53 chassis** (Strider and Raptor were added on December 30). The 53-chassis copy is not deployed.

## 1. Current layout

Workspace root: `/workspace/chats/5b82d81f78d2af66d231e644/` (branch `freebuff/5b82d81f78d2af66d231e644`).

The project folder is `salvage-union-mechs/` inside that workspace root:

```
salvage-union-mechs/
  HANDOFF.md              this file
  build_data.py           builds the original 51 records in data.js from SRD API data
  site/
    index.html            53-chassis page ("All 53 chassis")
    app.js                gallery, focus view, info panel, single .glb export, zip download
    data.js               53 chassis records
    mech.js               all model code, including Strider, Raptor and gunpod
    style.css             styling
  art/
    <slug>.webp           51 official illustrations (no art for Strider or Raptor)
    sheets/
      sheet1.png … sheet5.png   contact sheets of the art
```

In the GitHub repo, this project is `salvage-union-mechs/`:

- `salvage-union-mechs/HANDOFF.md` — this file.
- `salvage-union-mechs/site/` — the 53-chassis source: `index.html`, `app.js`, `data.js`, `mech.js`, `style.css`.

The repo does not hold `art/`, `build_data.py`, or the ZIP. Those are in the workspace or at the live links below.

The old workspace `/workspace/chats/62b283d4aa459d893f12f156`, and its `site/`, `art/`, `shots/`, `site-id.txt`, `deploy.json`, `sites-worker.js`, and `public/` paths, are not the current layout. This workspace has no `shots/` folder and no local deploy files for this site.

## 2. Conversation

- The user asked for a browser 3D viewer of all 51 Salvage Union chassis, based on the official illustrations.
- The viewer is a plain web page with no build step and no packages. Each model is generated in code from a hand-written profile for that chassis. The page loads three.js from unpkg.
- The user later asked for better proportions, more armour detail and more distinct silhouettes per maker. This was done in `mech.js`.
- The user then asked for more layered plating, panel seams and mechanical parts on all models, mostly torsos and shoulders. Fixed parts are merged per material to keep the page light.
- On December 29, 2026, a "Download all as .zip" button was added to the chassis list. It packs all `.glb` models into one browser-made zip named `salvage-union-chassis-glb.zip`.
- On December 29, 2026, the 51-chassis project was published as a public static site on Freebuff Sites. See section 3.
- On December 30, 2026, Strider and Raptor were added to the source (`data.js`, `mech.js`, `index.html`) with a reusable `gunpod` gear function, for 53 chassis total. See section 5.

## 3. Public links (live 51-chassis site)

The live site still serves the earlier **51-chassis** copy. This includes the ZIP. The 53-chassis source is not deployed.

- Viewer (open in a browser): https://salvage-union-mechs-41c7cb-preview.freebuff.site/
- Handoff note served by the live site: https://salvage-union-mechs-41c7cb-preview.freebuff.site/HANDOFF.md — the older 51-chassis note inside the live ZIP (6,517 bytes). This repo copy is the corrected version.
- Everything in one ZIP (51 chassis): https://salvage-union-mechs-41c7cb-preview.freebuff.site/files/salvage-union-mechs-handoff.zip
  - Size: 12,538,332 bytes (about 12 MB).
  - SHA-256: `0ca39ff4126f167c0e4063243f0c62de757b430d6fe66faeec28ada8a7d49051`
  - 63 entries; `testzip()` passes.
  - Top-level entries: `HANDOFF.md`, `art/`, `build_data.py`, `site/`.
  - Its `site/index.html` says "All 51 chassis", and its `site/data.js` has no Strider or Raptor.
- Model code: https://salvage-union-mechs-41c7cb-preview.freebuff.site/mech.js
- Viewer code: https://salvage-union-mechs-41c7cb-preview.freebuff.site/app.js
- Chassis data: https://salvage-union-mechs-41c7cb-preview.freebuff.site/data.js
- Styles: https://salvage-union-mechs-41c7cb-preview.freebuff.site/style.css
- Page: https://salvage-union-mechs-41c7cb-preview.freebuff.site/index.html
- Data builder script: https://salvage-union-mechs-41c7cb-preview.freebuff.site/build_data.py
- Official illustration for one chassis: `https://salvage-union-mechs-41c7cb-preview.freebuff.site/art/<slug>.webp` (for example https://salvage-union-mechs-41c7cb-preview.freebuff.site/art/mule.webp)
- Art contact sheets: `https://salvage-union-mechs-41c7cb-preview.freebuff.site/art/sheets/sheet1.png` to `sheet5.png`

Only the preview site is published. `https://salvage-union-mechs-41c7cb.freebuff.site/` returns HTTP 404 (checked December 31, 2026). The older `https://salvage-union-g5m0ei.freebuff.site` and `https://salvage-union-g5m0ei-preview.freebuff.site` URLs now serve a different app ("Salvage Union — Play Table"), not this 3D viewer.

Checks on December 31, 2026: live viewer 200; live `/HANDOFF.md` 200 (6,517 bytes); live ZIP 200, `application/zip`, 12,538,332 bytes, sha256 matches; `/art/mule.webp` 200.

## 4. Resources and local run

Workspace files:

- `salvage-union-mechs/site/index.html` — 53-chassis page and import map (three.js 0.160.0 from unpkg).
- `salvage-union-mechs/site/app.js` — gallery, focus view, info panel, single `.glb` export, zip download.
- `salvage-union-mechs/site/mech.js` — all model code: helpers, torso builders, shoulders, arms, legs, rigs, materials, gear functions (including `gunpod`), `buildMech()`.
- `salvage-union-mechs/site/data.js` — the 53 chassis records (name, slug, stats, ability, source).
- `salvage-union-mechs/site/style.css` — styling.
- `salvage-union-mechs/art/` — 51 official illustrations, one per original chassis, named `<slug>.webp`.
- `salvage-union-mechs/art/sheets/sheet1.png` to `sheet5.png` — contact sheets of the art.
- `salvage-union-mechs/build_data.py` — script that made the original 51 records in `data.js` from the SRD API data. It reads `/tmp/chassis.json`, which is not kept. Strider and Raptor were added by hand.

Run the 53-chassis source locally:

```
cd /workspace/chats/5b82d81f78d2af66d231e644/salvage-union-mechs/site
python3 -m http.server 3000 --bind 0.0.0.0
```

Then open `http://localhost:3000/`. The page needs internet access to load three.js from unpkg.

## 5. 53-chassis changes (December 30, 2026)

- `site/data.js` — now 53 records. `strider` and `raptor` are appended after `gatecrasher`; both have source "Constructor Humanoid Series".
- `site/mech.js` — now has `SPEC.strider` (rig `quad`, body `tower`, head `cab`, arms `none`, gear `cannon` + `missiles`, `heavy`) and `SPEC.raptor` (rig `reverse`, body `wedge`, head `cab`, arms `none`, gear `gunpod`, `sleek`), plus the `gunpod(g, H, M, b)` gear function.
- `site/app.js` — full viewer code. Same full file as the 51-chassis copy (21,628 bytes).
- `site/index.html` — subtitle says "All 53 chassis".
- No illustration was added for Strider or Raptor. Their info panel image is broken until art is added.
- The 53-chassis page and its all-models zip were not run in a browser in the December 30 pass. Models were checked to build and export only.

## 6. Task list and gaps

- Done: 51 live chassis as 3D models, gallery view, focus view, info panel, single `.glb` download, and one zip with all 51 `.glb` files.
- Done: extra armour detail on all torsos, shoulders, arms and legs.
- Done: Strider (quad rig, tower body, cab head, cannon + missiles) and Raptor (reverse rig, wedge body, cab head, gunpod), plus the `gunpod` gear function, in the 53-chassis source.
- Open: only 13 of the original 51 models were checked up close (Colossus, Bobcat, Trooper, Mule, Forge, Scrapper, Paladin, Ravager, Photon, Shaitan, Goliath, Carrier, Iron Wyrm). The other 38 and the two new models were checked to build and export, not by eye.
- Open: Strider and Raptor have no official illustration yet.
- Open: the 53-chassis version is not deployed. Deploy it only after the user asks.
- Suggested next task: review the models up close against `art/`, and fix any weak spots.

## 7. Testing notes

- Check the syntax of `mech.js`, `app.js` or `data.js` with `node --input-type=module --check < <file>`. All three pass on December 30–31, 2026.
- In a browser, import `mech.js` again with a fresh query string to build all 53 models and check `errs`. The December 30 source handoff reports all 53 models build with no errors (three.js 0.160.0; checked again with three.js 0.186.0).
- `mergeStatic(g, spinners)` merges fixed parts per material. Keep animated parts (spinners, pulsing crystals, drone pods) out of the merge.
- The zip writer is inside `app.js` (`crc32`, `makeZip`, `downloadAll`). It stores files without compression.
- A full zip run in the slow test browser took about 5 minutes and gave a 70.6 MB zip with 51 valid `.glb` entries. That run was before Strider and Raptor were added.
- What was checked: all 53 source models build with no errors; the source gallery lists all 53; a single Colossus `.glb` exported and read back valid; the earlier zip download ran to the end and held 51 different `.glb` files, each with the correct `glTF` version 2 header. The live 51-chassis ZIP was checked again on December 31, 2026 (63 entries, `testzip()` passes, 51-chassis page and data).
- What was not checked: the 53-chassis page and its all-models zip download were not run in a browser in the December 30 pass. The models were not opened in a separate 3D program. 38 of the original 51 models and the two new models were not reviewed by eye.

## 8. Rights

The official illustrations belong to Leyline Press. Credits are in the page footer. Ask Leyline Press before publishing the site with the art.
