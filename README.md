# awesome-techdou-skills

[English](#english) | [中文](#中文)

---

<a id="english"></a>
## English

Each skill lives in its **own independent repository** (linked below). This repo is an index only — it does not duplicate code. Skills are portable and work with ZCode, Claude Code, OpenAI Codex, OpenCode, and compatible Agent clients.

### Why an index repo?

- One place to discover all skills, organized by domain
- Each skill remains independently versioned in its own repo
- No code duplication, no submodule sync headaches

### Install a skill

Use [TechDou CLI](https://github.com/techdou-cli/techdou-cli) to discover and install the public skills with one command.

```bash
npx --yes github:techdou-cli/techdou-cli list
npx --yes github:techdou-cli/techdou-cli install edu-image-prompt
```

```bash
# Clone the skill you need into your Agent's skills directory
git clone https://github.com/techdou-cli/<skill-name>.git ~/.agents/skills/<skill-name>
```

Refer to each skill's own README for dependencies and configuration.

---

## Skill Catalog | Skill 目录

### 🤖 AI Models & Delegation | 模型调用与委派

| Skill | Description | Repo |
|---|---|---|
| **coze-ai-models** | Full Coze model suite adapter: LLM chat/streaming/vision, Seedream image generation, Seedance video (first/last frame, multimodal refs), TTS/ASR, embeddings. Sandbox SDK or local OpenAI-compatible calling. | [techdou-cli/coze-ai-models](https://github.com/techdou-cli/coze-ai-models) |
| **codex-delegate** | Delegate bounded work to the local OpenAI Codex CLI. Model discovery/selection, reasoning control, session continuity, cache-aware repeated review/writing. | [techdou-cli/codex-delegate](https://github.com/techdou-cli/codex-delegate) |
| **gemini-delegate** | Delegate bounded work to the local Google Gemini CLI (Antigravity-first, Gemini CLI fallback). Model probing, thinking control, session continuity, PDF/multimodal review. | [techdou-cli/gemini-delegate](https://github.com/techdou-cli/gemini-delegate) |
| **zcode-delegate** | Delegate bounded development, analysis, and review tasks to the local ZCode CLI. | [techdou-cli/zcode-delegate](https://github.com/techdou-cli/zcode-delegate) |

### 📚 Academic Research | 学术研究

| Skill | Description | Repo |
|---|---|---|
| **download-paper-collection** | Batch-download papers from heterogeneous Excel lists. Auto-detects schema, merges PDF/URL/DOI/arXiv, validates integrity, produces auditable manifests. | [techdou-cli/download-paper-collection](https://github.com/techdou-cli/download-paper-collection) |
| **paper-reading** | Purpose-first interpretation of a specific paper (or a named comparison set): two-pass reading, experiment-first review, structured HTML with KaTeX formulas, Mermaid diagrams, and annotation write-back. v1.1.0 — tightened agent routing with 7 reading modes. *Forked from Agentchengfeng/paper-reading-skills (Apache-2.0).* | [techdou-cli/paper-reading](https://github.com/techdou-cli/paper-reading) |
| **mono-diagram** | Pure black-on-white academic diagrams. Mermaid/SVG sources, lint for print safety, high-res PNG output for Word/PDF. | [techdou-cli/mono-diagram](https://github.com/techdou-cli/mono-diagram) |
| **omml-formula-skill** | Convert LaTeX formulas into editable Office Math (OMML) in Word/PowerPoint — not screenshots or garbled text. | [techdou-cli/omml-formula-skill](https://github.com/techdou-cli/omml-formula-skill) |
| **research-paper-hub** | Single front door for paper-research workflows. Routes 30 vendor-locked playbooks across CCF-A and Nature tracks — literature search, deep reading, idea review, experiment design, writing, review, rebuttal — with persistent `.research/` project state. | [techdou-cli/research-paper-hub](https://github.com/techdou-cli/research-paper-hub) |
| **visualization-innovation** | Mechanism-level research-visualization innovation: chart redesign, new chart families, interaction and coordinated-view innovation, evidence-based visual stories, prior-art-aware novelty claims. | [techdou-cli/visualization-innovation](https://github.com/techdou-cli/visualization-innovation) |
| **research-visual-analytics** | Design and audit scientific visual-analysis workspaces: task-to-view architecture, encoding correctness, coordination contracts, statistical integrity, reproducible interaction. | [techdou-cli/research-visual-analytics](https://github.com/techdou-cli/research-visual-analytics) |

### 🎓 Education & Teaching | 教育教学

| Skill | Description | Repo |
|---|---|---|
| **classroom-annotator** | Three-level annotation of classroom teaching videos — operation / behavior / activity — exported to xlsx. AI pre-annotation with human-in-the-loop correction. | [techdou-cli/classroom-annotator](https://github.com/techdou-cli/classroom-annotator) |

### 🎬 Video Generation | 视频生成

| Skill | Description | Repo |
|---|---|---|
| **remotion-video** | SRT → Remotion video pipeline. MCP server (17 tools), async queue, multi-provider TTS, React web console. *Adapted from YangAgent's B站 sharing.* | [techdou-cli/remotion-video](https://github.com/techdou-cli/remotion-video) |
| **whiteboard-video** | Whiteboard hand-drawn video generator. Three modes: SRT → full video, batch images, single image. *Adapted from YangAgent's B站 sharing.* | [techdou-cli/whiteboard-video](https://github.com/techdou-cli/whiteboard-video) |
| **ai-promo-video** | End-to-end AI promo video pipeline. Model research, marketing copy, voiceover scripts, shot-by-shot prompts for seedance/Sora/Kling/Runway/HeyGen. | [techdou-cli/ai-promo-video](https://github.com/techdou-cli/ai-promo-video) |
| **agnes-ai-generation-skill** | Call Agnes AI / Sapiens AI generation APIs for text, image, and video. | [techdou-cli/agnes-ai-generation-skill](https://github.com/techdou-cli/agnes-ai-generation-skill) |
| **boson-ai-skill** | Boson AI Higgs TTS 3 + Higgs Avatar. 102-language speech, voice cloning, talking-head avatar videos. | [techdou-cli/boson-ai-skill](https://github.com/techdou-cli/boson-ai-skill) |
| **dou-ai-course-video** | Course video editing template — full ChatCut workflow from raw lecture to polished cut. | [techdou-cli/dou-ai-course-video](https://github.com/techdou-cli/dou-ai-course-video) |
| **koubo-clean** | Talking-head video cleanup spec — trim only stumbles and fillers, never delete content. | [techdou-cli/koubo-clean](https://github.com/techdou-cli/koubo-clean) |
| **relay-studio-media** | AI image/video generation via Relay Studio reverse proxy (Seedream/Seedance). Capability-aware routing + deterministic stdlib wrapper. | [techdou-cli/relay-studio-media](https://github.com/techdou-cli/relay-studio-media) |

### 🎨 Image & Visual | 图像与视觉

| Skill | Description | Repo |
|---|---|---|
| **image2-api** | Generate and edit images through OpenAI-compatible Images API or GPT Image 2 relay. Multi-provider fallback, structured prompt compilation, reproducible metadata. | [techdou-cli/image2-api](https://github.com/techdou-cli/image2-api) |
| **edu-image-prompt** | Turn knowledge points into ready-to-paste AI image generation prompts. Education-optimized, reliable Chinese rendering. | [techdou-cli/edu-image-prompt](https://github.com/techdou-cli/edu-image-prompt) |
| **douip-illustrations** | DouKnowAI branded editorial illustrations. Orange coffee-bean IP for 公众号/小红书/博客/课程. *Adapted from helloianneo/ian-xiaohei-illustrations (MIT).* | [techdou-cli/douip-illustrations](https://github.com/techdou-cli/douip-illustrations) |
| **remove-checkerboard** | Remove fake checkerboard backgrounds (AI fake transparency) and solid/white backgrounds. Auto-detects, produces real transparent PNGs. | [techdou-cli/remove-checkerboard](https://github.com/techdou-cli/remove-checkerboard) |
| **pet-reskin** | Generate and install complete canvas-pet character skins. Supports single/multi-skin architectures, Gemini/image2-api providers. | [techdou-cli/pet-reskin](https://github.com/techdou-cli/pet-reskin) |

### 🔊 Audio & Speech | 音频语音

| Skill | Description | Repo |
|---|---|---|
| **mimo-audio-skill** | Convert lecture notes/scripts into MiMo voice broadcast audio. Modular: TTS core + optional HTML player, subtitles, ASR QA, packaging. | [techdou-cli/mimo-audio-skill](https://github.com/techdou-cli/mimo-audio-skill) |
| **media-transcribe** | Local audio/video transcription and timestamp workflow (Qwen3-ASR). Data never leaves your machine. | [techdou-cli/media-transcribe](https://github.com/techdou-cli/media-transcribe) |
| **poly-tts** | Local zero-shot voice-cloning TTS for macOS Apple Silicon — CosyVoice3 wrapper. Review-hardened: atomic output, single-instance lock, resumable install. | [techdou-cli/poly-tts](https://github.com/techdou-cli/poly-tts) |
| **qqmusic-decrypt** | Decrypt QQ Music exclusive encrypted audio (.mflac/.mgg/.qmc* families) to lossless FLAC/OGG or 320k MP3, for personal backups of owned music. | [techdou-cli/qqmusic-decrypt](https://github.com/techdou-cli/qqmusic-decrypt) |

### 📝 Document & Publishing | 文档与发布

| Skill | Description | Repo |
|---|---|---|
| **interactive-doc-builder** | Convert long technical content into interactive single-file HTML dashboards. Dark mode, search, dictionary popovers. | [techdou-cli/interactive-doc-builder](https://github.com/techdou-cli/interactive-doc-builder) |
| **chinese-professional-docx** | Create, format, and inspect editable Chinese and mixed-language Word documents. | [techdou-cli/chinese-professional-docx](https://github.com/techdou-cli/chinese-professional-docx) |
| **html-asset-toolkit** | Package HTML and static frontend builds into one portable single-file HTML. Double-click to open, zero external files. | [techdou-cli/html-asset-toolkit](https://github.com/techdou-cli/html-asset-toolkit) |
| **typora-html-enhancer** | Inject modern UI enhancements into Typora/Markdown HTML exports. Sidebar TOC, multi-theme, reading progress bar, mobile responsive. | [techdou-cli/typora-html-enhancer](https://github.com/techdou-cli/typora-html-enhancer) |
| **md-image-uploader** | Batch-upload local images in Markdown/HTML to image hosts (R2/OSS/COS/Qiniu/MinIO/B2) and rewrite paths to CDN URLs. | [techdou-cli/md-image-uploader](https://github.com/techdou-cli/md-image-uploader) |
| **surge-publish** | Publish static web projects to surge.sh CDN. Pre-flight checks, non-interactive publishing, revisions/rollback, custom domains. | [techdou-cli/surge-publish](https://github.com/techdou-cli/surge-publish) |
| **dou-tone** | Personal Chinese writing, rewriting and polishing skill: proofreading, tone-preserving polish, rewriting, genre conversion, drafting from materials. L1–L5 edit levels with scene references for reports / academia / teaching / PPT / 公众号. | [techdou-cli/dou-tone](https://github.com/techdou-cli/dou-tone) |
| **ppt-studio** | Fully offline PPT / slides / poster creation for agents — python-pptx local engine, PPTD format, PowerPoint COM visual QA, zero-dependency viewer, OMML formula rendering (pairs with omml-formula-skill). | [techdou-cli/ppt-studio](https://github.com/techdou-cli/ppt-studio) |

### 🛠️ Development Tools | 开发工具

| Skill | Description | Repo |
|---|---|---|
| **developing-coze-apps** | Plan, build, review, and package Coze Coding (扣子编程) apps, incl. single-HTML/iframe delivery. | [techdou-cli/developing-coze-apps](https://github.com/techdou-cli/developing-coze-apps) |
| **cf-ops** | Cloudflare's next-gen `cf` CLI (wrangler successor) usage skill. Safe search → schema → dry-run workflow over the full Cloudflare API: DNS, zones, Workers, WAF, R2/D1/KV. Beta pitfalls documented (silent abort on exit 0, --force ambiguity). | [techdou-cli/cf-ops](https://github.com/techdou-cli/cf-ops) |
| **wsl-operations** | Operate WSL/WSL2 from Windows: distro lifecycle, `.wslconfig`/`wsl.conf`/systemd, repair, Windows↔Linux interop, Python/Node/Docker/CUDA environments, experiments, health checks. Doctor scripts included. | [techdou-cli/wsl-operations](https://github.com/techdou-cli/wsl-operations) |

### 🔌 Integrations | 集成接入

| Skill | Description | Repo |
|---|---|---|
| **feishu-bitable** | Wire forms/data into Feishu Bitable end-to-end: self-built app setup, two-layer permissions (app scope + bot collaborator), four-key `.env` config, TypeScript wiring reference, probe self-check. Same pattern fits GitHub/Notion/钉钉 integrations. | [techdou-cli/feishu-bitable](https://github.com/techdou-cli/feishu-bitable) |

### 🗄️ Storage & Infrastructure | 存储与基础设施

| Skill | Description | Repo |
|---|---|---|
| **objstore** | S3-compatible object store client. AWS S3 / R2 / OSS / COS / MinIO / B2 / Wasabi. Bucket CRUD, sync, pre-signed URLs, multi-profile credentials. | [techdou-cli/objstore](https://github.com/techdou-cli/objstore) |

<!-- BEGIN AUTOMATIC SKILLS -->
<!-- catalog-checked: 2026-12-05 -->

<!-- END AUTOMATIC SKILLS -->

---

<a id="中文"></a>
## 中文

每个 skill 都有**独立仓库**（见下方链接），本仓库仅做索引——不重复代码。所有 skill 可移植，兼容 ZCode、Claude Code、OpenAI Codex、OpenCode 等 Agent 客户端。

### 为什么用索引型仓库？

- 一个地方发现所有 skill，按领域分类
- 每个 skill 在自己的仓库里独立版本管理
- 无代码重复，无 submodule 同步麻烦

### 安装某个 skill

在 [TechDou CLI](https://github.com/techdou-cli/techdou-cli) 里查找和安装公开技能。

```bash
npx --yes github:techdou-cli/techdou-cli list
npx --yes github:techdou-cli/techdou-cli install edu-image-prompt
```

```bash
# 把需要的 skill 克隆到 Agent 的 skills 目录
git clone https://github.com/techdou-cli/<skill-name>.git ~/.agents/skills/<skill-name>
```

具体依赖和配置见各 skill 自己的 README。

公开目录由 GitHub Actions 每小时同步。新仓库只需在组织下公开发布，并在默认分支根目录提供有效的 `SKILL.md`。

---

## 统计

- **共 42 个 skill**，覆盖模型调用与委派、学术研究、教育教学、视频生成、图像处理、音频语音、文档发布、开发工具、集成接入、存储基础设施 10 大领域
- 兼容 ZCode、Claude Code、OpenAI Codex、OpenCode 等 Agent 客户端
- README 统一风格：一句话定位 / 安装与更新 / 使用 / 场景参考 / 维护与来源
- API 密钥和本地环境配置按各仓库的说明保管。

---

## License | 协议

每个 skill 沿用各自仓库的协议（多数为 MIT，paper-reading 为 Apache-2.0）。本索引仓库本身采用 MIT。

## Author | 作者

**TechDou / 豆懂AI**
- GitHub: [@techdou](https://github.com/techdou)
- Brand: DouKnowAI / 豆懂AI
