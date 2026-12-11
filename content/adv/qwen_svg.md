---
dg-publish: true
title: Qwen-SVG - Vision, Language and Audio as Pure Code
tags:
  - research
  - ai
  - multimodal
  - svg
created: "2026-12-11"
updated: "2026-12-11"
---

上级：[[my_research|My Research]]　相关：[[ai_video_and_world_models_2026|2026 参考视频模型与世界模型调研]]、[[huawei_yinyuejia|华为音悦家]]

状态：**已核查**（论文 v1、官方博客、GitHub 仓库，信息截至 2026-12-11）。

# 研究问题

- 量子位 2026-12-10《Qwen-SVG离大谱，连声音都能Coding了》：画面、动作、字幕、声音全是 AI 写代码生成，真的吗？
- 它和之前研究的图转 SVG（百度 Unlimited-SVG）是什么关系？是同一个东西的更新吗？
- 声音怎么写成代码？声音和画面怎么同步？

# 要点

## 一句话定性

阿里 Qwen-Image 团队的**研究报告**：让模型把图像、动画、文字、声音统一写成一份 SVG 代码；声音部分把 MDCT 余弦系数写成 `<cosine>` 标签，由浏览器里的固定 JS 解码器还原波形。截至 2026-12-11 **没有权重、代码、许可证，也没有任何量化指标**。

## 不是 Unlimited-SVG 的更新

- Unlimited-SVG 是百度的图转 SVG 模型（MIT，有权重，可接 ComfyUI）。
- Qwen-SVG 是另一个团队的新项目：GitHub 仓库 2026-12-08 创建，arXiv 2026-12-09 提交 v1。二者无版本关系。

## 宣称核查

| 宣称 | 判定 | 依据 |
|---|---|---|
| 画面、动作、字幕、声音全部代码生成 | ⚠️ 格式属实，模型能力无法核实 | 官方 demo 的 SVG 源文件可下载，一个文件同时含画面和声音；看不到模型，无法确认是否一次生成、是否挑过样例 |
| 不调用外部音视频模型 | ⚠️ 仅指播放环节 | 播放只靠浏览器加固定 JS 解码器；训练与数据论文未写 |
| 107 行代码还原 73,168 个采样点 | ✅ 作者自报 | 官方博客原文，16 kHz 下约 4.6 秒 |
| 能照片转 SVG（临摹） | ⚠️ 有任务无数据 | 论文 §4.3 只有 15 组对比图，未与 Unlimited-SVG、StarVector、OmniSVG 比较 |
| 「Releasing Qwen-SVG」 | ❌ 只放了报告 | 仓库仅 3 个文件（技术报告 PDF、两份 README），无 release、无 license（2026-12-11 实查） |

## 九项任务

文字→CodeLanguage、文字→CodeImage、文字+图片→CodeImage、文字→CodeVideo、文字+图片→CodeVideo、文字+参考视频→CodeVideo、文字→CodeAudio、文字→CodeVideo+CodeAudio、文字+图片→CodeVideo+CodeAudio。

## 机制

- **CodeImage**：`<path>` 画形状，`<linearGradient>` 画光影，`<g>` 按物体分组，便于逐部件编辑。
- **CodeVideo**：`<animateTransform>` 或 CSS `@keyframes` 对分组做平移、旋转、缩放、显隐。
- **CodeLanguage**：`<text>` 排版可编辑文字；`<path>` 画书法轮廓与笔顺中线。
- **CodeAudio（C-DCT）**：
  - 16 kHz、窗长 64 ms、帧移 32 ms（N=512），每帧做 MDCT。
  - 每帧一行，如 `<cosine at="9.536s" gainOffsetDb="-20" bins="50:-9"/>`：第 50 个频点系数为 −9。
  - q9 量化：系数为 −9 到 9 的整数，解码幅度按 (|q|/9)² 平方律还原；每 16 帧共用一个组增益。
  - 底噪：固定 11 个频带的 `<band>` 能量包络，解码时用随机噪声填系数为 0 的频点。
  - 解码：逐帧合成后重叠相加。
  - 本质是被改写成文本的极低码率变换编码器；论文类比：调控制点改空间形状，调系数改时间振动。

## 声音与画面的同步

论文与博客**都没有描述同步机制**。音频每帧带绝对时间（`at="…s"`），动画关键帧也按秒或百分比写，两者靠同一文件、同一时间轴对齐，要靠模型写对时间。浏览器里 SVG 动画与 JS 音频各自启动，长片段是否漂移无说明（待核实）。

## 谱系与增量

- 图像、动画写成 SVG：StarVector、OmniSVG、Unlimited-SVG 已做过。
- MDCT：1987 年的方法，mp3、AAC 都在用。
- 真正新的只有一点：把音频编码器的码流改写成 LLM 可生成、人可读改的文本，和画面放进同一个文件。

## 局限与反方

- 零指标：无 WER、MOS、FAD，无人工评测，全是挑选样例。
- 19 级量化加 16 kHz，音质上限低；连支持方 Sonic Field 也称之为「声音的 16 kHz 余弦草图」。适合卡通配音、短音效。
- 作者自述：SVG 表达力装不下真实世界，只是初步探索。
- 官方 demo 使用哆啦A梦、蜡笔小新形象，有版权风险，离商用还远。
- qwensvg.org 未声明官方身份、不链接官方仓库、收集 API 等候名单，疑似第三方。

## 要盯的信号

1. Hugging Face 或 ModelScope 出现 Qwen-SVG 权重。
2. 出现与 Unlimited-SVG 同口径的图转 SVG 对比，以及音频 WER/MOS 数据。

# 我的理解

（留给 Aaron）

# 待查

- [ ] 权重是否放出、基座模型与参数量（论文未写）
- [ ] 下载官方 demo SVG，实测长片段音画是否漂移（待核实）
- [ ] 放出后用同一张图与 Unlimited-SVG 对比图转 SVG 效果
- [ ] 思考：声音写成代码后，人真会改 `bins="50:-9"` 吗？可编辑只对模型有意义时，和潜空间 token 区别在哪？
- [ ] 思考：卡通、动态图形场景若先被代码化表示拿下，视频画布要不要给代码类节点留位置？
- [ ] 思考：只靠样例展示的统一模型，对比各自最好的专用模型组合（图转 SVG + TTS），用什么标准判断领先？

# 资料

- [arXiv 2612.15631：Qwen-SVG 论文](https://arxiv.org/abs/2612.15631)（2026-12-09 v1，CC BY 4.0）：九项任务、C-DCT 公式与量化，§4.3 图转 SVG
- [Qwen 官方博客](https://qwen.ai/blog?id=qwen-svg)：demo 说明、107 行示例、`<cosine>` 示例、作者自述局限
- [GitHub QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)：2026-12-11 经 GitHub API 查文件、提交、license
- [CellCog 分析](https://cellcog.ai/blog/qwen-svg/)（2026-12-10）：发布状态质疑；作者为竞品公司 CEO，有利益相关
- [Sonic Field](https://sonicfield.org/qwen-svg-sound-as-code)（2026-12-10）：音质评价
- [百度 Unlimited-SVG](https://github.com/baidu/Unlimited-SVG)：对照的图转 SVG 模型
- 量子位《Qwen-SVG离大谱，连声音都能Coding了》（2026-12-10）：线索来源
