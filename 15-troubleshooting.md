# 第15章：故障排除

> 本章介绍 Claude Code 的常见问题、调试技巧和获取帮助的方法。

## 目录

- [常见错误](#常见错误)
- [调试技巧](#调试技巧)
- [日志分析](#日志分析)
- [性能问题](#性能问题)
- [获取帮助](#获取帮助)
- [总结](#总结)

---

## 常见错误

### 安装问题

#### 命令未找到

**症状：**
```bash
$ claude
bash: claude: command not found
```

**解决方案：**

```bash
# 检查安装位置
which claude || where claude

# 检查 PATH
echo $PATH

# 添加到 PATH（如果使用用户安装）
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# zsh 用户
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

#### 权限被拒绝

**症状：**
```bash
$ claude
bash: /usr/local/bin/claude: Permission denied
```

**解决方案：**

```bash
# 添加执行权限
chmod +x ~/.local/bin/claude
# 或
sudo chmod +x /usr/local/bin/claude
```

#### 证书错误

**症状：**
```bash
curl: (60) SSL certificate problem
```

**解决方案：**

```bash
# 更新 CA 证书
# Ubuntu/Debian
sudo update-ca-certificates

# macOS
brew install ca-certificates

# 或使用 -k 跳过验证（不推荐）
curl -fsSLk https://claude.ai/install.sh | bash
```

### 认证问题

#### 登录失败

**症状：**
```
Authentication failed
```

**解决方案：**

```bash
# 重新登录
claude auth logout
claude auth login

# 检查网络
ping claude.ai

# 检查代理设置
echo $HTTP_PROXY
echo $HTTPS_PROXY
```

#### API 密钥无效

**症状：**
```
Invalid API key
```

**解决方案：**

```bash
# 检查 API 密钥
claude auth status

# 使用 Console 登录
claude auth login --console

# 或设置环境变量
export ANTHROPIC_API_KEY=sk-ant-xxx
```

### 权限问题

#### 操作被拒绝

**症状：**
```
Permission denied for tool: Bash
```

**解决方案：**

在 settings.json 中添加权限配置：

```json
  "permissions": {
    "allow": [
      "Bash(your-command *)"
    ]
  }
}
```

#### 钩子阻止操作

**症状：**
```
Hook blocked this operation
```

**解决方案：**

```bash
# 查看钩子配置
cat .claude/settings.json | jq '.hooks'

# 禁用所有钩子
{
  "disableAllHooks": true
}
```

### 上下文问题

#### 上下文过长

**症状：**
- Claude 开始"忘记"之前的对话
- 响应质量下降

**解决方案：**

```
# 清理上下文
你: /clear

# 压缩历史
你: /compact

# 使用子代理处理探索任务
你: 使用子代理调查...
```

#### CLAUDE.md 未加载

**症状：**
- Claude 不遵循项目规则

**解决方案：**

```bash
# 检查 CLAUDE.md 位置
ls -la CLAUDE.md
ls -la .claude/CLAUDE.md

# 查看加载的文件
claude
> /memory
```

### MCP 问题

#### MCP 服务器无法启动

**症状：**
```
Failed to start MCP server: github
```

**解决方案：**

```bash
# 启用调试
claude --debug "mcp"

# 手动测试 MCP 服务器
npx -y @anthropic-ai/mcp-server-github

# 检查环境变量
echo $GITHUB_TOKEN
```

#### MCP 工具调用失败

**症状：**
```
MCP tool call failed
```

**解决方案：**

在 settings.json 中添加 MCP 工具权限：

```json
  "permissions": {
    "allow": [
      "mcp__github__*"
    ]
  }
}
```

---

## 调试技巧

### 启用调试模式

```bash
# 启用所有调试
claude --debug

# 只调试特定类别
claude --debug "api,hooks,mcp"

# 排除某些类别
claude --debug "!statsig,!file"

# 详细日志
claude --verbose
```

### 调试类别

| 类别 | 说明 |
|------|------|
| `api` | API 调用 |
| `hooks` | 钩子执行 |
| `mcp` | MCP 服务器 |
| `file` | 文件操作 |
| `statsig` | 统计信息 |

### 使用 /debug 技能

```bash
/debug 当前会话出现异常行为
```

### 检查配置

```bash
# 查看当前配置
claude
> /config

# 查看权限设置
> /permissions

# 查看记忆状态
> /memory

# 查看 MCP 状态
> /mcp
```

---

## 日志分析

### 日志位置

| 平台 | 日志路径 |
|------|----------|
| macOS | `~/.claude/logs/` |
| Linux | `~/.claude/logs/` |
| Windows | `%USERPROFILE%\.claude\logs\` |

### 查看日志

```bash
# 查看最新日志
tail -f ~/.claude/logs/latest.log

# 查看错误日志
grep -i error ~/.claude/logs/*.log

# 查看特定时间的日志
grep "2024-01-15" ~/.claude/logs/latest.log
```

### 日志分析示例

```bash
# 查找失败的 API 调用
grep "error" ~/.claude/logs/latest.log | grep "api"

# 查找 MCP 问题
grep "mcp" ~/.claude/logs/latest.log | grep -i "fail\|error"

# 统计错误类型
grep -o "error.*" ~/.claude/logs/latest.log | sort | uniq -c
```

---

## 性能问题

### 响应缓慢

**可能原因：**
1. 上下文过长
2. 网络延迟
3. API 服务器负载

**解决方案：**

```bash
# 减少上下文
你: /compact

# 使用更快的模型
claude --model haiku

# 检查网络延迟
ping api.anthropic.com
```

### 内存占用高

**可能原因：**
1. 大量文件读取
2. 长会话历史

**解决方案：**

```bash
# 清理会话
你: /clear

# 限制工具
claude --tools "Bash,Edit,Read"
```

### Token 使用过多

**监控使用：**

```bash
# 查看上下文使用
你: /context

# 设置预算
claude -p "task" --max-budget-usd 5.00
```

**优化策略：**

1. 使用 `@` 引用特定文件而非让 Claude 搜索
2. 使用子代理处理探索任务
3. 定期 `/clear` 清理无关对话
4. 压缩 CLAUDE.md 文件

---

## 获取帮助

### 内置帮助

```bash
# 查看帮助
claude --help

# 在会话中
你: /help

# 查看命令
你: /commands
```

### 官方资源

| 资源 | 链接 |
|------|------|
| **官方文档** | https://code.claude.com/docs |
| **GitHub Issues** | https://github.com/anthropics/claude-code/issues |
| **社区 Discord** | https://anthropic.com/discord |
| **状态页面** | https://status.anthropic.com |

### 报告问题

使用 `/bug` 命令：

```bash
你: /bug 描述你遇到的问题
```

或直接在 GitHub 提交 Issue：

1. 访问 https://github.com/anthropics/claude-code/issues
2. 点击 "New Issue"
3. 提供详细信息：
   - 操作系统和版本
   - Claude Code 版本（`claude --version`）
   - 问题复现步骤
   - 相关日志（如有）

### 问题模板

```markdown
## 问题描述
[描述遇到的问题]

## 环境
- 操作系统: [macOS/Linux/Windows]
- Claude Code 版本: [运行 `claude --version`]
- 模型: [sonnet/opus/haiku]

## 复现步骤
1. [步骤1]
2. [步骤2]
3. [步骤3]

## 预期行为
[描述预期发生什么]

## 实际行为
[描述实际发生什么]

## 日志/截图
[粘贴相关日志或截图]
```

---

## 总结

### 常见问题速查

| 问题 | 解决方案 |
|------|----------|
| 命令未找到 | 检查 PATH，重新安装 |
| 认证失败 | 重新登录，检查网络 |
| 操作被拒绝 | 添加权限规则 |
| 上下文过长 | `/clear` 或 `/compact` |
| MCP 失败 | 检查环境变量，启用调试 |
| 响应缓慢 | 减少上下文，使用更快模型 |

### 调试命令速查

```bash
# 启用调试
claude --debug

# 查看配置
> /config

# 查看日志
tail -f ~/.claude/logs/latest.log

# 报告问题
> /bug 问题描述
```

### 获取帮助

```bash
# 内置帮助
> /help

# 官方文档
https://code.claude.com/docs

# GitHub Issues
https://github.com/anthropics/claude-code/issues

# 社区 Discord
https://anthropic.com/discord
```

---

## 文档结束

恭喜你完成了 Claude Code 完整文档的学习！

### 回顾

- [第1章：概述](./01-overview.md) - 了解 Claude Code
- [第2章：安装指南](./02-installation.md) - 安装配置
- [第3章：快速开始](./03-quickstart.md) - 基本使用
- [第4章：CLI 参考](./04-cli-reference.md) - 命令详解
- [第5章：配置系统](./05-settings.md) - 配置管理
- [第6章：记忆系统](./06-memory.md) - 持久化知识
- [第7章：技能系统](./07-skills.md) - 自定义扩展
- [第8章：钩子系统](./08-hooks.md) - 自动化工作流
- [第9章：MCP 集成](./09-mcp.md) - 外部工具连接
- [第10章：子代理](./10-subagents.md) - 并行处理
- [第11章：权限系统](./11-permissions.md) - 安全控制
- [第12章：最佳实践](./12-best-practices.md) - 提高效率
- [第13章：常见工作流](./13-common-workflows.md) - 实际应用
- [第14章：IDE 集成](./14-ides-integration.md) - 开发环境
- [第15章：故障排除](./15-troubleshooting.md) - 解决问题

祝你使用愉快！
