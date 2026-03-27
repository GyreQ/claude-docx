# 第9章：MCP 集成

> 本章详细介绍 Model Context Protocol (MCP) 以及如何在 Claude Code 中集成 MCP 服务器。

## 目录

- [MCP 概述](#mcp-概述)
- [配置 MCP 服务器](#配置-mcp-服务器)
- [常用 MCP 服务器](#常用-mcp-服务器)
- [创建自定义 MCP 服务器](#创建自定义-mcp-服务器)
- [MCP 调试与故障排除](#mcp-调试与故障排除)
- [总结](#总结)

---

## MCP 概述

### 什么是 MCP？

MCP（Model Context Protocol）是一个开放标准，用于连接 AI 工具和外部数据源。通过 MCP，Claude Code 可以：

1. **访问外部数据** - 从数据库、API、文件系统读取数据
2. **执行外部操作** - 调用外部服务、发送消息
3. **扩展能力** - 添加 Claude 原生不支持的功能

### MCP 架构

```
┌─────────────────────────────────────────────────────────┐
│                    Claude Code                          │
│                      (客户端)                            │
└─────────────────────┬───────────────────────────────────┘
                      │ MCP 协议
                      ▼
┌─────────────────────────────────────────────────────────┐
│                   MCP 服务器                             │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│  │   工具      │ │   资源      │ │   提示      │       │
│  │  (Tools)   │ │ (Resources) │ │ (Prompts)  │       │
│  └─────────────┘ └─────────────┘ └─────────────┘       │
└─────────────────────┬───────────────────────────────────┘
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │ 数据库    │ │ API      │ │ 文件系统  │
    └──────────┘ └──────────┘ └──────────┘
```

### MCP 组件

| 组件 | 说明 | 示例 |
|------|------|------|
| **Tools** | Claude 可以调用的函数 | 查询数据库、发送消息 |
| **Resources** | Claude 可以读取的数据 | 文件内容、数据库记录 |
| **Prompts** | 预定义的提示模板 | 常用查询模板 |

---

## 配置 MCP 服务器

### 使用 CLI 配置

```bash
# 添加 MCP 服务器
claude mcp add <name> -- <command> [args...]

# 示例：添加 GitHub MCP
claude mcp add github -- npx -y @anthropic-ai/mcp-server-github

# 示例：添加 PostgreSQL MCP
claude mcp add postgres -- npx -y @anthropic-ai/mcp-server-postgres

# 列出已配置的 MCP 服务器
claude mcp list

# 移除 MCP 服务器
claude mcp remove <name>
```

### 在 settings.json 中配置

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-postgres"],
      "env": {
        "DATABASE_URL": "postgresql://user:pass@localhost:5432/mydb"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-filesystem", "/path/to/allowed/dir"]
    }
  }
}
```

### MCP 配置字段

| 字段 | 必需 | 说明 |
|------|------|------|
| `command` | 是 | 执行命令 |
| `args` | 否 | 命令参数 |
| `env` | 否 | 环境变量 |
| `disabled` | 否 | 设为 `true` 禁用 |
| `transport` | 否 | 传输方式（`stdio` 或 `sse`） |

### 使用命令行参数配置

```bash
# 从文件加载 MCP 配置
claude --mcp-config ./mcp-servers.json

# 从 JSON 字符串加载
claude --mcp-config '{"mcpServers":{"github":{...}}}'

# 只使用指定的 MCP 配置
claude --strict-mcp-config --mcp-config ./mcp.json
```

### 作用域配置

MCP 服务器可以配置在不同作用域：

```json
// ~/.claude/settings.json - 用户级
{
  "mcpServers": {
    "personal-notion": { ... }
  }
}

// .claude/settings.json - 项目级
{
  "mcpServers": {
    "project-database": { ... }
  }
}
```

---

## 常用 MCP 服务器

### 1. GitHub MCP

连接 GitHub API：

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

**功能：**
- 创建/更新 Issues
- 创建/审查 Pull Requests
- 搜索代码和仓库
- 管理分支

### 2. PostgreSQL MCP

连接 PostgreSQL 数据库：

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-postgres"],
      "env": {
        "DATABASE_URL": "postgresql://user:pass@localhost:5432/mydb"
      }
    }
  }
}
```

**功能：**
- 执行 SQL 查询
- 查看表结构
- 数据分析

### 3. Filesystem MCP

安全的文件系统访问：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@anthropic-ai/mcp-server-filesystem",
        "/home/user/safe-dir"
      ]
    }
  }
}
```

**功能：**
- 读写指定目录的文件
- 目录遍历
- 文件搜索

### 4. Slack MCP

连接 Slack：

```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "${SLACK_BOT_TOKEN}"
      }
    }
  }
}
```

### 5. Puppeteer MCP

浏览器自动化：

```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-puppeteer"]
    }
  }
}
```

**功能：**
- 网页截图
- 网页抓取
- 表单填写
- UI 测试

### 6. Memory MCP

持久化记忆：

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-memory"]
    }
  }
}
```

### MCP 服务器列表

| 服务器 | 用途 | 包名 |
|--------|------|------|
| GitHub | GitHub 集成 | `@anthropic-ai/mcp-server-github` |
| PostgreSQL | 数据库操作 | `@anthropic-ai/mcp-server-postgres` |
| SQLite | SQLite 数据库 | `@anthropic-ai/mcp-server-sqlite` |
| Filesystem | 文件系统 | `@anthropic-ai/mcp-server-filesystem` |
| Slack | Slack 集成 | `@anthropic-ai/mcp-server-slack` |
| Puppeteer | 浏览器自动化 | `@anthropic-ai/mcp-server-puppeteer` |
| Memory | 持久化记忆 | `@anthropic-ai/mcp-server-memory` |
| Google Drive | Google Drive | `@anthropic-ai/mcp-server-gdrive` |
| Brave Search | 网页搜索 | `@anthropic-ai/mcp-server-brave-search` |

---

## 创建自定义 MCP 服务器

### 使用 TypeScript/Node.js

```typescript
// mcp-server/index.ts
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
} from '@modelcontextprotocol/sdk/types.js';

// 创建服务器
const server = new Server(
  { name: 'my-custom-server', version: '1.0.0' },
  { capabilities: { tools: {} } }
);

// 定义工具
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: 'hello',
      description: '返回问候语',
      inputSchema: {
        type: 'object',
        properties: {
          name: {
            type: 'string',
            description: '要问候的名字',
          },
        },
        required: ['name'],
      },
    },
  ],
}));

// 处理工具调用
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  if (name === 'hello') {
    return {
      content: [
        {
          type: 'text',
          text: `Hello, ${args.name}!`,
        },
      ],
    };
  }

  throw new Error(`Unknown tool: ${name}`);
});

// 启动服务器
const transport = new StdioServerTransport();
await server.connect(transport);
```

### 配置自定义服务器

```json
{
  "mcpServers": {
    "my-custom": {
      "command": "node",
      "args": ["/path/to/mcp-server/dist/index.js"],
      "env": {
        "API_KEY": "${MY_API_KEY}"
      }
    }
  }
}
```

### 使用 Python

```python
# mcp_server.py
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent

server = Server("my-custom-server")

@server.list_tools()
async def list_tools():
    return [
        Tool(
            name="hello",
            description="返回问候语",
            inputSchema={
                "type": "object",
                "properties": {
                    "name": {
                        "type": "string",
                        "description": "要问候的名字",
                    }
                },
                "required": ["name"],
            },
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "hello":
        return [TextContent(type="text", text=f"Hello, {arguments['name']}!")]
    raise ValueError(f"Unknown tool: {name}")

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await server.run(read_stream, write_stream)

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

---

## MCP 调试与故障排除

### 启用调试

```bash
# 启用 MCP 调试
claude --debug "mcp"

# 启用详细调试
claude --debug "mcp,api" --verbose
```

### 常见问题

#### 1. MCP 服务器无法启动

**症状：**
```
Failed to start MCP server: github
```

**解决方案：**
```bash
# 检查命令是否可用
npx -y @anthropic-ai/mcp-server-github --help

# 检查环境变量
echo $GITHUB_TOKEN

# 手动测试
GITHUB_TOKEN=xxx npx -y @anthropic-ai/mcp-server-github
```

#### 2. MCP 工具调用失败

**症状：**
```
MCP tool call failed: permission denied
```

**解决方案：**
```json
// 添加权限配置
{
  "permissions": {
    "allow": [
      "mcp__github__*",
      "mcp__postgres__query"
    ]
  }
}
```

#### 3. 环境变量未传递

**解决方案：**
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

确保系统环境变量已设置：
```bash
export GITHUB_TOKEN=ghp_xxx
claude
```

### 查看 MCP 状态

在会话中使用 `/mcp` 命令查看 MCP 状态：

```bash
claude
> /mcp
```

---

## 总结

### MCP 快速参考

| 操作 | 命令 |
|------|------|
| 添加服务器 | `claude mcp add <name> -- <command>` |
| 列出服务器 | `claude mcp list` |
| 移除服务器 | `claude mcp remove <name>` |
| 查看状态 | `/mcp` |

### 常用 MCP 配置模板

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-github"],
      "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-postgres"],
      "env": { "DATABASE_URL": "${DATABASE_URL}" }
    }
  }
}
```

### 下一步

- [第10章：子代理](./10-subagents.md) - 隔离上下文任务
- [第13章：常见工作流](./13-common-workflows.md) - 实际应用场景
