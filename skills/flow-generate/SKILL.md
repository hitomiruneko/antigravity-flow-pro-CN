---
name: flow-generate
description: >-
  Generate video shots in Google Flow (Video -> Ingredients or Video -> Frames)
  via Antigravity's built-in browser. Supports Omni 1.2 Flash and Veo 3.1 model
  selection, resolution/duration/output count configuration, exact pre-flight credit
  checks, batch storyboard execution, visual inspection, and downloading clips in
  checkpoint or full-auto mode.
---

# Flow Generate (Shot Generation & Iteration)

Drive Google Flow (`https://flow.google.com`) via Antigravity's built-in `browser` subagent to generate individual video shots or execute a full multi-shot batch from `storyboard.md`.

## Prerequisites & Shared Rules

Follow `rules/AGENTS.md`:
- Reuse the active Flow `browser` subagent (`send_message`) whenever one is already open; otherwise invoke a new `browser` subagent (`Model: "flash"`) directly at `https://flow.google.com/` and apply the Fast-Path Authentication Check before pausing for login.
- Respect the detected autonomy mode (`checkpoint` by default; `auto` only when explicitly requested for unattended execution — `"batch"` alone does not imply `auto`).
- Always pause for Google sign-in, CAPTCHA, or credit/payment blocks (`PAYMENT_REQUIRED`).
- Chinese UI (`zh-CN`): When operating a Chinese Flow tab, read [`PLUGIN_ROOT/references/zh-cn-glossary.md`](../../references/zh-cn-glossary.md) (in parallel with this skill if `zh-CN` is already known, or after a read-only `ariaSnapshot()` confirms `zh-CN`) and forward needed `zh-CN` control labels explicitly to the `browser` subagent.

## Workflow

### Step 1: Resolve Shot Specification(s) & Autonomy Mode

Determine what is being generated:
- **Single shot**: Prompt (including explicit camera direction and audio cues, since Flow has no separate Camera Control menu), Video type (`Ingredients` for Text-to-Video / Ingredients-to-Video, or `Frames` for Start/End keyframe animation — or `Animate` directly on an image asset), Ingredients (`@handles`), keyframes (if any), aspect ratio (`16:9` or `9:16`), model (`Omni 1.2 Flash`, `Veo 3.1 - Lite`, or `Veo 3.1 - Lite [Lower Priority]` when available on ULTRA), resolution (`360p` / `720p` for `Omni 1.2 Flash`), duration (`3s`–`15s` slider for `Omni 1.2 Flash`, default `8s`; fixed `720p · 8s` for `Veo 3.1 - Lite`), and output count (`x1`–`x4`).
- **Batch from `storyboard.md`**: Read the shot list (`S01..Sn`) and note which shots are still pending.
- **Autonomy mode**:
  - Check the user's current prompt (and `storyboard.md` header) for explicit unattended/full-auto cues in any language (e.g., `"auto mode"`, `"full-auto"`, `"run unattended"`, `"batch without asking"`; asking for a `"batch"` alone does not trigger `auto`).
  - Default to `checkpoint` mode if unspecified, and keep the user's chosen mode active across subsequent steps.

### Step 2: Stage Local Keyframes (If Using `Video` -> `Frames`)

For any shot requiring local `Start` or `End` keyframes:
1. Copy each keyframe image to `<Artifact Directory Path>/browser_sandbox/uploads/<filename>` (single-segment filename).
2. Pass only the bare `<filename>` to the `browser` subagent.

### Step 3: Configure Manual Mode & Check Exact Credit Cost

Instruct the `browser` subagent to prepare the composer (without clicking `Start generation` yet in `checkpoint` mode):
1. Ensure the target Flow project is open.
2. **Switch to Manual Mode**: Verify the bottom composer's **`Flow Agent` toggle is OFF** (`aria-pressed="false"`), so direct generation controls are visible.
3. Click **`Settings trigger`** and configure:
   - **`Mode`**: `Video`
   - **`Video type`**:
     - `Ingredients` (for pure Text-to-Video with nothing attached, or Ingredients-to-Video using `+` `Add ingredients to the prompt box` / typing `@` -> `Select project` / `Sort assets` / filter tabs `All` / `Style` / `Images` / `Videos` / `Voices` / `Characters` / `Uploads` -> `Add to prompt`)
     - `Frames` (exposes `Start`, `Swap first and last frames`, and `End` slots in the prompt bar to upload or pick keyframes; alternatively click `More options` -> **`Animate`** on any image card to jump straight into `Image ingredient` + `End` animation)
   - **Aspect ratio**: `16:9` or `9:16`
   - **Model (`Select model family`)**: `Omni 1.2 Flash`, `Veo 3.1 - Lite` (`10 credits` per `x1` on PRO), or `Veo 3.1 - Lite [Lower Priority]` (`0 credits` when available on ULTRA)
   - **Resolution & Duration**: `Omni 1.2 Flash` supports `360p` / `720p` and a `3s`–`15s` duration slider (default `8s`; credits scale with resolution, duration, and output count); `Veo 3.1 - Lite` runs at fixed `720p · 8s` with no resolution or duration selector
   - **Output count**: `x1`, `x2`, `x3`, or `x4`
4. Read the exact live credit indicator at the bottom of the Settings popover: **`Generating will use <N> credits`**.

### Step 4: Pre-Generation Checkpoint (In `checkpoint` Mode Only)

- **In `checkpoint` mode**: Present a concise pre-flight table (Shot ID, Video Type, Model, Resolution/Duration, Output Count, **exact credit cost from Flow UI**, Ingredients/Frames, Prompt summary) and ask the user to confirm before clicking **`Start generation`**. Also mention they can reply `"switch to auto mode"` to run the remaining shots without per-shot prompts.
- **In `auto` mode**: Skip this confirmation and proceed directly to Step 5.

### Step 5: Execute Shot Generation in Browser

Send semantic instructions to the `browser` subagent for each shot (or sequential batch):
1. Attach any required Ingredients (`+` -> `Add to prompt` or `@` mention) or upload `Start` / `End` frames (`Frames` mode).
2. Enter the prompt text into `"What do you want to create?"`.
3. Click **`Start generation`** (arrow button).
4. Wait for the generation progress indicator to complete (video generation typically takes 30 seconds to several minutes; wait patiently without refreshing unless stuck).
5. Verify the rendered video card(s) appear under `All media` / `Videos` with no error banner, policy block, or credit exhaustion notice.

### Step 6: Inspect, Iterate, or Download

- **Visual verification**: Ask the `browser` subagent to inspect the rendered video card thumbnails/playback and report any obvious defects (broken anatomy, wrong Ingredient identity, cut-off framing, policy refusal).
- **Card actions available**: Hover for `Favorite`, `Reuse prompt`, or `More options` (`Add to scene`, `Add to prompt`, `Download`, `Rename`, `Copy`, `Share`, `Publish to YouTube`, `Set project cover`, `Flag output`, `Move to trash`).
- **Download submenu (`More options` -> `Download`)**: Clicking/hovering `Download` opens a 4-option format/resolution submenu:
  - `270p Animated GIF` (0 credits)
  - `720p Original size` (0 credits)
  - `1080p Upscaled` (0 credits — recommended default for clean local exports)
  - `4K Upscaled · 50 credits` (consumes 50 credits — confirm first in `checkpoint` mode before selecting)
- **In `checkpoint` mode**: Report the generated takes and ask whether to `Favorite` / keep, `Reuse prompt` to re-roll, switch model/resolution (e.g., `360p` -> `720p` on `Omni 1.2 Flash`), `Add to scene`, or `Download` (specifying resolution tier).
- **In `auto` mode**:
  - If a shot fails with a transient error, retry once automatically; if blocked by a safety/policy filter, lightly soften the phrasing once or log the block and continue with remaining shots.
  - `Favorite` the best take per shot (or click `More options` -> `Add to scene` if assembling next) and `Download` clips if local export was requested.

### Step 7: Sync Outputs & Status

- Update shot status (e.g., `generated`, `favorited`, `added-to-scene`, `downloaded`) in `storyboard.md` if present.
- If clips were downloaded, copy/organize them into the requested local output directory (e.g., `./outputs/shots/S01.mp4`) with clean shot-numbered filenames.
- Hand off to `flow-scene-builder` if the user wants to sequence, extend, edit, and export the final film.
