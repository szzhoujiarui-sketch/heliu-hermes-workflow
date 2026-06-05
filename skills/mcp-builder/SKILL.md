---
name: mcp-builder
description: "构建生产级 MCP (Model Context Protocol) 服务器的方法论——系统化设计、实现、测试和部署。触发词：MCP/mcp服务器/构建MCP/写个MCP工具/mcp server"
version: 1.0.0
author: Hermes Agent （借鉴 Superpowers mcp-builder）
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [mcp, server, tools, protocol, integration]
    triggers:
      - "mcp服务器"
      - "构建MCP"
      - "MCP工具"
      - "写个MCP"
      - "MCP开发"
      - "MCP集成"
    related_skills: [scale-engineering-methodology]
---

# MCP 服务器构建

系统化设计、实现、测试和部署 Model Context Protocol 服务器的方法论。

## 1. 协议核心概念

MCP 定义三种原语：

- **Tools（工具）**：AI 调用的函数，有副作用。如搜索、创建、删除。
- **Resources（资源）**：AI 只读访问的数据源，用 URI 标识。如 `users://{id}/profile`。
- **Prompts（提示词模板）**：预定义交互模板，引导用户触发工作流。

**选择原则：** 执行操作 → Tool | 读取数据 → Resource | 引导交互 → Prompt

## 2. 项目结构

### Python（推荐，与 Hermes Agent 同语言）

```
my-mcp-server/
├── src/my_mcp_server/
│   ├── __init__.py
│   ├── server.py          # 入口，注册 tools/resources
│   ├── tools/              # 按功能拆分
│   └── lib/                # 客户端封装、校验
├── tests/
└── pyproject.toml
```

关键依赖：`mcp` + `pydantic`

### TypeScript

```
my-mcp-server/
├── src/
│   ├── index.ts
│   ├── tools/
│   ├── resources/
│   └── lib/
├── tests/
├── package.json
└── tsconfig.json
```

关键依赖：`@modelcontextprotocol/sdk` + `zod`

## 3. Tool 设计原则

### 命名
- `snake_case`，动词开头：`search_users`、`create_issue`、`delete_file`
- 名称自解释——AI 靠名称选工具，模糊命名导致误调用

### 参数
- 每个参数有类型约束和描述
- 可选参数给默认值，减少 AI 决策负担
- 用枚举代替布尔开关

```python
# Python 示例
@server.tool()
async def search_issues(
    query: str = Field(description="搜索关键词"),
    status: Literal["open", "closed", "all"] = Field("open", description="状态筛选"),
    limit: int = Field(20, ge=1, le=100, description="返回上限"),
) -> str:
    """根据关键词搜索 Issue。返回匹配的 Issue 列表（ID、标题、状态）。模糊匹配，最多 100 条。"""
    ...
```

### 描述（最关键的设计决策）
说明 **用途 + 返回内容 + 限制**，这是 AI 选择工具的关键依据：

```python
@server.tool()
async def search_users(query: str) -> str:
    """
    根据姓名或邮箱搜索用户。
    返回 JSON 格式的用户列表：ID、姓名、邮箱。
    模糊匹配，最多返回 50 条结果。
    """
```

### 输出
- 结构化数据 → JSON
- 人类可读内容 → Markdown
- 始终返回清晰的文本格式

## 4. 输入验证和错误处理

```python
@server.tool()
async def get_user(id: str = Field(description="用户 ID")) -> str:
    try:
        user = await db.get_user(id)
        if not user:
            return json.dumps({"error": f"用户 {id} 不存在，请检查 ID。"})
        return json.dumps(user, indent=2)
    except Exception as e:
        return json.dumps({"error": f"查询失败：{str(e)}"})
```

**错误处理四原则：**
1. 永远不让服务器崩溃 — try/catch 包裹所有外部调用
2. 返回可操作的错误信息 — 告诉 AI 问题是什么、能做什么
3. 区分错误类型 — 参数错误、权限不足、资源不存在、服务不可用
4. 所有外部调用设超时

## 5. 测试策略

### 单元测试
业务逻辑与 MCP 注册分离，独立测试核心函数：

```python
# tools/search.py 导出纯函数
async def search_users_impl(query: str, limit: int) -> list[dict]:
    ...

# test_search.py
async def test_search_users():
    results = await search_users_impl("alice", 10)
    assert any("Alice" in r["name"] for r in results)
```

### 集成测试
用 MCP Client 做端到端验证：

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

async def test_tool_call():
    async with stdio_client(StdioServerParameters(command="python", args=["-m", "my_mcp_server"])) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()
            result = await session.call_tool("search_users", {"query": "test"})
            assert not result.isError
```

### MCP Inspector — 交互式调试
```bash
npx @modelcontextprotocol/inspector python -m my_mcp_server
```

**测试要点：** 每个 Tool 覆盖正常 + 异常路径、边界值。

## 6. 安全考虑

### 权限控制
- 最小权限原则，读写 Tool 分离
- 危险操作要求确认

### 输入安全
- SQL 注入 → 参数化查询，绝不拼接
- 路径遍历 → 校验路径，禁止 `../`
- 命令注入 → 用 `subprocess.run([...])` 而非 `os.system()`

### 敏感数据
- 密钥通过环境变量传入，不硬编码
- 日志不打印完整敏感信息（截断/脱敏）
- 返回数据做脱敏处理

### 沙箱
- 文件操作限制目录
- 网络请求限制白名单
- 设置资源配额

## 7. 与 Hermes Agent 集成

Hermes Agent 内置 MCP 支持：

```bash
# 添加 MCP 服务器
hermes mcp add myservice --command "python" --args "-m my_mcp_server"

# 查看已配置的服务器
hermes mcp list

# 测试连接
hermes mcp test myservice

# 在会话中重载
/reload-mcp
```

## 8. 部署

### Python（pip）
```toml
# pyproject.toml
[project.scripts]
mcp-server-myservice = "my_mcp_server.server:main"
```

### TypeScript（npm）
```json
{ "bin": { "mcp-server-myservice": "dist/index.js" }, "files": ["dist"] }
```

### Docker（复杂依赖）
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install .
ENTRYPOINT ["python", "-m", "my_mcp_server"]
```

用户配置（Hermes config.yaml 或 Claude Desktop config.json）：
```json
{ "mcpServers": { "myservice": { "command": "python", "args": ["-m", "my_mcp_server"], "env": { "API_KEY": "***" } } } }
```

## 9. 调试技巧

**关键：MCP 用 stdio 通信，不能用 `print()`，会破坏协议流。**

| 方式 | 说明 |
|------|------|
| `logging` 模块 → stderr | ✅ 不影响协议 |
| `print()` → stdout | ❌ 破坏协议 |
| MCP Inspector | ✅ 浏览器中手动调用验证 |
| Hermes `hermes mcp test` | ✅ 快速验证连接 |

**常见问题：**

| 症状 | 原因 | 解决 |
|------|------|------|
| 启动无响应 | transport 未连接 | 检查 `server.run()` |
| Tool 不出现 | 注册在 connect 之后 | 先注册再 connect |
| AI 不调用 Tool | 描述不清晰 | 改善名称和 docstring |
| 参数总错 | Schema 不明确 | 添加 Field(description=...) |
| 调用超时 | 外部服务慢 | 加超时和缓存 |

## 10. 构建检查清单

### 设计
- [ ] 明确 Tools vs Resources vs Prompts 分工
- [ ] Tool 命名 `动词_名词`，docstring 说明用途和返回
- [ ] 参数简洁，可选参数有默认值

### 实现
- [ ] 输入用 Pydantic/Zod 校验
- [ ] 外部调用有 try/catch 和超时
- [ ] 错误返回可操作信息
- [ ] 不用 `print()`（用 `logging`）
- [ ] 敏感数据走环境变量

### 测试
- [ ] 核心逻辑有单元测试
- [ ] 有用 Hermes `mcp test` 验证
- [ ] 边界值和异常路径已覆盖

### 部署
- [ ] README 含安装和配置说明
- [ ] 提供客户端配置 JSON 示例
- [ ] 无硬编码密钥

## 与 SCALE 衔接

| SCALE 约束 | MCP 开发对应 |
|-----------|------------|
| 反幻觉（第2章） | Tool 返回的值必须来自真实 API 调用，不编造数据 |
| 反惰性（第3章） | 先读 MCP SDK 文档和现有 Tool 实现，再写新 Tool |
| Honest Delivery（第10章）| MCP 部署前必须通过测试 + Inspector 验证 |
