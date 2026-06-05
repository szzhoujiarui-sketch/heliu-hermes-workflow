---
name: mcp-builder
description: 构建生产级 MCP 服务器的方法论
version: 1.0.0
author: Hermes Agent
license: MIT
---

# MCP 服务器构建

改编自 obra/superpowers mcp-builder（MIT）Copyright (c) 2025 Jesse Vincent

## 协议核心

Tools - AI调用有副作用
Resources - 只读数据URI标识
Prompts - 预定义交互模板

## Python项目结构

my-mcp-server/src/my_mcp_server/server.py 入口
my-mcp-server/src/my_mcp_server/tools/ 功能拆分
my-mcp-server/tests/
pyproject.toml 依赖 mcp+pydantic

## Tool设计原则

命名 snake_case 动词开头
参数类型约束+describe()，可选给默认
描述说明用途+返回+限制

## 测试

单元测试业务与注册分离
集成用mcp ClientSession
调试 npx @modelcontextprotocol/inspector

## Hermes集成

hermes mcp add myservice --command python --args "-m my_mcp_server"
hermes mcp list
hermes mcp test myservice
/reload-mcp

## 红线

不用print()破坏协议
密钥不硬编码
不拼接SQL
