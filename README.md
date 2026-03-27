# Claude Code 完整中文文档

> 本文档基于 Claude Code 官方文档编写，提供详尽的中文指南。

## 什么是 Claude Code？

Claude Code 是 Anthropic 官方推出的智能编程代理工具，运行在终端、IDE、桌面应用和浏览器中。它能理解你的整个代码库，通过自然语言命令帮助你编写代码、修复 bug、执行日常任务和处理 Git 工作流。

## 文档目录

### 第一部分：入门

| 章节 | 文件 | 说明 |
|------|------|------|
| 第1章 | [01-overview.md](./01-overview.md) | **概述** - Claude Code 是什么、核心能力、适用场景 |
| 第2章 | [02-installation.md](./02-installation.md) | **安装指南** - 系统要求、各平台安装方法、更新卸载 |
| 第3章 | [03-quickstart.md](./03-quickstart.md) | **快速开始** - 第一次启动、基本使用流程、简单示例 |

### 第二部分：核心功能

| 章节 | 文件 | 说明 |
|------|------|------|
| 第4章 | [04-cli-reference.md](./04-cli-reference.md) | **CLI 命令参考** - 所有命令和参数详解 |
| 第5章 | [05-settings.md](./05-settings.md) | **配置系统** - 配置作用域、settings.json 详解 |
| 第6章 | [06-memory.md](./06-memory.md) | **记忆系统** - CLAUDE.md 文件、自动记忆 |

### 第三部分：扩展能力

| 章节 | 文件 | 说明 |
|------|------|------|
| 第7章 | [07-skills.md](./07-skills.md) | **技能系统** - 创建自定义技能、内置技能 |
| 第8章 | [08-hooks.md](./08-hooks.md) | **钩子系统** - 钩子生命周期、配置与示例 |
| 第9章 | [09-mcp.md](./09-mcp.md) | **MCP 集成** - 连接外部工具和服务 |
| 第10章 | [10-subagents.md](./10-subagents.md) | **子代理** - 委托任务给专门的代理 |

### 第四部分：安全与权限

| 章节 | 文件 | 说明 |
|------|------|------|
| 第11章 | [11-permissions.md](./11-permissions.md) | **权限系统** - 权限模式、权限规则、沙箱隔离 |

### 第五部分：实践指南

| 章节 | 文件 | 说明 |
|------|------|------|
| 第12章 | [12-best-practices.md](./12-best-practices.md) | **最佳实践** - 提示技巧、上下文管理 |
| 第13章 | [13-common-workflows.md](./13-common-workflows.md) | **常见工作流** - 代码审查、调试、Git 操作 |
| 第14章 | [14-ides-integration.md](./14-ides-integration.md) | **IDE 集成** - VS Code、JetBrains、桌面应用 |

### 第六部分：浏览器自动化 MCP

| 章节 | 文件 | 说明 |
|------|------|------|
| 第16章 | [16-chrome-devtools-mcp.md](./16-chrome-devtools-mcp.md) | **Chrome DevTools MCP** - 性能分析、深度调试、弱网测试 |
| 第17章 | [17-playwright-mcp.md](./17-playwright-mcp.md) | **Playwright MCP** - 跨浏览器测试、API 测试 |

### 第七部分：实用技能推荐

| 章节 | 文件 | 说明 |
|------|------|------|
| 第18章 | [18-recommended-skills.md](./18-recommended-skills.md) | **实用 Skills 推荐** - Superpowers 开发流程框架 |

### 第八部分：附录

| 章节 | 文件 | 说明 |
|------|------|------|
| 第15章 | [15-troubleshooting.md](./15-troubleshooting.md) | **故障排除** - 常见错误、调试技巧、获取帮助 |

## 快速导航

### 我想要...

- **了解 Claude Code 能做什么** → [第1章：概述](./01-overview.md)
- **安装 Claude Code** → [第2章：安装指南](./02-installation.md)
- **快速上手使用** → [第3章：快速开始](./03-quickstart.md)
- **查看所有命令** → [第4章：CLI 参考](./04-cli-reference.md)
- **配置 Claude Code** → [第5章：配置系统](./05-settings.md)
- **让 Claude 记住我的偏好** → [第6章：记忆系统](./06-memory.md)
- **创建自定义技能** → [第7章：技能系统](./07-skills.md)
- **自动化工作流** → [第8章：钩子系统](./08-hooks.md)
- **连接外部工具** → [第9章：MCP 集成](./09-mcp.md)
- **并行处理任务** → [第10章：子代理](./10-subagents.md)
- **配置权限和安全** → [第11章：权限系统](./11-permissions.md)
- **提高使用效率** → [第12章：最佳实践](./12-best-practices.md)
- **学习常用工作流** → [第13章：常见工作流](./13-common-workflows.md)
- **在 IDE 中使用** → [第14章：IDE 集成](./14-ides-integration.md)
- **解决遇到的问题** → [第15章：故障排除](./15-troubleshooting.md)
- **浏览器性能分析** → [第16章：Chrome DevTools MCP](./16-chrome-devtools-mcp.md)
- **跨浏览器测试** → [第17章：Playwright MCP](./17-playwright-mcp.md)
- **规范化开发流程** → [第18章：实用 Skills 推荐](./18-recommended-skills.md)

## 官方资源

- **官方文档**：https://code.claude.com/docs/en/overview
- **GitHub 仓库**：https://github.com/anthropics/claude-code
- **问题反馈**：https://github.com/anthropics/claude-code/issues
- **社区讨论**：https://anthropic.com/discord

## 版本信息

- 文档编写日期：2026年3月
- Claude Code 版本：v2.1.x+

---

*本文档基于 Claude Code 官方文档整理翻译，仅供学习参考。*
