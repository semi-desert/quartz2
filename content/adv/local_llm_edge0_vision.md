---
dg-publish: true
title: Edge0-145B Local Deployment and Vision Notes
tags:
  - research
  - ai
  - local-llm
created: "2026-12-04"
updated: "2026-12-04"
---

上级：[[my_research|My Research]]　相关：[[heretic_ara_and_red_teaming|Heretic ARA 流形手术与红队评测透视]]、[[minimind|MiniMind 从零训练小模型]]、[[agent_principles|Agent 与 AI 原理]]

状态：**已实测**（记录日期：2026-11-24）。

# 研究问题

- 如何在消费级 16 GB 显存（RTX 2080）上给 NVMe 卸载运行的 Edge0-145B 补齐多模态读图能力？
- 通过 OpenAI 兼容接口接入 LM Studio 等第三方客户端时，有哪些容易踩的坑？

# 要点

## 一、补齐视觉（读图）能力的方法

- `edge0-chat` 0.3.1 发行包默认不带视觉编码器可执行文件，读图需要两样东西配齐：
  1. 模型目录自带的投影权重 `mmproj-BF16.gguf`；
  2. `strata-vision.exe`——可从 `Niko1221/Strata` 发布包（如 `strata-engine-<ver>-windows-x86_64-cuda-cuda13.tar.gz`，实测 `v0.2.21` / engine `0.1.67` 可用）中单独取出，放到 `strata.exe` 同级目录，cuBLAS 复用配置里的 `lib_dirs`。
- **显存与 CPU 卸载权衡**：在 16 GB 显存上，主模型已占约 **13.2 / 16 GB**，因此配置 `args` 末尾加 `--vision`，并在 `vision` 段里设 `gpu: false`（把视觉编码器放 CPU）、`max_tokens: 1024`，避免 OOM。
- **验收标志**：服务日志 ready 行出现 `images on`，且 `/v1/models` 返回的 `input_modalities` 包含 `text,image`。实测 256×256 测试图约 **12.3 秒**正确作答。

## 二、常见踩坑

- **思考 token 吃空回答**：发请求时显式加 `"reasoning_effort": "none"`，否则模型可能把全部生成预算花在思考过程里，最终返回空正文。
- **LM Studio 0.4.23 无法给它发图**：通过 generator 插件 `fl0id/openai-compat-endpoint` 接入时，LM Studio 会报 `Model does not support image input`——根因是 SDK 1.4.0 的 generator 接口无法声明视觉能力，且该插件本身也只提取文本字段。需要发图时直接用 Edge0 自带网页端或支持标准 `image_url` 的客户端。
- **假版本命令坑**：运行 `strata.exe --version` 不会打印版本后退出，而是直接开始加载大模型并长时间阻塞；查看版本应读目录里的 `BUILD.json`。

# 我的理解



# 待查

- [ ] 测试新版 LM Studio SDK 是否已支持 generator 声明视觉（image input）能力
- [ ] 实测 `vision.gpu: true`（预计多占约 1.4 GB 显存）在 16 GB 卡上是否稳定及加速幅度（未验证）

# 资料

- `Niko1221/Strata` GitHub Releases（`strata-vision.exe` 来源，v0.2.21 / engine 0.1.67 实测）
- `fl0id/openai-compat-endpoint`（LM Studio generator 插件限制排查对象）
