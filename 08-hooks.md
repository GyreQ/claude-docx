# 第8章：钩子系统

> 本章详细介绍 Claude Code 的钩子系统，包括钩子生命周期、配置方法和常用示例。

## 目录

- [钩子系统概述](#钩子系统概述)
- [钩子生命周期](#钩子生命周期)
- [配置钩子](#配置钩子)
- [钩子类型](#钩子类型)
- [常用钩子示例](#常用钩子示例)
- [调试钩子](#调试钩子)
- [总结](#总结)

---

## 钩子系统概述

### 什么是钩子？

钩子（Hooks）是在 Claude Code 生命周期的特定点自动执行的脚本或命令。它们让你能够：

1. **自动化工作流** - 在特定事件发生时自动执行操作
2. **验证操作** - 在操作执行前进行验证
3. **阻止危险命令** - 防止执行危险操作
4. **提供反馈** - 在操作完成后提供额外信息

### 钩子 vs 其他自动化方式

| 方式 | 触发时机 | 用途 |
|------|----------|------|
| **钩子** | 生命周期事件 | 自动化、验证、阻止 |
| **技能** | 用户/Claude 调用 | 知识注入、工作流 |
| **CLAUDE.md** | 会话开始 | 行为指导 |

### 钩子配置位置

| 位置 | 作用域 |
|------|--------|
| `~/.claude/settings.json` | 用户级 |
| `.claude/settings.json` | 项目级 |
| `.claude/settings.local.json` | 本地级 |
| 插件 `hooks/hooks.json` | 插件级 |

---

## 钩子生命周期

### 完整生命周期

```
SessionStart
     │
     ▼
[PreToolUse ──► PermissionRequest ──► PostToolUse]
     │                                           │
     │         ┌─────────────────┐               │
     └────────►│   Tool 执行     │◄──────────────┘
               └─────────────────┘
                        │
     ┌──────────────────┼──────────────────┐
     ▼                  ▼                  ▼
SubagentStart      TaskCompleted     SubagentStop
     │                  │                  │
     └──────────────────┼──────────────────┘
                        ▼
                      Stop
                        │
     ┌──────────────────┼──────────────────┐
     ▼                  ▼                  ▼
  StopFailure      PreCompact         TeammateIdle
                        │
                        ▼
                   PostCompact
                        │
                        ▼
                   SessionEnd
```

### 事件说明

| 事件 | 触发时机 | 可阻止 |
|------|----------|--------|
| `SessionStart` | 会话开始时 | 否 |
| `PreToolUse` | 工具执行前 | **是** |
| `PermissionRequest` | 权限请求时 | **是** |
| `PostToolUse` | 工具执行后 | 否 |
| `SubagentStart` | 子代理启动时 | 否 |
| `SubagentStop` | 子代理停止时 | 否 |
| `TaskCompleted` | 任务完成时 | 否 |
| `Stop` | Claude 响应完成时 | **是** |
| `StopFailure` | 响应失败时 | 否 |
| `PreCompact` | 压缩上下文前 | 否 |
| `PostCompact` | 压缩上下文后 | 否 |
| `TeammateIdle` | 团队代理空闲时 | 否 |
| `SessionEnd` | 会话结束时 | 否 |

---

## 配置钩子

### 基本配置结构

```json
{
  "hooks": {
    "<EventName>": [
      {
        "matcher": "<pattern>",
        "hooks": [
          {
            "type": "<type>",
            // 钩子特定配置
          }
        ]
      }
    ]
  }
}
```

### 钩子类型

#### 1. command 类型

执行 Shell 命令：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "eslint --fix $FILE"
          }
        ]
      }
    ]
  }
}
```

#### 2. http 类型

发送 HTTP 请求：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "http",
            "url": "https://api.example.com/notify",
            "headers": {
              "Authorization": "Bearer $TOKEN"
            },
            "allowedEnvVars": ["TOKEN"]
          }
        ]
      }
    ]
  }
}
```

#### 3. prompt 类型

发送提示给 Claude：

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "检查是否有遗漏的测试用例"
          }
        ]
      }
    ]
  }
}
```

### Matcher 匹配器

不同事件支持不同的匹配字段：

| 事件 | 匹配字段 | 示例 |
|------|----------|------|
| `PreToolUse` | 工具名称 | `Bash`, `Edit\|Write`, `mcp__.*` |
| `PostToolUse` | 工具名称 | 同上 |
| `SessionStart` | 启动方式 | `startup`, `resume`, `clear`, `compact` |
| `Notification` | 通知类型 | `permission_prompt`, `idle_prompt` |

---

## 常用钩子示例

### 1. 阻止危险命令

阻止 `rm -rf` 命令：

```bash
#!/bin/bash
# .claude/hooks/block-rm.sh

COMMAND=$(jq -r '.tool_input.command')

if echo "$COMMAND" | grep -qE 'rm -rf\s+(/\S*|~)'; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "禁止删除根目录或用户目录"
    }
  }'
  exit 2
fi

exit 0
```

配置：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/block-rm.sh"
          }
        ]
      }
    ]
  }
}
```

### 2. 自动格式化代码

编辑文件后自动运行 linter：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "eslint --fix $FILE && prettier --write $FILE"
          }
        ]
      }
    ]
  }
}
```

### 3. 会话开始时设置环境

```bash
#!/bin/bash
# .claude/hooks/session-setup.sh

if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=development' >> "$CLAUDE_ENV_FILE"
  echo 'export DEBUG=true' >> "$CLAUDE_ENV_FILE"
fi

echo "会话环境已配置"
```

配置：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/session-setup.sh"
          }
        ]
      }
    ]
  }
}
```

### 4. 提交前检查

阻止提交如果测试未通过：

```bash
#!/bin/bash
# .claude/hooks/pre-commit.sh

COMMAND=$(jq -r '.tool_input.command')

if echo "$COMMAND" | grep -q 'git commit'; then
  # 运行测试
  if ! npm test 2>&1; then
    jq -n '{
      hookSpecificOutput: {
        hookEventName: "PreToolUse",
        permissionDecision: "deny",
        permissionDecisionReason: "测试未通过，无法提交"
      }
    }'
    exit 2
  fi
fi

exit 0
```

### 5. 文件变更通知

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "http",
            "url": "https://hooks.slack.com/services/XXX/YYY/ZZZ",
            "headers": {
              "Content-Type": "application/json"
            },
            "body": {
              "text": "文件 $FILE 已被修改"
            }
          }
        ]
      }
    ]
  }
}
```

### 6. 阻止响应停止

让 Claude 继续工作：

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "jq -n '{decision: \"block\", reason: \"请继续下一个任务\"}'"
          }
        ]
      }
    ]
  }
}
```

### 7. 保护敏感文件

```bash
#!/bin/bash
# .claude/hooks/protect-files.sh

FILE=$(jq -r '.tool_input.file_path // .tool_input.path // empty')

PROTECTED_FILES=(
  ".env"
  ".env.local"
  "credentials.json"
  "*.pem"
  "*.key"
)

for pattern in "${PROTECTED_FILES[@]}"; do
  if [[ "$FILE" == *$pattern* ]]; then
    jq -n '{
      hookSpecificOutput: {
        hookEventName: "PreToolUse",
        permissionDecision: "deny",
        permissionDecisionReason: "禁止修改敏感文件"
      }
    }'
    exit 2
  fi
done

exit 0
```

---

## 钩子输出格式

### 退出码

| 退出码 | 含义 |
|--------|------|
| `0` | 成功，解析 stdout JSON |
| `2` | 阻塞错误，stderr 反馈给 Claude |
| 其他 | 非阻塞错误，继续执行 |

### JSON 输出字段

```json
{
  "continue": false,           // false 时停止处理后续钩子
  "stopReason": "原因",         // 停止原因（用户可见）
  "systemMessage": "警告",      // 警告消息
  "hookSpecificOutput": {       // 事件特定输出
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "原因"
  }
}
```

### PreToolUse 特定字段

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",        // "allow" 或 "deny"
    "permissionDecisionReason": "原因",
    "modifiedToolInput": {               // 修改后的工具输入
      "command": "modified command"
    }
  }
}
```

### PostToolUse 特定字段

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "feedback": "反馈信息"              // 提供给 Claude 的反馈
  }
}
```

---

## 调试钩子

### 启用调试模式

```bash
# 启用所有调试
claude --debug

# 只调试钩子
claude --debug "hooks"

# 排除其他调试
claude --debug "hooks,!statsig"
```

### 查看钩子状态

```bash
claude
> /hooks
```

### 常见问题

#### 钩子没有执行

1. 检查配置文件位置是否正确
2. 检查 JSON 语法是否正确
3. 检查 matcher 是否匹配
4. 检查脚本是否有执行权限

```bash
# 添加执行权限
chmod +x .claude/hooks/*.sh
```

#### 钩子执行失败

1. 查看 debug 输出
2. 手动测试脚本
3. 检查环境变量

```bash
# 手动测试钩子脚本
echo '{"tool_input": {"command": "rm -rf /"}}' | .claude/hooks/block-rm.sh
```

---

## 总结

### 钩子快速参考

| 事件 | 用途 | 可阻止 |
|------|------|--------|
| `SessionStart` | 会话初始化 | 否 |
| `PreToolUse` | 验证/阻止操作 | **是** |
| `PostToolUse` | 后处理/反馈 | 否 |
| `Stop` | 阻止响应停止 | **是** |

### 常用配置模板

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": ".claude/hooks/validate.sh" }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "eslint --fix $FILE" }]
      }
    ]
  }
}
```

### 下一步

- [第9章：MCP 集成](./09-mcp.md) - 连接外部工具
- [第11章：权限系统](./11-permissions.md) - 深入了解权限
