# usework

usework 桌面应用的安装包与更新说明。本仓库用于公开分发，不包含应用项目源代码。

## 下载

[查看最新版本](https://github.com/yangbo5207/usework-releases/releases/latest)

| 平台 | 版本 | 安装包 |
| --- | --- | --- |
| macOS · Apple Silicon（M 系列） | 0.1.42 | [下载 DMG](https://github.com/yangbo5207/usework-releases/releases/download/v0.1.42/usework-0.1.42-macos-arm64.dmg) |
| macOS · Intel（macOS 13.0 及以上） | 0.1.42 | [下载 DMG](https://github.com/yangbo5207/usework-releases/releases/download/v0.1.42/usework-0.1.42-macos-x64.dmg) |
| Windows 10 / 11 · x64 | 0.1.42 | [下载安装器](https://github.com/yangbo5207/usework-releases/releases/download/v0.1.42/usework-0.1.42-windows-x64-setup.exe) |

[安装包校验值](https://github.com/yangbo5207/usework-releases/releases/latest/download/SHA256SUMS) · [自动更新清单 latest.json](https://github.com/yangbo5207/usework-releases/releases/latest/download/latest.json)。安装包直接从 Releases 下载。

## 自动更新

0.1.21 启用新的应用更新签名密钥。0.1.20 及更早版本需要从本页手动下载安装当前最新版一次，不能通过旧版应用内更新完成此次迁移；请保留应用和用户数据，不要先卸载或清除数据。安装后，后续使用同一新密钥发布的版本可继续在应用内更新。

发现兼容新版后，左侧导航底部显示蓝色更新按钮，点击下载并选择安装重启；也可进入“设置 → 常规 → usework 应用更新”手动检查。

`app.tar.gz`、`.sig` 和 `latest.json` 供应用更新器使用，无需手动解压。更新保留本机聊天、配置与邮箱数据；更新包使用数字签名校验。

## 安装说明

macOS：打开 DMG，将 usework 拖入“应用程序”。请按芯片选择 Apple Silicon 或 Intel 安装包。两版均已使用 Developer ID Application 签名并完成 Apple 公证。屏幕录制、辅助功能等系统隐私权限仍由 macOS 管理；若刚刚授权，请完整退出并重新打开应用。

Windows：运行安装器，安装到当前用户。电脑缺少 WebView2 时，安装器会联网安装所需运行时。当前 Windows 安装包未配置发布者 Authenticode 签名；本次发布按要求未运行测试，尚未在 Windows 实机验证安装、启动及功能。

应用内置 Codex 0.172.0 完整运行时。运行用户项目所需的开发工具仍由用户自行准备；第三方组件许可与说明随应用分发。

## 更新日志

版本说明见 [CHANGELOG](./CHANGELOG.md) 与 [Releases](https://github.com/yangbo5207/usework-releases/releases)。
