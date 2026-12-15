# Product Demo Video 2.0

把产品原型、录屏或设计稿做成 PRD 短片或完整演示视频。说清想展示的操作和结果，Agent 会按需求直接出片、逐幕协作，或在你授权后批量完成。支持中英文文案和旁白、点击动效、封面和分幕进度条。

A portable Agent Skill for quick PRD clips, collaborative walkthroughs and authorized batch production. Supports Chinese and English copy, optional narration, click indicators and segmented progress.

**[下载独立 Skill ZIP](https://github.com/baijianyu1024-cmd/product-demo-video/raw/refs/heads/main/dist/product-demo-video.zip)** · [查看主指令](skills/product-demo-video/SKILL.md) · [接入不同 Agent](skills/product-demo-video/references/hosts.md)

## 直接说你要做什么

提供原型入口、录屏、设计状态或已有工程。Agent 会从你的要求判断下一步，随时可以切换做法。

| 工作方式 | 可以这样说 | 你会得到什么 |
| --- | --- | --- |
| 快速 | 把这段操作做成 8 秒中文静音 PRD 短片，直接出。 | 独立片段，省去封面和进度条。也能只改一幕，或直接合并定稿。 |
| 协作 | 先给我完整演示的分幕方案，封面和每一幕我都想先看。 | 先看封面静帧，再逐幕确认顶部文案、口播和画面，审看样片后继续。 |
| 自动 | 方案、封面和第一幕都通过了，沿用现成配音把后四幕一起做完，合成整片。 | 复用已确认内容，逐幕检查，直接交付整片。 |

整片默认采用协作方式。批量制作默认先确认方案、封面和第一幕，可以明确跳过视觉审看。新增付费口播要先确认原句和音色，整批可以一次确认。只改画面时复用原音轨。

## 适用 Agent 与安装

本项目按 [Agent Skills](https://agentskills.io/specification) 目录结构分发。核心流程共用，技能发现、安装入口、命令执行和媒体预览取决于宿主。请安装完整目录，保留 `scripts/` 和 `references/`。

| Agent | 安装与调用 | 当前验证范围 |
| --- | --- | --- |
| Codex | 使用 `skill-installer` 安装本仓库的 `skills/product-demo-video`；本次使用的本地目录为 `~/.codex/skills/product-demo-video/`，自定义 `CODEX_HOME` 时沿用对应目录。可用 `$product-demo-video` 调用。 | Codex/macOS 制作与渲染已实测 |
| Claude Code | 项目 `.claude/skills/product-demo-video/` 或个人 `~/.claude/skills/product-demo-video/`；使用 `/product-demo-video`。 | 原生技能入口有官方依据，本 Skill 待端到端实测 |
| Cursor | 项目 `.cursor/skills/product-demo-video/` 或个人 `~/.cursor/skills/product-demo-video/`；在 Agent 聊天的 `/` 菜单选择。 | 原生技能入口有官方依据，本 Skill 待端到端实测 |
| VS Code / GitHub Copilot | 项目 `.github/skills/product-demo-video/` 或个人 `~/.copilot/skills/product-demo-video/`；在 `/` 菜单选择。 | 原生技能入口有官方依据，本 Skill 待端到端实测 |
| WorkBuddy | 下载页首独立 ZIP，在「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」导入。代码项目也支持 `.codebuddy/skills/product-demo-video/`。 | 本地技能包导入有官方依据，执行依赖和完整视频制作待实测 |
| 豆包工作 | 下载独立 ZIP，在「技能・连接器・伙伴」中使用本地技能导入入口；以当前客户端可接受的包格式为准。 | 官方支持自定义技能和本地导入；Python/Node/FFmpeg 及完整视频制作待实测 |

独立导入包的根目录直接包含 `SKILL.md`。GitHub 的「Download ZIP」整仓包用于获取源码或手动复制 `skills/product-demo-video`。升级已有安装时，在原位置更新整个技能目录，保留自己的本地凭据。导入后用首个实际片段验证执行环境。

若 Agent 没有原生技能安装入口，但能读取文件并执行命令，也可提供完整 Skill 文件夹，让它先读取 `SKILL.md` 及引用资料。实际制作仍需要下方运行依赖与原型素材。

`agents/openai.yaml` 是 OpenAI 宿主的可选配置；其他 Agent 的接入不依赖它。安装能力和视频制作能力分别核对，详细差异、首次运行方法及官方资料见 [不同 Agent 的接入说明](skills/product-demo-video/references/hosts.md)。官方入口核对日期：2026-11-18。

## 成片约定

- **语言**　说「做英文版」即可同时使用英文文案和旁白，也可以指定「英文画面说明，中文旁白」。保留产品原始界面的语言。需要两版时分别按各自旁白调整时长和进度条。
- **交互**　用同一个真实案例串起各幕。整句说明保持可读，标出点击位置，停留展示结果。只有设计状态时，可以根据已确认的行为制作带「原型演示」标记的画面。
- **整片**　封面不编号、不叠口播字幕。正文从 01 开始，默认在横版右上角显示编号和小标题。底部进度条按正文各幕的实际时长分段，封面不计入。默认导出 1080p、30 fps 的 MP4。

[中英文审稿示例](skills/product-demo-video/references/confirmation.md) · [录屏和原型演示](skills/product-demo-video/references/capture.md) · [渲染和合片](skills/product-demo-video/references/render.md)

## 运行依赖

- Python 3.9+、Pillow 9.1+。
- FFmpeg 和 ffprobe，需在 PATH 中；FFmpeg 需要 libx264 与 AAC 编码能力。
- 需要豆包旁白时使用 Node.js 20+ 和自己的豆包 TTS API Key。
- 与语言匹配的本地字体。字体未自动找到时，在场景 JSON 的 `font` 中指定字体文件。
- 操作原型所需的浏览器、录制或设计工具，由当前 Agent 环境提供。仅安装技能不会自动添加这些工具。

可先检查依赖，再按当前环境补齐：

```sh
python3 -c 'import PIL; print(PIL.__version__)'
ffmpeg -version
ffprobe -version
node --version
```

渲染器已在 macOS 实际验证。Linux / Windows 需按本机环境配置依赖和字体；豆包凭据使用下述环境变量方式。

## TTS API 配置

旁白可选豆包、用户录音或已有音轨。豆包配置和短句试听流程见 [豆包旁白指南](skills/product-demo-video/references/doubao.md)。

macOS 可把自己的 API Key 保存在登录钥匙串，项目名称为 `Product Demo Doubao API`，账户名称为 `product-demo-video`。从 Skill 目录检查绑定：

```sh
node scripts/tts-doubao.mjs check
```

使用安全环境变量管理器将 `DOUBAO_TTS_API_KEY` 注入进程的环境，也可以显式使用 `check --from-env` 和 `synthesize --from-env`。Key 由各使用者自行管理。

`dry-run` 可离线检查已确认文案的请求参数，不读取密钥、不调用合成。真实 `synthesize` 使用调用者的 API 额度；费用以服务商账户和计费规则为准。

## 文件结构

```text
README.md
dist/product-demo-video.zip
tools/package_skill.py
skills/product-demo-video/
  SKILL.md
  agents/openai.yaml
  references/
  scripts/video.py
  scripts/tts-doubao.mjs
```

具体场景输入与命令见 [渲染和导出](skills/product-demo-video/references/render.md)。仓库用于分发 Skill，项目录屏、配音、导出视频和本地配置保存在各自任务目录。

维护者可在仓库根运行 `python3 tools/package_skill.py`，从同一份源码更新独立导入包。
