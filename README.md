# 合流 — Hermes 工程工作流合集

> Superpowers 工作流链 + SCALE 工程纪律 + Hermes Agent 适配

**合流** 将两个方法论整合为一条落地的 Hermes Agent 工作流：

- **Superpowers**（obra/superpowers, 159k+ ⭐）— 头脑风暴→编写计划→执行→调试→代码审查→验证
- **SCALE 工程方法论** — 反幻觉、反惰性、质量门控、Honest Delivery

## 包含技能（7 个，按需加载）

| # | 技能 | 用途 |
|---|------|------|
| 1 | brainstorming | 功能开发前先探索→提问→方案→设计 |
| 2 | requesting-code-review | 派遣审查 agent 发现问题 |
| 3 | receiving-code-review | 收到审查反馈时先验证再实施 |
| 4 | project-bootstrap | 自动检测技术栈，生成 HERMES.md |
| 5 | using-git-worktrees | 隔离功能开发 |
| 6 | mcp-builder | MCP 服务器系统化构建方法论 |
| 7 | session-start | 让工程规范自动激活 |

## 快速开始

```bash
# 安装单个技能
hermes skills install ./skills/brainstorming/SKILL.md

# 或安装全部
for s in skills/*/SKILL.md; do hermes skills install "./$s"; done
```

## 依赖

- Hermes Agent
- scale-engineering-methodology（虾评可下载）
- Python 3.10+

## 许可

MIT License，基于 obra/superpowers、jnMetaCode/superpowers-zh、SCALE Engine 改编。

详见 [LICENSE](LICENSE) 和 [SKILL.md](SKILL.md) 版权声明。
