# Visual Craft, Image Rules & Editable Reconstruction Reference

## 1. User Configurable Parameters Matrix

Support user choices across any combination of the parameters below, falling back to clean defaults whenever omitted:

| Parameter | Supported Options | Default When Unspecified |
| :--- | :--- | :--- |
| **Source Materials (素材)** | Markdown/Word/PDF docs, ZIP packages with `images/`, data tables, brand logos, custom background artwork, or existing image/static PPTs | Extract 100% of key points, diagrams, steps, and exercises from provided materials |
| **Reference Style (参考风格)** | Sample slide screenshots, header images, brand guidelines, existing `.pptx` templates, or named editorial themes | Pure `#FFFFFF` canvas + deep navy `#0A2240` + cobalt `#1A56DB` / cyan `#0891B2` + warm amber `#EA580C` interaction bar |
| **Dimensions & Aspect Ratio (尺寸比例)** | `16:9` (`10 x 5.625 in`, `1920x1080`), `4:3` (`10 x 7.5 in`, `1440x1080`), `16:10` (`10 x 6.25 in`, `1920x1200`), `9:16` (`5.625 x 10 in`, `1080x1920`), or custom `W x H` | `16:9` (`10 x 5.625 in`, `1920x1080` PNG export) |
| **Editable Font (字体)** | `Microsoft YaHei` (微软雅黑), `PingFang SC`, `Source Han Sans SC`, `Calibri`, or any user-specified typeface | `Microsoft YaHei` across body, tables, code, theme, and speaker notes |
| **Animation Preset (动画方案)** | `teaching` (克制教学/演示版), `minimal` (轻量极简版), `detailed` (精细分步版), `none` (无动画) | `teaching` (Fade slide transition + grouped click fade-in + bottom bar last) |
| **Deliverables (输出物)** | Animated editable `.pptx` + HD PNG slide image pack `.zip`, or `.pptx` only | Both HD PNG slide image pack `.zip` and animated editable `.pptx` |

## 2. Anti-AI Visual Craft & Image Generation Rules

### A. Authentic Visuals Over "AI Slop"

1. **Prioritize source images first**: Whenever the user's archive or document includes screenshots, diagrams, or product images (for example `images/` folders or embedded media in `.docx`/`.pptx`), embed those real assets directly after high-res cropping or contrast cleanup. Do not replace real interface screenshots with generated illustrations.

2. **Use authentic official flat logos for software, browsers, and brands**: When a slide mentions real tools, editors, browsers, or platforms (such as VS Code, HBuilder X, Dreamweaver, Chrome, Edge, Firefox, Figma, Python, GitHub), use genuine flat vector/high-res official logos. Never use deformed AI-hallucinated app icons.

3. **Ban plastic 3D AI renders**: When generating contextual or conceptual visuals with `image_gen:generate_image`, forbid glossy 3D isometric renders, toy-like plastic textures, neon sci-fi glow, and fake floating UI screens. Prompt specifically for **natural-light real-world photography** (physical objects, clean desk/workspace/architectural scenes, natural shadows, realistic lens depth) and end prompts with: *"text-free composition: absolutely no words, letters, numbers, labels, or watermarks anywhere in the image."*

4. **Build structural diagrams natively**: Draw layered architectures, trees, VS comparisons, timelines, and flowcharts directly with crisp shadow-free native PPTX shapes and connectors so every label stays razor-sharp and 100% editable.

### B. Crystal-Clear Canvas, Subtraction Layout & Header Geometry

1. **Eliminate muddy gray haze**:
   - Purify the active content zone of custom background images to pure snow white `#FFFFFF` (`scripts/pptx_pipeline.py purify-bg`), smoothly feathering into decorative bottom or corner motifs (such as ink-wash landscapes, mottos, or brand footers).
   - Strip all default shape drop shadows (`<a:effectLst/>` and `<a:effectRef idx="0"/>` via `scripts/pptx_pipeline.py postprocess`).

2. **Respect header and footer safe zones**:
   - Shift the header block compactly toward the top edge (`y ≈ 0.22-0.30 in` on a `5.625 in` tall slide) so top whitespace is not wasted.
   - Left-align header titles; place transparent-background institutional/brand logos on the top-right (remove white bounding boxes from logos via alpha keying when needed).
   - When using a header divider rule (such as a solid-left fading-right gradient accent line), extend it full-bleed across the entire slide width (`x = 0 .. slide_width`) if matching a full-width header reference.
   - Keep a strict bottom safe zone above any background motto, watermark, or artwork so zero text, cards, or interaction bars overlap it.

3. **Subtraction layout (no grid/line clutter)**:
   - Avoid wrapping every element in bordered boxes and avoid dense horizontal/vertical divider grids.
   - Separate information through generous white space, typographic scale, and soft borderless tint fills (`#F2F7FF`, `#ECFEFF`, `#F8FAFC`).
   - Reserve one high-visibility warm accent (such as `#EA580C` on `#FFF7ED` pale fill) exclusively for bottom interactive/takeaway bars so visual focus stays immediate and uncluttered.

### C. Section Pacing, Code Windows & Speaker Notes

1. **Dedicated section divider slides**: Create an independent section-transition slide for every major section/subsection (for example `1.1`, `1.2`, `1.3`) as well as dedicated `课后练习 / 总结` sections.

2. **Refined IDE code windows + `Btn_FullCode_*` micro-button**:
   - Show only the core focal snippet (never dump full raw source files onto a slide).
   - Style code blocks as clean dark macOS IDE windows (`#1E222A` or `#0F172A` background, compact top bar with three window dots and filename tab, muted line numbers, syntax-highlighted tokens, subtle focus-line highlight band, and thin callout leader lines).
   - Add a compact, independently named micro-button (`⤢ 全览`, shape name `Btn_FullCode_<id>`) in the top-right corner of the IDE title bar so users can bind pop-up triggers later, and paste the complete source code into speaker notes.

3. **Interactive bars without answer spoilers**:
   - Place brief audience engagement prompts (`课堂互动`, `随堂抢答`, `概念找茬`, `动手思考`, `核心讨论`) in a compact bottom bar (`name="Interact_Bar"`).
   - Put all standard quiz answers, step-by-step explanations, and instructor cues into **Speaker Notes**, never spoiling answers directly on ask/exercise slides.

## 3. 1:1 Image-PPT Decomposition & Editable Reconstruction Protocol

When converting either (a) freshly designed visual slide mockups or (b) user-uploaded image/static PPTs into a 1:1 editable animated `.pptx`:

1. **Inspect underlying structure first**:
   - Unzip or inspect the input `.pptx` via `python-pptx`. If slides already contain native editable text shapes and embedded high-res rasters, preserve 100% of original image assets and vector geometry rather than re-rasterizing; run `pptx_pipeline.py postprocess` directly to unify fonts to `Microsoft YaHei`, strip unwanted shadows, and bind native animations.

2. **Decompose flattened raster slides 1:1**:
   - For slides that are single flattened images (or PDF pages), extract exact bounding boxes (`x, y, w, h` normalized to slide dimensions) for: (a) background layer, (b) flat cards/containers/lines, (c) photographic/illustrated sub-regions and icons, and (d) text blocks.
   - Rebuild cards, pills, tables, and callout lines as native shadow-free vector shapes matching sampled hex fills.
   - Crop clean photographs/screenshots from the source at full resolution, or regenerate degraded illustrations/icons cleanly via `image_gen:generate_image` (text-free) and authentic flat official logos.
   - Place every text element as a native editable text box in the target font (`Microsoft YaHei`) matching original font size, weight, color, alignment, and bounding box with `word_wrap = True` and zero overflow.

3. **Bind deterministic animations (`Shape Naming Hooks`)**:
   - Prefix background/header shapes with `Static_` or `Header_` so they stay visible on slide entry.
   - Optionally prefix body groups with `Anim_G1_`, `Anim_G2_`, ... when an exact custom reveal sequence is required (such as bottom-up architecture layers `结构 -> 表现 -> 行为`); otherwise `pptx_pipeline.py postprocess --anim teaching` automatically groups containers and overlapping annotations in natural reading order.
   - Prefix bottom interaction or summary bars with `Interact_` or `Anim_Last_` so they always appear on the final click step.
