# StarCloud 星云

[下载最新版本 · GitHub Releases](https://github.com/CeThum/StarCloud-Releases/releases/latest)　·　[StarCloud 官网](https://starcloud.ondeep.net/)　·　[白皮书](https://starcloud.ondeep.net/white-paper/)

StarCloud 使用 ONDEEP NETWORK 在附近设备之间交换消息。请在发布页的 **Assets** 中选择与你的设备相符的文件。

| 平台 | 文件 | 安装方式 |
| --- | --- | --- |
| Android 8.0 及以上 | `.apk` | 下载已签名的安装包，核对后安装。 |
| iPhone · iOS 17 及以上 | `.ipa` | 真机版，需用自己的 Apple 签名身份及匹配的描述文件重新签名后安装。 |
| OpenWrt | `ondeep-openwrt-sdk-*.tar.gz` | 路由器源码 SDK。解压后按 `ondeep/README.md` 为目标固件编译。 |

Android 应用 ID 和 iPhone 包内的 Bundle ID 均为 `com.ondeep.starcloud`。如果 Apple 签名团队无法使用这个标识，可在重签工具中选择该团队可用的唯一标识。更新时要保持相同的签名团队和标识。

旧版应用的标识或签名可能不同。请先核对账户和离线备份，保留原应用，确认新应用能恢复账户后再处理旧版。不要向下载站、签名工具或客服提交钱包助记词和私钥。

## 文件校验

从对应版本下载 `SHA256SUMS.txt`，将你下载的文件与其中同名文件的 SHA-256 值逐一比对。IPA 应在重新签名前核对。GitHub 自动提供的 “Source code” 归档只包含此发布仓库的说明。路由器请选文件名含 `openwrt-sdk` 的压缩包。
