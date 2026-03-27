# 第4章：CLI 命令参考

> 本章详细介绍 Claude Code 命令行界面的所有命令、参数和使用方法。

## 目录

- [CLI 命令概览](#cli-命令概览)
- [启动命令](#启动命令)
- [CLI 参数详解](#cli-参数详解)
- [管道和脚本用法](#管道和脚本用法)
- [非交互模式](#非交互模式)
- [环境变量](#环境变量)
- [总结](#总结)

---

## CLI 命令概览

### 基本命令格式

```bash
claude [命令] [参数] [初始提示]
```

### 命令列表

| 命令 | 说明 | 示例 |
|------|------|------|
| `claude` | 启动交互式会话 | `claude` |
| `claude "prompt"` | 带初始提示启动 | `claude "解释这个项目"` |
| `claude -p "prompt"` | 非交互模式 | `claude -p "检查类型错误"` |
| `claude -c` | 继续最近会话 | `claude -c` |
| `claude -r <session>` | 恢复指定会话 | `claude -r auth-refactor` |
| `claude update` | 更新版本 | `claude update` |
| `claude auth login` | 登录账户 | `claude auth login` |
| `claude auth logout` | 登出账户 | `claude auth logout` |
| `claude auth status` | 查看认证状态 | `claude auth status` |
| `claude mcp` | 配置 MCP 服务器 | `claude mcp add ...` |
| `claude agents` | 列出子代理 | `claude agents` |

---

## 启动命令

### 交互式会话

```bash
# 基本启动
claude

# 带初始提示启动
claude "分析这个项目的架构"

# 在指定目录启动
cd /path/to/project && claude
```

### 继续会话

```bash
# 继续当前目录最近的会话
claude -c
claude --continue

# 显示会话选择器
claude -r
claude --resume

# 恢复指定会话（通过 ID 或名称）
claude -r "auth-refactor"
claude --resume "550e8400-e29b-41d4-a716-446655440000"
```

### 命名会话

```bash
# 设置会话名称（便于后续恢复）
claude -n "oauth-migration"
claude --name "oauth-migration"

# 带名称和初始提示启动
claude -n "debug-auth" "调查登录问题"
```

### 认证命令

```bash
# 登录 Claude 账户
claude auth login

# 使用 Anthropic Console API 登录
claude auth login --console

# 使用 SSO 登录
claude auth login --sso

# 预填充邮箱
claude auth login --email your@email.com

# 登出
claude auth logout

# 查看认证状态（JSON 格式）
claude auth status

# 查看认证状态（文本格式）
claude auth status --text
```

### 更新命令

```bash
# 更新到最新版本
claude update

# 查看当前版本
claude --version
claude -v
```

### MCP 命令

```bash
# 添加 MCP 服务器
claude mcp add <name> -- <command>

# 示例：添加 PostgreSQL MCP
claude mcp add postgres -- npx -y @anthropic-ai/mcp-server-postgres

# 列出 MCP 服务器
claude mcp list

# 移除 MCP 服务器
claude mcp remove <name>
```

---

## CLI 参数详解

### 核心参数

#### --model, -m

设置会话使用的模型。

```bash
# 使用 Sonnet（默认）
claude --model sonnet
claude --model claude-sonnet-4-6

# 使用 Opus（更强的推理能力）
claude --model opus
claude --model claude-opus-4-6

# 使用 Haiku（更快、更便宜）
claude --model haiku
claude --model claude-haiku-4-5
```

| 模型别名 | 完整 ID | 特点 |
|----------|---------|------|
| `sonnet` | `claude-sonnet-4-6` | 平衡性能和速度 |
| `opus` | `claude-opus-4-6` | 最强推理能力 |
| `haiku` | `claude-haiku-4-5` | 快速响应 |

#### --permission-mode

设置权限模式。

```bash
# 默认模式 - 每次请求权限
claude --permission-mode default

# 计划模式 - 只读取不修改
claude --permission-mode plan

# 自动模式 - 分类器自动判断
claude --permission-mode auto

# 绕过模式 - 跳过所有权限检查（危险！）
claude --permission-mode bypass
```

| 模式 | 说明 |
|------|------|
| `default` | 每个操作都请求权限确认 |
| `plan` | 只读模式，用于探索和规划 |
| `auto` | AI 分类器自动判断是否需要权限 |
| `bypass` | 跳过所有权限检查（仅限可信环境） |

#### --effort

设置努力级别（影响思考深度）。

```bash
# 低努力 - 快速响应
claude --effort low

# 中等努力 - 默认
claude --effort medium

# 高努力 - 深度思考
claude --effort high

# 最高努力 - 仅 Opus 4.6 支持
claude --effort max --model opus
```

| 级别 | 说明 | 适用场景 |
|------|------|----------|
| `low` | 快速响应 | 简单查询、快速修复 |
| `medium` | 默认平衡 | 大多数任务 |
| `high` | 深度思考 | 复杂问题、架构设计 |
| `max` | 最深思考 | 最困难的问题（仅 Opus） |

### 文件和目录参数

#### --add-dir

添加额外的工作目录。

```bash
# 添加单个目录
claude --add-dir ../shared-lib

# 添加多个目录
claude --add-dir ../apps ../libs ../config
```

#### --worktree, -w

在隔离的 git worktree 中运行。

```bash
# 自动创建 worktree
claude -w

# 指定 worktree 名称
claude -w feature-auth
```

### 工具控制参数

#### --tools

限制可用的工具。

```bash
# 只使用基础工具
claude --tools "Bash,Edit,Read"

# 禁用所有工具（只读对话）
claude --tools ""

# 使用所有默认工具
claude --tools "default"
```

#### --allowedTools

设置免确认的工具。

```bash
# 允许 Git 相关命令免确认
claude --allowedTools "Bash(git *)"

# 允许读取操作免确认
claude --allowedTools "Read,Grep,Glob"

# 多个工具
claude --allowedTools "Bash(git *)" "Bash(npm *)" "Read"
```

#### --disallowedTools

禁用特定工具。

```bash
# 禁用危险命令
claude --disallowedTools "Bash(rm -rf *)" "Bash(sudo *)"

# 禁用写入操作
claude --disallowedTools "Edit,Write"
```

### 系统提示参数

#### --system-prompt

完全替换系统提示。

```bash
claude --system-prompt "你是一个 Python 专家，专注于编写清晰、高效的代码"
```

#### --system-prompt-file

从文件加载系统提示。

```bash
claude --system-prompt-file ./prompts/python-expert.txt
```

#### --append-system-prompt

追加到默认系统提示。

```bash
claude --append-system-prompt "始终使用 TypeScript 严格模式"
```

#### --append-system-prompt-file

从文件追加系统提示。

```bash
claude --append-system-prompt-file ./prompts/coding-standards.txt
```

> **注意**：`--system-prompt` 和 `--system-prompt-file` 互斥，不能同时使用。`--append-*` 参数可以与替换参数结合使用。

### 输出控制参数

#### --output-format

设置非交互模式的输出格式。

```bash
# 文本输出（默认）
claude -p "解释这个函数" --output-format text

# JSON 输出
claude -p "列出 API 端点" --output-format json

# 流式 JSON 输出
claude -p "分析日志" --output-format stream-json
```

| 格式 | 说明 |
|------|------|
| `text` | 纯文本输出 |
| `json` | 结构化 JSON 输出 |
| `stream-json` | 流式 JSON，适合实时处理 |

#### --json-schema

要求结构化 JSON 输出。

```bash
# 定义输出格式
claude -p "分析代码质量" --json-schema '{
  "type": "object",
  "properties": {
    "score": {"type": "number"},
    "issues": {"type": "array"}
  }
}'
```

### 其他参数

#### --print, -p

非交互模式，打印结果后退出。

```bash
claude -p "解释这个项目"
```

#### --max-turns

限制代理循环次数。

```bash
# 最多执行 5 次操作
claude -p "修复 lint 错误" --max-turns 5
```

#### --max-budget-usd

设置 API 调用预算上限。

```bash
# 最多花费 5 美元
claude -p "重构整个项目" --max-budget-usd 5.00
```

#### --fallback-model

设置备用模型（当主模型过载时）。

```bash
claude -p "分析代码" --fallback-model sonnet
```

#### --mcp-config

加载 MCP 服务器配置。

```bash
# 从文件加载
claude --mcp-config ./mcp-servers.json

# 从 JSON 字符串加载
claude --mcp-config '{"mcpServers":{...}}'

# 多个配置文件
claude --mcp-config ./mcp1.json --mcp-config ./mcp2.json
```

#### --strict-mcp-config

只使用 `--mcp-config` 指定的 MCP，忽略其他配置。

```bash
claude --strict-mcp-config --mcp-config ./mcp.json
```

#### --debug

启用调试模式。

```bash
# 启用所有调试
claude --debug

# 只调试特定类别
claude --debug "api,hooks"

# 排除某些类别
claude --debug "!statsig,!file"
```

#### --verbose

启用详细日志。

```bash
claude --verbose
```

#### --bare

最小模式，跳过自动发现。

```bash
claude --bare -p "快速查询"
```

此模式下跳过：
- 钩子自动发现
- 技能加载
- 插件加载
- MCP 服务器加载
- 自动记忆加载
- CLAUDE.md 加载

#### --no-chrome

禁用 Chrome 浏览器集成。

```bash
claude --no-chrome
```

#### --chrome

启用 Chrome 浏览器集成。

```bash
claude --chrome
```

#### --remote

创建远程 Web 会话。

```bash
claude --remote "修复登录 bug"
```

#### --remote-control, --rc

启用远程控制模式。

```bash
# 交互式远程控制
claude --remote-control "我的项目"

# 服务器模式（无本地会话）
claude remote-control --name "My Project"
```

#### --teleport

从 Web 恢复会话到本地。

```bash
claude --teleport
```

#### --fork-session

恢复会话时创建新 ID。

```bash
claude --resume abc123 --fork-session
```

#### --session-id

使用指定的会话 ID。

```bash
claude --session-id "550e8400-e29b-41d4-a716-446655440000"
```

#### --setting-sources

指定加载配置的来源。

```bash
# 只加载用户和项目配置
claude --setting-sources user,project
```

#### --settings

加载额外的配置文件。

```bash
claude --settings ./custom-settings.json
```

---

## 管道和脚本用法

### 管道输入

```bash
# 分析日志文件
cat error.log | claude -p "分析这些错误日志"

# 处理 git diff
git diff main | claude -p "审查这些更改"

# 分析命令输出
npm test 2>&1 | claude -p "修复失败的测试"

# 分析多个文件
cat file1.ts file2.ts | claude -p "比较这两个文件"
```

### 与其他命令结合

```bash
# 查找并处理文件
find . -name "*.test.ts" | claude -p "列出所有测试文件的功能"

# 处理 git 状态
git status --porcelain | claude -p "总结当前的更改"

# 处理 JSON 输出
gh pr list --json title,url | claude -p "生成 PR 摘要报告"
```

### 在脚本中使用

```bash
#!/bin/bash

# 自动化代码审查脚本
echo "开始代码审查..."

# 获取更改的文件
CHANGED_FILES=$(git diff --name-only main)

# 运行 Claude Code
claude -p "审查这些更改的文件：
$CHANGED_FILES

检查：
1. 代码质量
2. 安全问题
3. 性能问题
" --output-format json > review-report.json

echo "审查完成，报告保存到 review-report.json"
```

### 批量处理

```bash
# 批量处理文件
for file in src/**/*.ts; do
  claude -p "为 $file 添加类型注释" --allowedTools "Edit"
done

# 批量迁移
cat files-to-migrate.txt | while read file; do
  claude -p "将 $file 从 CommonJS 迁移到 ES Modules"
done
```

---

## 非交互模式

### 基本用法

非交互模式适用于自动化场景：

```bash
# 单次查询
claude -p "解释这个函数的作用"

# 指定输出格式
claude -p "列出所有 API 端点" --output-format json

# 设置限制
claude -p "修复所有 lint 错误" --max-turns 10 --max-budget-usd 2.00
```

### CI/CD 集成

```yaml
# GitHub Actions 示例
name: Code Review

on: [pull_request]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Claude Code
        run: curl -fsSL https://claude.ai/install.sh | bash

      - name: Run Code Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p "审查这个 PR 的代码更改" \
            --allowedTools "Read,Grep,Glob" \
            --output-format json > review.json

      - name: Post Review
        run: |
          # 处理 review.json 并发布评论
```

### 结构化输出

```bash
# 使用 JSON Schema 确保输出格式
claude -p "分析代码质量" --json-schema '{
  "type": "object",
  "properties": {
    "score": { "type": "integer", "minimum": 0, "maximum": 100 },
    "issues": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "file": { "type": "string" },
          "line": { "type": "integer" },
          "message": { "type": "string" },
          "severity": { "type": "string", "enum": ["error", "warning", "info"] }
        }
      }
    }
  },
  "required": ["score", "issues"]
}'
```

### 流式处理

```bash
# 流式 JSON 输出，实时处理
claude -p "分析大型日志文件" \
  --output-format stream-json \
  --include-partial-messages | \
  jq -c 'select(.type == "content_block_delta") | .delta.text'
```

---

## 环境变量

### 认证相关

| 变量 | 说明 |
|------|------|
| `ANTHROPIC_API_KEY` | API 密钥（Console 用户） |
| `CLAUDE_CODE_API_KEY` | Claude Code 专用 API 密钥 |

### 配置相关

| 变量 | 说明 |
|------|------|
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | 设为 `1` 禁用自动记忆 |
| `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` | 设为 `1` 从 `--add-dir` 加载 CLAUDE.md |
| `SLASH_COMMAND_TOOL_CHAR_BUDGET` | 技能描述的字符预算 |

### 代理相关

| 变量 | 说明 |
|------|------|
| `HTTP_PROXY` | HTTP 代理地址 |
| `HTTPS_PROXY` | HTTPS 代理地址 |
| `NO_PROXY` | 不使用代理的地址 |

### 使用示例

```bash
# 使用 API 密钥
ANTHROPIC_API_KEY=sk-xxx claude

# 禁用自动记忆
CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 claude

# 设置代理
HTTP_PROXY=http://proxy.example.com:8080 claude
```

---

## 总结

### 常用命令速查表

```bash
# 启动
claude                          # 交互式会话
claude "问题"                   # 带提示启动
claude -c                       # 继续会话
claude -p "问题"                # 非交互模式

# 认证
claude auth login               # 登录
claude auth logout              # 登出
claude auth status              # 查看状态

# 更新
claude update                   # 更新版本
claude --version                # 查看版本

# MCP
claude mcp add <name> -- <cmd>  # 添加 MCP
claude mcp list                 # 列出 MCP
claude mcp remove <name>        # 移除 MCP
```

### 常用参数速查表

| 参数 | 说明 |
|------|------|
| `--model` | 设置模型 |
| `--permission-mode` | 权限模式 |
| `--effort` | 努力级别 |
| `--output-format` | 输出格式 |
| `--allowedTools` | 免确认工具 |
| `--max-turns` | 最大循环次数 |
| `--max-budget-usd` | 预算上限 |

### 下一步

- [第5章：配置系统](./05-settings.md) - 深入了解配置选项
- [第13章：常见工作流](./13-common-workflows.md) - 学习实际应用场景
