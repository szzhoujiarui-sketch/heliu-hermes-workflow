---
name: using-git-worktrees
description: "需要隔离的功能开发时使用——通过 Hermes 内置 worktree 模式或手动 git worktree 确保工作区隔离。触发词：worktree/工作树/隔离开发/并行开发/新分支开发"
version: 1.0.0
author: Hermes Agent （借鉴 Superpowers using-git-worktrees）
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [git, worktree, isolation, workflow]
    triggers:
      - "worktree"
      - "工作树"
      - "隔离开发"
      - "并行开发"
      - "新分支开发"
      - "git worktree"
    related_skills: [brainstorming, writing-plans]
---

# 使用 Git Worktree 隔离开发

确保功能开发在隔离的工作区中进行，保护主分支不被意外改动。

**核心原则：先检测现有隔离，再创建。优先用 Hermes 内置机制，其次手动 git。**

## 快速决策

```
你在哪里？
  ├─ 已在 worktree 内 → 跳过创建，直接开发
  ├─ 在普通分支上 → 创建隔离工作区
  └─ 不确定 → 跑步骤 0 检测
```

## 步骤 0：检测现有隔离

**创建任何东西之前，先确认是否已经在隔离工作区：**

```bash
# 检查是否在 linked worktree 内
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)

# 排除 submodule（submodule 内 GIT_DIR != GIT_COMMON 也为真）
if [ "$GIT_DIR" != "$GIT_COMMON" ]; then
  if git rev-parse --show-superproject-working-tree >/dev/null 2>&1; then
    echo "在 submodule 内，按普通仓库处理"
  else
    echo "已在 worktree 内：$(pwd)，分支：$(git branch --show-current)"
    # → 跳过创建，直接进入开发
  fi
fi
```

使用 `terminal` 执行以上命令。

**已在 worktree 内？** → 跳过创建，直接开发。

**在普通仓库内？** → 进入步骤 1。

## 步骤 1：创建隔离工作区

### 方式 A：Hermes 内置 worktree 模式（首选）

Hermes Agent 自带 `-w` / `--worktree` 标志：

```bash
# 启动 Hermes 时自动创建隔离 worktree
hermes -w

# 或指定 skill
hermes -w -s brainstorming
```

Hermes 自动处理目录创建、分支管理、清理。这是最简单的方式。

**如果你在 Hermes 会话内（已启动）**，无法用 `hermes -w` 重启。进入方式 B。

### 方式 B：手动 git worktree

```bash
# 1. 选目录（优先级：.worktrees/ > worktrees/ > 新建 .worktrees/）
ls -d .worktrees worktrees 2>/dev/null
# 都不存在 → 用 .worktrees/

# 2. 确保已忽略
git check-ignore -q .worktrees 2>/dev/null || echo ".worktrees/" >> .gitignore

# 3. 创建 worktree
BRANCH="feature/$(echo '任务描述' | tr ' ' '-')"
git worktree add ".worktrees/$BRANCH" -b "$BRANCH"
cd ".worktrees/$BRANCH"
```

**沙盒回退：** 如果 `git worktree add` 因权限被拒绝，在当前目录原地工作即可。

## 步骤 2：项目设置

进入新 worktree 后，安装依赖：

```bash
# 自动检测并安装
[ -f package.json ] && npm install
[ -f requirements.txt ] && pip install -r requirements.txt
[ -f pyproject.toml ] && pip install -e ".[dev]"
[ -f Cargo.toml ] && cargo build
[ -f go.mod ] && go mod download
```

## 步骤 3：验证基线干净

跑测试确保一切正常：

```bash
# 自动检测测试命令
[ -f package.json ] && npm test
[ -f pyproject.toml ] && python -m pytest
[ -f Cargo.toml ] && cargo test
[ -f go.mod ] && go test ./...
```

**测试失败？** → 报告失败，询问用户是否继续。
**测试通过？** → 报告就绪："工作树已就绪，测试通过。准备开发。"

## 与 brainstorming 衔接

brainstorming 技能（完整流程）的设计展示阶段后，如果需要隔离开发：

```
brainstorming → 设计批准
            → using-git-worktrees（创建隔离区）
            → 开始实现
```

## 快速参考

| 情况 | 操作 |
|------|------|
| 已在 worktree 内 | 跳过创建 |
| 在 submodule 内 | 按普通仓库处理 |
| Hermes 启动时 | `hermes -w`（首选） |
| 会话内 | 手动 `git worktree add` |
| `.worktrees/` 存在 | 用它（已验证忽略） |
| 目录未被忽略 | 先加入 .gitignore |
| 创建时权限错误 | 原地工作 |

## 红线

| ❌ 不要 | ✅ 应该 |
|--------|--------|
| 在已有 worktree 内再嵌套创建 | 先跑步骤 0 |
| 跳过忽略验证就创建 | `git check-ignore` 确认 |
| 基线测试失败后继续 | 报告失败，询问用户 |
| 绕过 Hermes `-w` 硬用手动 git | 能用 `-w` 就优先用 |
