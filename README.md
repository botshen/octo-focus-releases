# Octo Focus for macOS

[下载最新版本](https://github.com/botshen/octo-focus-releases/releases/latest) · [查看更新记录](https://github.com/botshen/octo-focus-releases/releases)

本仓库提供 macOS 安装包、更新说明和校验信息。安装包适用于 Apple 芯片的 Mac，系统要求 macOS 14 或更高版本。

## 安装与更新

1. 在发布页的 **Assets** 中下载以 `.dmg` 结尾的安装包。GitHub 自动提供的 ZIP 和 TAR.GZ 仅包含这个下载仓库的文件。
2. 对照发布页的 SHA-256 校验安装包，打开磁盘映像，将 **Octo Focus** 拖入「应用程序」。如果已安装旧版，先退出再替换。
3. 推出磁盘映像，从「应用程序」启动。请使用自己的凭据访问工作区。

自 v0.9.0 起，客户端会自动检查正式版。左上角出现「更新至」时，点击即可下载安装。安装完成后应用会重新启动。也可以点击版本号手动检查。

当前安装包使用本机临时签名，尚未通过 Apple 公证。首次打开时，macOS 可能提示无法验证开发者。请先核对下载来源和校验值，参阅 [Apple 关于安全打开 Mac 应用的说明](https://support.apple.com/zh-cn/102445)。
