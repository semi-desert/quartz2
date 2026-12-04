---
dg-publish: true
title: Reference Video Models and World Models (2026)
tags:
  - research
  - ai
  - ai-video
created: "2026-12-04"
updated: "2026-12-04"
---

上级：[[my_research|My Research]]　相关：[[goodcase_ai|GoodCase.ai - AI 提示语案例复测站]]、[[ai_3d_and_mocap_notes|AI 3D 场景与视频动捕工具调研]]

状态：**已整理**（原调研日期：2026-10-28）。标「未验证」的是推测或第三方二手资料。

# 研究问题

- 开源与商用视频模型里，哪些真正支持把**视频作为输入条件**（语义参考、续写、局部重生成、结构控制）？
- 谷歌 Genie 4 这类实时交互世界模型，在视频生成与预演工作流里的边界在哪里？

# 要点

## 核心结论

- 「只有 H3 / FastH3 能输入参考视频」的说法不准确。更准确的口径是：在**开源 / 开放权重**模型里，能同时输入图、视频、音频并做**语义参考**（主体、动作、运镜、音色）的主要只有 MiniMax H3 Ref2VA 及其 8 步蒸馏版 FastH3 OmniRef。若只需「视频作条件输入」，开源侧还有 LTX-2.5、Wan 2.2 VACE / Animate / Fun Control、SCAIL、Bernini 等。
- 商用 API 中官方支持传参考视频的主流模型包括：Seedance 2.0 / 2.5、可灵 3.0 Omni / O1、万相 wan2.6-r2v / wan2.7-r2v、LTX-2.5 API、Veo 3.1（仅续写）、Grok Imagine（仅续写）、Luma Ray3 Modify。Sora 2 API 已于 2026-09-24 关停；Vidu Q3 参考生视频只接受图片。
- **Genie 4 定位**：适合实时交互预演或堪景探索，不替代 H3 类模型出成片；具体可用性待 Gemini API 开放后再评估。

## 一、开源 / 开放权重模型（视频条件输入）

| 类型 | 模型 | 视频输入方式 | 消费级 16G 显存可行性（RTX 2080 16G 参考） |
|---|---|---|---|
| 参考生视频（语义参考） | MiniMax H3 Ref2VA | 最多 3 段视频（单段 2–15s，总长 ≤15s），另可加 9 图、3 段音频 | 有 int8 / w4a8 量化版，可跑通 |
| 参考生视频（蒸馏） | FastH3 OmniRef | 同上，8 步 | 8 步约 14 分钟 |
| 续写 / 局部重生成 | LTX-2.5 | Extend（前/后续写）、Retake（重生成片段）、关键帧插值；ComfyUI 节点含 `LTXVExtendSampler` / `LTXVInContextSampler` / `LTXVLoopingSampler` | 可本地部署 |
| V2V 结构控制 | LTX-2.5 IC-LoRA（Union：深度/姿态/边缘） | `LTXAddVideoICLoRAGuide` 接参考视频 | 可跑通 |
| V2V 控制 / 编辑 | Wan 2.2 VACE-Fun / Fun Control / Fun Camera / Animate | 控制视频、动作视频、掩码 | 官方提供 fp8 / int8 |
| 动作迁移 | Wan2.1 SCAIL | 动作视频 | 可跑通 |
| 指令编辑 / 参考编辑 | ByteDance Bernini | V2V、RV2V | 可跑通 |
| 长镜头续写 | SkyReels-V2 DF、FramePack | 以上一段尾帧或尾段为条件 | 待实测 |

## 二、商用闭源 API（参考视频支持对比）

| 模型 | 参考视频 | 限制 | 用途 | 备注 |
|---|---|---|---|---|
| **Seedance 2.5**（火山方舟） | ✓ | 最多 10 段视频，单段 2–30s，总长 ≤30s；另可加 30 图、10 段音频 | 参考生视频、编辑、前/后多轮续写 | 480p / 720p；编辑与续写强制自适应画幅；含真人人脸需素材库加白；720p 约 \$0.27/秒（不含参考视频） |
| Seedance 2.0 | ✓ | 最多 3 段，总长 ≤15s | 参考生视频 | 支持 1080p |
| **可灵 3.0 Omni** | ✓ | 最长约 15.5s | 特征参考、视频编辑、主体 | 4K、多镜头；官方称仅 Omni 和 O1 支持视频参考 |
| 可灵 O1 | ✓ | 最长约 10s | 同上 | — |
| 可灵 4.0 | 能力图标「全能参考」 | 未验证 | — | 2026-10-15 上线，API 早期访问 |
| 可灵 Motion Control | ✓ | — | 动作迁移 | 3.0 / 2.6 |
| **万相 wan2.7-r2v / wan2.6-r2v**（百炼） | ✓ | `media` 数组用 `reference_video`，提示词用「视频1」指代 | 复刻主体外观、动作和音色，最多 5 角色同框 | 720P / 1080P，2–15s；wan3.0-video 待核实 |
| LTX-2.5 API | ✓ | 输入视频最长约 21s，最高 4K | Retake、Extend | Retake 1080p 约 \$0.10/秒 |
| Veo 3.1 | 仅续写 | Gemini API 仅续写 Veo 自身产出；Vertex 可传 1–30s MP4 | 续写（每次 +7s） | — |
| Grok Imagine | 仅续写 | 2–15s MP4 | 续写 2–10s | — |
| Luma Ray3 | ✓ | — | Modify Video（V2V 风格化） | 未逐条核对 |
| Runway Aleph / Gen-4.5 | Aleph 支持视频输入（未验证 API 细节） | — | 视频编辑 | Gen-4.5 仅接受首帧 |
| Vidu Q3 | ✗ | 参考生视频仅收 1–7 张图 | — | — |
| Sora 2 | — | — | — | API 已于 2026-09-24 关停 |

## 三、选型思路

- **开源组合**：H3 / FastH3 Ref2VA（语义参考）与 LTX-2.5 Extend + IC-LoRA（续写与结构控制）互补。
- **商用路由**：Seedance 2.5 支持段数多且覆盖续写/编辑，可作主选；可灵 3.0 Omni 与万相 `wan2.7-r2v` 适合作为第二路由。
- **世界模型（Genie 4）**：关注其交互式场景探索与预演潜力，而非直接替代可控成片管线。

# 我的理解



# 待查

- [ ] 核实可灵 4.0 API 全面开放后的参考视频参数与计费口径
- [ ] 核实万相 `wan3.0-video` 全能 ID 实际能力
- [ ] 跟踪 Genie 4 经 Gemini API 开放后的延迟、可控性与计费

# 资料

- 原调研记录（2026-10-28）整理的公开对比结论；各项 API 价格与限制以各厂商最新文档为准
