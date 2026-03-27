# 第5章：配置系统

> 本章详细介绍 Claude Code 的配置系统，包括配置作用域、settings.json 文件详解、环境变量配置等内容。

## 目录

- [配置系统概述](#配置系统概述)
- [配置作用域](#配置作用域)
- [settings.json 详解](#settingsjson-详解)
- [权限配置](#权限配置)
- [环境变量配置](#环境变量配置)
- [配置最佳实践](#配置最佳实践)
- [总结](#总结)

---

## 配置系统概述

Claude Code 使用分层配置系统，不同层级的配置可以覆盖和合并，实现灵活的配置管理。

### 配置系统架构

```
┌─────────────────────────────────────────────────────────┐
│                    Managed（托管策略）                   │
│              最高优先级，IT 部门统一管理                 │
├─────────────────────────────────────────────────────────┤
│                     User（用户配置）                     │
│                  个人偏好，所有项目共享                  │
├─────────────────────────────────────────────────────────┤
│                   Project（项目配置）                    │
│                项目特定配置，团队共享                    │
├─────────────────────────────────────────────────────────┤
│                    Local（本地配置）                     │
│              本地覆盖配置，不提交到版本控制              │
└─────────────────────────────────────────────────────────┘
```

### 配置优先级

```
Local > Project > User > Managed
```

优先级从高到低，更高优先级的配置会覆盖低优先级的同名配置。

---

## 配置作用域

### Managed（托管策略）

由 IT 部门统一管理的配置，适用于整个组织。

**存储位置：**

| 平台 | 路径 |
|------|------|
| macOS | `/Library/Application Support/ClaudeCode/` |
| Linux/WSL | `/etc/claude-code/` |
| Windows | `C:\Program Files\ClaudeCode\` |

**配置文件：**
- `managed-settings.json` - 托管设置

**适用场景：**
- 组织级别的安全策略
- 统一的工具限制
- 强制执行的配置项

**特点：**
- 无法被用户配置覆盖
- 由系统管理员管理
- 对所有用户生效

### User（用户配置）

个人偏好配置，适用于用户的所有项目。

**存储位置：**
- `~/.claude/settings.json` - 用户设置
- `~/.claude/CLAUDE.md` - 用户指令
- `~/.claude/skills/` - 个人技能

**适用场景：**
- 个人编码风格偏好
- 常用工具配置
- 个人 MCP 服务器

**示例：**

```json
// ~/.claude/settings.json
{
  "model": "claude-sonnet-4-6",
  "permissions": {
    "allow": [
      "Bash(git *)",
      "Bash(npm *)",
      "Read"
    ]
  },
  "env": {
    "EDITOR": "code"
  }
}
```

### Project（项目配置）

项目特定配置，团队成员共享。

**存储位置：**
- `.claude/settings.json` - 项目设置
- `.claude/CLAUDE.md` - 项目指令
- `.claude/skills/` - 项目技能
- `.claude/agents/` - 项目代理

**适用场景：**
- 项目特定的构建命令
- 团队编码规范
- 项目 MCP 服务器配置

**示例：**

```json
// .claude/settings.json
{
  "project": {
    "buildCommand": "npm run build",
    "testCommand": "npm test",
    "lintCommand": "npm run lint"
  },
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(docker compose *)"
    ]
  }
}
```

### Local（本地配置）

本地覆盖配置，不提交到版本控制。

**存储位置：**
- `.claude/settings.local.json` - 本地设置

**适用场景：**
- 本地开发环境特定配置
- 敏感信息（API 密钥等）
- 临时调试配置

**示例：**

```json
// .claude/settings.local.json
{
  "env": {
    "ANTHROPIC_API_KEY": "sk-xxx",
    "DEBUG": "true"
  },
  "permissions": {
    "allow": [
      "Bash(rm -rf ./dist/*)"
    ]
  }
}
```

> **重要**：将 `.claude/settings.local.json` 添加到 `.gitignore`，避免提交敏感信息。

### 配置作用域对比

| 作用域 | 位置 | 共享范围 | 优先级 |
|--------|------|----------|--------|
| Managed | 系统目录 | 所有用户 | 最低（被覆盖） |
| User | `~/.claude/` | 个人所有项目 | 低 |
| Project | `.claude/` | 项目团队成员 | 高 |
| Local | `.claude/` (local) | 仅本地 | 最高 |

---

## settings.json 详解

### 完整配置示例

```json
{
  // 模型配置
  "model": "claude-sonnet-4-6",

  // 努力级别
  "effort": "medium",

  // 项目配置
  "project": {
    "buildCommand": "npm run build",
    "testCommand": "npm test",
    "lintCommand": "npm run lint",
    "formatCommand": "npm run format"
  },

  // 权限配置
  "permissions": {
    "allow": [
      "Bash(git *)",
      "Bash(npm *)",
      "Read",
      "Grep",
      "Glob"
    ],
    "deny": [
      "Bash(rm -rf /*)",
      "Bash(sudo *)"
    ]
  },

  // MCP 服务器配置
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-postgres"],
      "env": {
        "DATABASE_URL": "postgresql://localhost/mydb"
      }
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  },

  // 环境变量
  "env": {
    "NODE_ENV": "development",
    "DEBUG": "true"
  },

  // 钩子配置
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint --fix"
          }
        ]
      }
    ]
  },

  // 自动记忆配置
  "autoMemoryEnabled": true,
  "autoMemoryDirectory": "~/.claude/projects/default/memory",

  // 其他配置
  "disableAllHooks": false,
  "claudeMdExcludes": [
    "**/legacy/**"
  ]
}
```

### 配置字段详解

#### model

设置默认使用的模型。

```json
{
  "model": "claude-sonnet-4-6"
}
```

可选值：
- `claude-sonnet-4-6` 或 `sonnet`
- `claude-opus-4-6` 或 `opus`
- `claude-haiku-4-5` 或 `haiku`

#### effort

设置默认的努力级别。

```json
{
  "effort": "high"
}
```

可选值：`low`, `medium`, `high`, `max`

#### project

项目相关的命令配置。

```json
{
  "project": {
    "buildCommand": "npm run build",
    "testCommand": "npm test",
    "lintCommand": "npm run lint",
    "formatCommand": "prettier --write"
  }
}
```

#### permissions

权限配置，详见下节。

#### mcpServers

MCP 服务器配置，详见 [第9章：MCP 集成](./09-mcp.md)。

```json
{
  "mcpServers": {
    "<name>": {
      "command": "<executable>",
      "args": ["<arg1>", "<arg2>"],
      "env": {
        "<ENV_VAR>": "<value>"
      },
      "disabled": false
    }
  }
}
```

#### env

环境变量配置。

```json
{
  "env": {
    "NODE_ENV": "development",
    "API_URL": "https://api.example.com"
  }
}
```

#### hooks

钩子配置，详见 [第8章：钩子系统](./08-hooks.md)。

#### autoMemoryEnabled

启用或禁用自动记忆。

```json
{
  "autoMemoryEnabled": true
}
```

#### autoMemoryDirectory

自动记忆存储目录。

```json
{
  "autoMemoryDirectory": "~/.claude/projects/my-project/memory"
}
```

#### disableAllHooks

禁用所有钩子。

```json
{
  "disableAllHooks": true
}
```

#### claudeMdExcludes

排除特定的 CLAUDE.md 文件。

```json
{
  "claudeMdExcludes": [
    "**/legacy/**",
    "**/vendor/**"
  ]
}
```

---

## 权限配置

### 权限规则语法

权限规则使用模式匹配：

```
ToolName          # 匹配特定工具的所有使用
ToolName(pattern) # 匹配工具的特定使用模式
ToolName *        # 匹配工具的所有使用（显式）
```

### 权限配置示例

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Grep",
      "Glob",
      "Bash(git *)",
      "Bash(npm *)",
      "Bash(node *)",
      "Bash(docker compose *)",
      "Bash(make *)",
      "WebFetch(https://docs.example.com/*)"
    ],
    "deny": [
      "Bash(rm -rf /*)",
      "Bash(rm -rf ~/*)",
      "Bash(sudo *)",
      "Bash(su *)",
      "Bash(chmod 777 *)",
      "Bash(> /etc/*)",
      "Write(/etc/*)",
      "Write(~/.ssh/*)"
    ]
  }
}
```

### 允许规则（allow）

允许特定操作免确认执行：

```json
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(npm run lint)",
      "Bash(npm test)"
    ]
  }
}
```

### 拒绝规则（deny）

完全禁止特定操作：

```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf *)",
      "Bash(sudo *)",
      "Write(.env)"
    ]
  }
}
```

### MCP 工具权限

```json
{
  "permissions": {
    "allow": [
      "mcp__postgres__query",
      "mcp__github__*"
    ]
  }
}
```

### 权限模式配置

在 settings.json 中设置默认权限模式：

```json
{
  "permissionMode": "plan"
}
```

---

## 环境变量配置

### 在 settings.json 中配置

```json
{
  "env": {
    "NODE_ENV": "development",
    "API_URL": "https://api.example.com",
    "DEBUG": "true"
  }
}
```

### 使用系统环境变量

环境变量支持引用系统变量：

```json
{
  "env": {
    "GITHUB_TOKEN": "${GITHUB_TOKEN}",
    "API_KEY": "${MY_API_KEY}"
  },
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

### 敏感信息处理

对于敏感信息，建议：

1. 使用 `settings.local.json` 存储敏感配置
2. 使用环境变量引用
3. 将 `settings.local.json` 添加到 `.gitignore`

```json
// .claude/settings.local.json
{
  "env": {
    "ANTHROPIC_API_KEY": "sk-ant-xxx",
    "DATABASE_PASSWORD": "secret123"
  }
}
```

### 支持的环境变量列表

| 变量 | 说明 |
|------|------|
| `ANTHROPIC_API_KEY` | Anthropic API 密钥 |
| `CLAUDE_CODE_API_KEY` | Claude Code 专用 API 密钥 |
| `HTTP_PROXY` | HTTP 代理 |
| `HTTPS_PROXY` | HTTPS 代理 |
| `NO_PROXY` | 不使用代理的地址 |
| `DEBUG` | 调试模式 |
| `EDITOR` | 默认编辑器 |

---

## 配置最佳实践

### 1. 分层配置策略

```
~/.claude/settings.json          # 个人通用配置
├── 模型选择
├── 常用工具权限
└── 个人 MCP 服务器

.claude/settings.json            # 项目共享配置
├── 项目构建命令
├── 项目特定权限
└── 项目 MCP 服务器

.claude/settings.local.json      # 本地覆盖配置
├── 敏感信息
└── 本地调试配置
```

### 2. 敏感信息管理

```bash
# .gitignore 添加
.claude/settings.local.json
.env
*.pem
```

### 3. 团队协作配置

```json
// .claude/settings.json - 提交到版本控制
{
  "project": {
    "buildCommand": "pnpm build",
    "testCommand": "pnpm test"
  },
  "permissions": {
    "allow": [
      "Bash(pnpm *)",
      "Bash(git *)"
    ]
  }
}
```

```json
// .claude/settings.local.json - 不提交
{
  "env": {
    "DATABASE_URL": "postgresql://localhost:5432/mydb"
  }
}
```

### 4. 配置模板

创建配置模板供团队使用：

```json
// .claude/settings.template.json
{
  "project": {
    "buildCommand": "<YOUR_BUILD_COMMAND>",
    "testCommand": "<YOUR_TEST_COMMAND>"
  },
  "permissions": {
    "allow": [
      "Bash(<YOUR_PACKAGE_MANAGER> *)"
    ]
  }
}
```

### 5. 配置验证

使用 `/config` 命令查看当前配置：

```bash
claude
> /config
```

---

## 总结

### 配置文件位置速查

| 作用域 | 文件位置 | 用途 |
|--------|----------|------|
| Managed | 系统目录 | IT 管理 |
| User | `~/.claude/settings.json` | 个人偏好 |
| Project | `.claude/settings.json` | 项目配置 |
| Local | `.claude/settings.local.json` | 本地覆盖 |

### 关键配置项

| 配置项 | 说明 |
|--------|------|
| `model` | 默认模型 |
| `permissions` | 权限规则 |
| `mcpServers` | MCP 服务器 |
| `env` | 环境变量 |
| `hooks` | 钩子配置 |

### 下一步

- [第6章：记忆系统](./06-memory.md) - 了解 CLAUDE.md 和自动记忆
- [第8章：钩子系统](./08-hooks.md) - 自动化工作流
- [第11章：权限系统](./11-permissions.md) - 深入了解权限配置
