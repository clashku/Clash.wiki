# Clash Mi Android 安装：只支持 Clash 订阅的导入方式

Clash Mi 是 KaringX 团队的 Mihomo 内核客户端，README 写明 Android 8 及以上，官网下载页另列 Android TV。官方 FAQ 写明它只支持 Clash 订阅（.yml / .yaml）。唯一官网是 clashmi.app。

<img alt="Clash Mi" src="https://github.com/user-attachments/assets/ab43fb14-1d52-4673-b6c5-f38bd7488b1d" />

## 选 APK

在 [Clash Mi GitHub Releases](https://github.com/KaringX/clashmi/releases) 或官网下载页获取。Android 有 `arm64-v8a`、`armeabi-v7a` 和 `arm` 三个 APK，大多数手机选 `arm64-v8a`。

## 导入订阅

- 只用 Clash 订阅；官方 FAQ 写明不支持 sing-box、v2ray 等其他订阅。
- 订阅来自服务商时，FAQ 建议在“应用设置”的 UserAgent 项中设置合适的 UserAgent，让服务商下发 Clash 配置。
- 订阅域名被拦截时，FAQ 建议先用其他已连接的代理工具添加订阅。

## 连接与授权

首次连接前，Android 会显示“连接请求”对话框，请你确认信任该 VPN 应用（[Android 开发者文档：VPN](https://developer.android.com/develop/connectivity/vpn)）。同一用户或工作资料同一时间只有一个 VPN 服务处于活动状态，启动新的会自动停止原来的；为了便于排查，建议先在旧应用里手动断开。

## 连上了但没有代理

FAQ 说明全局模式下 GLOBAL 组默认是直连，需要到“代理 → GLOBAL”中改选“节点选择”或“自动选择”。

如果你的订阅不是 Clash 格式，同团队的 [Karing](Karing) 在官方 FAQ 中列出了更多订阅类型。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Mi 界面截图 1](https://github.com/user-attachments/assets/2912ceed-edc3-4728-8beb-695c5bf4cd7a)

![Clash Mi 界面截图 2](https://github.com/user-attachments/assets/22f0bf12-5207-40e4-951d-5a7d3bb32848)

![Clash Mi 界面截图 3](https://github.com/user-attachments/assets/65c55157-b3d4-4e6e-98f7-eabc38a7f332)

![Clash Mi 界面截图 4](https://github.com/user-attachments/assets/458f50a8-fb5b-4194-a95b-c5b994fa9554)

![Clash Mi 界面截图 5](https://github.com/user-attachments/assets/02d7bb9e-ff78-44f3-b655-5fde5c0ae8fb)

![Clash Mi 界面截图 6](https://github.com/user-attachments/assets/b7ac94d9-0c91-45d7-9dcb-8f0e13b617b9)

![Clash Mi 界面截图 7](https://github.com/user-attachments/assets/b035ba20-5510-4e9d-bdb0-b7e43a41171d)

![Clash Mi 界面截图 8](https://github.com/user-attachments/assets/96463696-0cf3-4f38-aaba-cc5cd506334f)

## 官方来源

- [Clash Mi GitHub 项目](https://github.com/KaringX/clashmi)
- [Clash Mi GitHub Releases](https://github.com/KaringX/clashmi/releases)
- [Clash Mi 官网（README 指明的唯一官网）](https://clashmi.app)
- [Clash Mi GitHub README](https://github.com/KaringX/clashmi)
- [Clash Mi 官网下载页](https://clashmi.app/download)
- [Clash Mi 官方 FAQ](https://clashmi.app/guide/faq)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clash-mi.org 的 Clash Mi 下载页](https://clash-mi.org/clash-mi-download/)：第三方站点，非项目官方。
- [clash-mi.org 首页](https://clash-mi.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Karing Android 安装](Karing)
- [Clash Meta for Android 安装与 VPN 授权](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
