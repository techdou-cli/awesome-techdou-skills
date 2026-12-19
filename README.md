# awesome-techdou-skills

[English](#english) | [中文](#中文) | [封面展 · Showcase](#skill-showcase)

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

<a id="skill-showcase"></a>

## Skill Showcase | 封面展

按用途浏览公开 Skill。点击封面进入仓库，或直接选择 README 语言。

<!-- BEGIN AUTOMATIC SHOWCASE -->

[模型调用与委派](#showcase-models) · [学术研究](#showcase-research) · [教育教学](#showcase-education) · [视频生成](#showcase-video) · [图像与视觉](#showcase-image) · [音频语音](#showcase-audio) · [文档与发布](#showcase-documents) · [开发工具](#showcase-development) · [集成接入](#showcase-integrations) · [存储与基础设施](#showcase-storage)

<a id="showcase-models"></a>
### AI Models & Delegation | 模型调用与委派

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/codex-delegate"><img src="https://raw.githubusercontent.com/techdou-cli/codex-delegate/HEAD/.github/readme/techdou-show.webp?v=a0cf4cf7fc5d" width="340" alt="codex-delegate cover"></a><br><strong><a href="https://github.com/techdou-cli/codex-delegate">codex-delegate</a></strong><br><a href="https://github.com/techdou-cli/codex-delegate/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/codex-delegate/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/coze-ai-models"><img src="https://raw.githubusercontent.com/techdou-cli/coze-ai-models/HEAD/.github/readme/techdou-show.webp?v=92783d108db2" width="340" alt="coze-ai-models cover"></a><br><strong><a href="https://github.com/techdou-cli/coze-ai-models">coze-ai-models</a></strong><br><a href="https://github.com/techdou-cli/coze-ai-models/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/coze-ai-models/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/gemini-delegate"><img src="https://raw.githubusercontent.com/techdou-cli/gemini-delegate/HEAD/.github/readme/techdou-show.webp?v=49f53b1afc01" width="340" alt="gemini-delegate cover"></a><br><strong><a href="https://github.com/techdou-cli/gemini-delegate">gemini-delegate</a></strong><br><a href="https://github.com/techdou-cli/gemini-delegate/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/gemini-delegate/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/zcode-delegate"><img src="https://raw.githubusercontent.com/techdou-cli/zcode-delegate/HEAD/.github/readme/techdou-show.webp?v=c64df3b4a1d0" width="340" alt="zcode-delegate cover"></a><br><strong><a href="https://github.com/techdou-cli/zcode-delegate">zcode-delegate</a></strong><br><a href="https://github.com/techdou-cli/zcode-delegate/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/zcode-delegate/blob/HEAD/README.en.md">English</a></td>
</tr>
</table>

<a id="showcase-research"></a>
### Academic Research | 学术研究

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/download-paper-collection"><img src="https://raw.githubusercontent.com/techdou-cli/download-paper-collection/HEAD/.github/readme/techdou-show.webp?v=37a7b6e92b0d" width="340" alt="download-paper-collection cover"></a><br><strong><a href="https://github.com/techdou-cli/download-paper-collection">download-paper-collection</a></strong><br><a href="https://github.com/techdou-cli/download-paper-collection/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/download-paper-collection/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/mono-diagram"><img src="https://raw.githubusercontent.com/techdou-cli/mono-diagram/HEAD/.github/readme/techdou-show.webp?v=3d8bf0d8d1c8" width="340" alt="mono-diagram cover"></a><br><strong><a href="https://github.com/techdou-cli/mono-diagram">mono-diagram</a></strong><br><a href="https://github.com/techdou-cli/mono-diagram/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/mono-diagram/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><strong><a href="https://github.com/techdou-cli/nenu-thesis-format">nenu-thesis-format</a></strong><br><a href="https://github.com/techdou-cli/nenu-thesis-format/blob/HEAD/README.md">简体中文</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/omml-formula-skill"><img src="https://raw.githubusercontent.com/techdou-cli/omml-formula-skill/HEAD/.github/readme/techdou-show.webp?v=44f21c782869" width="340" alt="omml-formula-skill cover"></a><br><strong><a href="https://github.com/techdou-cli/omml-formula-skill">omml-formula-skill</a></strong><br><a href="https://github.com/techdou-cli/omml-formula-skill/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/omml-formula-skill/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/paper-reading"><img src="https://raw.githubusercontent.com/techdou-cli/paper-reading/HEAD/.github/readme/techdou-show.webp?v=10a6d438e0fc" width="340" alt="paper-reading cover"></a><br><strong><a href="https://github.com/techdou-cli/paper-reading">paper-reading</a></strong><br><a href="https://github.com/techdou-cli/paper-reading/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/paper-reading/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/research-paper-hub"><img src="https://raw.githubusercontent.com/techdou-cli/research-paper-hub/HEAD/.github/readme/techdou-show.webp?v=e43bd8713bc5" width="340" alt="research-paper-hub cover"></a><br><strong><a href="https://github.com/techdou-cli/research-paper-hub">research-paper-hub</a></strong><br><a href="https://github.com/techdou-cli/research-paper-hub/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/research-paper-hub/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/research-visual-analytics"><img src="https://raw.githubusercontent.com/techdou-cli/research-visual-analytics/HEAD/.github/readme/techdou-show.webp?v=bd0e14e097d5" width="340" alt="research-visual-analytics cover"></a><br><strong><a href="https://github.com/techdou-cli/research-visual-analytics">research-visual-analytics</a></strong><br><a href="https://github.com/techdou-cli/research-visual-analytics/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/research-visual-analytics/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/visualization-innovation"><img src="https://raw.githubusercontent.com/techdou-cli/visualization-innovation/HEAD/.github/readme/techdou-show.webp?v=30c9c34bcc48" width="340" alt="visualization-innovation cover"></a><br><strong><a href="https://github.com/techdou-cli/visualization-innovation">visualization-innovation</a></strong><br><a href="https://github.com/techdou-cli/visualization-innovation/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/visualization-innovation/blob/HEAD/README.en.md">English</a></td>
</tr>
</table>

<a id="showcase-education"></a>
### Education & Teaching | 教育教学

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/classroom-annotator"><img src="https://raw.githubusercontent.com/techdou-cli/classroom-annotator/HEAD/.github/readme/techdou-show.webp?v=9342d9e69225" width="340" alt="classroom-annotator cover"></a><br><strong><a href="https://github.com/techdou-cli/classroom-annotator">classroom-annotator</a></strong><br><a href="https://github.com/techdou-cli/classroom-annotator/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/classroom-annotator/blob/HEAD/README.en.md">English</a></td>
</tr>
</table>

<a id="showcase-video"></a>
### Video Generation | 视频生成

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/agnes-ai-generation-skill"><img src="https://raw.githubusercontent.com/techdou-cli/agnes-ai-generation-skill/HEAD/.github/readme/techdou-show.webp?v=658205da583a" width="340" alt="agnes-ai-generation-skill cover"></a><br><strong><a href="https://github.com/techdou-cli/agnes-ai-generation-skill">agnes-ai-generation-skill</a></strong><br><a href="https://github.com/techdou-cli/agnes-ai-generation-skill/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/agnes-ai-generation-skill/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/ai-promo-video"><img src="https://raw.githubusercontent.com/techdou-cli/ai-promo-video/HEAD/.github/readme/techdou-show.webp?v=a5b7ecb12b00" width="340" alt="ai-promo-video cover"></a><br><strong><a href="https://github.com/techdou-cli/ai-promo-video">ai-promo-video</a></strong><br><a href="https://github.com/techdou-cli/ai-promo-video/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/ai-promo-video/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/boson-ai-skill"><img src="https://raw.githubusercontent.com/techdou-cli/boson-ai-skill/HEAD/.github/readme/techdou-show.webp?v=de9f90f5be3e" width="340" alt="boson-ai-skill cover"></a><br><strong><a href="https://github.com/techdou-cli/boson-ai-skill">boson-ai-skill</a></strong><br><a href="https://github.com/techdou-cli/boson-ai-skill/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/boson-ai-skill/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/dou-ai-course-video"><img src="https://raw.githubusercontent.com/techdou-cli/dou-ai-course-video/HEAD/.github/readme/techdou-show.webp?v=602295932288" width="340" alt="dou-ai-course-video cover"></a><br><strong><a href="https://github.com/techdou-cli/dou-ai-course-video">dou-ai-course-video</a></strong><br><a href="https://github.com/techdou-cli/dou-ai-course-video/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/dou-ai-course-video/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/koubo-clean"><img src="https://raw.githubusercontent.com/techdou-cli/koubo-clean/HEAD/.github/readme/techdou-show.webp?v=700296a4de6a" width="340" alt="koubo-clean cover"></a><br><strong><a href="https://github.com/techdou-cli/koubo-clean">koubo-clean</a></strong><br><a href="https://github.com/techdou-cli/koubo-clean/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/koubo-clean/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/relay-studio-media"><img src="https://raw.githubusercontent.com/techdou-cli/relay-studio-media/HEAD/.github/readme/techdou-show.webp?v=e672127799d4" width="340" alt="relay-studio-media cover"></a><br><strong><a href="https://github.com/techdou-cli/relay-studio-media">relay-studio-media</a></strong><br><a href="https://github.com/techdou-cli/relay-studio-media/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/relay-studio-media/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/remotion-video"><img src="https://raw.githubusercontent.com/techdou-cli/remotion-video/HEAD/.github/readme/techdou-show.webp?v=28bbfadfda27" width="340" alt="remotion-video cover"></a><br><strong><a href="https://github.com/techdou-cli/remotion-video">remotion-video</a></strong><br><a href="https://github.com/techdou-cli/remotion-video/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/remotion-video/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/whiteboard-video"><img src="https://raw.githubusercontent.com/techdou-cli/whiteboard-video/HEAD/.github/readme/techdou-show.webp?v=ea80dfb8decd" width="340" alt="whiteboard-video cover"></a><br><strong><a href="https://github.com/techdou-cli/whiteboard-video">whiteboard-video</a></strong><br><a href="https://github.com/techdou-cli/whiteboard-video/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/whiteboard-video/blob/HEAD/README.en.md">English</a></td>
</tr>
</table>

<a id="showcase-image"></a>
### Image & Visual | 图像与视觉

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/douip-illustrations"><img src="https://raw.githubusercontent.com/techdou-cli/douip-illustrations/HEAD/assets/examples/02-product-cover.webp?v=37dfaafe5d03" width="340" alt="douip-illustrations cover"></a><br><strong><a href="https://github.com/techdou-cli/douip-illustrations">douip-illustrations</a></strong><br><a href="https://github.com/techdou-cli/douip-illustrations/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/douip-illustrations/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/edu-image-prompt"><img src="https://raw.githubusercontent.com/techdou-cli/edu-image-prompt/HEAD/.github/readme/techdou-show.webp?v=397e971dd8a1" width="340" alt="edu-image-prompt cover"></a><br><strong><a href="https://github.com/techdou-cli/edu-image-prompt">edu-image-prompt</a></strong><br><a href="https://github.com/techdou-cli/edu-image-prompt/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/edu-image-prompt/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/image2-api"><img src="https://raw.githubusercontent.com/techdou-cli/image2-api/HEAD/.github/readme/techdou-show.webp?v=6c88676bac5a" width="340" alt="image2-api cover"></a><br><strong><a href="https://github.com/techdou-cli/image2-api">image2-api</a></strong><br><a href="https://github.com/techdou-cli/image2-api/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/image2-api/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/pet-reskin"><img src="https://raw.githubusercontent.com/techdou-cli/pet-reskin/HEAD/.github/readme/techdou-show.webp?v=4b4ba820c9ce" width="340" alt="pet-reskin cover"></a><br><strong><a href="https://github.com/techdou-cli/pet-reskin">pet-reskin</a></strong><br><a href="https://github.com/techdou-cli/pet-reskin/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/pet-reskin/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/remove-checkerboard"><img src="https://raw.githubusercontent.com/techdou-cli/remove-checkerboard/HEAD/.github/readme/techdou-show.webp?v=3823557c328d" width="340" alt="remove-checkerboard cover"></a><br><strong><a href="https://github.com/techdou-cli/remove-checkerboard">remove-checkerboard</a></strong><br><a href="https://github.com/techdou-cli/remove-checkerboard/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/remove-checkerboard/blob/HEAD/README.en.md">English</a></td>
</tr>
</table>

<a id="showcase-audio"></a>
### Audio & Speech | 音频语音

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/media-transcribe"><img src="https://raw.githubusercontent.com/techdou-cli/media-transcribe/HEAD/.github/readme/techdou-show.webp?v=4953fc1bae13" width="340" alt="media-transcribe cover"></a><br><strong><a href="https://github.com/techdou-cli/media-transcribe">media-transcribe</a></strong><br><a href="https://github.com/techdou-cli/media-transcribe/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/media-transcribe/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/mimo-audio-skill"><img src="https://raw.githubusercontent.com/techdou-cli/mimo-audio-skill/HEAD/.github/readme/techdou-show.webp?v=34458b1c8a4c" width="340" alt="mimo-audio-skill cover"></a><br><strong><a href="https://github.com/techdou-cli/mimo-audio-skill">mimo-audio-skill</a></strong><br><a href="https://github.com/techdou-cli/mimo-audio-skill/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/mimo-audio-skill/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/poly-tts"><img src="https://raw.githubusercontent.com/techdou-cli/poly-tts/HEAD/.github/readme/techdou-show.webp?v=1bc411616a9d" width="340" alt="poly-tts cover"></a><br><strong><a href="https://github.com/techdou-cli/poly-tts">poly-tts</a></strong><br><a href="https://github.com/techdou-cli/poly-tts/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/poly-tts/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/qqmusic-decrypt"><img src="https://raw.githubusercontent.com/techdou-cli/qqmusic-decrypt/HEAD/.github/readme/techdou-show.webp?v=3dfe3634b333" width="340" alt="qqmusic-decrypt cover"></a><br><strong><a href="https://github.com/techdou-cli/qqmusic-decrypt">qqmusic-decrypt</a></strong><br><a href="https://github.com/techdou-cli/qqmusic-decrypt/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/qqmusic-decrypt/blob/HEAD/README.en.md">English</a></td>
</tr>
</table>

<a id="showcase-documents"></a>
### Document & Publishing | 文档与发布

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/chinese-professional-docx"><img src="https://raw.githubusercontent.com/techdou-cli/chinese-professional-docx/HEAD/.github/readme/techdou-show.webp?v=2135aec09a86" width="340" alt="chinese-professional-docx cover"></a><br><strong><a href="https://github.com/techdou-cli/chinese-professional-docx">chinese-professional-docx</a></strong><br><a href="https://github.com/techdou-cli/chinese-professional-docx/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/chinese-professional-docx/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/dou-tone"><img src="https://raw.githubusercontent.com/techdou-cli/dou-tone/HEAD/.github/readme/techdou-show.webp?v=e997ec916757" width="340" alt="dou-tone cover"></a><br><strong><a href="https://github.com/techdou-cli/dou-tone">dou-tone</a></strong><br><a href="https://github.com/techdou-cli/dou-tone/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/dou-tone/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/html-asset-toolkit"><img src="https://raw.githubusercontent.com/techdou-cli/html-asset-toolkit/HEAD/.github/readme/techdou-show.webp?v=29ef3fb249d5" width="340" alt="html-asset-toolkit cover"></a><br><strong><a href="https://github.com/techdou-cli/html-asset-toolkit">html-asset-toolkit</a></strong><br><a href="https://github.com/techdou-cli/html-asset-toolkit/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/html-asset-toolkit/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/interactive-doc-builder"><img src="https://raw.githubusercontent.com/techdou-cli/interactive-doc-builder/HEAD/.github/readme/techdou-show.webp?v=8758572ac229" width="340" alt="interactive-doc-builder cover"></a><br><strong><a href="https://github.com/techdou-cli/interactive-doc-builder">interactive-doc-builder</a></strong><br><a href="https://github.com/techdou-cli/interactive-doc-builder/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/interactive-doc-builder/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/md-image-uploader"><img src="https://raw.githubusercontent.com/techdou-cli/md-image-uploader/HEAD/.github/readme/techdou-show.webp?v=0f819dea23c0" width="340" alt="md-image-uploader cover"></a><br><strong><a href="https://github.com/techdou-cli/md-image-uploader">md-image-uploader</a></strong><br><a href="https://github.com/techdou-cli/md-image-uploader/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/md-image-uploader/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/ppt-studio"><img src="https://raw.githubusercontent.com/techdou-cli/ppt-studio/HEAD/.github/readme/techdou-show.webp?v=596c3651a115" width="340" alt="ppt-studio cover"></a><br><strong><a href="https://github.com/techdou-cli/ppt-studio">ppt-studio</a></strong><br><a href="https://github.com/techdou-cli/ppt-studio/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/ppt-studio/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/surge-publish"><img src="https://raw.githubusercontent.com/techdou-cli/surge-publish/HEAD/.github/readme/techdou-show.webp?v=06265b2f1d7c" width="340" alt="surge-publish cover"></a><br><strong><a href="https://github.com/techdou-cli/surge-publish">surge-publish</a></strong><br><a href="https://github.com/techdou-cli/surge-publish/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/surge-publish/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/typora-html-enhancer"><img src="https://raw.githubusercontent.com/techdou-cli/typora-html-enhancer/HEAD/.github/readme/techdou-show.webp?v=4572ff143572" width="340" alt="typora-html-enhancer cover"></a><br><strong><a href="https://github.com/techdou-cli/typora-html-enhancer">typora-html-enhancer</a></strong><br><a href="https://github.com/techdou-cli/typora-html-enhancer/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/typora-html-enhancer/blob/HEAD/README.en.md">English</a></td>
</tr>
</table>

<a id="showcase-development"></a>
### Development Tools | 开发工具

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/cf-ops"><img src="https://raw.githubusercontent.com/techdou-cli/cf-ops/HEAD/.github/readme/techdou-show.webp?v=3511775c5df7" width="340" alt="cf-ops cover"></a><br><strong><a href="https://github.com/techdou-cli/cf-ops">cf-ops</a></strong><br><a href="https://github.com/techdou-cli/cf-ops/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/cf-ops/blob/HEAD/README.en.md">English</a></td>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/developing-coze-apps"><img src="https://raw.githubusercontent.com/techdou-cli/developing-coze-apps/HEAD/.github/readme/techdou-show.webp?v=a31ac2524696" width="340" alt="developing-coze-apps cover"></a><br><strong><a href="https://github.com/techdou-cli/developing-coze-apps">developing-coze-apps</a></strong><br><a href="https://github.com/techdou-cli/developing-coze-apps/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/developing-coze-apps/blob/HEAD/README.en.md">English</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/wsl-operations"><img src="https://raw.githubusercontent.com/techdou-cli/wsl-operations/HEAD/.github/readme/techdou-show.webp?v=d20f3211e314" width="340" alt="wsl-operations cover"></a><br><strong><a href="https://github.com/techdou-cli/wsl-operations">wsl-operations</a></strong><br><a href="https://github.com/techdou-cli/wsl-operations/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/wsl-operations/blob/HEAD/README.en.md">English</a></td>
</tr>
</table>

<a id="showcase-integrations"></a>
### Integrations | 集成接入

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/feishu-bitable"><img src="https://raw.githubusercontent.com/techdou-cli/feishu-bitable/HEAD/.github/readme/techdou-show.webp?v=f26dc4d7e5b3" width="340" alt="feishu-bitable cover"></a><br><strong><a href="https://github.com/techdou-cli/feishu-bitable">feishu-bitable</a></strong><br><a href="https://github.com/techdou-cli/feishu-bitable/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/feishu-bitable/blob/HEAD/README.en.md">English</a></td>
</tr>
</table>

<a id="showcase-storage"></a>
### Storage & Infrastructure | 存储与基础设施

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/techdou-cli/objstore"><img src="https://raw.githubusercontent.com/techdou-cli/objstore/HEAD/.github/readme/techdou-show.webp?v=dad463f8e683" width="340" alt="objstore cover"></a><br><strong><a href="https://github.com/techdou-cli/objstore">objstore</a></strong><br><a href="https://github.com/techdou-cli/objstore/blob/HEAD/README.md">简体中文</a> · <a href="https://github.com/techdou-cli/objstore/blob/HEAD/README.en.md">English</a></td>
</tr>
</table>

<!-- END AUTOMATIC SHOWCASE -->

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
<!-- catalog-checked: 2026-12-19 -->

### More public skills | 其他公开技能

| Skill | Description | Repo |
|---|---|---|
| **nenu-thesis-format** | 东北师范大学硕博学位论文排版与审查 Agent Skill，支持自然科学、人文社科和英文模板、Word 生成、交叉引用与格式核查。 | [techdou-cli/nenu-thesis-format](https://github.com/techdou-cli/nenu-thesis-format) |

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

公开目录和封面展由 GitHub Actions 每小时同步。组织内的公开非 Fork 仓库在默认分支根目录提供有效的 `SKILL.md` 后，即可自动收录。中文说明放在 `README.md` 或 `README.zh-CN.md`，英文说明可用 `README.en.md`。在 README 首屏引用同仓库内的封面图即可显示；缺少封面或某种语言的项目仍会显示已有入口。

---

## 统计

- **共 43 个 skill**，覆盖模型调用与委派、学术研究、教育教学、视频生成、图像处理、音频语音、文档发布、开发工具、集成接入、存储基础设施 10 大领域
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
