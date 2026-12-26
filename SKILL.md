---
name: hd-animated-ppt-maker
description: 端到端通用高清生图与可编辑动画PPT制作技能。支持自选素材、参考风格、画幅尺寸（16:9/4:3/16:10/竖版/自定义）、可编辑字体（默认微软雅黑）与原生动画方案，从原始文档/教材/参考图一步生成去AI感的高清PPT图像集（ZIP）及兼容PowerPoint与WPS的有动画可编辑PPTX，也支持将已有图像PPT一比一拆解还原为可编辑动画版PPT。当用户要求根据素材与参考风格制作PPT、生成高清生图PPT并转为带动画的可编辑PPT、给课件去AI感提清晰度或将图像PPT拆解转换为微软雅黑动画版时使用。
---
# hd-animated-ppt-maker

Turn raw materials and visual style references into both a crystal-clear HD slide image pack (`.zip`) and a 1:1 editable, natively animated `.pptx` presentation compatible with Microsoft PowerPoint and WPS. Also decomposes existing image-based or static slide decks 1:1 into editable, font-unified, animated `.pptx` files.

## When to Use

- Building a complete presentation or courseware from source documents, textbooks, archives, logos, or background templates with user-chosen reference styles and slide dimensions
- Generating high-resolution slide image packs alongside 1:1 editable `.pptx` decks with native entrance animations and smooth page transitions
- Decomposing or converting image-based slides, visual slide mockups, or static PPTs into editable `Microsoft YaHei` (or user-specified font) `.pptx` files with native animations
- Refining slide decks to eliminate plastic "AI look", muddy gray shadows, dense divider lines, or missing source details

## Steps

### 0. Load Bundled Resources

Fetch `references/design-and-reconstruction-spec.md` and `scripts/pptx_pipeline.py` (via `get_skill_resources` if not already on disk, saving `pptx_pipeline.py` into your workspace `artifacts/file_generation/ttl=63d/intermediate/pptx_pipeline.py` so `execute_bash` can run it directly).

### 1. Confirm or Resolve User Parameters

Inspect all attached files first, then resolve the six configurable parameters (honoring user choices when stated, asking concisely via `ask_question` when the user wants interactive parameter selection or critical inputs are ambiguous, and applying clean defaults otherwise):

- **Source materials**: Extract 100% of concepts, key points, workflows, tables, exercises, and bundled images (such as `images/` folders or embedded `.docx`/`.pptx` media). Never drop source sections or practice items.
- **Reference style & brand assets**: Match attached header samples, background artwork, logos, or layout screenshots. If none are attached, use the clean high-contrast editorial palette (`#FFFFFF` canvas, `#0A2240` deep navy titles, `#1A56DB` cobalt and `#0891B2` cyan accents, `#F2F7FF` ice-tint fills, and `#EA580C` on `#FFF7ED` for bottom interaction bars).
- **Slide dimensions**: Default to `16:9` (`10 x 5.625 in`, `1920x1080` PNG). Support `4:3` (`10 x 7.5 in`, `1440x1080`), `16:10` (`10 x 6.25 in`, `1920x1200`), `9:16` (`5.625 x 10 in`, `1080x1920`), or custom dimensions.
- **Editable font**: Default to `Microsoft YaHei` across body text, tables, code blocks, theme schemes, and speaker notes unless the user specifies another font.
- **Animation preset**: Default to `teaching` (smooth Fade slide transition, static header/anchors, logical click-to-fade-in module groups, and bottom interaction/takeaway bar appearing last). Also support `minimal`, `detailed`, or `none`.
- **Execution path**: Run **Full Build** (materials + style -> HD slide images + animated editable `.pptx`) or **1:1 Reconstruction** (existing image/static PPT -> 1:1 editable font + rebuilt HD visuals + native animations).

### 2. Prepare Pure Canvas, Authentic Visuals & Anti-AI Assets

Follow strict anti-AI visual craft rules from `references/design-and-reconstruction-spec.md`:

1. **Purify background & lock safe zones**: When using a custom background image with bottom/edge motifs (such as watermarks, mottos, or ink-wash art), run `pptx_pipeline.py purify-bg` so the active upper canvas is pure `#FFFFFF` without gray cast, and enforce a bottom no-go safe margin so zero content overlaps the motif. Remove white bounding boxes from logos so headers sit on clean transparency.
2. **Use real assets and authentic official logos**: Prioritize original screenshots and diagrams from the user's files first. Whenever referencing real software, browsers, or brands (such as VS Code, HBuilder X, Dreamweaver, Chrome, Edge, Firefox, Python, Figma), use authentic official flat logos rather than improvised icons.
3. **Generate only natural, text-free visuals**: Batch all `image_gen:generate_image` calls in a single parallel turn, matched to target slot aspect ratios. Prompt for **natural-light real-world photography** of physical objects or clean environments, and end every prompt with *"text-free composition: absolutely no words, letters, numbers, labels, or watermarks anywhere in the image."* Never generate glossy plastic 3D renders or fake floating UI screens. Draw architecture diagrams, trees, and comparisons natively with vector PPTX shapes.

### 3. Compose Clean Vector Slides (or 1:1 Reconstruct Image Slides)

Build the presentation in Python (`python-pptx`) using subtraction layout principles:

- **Section pacing**: Give every major section/subsection (for example `1.1`, `1.2`, `1.3`) and dedicated exercise/review section its own standalone section-transition slide.
- **Header & subtraction layout**: Shift the header upward to avoid wasted top margin, left-align the title, place the transparent logo top-right, and extend header gradient accent lines across the full slide width when matching full-bleed references. Avoid card borders and dense horizontal/vertical divider lines; separate modules with whitespace and soft borderless tint blocks.
- **Code windows & interactive bars**: Present code snippets inside a compact dark macOS IDE frame (core snippet only, line numbers, syntax highlighting, callout leader lines) with a small independently named `⤢ 全览` micro-button (`Btn_FullCode_<id>`) in the top-right corner, storing full source code in speaker notes. Place audience questions or practice prompts in a bottom bar (`Interact_Bar`) and put all answers and explanations in speaker notes.
- **Shape naming hooks for exact animation grouping**: Prefix static header/background shapes with `Static_` or `Header_`, custom ordered steps (such as bottom-up architecture layers) with `Anim_G1_`, `Anim_G2_`, ..., and bottom interaction/takeaway bars with `Interact_` or `Anim_Last_`.
- **1:1 Image-PPT mode**: If the input is an existing `.pptx` that already has native shapes, preserve 100% of original HD images and geometry. If slides are flattened images, extract 1:1 bounding boxes, rebuild containers as shadow-free vector shapes, crop or cleanly regenerate non-text visuals, and place editable text boxes at exact positions.

### 4. Run Post-Processing, Native Animations & 240-DPI HD Image Export

Run `pptx_pipeline.py` to finalize the `.pptx` and generate the HD image set:

```bash
# 1. Strip muddy default shadows, normalize 100% of fonts (including theme & notes), and inject PowerPoint/WPS native animations
python3 artifacts/file_generation/ttl=63d/intermediate/pptx_pipeline.py postprocess \
  --input artifacts/file_generation/ttl=63d/intermediate/raw_deck.pptx \
  --output artifacts/file_generation/ttl=63d/output/deck_animated.pptx \
  --font "Microsoft YaHei" \
  --anim teaching

# 2. Render at 240 DPI and downsample via Lanczos to target resolution + ZIP + contact sheet
python3 artifacts/file_generation/ttl=63d/intermediate/pptx_pipeline.py export-images \
  --input artifacts/file_generation/ttl=63d/output/deck_animated.pptx \
  --outdir artifacts/file_generation/ttl=63d/intermediate/slides_png \
  --zip artifacts/file_generation/ttl=63d/output/deck_hd_images.zip \
  --aspect 16:9
```

### 5. Visual QA & Delivery

Inspect `contact_sheet.png` (and 1-2 dense slide PNGs) with `view_file` to verify:

- Zero text overflow, line-wrap collisions, or overlap with the header line or bottom background safe zone
- Pure `#FFFFFF` background clarity with zero gray shadow halos around cards or badges
- Complete coverage of source material concepts, diagrams, and exercises, plus verified counts from `postprocess` output (`shadows_removed`, `font_attrs_updated`, `click_steps`)

Fix any layout defects in a single rebuild pass, then present the final `.pptx` (and `.zip` HD image pack when requested) via `google:show_file`.

## Gotchas

- **Muddy gray borders come from theme `effectRef`**: Clearing `<a:effectLst/>` alone is not enough in `python-pptx`, because shapes inherit `<p:style><a:effectRef idx="2"/></p:style>` from the slide master. Always run `pptx_pipeline.py postprocess` so `effectRef` is zeroed to `idx="0"`.
- **ECMA-376 slide XML element order is strict**: `<p:transition>` must appear before `<p:timing>`, and both must appear after `<p:cSld>`/`<p:clrMapOvr>` and before `<p:extLst>`. Never append `<p:timing>` blindly to the end of `slide*.xml`; use `pptx_pipeline.py postprocess` to preserve valid schema order for both PowerPoint and WPS.
- **Animate only top-level `p:spTree` shapes**: Targeting nested shape IDs inside a `<p:grpSp>` breaks PowerPoint's `mainSeq` timeline. Group composite components (or keep overlapping callouts in the same `Anim_G<N>_` bounding cluster) so `pptx_pipeline.py` animates top-level shape IDs cleanly.
- **Font replacement must include theme and speaker notes**: Updating `paragraph.font.name` in `python-pptx` misses `a:ea` (East Asian typeface), table cell runs, `theme1.xml`, and `notesSlide*.xml`, causing PowerPoint or WPS to fall back to SimSun/Calibri on editing. Always normalize via `pptx_pipeline.py postprocess`.
