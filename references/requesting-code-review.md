---
name: requesting-code-review
description: "完成任务后派遣审查 agent，在问题扩散前发现它们"
version: 1.0.0
author: Hermes Agent
license: MIT
---

# 请求代码审查

> 改编自 [obra/superpowers](https://github.com/obra/superpowers) requesting-code-review（MIT）
> Copyright (c) 2025 Jesse Vincent

派遣审查子 agent，获得精心组织的评估上下文（不是会话历史）。

## 何时审查

**必须：** 每完成一个任务后、重要功能完成后、合并前、3+文件改动后  
**可选：** 卡住时、重构前、修复复杂 bug 后

## 如何审查

**1. 拿真实 git SHA（必须 terminal 执行，不凭记忆）**

```bash
BASE_SHA=$(git rev-parse HEAD~1)
HEAD_SHA=$(git rev-parse HEAD)
git diff --stat $BASE_SHA..$HEAD_SHA
```

**2. 用 delegate_task 派遣审查 agent**

```python
delegate_task(
    goal="代码审查：{描述改了什么}",
    context="""审查范围: {BASE_SHA}..{HEAD_SHA}
需求: {设计文档或需求描述}
审查维度:
1. 正确性 — 实现了预期功能？
2. 完整性 — 边界情况、错误处理？
3. 清晰度 — 命名、结构？
4. 安全性 — 注入、泄露？
5. 性能 — N+1、循环？
6. 测试 — 足够且真实？
输出按 severity 分级，附路径行号。""",
    toolsets=["terminal", "file"]
)
```

**3. 处理反馈**

| 级别 | 处理 |
|------|------|
| 🔴 Critical | 立即修，重审 |
| 🟡 Important | 继续前修 |
| 🔵 Minor | 记录稍后 |
| 💡 Suggestion | 评估采纳 |

## 红线

- 改动小也不跳审查
- 不带着 Important 问题继续
- 不凭记忆拿 SHA—terminal 确认
