# Google Flow Plugin Operating Rules

These rules apply whenever the user works with **Google Flow** (`https://flow.google.com`) using this plugin.

## 1. Browser Delegation, Entry URL & Session Reuse

- Always drive Google Flow through Antigravity's built-in `browser` subagent (`invoke_subagent` with `TypeName: "browser"`, `Model: "flash"` unless the user specifies another model). Do not use `curl`, Playwright scripts, or external browser launchers to access Flow.
- Always open **`https://flow.google.com/`** directly as the canonical entry URL. Avoid navigating through legacy redirect URLs such as `https://labs.google/fx/tools/flow`, which can trigger an unnecessary `accounts.google.com` SSO hop even when the user is already signed in.
- Within a Flow production session, reuse the same `browser` subagent via `send_message` using its `conversationId` so the open project tab and authenticated session stay intact. Do not kill an idle `browser` subagent between steps. *(Exception: read-only multi-surface maintenance audits in `flow-sync` intentionally split into fresh, independent `browser` subagents after initial authentication to prevent screenshot context bloat.)*
- Give the `browser` subagent **semantic UI goals** (visible labels, controls, visual verification criteria) rather than brittle CSS selectors, so workflows remain resilient across Flow UI updates.

## 2. Fast-Path Authentication Check (Signed-In Shortcut)

Before assuming the user needs to sign in, always verify whether an authenticated Flow session is already active:

- **Check the current tab first** (if already on `https://flow.google.com/...`); otherwise navigate directly to `https://flow.google.com/`.
- **Verify signed-in state using visual, DOM, and network signals together**:
  - **Above-the-fold visual & DOM signals**: Presence of the top-right `Account details` button (user profile avatar and optional plan badge such as `ULTRA`/`PRO`), the floating `+ New project` button, the `Sort projects` control, or existing `/project/<id>` project cards (`Open project`), with no `Sign in` button.
  - **URL & network signals**: Page remains on `https://flow.google.com/` (for example `/?pli=1` or `/project/...`) and Flow's frontend RPC (`POST https://flow.google.com/_/AiSandboxAngularFrontend/data/batchexecute`) returns HTTP `200`.
  - **Sandbox constraint**: Do not attempt to read `document.cookie`, `localStorage`, or `sessionStorage` via `page.evaluate`, as those APIs are blocked by the sandboxed browser runtime.
- **Shortcut**: As soon as the signed-in signals are confirmed, skip all authentication prompts and proceed directly to the user's task.
- Only pause with `LOGIN_REQUIRED` when opening `https://flow.google.com/` directly blocks on `accounts.google.com` or renders a logged-out page with a `Sign in` button.

## 3. Autonomy Mode (Checkpoint vs. Full-Auto)

Two execution modes govern credit-consuming actions (generating images/Ingredients when credits > 0, generating video shots, extending clips, inline video edits, and `4K Upscaled · 50 credits` downloads):

- **`checkpoint` mode (default)**: Prepare prompts, stage assets, open the Flow project, and configure parameters automatically (reading the live `Generating will use <N> credits` indicator when shown), then **pause and ask the user to confirm** before clicking `Start generation` or triggering a paid `4K Upscaled` export.
- **`auto` mode (full-auto)**: Execute preparation, Ingredient/Character creation, multi-shot generation, visual verification, Scene assembly, and downloads end-to-end without per-shot confirmation.

### Detecting Mode from the User's Prompt

- Automatically enable `auto` mode whenever the user's prompt signals unattended or batch execution in any language — for example: `"auto mode"`, `"full-auto"`, `"run unattended"`, `"without asking"`, `"don't ask for confirmation"`, or `"batch generate all"`.
- If the user does not specify a mode, use `checkpoint` mode by default and mention that they can switch to `auto` mode at any time (e.g., by replying `"switch to auto mode"`).

## 4. Hard Safety & Platform Boundaries (Both Modes)

Even in `auto` mode, always pause and hand control to the user when the `browser` subagent encounters:

- **Google Sign-In / Authentication**: Protected auth origins cannot be automated. Ask the user to sign in inside the browser pane, then resume the same `browser` subagent via `send_message`.
- **CAPTCHA / Anti-Bot Verification**: Never attempt to solve or bypass challenges. Pause and ask the user to complete verification.
- **Credit / Quota Exhaustion or Payment Pages (`PAYMENT_REQUIRED`)**: Pause and ask the user to top up or adjust the model tier (e.g., switch from Omni 1.2 Flash 720p to Omni 1.2 Flash 360p or Veo 3.1 - Lite).

## 5. Local File Staging Contract

The `browser` subagent is sandboxed and cannot read arbitrary workspace paths directly:

- **For web uploads** (Ingredients images, start/end keyframes): Copy each file to `<Artifact Directory Path>/browser_sandbox/uploads/<filename>` (single-segment filename) and pass the bare `<filename>` to the `browser` subagent.
- **For visual reference inspection**: Copy reference images to `<Artifact Directory Path>/browser_sandbox/references/<filename>` and pass the full path.
- **For downloaded outputs**: Record the downloaded file paths returned by the `browser` subagent and copy/organize final assets into the user's workspace output directory when requested.

## 6. Chinese UI (`zh-CN`) Operation & Human-in-the-Loop Handoff

This fork (`antigravity-flow-pro-CN`) is tuned for **PRO-tier accounts working in Simplified Chinese (`zh-CN`)** with frequent manual review and intervention:

- **Preserve User Locale in Creative Workflows**: Never append `?hl=en` or modify Google Account language settings during normal creative tasks (`flow-director`, `flow-ingredients`, `flow-generate`, `flow-scene-builder`, `flow-tools`). Only `flow-sync` uses `?hl=en` on temporary read-only audit tabs to calibrate canonical English docs.
- **Locale-Aware Matching (`ariaSnapshot()` First)**: Never hardcode English-only Playwright text selectors against a Chinese Flow tab. Inspect `ariaSnapshot()` first and match the live rendered UI language (using the verified `zh-CN` glossary below when Flow renders in Simplified Chinese). Note that model names (`Nano Banana 3`, `Omni 1.2 Flash`, `Veo 3.1 - Lite`) and Tools template names (`SVG Editor`, `Shot Explorer`, etc.) remain **English** even in `zh-CN`.
- **Seamless Manual Intervention**: Keep the creative `browser` subagent idle on the open tab between steps so the user can directly tweak prompts, crop images, reorder timelines, or adjust settings in the browser pane. Whenever the user resumes after manual edits, re-read the live DOM/ARIA state (`ariaSnapshot()`) before taking the next action so manual changes are never overwritten.

### Verified EN ↔ `zh-CN` UI Control Glossary (Calibrated 2026-12-10)

| Area | Canonical English | Verified Live `zh-CN` Label |
| :--- | :--- | :--- |
| **Account / Dashboard** | `Account details`, `Visible watermark`, `+ New project`, `Sort projects`, `Open project`, `More options` | `账号详情`, `可见水印`, `新建项目`, `对项目进行排序`, `打开项目`, `更多选项` |
| **Sidebar** | `All media`, `Images`, `Characters`, `Scenes`, `Uploads`, `Library` (`Create collection`), `Tools` (`Create tool`), `Trash` | `所有媒体`, `图片`, `角色`, `场景`, `上传的内容`, `库` (`创建集合`), `工具` (`创建工具`), `回收站` |
| **Top Bar Menus** | `Add media menu` (`Upload`, `New collection`, `Create character`, `New scene`), `Filtering and sorting options`, `Settings` | `添加媒体菜单` (`上传`, `新建集合`, `创建角色`, `新建场景`), `过滤和排序选项`, `设置` |
| **Composer & Agent** | `Flow Agent` (`Use sidebar`, `Agent settings`), `"What do you want to create?"`, `Add ingredients to the prompt box`, `Settings trigger`, `Start generation` | `Flow 智能体` (`使用侧边栏`, `智能体设置`), `"您希望创作什么？"`, `在提示框中添加素材`, `设置触发器`, `开始生成` |
| **Generation Settings** | `Mode` (`Image` / `Video`), `Video type` (`Frames`: `Start` / `Swap first and last frames` / `End`, `Ingredients`), `Aspect ratio`, `Select model family`, `Image resolution`, `Thinking level` (`Low`/`Medium`/`High`), `Duration`, `Output count`, `Generating will use <N> credits` | `模式` (`图片` / `视频`), `视频类型` (`帧`: `开始` / `交换第一帧和最后一帧` / `结束`, `素材`), `宽高比`, `选择模型系列`, `图片分辨率`, `思考等级` (`低`/`中`/`高`), `时长`, `输出数量`, `生成将消耗 <N> 个点数` |
| **`+` / `@` Picker** | `Select project`, `All`, `Style`, `Images`, `Videos`, `Voices`, `Characters`, `Uploads`, `Search assets`, `Sort assets`, `Upload media`, `Add to prompt` | `选择项目`, `全部`, `样式`, `图片`, `视频`, `语音`, `角色`, `上传的内容`, `搜索资源`, `对资源进行排序`, `上传媒体`, `添加到提示` |
| **Character Creator** | `New character`, `Upload`, `Add from project`, `Done` | `新角色`, `上传`, `从项目中添加`, `完成` |
| **Card & Image Editor** | `Favorite`, `Animate`, `Download`, `Copy`, `Rename`, `Set project cover`, `Move to trash`; `Image stage actions`: `Edit` (`Select`, `Crop`, `"What do you want to change?"`) \| `Animate` (`Image ingredient`, `End`, `"How should this image move?"`), `Download media`, `Hide history`, `Done editing` | `收藏`, `生成动画`, `下载`, `复制`, `重命名`, `设置项目封面`, `移至回收站`; `图片场景操作`: `修改` (`选择`, `剪裁`, `"您想要更改什么？"`) \| `添加动画效果` (`图片素材`, `结束`, `"这张图片应该如何移动？"`), `下载媒体内容`, `隐藏历史记录`, `完成修改` |
| **Tools & Create Tool** | `Explore tools`: `My Tools`, `Community`, `Templates` (`Nano Banana 3 tools`, `Image`, `Video`, `Prompting`, `Experimental`); `New tool`; `"Creating tools does not currently cost credits."` | `探索工具`: `我的工具`, `社区`, `模板` (`Nano Banana 3 tools`, `图片`, `视频`, `提示`, `实验性`); `新工具`; `"目前，创建工具不会消耗点数。"` |
