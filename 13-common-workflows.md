# 第13章：常见工作流

> 本章介绍 Claude Code 的常见使用场景和工作流程。

## 目录

- [代码探索](#代码探索)
- [代码审查](#代码审查)
- [调试问题](#调试问题)
- [重构代码](#重构代码)
- [Git 操作](#git-操作)
- [CI/CD 集成](#cicd-集成)
- [总结](#总结)

---

## 代码探索

### 理解新代码库

```
你: 这个项目的架构是什么？
```

Claude 会：
1. 分析项目结构
2. 识别主要模块
3. 理解数据流
4. 生成架构概述

### 使用 Plan Mode 深入探索

```bash
# 启动 Plan Mode
claude --permission-mode plan
```

```
你: 阅读 src/ 目录，理解：
1. 认证流程
2. 数据库模型
3. API 端点组织
4. 前端组件结构
```

### 使用子代理探索

```
你: 使用 Explore 子代理调查支付模块的实现，包括：
- 支付网关集成
- 订单状态管理
- 错误处理机制
```

### 生成文档

```
你: 为 src/api/ 目录生成 API 文档，包括每个端点的：
- 路径和方法
- 请求参数
- 响应格式
- 认证要求
```

---

## 代码审查

### 审查 Pull Request

```bash
# 使用 GitHub CLI 获取 PR 信息
gh pr view 123 | claude -p "审查这个 PR 的代码质量和潜在问题"
```

### 审查本地更改

```
你: 审查当前未提交的更改，检查：
1. 代码质量
2. 安全问题
3. 性能影响
4. 测试覆盖
```

### 使用子代理进行独立审查

```
你: 使用子代理独立审查 src/auth/ 的代码，关注安全漏洞
```

### 审查特定文件

```
你: 审查 @src/api/users.ts 的代码：
- RESTful 设计是否正确
- 错误处理是否完善
- 是否有安全风险
```

---

## 调试问题

### 分析错误日志

```bash
# 管道输入错误日志
cat error.log | claude -p "分析这些错误日志，找出根本原因并建议修复方案"
```

### 调试测试失败

```bash
# 运行测试并分析失败
npm test 2>&1 | claude -p "修复失败的测试"
```

### 端到端调试流程

```
你: 用户报告登录时报 "Invalid token" 错误。

1. 调查 src/auth/ 的认证流程
2. 检查 token 生成和验证逻辑
3. 编写复现问题的测试
4. 修复问题
5. 验证测试通过
```

### 使用 /debug 技能

```bash
/debug 当前会话出现异常行为
```

---

## 重构代码

### 安全重构流程

```
你: 重构 src/utils/formatDate.ts：

1. 先阅读并理解当前实现
2. 编写测试覆盖现有行为
3. 重构代码
4. 确保测试仍然通过
5. 添加新测试覆盖边界情况
```

### 大规模迁移

使用 `/batch` 技能：

```
你: /batch 将 src/components/ 下的所有组件从 Class 组件迁移到函数组件
```

### 提取公共代码

```
你: 分析 src/api/ 目录，找出重复的代码模式，提取为公共函数
```

---

## Git 操作

### 创建提交

```
你: 提交当前的更改
```

Claude 会：
1. 运行 `git status` 查看更改
2. 运行 `git diff` 查看详情
3. 生成描述性提交信息
4. 执行 `git add` 和 `git commit`

### 创建 Pull Request

```
你: 为这些更改创建 PR
```

Claude 会：
1. 创建功能分支（如需要）
2. 提交更改
3. 推送到远程
4. 使用 `gh pr create` 创建 PR

### 审查提交历史

```bash
git log --oneline -20 | claude -p "总结最近的提交，识别主要变更主题"
```

### 解决合并冲突

```
你: 解决当前的合并冲突
```

Claude 会：
1. 识别冲突文件
2. 分析冲突内容
3. 合并代码保留正确逻辑
4. 验证合并结果

---

## CI/CD 集成

### GitHub Actions 集成

```yaml
# .github/workflows/code-review.yml
name: AI Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Setup Claude Code
        run: |
          curl -fsSL https://claude.ai/install.sh | bash

      - name: Run Code Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p "审查这个 PR 的代码更改，检查：
          1. 代码质量
          2. 安全问题
          3. 性能影响
          4. 测试覆盖

          输出格式使用 JSON，包含：
          - score: 0-100
          - issues: 问题列表
          - suggestions: 改进建议" \
            --allowedTools "Read,Grep,Glob,Bash(git *)" \
            --output-format json > review-result.json

      - name: Post Review Comment
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          # 解析 review-result.json 并发布评论
          cat review-result.json | jq .
```

### 自动化测试修复

```yaml
# .github/workflows/fix-tests.yml
name: Auto Fix Tests

on:
  workflow_run:
    workflows: ["Tests"]
    types: [completed]
    conclusion: failure

jobs:
  fix:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Claude Code
        run: curl -fsSL https://claude.ai/install.sh | bash

      - name: Analyze and Fix
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          # 获取失败的测试日志
          gh run view ${{ github.event.workflow_run.id }} --log > test-log.txt

          # 分析并修复
          claude -p "分析测试失败日志并修复问题。日志：
          $(cat test-log.txt)" \
            --allowedTools "Read,Edit,Write,Bash(npm test)"
```

### 定时任务

```yaml
# .github/workflows/dependency-check.yml
name: Dependency Check

on:
  schedule:
    - cron: '0 9 * * 1'  # 每周一早上 9 点

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Claude Code
        run: curl -fsSL https://claude.ai/install.sh | bash

      - name: Check Dependencies
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p "检查 package.json 中的依赖：
          1. 是否有安全漏洞
          2. 是否有过时的版本
          3. 是否有不必要的依赖

          如果发现问题，创建 Issue 报告" \
            --allowedTools "Read,Bash(npm audit),Bash(npm outdated),Bash(gh issue create)"
```

---

## 更多工作流示例

### 编写测试

```
你: 为 src/utils/validator.ts 编写完整的单元测试：
1. 测试所有公开函数
2. 覆盖正常情况和边界情况
3. 测试错误处理
4. 使用现有的测试框架（Jest）
```

### 生成类型定义

```
你: 为 src/api/ 的响应生成 TypeScript 类型定义
```

### 代码迁移

```
你: 将 src/legacy/ 目录下的代码从 JavaScript 迁移到 TypeScript：
1. 添加类型注解
2. 修复类型错误
3. 确保测试通过
```

### 文档更新

```
你: 更新 README.md 以反映最新的项目结构和 API 更改
```

---

## 总结

### 工作流速查

| 场景 | 推荐方法 |
|------|----------|
| 理解代码库 | Plan Mode + 子代理 |
| 代码审查 | 独立子代理审查 |
| 调试问题 | 管道输入错误日志 |
| 重构代码 | 先写测试，后重构 |
| Git 操作 | 直接对话指令 |
| CI/CD | GitHub Actions 集成 |

### 常用命令

```bash
# 代码探索
claude --permission-mode plan

# 调试
cat error.log | claude -p "分析错误"

# 大规模变更
/batch <instruction>

# CI/CD
claude -p "任务" --output-format json
```

### 下一步

- [第14章：IDE 集成](./14-ides-integration.md) - 在 IDE 中使用
- [第15章：故障排除](./15-troubleshooting.md) - 解决问题
