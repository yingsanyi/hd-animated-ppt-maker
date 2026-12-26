# hd-animated-ppt-maker

端到端通用**高清生图 + 可编辑原生动画 PPT** 制作 Skill（兼容 Gemini / Claude / Agent Skills 规范，输出文件同时兼容 **Microsoft PowerPoint** 与 **WPS 演示**）。

支持从原始文档、教材压缩包、参考风格样张一步生成**去 AI 感的高清 PPT 图像集（`.zip`）**与**全套可编辑字体（默认微软雅黑）+ 原生点击淡入动画的 `.pptx`**；也支持将已有的图像型/静态 PPT **1:1 拆解重构**为可编辑动画版 PPT。

## 核心特性

- **参数自由可配**：支持自定义源素材、参考风格/底图/Logo、画幅比例（`16:9` / `4:3` / `16:10` / `9:16` / 自定义像素）、目标可编辑字体（默认 `Microsoft YaHei` 微软雅黑）以及动画节奏方案（`teaching` 克制教学版 / `minimal` 轻量极简版 / `detailed` 精细分步版 / `none`）。
- **彻底去“AI 感”与高清去灰影**：
  - 自动将自定义底图的主内容区净化为纯雪白 `#FFFFFF`，平滑过渡并严守底部图案/校训/水印留白禁区；
  - 从底层 OOXML 同时清空 `<a:effectLst/>` 与主题 `<a:effectRef idx="0"/>`，根除默认形状渲染出的灰色模糊阴影；
  - 优先复用素材原图，软件与浏览器强制使用真实官方扁平 Logo，补配场景图严格限定为无文字的自然光实景摄影（禁用塑料感 3D AI 渲染图）；
  - 240 DPI 超采样渲染 + `LANCZOS` 精缩导出锐利高清 PNG 图像集。
- **全量字体可编辑化**：一键统一正文、代码块、表格、母版主题（`theme*.xml`）及演讲者备注（`notesSlide*.xml`）的中西文字体，避免编辑时回退为宋体或 Calibri。
- **PowerPoint & WPS 双兼容原生动画**：严格遵循 ECMA-376 元素顺序写入 `<p:transition>`（平滑淡出切换）与 `<p:timing>`（按讲解顺序分组点击淡入，底部互动/总结条压轴出现），可在「动画窗格」中直接二次微调。
- **授课与技术展示友好**：独立小节过渡页、精致深色 macOS IDE 核心代码框（右上角预留独立命名的 `⤢ 全览` 微按钮 `Btn_FullCode_*`）、底部轻量互动条，标准答案与完整源码自动藏入演讲者备注。

## 目录结构

```text
hd-animated-ppt-maker/
├── SKILL.md                                      # Skill 触发元数据与核心工作流指令
├── scripts/
│   └── pptx_pipeline.py                          # 底图纯白净化、去灰影、全量字体替换、原生动画注入与 240DPI 高清导图脚本
└── references/
    └── design-and-reconstruction-spec.md         # 参数矩阵、去 AI 感视觉规范与图像 PPT 1:1 拆解重构协议
```

## 脚本独立命令行用法

`scripts/pptx_pipeline.py` 也可作为独立 Python 工具运行（依赖 `python-pptx`、`Pillow`、`libreoffice`，可选 `pdftoppm` 或 `pypdfium2`）：

```bash
# 1. 净化自定义底图主画布为纯白 #FFFFFF（保留底部装饰/水印区）
python3 scripts/pptx_pipeline.py purify-bg \
  --input raw_bg.png \
  --output clean_bg.png \
  --pure-ratio 0.80 \
  --feather-end 0.86

# 2. 清除默认灰阴影 + 全量替换为微软雅黑 + 注入克制教学版原生动画
python3 scripts/pptx_pipeline.py postprocess \
  --input raw_deck.pptx \
  --output deck_animated.pptx \
  --font "Microsoft YaHei" \
  --anim teaching

# 3. 240 DPI 超采样导出 1920x1080 高清 PNG 图像集压缩包与排版巡检缩略图
python3 scripts/pptx_pipeline.py export-images \
  --input deck_animated.pptx \
  --outdir slides_png/ \
  --zip deck_hd_images.zip \
  --aspect 16:9
```

## License

MIT
