---
name: flow-sync
description: >-
  Manual maintenance skill: audit the live Google Flow web app (https://flow.google.com)
  via Antigravity's built-in browser to detect new features, updated UI labels, model
  launches, credit changes, and deprecated/removed capabilities, then patch and prune
  this plugin's rules, skills, and references. Invoke only when explicitly triggered
  by the user (e.g., /flow-sync); never auto-invoke during normal creative workflows.
disable-model-invocation: true
---

# Flow Sync (Live UI Audit, Feature Calibration & Deprecation Pruning)

Keep the `antigravity-flow` plugin synchronized with the live **Google Flow** web application (`https://flow.google.com`) through a repeatable, zero-credit, strictly read-only inspection and patching loop.

## Core Principles

1. **Zero Credit Spend & Zero Mutations**: Every browser audit step is strictly read-only — never click `Start generation`, `Generate`, `Delete`, `Move to trash`, save/create persistent items, or trigger paid `4K Upscaled` exports during a sync. Because `flow-sync` spawns independent fresh `browser` subagents per batch, **every batch prompt must repeat this hard read-only guardrail verbatim**.
2. **Observe Before Editing**: Never guess Flow UI changes from memory or old blog posts. Ground every addition, rename, or deletion in live DOM/accessibility and visual observations from `https://flow.google.com`.
3. **Add New, Fix Drifted, Prune Obsolete**:
   - **Add** newly launched models, modes, tools, or workflows (creating a new skill if a major standalone capability emerges).
   - **Fix** renamed buttons, changed navigation paths, updated credit costs, and altered settings popovers.
   - **Prune** features, models (e.g., retired `Leaving <Date>` models), and controls that no longer exist in the live UI so agents never waste steps hunting for dead elements.
4. **Canonical English Docs + On-Demand `zh-CN` Glossary**: Keep `plugin.json`, `README.md`, `rules/AGENTS.md`, and all files under `skills/` strictly in English using verbatim `?hl=en` labels as the canonical reference, while maintaining the verified `zh-CN` UI control glossary in `PLUGIN_ROOT/references/zh-cn-glossary.md`. Always launch `flow-sync` audit routes with `?hl=en` from Round 1 (e.g., `https://flow.google.com/?hl=en`) to read verbatim English UI strings without modifying the user's account language settings. Whenever an English-only `?hl=en` audit discovers a new or renamed control, do **not** mark an unverified Chinese translation as verified in `references/zh-cn-glossary.md` — either verify it live in `zh-CN` or tag it `Unverified`.

## Workflow

### Step 1: Load Baseline & Plugin Paths

1. Read [Audit Checklist](./references/audit-checklist.md) to get the last calibration date, batch breakdown, `?hl=en` routes, and the 7 canonical surfaces to inspect.
2. Locate the plugin source directory (resolve symlink from `~/.gemini/config/plugins/antigravity-flow` if editing from another workspace).

### Step 2: Run Strictly Read-Only Batched Live Browser Audit

**Do NOT run all 7 surfaces serially in a single `browser` subagent.** Long single-agent runs accumulate screenshots across dozens of turns (pushing context past 70k–100k tokens and degrading per-turn latency by 3–4x). Instead, split the audit into **lightweight, independent `browser` subagent batches** (`Model: "flash"`), each starting with a clean context and stopping as soon as its assigned surfaces finish (leave completed subagents idle; do not kill them):

#### Batch A — Auth Check, Discovery & Surfaces 1–2 (Always First)
Invoke one fresh `browser` subagent directly at `https://flow.google.com/?hl=en` using the Fast-Path Authentication Check from `rules/AGENTS.md`:
- If redirected to `accounts.google.com` or shown a logged-out page, pause and ask the user to sign in, then resume **Batch A** via `send_message`.
- Once signed in, inspect:
  1. **Dashboard (`https://flow.google.com/?hl=en`)**: Entry URL behavior, auth signals (`Account details`, plan tier badge, credits, watermark toggle, `+ New project`, `Sort projects`), promo banners, top nav links, and harvest an existing project URL (`/project/<id>`, preferring one that already contains generated videos/scenes if visible).
  2. **Changelogs (`https://flow.google.com/changelogs?hl=en`)**: All entries newer than `Last Calibrated` in `audit-checklist.md` (dates, titles, new features, deprecation notices).
- Return the Surface 1–2 report and the target `<projectId>` (plus any fallback project IDs).

#### Batch B — Surfaces 3–5 (Fresh `browser` Subagent, Clean Context)
Once Batch A confirms authentication and provides `<projectId>`, invoke a **new** `browser` subagent directly at `https://flow.google.com/project/<projectId>?hl=en`:
3. **Project Workspace (`/project/<id>?hl=en`)**: Top bar (`Add media menu`, `Settings`, `More options`, `Search`, `Filtering and sorting options`), left sidebar (`Project navigation`), side-by-side `Flow Agent` panel (`Agent settings`) vs. Manual Mode controls.
4. **Generation Settings (`Settings trigger` in Manual Mode)**:
   - `Image` mode: all aspect ratios, exact model names and badges, `Image resolution` (`1k`/`2k`), `Thinking level`, output counts, live credit readout.
   - `Video` mode: `Video type` (`Frames`, `Ingredients`, or any new modes), aspect ratios, exact model names (flag any `Leaving <Date>` deprecation badges, new models, or removed models), resolutions, duration slider/options, output counts, live credit readouts.
   - Check whether any dedicated Camera Control or Audio panel was added.
5. **Characters, Collections & Ingredients (`/project/<id>/character?hl=en`, `+` / `@` picker)**: Exact `@` picker filter tabs, project selector, sort options, character archetypes, model selector, upload/generate flows (leave without saving).

#### Batch C — Surfaces 6–7 (Fresh `browser` Subagent, Clean Context)
Invoke a **new** `browser` subagent directly at `https://flow.google.com/project/<projectId>?hl=en` (can run in parallel with Batch B or sequentially; if the project has rich video clips/scenes AND a large Tools gallery, split Surface 6 and Surface 7 into Batch C1 and Batch C2):
6. **Scenes, Clip/Image Editor (`/project/<id>/edit/<clipId>?hl=en`) & Download Submenu**: Card `More options` items, `Download` submenu resolutions and credit costs (hover/open only), editor controls (`Edit`/`Animate` on images; `Save frame`, `Add clip`, `Extend`, inline edit models on video clips/scenes if present — if the project has 0 videos/scenes, report that explicitly without generating any).
7. **Tools (`/project/<id>/tools?hl=en`) & Create tool (`/project/<id>/create-tool?hl=en`)**: Tab names (`My Tools`, `Community`, `Templates`), all template sections and tools (name, author, description), side-by-side behavior, and `Create tool` starter presets / credit notice.

#### Mandatory Subagent Resilience & Efficiency Rules (Include in Every Batch Prompt)
Include these exact operational rules in Batch A, B, and C prompts to keep execution fast and eliminate brittle retry loops:
- **Hard Read-Only Guardrail**: Zero credit spend, zero mutations — never click `Start generation`, `Generate`, `Delete`, `Move to trash`, download exports, or save/create persistent items. Never change account language settings (`?hl=en` is URL-only).
- **Prefer `ariaSnapshot()` & Batch DOM Extraction**: Use accessibility snapshots (`ariaSnapshot()`) or a single read-only DOM text extraction script to read full menus, dropdown option lists, filter groups, and template catalogs in one shot instead of chaining many fragile clicks inside one script.
- **Fault-Tolerant Partial Collection (`try/catch`)**: When inspecting multiple controls in a script, wrap each individual control probe in `try/catch` and return all collected partial data alongside a `missed` list — never let one missing or renamed selector abort the entire step with `ok:false`.
- **Max 1 Retry per Control, Then Skip**: If a specific menu, popover, or control cannot be opened or found, retry at most **once** (e.g., via accessible name from `ariaSnapshot()`). If it still fails, record `UNOBSERVED (<reason>)` and continue immediately — never loop or probe the same control repeatedly.
- **Minimize Redundant Screenshots**: Rely on `ariaSnapshot()` and structured DOM text extraction for lists/menus; capture screenshots only when visual verification is needed, keeping token context small and inference fast.

### Step 3: Produce a Structured Drift Diff

Compare the live browser report against the plugin's current files (`rules/AGENTS.md`, `references/zh-cn-glossary.md`, `skills/*/SKILL.md`, `skills/*/references/*.md`, `plugin.json`, `README.md`) and classify every difference into 4 buckets:

- **Added**: New models, UI modes, tools, export tiers, or workflows present on Flow Web but missing from the plugin.
- **Changed**: Renamed buttons/menus, shifted routes, updated default models, or changed credit costs.
- **Deprecated (Upcoming Removal)**: Models or features marked `Leaving <Date>` or announced for retirement in `/changelogs`.
- **Removed / Obsolete**: Models, tabs, buttons, or workflows still documented in the plugin that no longer exist in the live UI.

### Step 4: Patch & Prune Plugin Files

Apply targeted edits across the plugin:
- Update `rules/AGENTS.md` if entry URLs, auth signals, credit-gating actions, or sandbox constraints changed (keep it concise and strictly English).
- Update `references/zh-cn-glossary.md` if UI control labels were added, renamed, or removed (mark any English-only addition `Unverified` until observed live in `zh-CN`).
- Update `skills/flow-director/`, `skills/flow-ingredients/`, `skills/flow-generate/`, `skills/flow-scene-builder/`, and `skills/flow-tools/` (and their `references/`) to reflect all **Added** and **Changed** items and **delete** all **Removed / Obsolete** instructions.
- If Flow introduced a major new top-level capability that does not fit any existing skill, scaffold a new `skills/flow-<capability>/SKILL.md` and document it in `README.md`.
- Update `plugin.json` (`version` bump if appropriate, `description`, `suggestedPrompts`) and update the baseline snapshot date and changelog notes in [Audit Checklist](./references/audit-checklist.md).

### Step 5: Verify Integrity & Plugin Discovery

Run both checks before reporting completion:
1. **Language hygiene check**: Verify every file in the plugin repository has zero CJK characters **except** the single exact plugin-root-relative path `references/zh-cn-glossary.md` (do not whitelist by basename; `rules/AGENTS.md`, `plugin.json`, `README.md`, and all `skills/**` files must remain strictly English).
2. **Plugin loader verification**: Run `agy plugin validate . --strict` and `agy plugin list` (or `lsrpc GetAllPlugins` where installed) to confirm `antigravity-flow` loads cleanly with all expected skills and `rules/AGENTS.md`.

### Step 6: Report the Sync Changelog

Present a concise summary grouped by **Added**, **Changed**, **Deprecated**, and **Removed**, with clickable links to all modified files and the updated calibration date.
