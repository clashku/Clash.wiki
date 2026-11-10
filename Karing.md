# Karing Android 安装：多格式订阅导入与 VPN 授权

Karing 使用 sing-box 分支内核，官方写明 Android 8 及以上。官方说明它兼容 Clash 配置、部分 clash.meta 字段和多种订阅格式，所以从 Clash for Android 换过来时，Clash 订阅一般可以直接导入，但不保证全部 Mihomo 扩展可用。

<img alt="Karing" src="https://github.com/user-attachments/assets/71e62200-233e-4cff-bb30-6e765509f826" />

## 选 APK

在 [Karing GitHub Releases](https://github.com/KaringX/karing/releases) 中，Android 有 `arm64-v8a`、`armeabi-v7a` 和 `arm`，大多数手机选 `arm64-v8a`。官网是 karing.app；官方 FAQ 写明官方下载渠道只有 App Store 和 GitHub Releases，没有上架 Google Play，应用商店里同名的 Android 应用不是官方发布。

## 按官方入门设置

1. 添加配置（粘贴订阅链接）。
2. 选择服务器。
3. 连接。首次连接前，Android 会显示“连接请求”对话框，请你确认信任该 VPN 应用（[Android 开发者文档：VPN](https://developer.android.com/develop/connectivity/vpn)）。同一用户或工作资料同一时间只有一个 VPN 服务处于活动状态，启动新的会自动停止原来的；为了便于排查，建议先在旧应用里手动断开。

## 导入失败

官方 FAQ 按错误类型分别说明，例如：`Connection reset by peer` / `Connection refused` 多数是订阅请求被拦截，建议先开启 VPN / 代理再重试；HTTP 404 表示订阅不存在，更换订阅链接或 UserAgent 后重试。先看是哪一类，再处理，不要一律重装。

## 按应用代理

官方教程有“Proxy by Application”（按应用代理）一节，需要时按教程设置。

## 从 Clash for Android 迁移时

订阅链接从服务商后台复制；旧应用里依赖特定 Mihomo 扩展的规则，在 Karing 中可能不生效，导入后逐项确认。需要完整 Mihomo 兼容时，可以选 [Clash Meta for Android](Clash-Meta-For-Android)。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Karing 界面截图 1](https://github.com/user-attachments/assets/91f9c7b5-05c2-4197-a1b5-731f216e4169)

![Karing 界面截图 2](https://github.com/user-attachments/assets/f67f7058-fa15-455d-9db5-4abf4e378dca)

![Karing 界面截图 3](https://github.com/user-attachments/assets/da936812-6ea6-423d-9be0-e1655242a34f)

![Karing 界面截图 4](https://github.com/user-attachments/assets/b2f1c21d-536f-4760-9801-f9fbe4d71918)

![Karing 界面截图 5](https://github.com/user-attachments/assets/bd439493-e8f5-45ee-bc2d-8cb0d91407b1)

## 官方来源

- [Karing GitHub 项目](https://github.com/KaringX/karing)
- [Karing GitHub Releases](https://github.com/KaringX/karing/releases)
- [Karing 官网](https://karing.app)
- [Karing 官方入门](https://karing.app/en/quickstart/)
- [Karing 官方 FAQ](https://karing.app/en/faq/)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getkaring.org 的 Karing 下载页](https://getkaring.org/karing-download/)：第三方站点，非项目官方。
- [getkaring.org 首页](https://getkaring.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Mi Android 安装](Clash-Mi)
- [Clash for Android 备份与迁移](Clash-for-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
