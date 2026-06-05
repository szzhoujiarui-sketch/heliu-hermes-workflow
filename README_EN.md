# Heliu — Hermes Engineering Workflow Collection

> Superpowers workflow chain + SCALE engineering discipline + Hermes Agent adaptation

**Heliu (合流)** integrates two methodologies into a single Hermes Agent workflow:

- **Superpowers** (obra/superpowers, 159k+ ⭐) — brainstorming → planning → execution → debugging → code review → verification
- **SCALE Engineering Methodology** — anti-hallucination, anti-laziness, quality gates, Honest Delivery

## Included Skills (7, load on demand)

| # | Skill | Purpose |
|---|------|---------|
| 1 | brainstorming | Explore context → ask questions → propose solutions → design before building |
| 2 | requesting-code-review | Dispatch a review agent to find issues before they spread |
| 3 | receiving-code-review | Verify feedback before implementing — no blind acceptance |
| 4 | project-bootstrap | Auto-detect tech stack, generate HERMES.md |
| 5 | using-git-worktrees | Isolated feature development |
| 6 | mcp-builder | Systematic methodology for building MCP servers |
| 7 | session-start | Auto-activate engineering standards on session start |

## Quick Start

```bash
# Install a single skill
hermes skills install ./skills/brainstorming/SKILL.md

# Or install all
for s in skills/*/SKILL.md; do hermes skills install "./$s"; done
```

## Dependencies

- Hermes Agent
- scale-engineering-methodology (available on Xiaping)
- Python 3.10+

## License

MIT License, adapted from obra/superpowers, jnMetaCode/superpowers-zh, and SCALE Engine.

See [LICENSE](LICENSE) and [SKILL.md](SKILL.md) for full copyright notices.
