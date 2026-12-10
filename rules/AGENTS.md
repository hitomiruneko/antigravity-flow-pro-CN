# Google Flow Plugin Operating Rules

Applies only when working with **Google Flow** (`https://flow.google.com`) via this plugin. Define **`PLUGIN_ROOT`** as the directory two levels above this injected `rules/AGENTS.md` file; resolve all plugin paths from `PLUGIN_ROOT`, never from an unrelated workspace CWD.

## 1. Browser Delegation, Entry URL & Session Reuse

- Use Antigravity's built-in `browser` subagent (`TypeName: "browser"`, default `Model: "flash"` unless the user specifies another) with semantic UI goals (visible labels, visual checks), not brittle CSS selectors; never use `curl`, Playwright scripts, or external browsers.
- Open **`https://flow.google.com/`** directly (never legacy `labs.google/fx/tools/flow` redirects).
- Reuse one `browser` subagent per creative session via `send_message` (`conversationId`); keep idle subagents alive between steps and resume the same one after user login. *(Exception: read-only `flow-sync` audits split into fresh subagents after initial auth to prevent screenshot context bloat.)*

## 2. Fast-Path Authentication Check

- Check the current Flow tab first; otherwise open `https://flow.google.com/`.
- Confirm signed-in state from above-the-fold UI/DOM (`Account details`/avatar/tier badge, `+ New project`, `Sort projects`, `/project/<id>` cards, no `Sign in`) while on `https://flow.google.com/`. Treat `batchexecute` HTTP `200` as an auxiliary signal only (neither sufficient alone nor required on a reused tab). Never read `document.cookie`, `localStorage`, or `sessionStorage`.
- Proceed once signed in; pause with `LOGIN_REQUIRED` only on `accounts.google.com` or a logged-out `Sign in` screen.

## 3. Autonomy Mode (`checkpoint` vs. `auto`) & Hard Pauses

- **`checkpoint` (default)**: Configure project/settings and read live `Generating will use <N> credits`, then confirm with the user before: all **video** generations (even `0` credits), paid **image** generations (`credits > 0`; `0`-credit images may proceed unless approval is requested), `Extend`, inline video edits, paid `4K Upscaled` exports, and paid tool generations. Mention they can reply `"switch to auto mode"`.
- **`auto`**: Run end-to-end only when the user explicitly requests unattended execution in any language (`"auto mode"`, `"full-auto"`, `"run unattended"`, `"without asking"`; `"batch"` alone does **not** imply `auto`). Preserve the chosen mode across steps.
- **Hard pauses (both modes)**: Always pause and hand control to the user on Google Sign-In (`accounts.google.com`), CAPTCHA/anti-bot checks, or quota/payment walls (`PAYMENT_REQUIRED`), then resume the same `browser` subagent via `send_message`.

## 4. Local File Staging

- **Web uploads**: Copy to `<Artifact Directory Path>/browser_sandbox/uploads/<filename>`; pass the bare **single-segment `<filename>`**.
- **Visual references**: Copy to `<Artifact Directory Path>/browser_sandbox/references/<filename>`; pass the **full path**.
- **Downloads**: Record actual returned download paths and copy/organize into workspace when requested.

## 5. Chinese UI (`zh-CN`) & Human-in-the-Loop

- **Preserve locale**: Never append `?hl=en` or alter Google Account language in creative workflows (`flow-director`, `flow-ingredients`, `flow-generate`, `flow-scene-builder`, `flow-tools`); `?hl=en` is for temporary read-only `flow-sync` audit tabs only.
- **Locale-aware matching & glossary**: Inspect `ariaSnapshot()` first and match live UI language (never hardcode English selectors on a Chinese tab; model and Tools template names stay English). If `zh-CN` is known, read [`PLUGIN_ROOT/references/zh-cn-glossary.md`](../references/zh-cn-glossary.md) in parallel with `SKILL.md` (if unknown, run read-only `ariaSnapshot()` first and load if Chinese; `flow-director` does not need it). Forward needed `zh-CN` labels and constraints explicitly in the `browser` subagent prompt (subagents do not inherit parent-read files).
- **Manual intervention**: Keep the creative `browser` subagent idle between steps so the user can edit directly in the browser pane; after manual edits, re-read live DOM/ARIA (`ariaSnapshot()`) before acting so user changes are never overwritten.
