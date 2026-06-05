---
name: receiving-code-review
description: "收到审查反馈后先验证再实施，不敷衍附和"
version: 1.0.0
author: Hermes Agent
license: MIT
---

# 接收代码审查

> 改编自 obra/superpowers receiving-code-review（MIT）
> Copyright (c) 2025 Jesse Vincent

技术评估不是情绪表演。先验证再实施。

## 响应流程

1. 阅读
2. 理解
3. 验证
4. 评估
5. 回应
6. 实施

## 禁止的回应

❌ "你说得太对了" / "好观点" / "感谢发现"
✅ 复述需求 / 直接修复 / 技术反驳

## 反驳条件

- 建议会破坏功能
- 审查者缺少上下文
- 违反 YAGNI
- 技术不正确
- 兼容性原因

## 常见错误

| 错误 | 修正 |
|------|------|
| 敷衍附和 | 复述需求或直接做 |
| 盲目实施 | 先 read_file 验证 |
| 批量改不测试 | 一次一项逐个测 |
| 部分理解就动手 | 先澄清所有项 |
