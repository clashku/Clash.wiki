# Surfboard Android 安装：Surge 格式订阅与更新地址

Surfboard 是 Android 网络流量处理工具，使用 Surge 配置格式，而不是 Clash YAML。从 Clash for Android 换过来时，需要向服务商索取 Surge / Surfboard 格式的订阅。

<img alt="Surfboard" src="https://github.com/user-attachments/assets/468d85b5-f6b8-4016-bd0c-667f599bb019" />

## 获取

官方手册是 getsurfboard.com，安装页列出 GitHub Release、Telegram 频道和 APKPure，并说明 APKPure 与 Telegram 分发的应用通常相同：APKPure 更稳定但更新较慢，Telegram 更新更快但可能有问题。[Surfboard GitHub Releases](https://github.com/getsurfboard/surfboard/releases) 提供 `arm64-v8a`、`armeabi-v7a`、`x86`、`x86_64` 和 `universal` APK。最低 Android 版本本次没有核实。

## 订阅格式

- 需要 Surge 格式订阅；Clash 订阅不保证能识别。
- 只有 Clash 订阅时，改用 [Clash Meta for Android](Clash-Meta-For-Android)。

## 更新失败

官方格式文档说明，配置通过 `#!MANAGED-CONFIG` 声明更新地址。如果配置是由转换工具生成的，这个地址可能是本地地址，导致手机上无法更新。

## 授权与流量统计

首次连接前，Android 会显示“连接请求”对话框，请你确认信任该 VPN 应用（[Android 开发者文档：VPN](https://developer.android.com/develop/connectivity/vpn)）。同一用户或工作资料同一时间只有一个 VPN 服务处于活动状态，启动新的会自动停止原来的；为了便于排查，建议先在旧应用里手动断开。

官方 FAQ 说明，系统显示的 Surfboard 流量包括直连和代理流量，流量偏高不代表代理流量多。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Surfboard 界面截图 1](https://github.com/user-attachments/assets/7ad9e964-6396-459b-a23a-fb29b387a92e)

![Surfboard 界面截图 2](https://github.com/user-attachments/assets/09482b37-faae-4011-b148-0c30bdf0b804)

![Surfboard 界面截图 3](https://github.com/user-attachments/assets/d863ccc8-81ec-4ddd-aba5-f60250d0885f)

![Surfboard 界面截图 4](https://github.com/user-attachments/assets/62285132-a039-434e-a208-d9bbbb33bdfa)

![Surfboard 界面截图 5](https://github.com/user-attachments/assets/c9cf92fa-050e-4490-b5ec-2d63bfc75211)

![Surfboard 界面截图 6](https://github.com/user-attachments/assets/934945e5-19ae-4688-9cee-4438939daef9)

## 官方来源

- [Surfboard GitHub 项目](https://github.com/getsurfboard/surfboard)
- [Surfboard GitHub Releases](https://github.com/getsurfboard/surfboard/releases)
- [Surfboard 官方手册](https://getsurfboard.com/)
- [Surfboard 官方安装说明](https://getsurfboard.com/docs/installation)
- [Surfboard 官方配置格式说明](https://getsurfboard.com/docs/profile-format/overview/)
- [Surfboard 官方 FAQ](https://getsurfboard.com/docs/faq)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getsurfboard.org 的 Surfboard 下载页](https://getsurfboard.org/surfboard-download/)：第三方站点，非项目官方。
- [getsurfboard.org 首页](https://getsurfboard.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Meta for Android 安装与 VPN 授权](Clash-Meta-For-Android)
- [v2rayNG Android 安装](v2rayNG)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
