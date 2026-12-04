---
dg-publish: true
title: AI 3D Scene Generation and Video Mocap Notes
tags:
  - research
  - ai
  - computer-graphics
  - 3d
created: "2026-12-04"
updated: "2026-12-04"
---

上级：[[my_research|My Research]]　相关：[[computer_graphics|Computer Graphics]]、[[agent_principles|Agent 与 AI 原理]]、[[ai_video_and_world_models_2026|参考视频模型与世界模型调研]]

状态：**已调研**（记录日期：2026-10-29 至 2026-11-01）。

# 研究问题

- LLM Agent 结合程序化算法或 Blender MCP，在 3D 场景搭建与资产管线里实际能做到哪一步？
- 基于单目视频的开源动捕管线（GVHMR + SMPL-X → Mixamo FK）在消费级显卡上的精度、速度与许可边界是什么？

# 要点

## 一、SpaceIntelligence（zenustech，2026-11-01 调研）

- **是什么**：用 LLM 智能体结合程序化算法生成完整 3D 场景的项目。
- **许可与可运行性**：**无 LICENSE**，含 Gaea 逆向代码，且依赖非公开接口，无法直接跑通——结论是**只读论文、借鉴架构思想，不搬代码**。
- **最值得借鉴的部分（`multiagent/rule_agent/` 的流程门禁设计）**：
  - SQLite 状态机管理多步生成状态；
  - 规则快照 SHA 校验与审查附图绑定 SHA（防止「审的是旧图、交的是新产物」）；
  - AST 能力目录约束可用操作；
  - 用 `sys.setprofile` 核查必需算法是否真的被调用；
  - Job Object 进程隔离控制副作用。

## 二、Blender Agent 技能包（`arjun988/blender-skills`，2026-10-29 调研）

- **形态**：全是 Markdown 规范，不含可执行 `bpy` 脚本，实际执行全部走 Blender MCP。
- **能力边界**：
  - **适合**：标准化管线任务——白盒场景、低多边形道具、减面 / LOD / UV / 导出。
  - **不适合**：主角高精度建模、绑定（Rigging）、复杂角色动画。
- **值得挑用的模块**：`export-pipeline`、`godot/unity-export`、`asset-optimization`、`lod-pipeline`、`collision-proxy`、`qa-review`。
- **可迁移结构**：总调度技能 + 专项技能 + `references/` 参考文档 + 统一走 MCP 执行层。

## 三、单目视频动捕 `mixamo-llm-mocap`（2026-10-29 实测）

- **原理流水线**：GVHMR（SMPL-X 姿态估计）→ ViTPose / MediaPipe 2D 精修 → 旋转重定向到 Mixamo FK（仅 Hips 做平移）+ 脚锁（Foot Locking）→ Blender 后台烘焙（`blender -b`）→ `eval_fidelity.py` 数值验收。名字里的 `LLM` 指由代理编排流水线，并非用大模型直接生成动作。
- **开源许可边界（关键）**：仓库本身是 MIT，但底层依赖的 **GVHMR 仅限非商用**、**SMPL-X 为研究许可**——因此**不能作为商业产品的内置功能分发**，只能作内部预演参考；但其中的重定向算法、脚锁思路与 `PITFALLS.md` 可直接借鉴，也适用于惯性动捕（如 SMPL 四元数数据）。
- **消费级显卡实测（RTX 2080 16G）**：
  - 环境：`torch 2.3.0+cu121`（含 `sm_75`）、社区版 `pytorch3d` wheel、推理走 `fp16`（非 `bf16`）；
  - 耗时与显存：10 秒 30fps 视频全流程约 **6 分钟**，显存峰值 **7.2 GB**；
  - 精度表现：肢体角误差均值 **4.9°**（头部误差 14° 偏大），着地脚滑中位数 **0**；缺点是跳跃高度会被压低。
- **踩坑记录**：Google MediaPipe `.task` 模型文件头实际以 `00 00 PK` 开头，原代码 `detect_feet.py::_is_task_file` 只认文件开头第 0 字节为 `PK`，导致误判损坏并反复重下；改为在前 8 字节内匹配 `PK\x03\x04` 即可解决。

# 我的理解



# 待查

- [ ] 用一个低多边形小道具实测「生成 → 减面 → UV → 导出 Godot」的 Blender MCP 管线
- [ ] 关注可商用的开源单目视频动捕模型（替代非商用的 GVHMR / SMPL-X 链路）

# 资料

- `arjun988/blender-skills`（GitHub 开源技能包）
- `mixamo-llm-mocap`（GitHub MIT 开源管线，底层依赖 GVHMR / SMPL-X / ViTPose / MediaPipe）
- SpaceIntelligence（zenustech，无开源许可证，仅作架构参考）
