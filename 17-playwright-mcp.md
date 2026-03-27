# 第17章：Playwright MCP

> 本章详细介绍 Playwright MCP 的配置和使用，这是目前唯一支持跨浏览器自动化测试的 MCP 工具。

## 目录

- [概述](#概述)
- [核心特点](#核心特点)
- [安装配置](#安装配置)
- [功能详解](#功能详解)
- [使用示例](#使用示例)
- [跨浏览器测试](#跨浏览器测试)
- [保持登录状态](#保持登录状态)
- [故障排除](#故障排除)
- [与 Chrome DevTools MCP 对比](#与-chrome-devtools-mcp-对比)
- [总结](#总结)

---

## 概述

### 什么是 Playwright MCP？

Playwright MCP 是由 **Microsoft 官方** 开发的 MCP 服务器，基于 Playwright 自动化框架构建。它最大的特点是支持**跨浏览器自动化测试**。

```
┌─────────────────────────────────────────────────────────┐
│                    Claude Code                          │
└─────────────────────┬───────────────────────────────────┘
                      │ MCP 协议
                      ▼
┌─────────────────────────────────────────────────────────┐
│                  Playwright MCP                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│  │ 浏览器控制   │ │ 页面交互    │ │ API 测试    │       │
│  └─────────────┘ └─────────────┘ └─────────────┘       │
└─────────────────────┬───────────────────────────────────┘
                      │ Playwright 框架
          ┌───────────┼───────────┬───────────┐
          ▼           ▼           ▼           ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
    │  Chrome  │ │ Firefox  │ │  Safari  │ │   Edge   │
    └──────────┘ └──────────┘ └──────────┘ └──────────┘
```

### 官方资源

| 资源 | 链接 |
|------|------|
| 官方 GitHub | https://github.com/microsoft/playwright-mcp |
| 第三方实现 | https://github.com/executeautomation/mcp-playwright |
| Playwright 官方 | https://playwright.dev |

### 适用场景

- **跨浏览器测试** - 确保网站在所有主流浏览器正常工作
- **端到端测试** - 完整的用户流程测试
- **API 测试** - 支持 RESTful API 调用
- **自动化截图** - 批量生成页面截图
- **表单自动化** - 自动填写和提交表单

---

## 核心特点

### 与其他 MCP 的核心差异

| 特性 | Playwright MCP | Chrome DevTools MCP | 其他 MCP |
|------|----------------|---------------------|----------|
| **跨浏览器支持** | ✅ Chrome/Firefox/Safari/Edge | ❌ 仅 Chrome | ❌ 仅 Chrome |
| **API 测试** | ✅ 支持 RESTful API | ❌ 不支持 | ❌ 不支持 |
| **官方维护** | ✅ Microsoft 官方 | 社区 | 社区 |
| **浏览器安装** | ✅ 自动安装浏览器 | ❌ 需预装 Chrome | 需预装 |

### 独有功能

#### 1. 跨浏览器测试

```javascript
// 在不同浏览器上运行相同测试
browser_navigate({ url: "https://example.com" })  // Chrome
browser_navigate({ url: "https://example.com" })  // Firefox
browser_navigate({ url: "https://example.com" })  // Safari (WebKit)
```

#### 2. 浏览器自动安装

```
browser_install  → 自动下载并安装浏览器
```

不需要预先安装 Chrome，Playwright MCP 会自动处理。

#### 3. API 测试

```javascript
// 支持 RESTful API 调用
browser_request({
  method: "GET",
  url: "https://api.example.com/users"
})

browser_request({
  method: "POST",
  url: "https://api.example.com/users",
  body: { name: "John", email: "john@example.com" }
})
```

---

## 安装配置

### 前置要求

- **Node.js** >= 18
- **Claude Code** >= 2.0.73

### 方式一：使用 Claude Code CLI 配置（推荐）

```bash
# 添加 Playwright MCP
claude mcp add playwright -- npx @playwright/mcp@latest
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
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

#### Windows 配置

Windows 上需要特殊处理：

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "cmd",
      "args": ["/c", "npx", "@playwright/mcp@latest"]
    }
  }
}
```

### 方式三：使用第三方实现

ExecuteAutomation 提供的实现：

```bash
# 安装
npm install -g @executeautomation/playwright-mcp-server
```

然后在 settings.json 中配置：

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["@executeautomation/playwright-mcp-server"]
    }
  }
}
```

### 首次运行：安装浏览器

Playwright MCP 首次运行时会自动安装浏览器，或者你可以手动安装：

```bash
# 手动安装浏览器
npx playwright install

# 只安装特定浏览器
npx playwright install chromium
npx playwright install firefox
npx playwright install webkit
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
✓ playwright (connected)
  Tools: 22 tools available
```

---

## 功能详解

### 工具分类总览

Playwright MCP 提供 **22 个工具**，分为以下几类：

| 分类 | 工具数量 | 主要功能 |
|------|----------|----------|
| 浏览器管理 | 5 | 浏览器安装、标签页管理 |
| 页面导航 | 3 | 导航、前进后退 |
| 交互操作 | 9 | 点击、输入、拖拽、表单 |
| 调试监控 | 3 | 控制台、网络、截图 |
| API 测试 | 1 | RESTful API 调用 |

### 1. 浏览器管理

| 工具 | 说明 |
|------|------|
| `browser_install` | 安装浏览器 |
| `browser_tabs` | 管理标签页（新建、列出、切换） |
| `browser_close` | 关闭浏览器/标签页 |
| `browser_resize` | 调整窗口大小 |
| `browser_snapshot` | 获取页面快照 |

**安装浏览器示例：**

```
你: 安装 Firefox 浏览器用于测试
```

Claude 会调用 `browser_install` 自动下载安装。

### 2. 页面导航

| 工具 | 说明 |
|------|------|
| `browser_navigate` | 导航到 URL |
| `browser_navigate_back` | 后退 |
| `browser_wait_for` | 等待条件满足 |

**导航示例：**

```
你: 打开 https://example.com
```

### 3. 交互操作

| 工具 | 说明 |
|------|------|
| `browser_click` | 点击元素 |
| `browser_type` | 输入文本 |
| `browser_fill_form` | 填充表单 |
| `browser_select_option` | 选择下拉选项 |
| `browser_hover` | 悬停在元素上 |
| `browser_drag` | 拖拽元素 |
| `browser_press_key` | 按键操作 |
| `browser_file_upload` | 上传文件 |
| `browser_handle_dialog` | 处理对话框 |

**交互示例：**

```
你: 在搜索框输入 "Playwright"，然后点击搜索按钮
```

Claude 执行：
1. `browser_type` 输入文字
2. `browser_click` 点击按钮
3. `browser_wait_for` 等待结果

### 4. 调试监控

| 工具 | 说明 |
|------|------|
| `browser_console_messages` | 获取控制台消息 |
| `browser_network_requests` | 获取网络请求 |
| `browser_take_screenshot` | 截图 |
| `browser_evaluate` | 执行 JavaScript |

**调试示例：**

```
你: 检查页面的网络请求，找出加载最慢的资源
```

### 5. API 测试（独有功能）

| 工具 | 说明 |
|------|------|
| `browser_request` | 发送 HTTP 请求 |

**支持的 HTTP 方法：**
- GET
- POST
- PUT
- PATCH
- DELETE

**API 测试示例：**

```
你: 调用 GET https://api.example.com/users 获取用户列表
```

```
你: 发送 POST 请求到 https://api.example.com/users，
body 是 { "name": "张三", "email": "zhangsan@example.com" }
```

---

## 使用示例

### 示例 1：跨浏览器兼容性测试

```
你: 测试我们的登录页面在 Chrome、Firefox 和 Safari 上是否都能正常工作：
1. 打开 localhost:3000/login
2. 输入测试账号登录
3. 检查是否成功跳转
4. 分别在三个浏览器上测试
```

### 示例 2：API 接口测试

```
你: 测试用户 API：
1. GET /api/users 获取用户列表
2. POST /api/users 创建新用户
3. PUT /api/users/1 更新用户信息
4. DELETE /api/users/1 删除用户
检查每个接口返回状态码是否正确
```

### 示例 3：表单自动化

```
你: 批量填写注册表单，使用 contacts.csv 中的数据
```

### 示例 4：页面截图对比

```
你: 分别在 Chrome 和 Firefox 上打开首页并截图，对比两个截图是否有差异
```

### 示例 5：性能测试

```
你: 测试页面加载时间：
1. 打开 https://my-app.com
2. 等待页面完全加载
3. 检查网络请求，找出最大的资源
4. 报告总加载时间
```

### 示例 6：自动化回归测试

```
你: 执行以下回归测试流程：
1. 打开首页，验证标题正确
2. 点击产品页，验证列表显示
3. 点击详情页，验证内容完整
4. 添加到购物车，验证数量正确
5. 检查每一步是否有控制台错误
```

---

## 跨浏览器测试

### 支持的浏览器

| 浏览器 | 支持状态 | 说明 |
|--------|:--------:|------|
| Chromium | ✅ | 默认支持，包含 Chrome、Edge |
| Firefox | ✅ | 完整支持 |
| WebKit | ✅ | Safari 内核，用于测试 Safari |
| Chrome | ✅ | 通过 Chromium |
| Edge | ✅ | 通过 Chromium |
| Safari | ✅ | 通过 WebKit |

### 指定浏览器测试

默认使用 Chromium，可以在 settings.json 中配置指定其他浏览器：

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--browser=firefox"]
    }
  }
}
```

### 多浏览器测试策略

```
┌─────────────────────────────────────────────────────────┐
│                    测试流程                              │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Step 1: Chromium 测试                                  │
│  ├── 打开页面                                           │
│  ├── 执行测试                                           │
│  └── 记录结果                                           │
│                                                         │
│  Step 2: Firefox 测试                                   │
│  ├── 切换浏览器                                         │
│  ├── 执行相同测试                                       │
│  └── 对比结果                                           │
│                                                         │
│  Step 3: WebKit 测试                                    │
│  ├── 切换浏览器                                         │
│  ├── 执行相同测试                                       │
│  └── 对比结果                                           │
│                                                         │
│  Step 4: 生成兼容性报告                                  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 常见兼容性问题

| 问题类型 | Chrome 表现 | Firefox 表现 | Safari 表现 |
|----------|-------------|--------------|-------------|
| CSS Grid | ✅ 完整支持 | ✅ 完整支持 | ⚠️ 部分差异 |
| Flexbox | ✅ 完整支持 | ✅ 完整支持 | ✅ 完整支持 |
| 日期选择器 | ✅ 原生支持 | ✅ 原生支持 | ⚠️ 样式差异 |
| 滚动条样式 | ✅ 自定义 | ❌ 不支持 | ❌ 不支持 |

---

## 保持登录状态

### 默认行为

Playwright MCP 默认**不保持登录状态**，每次启动都是全新的浏览器实例，没有 cookies 或登录信息。

### 配置方法

#### 方法 1：使用持久化上下文

在 settings.json 中配置持久化的用户数据目录：

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "@playwright/mcp@latest",
        "--user-data-dir=~/.playwright-profile"
      ]
    }
  }
}
```

#### 方法 2：保存和恢复 Cookies

```
你:
1. 登录到 example.com
2. 保存当前的 cookies 到文件
3. 下次访问时恢复这些 cookies
```

Claude 可以通过 JavaScript 执行来保存和恢复 cookies：

```javascript
// 保存 cookies
const cookies = await context.cookies();
fs.writeFileSync('cookies.json', JSON.stringify(cookies));

// 恢复 cookies
const cookies = JSON.parse(fs.readFileSync('cookies.json'));
await context.addCookies(cookies);
```

#### 方法 3：使用扩展

安装 Playwright 扩展来支持登录状态保持：

```bash
npx playwright install-deps
```

### 登录状态管理最佳实践

```
┌─────────────────────────────────────────────────────────┐
│                    推荐流程                              │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  首次使用：                                              │
│  1. Claude 打开登录页面                                  │
│  2. 检测需要登录，暂停并提示用户                          │
│  3. 用户手动完成登录                                     │
│  4. Claude 保存 cookies/localStorage                    │
│  5. 继续执行任务                                         │
│                                                         │
│  后续使用：                                              │
│  1. Claude 自动恢复 cookies                             │
│  2. 直接访问需要登录的页面                                │
│  3. 如登录过期，重复首次流程                              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 故障排除

### 问题 1：浏览器安装失败

**症状：**
```
Failed to install browser
```

**解决方案：**

```bash
# 手动安装浏览器
npx playwright install

# 安装系统依赖
npx playwright install-deps

# 只安装特定浏览器
npx playwright install chromium
```

### 问题 2：Windows 上 npx 执行失败

**症状：**
```
'npx' is not recognized
```

**解决方案：**

修改 settings.json，使用 `cmd /c` 包装：

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "cmd",
      "args": ["/c", "npx", "@playwright/mcp@latest"]
    }
  }
}
```

### 问题 3：连接超时

**症状：**
```
Timeout connecting to browser
```

**解决方案：**

1. 检查防火墙设置
2. 确保有足够内存
3. 重启 Claude Code

```bash
# 清理并重试
claude mcp remove playwright
claude mcp add playwright -- npx @playwright/mcp@latest
```

### 问题 4：WebKit/Safari 测试失败

**症状：**
```
WebKit browser not available
```

**解决方案：**

```bash
# 安装 WebKit
npx playwright install webkit

# 安装系统依赖
npx playwright install-deps webkit
```

### 问题 5：截图黑屏

**症状：**
截图显示黑色或空白

**解决方案：**

1. 确保页面已完全加载
2. 等待动画完成
3. 增加等待时间

```
你: 等待页面完全加载后再截图
```

### 问题 6：SSL 证书错误

**症状：**
```
net::ERR_CERT_AUTHORITY_INVALID
```

**解决方案：**

在测试环境忽略 SSL 错误：

```
你: 忽略 SSL 证书错误，访问 https://localhost:3000
```

---

## 与 Chrome DevTools MCP 对比

### 功能对比详表

| 类别 | 功能 | Playwright MCP | Chrome DevTools MCP |
|------|------|:--------------:|:-------------------:|
| **浏览器支持** | | Chrome/Firefox/Safari/Edge | Chrome only |
| **配置复杂度** | | ✅ 简单 | ✅ 简单 |
| **工具数量** | | 22 | 26 |
| **性能追踪** | | ❌ | ✅ |
| **CPU/网络模拟** | | ❌ | ✅ |
| **API 测试** | | ✅ | ❌ |
| **浏览器自动安装** | | ✅ | ❌ |
| **登录状态保持** | | ⚠️ 需配置 | ⚠️ 需配置 |
| **页面导航** | | `browser_navigate` | `navigate_page` |
| **点击** | | `browser_click` | `click` |
| **输入** | | `browser_type` | `fill` |
| **截图** | | `browser_take_screenshot` | `take_screenshot` |
| **控制台** | | `browser_console_messages` | `list_console_messages` |
| **网络请求** | | `browser_network_requests` | `list_network_requests` |
| **JS 执行** | | `browser_evaluate` | `evaluate_script` |

### 选择决策树

```
你的需求是什么？
│
├─ 需要跨浏览器测试？
│  └─ 是 → Playwright MCP ✅
│
├─ 需要性能分析？
│  └─ 是 → Chrome DevTools MCP ✅
│
├─ 需要弱网/环境模拟？
│  └─ 是 → Chrome DevTools MCP ✅
│
├─ 需要 API 测试？
│  └─ 是 → Playwright MCP ✅
│
├─ 需要深度调试？
│  └─ 是 → Chrome DevTools MCP ✅
│
└─ 通用自动化任务
   └─ 两者皆可，按偏好选择
```

### 配置对比

以下是两个 MCP 在 settings.json 中的配置对比：

**Playwright MCP：**
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

**Chrome DevTools MCP：**
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"]
    }
  }
}
```

### 同时使用两者

你可以在 settings.json 中同时配置两个 MCP，根据任务选择使用：

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"]
    }
  }
}
```

使用时指定：

```
你: 使用 playwright 在 Firefox 上测试登录功能
你: 使用 chrome-devtools 分析首页性能
```

---

## 总结

### Playwright MCP 核心优势

1. **跨浏览器支持** - 唯一支持 Chrome/Firefox/Safari/Edge 的 MCP
2. **官方维护** - Microsoft 官方开发，质量有保障
3. **自动安装浏览器** - 无需预装，自动处理
4. **API 测试** - 支持 RESTful API 调用
5. **配置简单** - 一行命令即可完成

### 快速配置

将以下内容添加到 settings.json：

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

### 常用命令速查

| 操作 | 提示示例 |
|------|----------|
| 打开页面 | `打开 https://example.com` |
| 跨浏览器测试 | `在 Firefox 上测试登录` |
| API 测试 | `GET https://api.example.com/users` |
| 截图 | `截取当前页面` |
| 表单填写 | `填写登录表单` |
| 检查网络 | `检查页面网络请求` |

### 适用场景速查

| 场景 | 推荐 |
|------|------|
| 跨浏览器兼容测试 | Playwright MCP ✅ |
| API 接口测试 | Playwright MCP ✅ |
| 性能分析 | Chrome DevTools MCP ✅ |
| 弱网测试 | Chrome DevTools MCP ✅ |
| 深度调试 | Chrome DevTools MCP ✅ |
| 通用自动化 | 两者皆可 |

### 相关资源

- [第16章：Chrome DevTools MCP](./16-chrome-devtools-mcp.md) - 深度调试和性能分析
- [第9章：MCP 集成](./09-mcp.md) - MCP 基础概念
- [Playwright 官方文档](https://playwright.dev)
