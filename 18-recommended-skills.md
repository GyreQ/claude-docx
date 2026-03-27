# 第18章：实用 Skills 推荐

> 本章推荐实用的 Claude Code 技能，帮助你提升开发效率和代码质量。

## 目录

- [概述](#概述)
- [Superpowers 开发流程框架](#superpowers-开发流程框架)
  - [安装方式](#安装方式)
  - [核心工作流](#核心工作流)
  - [技能一览](#技能一览)
- [官方资源](#官方资源)
- [总结](#总结)

---

## 概述

Skills（技能）是 Claude Code 的扩展机制，可以为 Claude 添加特定领域的知识和工作流程。通过安装优秀的技能，你可以：

- **规范化开发流程** - 遵循最佳实践
- **提升代码质量** - 强制执行质量检查
- **减少重复劳动** - 自动化常见任务

---

## Superpowers 开发流程框架

### 概述

**Superpowers** 是由 obra 开发的完整软件开发工作流框架，基于可组合的"技能"构建，确保你的编码代理能够系统地完成开发任务。

**核心理念：**
- 测试驱动开发 - 永远先写测试
- 系统化优于临时 - 过程优于猜测
- 复杂性降低 - 简洁为首要目标
- 证据优于声明 - 验证后再宣布成功

### 安装方式

#### Claude Code 官方市场（推荐）

```bash
/plugin install superpowers@claude-plugins-official
```

#### Claude Code 插件市场

```bash
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

#### Cursor

```bash
/add-plugin superpowers
```

#### Codex

```bash
# 获取安装说明
# https://raw.githubusercontent.com/obra/superpowers/main/.codex/INSTALL.md
```

#### Gemini CLI

```bash
gemini extensions install https://github.com/obra/superpowers
```

### 核心工作流

Superpowers 定义了一个完整的开发流程：

```
1. brainstorming        → 编码前探索和细化设计
        ↓
2. using-git-worktrees  → 创建隔离的工作空间
        ↓
3. writing-plans        → 将工作分解为小任务
        ↓
4. executing-plans      → 执行计划
        ↓
5. test-driven-development → 测试驱动实现
        ↓
6. requesting-code-review  → 代码审查
        ↓
7. finishing-a-development-branch → 合并/PR/清理
```

### 技能一览

---

#### 入门必读：using-superpowers

**用途**：了解如何使用 Superpowers 技能框架

**触发场景**：每次对话开始时自动激活

**核心内容**：
- 如何发现和使用技能
- 技能的触发时机
- 技能间的协作关系

**官方文档**：[GitHub](https://github.com/obra/superpowers/tree/main/skills/using-superpowers)

---

#### 创意探索：brainstorming

**用途**：在编码前细化设计，通过提问探索需求

**触发场景**：创建功能、构建组件、添加功能之前

**核心原则**：
- 先探索项目上下文（文件、文档、提交记录）
- 逐个提出澄清问题
- 提出 2-3 个方案并给出权衡分析
- 用户批准设计后才能进入实现阶段

**重要约束**：在用户批准设计之前，不要调用任何实现相关的技能。

**官方文档**：[GitHub](https://github.com/obra/superpowers/tree/main/skills/brainstorming)

---

#### 编写计划：writing-plans

**用途**：将设计分解为可执行的小任务

**触发场景**：有规格或需求，在写代码前

**核心原则**：
- 每个任务控制在 2-5 分钟可完成
- 任务必须有明确的验收标准
- 不允许使用占位符
- 计划需要自检和用户审核

**任务结构**：
```
## Task N: 任务标题

### Context
为什么需要这个任务

### Action
具体要做什么

### Verification
如何验证完成

### Acceptance Criteria
明确的完成标准
```

**官方文档**：[GitHub](https://github.com/obra/superpowers/tree/main/skills/writing-plans)

---

#### 执行计划：executing-plans / subagent-driven-development

**用途**：执行已编写的计划

**触发场景**：有书面实施计划需要执行时

**两种模式**：
- `executing-plans` - 在当前会话中顺序执行
- `subagent-driven-development` - 使用子代理并行执行独立任务

**官方文档**：
- [executing-plans](https://github.com/obra/superpowers/tree/main/skills/executing-plans)
- [subagent-driven-development](https://github.com/obra/superpowers/tree/main/skills/subagent-driven-development)

---

#### 测试驱动：test-driven-development

**用途**：强制执行 RED-GREEN-REFACTOR 循环

**触发场景**：实现功能或修复 bug 之前

**铁律**：**NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST**
（没有失败的测试，就不写生产代码）

**RED-GREEN-REFACTOR 循环**：
```
1. RED    → 写一个最小的失败测试
2. 验证 RED → 确认测试因为正确的原因失败
3. GREEN  → 写最简单的代码让测试通过
4. 验证 GREEN → 确认测试通过，所有测试绿色
5. REFACTOR → 在保持绿色的同时清理代码
```

**关键要求**：
- 删除任何在测试之前写的代码
- 测试必须使用真实代码，避免 mock
- 永远不要跳过观察测试失败

**官方文档**：[GitHub](https://github.com/obra/superpowers/tree/main/skills/test-driven-development)

---

#### 系统调试：systematic-debugging

**用途**：系统化地调查和修复问题

**触发场景**：遇到 bug、测试失败、异常行为时

**铁律**：**NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST**
（没有根因调查，就不做修复）

**四个阶段**：
```
1. 根因调查 → 理解问题为什么发生
2. 模式分析 → 是否有类似问题
3. 假设验证 → 验证修复方案
4. 实施修复 → 应用验证过的修复
```

**关键规则**：如果 3 次以上修复失败，停止并质疑架构设计。

**官方文档**：[GitHub](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging)

---

#### 完成验证：verification-before-completion

**用途**：在声称工作完成前进行验证

**触发场景**：声称工作完成、修复完成、测试通过之前

**铁律**：**NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE**
（没有新鲜的验证证据，就不声称完成）

**验证流程**：
```
1. 运行验证命令
2. 捕获实际输出
3. 确认输出符合预期
4. 声明完成并附上证据
```

**常见失败模式**：
| 声称 | 问题 |
|------|------|
| "测试通过了" | 没有实际运行测试 |
| "构建成功" | 使用了过时的构建结果 |
| "已修复" | 没有验证修复有效 |

**官方文档**：[GitHub](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion)

---

#### 代码审查：requesting-code-review / receiving-code-review

**用途**：规范代码审查流程

**触发场景**：
- `requesting-code-review`：完成任务、实现重大功能、合并前
- `receiving-code-review`：收到代码审查反馈后

**审查流程**：
```
1. 发起审查 → 提交代码和上下文
2. 接收反馈 → 理解审查意见
3. 验证建议 → 评估技术可行性
4. 实施修改 → 应用合理的建议
```

**官方文档**：
- [requesting-code-review](https://github.com/obra/superpowers/tree/main/skills/requesting-code-review)
- [receiving-code-review](https://github.com/obra/superpowers/tree/main/skills/receiving-code-review)

---

#### 分支管理：using-git-worktrees / finishing-a-development-branch

**用途**：隔离开发环境和完成分支工作

**触发场景**：
- `using-git-worktrees`：开始需要隔离的功能开发
- `finishing-a-development-branch`：实现完成、测试通过后

**Git Worktrees 优势**：
- 隔离开发环境
- 不污染主工作目录
- 可以并行处理多个功能

**分支完成选项**：
- 合并到主分支
- 创建 Pull Request
- 清理和归档

**官方文档**：
- [using-git-worktrees](https://github.com/obra/superpowers/tree/main/skills/using-git-worktrees)
- [finishing-a-development-branch](https://github.com/obra/superpowers/tree/main/skills/finishing-a-development-branch)

---

#### 并行执行：dispatching-parallel-agents

**用途**：将独立任务分配给多个代理并行执行

**触发场景**：有 2 个以上独立任务，可以并行处理

**核心原则**：
- 任务之间没有共享状态
- 任务之间没有顺序依赖
- 每个任务有明确的边界

**官方文档**：[GitHub](https://github.com/obra/superpowers/tree/main/skills/dispatching-parallel-agents)

---

#### 编写技能：writing-skills

**用途**：创建和编辑技能

**触发场景**：创建新技能、编辑现有技能时

**官方文档**：[GitHub](https://github.com/obra/superpowers/tree/main/skills/writing-skills)

---

## 官方资源

| 资源 | 链接 |
|------|------|
| GitHub 仓库 | https://github.com/obra/superpowers |
| 作者 | obra |
| 许可证 | MIT License |

---

## 总结

### Superpowers 核心价值

1. **规范化流程** - 定义清晰的开发步骤
2. **强制质量** - 通过"铁律"确保关键步骤不被跳过
3. **减少错误** - 验证优先，声明在后
4. **提升效率** - 自动化和并行化

### 快速安装

```bash
/plugin install superpowers@claude-plugins-official
```

### 使用建议

1. **从 using-superpowers 开始** - 了解框架全貌
2. **遵循工作流顺序** - brainstorming → planning → execution → verification
3. **尊重铁律** - 它们是防止常见错误的关键
4. **组合使用** - 多个技能协同工作效果最佳

### 下一步

- [第7章：技能系统](./07-skills.md) - 学习创建自己的技能
- [第10章：子代理](./10-subagents.md) - 了解并行执行
