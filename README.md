# Codex User Manager

一个本地优先的多 ChatGPT 账号会话与 Codex 用量管理工具。当前发布版本为 **v0.1.0**，提供 **Apple Silicon（arm64）** 和 **Windows x64** 安装包。

- macOS：要求 macOS 12 或更高版本，仅支持 Apple Silicon。
- Windows：64 位 Windows，需要本机已安装 Google Chrome。

> 当前版本是安全 PoC。ChatGPT 会话与用量页都不是面向第三方自动化的公开稳定 API，结构可能随时改变；解析不确定时，应用会停止自动退出。请先用测试账号验证。

## 下载与安装

### macOS（Apple Silicon）

**[下载 macOS arm64 版](https://github.com/xiaobing1103/Codex-User-Manager/releases/download/v0.1.0/Codex-User-Manager-0.1.0-mac-arm64.zip)**

1. 下载并解压 `Codex-User-Manager-0.1.0-mac-arm64.zip`。
2. 将 `Codex User Manager.app` 拖入“应用程序”文件夹。
3. 首次打开时，在 Finder 中右键点击应用并选择“打开”，然后按提示确认。
4. 如果系统只显示“打开方式”拦截提示：前往 **系统设置 → 隐私与安全性**，在安全区域点击“仍要打开”，再确认打开。

应用使用 ad-hoc 签名，**没有经过 Apple 公证**，首次启动出现 Gatekeeper 提示是预期行为。请只从本仓库的 Releases 页面下载。

### Windows（x64）

**[下载 Windows x64 版](https://github.com/xiaobing1103/Codex-User-Manager/releases/download/v0.1.0/Codex-User-Manager-0.1.0-win-x64.zip)**

1. 下载并解压 `Codex-User-Manager-0.1.0-win-x64.zip`。
2. 双击 `Codex User Manager.exe` 运行，无需安装。
3. 确保本机已经安装 Google Chrome；应用会使用它打开账号登录窗口和后台用量检测。

Windows 版是由同一份 v0.1.0 应用代码和官方 Electron 运行时重新打包的 x64 便携版，未进行代码签名，SmartScreen 可能提示“Windows 已保护你的电脑”。请先核对下方 SHA-256，确认一致后再选择“更多信息 → 仍要运行”。该版本尚未在 Windows 实机上进行完整回归。

## 基本使用

1. 点击“添加账号”。
2. 点击“打开登录窗口”，在专属 Chrome 中手动登录。
3. 登录完成后回到管理器，点击“立即刷新”。
4. 先核对客户端分类与“当前会话”标记。
5. 对需要保留的终端点击“设为固定”，填写易识别的名称。
6. 建议先保持自动退出关闭并观察几轮；需要启用时，先固定所有不能退出的设备，再阅读风险确认。

## 当前能力

- 添加多个隔离账号，并为每个账号打开独立 Chrome 登录窗口
- 错峰轮询、登录失效检测与 `401` / `403` / `429` 状态分类
- 读取并脱敏展示活跃会话
- 当前会话保护、本地保护名单与固定设备保护
- 读取各账号 Codex 用量，展示剩余百分比与保护状态
- 额度低、耗尽或无法可靠读取时进入保护模式
- 可选实验性自动退出，默认只处理 Codex，纯 ChatGPT 网页会话需单独开启
- 二次确认后撤销单个非当前会话
- 新会话系统通知与脱敏审计

## 安全设计

- Chrome 登录数据存放在 Electron `userData/Profiles/<account-id>`。
- 应用不保存密码、Cookie、Bearer Token、Refresh Token、原始设备标识或完整会话 ID。
- 原始会话 ID 只存在于主进程内存中；磁盘和界面使用 SHA-256 哈希。
- Renderer 启用隔离上下文、沙箱和 CSP，不能直接访问 Node.js。
- 每次撤销前会重新获取会话，并再次拒绝当前或受保护的会话。
- 自动退出默认关闭；每次执行前都会重新读取 Codex 用量。
- 当前会话、无法确认当前状态、固定、本地保护、混合客户端、缺少稳定设备标识、ChatGPT 桌面端、移动端和未知客户端不会被自动退出。
- 不自动填写密码、MFA、设备码或验证码。

## 数据位置

应用数据默认位于 Electron 的 `userData` 目录：

```text
Codex User Manager/
├── manager-state.json       # 脱敏账号、摘要和审计
├── Profiles/<account-id>/   # 可见登录窗口的 Chrome 数据
└── BackgroundProfiles/<account-id>/ # 无窗口检测用的加密 Cookie 副本
```

删除账号管理记录后，Profile 默认保留，避免误删登录凭据。

## 文件校验

校验文件见 [SHA256SUMS.txt](https://github.com/xiaobing1103/Codex-User-Manager/blob/main/SHA256SUMS.txt)。macOS 下载后可在终端进入下载目录并执行：

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Windows 可在 PowerShell 或命令提示符中执行 `certutil -hashfile Codex-User-Manager-0.1.0-win-x64.zip SHA256`，并与校验文件中的值比较。

## 已知限制

- `/backend-api/accounts/sessions` 和撤销接口不是官方公开 API；Codex 用量来自用量页面的可见文本，页面无法可靠解析时会失败关闭。
- Cloudflare 可能要求打开账号窗口完成验证。
- 少数 Chrome 版本不接受隐藏 Target，应用会回退到普通后台 Target，可能短暂出现最小化的 Chrome 窗口。
- 当前只对已确认结构的活跃会话操作；部分账号的会话接口可能不返回带稳定设备标识的 Codex 记录。
- 设备接口可能把 Web、iOS 或桌面端聚合在同一记录中；混合记录不会自动退出。
- 退出终端不会恢复 Codex 额度；额度只作为自动退出的安全闸门。

## 说明

本仓库用于发布安装包与使用说明，当前不包含应用源码。

参考：[Codex Authentication](https://learn.chatgpt.com/codex/auth) · [Codex Pricing](https://learn.chatgpt.com/docs/pricing)
