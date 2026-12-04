---
dg-publish: true
title: Electron App Unpacking and Source Recovery Notes
tags:
  - research
  - reverse-engineering
  - electron
created: "2026-12-04"
updated: "2026-12-04"
---

上级：[[my_research|My Research]]　相关：[[rea_reverse_engineering|REA：AI 逆向工程 MCP]]、[[computer_science|Computer Science]]

状态：**已总结**（记录日期：2026-11-08）。仅记录通用技术原理与结构分析方法。

# 研究问题

- 在分析桌面端 Electron 应用架构时，如何快速确定其运行时版本、解开无加密的 `app.asar` 并从打包产物中恢复可读源码结构？

# 要点

## 一、快速定位运行时版本

- 直接对主可执行文件（`.exe` / 二进制）分块扫描特征字符串 `Electron/x.y.z` 与 `Chrome/x.y.z.w`，即可确认打包时使用的 Electron 与 Chromium 版本，无需运行程序。

## 二、无加密 `app.asar` 的 Pickle 头解包原理

- Electron 的 `.asar` 归档文件采用 Chromium Pickle 二进制头 + JSON 目录树 + 原始文件拼接区：
  - 前 16 字节为头部元数据，其中偏移 `12` 处的无符号 32 位小端整数（`readUInt32LE(12)`）给出了 JSON Header 字符串长度 `hs`；
  - 紧随其后的 JSON 描述了所有文件的相对路径、偏移量 `offset` 与大小 `size`；
  - 真实文件数据的基址为 `16 + hs`（按 4 字节对齐处理），据此即可在几行 Node.js 脚本内无依赖解包全部资源。

## 三、从 esbuild Bundle 还原可读目录树

- 许多现代 Electron 应用使用 `esbuild` 打包主进程或预加载脚本；如果构建配置保留了 `// <相对源码路径>` 形式的路径注释，可以按这些注释切分单文件 bundle，直接还原出接近原始结构的 `.ts` / `.js` 目录树。
- 相比直接硬读几万行的压缩单文件，按注释切分还原后的代码阅读与架构梳理效率高出一个数量级。

# 我的理解



# 待查

- [ ] 整理带 V8 字节码（bytenode / `.jsc`）或自定义加密 `asar` 场景下的分析边界与工具链

# 资料

- Electron 官方 `@electron/asar` 格式规范与 Chromium Pickle 结构
- 2026-11-08 桌面 Electron 应用结构分析实践总结
