---
name: project-bootstrap
description: "为新项目或现有项目生成 HERMES.md 引导文件——自动检测技术栈、生成技能加载指令、建立项目级 Agent 规范。触发词：初始化项目/项目配置/bootstrap/生成 HERMES.md/项目引导"
version: 1.0.0
author: Hermes Agent （借鉴 Superpowers bootstrap + memory-workflow 脚手架）
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [bootstrap, project-setup, configuration, init]
    triggers:
      - "初始化项目"
      - "项目配置"
      - "bootstrap"
      - "生成 HERMES.md"
      - "项目引导"
      - "setup project"
      - "项目脚手架"
    related_skills: [memory-workflow, scale-engineering-methodology, brainstorming]
---

# 项目引导：生成 HERMES.md

自动检测项目技术栈，生成 `HERMES.md` 引导文件，让 Hermes Agent 在进入这个项目时自动知道：加载哪些技能、用什么命令、遵循什么规范。

## 核心前提

**HERMES.md 是 Hermes Agent 的项目级引导文件（优先级最高）**。Agent 启动时会从工作目录向上走到 git root 寻找它。放在这里的内容会在每次会话中加载。

**本技能不假设你已有 HERMES.md，也不假设没有。** 先检查，再决定怎么做。

## 流程图

```
检测项目类型
  ↓
  已有 HERMES.md？
  ├─ 是 → 展示现有内容 → 问：更新/补充/重新生成/取消
  └─ 否 → 进入生成流程
           ↓
       扫描项目特征
           ↓
       匹配技术栈 → 生成技能建议
           ↓
       预览 HERMES.md 内容 → 用户确认
           ↓
       写入文件 → 验证加载
```

## 步骤详解

### 步骤 1：检测项目类型

**必须使用 Hermes 工具，不能凭记忆判断：**

```bash
# 找 git root（HERMES.md 应该放在这里）
git rev-parse --show-toplevel
```

然后扫描项目根目录的特征文件：

| 特征文件 | 判定为 | 
|---------|--------|
| `package.json` | Node.js / TypeScript |
| `pyproject.toml`, `setup.py`, `requirements.txt` | Python |
| `Cargo.toml` | Rust |
| `go.mod` | Go |
| `pom.xml`, `build.gradle` | Java / Kotlin |
| `CMakeLists.txt` | C / C++ |
| `.sln`, `.csproj` | C# / .NET |
| `Makefile` + `.c`/`.h` | C 项目 |
| `Gemfile` | Ruby |
| `mix.exs` | Elixir |
| 多个特征文件 | 多语言混合项目 |

**用 `search_files` 找这些文件，输出实际检测结果：**

```
📋 检测结果
- Git root: /home/user/my-project
- 检测到: Python（pyproject.toml + requirements.txt）
- 框架: FastAPI（从 pyproject.toml 依赖推断）
- 测试框架: pytest
```

### 步骤 2：检查现有引导文件

```bash
# 检查项目根目录下是否有
ls -la HERMES.md .hermes.md AGENTS.md CLAUDE.md 2>/dev/null
```

**已有 HERMES.md？**
→ 展示当前内容摘要 → 用 `clarify` 问用户：
  - A. 更新（补充技能列表和命令）
  - B. 重新生成（覆盖）
  - C. 不修改，退出

**已有 AGENTS.md 或 CLAUDE.md 但没有 HERMES.md？**
→ 告知用户：「检测到 AGENTS.md/CLAUDE.md，Hermes 也会读取但优先级低于 HERMES.md。是否生成 HERMES.md 覆盖？还是基于现有文件生成？」

### 步骤 3：生成 HERMES.md 内容

**模板结构（按项目类型填空）：**

```markdown
# {项目名} — Hermes Agent 项目引导

> 自动生成于 YYYY-MM-DD。修改此文件来控制 Agent 在本项目中的行为。

## 项目概述
- **语言/框架**: {检测到的技术栈}
- **构建工具**: {npm/pip/cargo/go build/...}
- **测试框架**: {pytest/jest/cargo test/...}
- **代码风格**: {自动检测或手动填写}

## 必须加载的技能

以下技能在进入本项目的每个会话中优先加载：

- `scale-engineering-methodology` — SCALE 工程方法论（反幻觉、质量门控、Honest Delivery）
- `brainstorming` — 任何功能开发前先执行需求分析和方案对比
- `requesting-code-review` — 关键改动后派遣审查
- `receiving-code-review` — 严谨处理审查反馈
- {根据技术栈添加的技能，见下方映射表}

## 常用命令

### 构建
```bash
{项目实际的构建命令}
```

### 测试
```bash
# 运行所有测试
{项目实际的测试命令}

# 运行单个测试
{项目实际的单测命令}
```

### 代码检查
```bash
{lint/type-check 命令}
```

## 项目规范

### 命名规范
{根据语言推荐}

### 文件组织
{根据框架推荐}

### Git 规范
- 分支命名: {feature/fix/chore}-{描述}
- Commit: 遵循 Conventional Commits

## 约束

- 遵循 YAGNI：不添加用户未要求的功能
- 遵循 SCALE 外科手术纪律：不顺手重构无关代码
- 修改代码前先读现有实现（反惰性）
- 声称完成前必须跑验证（反幻觉 + Honest Delivery）
```

### 步骤 4：技术栈 → 技能映射表

| 检测到的技术 | 推荐加载的技能 |
|-------------|--------------|
| Python | scale-engineering-methodology, brainstorming |
| Python + FastAPI/Django | + (如果有 web 相关技能) |
| TypeScript/JavaScript | scale-engineering-methodology, brainstorming |
| TypeScript + React | + (如果有前端技能) |
| Rust | scale-engineering-methodology, brainstorming |
| Go | scale-engineering-methodology, brainstorming |
| 任何语言 | + requesting-code-review, receiving-code-review |

**如果项目已有自定义技能（`~/.hermes/skills/user_skills/` 中），扫描并推荐。**

### 步骤 5：预览并确认

**生成完内容后，先用 `read_file` 展示完整内容给用户看，不要直接写文件。**

用 `clarify` 确认：
- A. 写入 HERMES.md
- B. 写入 HERMES.md + 同时生成 AGENTS.md（兼容 Claude Code/Codex/Cursor）
- C. 修改某些内容再写入
- D. 取消

### 步骤 6：写入文件

用户确认后，用 `write_file` 写入 `{git_root}/HERMES.md`。

**不要 commit。** 让用户自己决定何时 commit。

### 步骤 7：验证

```bash
# 确认文件存在
ls -la {git_root}/HERMES.md

# 确认内容可读
head -20 {git_root}/HERMES.md
```

**告知用户：**
> "HERMES.md 已生成。下次在此项目目录启动 Hermes Agent 时，这些指引会自动加载。如果现在已在会话中，执行 /reload 可能不会重新读取 HERMES.md（需要新会话），建议 /new 新建会话验证。"

## 特殊情况处理

### 已有 HERMES.md

绝不静默覆盖。展示差异，让用户选择。如果差异很小（如只是新增一条技能引用），可以建议 `patch` 而非完整覆写。

### 检测不到项目类型

如果项目目录为空或没有特征文件：
→ 告知用户：「未检测到标准项目结构。请告诉我这是什么类型的项目，我来生成对应的 HERMES.md。」
→ 提供选项：Python / Node.js / Rust / Go / 通用 / 不生成

### 多语言混合项目

如 monorepo：
→ 在 git root 生成通用 HERMES.md
→ 在子目录可以生成额外的 .hermes.md（Hermes 也支持子目录级别的引导文件）

### 非 git 项目

→ 仍然可以生成，但不放在 git root。放在当前目录（cwd）。提醒用户这不是标准位置但在当前目录有效。

## 与现有技能的关系

| 技能 | 关系 |
|------|------|
| `memory-workflow` | HERMES.md 解决了"技能加载"，memory-workflow 解决"上下文保持"。互补。 |
| `brainstorming` | HERMES.md 中引用，确保每个新功能都经过设计。 |
| `code-review` 对 | HERMES.md 中引用，确保每次改动都审查。 |
| `scale-engineering-methodology` | HERMES.md 中必须引用，确保工程纪律。 |

## 红线

| 想法 | 现实 |
|------|------|
| "先看看项目再决定" | 本技能的第一步就是检测项目。按流程走。 |
| "看起来不需要 HERMES.md" | 每个项目都应该有。越复杂的项目越需要。 |
| "我自己知道怎么配" | 生成的是建议，用户可以修改。不是强制。 |
| "直接覆盖旧的就行" | 绝不。先展示差异，用户确认后再写。 |
