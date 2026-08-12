<p align="center">
  <img src="https://img.shields.io/badge/potatoOrchestratorSkill-v1.0-brightgreen?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/8--stage-pipeline-blue?style=for-the-badge" alt="8-stage pipeline">
  <img src="https://img.shields.io/badge/Codex-WorkBuddy-orange?style=for-the-badge" alt="Codex+WorkBuddy">
  <img src="https://img.shields.io/badge/中文-README-8A2BE2?style=for-the-badge" alt="中文">
</p>

<h1 align="center">🥔 potatoOrchestratorSkill</h1>
<h3 align="center">软件开发总调度 · 一句话想法 → 能用的产品</h3>

<p align="center">
  <strong>想到哪做到哪？做完不测就上线？换个会话全忘光？</strong><br>
  8 阶段流水线 + 验收门 + 记忆闭环，让 AI 按正确顺序把项目做完，做出来的是"能用的东西"。
</p>

---

## 💡 为什么需要总调度？

小白用 AI 做产品，最常见的三个翻车方式：

- **想到哪做到哪**：需求没说清就开写，写完发现方向错了
- **做完不测就上线**：功能是坏的，用户一用就崩
- **换个会话全忘光**：AI 不记得做到哪了，需求重讲一遍

**potatoOrchestratorSkill 改变了这个流程：**

- **8 阶段流水线**：需求 → PRD → 设计 → 架构 → 开发 → 测试 → 发布 → 监控，每阶段派对应专家
- **验收门**：每阶段干完必须过关（可勾选检查项），不过关退回返工，不硬闯下一阶段
- **记忆闭环**：每阶段开始/结束读写 project-memory.md，换会话不丢上下文
- **按项目裁剪**：小工具砍阶段，不硬走全流程

---

## 🔄 核心工作流

```
🗣 "帮我做个 XX" → 📋 初始化项目记忆 → 逐阶段派专家 → ✅ 每阶段过验收门 → 📦 能用的产品
```

### 8 个阶段（每阶段：专家 → 产出 → 验收门）

| 阶段 | 负责专家 | 产出 | 验收门（可勾选） |
|---|---|---|---|
| 0 需求澄清 | potatoRequirementSkill | 需求说明 | ☐ 三要素 ☐ 用户确认 |
| 1 PRD | potatoPRDSkill | prd.md | ☐ P0 清单 ☐ 验收标准 ☐ 不做清单 |
| 2 UX/UI 设计 | potatoDesignSkill | 设计稿 | ☐ 核心页面 ☐ 三态设计 ☐ 用户确认 |
| 3 架构 | potatoArchitectureSkill | 架构说明 | ☐ 技术栈 ☐ 模块边界 ☐ 数据/接口草案 |
| 4 开发 | potatoWebSkill 等 | 可运行代码 | ☐ 跑通 ☐ 无阻断 bug ☐ 自测通过 |
| 5 测试 | potatoQASkill | 验收报告 | ☐ P0 全过 ☐ P1 无致命 ☐ bug 排序 |
| 6 发布 | potatoPublishSkill | 安装包/产物 | ☐ 可安装 ☐ 用户验收 ☐ 回滚方案 |
| 7 监控 | potatoOpsSkill | 线上运行 | ☐ 健康检查 ☐ 无致命 ☐ 日志可查 |

### 裁剪规则（不是所有项目都走全 8 个）

- 纯网页小工具：0 → 1 → 4 → 5 → 6
- 要好看的产品：0 → 1 → 2 → 4 → 5 → 6
- 数据复杂的后台：0 → 1 → 3 → 4 → 5 → 6
- 一句话原则：**想清楚 → 做出来 → 测过 → 能交付**，永远保留，其余按项目大小裁剪

### 需求变更 & 中断恢复

- 小改动 → 当前阶段直接改；中改动 → 记 PRD 开放问题；大改动 → 回阶段 0 重新澄清
- 会话断了？读记忆文件就知道做到哪，从待办继续

---

## 🚀 快速开始

### 安装

复制整个目录到：

```bash
# Codex
cp -r potatoOrchestratorSkill ~/.codex/skills/

# WorkBuddy
cp -r potatoOrchestratorSkill ~/.workbuddy/skills/
```

> ⚠️ 依赖：本 skill 是调度器，需要先安装同系列的 13 个专家 skill（potatoRequirementSkill / potatoPRDSkill / potatoDesignSkill / potatoArchitectureSkill / potatoWebSkill / potatoDatabaseSkill / potatoAuthSkill / potatoQASkill / potatoSecuritySkill / potatoPerformanceSkill / potatoPublishSkill / potatoOpsSkill / potatoMemorySkill）。

### 使用

对 AI 说：

```text
用 potatoOrchestratorSkill 帮我做个 XX（网站/小程序/App/软件）
```

### 其他常用说法

- "用 potatoOrchestratorSkill 给我的 XX 项目做个体检"（检查旧软件 bug）
- "用 potatoOrchestratorSkill，项目做到哪一步了？"（中断恢复）

---

## 🔒 隐私与安全

- 全程只使用用户提供的项目信息；测试数据一律虚构
- 项目记忆文件只记录项目自身信息

---

## 📚 更多

- 本 skill 属于 **Potato 系列**（21 个中文开发 skill 全家桶）——它是全家的总指挥，最后发布
- License：MIT

---

## English

**potatoOrchestratorSkill — Software Development Orchestrator**

Turn "make me an app" into a working product: an 8-stage pipeline (requirement → PRD → design → architecture → dev → test → release → monitoring), each stage assigned to a specialist skill with a **checkable acceptance gate** — fail the gate, go back and rework. **Memory loop** keeps context across sessions via project-memory.md.

- Stage trimming: small tools skip design/architecture/monitoring
- Change management: small = fix now, medium = backlog, large = re-clarify
- Session recovery: read memory, continue where you left off

### Install

```bash
cp -r potatoOrchestratorSkill ~/.codex/skills/
cp -r potatoOrchestratorSkill ~/.workbuddy/skills/
```

Requires the other 13 potato skills in the same series.

### Usage

Tell your AI: "Use potatoOrchestratorSkill to build me a XX."

Part of the **Potato series** (21 Chinese dev skills). License: MIT
