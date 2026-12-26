# Octo Focus for macOS

[下载最新版本](https://github.com/botshen/octo-focus-releases/releases/latest) · [查看更新记录](https://github.com/botshen/octo-focus-releases/releases)

本仓库提供 macOS 安装包、更新说明和校验信息。安装包适用于 Apple 芯片的 Mac，系统要求 macOS 14 或更高版本。

## 安装与更新

1. 在发布页的 **Assets** 中下载以 `.dmg` 结尾的安装包。GitHub 自动提供的 ZIP 和 TAR.GZ 仅包含这个下载仓库的文件。
2. 对照发布页的 SHA-256 校验安装包，打开磁盘映像，将 **Octo Focus** 拖入「应用程序」。如果已安装旧版，先退出再替换。
3. 推出磁盘映像，从「应用程序」启动。点「统一登录」进入主界面，无需先选工作空间，也无需安装其他客户端。

本版启用独立的 Web 登录会话，升级后请重新登录一次。需要查看任务时，点左下角切换工作空间。切回个人空间后仍能使用所在组织的消息和通讯录。

在 0.21.1 中，点左下角头像，进入「设置 → 外观与启动 → 检查更新」手动检查。发现新版后，点「更新至」下载安装。更新完成后应用会重新启动。

当前安装包使用本机临时签名，尚未通过 Apple 公证。首次打开时，macOS 可能提示无法验证开发者。请先核对下载来源和校验值，参阅 [Apple 关于安全打开 Mac 应用的说明](https://support.apple.com/zh-cn/102445)。

若更新后应用退出时 Dock 仍显示旧图标，可只移除 Dock 中的 Octo Focus 固定项，再从「应用程序」将它拖回原位。移除固定项不会卸载应用。
