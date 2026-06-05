---
name: using-git-worktrees
description: "隔离功能开发，保护主分支。hermes -w 优先，手动 git 备用"
version: 1.0.0
author: Hermes Agent
license: MIT
---

# 使用 Git Worktree 隔离开发

## 快速决策

已在 worktree 内？→ 跳过创建，直接开发  
在普通分支？→ 创建隔离区  
不确定？→ 步骤 0 检测

## 步骤 0：检测现有隔离

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" && pwd -P)
# GIT_DIR != GIT_COMMON + 不是 submodule = 已在 worktree 内
```

## 步骤 1：创建隔离区

**方式 A（首选）：** `hermes -w` — Hermes 内置，自动管理  
**方式 B（会话内）：** 手动 git worktree

```bash
git check-ignore -q .worktrees || echo ".worktrees/" >> .gitignore
git worktree add ".worktrees/$BRANCH" -b "$BRANCH"
```

沙盒失败？原地工作。

## 步骤 2-3：项目设置 + 基线验证

进入 worktree 后自动检测安装依赖，跑测试。通过则报告就绪。

## 红线

- 不在已有 worktree 内再嵌套
- .worktrees/ 必须已忽略
- 基线测试失败不继续
- 能用 hermes -w 就不用手动
