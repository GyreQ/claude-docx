# 第6章：记忆系统

> 本章详细介绍 Claude Code 的记忆系统，包括 CLAUDE.md 文件和自动记忆功能，让 Claude 能够跨会话记住重要信息。

## 目录

- [记忆系统概述](#记忆系统概述)
- [CLAUDE.md 文件](#claude-md-文件)
- [规则文件组织](#规则文件组织)
- [自动记忆](#自动记忆)
- [记忆管理](#记忆管理)
- [最佳实践](#最佳实践)
- [总结](#总结)

---

## 记忆系统概述

Claude Code 有两套互补的记忆系统：

```
┌─────────────────────────────────────────────────────────┐
│                     记忆系统架构                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │              CLAUDE.md 文件                      │   │
│  │          （你编写的持久指令）                    │   │
│  │                                                 │   │
│  │  • 项目编码规范                                 │   │
│  │  • 架构决策                                     │   │
│  │  • 工作流程                                     │   │
│  │  • 技术栈偏好                                   │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │              自动记忆                            │   │
│  │        （Claude 自动学习的知识）                │   │
│  │                                                 │   │
│  │  • 构建命令                                     │   │
│  │  • 调试技巧                                     │   │
│  │  • 用户偏好                                     │   │
│  │  • 问题解决方案                                 │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 两种记忆系统对比

| 方面 | CLAUDE.md | 自动记忆 |
|------|-----------|----------|
| **编写者** | 你 | Claude |
| **内容** | 指令和规则 | 学习和发现 |
| **作用域** | 项目、用户或组织 | 每个工作目录 |
| **加载时机** | 每次会话开始 | 每次会话开始 |
| **用途** | 指导行为 | 积累经验 |

---

## CLAUDE.md 文件

### 文件位置与作用域

| 作用域 | 位置 | 适用范围 | 共享 |
|--------|------|----------|------|
| **托管策略** | 系统目录 | 组织内所有用户 | IT 管理 |
| **用户级** | `~/.claude/CLAUDE.md` | 用户所有项目 | 仅个人 |
| **项目级** | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 当前项目 | 团队共享 |
| **子目录** | `./subdir/CLAUDE.md` | 子目录内文件 | 团队共享 |

### 加载顺序

Claude Code 从当前工作目录向上遍历目录树加载 CLAUDE.md：

```
项目结构：
/home/user/projects/myapp/
├── CLAUDE.md                    # 项目根 CLAUDE.md
├── .claude/
│   └── CLAUDE.md               # .claude 目录中的 CLAUDE.md
├── src/
│   ├── CLAUDE.md               # src 目录的 CLAUDE.md
│   └── api/
│       └── CLAUDE.md           # api 目录的 CLAUDE.md
└── ~/.claude/
    └── CLAUDE.md               # 用户级 CLAUDE.md

加载顺序（从下到上）：
1. ~/.claude/CLAUDE.md          # 用户配置（最先加载）
2. /home/user/projects/myapp/CLAUDE.md
3. /home/user/projects/myapp/.claude/CLAUDE.md
4. /home/user/projects/myapp/src/CLAUDE.md（当处理 src/ 目录时）
5. /home/user/projects/myapp/src/api/CLAUDE.md（当处理 api/ 目录时）
```

### 创建 CLAUDE.md

#### 使用 /init 命令

最简单的方式是使用 `/init` 命令：

```bash
claude
> /init
```

Claude 会分析你的项目并生成一个初始的 CLAUDE.md：

```markdown
# 项目配置

## 技术栈
- TypeScript
- React
- Node.js
- PostgreSQL

## 构建
- `npm run build` - 构建项目
- `npm test` - 运行测试
- `npm run lint` - 代码检查

## 代码规范
- 使用 ESLint 和 Prettier
- 2 空格缩进
- 使用 ES modules

## 架构
- src/components/ - React 组件
- src/api/ - API 路由
- src/lib/ - 工具函数
```

#### 手动创建

```bash
# 在项目根目录创建
touch CLAUDE.md

# 或在 .claude 目录创建
mkdir -p .claude
touch .claude/CLAUDE.md
```

### 编写有效的 CLAUDE.md

#### 基本原则

1. **保持简洁** - 目标 200 行以内
2. **具体明确** - 避免模糊的指令
3. **结构清晰** - 使用标题和列表组织
4. **只写必要内容** - Claude 已知道通用编程知识

#### 示例：项目 CLAUDE.md

```markdown
# MyProject 配置

## 技术栈
- **前端**: React 18 + TypeScript + Tailwind CSS
- **后端**: Node.js + Express + TypeScript
- **数据库**: PostgreSQL + Prisma ORM
- **测试**: Jest + Testing Library

## 常用命令

```bash
npm run dev          # 启动开发服务器
npm run build        # 构建生产版本
npm test             # 运行测试
npm run lint         # 代码检查
npm run db:migrate   # 运行数据库迁移
```

## 代码规范

### TypeScript
- 使用严格模式（strict: true）
- 优先使用 interface 定义类型
- 避免使用 any，使用 unknown 并进行类型守卫

### React
- 使用函数组件和 Hooks
- 组件文件使用 PascalCase 命名
- 样式使用 Tailwind CSS 类名

### API
- RESTful 设计原则
- 统一的错误响应格式
- 所有端点需要认证（除了 /auth/*）

## 项目结构

```
src/
├── components/     # React 组件
├── pages/          # 页面组件
├── api/            # API 路由
├── lib/            # 工具函数
├── hooks/          # 自定义 Hooks
├── types/          # TypeScript 类型定义
└── prisma/         # 数据库模型
```

## 工作流

### 提交前检查
1. 运行 `npm run lint` 确保无错误
2. 运行 `npm test` 确保测试通过
3. 运行 `npm run build` 确保构建成功

### Git 分支命名
- `feature/*` - 新功能
- `fix/*` - Bug 修复
- `refactor/*` - 代码重构
- `docs/*` - 文档更新

## 注意事项

- 数据库迁移文件一旦合并就不要修改
- 敏感配置放在 .env 文件中
- API 密钥永远不要提交到代码库
```

#### 示例：用户级 CLAUDE.md

```markdown
# 个人偏好

## 编辑器
- 使用 VS Code
- 默认使用 2 空格缩进

## 语言偏好
- 注释使用中文
- 变量名使用英文

## 提交信息
- 使用约定式提交（Conventional Commits）
- 格式：`type(scope): description`

## 常用工具
- 包管理器：pnpm
- 测试框架：Vitest
```

### 导入其他文件

CLAUDE.md 可以使用 `@` 语法导入其他文件：

```markdown
# 项目配置

## 项目概述
参见 @README.md

## 依赖配置
参见 @package.json

## 详细规范
参见 @docs/coding-standards.md

## Git 工作流
参见 @~/.claude/git-workflow.md
```

**导入规则：**
- 相对路径相对于当前 CLAUDE.md 文件
- `@~` 开头表示用户主目录
- 最大导入深度 5 层
- 首次导入外部文件会弹出确认对话框

### 排除特定 CLAUDE.md

在 monorepo 中，可以排除不需要的 CLAUDE.md：

```json
// .claude/settings.local.json
{
  "claudeMdExcludes": [
    "**/legacy/**",
    "**/vendor/**",
    "/home/user/projects/monorepo/other-team/.claude/**"
  ]
}
```

---

## 规则文件组织

对于大型项目，可以将指令拆分到 `.claude/rules/` 目录：

### 目录结构

```
项目/
├── .claude/
│   ├── CLAUDE.md           # 主配置文件
│   └── rules/
│       ├── code-style.md   # 代码风格规则
│       ├── testing.md      # 测试规则
│       ├── api.md          # API 规则
│       └── frontend/
│           ├── react.md    # React 规则
│           └── styling.md  # 样式规则
```

### 规则文件示例

#### 通用规则

```markdown
<!-- .claude/rules/code-style.md -->
# 代码风格规则

## 命名约定
- 变量使用 camelCase
- 常量使用 UPPER_SNAKE_CASE
- 类型和接口使用 PascalCase
- 文件名使用 kebab-case

## 格式化
- 使用 Prettier 自动格式化
- 行宽限制 100 字符
- 使用单引号

## 注释
- 公共 API 必须有 JSDoc 注释
- 复杂逻辑需要行内注释解释
```

#### 路径特定规则

规则可以限制只应用于特定路径：

```markdown
<!-- .claude/rules/api.md -->
---
paths:
  - "src/api/**/*.ts"
  - "src/routes/**/*.ts"
---

# API 开发规则

## 端点设计
- 使用 RESTful 风格
- URL 使用 kebab-case
- 响应使用 JSON 格式

## 认证
- 所有端点需要认证（除了 /auth/*）
- 使用 Bearer token 认证

## 错误处理
```typescript
// 标准错误响应格式
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": {}
  }
}
```
```

#### 多路径规则

```markdown
<!-- .claude/rules/frontend/components.md -->
---
paths:
  - "src/components/**/*.tsx"
  - "src/pages/**/*.tsx"
  - "src/**/*Widget*.tsx"
---

# 组件开发规则

## 组件结构
- 使用函数组件
- Props 接口命名为 `${ComponentName}Props`
- 导出组件作为默认导出

## 样式
- 使用 Tailwind CSS
- 遵循移动优先设计
```

### 规则文件加载

- **无条件规则**（没有 `paths` frontmatter）：在会话开始时加载
- **路径规则**：当 Claude 处理匹配路径的文件时加载

---

## 自动记忆

### 工作原理

自动记忆让 Claude 能够跨会话学习和积累知识：

```
┌─────────────────────────────────────────────────────────┐
│                    自动记忆工作流程                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  会话开始                                                │
│     │                                                   │
│     ▼                                                   │
│  加载 MEMORY.md（前 200 行）                             │
│     │                                                   │
│     ▼                                                   │
│  正常工作                                                │
│     │                                                   │
│     ├──► 发现新知识（构建命令、偏好等）                   │
│     │         │                                         │
│     │         ▼                                         │
│     │    写入记忆文件                                    │
│     │         │                                         │
│     │         ▼                                         │
│     │    更新 MEMORY.md 索引                             │
│     │                                                   │
│     ▼                                                   │
│  会话结束                                                │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 存储位置

```
~/.claude/projects/<project-hash>/memory/
├── MEMORY.md           # 主索引文件
├── debugging.md        # 调试笔记
├── patterns.md         # 代码模式
├── commands.md         # 常用命令
└── preferences.md      # 用户偏好
```

### MEMORY.md 结构

```markdown
# 项目记忆

## 构建命令
- `pnpm build` - 构建项目（使用 pnpm，不是 npm）
- `pnpm test` - 运行测试

## 调试笔记
- 数据库连接问题：检查 .env 中的 DATABASE_URL
- 详细笔记见 debugging.md

## 代码模式
- API 错误处理使用 try-catch 包裹
- 详细模式见 patterns.md

## 用户偏好
- 提交前总是运行测试
- 使用 pnpm 而非 npm
```

### 启用/禁用自动记忆

```json
// settings.json
{
  "autoMemoryEnabled": true
}
```

或通过环境变量：

```bash
CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 claude
```

### 自定义存储位置

```json
// settings.json
{
  "autoMemoryDirectory": "~/my-custom-memory"
}
```

### 记忆触发条件

Claude 会在以下情况下保存记忆：

1. **你明确要求**：`"记住这个..."`
2. **反复纠正**：多次告诉 Claude 同样的规则
3. **发现重要模式**：如构建命令、项目特定配置
4. **用户偏好**：如 `"始终使用 pnpm"`

---

## 记忆管理

### 查看记忆

使用 `/memory` 命令：

```bash
claude
> /memory
```

这会显示：
- 所有加载的 CLAUDE.md 文件
- 规则文件列表
- 自动记忆目录链接
- 自动记忆开关

### 编辑记忆

直接编辑记忆文件：

```bash
# 编辑 MEMORY.md
code ~/.claude/projects/<project>/memory/MEMORY.md

# 编辑特定主题
code ~/.claude/projects/<project>/memory/debugging.md
```

### 清除记忆

删除记忆目录：

```bash
rm -rf ~/.claude/projects/<project>/memory/
```

或在会话中请求：

```
你: 清除这个项目的所有自动记忆
```

---

## 最佳实践

### CLAUDE.md 最佳实践

#### ✅ 应该包含

- Claude 无法从代码中推断的信息
- 项目特定的约定和规范
- 构建、测试、部署命令
- 架构决策和原因
- 常见陷阱和注意事项

#### ❌ 不应包含

- 通用的编程知识
- 冗长的 API 文档（链接到文档）
- 频繁变化的信息
- 可以从代码推断的内容

#### 保持简洁

```markdown
# 好的示例
- 使用 pnpm 作为包管理器
- 提交前运行 `pnpm test`
- API 密钥存储在环境变量中

# 不好的示例（太泛泛）
- 写干净的代码
- 遵循最佳实践
- 确保代码质量
```

### 规则文件最佳实践

1. **按主题拆分**：一个文件一个主题
2. **使用路径限制**：只加载需要的规则
3. **保持模块化**：便于维护和更新

### 自动记忆最佳实践

1. **定期审查**：检查 Claude 保存的记忆是否准确
2. **手动编辑**：修正不准确的记忆
3. **删除过时信息**：项目变化时更新记忆

---

## 总结

### 快速参考

| 功能 | 位置 | 用途 |
|------|------|------|
| 项目 CLAUDE.md | `./CLAUDE.md` | 项目特定配置 |
| 用户 CLAUDE.md | `~/.claude/CLAUDE.md` | 个人偏好 |
| 规则文件 | `.claude/rules/*.md` | 模块化规则 |
| 自动记忆 | `~/.claude/projects/<id>/memory/` | Claude 学习 |

### 关键命令

| 命令 | 说明 |
|------|------|
| `/init` | 生成初始 CLAUDE.md |
| `/memory` | 管理记忆文件 |

### 下一步

- [第7章：技能系统](./07-skills.md) - 创建可复用的工作流
- [第8章：钩子系统](./08-hooks.md) - 自动化工作流
