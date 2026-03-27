# 第16章：Chrome DevTools MCP

> 本章详细介绍 Chrome DevTools MCP 的配置和使用，这是目前功能最强大的 Chrome 浏览器深度调试 MCP 工具。

## 目录

- [概述](#概述)
- [核心特点](#核心特点)
- [安装配置](#安装配置)
- [功能详解](#功能详解)
- [使用示例](#使用示例)
- [保持登录状态](#保持登录状态)
- [故障排除](#故障排除)
- [与其他 MCP 对比](#与其他-mcp-对比)
- [总结](#总结)

---

## 概述

### 什么是 Chrome DevTools MCP？

Chrome DevTools MCP 是基于 **Chrome DevTools Protocol (CDP)** 构建的 MCP 服务器，它让 Claude 能够直接控制和调试 Chrome 浏览器。

```
┌─────────────────────────────────────────────────────────┐
│                    Claude Code                          │
└─────────────────────┬───────────────────────────────────┘
                      │ MCP 协议
                      ▼
┌─────────────────────────────────────────────────────────┐
│               Chrome DevTools MCP                       │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│  │ 浏览器控制   │ │ DOM 操作    │ │ 性能分析    │       │
│  └─────────────┘ └─────────────┘ └─────────────┘       │
└─────────────────────┬───────────────────────────────────┘
                      │ Chrome DevTools Protocol
                      ▼
┌─────────────────────────────────────────────────────────┐
│                  Chrome 浏览器                          │
└─────────────────────────────────────────────────────────┘
```

### 官方资源

| 资源 | 链接 |
|------|------|
| GitHub 仓库 | https://github.com/nicholasoxford/chrome-devtools-mcp |
| NPM 包 | `chrome-devtools-mcp` |

### 适用场景

- **前端开发调试** - 实时查看和修改 DOM
- **性能分析** - 追踪页面加载性能，定位卡顿
- **自动化测试** - 表单填写、点击、截图
- **数据抓取** - 从网页提取结构化数据
- **弱网测试** - 模拟不同网络和 CPU 环境

---

## 核心特点

### 与其他 MCP 的核心差异

| 特性 | Chrome DevTools MCP | 其他 MCP |
|------|---------------------|----------|
| **性能追踪** | ✅ 支持性能分析和定位问题 | ❌ 只能看结果，无法分析 |
| **CPU/网络模拟** | ✅ 模拟弱网、低性能设备 | ❌ 不支持 |
| **配置复杂度** | ✅ 简单，一步到位 | 部分需要扩展配合 |
| **登录状态保持** | ✅ 支持（简单配置） | 各有差异 |

### 独有功能

#### 1. 性能追踪与分析

```
performance_start_trace  → 开始性能追踪
performance_stop_trace   → 停止追踪
performance_analyze_insight → 分析并定位性能问题
```

这是其他浏览器自动化 MCP 都不具备的能力，相当于给 Claude 配备了一个 **AI 性能优化工程师**。

#### 2. CPU/网络环境模拟

```javascript
// 模拟 4 倍 CPU 降速（模拟低端手机）
emulate_cpu(4)

// 模拟弱网环境
emulate_network({
  offline: false,
  latency: 100,      // 延迟 100ms
  downloadThroughput: 500 * 1024,  // 下载速度
  uploadThroughput: 500 * 1024     // 上传速度
})
```

---

## 安装配置

### 前置要求

- **Node.js** >= 18
- **Chrome 浏览器**（或 Chromium 内核浏览器）
- **Claude Code** >= 2.0.73

### 方式一：使用 Claude Code CLI 配置（推荐）

```bash
# 添加 Chrome DevTools MCP
claude mcp add chrome-devtools -- npx chrome-devtools-mcp@latest
```

### 方式二：手动配置 settings.json

根据你的需求，选择以下位置之一编辑配置文件：

| 配置位置 | 路径 | 适用范围 |
|----------|------|----------|
| 用户级 | `~/.claude/settings.json` | 用户所有项目 |
| 项目级 | `.claude/settings.json` | 当前项目 |

#### macOS / Linux 配置

编辑配置文件，添加以下内容：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"],
      "env": {}
    }
  }
}
```

#### Windows 配置

Windows 上 `npx` 是批处理文件，需要特殊处理：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "cmd",
      "args": ["/c", "npx", "chrome-devtools-mcp@latest"],
      "env": {}
    }
  }
}
```

### 方式三：全局安装后配置

```bash
# 全局安装
npm install -g chrome-devtools-mcp
```

然后在 settings.json 中配置：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "chrome-devtools-mcp",
      "env": {}
    }
  }
}
```

### 验证配置

```bash
# 查看 MCP 列表
claude mcp list

# 在会话中查看连接状态
claude
> /mcp
```

成功连接后应该看到：

```
✓ chrome-devtools (connected)
  Tools: 26 tools available
```

---

## 功能详解

### 工具分类总览

Chrome DevTools MCP 提供 **26 个工具**，分为以下几类：

| 分类 | 工具数量 | 主要功能 |
|------|----------|----------|
| 浏览器与页面控制 | 6 | 导航、标签页管理 |
| 交互与 DOM 操作 | 8 | 点击、输入、拖拽、表单 |
| 调试与底层监控 | 5 | JS 执行、控制台、网络 |
| 视觉与环境模拟 | 4 | 截图、窗口调整、环境模拟 |
| 性能分析 | 3 | 性能追踪与分析 |

### 1. 浏览器与页面控制

#### 页面导航

| 工具 | 说明 |
|------|------|
| `navigate_page` | 导航到指定 URL |
| `navigate_page_history` | 前进/后退 |
| `new_page` | 创建新标签页 |
| `list_pages` | 列出所有标签页 |
| `select_page` | 选择/切换标签页 |
| `close_page` | 关闭标签页 |

**使用示例：**

```
你: 打开 https://example.com，然后截图
```

Claude 会调用：
1. `new_page` - 创建新标签页
2. `navigate_page` - 导航到 URL
3. `take_screenshot` - 截图

### 2. 交互与 DOM 操作

| 工具 | 说明 | 参数 |
|------|------|------|
| `click` | 点击元素 | selector, x, y |
| `drag` | 拖拽元素 | from, to |
| `hover` | 悬停在元素上 | selector |
| `fill` | 填充表单 | selector, value |
| `select_option` | 选择下拉选项 | selector, value |
| `upload_file` | 上传文件 | selector, filePath |
| `handle_dialog` | 处理对话框（alert/confirm/prompt） | accept, promptText |
| `wait_for` | 等待条件 | selector, timeout |

**使用示例：**

```
你: 在百度搜索框输入 "Claude Code" 并搜索
```

Claude 会：
1. `navigate_page` 到 baidu.com
2. `fill` 在搜索框输入文字
3. `click` 点击搜索按钮
4. `wait_for` 等待结果加载

### 3. 调试与底层监控

| 工具 | 说明 |
|------|------|
| `evaluate_script` | 执行 JavaScript 代码 |
| `list_console_messages` | 列出控制台消息 |
| `get_console_message` | 获取特定消息详情 |
| `list_network_requests` | 列出网络请求 |
| `get_network_request` | 获取请求详情 |

**使用示例：**

```
你: 检查当前页面的控制台错误
```

Claude 会：
1. `list_console_messages` 获取所有消息
2. 过滤出错误类型消息
3. `get_console_message` 获取详情
4. 分析并报告问题

### 4. 视觉与环境模拟

| 工具 | 说明 |
|------|------|
| `take_screenshot` | 截取页面截图 |
| `take_snapshot` | 获取页面快照（可访问性树） |
| `resize_page` | 调整窗口大小 |
| `emulate_cpu` | 模拟 CPU 性能限制 |
| `emulate_network` | 模拟网络条件 |

**弱网测试示例：**

```
你: 模拟 3G 网络环境，测试页面加载性能
```

Claude 会：
1. `emulate_network` 设置 3G 网络参数
2. `navigate_page` 刷新页面
3. `performance_start_trace` 开始追踪
4. `performance_stop_trace` 停止追踪
5. `performance_analyze_insight` 分析结果

### 5. 性能分析（独有功能）

| 工具 | 说明 |
|------|------|
| `performance_start_trace` | 开始性能追踪 |
| `performance_stop_trace` | 停止追踪并收集数据 |
| `performance_analyze_insight` | 分析性能数据，定位问题 |

**完整性能分析流程：**

```
你: 分析 https://my-app.com 的页面加载性能
```

Claude 执行流程：

```
1. new_page                    → 创建新标签页
2. performance_start_trace     → 开始性能追踪
3. navigate_page               → 导航到目标页面
4. wait_for                    → 等待页面加载完成
5. performance_stop_trace      → 停止追踪
6. performance_analyze_insight → 分析并生成报告
```

**性能报告示例：**

```
性能分析报告：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 总体评分: 72/100

🔴 问题项:
1. 首次内容绘制 (FCP): 2.3s - 需要优化
2. 最大内容绘制 (LCP): 4.1s - 需要优化
3. 累积布局偏移 (CLS): 0.15 - 需要改进

🟡 警告项:
1. 首次输入延迟 (FID): 120ms - 可接受但可优化

📍 问题定位:
- LCP 元素: <img src="hero-banner.jpg">
  位置: src/components/Hero.tsx:23
  建议: 使用 WebP 格式，添加 preload

- 阻塞资源: main.js (1.2MB)
  建议: 代码分割，延迟加载非关键模块
```

---

## 使用示例

### 示例 1：自动化登录测试

```
你: 测试登录功能是否正常工作：
1. 打开 localhost:3000/login
2. 输入用户名 test@example.com
3. 输入密码 password123
4. 点击登录按钮
5. 检查是否成功跳转到仪表盘
```

### 示例 2：表单验证测试

```
你: 测试注册表单的验证：
1. 打开 localhost:3000/register
2. 不填任何信息直接提交
3. 检查是否显示必填字段错误
4. 输入无效邮箱格式
5. 检查邮箱验证错误信息
```

### 示例 3：控制台错误排查

```
你: 打开 localhost:3000/dashboard，检查控制台是否有错误，如果有，分析原因
```

### 示例 4：性能问题排查

```
你: 我的页面加载很慢，帮我分析一下：
1. 打开 localhost:3000
2. 进行性能追踪
3. 找出性能瓶颈
4. 给出优化建议
```

### 示例 5：数据抓取

```
你: 打开 https://news.ycombinator.com，提取首页前 10 条新闻的标题和链接，保存为 JSON 文件
```

### 示例 6：弱网测试

```
你: 模拟 2G 网络环境，测试我们的移动端页面是否正常加载
```

---

## 保持登录状态

### 为什么需要保持登录状态？

当你让 Claude 访问需要登录的网站（如后台管理系统、Google Docs、Gmail 等）时，如果不保持登录状态，每次都会跳转到登录页面。

### 配置方法

Chrome DevTools MCP 支持通过配置用户数据目录来保持登录状态。

#### 方法：配置用户数据目录

在 settings.json 中配置用户数据目录：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"],
      "env": {
        "CHROME_USER_DATA_DIR": "/path/to/chrome-profile"
      }
    }
  }
}
```

**各平台默认 Chrome 用户数据目录：**

| 平台 | 默认路径 |
|------|----------|
| macOS | `~/Library/Application Support/Google/Chrome` |
| Windows | `%LOCALAPPDATA%\Google\Chrome\User Data` |
| Linux | `~/.config/google-chrome` |

> **注意**：使用正在运行的 Chrome 的用户数据目录可能会导致冲突。建议创建一个专门的用户数据目录用于自动化测试。

### 使用独立的用户数据目录

```bash
# macOS/Linux
mkdir -p ~/.chrome-automation-profile

# Windows
mkdir "%USERPROFILE%\.chrome-automation-profile"
```

然后在 settings.json 中添加：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"],
      "env": {
        "CHROME_USER_DATA_DIR": "~/.chrome-automation-profile"
      }
    }
  }
}
```

### 首次登录流程

```
1. Claude 打开登录页面
2. 检测到需要登录
3. 暂停自动化，提示用户手动登录
4. 用户完成登录后，Claude 继续执行
5. 登录状态保存在用户数据目录中
6. 下次访问自动保持登录状态
```

---

## 故障排除

### 问题 1：MCP 连接失败

**症状：**
```
✗ chrome-devtools (disconnected)
```

**解决方案：**

```bash
# 1. 检查 Node.js 版本
node --version  # 需要 >= 18

# 2. 重新安装
npm install -g chrome-devtools-mcp

# 3. 重新连接
claude mcp remove chrome-devtools
claude mcp add chrome-devtools -- npx chrome-devtools-mcp@latest

# 4. 在会话中重连
> /mcp
选择 chrome-devtools → Reconnect
```

### 问题 2：Windows 上 npx 无法执行

**症状：**
```
'npx' is not recognized as an internal or external command
```

**解决方案：**

修改 settings.json，使用 `cmd /c npx` 包装：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "cmd",
      "args": ["/c", "npx", "chrome-devtools-mcp@latest"]
    }
  }
}
```

### 问题 3：Chrome 未启动

**症状：**
```
Error: Could not connect to Chrome
```

**解决方案：**

1. 确保 Chrome 已安装
2. 检查是否有其他实例占用
3. 尝试关闭所有 Chrome 窗口后重试

```bash
# macOS
pkill -f "Google Chrome"

# Windows
taskkill /F /IM chrome.exe

# Linux
pkill chrome
```

### 问题 4：性能追踪无数据

**症状：**
```
No performance data available
```

**解决方案：**

确保调用顺序正确：
1. `performance_start_trace` 先调用
2. 执行页面操作
3. `performance_stop_trace` 后调用
4. 最后调用 `performance_analyze_insight`

### 问题 5：页面加载超时

**症状：**
```
Timeout waiting for page load
```

**解决方案：**

增加等待时间或使用更具体的等待条件：

```
你: 打开 https://slow-site.com，等待 30 秒让页面完全加载
```

---

## 与其他 MCP 对比

### 功能对比表

| 类别 | 功能 | Chrome DevTools MCP | Playwright MCP | Chrome MCP | Browser MCP |
|------|------|:-------------------:|:--------------:|:----------:|:-----------:|
| **定位** | | Chrome 专用深度调试 | 跨浏览器自动化 | Chrome 基础自动化 | Chrome 基础自动化 |
| **配置复杂度** | | ✅ 简单 | ✅ 简单 | ⚠️ 需扩展 | ⚠️ 需扩展 |
| **浏览器支持** | | Chrome only | Chrome/Firefox/Safari/Edge | Chrome only | Chrome only |
| **登录状态保持** | | ✅ 支持（配置） | ⚠️ 需复杂配置 | ✅ 默认支持 | ✅ 默认支持 |
| **工具数量** | | 26 | 22 | 22 | 13 |
| **性能追踪** | | ✅ | ❌ | ❌ | ❌ |
| **CPU/网络模拟** | | ✅ | ❌ | ❌ | ❌ |
| **跨标签页搜索** | | ❌ | ❌ | ✅ | ❌ |
| **书签操作** | | ❌ | ❌ | ✅ | ❌ |

### 选择建议

| 场景 | 推荐 |
|------|------|
| **性能分析和优化** | Chrome DevTools MCP |
| **弱网/低端设备测试** | Chrome DevTools MCP |
| **跨浏览器兼容测试** | Playwright MCP |
| **简单自动化任务** | Chrome MCP |
| **需要默认保持登录** | Chrome MCP |
| **深度调试需求** | Chrome DevTools MCP |

---

## 总结

### Chrome DevTools MCP 核心优势

1. **性能分析能力** - 唯一支持性能追踪和问题定位的 MCP
2. **环境模拟** - 支持弱网和 CPU 限制模拟
3. **配置简单** - 无需浏览器扩展，一步配置到位
4. **深度调试** - 继承 Chrome DevTools 全部能力

### 快速配置

将以下内容添加到 settings.json：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"]
    }
  }
}
```

### 常用命令速查

| 操作 | 提示示例 |
|------|----------|
| 打开页面 | `打开 https://example.com` |
| 截图 | `截取当前页面截图` |
| 点击 | `点击登录按钮` |
| 填写表单 | `在搜索框输入 "关键词"` |
| 检查错误 | `检查控制台错误` |
| 性能分析 | `分析页面加载性能` |
| 弱网测试 | `模拟 3G 网络测试页面` |

### 下一步

- [第17章：Playwright MCP](./17-playwright-mcp.md) - 跨浏览器自动化测试
- [第9章：MCP 集成](./09-mcp.md) - MCP 基础概念
