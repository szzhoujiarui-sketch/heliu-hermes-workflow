---
name: project-bootstrap
description: "自动检测项目技术栈，生成 HERMES.md 引导文件"
version: 1.0.0
author: Hermes Agent
license: MIT
---

# 项目引导：生成 HERMES.md

> 借鉴 Superpowers bootstrap 机制 + memory-workflow 脚手架

HERMES.md 是 Hermes Agent 优先级最高的项目引导文件（git root 向上查找）。

## 流程

1. **检测项目** — git rev-parse + 特征文件扫描（package.json/pyproject.toml/Cargo.toml 等）
2. **检查已有** — 有 HERMES.md 则展示差异，不静默覆盖
3. **匹配技能** — 技术栈→技能映射（Python→SCALE+头脑风暴，JS→SCALE+头脑风暴 等）
4. **预览确认** — read_file 展示内容，clarify 问用户
5. **写入** — write_file 写入 git root，不自动 commit
6. **验证** — ls + head 确认

## 模板结构

```markdown
# {项目名} — Hermes 项目引导

## 项目概述
- 语言/框架: {检测值}
- 构建: {命令}
- 测试: {命令}

## 必须加载的技能
- scale-engineering-methodology — SCALE 方法论
- brainstorming — 需求分析
- requesting-code-review — 代码审查
- receiving-code-review — 审查反馈

## 常用命令
### 构建 / 测试 / 代码检查

## 项目规范
### 命名 / 文件组织 / Git 规范

## 约束
- YAGNI、外科手术纪律、反惰性、Honest Delivery
```

## 特殊情况

- 已有 HERMES.md → 只展示差异，用户决定
- 检测不到项目 → 问用户类型
- 多语言 → git root 通用 + 子目录 .hermes.md
- 非 git → 放 cwd，告知非标准位置
