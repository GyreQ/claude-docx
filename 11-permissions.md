# 第11章：权限系统

> 本章详细介绍 Claude Code 的权限系统，包括权限模式、权限规则和沙箱隔离。

## 目录

- [权限系统概述](#权限系统概述)
- [权限模式](#权限模式)
- [权限规则](#权限规则)
- [沙箱隔离](#沙箱隔离)
- [自动模式](#自动模式)
- [总结](#总结)

---

## 权限系统概述

### 为什么需要权限系统？

Claude Code 能够执行各种操作，包括：
- 读写文件
- 执行 Shell 命令
- 访问网络
- 调用 MCP 工具

权限系统确保这些操作在安全可控的范围内执行。

### 权限系统架构

```
┌─────────────────────────────────────────────────────────┐
│                     用户请求                             │
└─────────────────────┬───────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│                   权限模式判断                           │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │
│  │ Default │  │  Plan   │  │  Auto   │  │ Bypass  │    │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘    │
└─────────────────────┬───────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│                   权限规则检查                           │
│  ┌─────────────────┐    ┌─────────────────┐            │
│  │   Allow 规则    │    │   Deny 规则     │            │
│  └─────────────────┘    └─────────────────┘            │
└─────────────────────┬───────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│                    执行操作                              │
└─────────────────────────────────────────────────────────┘
```

---

## 权限模式

### 模式对比

| 模式 | 行为 | 适用场景 |
|------|------|----------|
| **Default** | 每次操作请求权限 | 新项目、敏感环境 |
| **Plan** | 只读模式，不修改文件 | 探索代码、规划方案 |
| **Auto** | AI 分类器自动判断 | 信任 Claude 的日常开发 |
| **Bypass** | 跳过所有权限检查 | 完全信任的自动化场景 |

### Default 模式（默认）

每次操作都会请求用户确认：

```
[Claude wants to run: npm install axios]
Allow? (y)es/(n)o/(a)lways/(d)etails: y
```

**选项说明：**

| 选项 | 说明 |
|------|------|
| `y` (yes) | 允许这次操作 |
| `n` (no) | 拒绝这次操作 |
| `a` (always) | 始终允许这类操作（添加到 allow 规则） |
| `d` (details) | 查看详细信息 |

**启动方式：**

```bash
# 默认模式
claude

# 显式指定
claude --permission-mode default
```

### Plan 模式

只读模式，Claude 只能读取文件，不能修改：

```bash
claude --permission-mode plan
```

**特点：**
- ✅ 读取文件
- ✅ 搜索代码
- ✅ 执行只读命令（如 `git log`）
- ❌ 编辑文件
- ❌ 创建文件
- ❌ 执行修改命令

**适用场景：**
- 探索新代码库
- 规划实现方案
- 代码审查

### Auto 模式

AI 分类器自动判断是否需要权限确认：

```bash
claude --permission-mode auto
```

**分类器判断逻辑：**

| 操作类型 | 是否需要确认 |
|----------|--------------|
| 读取文件 | 否 |
| 常见构建命令 | 否 |
| Git 操作 | 否 |
| 安装新依赖 | 是 |
| 删除文件 | 是 |
| 修改系统配置 | 是 |

**判断标准：**
- 范围扩大（如从项目内扩展到系统级）
- 未知基础设施
- 恶意内容驱动的操作

### Bypass 模式

跳过所有权限检查：

```bash
claude --permission-mode bypass --dangerously-skip-permissions
```

> **警告**：仅在完全信任的环境中使用！

**适用场景：**
- CI/CD 自动化
- 隔离的 Docker 容器
- Git worktree

### 模式切换

在会话中使用 `Shift+Tab` 切换模式：

```
Default → Plan → Auto → Default → ...
```

---

## 权限规则

### 规则语法

```
ToolName              # 匹配工具的所有使用
ToolName(pattern)     # 匹配特定模式
ToolName *            # 显式匹配所有
```

### 允许规则（allow）

免确认执行的操作：

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Grep",
      "Glob",
      "Bash(git *)",
      "Bash(npm *)",
      "Bash(npm run *)",
      "Bash(node *)",
      "Bash(python *)",
      "Bash(docker compose *)",
      "Bash(make *)",
      "WebFetch(https://docs.example.com/*)"
    ]
  }
}
```

### 拒绝规则（deny）

完全禁止的操作：

```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf /*)",
      "Bash(rm -rf ~/*)",
      "Bash(sudo *)",
      "Bash(su *)",
      "Bash(chmod 777 *)",
      "Bash(> /etc/*)",
      "Write(/etc/*)",
      "Write(~/.ssh/*)",
      "Write(*.pem)",
      "Write(*.key)"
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
      "mcp__github__create_issue",
      "mcp__github__*"
    ]
  }
}
```

### 规则优先级

```
Deny > Allow > 默认行为
```

### 配置示例

#### 基础开发配置

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Grep",
      "Glob",
      "Bash(git *)",
      "Bash(npm *)",
      "Bash(node *)"
    ],
    "deny": [
      "Bash(rm -rf /*)"
    ]
  }
}
```

#### 只读配置

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Grep",
      "Glob",
      "Bash(git status)",
      "Bash(git diff)",
      "Bash(git log)"
    ],
    "deny": [
      "Edit",
      "Write",
      "Bash(rm *)"
    ]
  }
}
```

#### 完全访问配置

```json
{
  "permissions": {
    "allow": [
      "*"
    ]
  }
}
```

> **警告**：仅在完全信任的环境使用！

---

## 沙箱隔离

### 什么是沙箱？

沙箱提供操作系统级别的隔离，限制 Claude Code 的访问范围。

### 启用沙箱

```bash
# 在 settings.json 中配置
{
  "sandbox": {
    "enabled": true
  }
}
```

### 沙箱限制

| 限制项 | 说明 |
|--------|------|
| 文件系统 | 只能访问项目目录 |
| 网络 | 可配置允许的域名 |
| 进程 | 只能启动允许的进程 |
| 环境变量 | 隔离的环境空间 |

### 沙箱配置

```json
{
  "sandbox": {
    "enabled": true,
    "allowedPaths": [
      "./src",
      "./tests",
      "./docs"
    ],
    "allowedDomains": [
      "api.github.com",
      "npmjs.org"
    ],
    "allowedCommands": [
      "npm",
      "node",
      "git"
    ]
  }
}
```

---

## 自动模式

### 启用自动模式

```bash
# 命令行启用
claude --enable-auto-mode

# 或切换权限模式
claude --permission-mode auto
```

### 分类器规则

自动模式使用 AI 分类器判断操作安全性：

#### 自动允许的操作

- 读取项目内文件
- 执行已知的构建命令
- Git 操作（status, diff, log）
- 常见的包管理命令

#### 需要确认的操作

- 安装新依赖
- 删除文件
- 修改项目外文件
- 执行未知命令
- 网络请求到新域名

#### 自动拒绝的操作

- 删除系统文件
- 修改关键配置
- 执行明显危险的操作

### 自动模式回退

当分类器多次阻止操作时，会回退到需要用户确认：

```bash
# 非交互模式下的回退
claude --permission-mode auto -p "task"
```

---

## 总结

### 权限模式速查

| 模式 | 命令 | 说明 |
|------|------|------|
| Default | `--permission-mode default` | 每次确认 |
| Plan | `--permission-mode plan` | 只读模式 |
| Auto | `--permission-mode auto` | AI 自动判断 |
| Bypass | `--permission-mode bypass` | 跳过检查 |

### 权限规则速查

```json
{
  "permissions": {
    "allow": ["Read", "Bash(git *)"],
    "deny": ["Bash(rm -rf /*)"]
  }
}
```

### 安全建议

1. **新项目** - 使用 Default 或 Plan 模式
2. **日常开发** - 使用 Auto 模式 + 合理的 allow 规则
3. **自动化脚本** - 使用 Bypass 模式在隔离环境
4. **敏感项目** - 使用沙箱 + 严格的 deny 规则

### 下一步

- [第12章：最佳实践](./12-best-practices.md) - 提高使用效率
- [第8章：钩子系统](./08-hooks.md) - 自动化权限管理
