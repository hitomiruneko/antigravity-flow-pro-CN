# Google Flow Live UI Audit Checklist

- **Last Calibrated**: `2026-12-10`
- **Latest Changelog Observed**: `12/4/2026 — Side-by-side Tools and more aspect ratios for image generation` (`https://flow.google.com/changelogs`)
- **Active Deprecations to Watch**: None observed as of `2026-12-10`.
  - *Pruned on `2026-12-10`*: `Omni 1.1 Flash`, `Veo 3.1 - Fast`, `Veo 3.1 - Quality` (retired after Dec 5, 2026), `Nano Banana Pro` (superseded by `Nano Banana 3`), and `@` picker `Avatars` tab (replaced by `Style`).

## Batched Audit Execution & Resilience Rules

To avoid single-subagent screenshot context bloat, localized double-passes, and high script retry rates:
- **Always use `?hl=en` from Round 1** on every audit route (URL-only override; never change account language settings).
- **Split into independent fresh `browser` subagents (`Model: "flash"`)**:
  - **Batch A** (Auth + Discovery): Surfaces `1` & `2` -> verify signed-in state and capture target `<projectId>`.
  - **Batch B** (Workspace & Creation): Surfaces `3`, `4`, `5` on `/project/<id>?hl=en` and `/project/<id>/character?hl=en`.
  - **Batch C** (Editor & Tools): Surfaces `6` & `7` on `/project/<id>?hl=en`, `/project/<id>/edit/<clipId>?hl=en`, `/project/<id>/tools?hl=en`, and `/project/<id>/create-tool?hl=en` (optionally split into C1/C2 if the project has rich video clips and scenes).
- **Repeat the Zero-Credit / Read-Only guardrail in every batch prompt** (never click `Start generation`, `Generate`, `Delete`, `Move to trash`, paid downloads, or save/create actions).
- **Script discipline**: Prefer `ariaSnapshot()` and single-pass DOM text extraction over fragile multi-click chains; wrap per-control probes in `try/catch` returning partial data + `missed` items; retry any single missing control at most **once**, then log `UNOBSERVED` and move on; avoid redundant screenshots.

## 7 Canonical Audit Surfaces (Strictly Read-Only, Zero Credits)

### Batch A — Auth & Global Surfaces

1. **Dashboard (`https://flow.google.com/?hl=en`)**
   - Verify canonical URL (no forced `accounts.google.com` hop when signed in; `/?pli=1` may appear immediately post-auth).
   - Verify signed-in signals: `Account details` button (avatar + `PRO`/`ULTRA` tier badge, credits, `Visible watermark` toggle), `+ New project`, `Sort projects` (`Last modified`, `Date created`, `Title (A-Z)`, `Title (Z-A)`), `/project/<id>` cards, `batchexecute` HTTP `200`.
   - Record promotional banners (as of `2026-12-10`: `Introducing Nano Banana 3`, `Meet the new image editor`, `Layer extraction and SVGs, now in Flow Tools`) and top-level nav links (`Flow Music`, `Flow TV`, Discord/Instagram/X, `Help`).
   - Harvest an existing `/project/<id>` URL for Batches B & C (prefer a project with existing videos/scenes if visible).

2. **Changelogs (`https://flow.google.com/changelogs?hl=en`)**
   - Record all entries newer than `Last Calibrated`.
   - Flag new models, UI redesigns, credit pricing changes, and deprecation announcements.

### Batch B — Workspace, Models & Ingredients (Fresh Subagent)

3. **Project Workspace (`/project/<id>?hl=en`)**
   - Top bar: `Home`, editable title, `More options for the project`, `Search`, `Filtering and sorting options` (`Type`, `Aspect ratio`, `Creation`, `Duration` `3s`–`15s`, `Resolution` `720p`/`360p`/`2k`/`1k`, `Sort`), `+` (`Add media menu`: `Upload`, `New collection`, `Create character`, `New scene`), `Settings` (`View mode` `Grid`/`Batch`, `Grid size`, hover sound/silent video/tile details/clear prompt/detect objects toggles), `More options` (`Download project`, `View all changelogs`, etc.), `Account details`.
   - Left sidebar: `All media`, `Images` / `Videos` / `Uploads` (dynamic when non-empty), `Characters`, `Scenes`, `Library` (`+ Create collection`), `Tools`, `Create tool`, `Trash`.
   - Composer & Side-by-Side `Flow Agent`: `Flow Agent` toggle (`aria-pressed`) vs. Manual Mode; resizable side-by-side `Flow Agent` panel with `Agent settings` (`Confirm before generating`: `Always`/`Never`, `Defaults`: `Nano Banana 3` / `Omni 1.2 Flash`, `Memory`: `Add new`).

4. **Generation Settings (`Settings trigger` in Manual Mode)**
   - **`Image` mode**: 14 aspect ratios (`8:1 Wide banner`, `4:1 Panoramic`, `21:9 Cinematic`, `16:9 Widescreen`, `3:2 Photo`, `4:3 TV`, `5:4 Print`, `1:1 Profile`, `1:8 Skyscraper`, `1:4 Tall banner`, `9:16 Stories`, `2:3 Poster`, `3:4 Portrait`, `4:5 Social`), Models (`Nano Banana 3`, `Nano Banana 2.1`, `Nano Banana 2 Lite`), `Image resolution` (`1k`/`2k` on `Nano Banana 3` only), `Thinking level` (`Low`/`Medium`/`High` on `Nano Banana 3` and `2.1`), output counts (`x1`–`x4`), live credit readout (`0 credits` on PRO/ULTRA).
   - **`Video` mode**: `Video type` (`Frames`, `Ingredients`), Aspect ratios (`16:9`, `9:16`), Models (`Omni 1.2 Flash`, `Veo 3.1 - Lite`, plus `Veo 3.1 - Lite [Lower Priority]` on ULTRA if present; check for any new models or `Leaving <Date>` badges), `Omni 1.2 Flash` resolutions (`360p`/`720p`) & duration slider (`3s`–`15s`, default `8s`), `Veo 3.1 - Lite` fixed `720p · 8s` (`10 credits` per `x1` on PRO), output counts (`x1`–`x4`), live credit readout.
   - Check if any dedicated Camera Control or Audio panel has been introduced.

5. **Characters & Ingredients (`/project/<id>/character?hl=en` & `+` / `@` Picker)**
   - `@` / `+` picker: `Select project`, filter tabs (`All`, `Style`, `Images`, `Videos`, `Voices`, `Characters`, `Uploads`), `Search assets`, `Sort assets` (`Recent`, `Most used`, `Newest`, `Oldest`, `Favorites`), `Upload media`, `Add to prompt`.
   - Character creator (`/project/<id>/character?hl=en`): 6 archetypes, model selector (`Nano Banana 3`, `Nano Banana 2.1`, `Nano Banana 2 Lite`), `Upload`, `Add from project`, `Done`.

### Batch C — Editor, Scenes & Tools (Fresh Subagent; Optionally Split into C1 / C2)

6. **Scenes, Clip/Image Editor (`/project/<id>/edit/<clipId>?hl=en`) & Download Submenu**
   - Image card `More options`: `Favorite`, `Animate`, `Add to prompt`, `Download`, `Copy`, `Rename`, `Set project cover`, `Move to trash`.
   - Image editor (`Image stage actions`): `Edit` (`Select`, `Crop` [`16:9 Landscape`, `9:16 Portrait`, `1:1 Square`, `Freeform`], `"What do you want to change?"`, `Nano Banana 3`) | `Animate` (`Image ingredient`, `End`, `"How should this image move?"`, `Omni 1.2 Flash`), plus `Show asset info`, `Download media`, `Hide history`, `Done editing`.
   - Video card `More options`, `Download` 4-tier submenu (`270p Animated GIF`, `720p Original size`, `1080p Upscaled`, `4K Upscaled · 50 credits`), and Video/Scene editor controls (`Save frame`, `Add clip`, `Extend`, `"Describe how to edit this video..."`, `Done editing scene`). *(Note: Retained from `2026-11-20` baseline during the `2026-12-10` audit because audited projects contained 0 generated videos/scenes under zero-credit constraints; re-verify whenever a project with generated videos is available.)*

7. **Tools (`/project/<id>/tools?hl=en`) & Create tool (`/project/<id>/create-tool?hl=en`)**
   - `Explore tools` tabs: `My Tools`, `Community`, `Templates` (42 tools across 5 sections: `Nano Banana 3 tools` [8], `Image` [8], `Video` [10], `Prompting` [5], `Experimental` [11]; side-by-side workspace support).
   - `Create tool`: rotating 3 starter presets from pool (`Voice over`, `Time stretcher`, `Style morph`, `Image filter`) and credit cost notice (`"Creating tools does not currently cost credits."`).
