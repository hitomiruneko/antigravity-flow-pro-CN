# Google Flow Verified EN ↔ `zh-CN` UI Control Glossary

- **Calibrated**: `2026-12-10` (observed live on `https://flow.google.com` in Simplified Chinese `zh-CN` and `?hl=en` on a PRO-tier account)
- **Scope**: On-demand reference for creative browser workflows (`flow-ingredients`, `flow-generate`, `flow-scene-builder`, `flow-tools`). `flow-director` is planning-only and does not need to load this file.

## How to Use (Parent Agent → `browser` Subagent)

1. **Live DOM / `ariaSnapshot()` Always Wins**: Treat this glossary as a fast lookup aid, never as a rigid selector override. Always inspect `ariaSnapshot()` on the live Flow tab first.
2. **Forward Needed Mappings Explicitly**: The `browser` subagent does **not** automatically inherit files read by the parent agent. Include the relevant `zh-CN` labels and semantic goals directly in the `invoke_subagent` / `send_message` prompt whenever operating a Chinese Flow tab.
3. **English-Invariant Names**: Model names (`Nano Banana 3`, `Nano Banana 2.1`, `Nano Banana 2 Lite`, `Omni 1.2 Flash`, `Veo 3.1 - Lite`) and Tools template names (`SVG Editor`, `Image Extract`, `Shot Explorer`, etc.) remain **English** even when Flow renders in `zh-CN`.
4. **Maintenance Rule (`flow-sync`)**: When an English `?hl=en` audit discovers a new or renamed control, do **not** mark an untested Chinese translation as verified; either verify it live in `zh-CN` or tag the row `Unverified`.

## Verified Control Mappings

| Area | Canonical English | Verified Live `zh-CN` Label |
| :--- | :--- | :--- |
| **Account / Dashboard** | `Account details`, `Visible watermark`, `+ New project`, `Sort projects`, `Open project`, `More options` | `账号详情`, `可见水印`, `新建项目`, `对项目进行排序`, `打开项目`, `更多选项` |
| **Sidebar** | `All media`, `Images`, `Characters`, `Scenes`, `Uploads`, `Library` (`Create collection`), `Tools` (`Create tool`), `Trash` | `所有媒体`, `图片`, `角色`, `场景`, `上传的内容`, `库` (`创建集合`), `工具` (`创建工具`), `回收站` |
| **Top Bar Menus** | `Add media menu` (`Upload`, `New collection`, `Create character`, `New scene`), `Filtering and sorting options`, `Settings` | `添加媒体菜单` (`上传`, `新建集合`, `创建角色`, `新建场景`), `过滤和排序选项`, `设置` |
| **Composer & Agent** | `Flow Agent` (`Use sidebar`, `Agent settings`), `"What do you want to create?"`, `Add ingredients to the prompt box`, `Settings trigger`, `Start generation` | `Flow 智能体` (`使用侧边栏`, `智能体设置`), `"您希望创作什么？"`, `在提示框中添加素材`, `设置触发器`, `开始生成` |
| **Generation Settings** | `Mode` (`Image` / `Video`), `Video type` (`Frames`: `Start` / `Swap first and last frames` / `End`, `Ingredients`), `Aspect ratio`, `Select model family`, `Image resolution`, `Thinking level` (`Low`/`Medium`/`High`), `Duration`, `Output count`, `Generating will use <N> credits` | `模式` (`图片` / `视频`), `视频类型` (`帧`: `开始` / `交换第一帧和最后一帧` / `结束`, `素材`), `宽高比`, `选择模型系列`, `图片分辨率`, `思考等级` (`低`/`中`/`高`), `时长`, `输出数量`, `生成将消耗 <N> 个点数` |
| **`+` / `@` Picker** | `Select project`, `All`, `Style`, `Images`, `Videos`, `Voices`, `Characters`, `Uploads`, `Search assets`, `Sort assets`, `Upload media`, `Add to prompt` | `选择项目`, `全部`, `样式`, `图片`, `视频`, `语音`, `角色`, `上传的内容`, `搜索资源`, `对资源进行排序`, `上传媒体`, `添加到提示` |
| **Character Creator** | `New character`, `Upload`, `Add from project`, `Done` | `新角色`, `上传`, `从项目中添加`, `完成` |
| **Card & Image Editor** | `Favorite`, `Animate`, `Add to prompt`, `Download`, `Copy`, `Rename`, `Set project cover`, `Move to trash`; `Image stage actions`: `Edit` (`Select`, `Crop`, `"What do you want to change?"`) \| `Animate` (`Image ingredient`, `End`, `"How should this image move?"`), `Download media`, `Hide history`, `Done editing` | `收藏`, `生成动画`, `添加到提示`, `下载`, `复制`, `重命名`, `设置项目封面`, `移至回收站`; `图片场景操作`: `修改` (`选择`, `剪裁`, `"您想要更改什么？"`) \| `添加动画效果` (`图片素材`, `结束`, `"这张图片应该如何移动？"`), `下载媒体内容`, `隐藏历史记录`, `完成修改` |
| **Tools & Create Tool** | `Explore tools`: `My Tools`, `Community`, `Templates` (`Nano Banana 3 tools`, `Image`, `Video`, `Prompting`, `Experimental`); `New tool`; `"Creating tools does not currently cost credits."` | `探索工具`: `我的工具`, `社区`, `模板` (`Nano Banana 3 tools`, `图片`, `视频`, `提示`, `实验性`); `新工具`; `"目前，创建工具不会消耗点数。"` |

*(Note: Video-card-only labels such as `Reuse prompt`, `Add to scene`, `Save frame`, `Add clip`, `Extend`, and the 4-tier video `Download` submenu were not observed in `zh-CN` during the zero-credit `2026-12-10` audit because audited projects had 0 videos/scenes; inspect `ariaSnapshot()` live when operating those controls in `zh-CN`.)*
