# Moss 内测版下载

[Moss 官网下载](https://mossbotai.com/download)提供 Windows x64、搭载 Apple 芯片的 Mac 和 Android 安装包。各平台的版本可能不同，请在下载页查看对应版本。

Moss 由[提市科技（上海）有限公司](https://tishilabs.com/company)提供。这个仓库用于分发安装包、更新元数据和校验文件。

- [安装说明](https://zluowa.github.io/moss-releases/install/)介绍 Windows 和 macOS 首次安装时可能遇到的系统提示。
- [更新日志](https://mossbotai.com/changelog)按版本列出产品变化。
- [桌面端最新发布](https://github.com/Zluowa/moss-releases/releases/latest)包含安装包和校验文件。[全部发布](https://github.com/Zluowa/moss-releases/releases)也包括 Android 和历史版本。

## 校验桌面安装包

在对应版本的发布页下载校验文件。Windows 使用 `SHA256SUMS`，macOS 使用 `SHA256SUMS-macOS`。把下面的文件名换成实际下载的文件名，在下载目录中执行命令，核对同名文件的 SHA-256 值。若不一致，请停止安装并重新下载。

```powershell
Get-FileHash .\Moss-VERSION-x64.exe -Algorithm SHA256
```

```sh
shasum -a 256 Moss-VERSION-arm64.dmg
```

## Moss downloads

[Download Moss (internal beta)](https://mossbotai.com/en/download) for Windows x64, Mac with Apple silicon or Android. Check the [release notes](https://github.com/Zluowa/moss-releases/releases) for signing information and the matching desktop checksums. Read the [installation guide](https://zluowa.github.io/moss-releases/install/) before opening an unsigned package.
