---
dg-publish: true
title: QwenPaw Creator Architecture & Source Code Audit
tags:
  - research
  - ai
  - ai-video
  - ai-agent
created: "2026-12-08"
updated: "2026-12-08"
---

上级：[[my_research|My Research]]　相关：[[ai_video_and_world_models_2026|2026 参考视频模型与世界模型调研]]、[[agent_principles|Agent 与 AI 原理]]、[[goodcase_ai|GoodCase.ai - AI 提示语案例复测站]]

状态：**已读源码**（基于 `agentscope-ai/QwenPaw` commit `c12cda1`，`v2.3.1b3` / Creator `v2.0.8`，截至 2026-12-08）。

# 研究问题

- 阿里 AgentScope 开源的 **QwenPaw** 及其核心视频应用插件 **QwenPaw Creator**，在源码层面究竟是如何实现「多 Agent 协同、蓝图编排、VLM 质检、时间线交互」的？哪些是真实工程创新，哪些是营销包装？
- 从商业量产与本地可控性视角看，它的架构边界与生产硬伤在哪里？
- 剥离具体产品后，哪些工程范式和 Prompt 编译经验可以直接迁移到其他 AI 短剧/视频生产管线？

# 要点

## 一句话定性

QwenPaw Creator 本质上是挂载在个人 AI 助手宿主（QwenPaw）下的 **24 万行级（后端 17.6 万行 Python + 前端 6.5 万行 TS）、纯文件系统持久化、强绑定云端多模态 API 的 Agentic 视频创作子应用**，用「单超大主控 ReAct + 纯函数派生 WorkGraph DAG + 人类决策托盘 + 三层旁路 VLM 质检」把从想法或素材到成片的流程串成闭环。主仓与 Creator 均为 **Apache-2.0** 协议（唯一非 Apache 项为按需从 jsDelivr 拉取的 `gsap@3.15.0` 动效脚本，可降级禁用）。

## 宣称核查（源码对账）

| 宣称 | 判定 | 一手源码依据 |
|---|---|---|
| 编剧、导演、视觉、动效、剪辑多 Agent 协同 | ⚠️ 部分属实 | 实为 **1 个 78KB 提示词的超大主控 ReAct**（`driver.py` 11,787 行）+ **2 个窄域子 Agent**（素材理解 `SOURCE_INTELLIGENCE`、剪辑 `AI_EDITING_DIRECTOR`）+ **1 个确定性 DAG 调度器**；视觉与 R2V 子 Agent 已退役（`subagents.py:25-28`、`specialist_tools.py:118-130`） |
| 短剧 / 剪辑 / 通用三大模式 | ⚠️ 轻度分叉 | 共用同一主控 Agent、工具清单、Schema 与 WorkGraph；仅在「是否默认先审剧本」「故事门禁」「剧本/TTS/动效提示词倾向」5 处分支（`driver.py:1201-1226`、`blueprint_readiness.py:36-68`） |
| VLM 画面质量回看与自动返工 | ✅ 已核实 | 三层旁路 VLM 审查（单产出审查 + 段级零渲染预审 + 成片 8 维对抗自审），先跑 Tier-0 客观探针再抽 ≤8 帧并做 ±500ms 反幻觉时间戳校验；但均为旁路建议器，2–3 轮上限后强制放行（`media_review.py:68-113`、`protocol.py:46-126`） |
| 选中即上下文 + 决策托盘 + 付费前确认卡 | ✅ 已核实 | 时间线选段/元素自动带入 `@` 引用上下文；`DecisionTray.tsx` 置顶阻塞审批，结构/文本变更基于 RFC 6902 JSON Pointer 逐项留/撤；生图与 R2V 提交前弹估算费用卡 |
| 支持本地化 / 可接 ComfyUI | ❌ 源码不实 | 全仓**零 ComfyUI 适配代码**。生图/生视频/ASR/TTS/数字人/Embedding 均为硬编码云端协议且视频侧含域名白名单校验，唯一自托管视频通道是 SGLang 部署的 MiniMax-H3（`models/config.py:1923-2053`、`video_model.py:59-85`） |
| 安全沙箱全链路防护 | ⚠️ 部分属实 | 宿主 OS 级沙箱默认关闭（`sandbox_enabled=False`，`config.py:3242-3252`），规则护栏 `ToolGuard`/`FileGuard` 默认开启；Creator 不走宿主护栏，靠自身 `execution_authorization` 守付费、`computer_use_enabled=false` 守桌面操作 |

## 最值得借鉴的 6 套工程机制

1. **纯函数派生 WorkGraph DAG（单一事实源）**
   - 不维护第二份任务状态表，每次从 `project.json` + 任务账本纯函数派生 `script → visual → lineup → storyboard → video → compose` 六类节点，并计算输入指纹 `dispatch_fingerprint`（`work_graph.py:59-205`）。
   - 修改剧本或替换角色图后，下游指纹自动变 `stale` 并暂停后续任务；人类在栅栏点批准后，确定性调度器（`work_scheduler.py:598-730`）不耗任何 LLM 回合直接并发派发下游生成。
2. **统一模型能力契约表 + 规范化 `[Image N]` 编译层**
   - 每个「协议 + 精确模型 ID」维护一份唯一能力契约（t2v/i2v/r2v、合法时长、分辨率、最大参考数），同一份表同时驱动设置页校验、提交前拦截和注入 Agent 的提示词。
   - Agent 写 Prompt 统一用 `[Image 1]`、`[Image 2]`，禁止写供应商原生标记（`图1`、`@image_1`、`<<<image_1>>>`），由适配层按固定顺序（`storyboard → lineup → character → scene → prop`）编译。
3. **资产一致性图谱（母版 → 衍生 → 空间群 → 阵容图）**
   - `VisualEntity` + `VisualVariant` 用 `canonical_variant_id` 锁身份母版、`derived_from_variant_id` 做同主体换装/日夜衍生；
   - **空间群锚点**（`visual:<entityId>:<variantId>`）：相邻场景（如教室与走廊）规划期一次写全 Prompt，走廊引用教室作风格锚点，WorkGraph 自动等待基准场景获准后再带图生成；
   - **多人阵容图**（`VisualCastLineup`）：锁定多角色同框相对身高与画风，支持「3 人阵容 + 第 4 人单图」增量扩编。
4. **三层旁路 VLM 质检（客观探针优先 + 反幻觉时间戳）**
   - 不直接把整段视频扔给 VLM 泛评：先跑零成本 Tier-0 探针（ffprobe / 黑帧 / 响度 / 帧统计 / 可选光流运镜与 ASR 音画对齐），再抽 ≤8 帧送 VLM 审忠实度与缺陷库；
   - 强制要求任何 `major` 缺陷必须给出通过 ±500ms 校验的证据时间戳，否则判无效，显著抑制 VLM 幻觉乱打回。
5. **Playwright 确定性逐帧动效 + 广播级 FFmpeg 混音**
   - 无 MoviePy / 无 Remotion：在无头 Chromium 中冻结 `Date.now`/`Math.random`，通过 `window.__hf = { duration, seek }` 协议实现 HTML/CSS/GSAP 字幕与信息图动效逐帧截屏（`motion_engine.py:4-95`）；
   - 合成端用 100–4000Hz 人声带通触发 `sidechaincompress` 实现 BGM 自动闪避，再走两遍线性 `loudnorm`（-16 LUFS / -1.5 TP）。
6. **两份可直接复用的实战 Prompt 规则（`SKILL.md`）**
   - **多宫格分镜必须 N×N 正方形网格**（`2×2` / `3×3`）：外层 16:9 画布若切 3×2，每格比例会畸变为 32:27；
   - **中文对白语速硬核算**：按**实际说话区间**（非整镜时长）算 3–4 字/秒，双人短镜首句在 0.3–0.8s 进、留 0.5s 尾；
   - **规避图片审核确定性误判**：制服类民用角色（如公交司机）忌写“藏蓝制服+肩章+银色帽徽”（易触发绿网必拒），改用职业线索侧写；
   - **16:9 非对称艺术身份板**：角色首次建档用大英雄全身像 + 独立多视角 + 剪影/表情/细节小研究区，替代机械等大九宫格。

## 宿主与 Tauri 打包拆解

- **插件集成方式**：Creator 虽作为 PawApp 插件挂载，但显式关闭了宿主 `chat`/`storage` 权限，前端走 `<iframe>` + `postMessage` 路由同步，后端却直接 import 了约 15 个宿主私有内部模块，属于「壳隔离、内核强耦合」的重型子应用。
- **Tauri 安装包为何 769MB → 455MB**：Windows NSIS 包内打入了 **4 套独立运行时**（PyInstaller `onedir` 后端 + 独立 `python-build-standalone` CPython + 可读 `channel-runtime` site-packages + Node.js 22），且 `v2.3.1` 瘦身靠显式剔除 `torch`/`whisper`/`triton`/外部 channel 并把本地 Whisper 改可选源码插件（`verify_optional_audio.py` 构建门禁）。安装包本身不含 Creator 插件本体。
- **Windows 升级/卸载亮点**：`manage-install-processes.ps1` 用 `Win32_Process` 严格按 `$InstallDir` 路径前缀过滤待停进程、校验 ReparsePoint 联接点、改名占位防重拉，绝不按全局进程名误杀，且保留用户数据目录。
- **轻量化源码直跑**：无需装桌面安装包，只需独立 Python 3.12 venv + `backend/dev_main.py`（FastAPI :18110）+ `ui` Vite（:5179）即可直接启动完整 Creator 前端界面。

## 生产级硬伤与边界

1. **云 API 黑盒依赖与商业激励**：除 SGLang 自托管 MiniMax-H3 外全部依赖云端 API（TTS、数字人 S2V、Embedding 强绑阿里云百炼，需 OSS 或临时上传策略传参考图 URL），无法接 ControlNet / LoRA / 3D 深度与骨骼控制图。
2. **成本熔断盲区**：付费确认卡仅统计生图与 R2V；>20 分钟素材后台自动建图的 `video_memory`（6 并发 VLM + ASR + LLM + Embedding）明确绕过付费授权，三层 VLM 自审与首轮 ~95KB 的 ReAct 主循环也未计入熔断。
3. **无专业后期工程导出**：只导出 `.mp4` 与私有 `.zip`，不支持剪映草稿、FCPXML、EDL、OTIO；前端时间线是纯 DOM `<video>`/`<img>` 叠加（播放时钟漂移容差 0.75s）。
4. **`jq_project` 编辑脆弱**：每次修改整份 `project.json` 喂外部 `jq` 子进程，LLM 语法错频发，且参数重复传 CLI 在 Windows 32KB 命令行上限下大段写入易触发 `WinError 206`。
5. **纯文件系统扩展上限**：`CrossProcessFileLock` 实为单进程线程锁（严禁多 worker）；事务快照持续膨胀曾导致 455 个事务冷启动恢复耗时 236 秒；无宿主计数回退时按 `4 bytes/token` 低估中文 token 2–3 倍。

# 我的理解

- 准备先用轻量源码模式本地跑起来实操体验，重点对照其决策托盘、WorkGraph 编排、VLM 质检与两份 Prompt 规则的真实可用性。

# 待查

- [ ] 实测：用同一份短剧分集脚本跑本地源码版 Creator，观察三层 VLM 自审的实际检出率、误报率、单集 API 消耗与时间线交互手感
- [ ] 思考：随着 `wan3.0` / `Seedance 2.5` 等全模态参考视频模型演进，「3D 预演 + 控制图/ComfyUI」与「身份板 + 空间群锚点 + R2V + VLM 自动返工」各自的最佳适用镜头边界在哪里？
- [ ] 思考：在 AI 短剧工具交互上，「节点画布」与「蓝图 + 决策托盘 + 对话精修」如何分层才既不失专业可控性又不劝退编导？

# 资料

- 官方仓库（Apache-2.0，commit `c12cda1`）：<https://github.com/agentscope-ai/QwenPaw>
- QwenPaw Creator 说明与插件清单：
  - <https://github.com/agentscope-ai/QwenPaw/blob/main/plugins/apps/qwenpaw-creator/README_zh.md>
  - <https://github.com/agentscope-ai/QwenPaw/blob/main/plugins/apps/qwenpaw-creator/plugin.json>
- 制作级 Prompt 技能文件：
  - <https://github.com/agentscope-ai/QwenPaw/blob/main/plugins/apps/qwenpaw-creator/backend/skills/professional-media-prompts/SKILL.md>
  - <https://github.com/agentscope-ai/QwenPaw/blob/main/plugins/apps/qwenpaw-creator/backend/skills/visual-asset-design/SKILL.md>
- 核心源码关键入口：
  - 主控与派生 DAG：`plugins/apps/qwenpaw-creator/backend/services/file_agent_runtime/{driver,work_graph,work_scheduler}.py`
  - 资产与项目模型：`plugins/apps/qwenpaw-creator/backend/services/project_files/models.py`
  - 三层 VLM 质检：`plugins/apps/qwenpaw-creator/backend/services/run_review/media_review.py`、`render_review/protocol.py`
  - 动效与混音合成：`plugins/apps/qwenpaw-creator/backend/services/media_files/{motion_engine,local_execution}.py`
  - 打包与 Windows 进程清理：`scripts/pack-tauri/qwenpaw.spec`、`console/src-tauri/nsis/manage-install-processes.ps1`
