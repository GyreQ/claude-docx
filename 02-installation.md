# 第2章：安装指南

> 本章详细介绍如何在不同平台上安装、更新和卸载 Claude Code，以及常见安装问题的解决方案。

## 目录

- [系统要求](#系统要求)
- [安装方式对比](#安装方式对比)
- [macOS 安装](#macos-安装)
- [Linux 安装](#linux-安装)
- [Windows 安装](#windows-安装)
- [首次启动](#首次启动)
- [更新 Claude Code](#更新-claude-code)
- [卸载 Claude Code](#卸载-claude-code)
- [安装问题排查](#安装问题排查)
- [总结](#总结)

---

## 系统要求

### 硬件要求

| 要求项 | 最低配置 | 推荐配置 |
|--------|----------|----------|
| CPU | 双核 | 四核及以上 |
| 内存 | 4 GB | 8 GB 及以上 |
| 磁盘空间 | 500 MB | 1 GB |

### 操作系统要求

| 操作系统 | 支持版本 | 说明 |
|----------|----------|------|
| **macOS** | 10.15 (Catalina) 及以上 | 支持 Intel 和 Apple Silicon |
| **Linux** | 主流发行版 | Ubuntu、Debian、Fedora、Arch 等 |
| **Windows** | Windows 10/11 | 需要 WSL 或 Git Bash |

### 依赖项

#### macOS / Linux

- **curl** - 用于下载安装脚本
- **bash** - Shell 环境
- **git** - 版本控制（可选但推荐）

#### Windows

- **Git for Windows** - 必须安装，提供 Git Bash 环境
- **PowerShell** - 用于运行安装脚本

### 账户要求

要使用 Claude Code，你需要以下任一账户：

| 账户类型 | 说明 |
|----------|------|
| **Claude 订阅** | Claude Pro 或 Claude Team 订阅 |
| **Anthropic Console** | API 密钥账户，按使用量付费 |

---

## 安装方式对比

| 方式 | 平台 | 自动更新 | 推荐度 |
|------|------|----------|--------|
| **原生安装** | macOS/Linux/Windows | ✅ 是 | ⭐⭐⭐⭐⭐ 推荐 |
| **Homebrew** | macOS/Linux | ❌ 否 | ⭐⭐⭐⭐ |
| **WinGet** | Windows | ❌ 否 | ⭐⭐⭐⭐ |
| **NPM** | 所有平台 | ❌ 否 | ⭐⭐ 已弃用 |

> **注意**：NPM 安装方式已被官方弃用，不推荐使用。

---

## macOS 安装

### 方式一：原生安装（推荐）

原生安装支持自动更新，是官方推荐的方式。

```bash
# 下载并运行安装脚本
curl -fsSL https://claude.ai/install.sh | bash
```

**安装过程说明：**

```
1. 下载安装脚本
2. 检测系统架构（Intel 或 Apple Silicon）
3. 下载对应的二进制文件
4. 安装到 /usr/local/bin（或 ~/.local/bin）
5. 配置 PATH 环境变量
```

**验证安装：**

```bash
# 检查版本
claude --version

# 检查安装位置
which claude
```

### 方式二：Homebrew 安装

```bash
# 使用 Homebrew Cask 安装
brew install --cask claude-code
```

> **注意**：Homebrew 安装**不会自动更新**，需要手动运行 `brew upgrade claude-code`。

### 方式三：手动安装

如果自动脚本无法工作，可以手动安装：

```bash
# 1. 下载最新版本
# 访问 https://github.com/anthropics/claude-code/releases
# 下载适合 macOS 的版本

# 2. 解压并安装
unzip claude-code-darwin-x64.zip
sudo mv claude /usr/local/bin/
sudo chmod +x /usr/local/bin/claude

# 3. 验证
claude --version
```

---

## Linux 安装

### 方式一：原生安装（推荐）

```bash
# 下载并运行安装脚本
curl -fsSL https://claude.ai/install.sh | bash
```

**安装位置：**

- 系统级安装：`/usr/local/bin/claude`
- 用户级安装：`~/.local/bin/claude`

### 方式二：Homebrew 安装（Linuxbrew）

```bash
# 如果你使用 Linuxbrew
brew install --cask claude-code
```

### 各发行版特定说明

#### Ubuntu / Debian

```bash
# 确保安装了 curl
sudo apt update
sudo apt install curl

# 安装 Claude Code
curl -fsSL https://claude.ai/install.sh | bash
```

#### Fedora / RHEL

```bash
# 确保安装了 curl
sudo dnf install curl

# 安装 Claude Code
curl -fsSL https://claude.ai/install.sh | bash
```

#### Arch Linux

```bash
# Arch 用户可以从 AUR 安装
yay -S claude-code-bin

# 或使用官方脚本
curl -fsSL https://claude.ai/install.sh | bash
```

### WSL（Windows Subsystem for Linux）

在 WSL 中安装与原生 Linux 相同：

```bash
# 在 WSL 终端中运行
curl -fsSL https://claude.ai/install.sh | bash
```

---

## Windows 安装

### 前置要求

**必须安装 Git for Windows：**

```powershell
# 方式一：使用 winget
winget install Git.Git

# 方式二：下载安装程序
# 访问 https://git-scm.com/downloads/win
```

### 方式一：PowerShell 安装（推荐）

以管理员身份打开 PowerShell：

```powershell
# 下载并运行安装脚本
irm https://claude.ai/install.ps1 | iex
```

### 方式二：CMD 安装

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

### 方式三：WinGet 安装

```powershell
winget install Anthropic.ClaudeCode
```

> **注意**：WinGet 安装**不会自动更新**，需要手动运行 `winget upgrade Anthropic.ClaudeCode`。

### 方式四：手动安装

```powershell
# 1. 下载最新版本
# 访问 https://github.com/anthropics/claude-code/releases
# 下载 claude-code-win32-x64.zip

# 2. 解压到目标目录
Expand-Archive claude-code-win32-x64.zip -DestinationPath "C:\Program Files\ClaudeCode"

# 3. 添加到 PATH
$env:Path += ";C:\Program Files\ClaudeCode"

# 4. 永久添加到 PATH
[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\Program Files\ClaudeCode",
    "User"
)

# 5. 验证
claude --version
```

### Windows 防火墙提示

首次运行时，Windows 可能会弹出防火墙提示，选择"允许访问"即可。

---

## 首次启动

### 登录认证

安装完成后，首次运行需要进行身份认证：

```bash
# 启动 Claude Code
claude
```

**认证流程：**

```
1. Claude Code 显示登录选项
2. 选择登录方式：
   - Claude 账户（Claude Pro/Team 订阅）
   - Anthropic Console（API 密钥）
3. 浏览器打开认证页面
4. 完成登录后返回终端
5. 显示认证成功
```

### 命令行登录

也可以使用命令行登录：

```bash
# 使用 Claude 账户登录
claude auth login

# 使用 Console API 密钥登录
claude auth login --console

# 使用 SSO 登录
claude auth login --sso

# 预填充邮箱
claude auth login --email your@email.com
```

### 检查认证状态

```bash
# 以 JSON 格式查看状态
claude auth status

# 以文本格式查看
claude auth status --text
```

### 认证位置

认证信息存储位置：

| 平台 | 位置 |
|------|------|
| macOS | `~/.claude/auth.json` |
| Linux | `~/.claude/auth.json` |
| Windows | `%USERPROFILE%\.claude\auth.json` |

---

## 更新 Claude Code

### 原生安装更新

原生安装支持自动后台更新：

```bash
# 手动触发更新检查
claude update

# 查看当前版本
claude --version
```

### Homebrew 更新

```bash
# 更新 Claude Code
brew upgrade claude-code
```

### WinGet 更新

```powershell
# 更新 Claude Code
winget upgrade Anthropic.ClaudeCode
```

### 查看更新日志

```bash
# 在终端中查看
claude --version

# 在 GitHub 查看
# https://github.com/anthropics/claude-code/releases
```

---

## 卸载 Claude Code

### macOS / Linux 卸载

```bash
# 运行卸载命令
claude uninstall

# 或手动删除
rm ~/.local/bin/claude
# 或
sudo rm /usr/local/bin/claude

# 删除配置和缓存（可选）
rm -rf ~/.claude
```

### Homebrew 卸载

```bash
brew uninstall --cask claude-code
```

### Windows 卸载

```powershell
# 方式一：通过设置卸载
# 设置 → 应用 → 已安装的应用 → Claude Code → 卸载

# 方式二：WinGet 卸载
winget uninstall Anthropic.ClaudeCode

# 方式三：手动删除
Remove-Item "C:\Program Files\ClaudeCode" -Recurse -Force

# 删除配置（可选）
Remove-Item "$env:USERPROFILE\.claude" -Recurse -Force
```

---

## 安装问题排查

### 问题 1：命令未找到

**症状：**
```bash
$ claude
bash: claude: command not found
```

**解决方案：**

```bash
# 检查安装位置
which claude || where claude

# 检查 PATH 是否包含安装目录
echo $PATH

# 如果是用户安装，添加到 PATH
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# 对于 zsh 用户
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### 问题 2：权限被拒绝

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

### 问题 3：证书错误

**症状：**
```bash
curl: (60) SSL certificate problem
```

**解决方案：**

```bash
# macOS - 更新证书
brew install ca-certificates

# Linux - 更新 CA 证书
# Ubuntu/Debian
sudo update-ca-certificates

# 或跳过证书验证（不推荐）
curl -fsSLk https://claude.ai/install.sh | bash
```

### 问题 4：Windows 上 Git 未找到

**症状：**
```
'git' is not recognized as an internal or external command
```

**解决方案：**

```powershell
# 安装 Git for Windows
winget install Git.Git

# 重启终端
```

### 问题 5：认证失败

**症状：**
```
Authentication failed
```

**解决方案：**

```bash
# 重新登录
claude auth logout
claude auth login

# 检查网络连接
ping claude.ai

# 检查代理设置
echo $HTTP_PROXY
echo $HTTPS_PROXY
```

### 问题 6：代理配置

如果在公司网络或使用代理：

```bash
# 设置代理环境变量
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080

# 或在配置文件中设置
# ~/.claude/settings.json
{
  "env": {
    "HTTP_PROXY": "http://proxy.example.com:8080",
    "HTTPS_PROXY": "http://proxy.example.com:8080"
  }
}
```

### 问题 7：版本过旧

**症状：**
```
Some features require a newer version
```

**解决方案：**

```bash
# 检查版本
claude --version

# 更新到最新版本
claude update

# 如果自动更新失败，重新安装
curl -fsSL https://claude.ai/install.sh | bash
```

---

## 总结

### 快速参考

| 操作 | 命令 |
|------|------|
| 安装（macOS/Linux） | `curl -fsSL https://claude.ai/install.sh \| bash` |
| 安装（Windows） | `irm https://claude.ai/install.ps1 \| iex` |
| 检查版本 | `claude --version` |
| 登录 | `claude auth login` |
| 更新 | `claude update` |
| 卸载 | `claude uninstall` |

### 安装检查清单

- [ ] 检查操作系统版本是否支持
- [ ] 确认已安装必要依赖（curl、git）
- [ ] 运行安装脚本
- [ ] 验证 `claude --version` 输出正常
- [ ] 完成 `claude auth login` 认证
- [ ] 运行 `claude` 启动首次会话

### 下一步

安装完成后，继续阅读 [第3章：快速开始](./03-quickstart.md) 学习基本使用方法。
