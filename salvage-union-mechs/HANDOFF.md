# Handoff — Salvage Union Chassis 3D viewer

Updated: December 31, 2026

The live public site and ZIP now hold **53 chassis**: 48 mechs in the main grid, plus 5 non-mech support units off to the side. On December 31, 2026, the 38 original models that had not been checked by eye were reviewed against the official art: 32 were fixed and 6 were left unchanged. The workspace, GitHub source, preview and production use the reviewed 53-chassis files. The older `https://salvage-union-mechs-41c7cb-preview.freebuff.site/` site still serves the earlier 51-chassis copy. That old site is not on this Freebuff account and was not changed.

## 1. Current layout

Workspace root: `/workspace/chats/5b82d81f78d2af66d231e644/` (branch `freebuff/5b82d81f78d2af66d231e644`).

The project folder is `salvage-union-mechs/` inside that workspace root:

```
salvage-union-mechs/
  HANDOFF.md              this file
  build_data.py           builds the original 51 records in data.js from SRD API data
  site/
    index.html            53-chassis page ("All 53 chassis")
    app.js                gallery (48 mechs + 5 support units in a side annex), focus view, info panel, single .glb export, zip download
    data.js               53 chassis records
    mech.js               all model code, including Strider, Raptor and gunpod
    style.css             styling
  art/
    <slug>.webp           51 official illustrations
    strider.jpg           local illustration for Strider (new)
    raptor.jpg            local illustration for Raptor (new)
    sheets/
      sheet1.png … sheet5.png   contact sheets of the art
  deploy/
    manifest.json         Sites deploy manifest
    worker.js             static asset worker
    site-id.txt           site id 91199947-8e73-4b3f-884a-327c5d36a298
    public/               deploy bundle: site files, HANDOFF.md, build_data.py, art/, files/zip
```

In the GitHub repo, this project is `salvage-union-mechs/`:

- `salvage-union-mechs/HANDOFF.md` — this file.
- `salvage-union-mechs/site/` — the 53-chassis source: `index.html`, `app.js`, `data.js`, `mech.js`, `style.css`.
- `salvage-union-mechs/build_data.py` — builder for the original 51 records.
- `salvage-union-mechs/deploy/` — Sites manifest, worker and site id.

The repo does not hold `art/`, `deploy/public/`, or the ZIP. Those are in the workspace or at the live links below.

The old workspace `/workspace/chats/62b283d4aa459d893f12f156`, and its `site/`, `art/`, `shots/`, `site-id.txt`, `deploy.json`, `sites-worker.js`, and `public/` paths, are not the current layout. This workspace has no `shots/` folder.

## 2. Conversation

- The user asked for a browser 3D viewer of all 51 Salvage Union chassis, based on the official illustrations.
- The viewer is a plain web page with no build step and no packages. Each model is generated in code from a hand-written profile for that chassis. The page loads three.js from unpkg.
- The user later asked for better proportions, more armour detail and more distinct silhouettes per maker. This was done in `mech.js`.
- The user then asked for more layered plating, panel seams and mechanical parts on all models, mostly torsos and shoulders. Fixed parts are merged per material to keep the page light.
- On December 29, 2026, a "Download all as .zip" button was added to the chassis list. It packs all `.glb` models into one browser-made zip named `salvage-union-chassis-glb.zip`.
- On December 29, 2026, the 51-chassis project was published as a public static site on Freebuff Sites. See section 3.
- On December 30, 2026, Strider and Raptor were added to the source (`data.js`, `mech.js`, `index.html`) with a reusable `gunpod` gear function, for 53 chassis total. See section 5.
- On December 31, 2026, the 53-chassis copy was deployed to a new preview and production site and published. See section 3.
- On December 31, 2026, the 38 original models not yet checked by eye were reviewed against `art/`; 32 were corrected and 6 were left unchanged. See section 5.

## 3. Public links (live 53-chassis site)

- **Production (stable public link)**: https://salvage-union-chassis-3d-p56rpu.freebuff.site/
- **Preview**: https://salvage-union-chassis-3d-p56rpu-preview.freebuff.site/ — same 53-chassis files as production.
- **Handoff note served by production**: https://salvage-union-chassis-3d-p56rpu.freebuff.site/HANDOFF.md
- **Everything in one ZIP (53 chassis)**: https://salvage-union-chassis-3d-p56rpu.freebuff.site/files/salvage-union-mechs-handoff.zip
  - About 12.5 MB; 63 entries; `testzip()` passes. Rebuilt after the model review.
  - Top-level entries: `HANDOFF.md`, `art/`, `build_data.py`, `site/`.
  - Its `site/index.html` says "All 53 chassis"; its `site/data.js` has Strider and Raptor; its `site/mech.js` has the gunpod code.
- Model code: https://salvage-union-chassis-3d-p56rpu.freebuff.site/mech.js
- Viewer code: https://salvage-union-chassis-3d-p56rpu.freebuff.site/app.js
- Chassis data: https://salvage-union-chassis-3d-p56rpu.freebuff.site/data.js
- Styles: https://salvage-union-chassis-3d-p56rpu.freebuff.site/style.css
- Page: https://salvage-union-chassis-3d-p56rpu.freebuff.site/index.html
- Data builder script: https://salvage-union-chassis-3d-p56rpu.freebuff.site/build_data.py
- Official illustration for one chassis: `https://salvage-union-chassis-3d-p56rpu.freebuff.site/art/<slug>.webp` (for example https://salvage-union-chassis-3d-p56rpu.freebuff.site/art/mule.webp)
- Art contact sheets: `https://salvage-union-chassis-3d-p56rpu.freebuff.site/art/sheets/sheet1.png` to `sheet5.png`

Only the new site is controlled by this workspace. The old 51-chassis preview at https://salvage-union-mechs-41c7cb-preview.freebuff.site/ is still online, but it is not on this Freebuff account and its files and ZIP were not changed. The older `https://salvage-union-g5m0ei.freebuff.site` and `https://salvage-union-g5m0ei-preview.freebuff.site` URLs serve a different app ("Salvage Union — Play Table"), not this 3D viewer.

Checks on December 31, 2026: production is published (`published: true`); preview and production `/` 200 (2,104 bytes, "All 53 chassis"); `/data.js` 200 (52,985 bytes; Strider and Raptor present); `/mech.js` 200 (116,825 bytes; gunpod and review fixes present); `/files/salvage-union-mechs-handoff.zip` 200, `application/zip`, 63 entries, `testzip()` passes; all 56 art files return 200; repo site files match the deployed bundle byte for byte. In the browser, all 53 sidebar entries were clicked on the preview after the review: every model switched with 0 page errors.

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
- `salvage-union-mechs/deploy/` — Sites manifest, worker, site id and `public/` bundle. The manifest, worker and site id are in the repo; the `public/` bundle (site files, this handoff, `build_data.py`, `art/` and the ZIP) is local only.

Run the 53-chassis source locally:

```
cd /workspace/chats/5b82d81f78d2af66d231e644/salvage-union-mechs/site
python3 -m http.server 3000 --bind 0.0.0.0
```

Then open `http://localhost:3000/`. The page needs internet access to load three.js from unpkg.

To redeploy: copy changed site files or this handoff into `salvage-union-mechs/deploy/public/`, rebuild `deploy/public/files/salvage-union-mechs-handoff.zip`, then deploy `salvage-union-mechs/deploy/manifest.json` with Freebuff Sites and publish it.

## 5. 53-chassis changes (December 30–31, 2026)

- `site/data.js` — now 53 records. `strider` and `raptor` are appended after `gatecrasher`; both have source "Constructor Humanoid Series".
- `site/mech.js` — now has `SPEC.strider` (rig `quad`, body `tower`, head `cab`, arms `none`, gear `cannon` + `missiles`, `heavy`) and `SPEC.raptor` (rig `reverse`, body `wedge`, head `cab`, arms `none`, gear `gunpod`, `sleek`), plus the `gunpod(g, H, M, b)` gear function.
- `site/app.js` — full viewer code, now with the non-mech split (23,863 bytes).
- `site/index.html` — subtitle says "All 53 chassis".
- Strider and Raptor now have local illustrations in `art/` (strider.jpg, raptor.jpg). The info panel uses these local files instead of the external CDN for these two chassis.
- The 53-chassis copy was deployed and checked in a browser on December 31, 2026: the list has 53 items, Strider and Raptor appear, and both focus views open with their data.
- **December 31, 2026 — non-mech split**: the main gallery grid now holds the 48 mechs (8 columns × 6 rows). Five non-mech support units sit in a separate column to the right, with a floor sign `SUPPORT · NOT MECHS`: **Mazona** (hover delivery drone), **Spectrum** (mobile data centre), **Carrier** (mobile mech carrier / support crawler), **Iron Wyrm** (tunnelling machine) and **Kelpie** (aquatic harvester pod). The sidebar groups them under `Mechs 48` and `Support · not mechs 5`. Search and tech filters still apply to both groups. The page subtitle is "All 53 chassis: 48 mechs, plus 5 non-mech support units set to the side."
- After the non-mech split, a browser check on the preview shows the sidebar groups `Mechs 48` and `Support · not mechs 5`, all five support entries, and the side annex sign in the 3D gallery.
- **December 31, 2026 — model review against the official art**: all 38 original models that had not been checked by eye were rendered and compared side by side with `art/`. 32 were fixed: Spectrum (biped to 4-leg tower), Thresher (hunched brute claw rig), Gopher (thin armless to biped with arms), Hussar (bulk/legs), Jackhammer (tracked rig with large drill + crane), Kraken (egg pod with discs, tank and hook), Magpie (taller reverse rig), Mirrorball (saucer to biped with two large front discs), Atlas (longer quad legs), Brawler (added cannon), Little Sestra (thin armless to biped with drone and rifle), Mantis (slimmer reverse rig with cannon arms), Terra (quad legs, tank, farm tool, pod), Aegis (two large forward-facing shields), Consul (tall banner on a pole), Drop Bear (hover to reverse biped with turbines, jet and wing), Neura-Phage (wide crystal build to tall gothic rifle biped), Leviathan (quad legs and cannon), Fleshripper (knuckle rig to reverse beast with claws), Stormterror (added tentacle and wings), Cranium Bio-Mech (claw arms and spines), Scuttler (purple/green palette), Kelpie (saucer to spider pod with tendrils), Pioneer (wheel rig to 6-leg crawler with cannon and rifle), Parasite (taller beast rig), X0315 (dark blue-grey palette, dome head, tendril arms), Wader (biped to 4 long stilt legs), Stolas (tall clawed biped), Agares and Black Dragon (quad to biped), Gatecrasher (quad crawler with large drill), and Vorpal (large diagonal railgun across the body).
  - Shared gear fixes: `disc` now draws both discs and faces them forward; `drillBig` is a larger angled drill offset to the side; `railgun` is rebuilt as a diagonal body-length gun; `banner` is added for Consul; `traits()` now allows a per-model palette override so Scuttler and X0315 can match their art.
  - The shared `drillBig` change also gives Iron Wyrm a larger side drill; its spec was not changed.
  - Left unchanged after review: Mazona, Solo, Eidolon, Impaler, Big Brother and Cerberus. Strider and Raptor were checked to render without errors; they now have local illustrations.

## 6. Task list and gaps

- Done: 51 chassis as 3D models, gallery view, focus view, info panel, single `.glb` download, and one zip with all 51 `.glb` files.
- Done: extra armour detail on all torsos, shoulders, arms and legs.
- Done: Strider (quad rig, tower body, cab head, cannon + missiles) and Raptor (reverse rig, wedge body, cab head, gunpod), plus the `gunpod` gear function, in the 53-chassis source.
- Done: 53-chassis viewer, handoff and ZIP deployed to preview and production (December 31, 2026).
- Done: review of the 38 original models that had not been checked by eye against `art/`; 32 were fixed and 6 were left unchanged (December 31, 2026).
- Done: Strider and Raptor now have local illustrations (strider.jpg, raptor.jpg in art/), so their info-panel images no longer return 404.
- Open: the full "Download all as .zip" model export for all 53 models was not run to the end in a browser on the deployed site.
- Open: the models were checked in the browser viewer only, not opened in a separate 3D program.

## 7. Testing notes

- Check the syntax of `mech.js`, `app.js` or `data.js` with `node --input-type=module --check < <file>`. All three pass on December 30–31, 2026.
- In a browser, import `mech.js` again with a fresh query string to build all 53 models and check `errs`. The December 30 source handoff reports all 53 models build with no errors (three.js 0.160.0; checked again with three.js 0.186.0). The December 31 browser check opened the Strider and Raptor focus views with no script errors.
- `mergeStatic(g, spinners)` merges fixed parts per material. Keep animated parts (spinners, pulsing crystals, drone pods) out of the merge.
- The zip writer is inside `app.js` (`crc32`, `makeZip`, `downloadAll`). It stores files without compression.
- A full zip run in the slow test browser took about 5 minutes and gave a 70.6 MB zip with 51 valid `.glb` entries. That run was before Strider and Raptor were added.
- What was checked: the 53-chassis production site is published; preview and production pages load "All 53 chassis"; the browser list shows 53 items, including Strider and Raptor, split into `Mechs 48` and `Support · not mechs 5`; the five non-mech units sit in the side annex; both focus views open; all 53 sidebar entries were clicked on the preview after the review and every model switched with 0 page errors; the 32 fixed models were viewed against `art/` in comparison sheets; the live 53-chassis ZIP returns 200 and has 63 entries with `testzip()` passing; its `site/index.html` says "All 53 chassis" and its `site/data.js` has Strider and Raptor.
- What was not checked: the all-models `.glb` zip export for 53 models was not run in a browser on the new site. The models were not opened in a separate 3D program. Strider and Raptor now have local illustrations. The 13 models checked earlier were not re-reviewed against the art; Iron Wyrm gained the shared larger drill.

## 8. Rights

The official illustrations belong to Leyline Press. Credits are in the page footer. Ask Leyline Press before publishing the site with the art.
