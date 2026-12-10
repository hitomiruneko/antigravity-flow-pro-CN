---
name: flow-director
description: >-
  Plan a Google Flow AI filmmaking production: break a story idea, brief, or script
  into a structured storyboard with consistent Ingredients (characters, objects, styles),
  cinematic shot prompts (including in-prompt camera direction), audio cues, and
  Google Flow model/resolution choices (Omni 1.2 Flash, Veo 3.1, Nano Banana).
  Use when the user wants to plan a video, draft a shot list, or design prompts for Google Flow.
---

# Flow Director (Storyboard & Prompt Planner)

Turn a creative idea, script, or reference brief into a structured, execution-ready **Google Flow Production Plan** (`storyboard.md`) without spending any Flow credits.

## When to Use

- The user wants to plan a short film, commercial, music video, or multi-shot sequence for Google Flow.
- The user wants to refine or translate rough ideas into Flow-optimized cinematic prompts.
- The user wants a structured `storyboard.md` that downstream skills (`flow-ingredients`, `flow-generate`, `flow-scene-builder`) can execute in either `checkpoint` or `auto` mode.

## Workflow

### Step 1: Capture Creative Brief & Constraints

Extract from the user's request (ask briefly only if critical parameters are missing and cannot be reasonably inferred):

- **Concept / Narrative**: Logline, mood, genre, target length, and pacing.
- **Aspect Ratio**: `16:9` (landscape, default) or `9:16` (vertical) for video; 14 ratios for image Ingredients (`8:1`, `4:1`, `21:9`, `16:9`, `3:2`, `4:3`, `5:4`, `1:1`, `4:5`, `3:4`, `2:3`, `9:16`, `1:4`, `1:8`).
- **Budget / Model Tier Strategy**:
  - **Low-cost / zero-cost drafting**: `Omni 1.2 Flash` at `360p` (`3`–`20` credits for `3s`–`15s` on PRO), `Veo 3.1 - Lite` (fixed `720p · 8s`, `10` credits per `x1` on PRO), or `Veo 3.1 - Lite [Lower Priority]` (`0` credits when available on ULTRA).
  - **Hero / final video**: `Omni 1.2 Flash` at `720p` (`3s`–`15s` slider, default `8s`; best character and scene consistency, fewer jump cuts).
  - **Image Ingredients**: `Nano Banana 3` (default flagship, native `1k` / `2k` `Image resolution`, true transparency, `Thinking level` `Low` / `Medium` / `High`, `0` credits on PRO/ULTRA), `Nano Banana 2.1` (`Thinking level`), or `Nano Banana 2 Lite` (fast lightweight drafts).
- **Existing Local Assets**: Any local character sheets, product photos, voices, or keyframes the user already has on disk.
- **Autonomy Preference**: Check whether the user requested `auto` mode (e.g., `"auto mode"`, `"full-auto"`, `"run unattended"`, or equivalent phrasing in any language) or default `checkpoint` mode, and record it in the plan header.

### Step 2: Design Consistent Ingredients

Identify recurring visual/audio anchors that must stay consistent across shots (matching Flow's Ingredients categories: `Style`, `Images`, `Videos`, `Voices`, `Characters`, `Uploads`):

- **Characters** (e.g., `@lin_detective`) — can be uploaded, generated as an Image Ingredient (`Nano Banana 3`), or created via Flow's `Create character` flow.
- **Objects / Props & Environments / Styles** (e.g., `@brass_compass`, `@rainy_neo_tokyo_style`).

For each Ingredient, specify:
- Handle (`@slug`, lowercase ASCII with underscores)
- Category (`Characters`, `Style`, `Images`, `Uploads`, `Voices`, etc.)
- Source: `upload` (with local file path) or `generate` (with a crisp, neutral-background `Nano Banana 3` prompt)
- Visual traits to keep invariant across shots

### Step 3: Break Down the Shot List

Read [Flow Prompt Guide](./references/veo-prompt-guide.md) when crafting cinematic prompts, in-prompt camera choreography, or native audio cues.

> **Important UI calibration**: Current Google Flow does **not** have a separate Camera Control button or dropdown; always write camera framing, lens, and motion explicitly inside the prompt text.

For each shot (`S01`, `S02`, ...), define:
- **Video Type**: `Ingredients` (for Text-to-Video with no attachments, or Ingredients-to-Video with `@` mentions) or `Frames` (for Start / End keyframe animation)
- **Referenced Ingredients / Keyframes**: `@handles` or local `Start` / `End` frame paths (or `Save frame` from the previous shot)
- **Model, Resolution & Duration**: e.g., `Omni 1.2 Flash` (`360p` draft / `720p` final, `3s`–`15s` slider, default `8s`) or `Veo 3.1 - Lite` (fixed `720p · 8s`; plus `[Lower Priority]` on ULTRA when available)
- **Output Count**: `x1`, `x2`, `x3`, or `x4`
- **Prompt**: Subject + action + setting + lighting/lens + explicit camera movement + style
- **Audio / Dialogue**: Ambient soundscape, SFX, and spoken dialogue
- **Scene Transition**: Cut (`Add to scene` / `Add clip`), `Extend` in the scene editor, or inline video edit (`Describe how to edit this video...`)

### Step 4: Write `storyboard.md`

Write the plan to a clean Markdown file (e.g., `storyboard.md` in the project workspace or artifact directory) using this structure:

```markdown
# Flow Production Plan: <Title>

- **Project Name**: <Flow project name>
- **Aspect Ratio**: 16:9
- **Default Video Model**: Omni 1.2 Flash (720p, 8s) / Omni 1.2 Flash (360p draft) or Veo 3.1 - Lite
- **Default Image Model**: Nano Banana 3 (2k, Thinking: Medium)
- **Autonomy Mode**: checkpoint | auto

## Ingredients

| Handle | Category | Source | Local Path / Generation Prompt |
| :--- | :--- | :--- | :--- |
| `@hero` | Characters | upload / generate | ... |

## Shot List

### S01 — <Shot Title>
- **Video Type**: Ingredients | Frames
- **Ingredients / Frames**: `@hero`
- **Model**: Omni 1.2 Flash (720p, 8s, x2)
- **Prompt**: ... (includes explicit camera movement & framing)
- **Audio**: ...
- **Scene Transition**: Add to scene -> Cut to S02 (or Extend)
```

### Step 5: Hand Off to Execution

Present the storyboard summary and clearly offer the next step:
- Proceed to `flow-ingredients` (to create/upload the Ingredients in Google Flow) and `flow-generate` (to render the shots).
- Remind the user they can proceed in **checkpoint mode** (confirming exact credit cost before clicking `Start generation`) or reply with **"run in auto mode"** to execute the full pipeline end-to-end.
