---
name: session-start
description: "配置 Hermes Agent 会话启动时的自动技能加载——让 SCALE 等核心技能在每次会话中自动生效。触发词：会话启动/自动加载技能/每次启动加载/session start/auto load"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [session, startup, auto-load, hooks, configuration]
    triggers:
      - "会话启动"
      - "自动加载技能"
      - "每次启动加载"
      - "session start"
      - "auto load"
      - "启动时加载"
    related_skills: [scale-engineering-methodology, project-bootstrap, brainstorming]
---

# 会话启动：自动加载核心技能

Hermes Agent 没有传统意义上的 SessionStart hook 系统（不同于 Claude Code 的 hooks.json）。但它有三层机制可以实现"每次会话自动加载核心技能"的效果。

## 三层机制总览

```
SOUL.md（身份层 — 始终在 prompt 中）
    ↓ 告诉 Agent 去加载技能
HERMES.md（项目层 — 从工作目录向上走到 git root）
    ↓ 列出项目必须加载的技能
CLI 标志（启动参数 — 显式指定）
    ↓ hermes -s scale-engineering-methodology
```

**三者互补，不互斥。**

## 机制 1：SOUL.md — 全局生效

**位置：** `~/.hermes/SOUL.md`
**作用：** 每个会话都注入，作为 Agent 的身份和核心行为指令。
**适用：** 希望所有项目、所有会话都遵循的规则。

### 推荐追加内容

在 SOUL.md 末尾追加以下内容，让 Agent 在每次会话中主动考虑加载 SCALE：

```markdown
## 7. 工程纪律（自动激活）

7.1 开发/修改任务时，优先加载 `scale-engineering-methodology` 技能检查适用规则。
7.2 构建新功能前，考虑加载 `brainstorming` 技能做需求分析。
7.3 改动超过 3 个文件后，考虑加载 `requesting-code-review` 派遣审查。
```

**不要直接修改 SOUL.md。** 本技能会先展示建议变更，用户确认后再 patch。

## 机制 2：HERMES.md — 项目级生效

**位置：** `{git_root}/HERMES.md`
**作用：** 只在进入该项目时加载，优先级高于 SOUL.md。
**适用：** 每个项目有独立的技能列表和规范。

### 如何生成

**已有项目：**
```
/skill project-bootstrap
```
→ 自动检测技术栈 → 生成含技能列表的 HERMES.md

**新建项目：**
在项目根目录手动创建 HERMES.md，或运行 project-bootstrap。

### 最小 HERMES.md 模板

如果只需要技能加载，最简版本：

```markdown
# 项目引导

## 必须加载的技能
- `scale-engineering-methodology` — SCALE 工程方法论
- `brainstorming` — 需求分析和方案设计
- `requesting-code-review` — 代码审查
- `receiving-code-review` — 审查反馈处理
```

## 机制 3：CLI 标志 — 启动时指定

**位置：** 命令行
**作用：** 本次会话加载指定技能。
**适用：** 临时需要、一次性会话、不想改配置。

```bash
# 启动时预加载 SCALE
hermes -s scale-engineering-methodology

# 同时加载多个
hermes -s scale-engineering-methodology,brainstorming

# 结合 worktree 模式
hermes -w -s scale-engineering-methodology
```

### Shell alias（推荐）

```bash
# 添加到 ~/.bashrc 或 ~/.zshrc
alias hermes-dev='hermes -s scale-engineering-methodology'
alias hermes-full='hermes -s scale-engineering-methodology,brainstorming'
```

## 机制 4：available_skills 中的技能触发词

Hermes 技能系统支持 trigger 关键词。当对话中出现触发词时，Agent 会自动考虑加载该技能。

**已有触发词的技能（无需额外配置）：**

| 技能 | 触发词 |
|------|--------|
| scale-engineering-methodology | 工程纪律、质量门控、反幻觉、诚实交付、SCALE方法论 |
| brainstorming | 头脑风暴、需求分析、设计方案、功能设计 |
| requesting-code-review | 代码审查、review 一下 |
| project-bootstrap | 初始化项目、bootstrap、生成 HERMES.md |

所以即使没有 SOUL.md 或 HERMES.md 配置，只要用户提到相关关键词，技能就有机会加载。

## 推荐配置组合

| 场景 | 配置 |
|------|------|
| 所有项目都遵循 SCALE | SOUL.md + 追加 §7 |
| 特定项目遵循 SCALE | HERMES.md（project-bootstrap 生成） |
| 临时需要 SCALE | `hermes -s scale-engineering-methodology` |
| 日常开发快捷方式 | shell alias `hermes-dev` |

## 实施步骤

### 对于你的 Hermes 实例

1. **（推荐）追加 SOUL.md** — 全局生效，一劳永逸
2. **（已有）各项目运行 project-bootstrap** — 项目级 HERMES.md
3. **（可选）加 shell alias** — 开发时的快捷通道

### SOUL.md 追加操作

先展示当前 SOUL.md 的最后 5 行，然后询问是否追加 §7：

```
当前 SOUL.md 末尾：
  6.1 用户要求的技能不在 available_skills 里时，自动去 ~/.hermes/skills-archived/ ...

建议追加：
  ## 7. 工程纪律（自动激活）
  7.1 开发/修改任务时，优先加载 scale-engineering-methodology 技能。
  7.2 构建新功能前，考虑加载 brainstorming 技能。
  7.3 改动超过 3 个文件后，考虑加载 requesting-code-review。

是否写入？
```

**绝不静默修改 SOUL.md。** 必须展示差异+用户确认。

## 验证

修改后，新建会话验证：

```bash
# 新会话
hermes

# 问一个开发相关问题，观察是否自动加载 SCALE
> 帮我改一下配置文件的超时时间
```

如果 Agent 在回复前加载了 `scale-engineering-methodology`，说明配置生效。

## 与 project-bootstrap 的关系

| | SOUL.md §7 | project-bootstrap |
|---|---|---|
| 范围 | 全局，所有会话 | 单个项目 |
| 配置方式 | 手动追加 | 自动检测+生成 |
| 内容 | Agent 行为规则 | 技能列表+命令+规范 |
| 互斥？ | 不互斥，互补 | 不互斥，互补 |

**两者都配最好。** SOUL.md 让 Agent 知道"应该加载技能"，HERMES.md 告诉它"这个项目具体加载哪些"。

## 红线

| ❌ | ✅ |
|----|-----|
| 静默修改 SOUL.md | 展示差异 → 用户确认 → 再改 |
| 假设不需要 SOUL.md | SOUL.md 是最强的全局生效机制 |
| 用 cron 或外部脚本模拟 hook | Hermes 不需要，三层机制已足够 |
