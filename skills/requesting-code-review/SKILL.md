---
name: requesting-code-review
description: "完成任务、实现重要功能或合并前使用——派遣审查 agent 在问题扩散之前发现它们"
version: 1.0.0
author: Hermes Agent （借鉴 Superpowers requesting-code-review + SCALE 方法论）
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [code-review, quality, delegation]
    triggers:
      - "代码审查"
      - "code review"
      - "审查一下"
      - "review 一下"
    related_skills: [receiving-code-review, scale-engineering-methodology]
---

# 请求代码审查

派遣代码审查子 agent，在问题扩散之前发现它们。审查者获得的是精心组织的评估上下文——不是你的会话历史。这样可以让审查者专注于工作成果，同时保留你自己的上下文。

**核心原则：早审查，勤审查。**

## 何时请求审查

**必须审查：**
- 每个独立任务完成后
- 完成重要功能后
- 合并到 main 之前
- 连续修改超过 3 个文件后

**可选但有价值：**
- 卡住时（换个视角）
- 重构之前（建立基线）
- 修复复杂 bug 之后

## 如何请求

### 1. 确定审查范围

**必须先拿到真实 git 数据，不能凭记忆：**

```bash
# 方式 A：自上次 commit 以来的所有变更
BASE_SHA=$(git rev-parse HEAD~1)
HEAD_SHA=$(git rev-parse HEAD)

# 方式 B：自某个分支以来的变更
BASE_SHA=$(git merge-base main HEAD)
HEAD_SHA=$(git rev-parse HEAD)

# 方式 C：查看当前变更范围
git diff --stat $BASE_SHA..$HEAD_SHA
```

使用 `terminal` 执行以上命令，拿到真实的 SHA 值。

### 2. 派遣审查 agent

**使用 Hermes 的 `delegate_task` 工具：**

```
delegate_task(
    goal="代码审查：{一句话描述改了什么}",
    context="审查范围: {BASE_SHA}..{HEAD_SHA}
需求/计划: {关联的设计文档或需求描述}

请按以下标准审查：
1. 正确性 — 代码是否实现了预期功能？
2. 完整性 — 是否有遗漏的边界情况、错误处理？
3. 清晰度 — 命名是否合理？结构是否清晰？
4. 安全性 — 是否有安全风险（注入、泄露、权限）？
5. 性能 — 是否有明显的性能问题？
6. 测试 — 是否有足够的测试覆盖？

输出格式：按严重程度分级（🔴 Critical / 🟡 Important / 🔵 Minor），
每项附具体文件路径和行号。最后给出总体评估（可以继续 / 需要修复）。",
    toolsets=["terminal", "file"]
)
```

**关键参数说明：**
- `goal` — 一句话说明审查什么
- `context` — 包含 BASE_SHA、HEAD_SHA、需求文档引用
- `toolsets` — terminal（执行 git diff）+ file（读取文件）

### 3. 处理反馈

| 级别 | 处理方式 |
|------|---------|
| 🔴 Critical | **立即修复**，修复后重新审查 |
| 🟡 Important | **在继续之前修复**，不带着已知问题推进 |
| 🔵 Minor | 记录下来，可以稍后处理 |
| 💬 Suggestion | 评估是否采纳，可讨论 |

### 4. 如果审查者有误

用技术理由反驳，不是情绪化防御：
- 展示证明代码正确的测试结果
- 引用现有代码中已存在的模式
- 说明技术栈/平台限制
- 要求澄清不明确的问题

**加载 `receiving-code-review` 技能来处理反馈。**

## 审查模板

派遣时使用的完整 context 模板：

```
审查范围: {BASE_SHA}..{HEAD_SHA}
需求/计划: {设计文档路径或需求描述}

请审查此次变更。按以下维度逐项检查：

1. 正确性 — 代码是否实现了预期功能？逻辑是否有误？
2. 完整性 — 边界情况、错误处理、空值检查是否覆盖？
3. 清晰度 — 命名是否合理？注释是否必要且准确？
4. 安全性 — 是否有注入风险、密钥泄露、权限漏洞？
5. 性能 — 是否有 N+1 查询、不必要的循环、内存问题？
6. 测试 — 关键路径是否有测试？测试是否真正验证了行为？

输出格式：

🔴 Critical:
- [路径:行号] 问题描述 → 建议修复方式

🟡 Important:
- [路径:行号] 问题描述 → 建议修复方式

🔵 Minor:
- [路径:行号] 问题描述 → 建议修复方式

💡 Suggestions:
- 可选改进建议

📊 总体评估: [可以继续 / 需要修复 / 建议重构]
```

## 与工作流集成

**开发中：**
- 每完成一个独立任务 → 审查
- 修复后再进入下一个任务

**合并前：**
- 统一审查全部变更
- 确保没有遗留的 Important 以上问题

**与 delegate_task 配合：**
- 子 agent 完成任务后 → 主 agent 调用本技能审查子 agent 的工作
- 这是防止子 agent 幻觉/惰性的关键机制

## 红线

**绝不要：**
- 因为"改动很小"就跳过审查
- 忽略 Critical 或 Important 问题
- 带着未修复的 Important 问题继续推进
- 对合理的技术反馈进行争辩
- 凭记忆用 git SHA — 必须 `terminal` 执行

## 示例

```
[刚完成任务 2：添加输入验证]

📋 请求审查：
  BASE_SHA: a7981ec（terminal 确认）
  HEAD_SHA: 3df7661（terminal 确认）
  范围: 3 个文件，+45 -12 行

→ delegate_task 派遣审查 agent

审查结果:
  ✅ 优点: 验证逻辑清晰，覆盖了空值和边界
  🟡 Important: src/validator.py:67 — 缺少对 Unicode 注入的检查
  🔵 Minor: tests/test_validator.py:12 — 测试名缺少描述性前缀

→ 修复 Important 问题
→ 继续任务 3
```

## 相关技能

- `receiving-code-review` — 如何处理收到的审查反馈
- `scale-engineering-methodology` — 质量门控 G4/G5 与审查的衔接
- `delegate_task` — Hermes 的子 agent 派遣机制
