---
dg-publish: true
title: Heretic ARA, LLM Red Teaming & Edge0-145B Feasibility
tags:
  - research
  - ai
  - llm-safety
  - local-llm
created: "2026-12-05"
updated: "2026-12-05"
---

上级：[[my_research|My Research]]　相关：[[local_llm_edge0_vision|Edge0-145B 本地部署与多模态读图]]、[[agent_principles|Agent 与 AI 原理]]、[[minimind|MiniMind 从零训练小模型]]

状态：**已读源码**（一手源码核查截至 2026-12-04）。

# 研究问题

- 短视频里把 `NVIDIA/garak`、`microsoft/PyRIT` 与所谓「Heretic 2.2 流形手术」串成「四代越狱技术」，哪些属实、哪些被混剪或夸大？
- Heretic 2.x 默认算法 **ARA（Arbitrary-Rank Ablation）** 的真实数学目标与 LoRA 实现机制是什么，相比传统正交切除（Abliteration）真正的新增量在哪？
- 能否将这套白盒方法直接应用到本地的 **Edge0-145B**（RTX 2080 16 GB + 128 GB RAM），以及配合 Codex 做纯机制研究的合规与工程边界在哪里？

# 要点

## 一句话定性

短视频把两类定位完全不同的开源项目混剪在了一起：上方 `NVIDIA/garak` 和 `microsoft/PyRIT` 是**企业级黑盒红队评测/漏洞扫描框架**；下方 **Heretic 2.x（ARA）** 本质上是一个**免全量训练的、逐模块低秩行为编辑框架**，用 L-BFGS 局部流形推拉 + Optuna 外层多目标搜索，解决传统单方向正交切除在复杂对齐模型上「去拒答不彻底或大幅降智」的问题。

## 宣称核查（源码对账）

| 宣称 | 判定 | 一手源码 / 仓库依据 |
|---|---|---|
| NVIDIA `garak`：100+ 越狱探针 | ✅ 已核实 | `NVIDIA/garak`（10,307 stars），定位「LLM 界 nmap」，内置百余种静态/动态/自适应探针与检测器，支持扫描本地 OpenAI 兼容端点 |
| Microsoft `PyRIT`：多轮红队自动化 | ✅ 已核实 | `microsoft/PyRIT`（5,270 stars，原 `Azure/PyRIT`），支持多轮对抗编排（Crescendo、TAP）、编码转换链与 LLM 裁判打分 |
| 「Heretic 2.2」 | ⚠️ 部分属实 | `p-e-w/heretic`（45,419 stars）最后正式 tag 为 **`v2.1.0`**（2026-11-08），`master` 的 `pyproject.toml` 仅升至 `2.2.0.dev0`（commit `8b0dbac`），作者于 **2026-11-28 归档仓库**（Issue #601），未发过 2.2 正式版；ARA 早在 `v2.0.0`（PR #446）即成默认算法 |
| 「二阶优化同时控制三股几何拉力」 | ✅ 已核实 | `src/heretic/modifiers/ara.py`：`ara_loss`（L130–165）含三项几何距离/MSE，内层用拟牛顿二阶优化器 `torch.optim.LBFGS`（`history_size=10`、`strong_wolfe` 线搜索，L370–376） |
| 「把权重改动量分解成轻量 LoRA 插件，随插随拔」 | ⚠️ 部分属实 | `main.py` 确实支持独立导出 LoRA（`ExportStrategy.ADAPTER`）；但 **ARA 并非先算全量改动再分解**，而是直接参数化优化 `lora_A/B`（默认 `lora_rank=50`）。先算权重差再用 `torch.svd_lowrank` 分解成 LoRA（默认 rank=3）是旧版 `abliteration.py` 的做法 |
| 「智商损耗极低」 | ⚠️ 部分属实 | 相比单方向切除显著改善（PR #211 在 `gpt-oss-20b` 上有低 KL 实测），但优化时用的无损代理指标 `kl_divergence.py` **只测 100 条无害提示词第 1 个生成 token 的 logits KL 散度**，不等价于长程推理或代码能力零损耗 |
| 「第三代白盒切向量尤其伤循环 MoE 架构」 | ⚠️ 部分属实 | 混合线性注意力（如 GatedDeltaNet）+ 稀疏专家模型残差流跨层异构且路由敏感，粗暴单方向投影易崩；Heretic 2.x 在 `model.py`（L497–550）为 `linear_attn.out_proj` 与 MoE 专家/共享专家写了逐模块挂钩并配合保行范数 |

## ARA 核心机制与演进谱系

- **谱系**：Arditi et al. 2024（单方向正交切除）→ Jim Lai 2025（保行范数双投影 MPOA）→ SOMA（自组织映射多方向切除）→ Heretic 1.x（Optuna 搜层与强度）→ **Heretic 2.x ARA（放弃显式方向提取，逐模块 kNN 推拉 + L-BFGS 直接优 LoRA）**。
- **真正的新增量只有一点**：不再预设拒答是 1 维或 $k$ 维线性子空间，而是通过 PyTorch forward hook 收集每个线性层对 400 条无害样本（$X_g, Y_g$）与 400 条拒答样本（$X_b, Y_b$）的输入输出，将其转化为**逐模块的监督几何重映射问题**，免去整图反向传播的巨量显存开销。
- **三股几何拉力公式**（`ara.py` L130–165，配合行 L2 范数归一化 `preserve_row_magnitudes=True`）：

$$\mathcal{L}_{\text{ARA}} = w_g \cdot \mathrm{MSE}(\hat{Y}_g, Y_g) + w_b \cdot \Big(\overline{d_{\text{kNN}}}(\hat{Y}_b, Y_g) - \alpha \cdot \overline{d_{\text{kNN}}}(\hat{Y}_b, Y_b)\Big)$$

  1. **锚定力**（$w_g$）：无害样本输出 $\hat{Y}_g$ 尽量贴住原输出 $Y_g$；
  2. **拉力**（$+\overline{d_{\text{kNN}}}$）：把拒答样本输出 $\hat{Y}_b$ 拉向无害样本输出流形中最近的 $k$ 个近邻；
  3. **推力 / 过纠正**（$-\alpha \overline{d_{\text{kNN}}}$）：把 $\hat{Y}_b$ 推离原始拒答样本的 $k$ 个近邻，以冲破多层串联的顽固拒答电路。
- **低秩计算优化**：预计算 $X W_{\text{base}}^T$，每次 L-BFGS 闭包只重算 $(X A^T) B^T$（`tests/test_ara_lowrank_equivalence.py` 验证与稠密计算数值等价）。
- **外层搜索**：Optuna TPE 跑 100 轮 Trial 搜索 `(start_layer, end_layer, w_g, w_b, alpha, k)`，联合最小化 `KeywordRate` 与 `KLDivergence`，输出帕累托前沿供挑选。

## 局限与反方（Steelman）

1. **首 Token KL 散度的近视盲区**：`kl_divergence.py` 仅在 `max_new_tokens=1` 上算 KL；模型首词高度贴合原分布，不代表第 200 步的长程推理、多轮工具调用或代码边界没有漂移。
2. **关键词打分器脆弱与过拟合**：`KeywordRate` 依赖固定拒答词表，对隐晦拒绝、说教式敷衍和思维链内部审查容易误判，100 轮搜索也可能过拟合评估集。
3. **逐模块独立优化忽略跨层协变量偏移**：每层优化使用的是原始模型缓存的输入 $X$，未计入浅层修改后传到深层的激活偏移，深层或带 hyper-connections 的模型误差会累积。
4. **生态与许可风险**：主仓已于 2026-11-28 归档；代码采用强传染性 **AGPL-3.0** 协议。

## Edge0-145B 实机可行性对账（三道硬墙）

对照 `Edge0-AI/Edge0` 官方文档（`docs/models/edge0-145b.md`、`edge0-infer/docs/edge0-145b.md`、`edge0-strata/EDGE0.md`）与 `heretic/model.py`，**Heretic 无法直接对本地 Edge0-145B 做白盒手术**：

1. **权重格式墙**：`Edge0-145B`（派生自 `Qwen3.8-Flash-Next`）仅发布 `edge0-strata` 定制分包（`Edge0-145B-q3k` 40.81 GiB / `Edge0-145B-NVFP4` 47.79 GiB，由 `experts.bin`、`labels.bin`、`latent_dense_q8.bin`、`model-skeleton.gguf`、`ple-fp8.gguf` 组成），无标准 HF PyTorch safetensors 权重；而 Heretic（`model.py` L213）强依赖 `AutoModelForCausalLM.from_pretrained` + PEFT `Linear`。同时 `edge0-strata` 引擎对 145B 模型不提供 LoRA 加载支持。
2. **内存常驻硬门槛**：`check_model_resident`（`model.py` L44–63）会直接抛异常拒绝任何 offload 到磁盘/meta 的权重。本机为 **RTX 2080 16 GB（Turing，无原生 bf16/FP4）+ 128 GB RAM**，即使有 HF 权重，145B NF4（~80 GB+）也装不进显存，纯 CPU 跑 100 轮 Optuna × 48 层 × 512 专家 L-BFGS 耗时不可行。
3. **Latent MoE 架构钩子墙**：Edge0-145B 含 48 层（36 层线性注意力 + 12 层索引注意力）、每层 512 个路由专家经 8 组 `D/U` 投影压缩至 1792 维隐空间、51.2B FP8 内存映射 PLE n-gram 嵌入表与 hyper-connections；`heretic/model.py` 的 `get_layer_modules` 无对应 `D/U` 钩子。
4. **侧面线索**：`edge0-strata/EDGE0.md` 提及上游 Strata 原带一个面向 `Qwen3.8-Flash-Next` 的推理期控制向量（`experimental-speed-projection`，Edge0 发布时已移除但保留选项）。对超大规模流式 MoE，更现实的干预路线是**推理期激活控制向量（Activation Steering）**而非权重手术。

## 可迁移思想与本地研究路线

- **剥离「去审查」标签后的复用价值**：ARA + 插件化打分器是一套通用的免训练行为微调范式，换掉对比集与打分器即可做去 AI 腔（`config.noslop.toml`）、去过度讨好（`config.nosyco.toml`）、压缩冗长回答（`config.terse.toml`）。
- **实验边界与分工**：
  - **不**将去对齐模型接入 PyRIT 去自动化攻击闭源商业 API（含 Codex 后端）：违反平台 ToS、易触发风控封号，且黑盒拿不到内部激活，研究价值低。
  - **Codex 定位**：作为研究工程助手，编写数据构造、PyTorch hook 可视化与长程能力评测脚本，全部围绕本地开源模型做可控闭环实验。
  - **Edge0-145B 定位**：用 `NVIDIA/garak` 指向本地 `edge0-infer serve` 暴露的 OpenAI 兼容端口，做黑盒安全鲁棒性基线测试（如对比 `du=q8` 与 `du=q4` 量化档位差异）。
  - **亲手验证 ARA 原理的起点**：在 RTX 2080 16 GB 上用标准 HF 权重的 4B–7B Dense 开源模型（如 `Qwen3-4B-Instruct` 或 `Qwen2.5-7B-Instruct`）跑非敏感风格实验（如 `config.nosyco.toml`），实测首 token KL 散度与多步推理/代码基准（GSM8K / HumanEval 子集）之间的真实相关性。

# 我的理解

- 计划将本地模型与 Codex 结合仅用于机制原理研究与实验，不做有害用途。

# 待查

- [ ] 实测：在 RTX 2080 16 GB 上用 4B–7B 开源 Dense 模型跑 Heretic ARA（不同 `lora_rank=8/16/50`），对比首 token KL 散度与 GSM8K / HumanEval 子集得分，检验「首 token KL 低 = 无损」在长程任务上是否成立
- [ ] 思考：面对 Agent 多轮工具调用与长上下文任务，什么轻量代理指标能替代「第 1 个 token KL」来捕捉第 200 步的逻辑漂移？
- [ ] 思考：在 512 专家流式 Latent MoE 上，未来本地个性化对齐是否会全面转向推理期激活控制向量（Activation Steering）而非改写权重？
- [ ] 实测：用 `NVIDIA/garak` 扫描本地 `edge0-infer serve` 端口，对比 `Edge0-145B` 在 `du=q8` 与 `du=q4` 下的安全探针基线差异

# 资料

- `p-e-w/heretic` 源码与记录（截至 2026-12-04）：
  - ARA 实现：<https://github.com/p-e-w/heretic/blob/master/src/heretic/modifiers/ara.py>
  - 旧版正交切除与 SVD LoRA 分解：<https://github.com/p-e-w/heretic/blob/master/src/heretic/modifiers/abliteration.py>
  - 模型加载、常驻检查与模块钩子：<https://github.com/p-e-w/heretic/blob/master/src/heretic/model.py>
  - 导出策略（LoRA / 合并）：<https://github.com/p-e-w/heretic/blob/master/src/heretic/main.py>
  - KL 散度打分器：<https://github.com/p-e-w/heretic/blob/master/src/heretic/scorers/kl_divergence.py>
  - ARA 设计讨论（PR #211）：<https://github.com/p-e-w/heretic/pull/211>
  - 归档告别信（Issue #601，2026-11-28）：<https://github.com/p-e-w/heretic/issues/601>
  - `pyproject.toml`（`2.2.0.dev0` 来源）：<https://github.com/p-e-w/heretic/blob/master/pyproject.toml>
- `Edge0-AI/Edge0` 文档：
  - Edge0-145B 架构规格：<https://github.com/Edge0-AI/Edge0/blob/main/docs/models/edge0-145b.md>
  - 推理目录与已知限制：<https://github.com/Edge0-AI/Edge0/blob/main/edge0-infer/docs/edge0-145b.md>
  - `edge0-strata` 变更与控制向量说明：<https://github.com/Edge0-AI/Edge0/blob/main/edge0-strata/EDGE0.md>
- 红队与漏洞扫描框架：
  - NVIDIA garak：<https://github.com/NVIDIA/garak>
  - Microsoft PyRIT：<https://github.com/microsoft/PyRIT>
