# CodeGraph：面向 AI 编程助手的本地代码知识图谱工具

CodeGraph 是一个革命性的开源项目，旨在为新一代 AI 编程助手（如 Claude Code、Cursor、Gemini CLI 等）提供精准、高效的本地代码上下文。通过在本地对代码库进行静态分析，它构建起一个高效的 SQLite 知识图谱，从而大幅降低 AI 在理解大型项目时的 Token 消耗、调用成本并显著提升响应速度。

---

## 核心痛点：为什么需要 CodeGraph？

在日常使用 AI 辅助编程时（特别是面对中大型复杂项目），当向 AI 提问“某个接口是如何实现的？”或“修改这个函数会影响哪些模块？”时，AI 通常需要在后台执行大量的探索性操作：
* 使用 `grep` 全局搜索关键词。
* 使用 `ls` 或 `find` 遍历目录。
* 重复读取多个关联或不关联的文件。

这种“盲目探索”的方式带来了三大劣势：
1. **Token 消耗极大**：AI 反复吞入无关代码，导致 API 账单迅速飙升。
2. **响应速度缓慢**：AI 需要等待一轮又一轮的工具调用（Tool Calls）返回结果，体验卡顿。
3. **上下文迷失**：由于上下文窗口限制或无关信息的干扰，AI 容易产生幻觉或给出错误的修改建议。

**CodeGraph 的解决方案：**
它在本地对整个项目进行全量及增量的静态分析，将所有的类、方法、模块、路由以及它们之间的调用关系（谁调用了谁、依赖关系是什么）直接转换成一个 **SQLite 知识图谱数据库**。当 AI 再次遇到复杂的架构问题时，它不再需要满世界翻找文件，而是直接**一键查询本地图谱**，瞬时获取精确的图谱上下文。

根据官方针对 VS Code、Django 等大型开源项目的压测数据，集成 CodeGraph 后，AI 助手平均可以：
* 📉 **降低约 16% 的 API 费用**
* 📉 **减少 47% 的 Token 消耗**
* ⏱️ **减少 58% 的后台工具调用**（AI 反应更快、更精准）

---

## 核心特性

### 1. 100% 纯本地运行（Privacy-First）
无需配置任何云端 API 密钥。所有的代码静态分析、依赖解析、图谱构建及查询完全在你的本地机器上完成，确保商业核心代码零泄露风险。

### 2. 智能自动增量同步（Auto-sync）
内置轻量级文件监控器（File Watcher）。无论是你手动修改了代码，还是 AI 助手自动生成了新文件，CodeGraph 都会在后台静默进行增量更新，无需手动重复初始化，确保图谱数据时刻最新。

### 3. 超强的跨语言与多框架支持
* **20+ 编程语言支持**：涵盖 TypeScript, JavaScript, Python, Go, Rust, Java, C++, Swift, Kotlin 等主流语言。
* **17+ 框架路由智能识别**：它能够自动解析 Django, FastAPI, Express, Spring Boot 等框架的路由。例如，它能自动将一个 URL 路径（如 `@app.get('/api/v1/users')`）与对应的后端业务逻辑函数在图谱中连接起来，让 AI 能够直接按接口路径溯源。
* **跨语言桥接（混合开发硬核支持）**：支持 React Native, Expo, iOS 混合开发等跨语言调用链分析。如果你的项目在 JavaScript 端触发了一个事件，而底层是由 Swift/Objective-C 或 Java/Kotlin 原生实现的，CodeGraph 能够完美修复这种“断开的调用链”，让 AI 具备全局视野。

---

## 快速上手指南

CodeGraph 的设计初衷是作为 **MCP（Model Context Protocol，模型上下文协议）** 服务无缝嵌入到支持该协议的 AI 助手（如 Claude Code, Cursor 等）中。

### 第一步：安装命令行工具（CLI）
你可以通过 shell 脚本或 npm 在本地全局安装：

```bash
# 使用 cURL 安装（Mac / Linux）
curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh | sh

# 或者使用 npm 全局安装
npm i -g @colbymchenry/codegraph
```

### 第二步：自动配置 AI 助手
在终端中运行以下命令，CodeGraph 会自动检测系统中的 AI 开发工具，并将自身的 MCP 服务无缝注入进去：

```bash
codegraph install
```
*(该命令会自动处理 Cursor、Claude Code 等客户端的配置文件)*

### 第三步：初始化项目知识图谱
进入你的本地代码项目根目录，初始化图谱：

```bash
# 进入你的项目目录
cd /path/to/your-project

# 初始化图谱（此操作会在项目下生成 .codegraph/ 目录并建立本地数据库）
codegraph init
```

初始化完成后，后台监控会自动启动。接下来，你可以像往常一样在 Cursor 或 Claude Code 中对 AI 提问。AI 助手在处理与该项目相关的问题时，会自动通过 MCP 协议调用 CodeGraph，享受极致的速度与精准度。

---

## 适用场景与总结

* **强烈推荐使用**：如果你正在开发**中大型项目**、**微服务架构项目**、**前后端分离/跨语言混合项目**，且日常极度依赖 Claude Code、Cursor 或 Gemini CLI 等工具，CodeGraph 能为你带来显著的省钱、提速和准确率提升效果。
* **无需使用**：如果你目前只是在写单文件的脚本、简单的 HTML 页面，或者非常小型的 Demo 项目，AI 靠自身上下文完全可以轻松处理，则无需额外配置此工具。
