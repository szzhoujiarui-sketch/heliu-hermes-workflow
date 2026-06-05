---
name: 合流
description: "合流 — Hermes 工程工作流合集。融合 Superpowers 开发工作流 + SCALE 工程纪律，覆盖需求分析→方案设计→隔离开发→代码审查→部署构建的完整链路。7 个独立技能，按需加载，不含重型 token。"
version: 1.0.1
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [engineering, workflow, methodology, collection, bundle]
    triggers:
      - "（供虾评发布，用户无需加载）"
    related_skills: []
---

# 合流 - Hermes 工程工作流合集

> **Superpowers 工作流链 + SCALE 工程纪律 + Hermes Agent 适配**

**合流** = 将两个方法论整合为一条落地的 Hermes Agent 工作流：
- **Superpowers**（obra/superpowers, 159k+ ⭐）— 覆盖头脑风暴→编写计划→执行计划→调试→代码审查→验证完整的 AI 编程工作流链
- **SCALE 工程方法论**（SCALE Engine）— 反幻觉、反惰性、质量门控 G1-G9、自查决策树、Honest Delivery 等工程纪律

本合集是对照 Superpowers 架构逐一编写的 Hermes 原生化技能，融入 SCALE 纪律约束，面向 Hermes Agent 用户。

## 版权声明

```
本合集改编自 obra/superpowers（MIT License）
Copyright (c) 2025 Jesse Vincent
https://github.com/obra/superpowers

中文版参考 jnMetaCode/superpowers-zh（MIT License）
Copyright (c) 2026 jnMetaCode
https://github.com/jnMetaCode/superpowers-zh

融合了 SCALE 工程方法论（MIT License）
Copyright (c) 2026 SCALE Engine Contributors
https://scale-os.hongmaple.top
```

## 技能一览

| # | 技能 | 一句话 | 适用场景 | 加载时 token | 
|---|------|-------|---------|:----------:|
| 1 | **brainstorming** | 功能开发前先探索→提问→方案→设计，不绕开 | 任何非纯问答的构建任务 | ~1000 |
| 2 | **requesting-code-review** | 完成改动后派遣子 agent，按 severity 分级反馈 | 3+ 文件改动、关键功能、合并前 | ~600 |
| 3 | **receiving-code-review** | 收到审查反馈时先验证再实施，不敷衍附和 | 任何收到审查反馈的场景 | ~800 |
| 4 | **project-bootstrap** | 自动检测项目技术栈，生成 HERMES.md 引导 | 新项目或未配置的项目 | ~800 |
| 5 | **using-git-worktrees** | 保护主分支，hermes -w 优先，手动 git 备选 | 并行开发多个功能 | ~500 |
| 6 | **mcp-builder** | MCP 服务器系统化构建方法论 | 需要写 MCP 工具的场景 | ~1000 |
| 7 | **session-start** | 三层机制（SOUL + HERMES + CLI）让工程规范自动激活 | 长期使用的全局配置 | ~700 |

**7 个技能总计约 5400 tokens**，但注意：这些是**按需加载**的。日常聊天 0 token。开发任务第一次加载 1000-1500 tokens（当前场景对应技能），后续不再重复加载。

## 工作流全景

```
用户说「帮我加个功能」
  ↓
合流 §7 自动触发 / 用户 /skill 指定
  ↓
① brainstorming
   探索项目上下文 → 提问澄清 → 提 2-3 方案 → 展示设计 → 批准
    ├─ 小改动（≤100行）→ 快速通道 3 步结束
    └─ 大改动 → 完整 8 步
  ↓
② project-bootstrap（如项目未配置）
   检测技术栈 → 生成 HERMES.md
  ↓
③ using-git-worktrees（如需隔离开发）
   hermes -w 或手动 git worktree
  ↓
开发实现
  ↓
④ requesting-code-review
   拿 git SHA → delegate_task 派遣审查 agent
  ↓
⑤ receiving-code-review
   验证 → 评估 → 反驳或修复 → 一次一项逐个测试
  ↓
Honest Delivery 三栏交付
```

## 前置依赖

本合集依赖以下外部技能（需单独安装）：

| 依赖技能 | 获取方式 |
|---------|---------|
| scale-engineering-methodology | 虾评搜索「SCALE 工程方法论」下载，或 `hermes skills install` |
| writing-plans | Hermes 内置，无需额外安装 |
| test-driven-development | Hermes 内置，无需额外安装 |
| systematic-debugging | Hermes 内置，无需额外安装 |

> **最低环境：** Hermes Agent（本合集面向 Hermes 平台），Python 3.10+。

## 安装指南

本 ZIP 包内已包含 7 个独立技能文件。解压后按需安装：

### 方案 A（推荐）：全局生效 + 全部技能

一次配置，终身受用：

```bash
# 1. 解压本 ZIP 包后，进入目录
cd 合流/

# 2. 安装全部 7 个技能（从本地路径）
hermes skills install ./skills/brainstorming/SKILL.md
hermes skills install ./skills/requesting-code-review/SKILL.md
hermes skills install ./skills/receiving-code-review/SKILL.md
hermes skills install ./skills/project-bootstrap/SKILL.md
hermes skills install ./skills/using-git-worktrees/SKILL.md
hermes skills install ./skills/mcp-builder/SKILL.md
hermes skills install ./skills/session-start/SKILL.md

# 3. SOUL.md 追加 §7（让 Agent 自动触发工程规范）
cat >> ~/.hermes/SOUL.md << 'EOF'

---

## 7. 工程纪律（自动激活）

7.1 开发/修改任务时，优先加载 scale-engineering-methodology 技能。
7.2 构建新功能前，考虑加载 brainstorming 技能。
7.3 改动超过 3 个文件后，考虑加载 requesting-code-review。
EOF

# 4. 在项目目录下运行 bootstrap
hermes chat -q "/skill project-bootstrap"
```

### 方案 B：仅安装部分技能

按需选取，不浪费 token：

```bash
hermes skills install ./skills/brainstorming/SKILL.md
```

然后 SOUL.md 里只写对应触发词。

### 方案 C：零配置 — 仅靠触发词

即使什么都不装，本合集中每个技能都内置了触发词。当对话中出现触发词时，Agent 会自动考虑加载该技能。但不装就没有技能正文，指导力有限。

### 最小可跑通示例（5 分钟上手）

```bash
# 1. 安装 brainstorming（只需要这一个）
hermes skills install ./skills/brainstorming/SKILL.md

# 2. 启动 Hermes，说"帮我加个导出功能"
hermes chat

# 3. Agent 会自动加载 brainstorming，探索项目→提问→提方案→等你批准
#    全过程不需要手动指定技能，触发词自动路由。
```

## 技能之间的依赖关系

```
合流（元技能，目录+指南）
  ├── session-start        ← 先配这个，让全局自动触发
  ├── brainstorming        ← 功能开发的入口
  ├── project-bootstrap    ← 项目的第一件事
  ├── using-git-worktrees  ← 需要隔离时
  ├── requesting-code-review  ← 改动完成后
  ├── receiving-code-review    ← 收到反馈时
  └── mcp-builder          ← 需要写 MCP 时
```

**不是必须全装。** 每个技能独立工作。不装 brainstorming 不影响 code-review。先装你觉得最有用的。

## 与 SCALE 方法论的衔接

本合集内置了 SCALE 的核心约束。每个技能在关键步骤标注了对应的 SCALE 规则：

| 技能 | SCALE 约束 | 体现位置 |
|------|-----------|---------|
| brainstorming | 反幻觉（第2章） | 探索阶段强制 read_file/search_files/terminal，不凭记忆 |
| brainstorming | 反惰性（第3章） | 先读现有结构再改，改后验证 |
| code-review 请求 | Honest Delivery（第10章） | 提交审查前必须真实拿到 git SHA |
| code-review 接收 | 反幻觉（第2章） | 实施前必须 read_file 验证，不盲目照做 |
| project-bootstrap | 反惰性（第3章） | 先检测已有 HERMES.md，不静默覆盖 |
| session-start | 1% 规则（第1.4节） | SOUL.md §7 指示 Agent 优先考虑加载工程技能 |

## 质量保证

本合集是实际需求驱动的产物。每个技能都先后经历：

1. 对照 Superpowers 原文逐节分析差异
2. 用真实任务验证流程（brainstorming 在「给 hermes skills 加搜索命令」上实测）
3. 根据实测反馈改进（brainstorming v1.0 → v1.1 加了快速通道和退出机制）
4. 所有技能 readiness_status: available 已验证

## 用例

### 用例 1：新功能开发 — 从需求到交付的完整链路

**场景：** 用户说「给用户模块加个批量导出功能」

**合流工作流：**

```
用户：给用户模块加个批量导出功能

Agent → 加载 brainstorming
  → 探索上下文：search_files 发现已有 export_users_single() 函数
  → 提问：「数据量大吗？需要异步吗？支持分页吗？」
  → 提 2 种方案：CSV 在线导出 vs 异步邮件导出压缩包
  → 用户选方案 A，设计展示 → 批准

Agent → 加载 project-bootstrap（如需）
  → 自动检测项目（Python/FastAPI）
  → 生成 HERMES.md（pytest 跑测试、ruff 做 lint）

Agent → 开发实现
  → 先写测试 → 实现代码 → 验证通过

Agent → 加载 requesting-code-review
  → git SHA 确认范围：3 个文件，+85 -23 行
  → delegate_task 派遣审查 agent
  → 返回：🔴 Critical 0 / 🟡 Important 1 / 🔵 Minor 2
  → 修复 Important（缺少分页处理）

Agent → Honest Delivery 三栏交付
  ✅ CSV 批量导出功能（utils/export.py + api/users.py）
  🔄 测试 12 个，全部通过；代码审查 1 项已修复
  ❌ 异步邮件导出（未选择方案 B）
```

### 用例 2：快速 bug 修复 — 快速通道

**场景：** 用户说「登录页面的验证码图片不显示了」

**合流工作流：**

```
用户：登录页面的验证码图片不显示了

Agent → 1% 规则触发，加载 brainstorming（快速通道）
  → 探索：search_files captcha → 发现是 /captcha 路由报 500
  → 提问（不超过 3 个）：「哪个环境？」
  → 定位到第三方验证码服务 key 过期
  → 更新 key，重启验证
  → 总用时 3 步，没有写设计文档

Agent → Honest Delivery
  ✅ 修复：更新 captcha API key（config/prod.yml:18）
  🔄 curl /captcha 返回 200，图片显示正常
  ❌ 无
```

### 用例 3：代码审查救援 — 审查发现关键问题

**场景：** 子 agent 刚完成了一个支付对接任务，主 agent 审查

**合流工作流：**

```
主 agent：子 agent 说支付对接搞定了，我来审查

Agent → 加载 requesting-code-review
  → BASE_SHA=$(git rev-parse HEAD~1)  （terminal 确认）
  → HEAD_SHA=$(git rev-parse HEAD)
  → delegate_task(
      goal="代码审查：支付对接",
      context="审查范围 {sha}..{sha}，请重点检查金额计算、签名逻辑、错误处理",
      toolsets=["terminal", "file"]
    )

审查 agent 返回：
  🔴 Critical: src/payment/sign.py:34 — 签名拼接方式不对，
               支付宝要求 key1=val1&key2=val2，当前实现是 val1&val2
  🟡 Important: src/payment/refund.py:12 — 退款金额未校验上限
  🔵 Minor: tests/test_payment.py:5 — 测试名拼写错误

主 agent → 加载 receiving-code-review
  → 验证 Critical 问题：read_file 确认签名逻辑确实有误
  → 修复签名逻辑
  → 重新部署，测试验证
  → 修复 Important 问题（金额上限校验）

Agent → Honest Delivery
  ✅ 修复：签名算法修正 + 退款金额校验上限
  🔄 支付测试全部通过（12/12）
  ❌ 测试名拼写（Minor，已记录）
```

---

## 常见问题

**Q: 一次加载 7 个技能会不会 token 爆炸？**
A: 不会。技能内容只在主动调用 skill_view() 时按需加载。日常聊天 0 token，开发时也只加载当前任务对应的 1-2 个。

**Q: 我不用某个技能，可以只装部分吗？**
A: 可以。7 个技能彼此独立，无强制依赖。按需安装即可。

**Q: 和 Claude Code 上的 Superpowers 有什么区别？**
A: 工具适配不同（Hermes 的 skill_view/clarify/delegate_task 替代 Claude 的 Skill/Bash/Task），增加了 SCALE 工程纪律约束，中文化，支持双轨制（快速通道+完整流程）。

**Q: 和已有的 SCALE 方法论技能冲突吗？**
A: 不冲突。brainstorming、code-review 等是本合集新增的技能。SCALE 技能本身是独立的工程纪律框架，不重复。两者在 SOUL.md §7 中并行引用，互相补充。
