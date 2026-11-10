# FlClash Android 安装、订阅导入与 VPN 授权

FlClash 是基于 mihomo 内核的多平台客户端，Android 版与桌面版界面相近，README 还列出 Android TV。适合电脑和手机都想用同一款客户端的人，但两端的订阅和设置要分别导入。

<img alt="FlClash" src="https://github.com/user-attachments/assets/483ed947-0f51-41c3-9af9-bfb7bc989d0f" />

## 选 APK

在 [FlClash GitHub Releases](https://github.com/chen08209/FlClash/releases) 中，Android 有 `arm64-v8a`、`armeabi-v7a`、`x86_64` 三个 APK，这个版本没有通用包；README 写明大多数手机选 `arm64-v8a`。README 另提供 F-Droid 仓库渠道。Release 附带 `SHA256SUMS`，列出各文件的 SHA-256 值。

## 导入订阅

README 写明配置可以来自订阅链接或本地文件；也可以打开 `clash://install-config?url=<URL 编码后的订阅地址>` 一键导入，`clashmeta://` 与 `flclash://` 用法相同。官网提到 0.9.0 之后部分配置流程有变化，旧截图里的入口可能对不上。

## 允许 VPN

首次连接前，Android 会显示“连接请求”对话框，请你确认信任该 VPN 应用（[Android 开发者文档：VPN](https://developer.android.com/develop/connectivity/vpn)）。同一用户或工作资料同一时间只有一个 VPN 服务处于活动状态，启动新的会自动停止原来的；为了便于排查，建议先在旧应用里手动断开。

## 按应用代理与快捷开关

README 写明 Android 版支持按应用代理（per-app proxy），以及在系统快捷设置里放置开关磁贴；入口名称以你安装版本的界面为准。

## 从 Clash for Android 换过来

订阅链接到服务商后台重新复制，旧应用里的设置截图保存，在 FlClash 中重新设置；旧应用保留到 FlClash 稳定为止。详细步骤见 [Clash for Android 备份与迁移](Clash-for-Android)。

## 与电脑端配合

电脑上也可以装 FlClash（Windows 10+ / macOS 12+ / Linux）。README 写明可以通过 WebDAV 或本地文件备份与恢复。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![FlClash 界面截图 1](https://github.com/user-attachments/assets/72d79854-34e9-4e8c-b1f5-318003014ca5)

![FlClash 界面截图 2](https://github.com/user-attachments/assets/ba8303a5-3a0a-4ae0-ab82-993af0b7370b)

![FlClash 界面截图 3](https://github.com/user-attachments/assets/cde311a9-ded1-4756-964c-95397858c022)

![FlClash 界面截图 4](https://github.com/user-attachments/assets/e65e9a41-db7a-4fe1-b013-951bca88fabb)

![FlClash 界面截图 5](https://github.com/user-attachments/assets/94d26455-8c8e-403f-b1f5-06cdc2170cd7)

![FlClash 界面截图 6](https://github.com/user-attachments/assets/995b3e9d-fc6a-4e96-8eb6-5bc2f3849fe5)

## 官方来源

- [FlClash GitHub 项目](https://github.com/chen08209/FlClash)
- [FlClash GitHub Releases](https://github.com/chen08209/FlClash/releases)
- [FlClash 项目官网（GitHub Pages）](https://chen08209.github.io/FlClash)
- [FlClash README](https://github.com/chen08209/FlClash#readme)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getflclash.org 的 FlClash 下载页](https://getflclash.org/flclash-download/)：第三方站点，非项目官方。
- [getflclash.org 首页](https://getflclash.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Meta for Android 安装与 VPN 授权](Clash-Meta-For-Android)
- [Bettbox Android 安装](Bettbox)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
