# PROTECTO! – The Risk Adventure · Poster & Visual Asset Pack

Prepared 5 December 2026 from the game in this repository (`index.html`, commit `c94bb80`).

## Authenticity statement

* **No AI-generated artwork is included.** Every image is either:
  * a real screenshot of the running game;
  * a real render of the game's own embedded 3D models; or
  * a layout panel built from real source code, real model data and real git history.
* **Code panels** show genuine excerpts of `index.html`, with their true line numbers.
* **No Blender screenshots are included.** None were supplied, so none were made. Panels that cover modelling say so. The models' glTF metadata names the exporter used: `glTF-Transform v4.5.1` for the characters, a custom boss build, and `procedural-platform`/`procedural-pine` for the environment.
* **No images were artificially upscaled.**
  * The logo is the game's embedded 1100×499 file. Please supply the original high-resolution artwork for large print.
  * In-game captures are 1920×1080 or 3840×2160 at native render resolution.
* **About the playthrough:**
  * Gameplay was driven by a scripted test bot using keyboard-equivalent input.
  * When it fell into a pit it was put back on the next platform. This is a test aid, not a game feature, and the count is recorded in `run2_result.json`.
  * The first capture run supplied most of the world and gameplay screenshots, but stalled at the World 5 boss because of the bot's timing.
  * A second run completed all five worlds. It supplied `08_Final_Results`, `09_Certificate` and the result numbers.

## Differences from the brief (kept faithful to the actual game)

| Brief | Actual game | What was done |
|---|---|---|
| Mak Temah | Character renamed **Mak Leha** (commit 01941dd) | Shown as Mak Leha |
| Game board, ladders and snakes | The game is a **3D platformer**: no board, ladders or snakes | `Game_Board_Modelling.png` shows the real level/platform construction (`buildLevel()`); `3D_Assets_Development.png` shows the 5 boss models |
| Mobile controller | On-screen **touch controls** on phone/tablet (plus gamepad support); not phone-as-controller | Real phone and tablet captures |
| Multiplayer up to 4 | **2–4 players taking turns on one device**. The online mode in the code is switched off in this build | Real multiplayer setup captures |
| Character showcase | 6 playable characters exist; the brief's 4 are shown | Zaraa and Haris are listed but not rendered (their models use a compression the offline renderer could not read) |
| QR code | Not generated (the tool was not available) | The URL `aemishak.github.io/PROTECTO-` is printed on the poster |

Flow screenshots are in **Bahasa Melayu** (the game default). `Main_Menu.png` in `01_HERO_VISUALS` is the English version.

## Folders

| Folder | Contents |
|---|---|
| `00_ORIGINAL_GAME_CAPTURES/` | Raw, unedited originals: screenshots, 3D model renders, embedded game art, and the JSON data used (`levels.json`, `facts.json`, `run2_result.json`, `stats.json`) |
| `01_HERO_VISUALS/` | Logo (native), Main Menu, five-world panorama (a composite of real captures), character showcase (real model renders) |
| `02_GAME_FLOW/` | The 9 flow stages |
| `03_DEVELOPMENT_EVIDENCE/` | The 8 evidence panels |
| `04_GAME_WORLDS/` | 5 world captures, 16:9, HUD hidden |
| `05_ADDITIONAL_FEATURES/` | Multiplayer, mobile, language, and the native-resolution certificate |
| `06_FINAL_POSTER/` | A1 PDF (594 × 841 mm), a preview JPG, and `source/poster.html` (the editable source: open it in Chrome and edit the text; images are in `source/img/`) |
| `07_INFOGRAPHIC_SVG/` | Flowchart, development pipeline and 17 icons as SVG |

To re-export the PDF after editing, use Chrome's Print dialog with:
* custom paper size 594 × 841 mm;
* margins set to None;
* background graphics on;
* scale 74.8%.

Note: `PROTECTO_POSTER_ASSETS.zip` contains every folder except `00_ORIGINAL_GAME_CAPTURES/` (178 MB of raw captures), which would push the archive over GitHub's 100 MB file limit. The originals are in the repository folder.
