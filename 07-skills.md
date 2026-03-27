# 第7章：技能系统

> 本章详细介绍 Claude Code 的技能系统，包括如何创建、管理和使用自定义技能。

## 目录

- [技能系统概述](#技能系统概述)
- [内置技能](#内置技能)
- [创建自定义技能](#创建自定义技能)
- [技能配置详解](#技能配置详解)
- [高级技能模式](#高级技能模式)
- [技能共享](#技能共享)
- [总结](#总结)

---

## 技能系统概述

### 什么是技能？

技能（Skills）是 Claude Code 的扩展机制，让你能够：

1. **添加领域知识** - 为 Claude 提供项目特定的知识
2. **创建工作流** - 封装可复用的操作流程
3. **自定义行为** - 控制 Claude 的响应方式

### 技能 vs 其他扩展方式

| 方式 | 用途 | 加载时机 |
|------|------|----------|
| **CLAUDE.md** | 持久指令 | 每次会话 |
| **技能** | 按需知识/工作流 | 调用时或相关时 |
| **钩子** | 自动化操作 | 工具执行时 |
| **子代理** | 隔离上下文任务 | 委托时 |

### 技能存储位置

| 位置 | 路径 | 适用范围 |
|------|------|----------|
| 企业级 | 托管配置目录 | 组织所有用户 |
| 个人级 | `~/.claude/skills/<name>/` | 用户所有项目 |
| 项目级 | `.claude/skills/<name>/` | 当前项目 |
| 插件级 | `<plugin>/skills/<name>/` | 插件启用时 |

---

## 内置技能

### 技能列表

| 技能 | 命令 | 说明 |
|------|------|------|
| `/batch` | `/batch <instruction>` | 大规模并行代码变更 |
| `/claude-api` | `/claude-api` | 加载 Claude API 参考 |
| `/debug` | `/debug [description]` | 调试当前会话 |
| `/loop` | `/loop [interval] <prompt>` | 循环执行提示 |
| `/simplify` | `/simplify [focus]` | 代码质量审查 |

### /batch 技能

在大规模代码变更中使用并行代理：

```bash
/batch migrate src/ from JavaScript to TypeScript
```

**工作流程：**
1. 研究代码库，识别需要变更的文件
2. 分解工作为 5-30 个独立单元
3. 展示计划并请求批准
4. 为每个单元启动后台代理
5. 每个代理在隔离的 git worktree 中工作
6. 完成后创建 PR

### /loop 技能

循环执行提示：

```bash
# 默认 10 分钟间隔
/loop check if the deploy finished

# 自定义间隔
/loop 5m check for new PRs

# 每小时执行
/loop 1h run the test suite
```

### /simplify 技能

代码质量审查：

```bash
# 一般审查
/simplify

# 聚焦特定方面
/simplify focus on memory efficiency
/simplify focus on code reuse
```

---

## 创建自定义技能

### 技能目录结构

```
my-skill/
├── SKILL.md           # 主技能文件（必需）
├── template.md        # 模板文件
├── examples.md        # 示例文件
├── reference.md       # 参考文档
└── scripts/
    └── helper.sh      # 辅助脚本
```

### 第一个技能

创建一个代码解释技能：

```bash
# 创建技能目录
mkdir -p ~/.claude/skills/explain-code
```

创建 `~/.claude/skills/explain-code/SKILL.md`：

```markdown
---
name: explain-code
description: 用图表和类比解释代码。当解释代码如何工作、教授代码库或用户问"这是如何工作的"时使用
---

# 代码解释技能

当解释代码时，始终包含：

## 1. 类比开场
用一个日常生活中的类比来解释代码的作用。

## 2. 流程图
使用 ASCII 图表展示流程、结构或关系。

## 3. 代码走读
逐步解释发生了什么。

## 4. 注意事项
指出常见的错误或误解。

保持解释的对话性。对于复杂概念，使用多个类比。
```

### 技能文件结构

```markdown
---
# YAML Frontmatter（配置区域）
name: skill-name
description: 技能描述
---

# 技能内容（Markdown 格式）

你的技能指令...
```

### 测试技能

**自动触发：**
```
你: 这个函数是如何工作的？

Claude 会自动加载 explain-code 技能
```

**手动调用：**
```
你: /explain-code src/auth/login.ts
```

---

## 技能配置详解

### Frontmatter 字段

| 字段 | 必需 | 说明 |
|------|------|------|
| `name` | 否 | 技能名称，默认使用目录名 |
| `description` | 推荐 | 描述，用于 Claude 决定何时使用 |
| `argument-hint` | 否 | 参数提示，如 `[file] [format]` |
| `disable-model-invocation` | 否 | 设为 `true` 禁止自动触发 |
| `user-invocable` | 否 | 设为 `false` 从 `/` 菜单隐藏 |
| `allowed-tools` | 否 | 免确认的工具列表 |
| `model` | 否 | 使用的模型 |
| `effort` | 否 | 努力级别 |
| `context` | 否 | 设为 `fork` 在子代理中运行 |
| `agent` | 否 | 子代理类型 |

### 完整配置示例

```markdown
---
name: deploy
description: 部署应用到生产环境
argument-hint: [environment]
disable-model-invocation: true
allowed-tools: Bash(npm *), Bash(git *), Read
effort: high
---

# 部署技能

部署到 $ARGUMENTS 环境：

## 步骤

1. **运行测试**
   ```bash
   npm test
   ```

2. **构建应用**
   ```bash
   npm run build
   ```

3. **检查构建结果**
   确认 dist/ 目录生成正确

4. **部署**
   ```bash
   npm run deploy:$ARGUMENTS
   ```

5. **验证部署**
   检查健康检查端点

## 注意事项

- 部署前确保所有测试通过
- 检查环境变量配置
- 通知团队成员
```

### 参数处理

技能支持参数传递：

```markdown
---
name: fix-issue
description: 修复 GitHub issue
disable-model-invocation: true
---

修复 GitHub issue #$ARGUMENTS：

1. 使用 `gh issue view $ARGUMENTS` 获取详情
2. 分析问题描述
3. 实现修复
4. 编写测试
5. 创建提交
```

使用：`/fix-issue 123`

### 多参数处理

```markdown
---
name: migrate-component
description: 迁移组件到新框架
---

将 $ARGUMENTS[0] 组件从 $ARGUMENTS[1] 迁移到 $ARGUMENTS[2]。

也可以使用简写：
- $0 = $ARGUMENTS[0]
- $1 = $ARGUMENTS[1]
- $2 = $ARGUMENTS[2]
```

使用：`/migrate-component SearchBar React Vue`

---

## 高级技能模式

### 动态上下文注入

使用 shell 命令注入动态内容：

```markdown
---
name: pr-summary
description: 总结 Pull Request 更改
context: fork
agent: Explore
allowed-tools: Bash(gh *)
---

## PR 上下文

- PR 差异: !`gh pr diff`
- PR 评论: !`gh pr view --comments`
- 更改文件: !`gh pr diff --name-only`

## 任务

总结这个 Pull Request：
1. 列出主要更改
2. 识别潜在问题
3. 建议改进
```

### 在子代理中运行

使用 `context: fork` 在隔离环境中运行：

```markdown
---
name: deep-research
description: 深度研究主题
context: fork
agent: Explore
---

深度研究 $ARGUMENTS：

1. 使用 Glob 和 Grep 查找相关文件
2. 阅读和分析代码
3. 总结发现，包含具体文件引用
```

### 生成可视化输出

技能可以运行脚本生成 HTML 等可视化输出：

```markdown
---
name: codebase-visualizer
description: 生成代码库可视化树状图
allowed-tools: Bash(python *)
---

# 代码库可视化工具

生成交互式 HTML 树状图，显示项目的文件结构。

## 使用方法

从项目根目录运行可视化脚本：

```bash
python ~/.claude/skills/codebase-visualizer/scripts/visualize.py .
```

这会在当前目录创建 `codebase-map.html` 并在浏览器中打开。

## 功能展示

- **可折叠目录**: 点击文件夹展开/折叠
- **文件大小**: 每个文件旁边显示
- **颜色编码**: 不同文件类型不同颜色
```

### 限制工具访问

```markdown
---
name: safe-reader
description: 只读模式探索代码
allowed-tools: Read, Grep, Glob
---

以只读模式探索代码库。你只能读取文件和搜索内容，不能修改任何东西。
```

---

## 技能共享

### 项目级共享

将技能放入项目目录，通过 git 共享：

```bash
# 创建项目技能
mkdir -p .claude/skills/deploy

# 提交到版本控制
git add .claude/skills/
git commit -m "Add deploy skill"
```

### 插件分发

通过插件分发技能：

```
my-plugin/
├── plugin.json
└── skills/
    └── my-skill/
        └── SKILL.md
```

### 企业级部署

通过托管配置部署组织级技能。

---

## 总结

### 技能快速参考

| 操作 | 命令/路径 |
|------|-----------|
| 创建技能 | `mkdir -p ~/.claude/skills/<name>` |
| 技能文件 | `SKILL.md` |
| 调用技能 | `/skill-name [args]` |
| 查看技能 | 技能描述自动出现在上下文中 |

### Frontmatter 速查

```yaml
---
name: skill-name              # 技能名称
description: 描述              # 描述（推荐）
argument-hint: [arg]          # 参数提示
disable-model-invocation: true # 禁止自动触发
user-invocable: false         # 从菜单隐藏
allowed-tools: Read, Bash(*)  # 免确认工具
context: fork                 # 在子代理运行
agent: Explore                # 子代理类型
---
```

### 下一步

- [第8章：钩子系统](./08-hooks.md) - 自动化工作流
- [第10章：子代理](./10-subagents.md) - 隔离上下文任务
