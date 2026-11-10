# Clash Meta for Android 安装、订阅导入与 VPN 授权

Clash Meta for Android 是 MetaCubeX 维护的 Android 客户端，使用 Mihomo（Clash Meta）内核。README 写明最低 Android 5.0、推荐 7.0。本页按 Android 上的实际流程说明：选 APK、导入订阅、允许 VPN、排查锁屏断开。

<img alt="Clash Meta for Android" src="https://github.com/user-attachments/assets/6986f125-127e-433e-b54e-e257e7a80a46" />

## 选 APK

在 [Clash Meta for Android GitHub Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) 中：

- 64 位 ARM 手机：`arm64-v8a`
- 较老的 32 位设备：`armeabi-v7a`
- 模拟器或 x86 设备：`x86` / `x86_64`
- 不确定：`universal`

## 导入订阅

- 在应用内添加配置，粘贴订阅链接。
- 或点服务商面板上的一键导入：README 列出 `clash://install-config?url=` 与 `clashmeta://install-config?url=` 两种 URL Scheme。
- 需要 Clash 格式订阅。拿到的是 `vmess://` 之类的分享链接时，向服务商要 Clash / Mihomo 格式，或改用 [v2rayNG](v2rayNG)。

## 允许 VPN

首次连接前，Android 会显示“连接请求”对话框，请你确认信任该 VPN 应用（[Android 开发者文档：VPN](https://developer.android.com/develop/connectivity/vpn)）。同一用户或工作资料同一时间只有一个 VPN 服务处于活动状态，启动新的会自动停止原来的；为了便于排查，建议先在旧应用里手动断开。

## Android 13 及以上的通知权限

Android 13 起，应用发送通知需要你授权（[Android 开发者文档：通知运行时权限](https://developer.android.com/develop/ui/views/notifications/notification-permission)）。如果拒绝，前台服务的提示只出现在系统的任务管理器中，不显示在通知栏；文档同时说明，应用不需要通知权限也能启动前台服务。

## 锁屏后断开

锁屏后断开时，可以检查系统的电池优化设置。Android 开发者文档给出的位置是“设置 > 电池 > 电池优化”（[Doze 与应用待机](https://developer.android.com/training/monitoring-device-state/doze-standby)），不同品牌手机的名称和位置可能不同。这是 Android 的系统设置，不是本客户端官方文档的步骤。

## 按应用分流

如果只想让部分应用走代理，先在应用设置中查看是否有按应用控制访问的选项。本页没有根据官方文档核对具体菜单名称，以你安装版本的界面为准。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Meta for Android 界面截图 1](https://github.com/user-attachments/assets/bb75e526-7797-4997-8f0f-f938d57642f6)

![Clash Meta for Android 界面截图 2](https://github.com/user-attachments/assets/46b71535-5437-41e1-bf72-ba927853d0f2)

![Clash Meta for Android 界面截图 3](https://github.com/user-attachments/assets/0d9ca9ea-8e75-4f81-baa8-501bb736aa86)

![Clash Meta for Android 界面截图 4](https://github.com/user-attachments/assets/7098a6ea-bae9-4b60-81ae-99fb705fb663)

![Clash Meta for Android 界面截图 5](https://github.com/user-attachments/assets/f124cb30-ea3d-4dcc-9cc6-e494cd288473)

![Clash Meta for Android 界面截图 6](https://github.com/user-attachments/assets/b47f0e19-221a-4e2e-8970-6e4b80660c16)

![Clash Meta for Android 界面截图 7](https://github.com/user-attachments/assets/a2007b9a-2913-4e9b-9822-10943b4203ba)

![Clash Meta for Android 界面截图 8](https://github.com/user-attachments/assets/e0ca8204-20d7-4130-8c70-a467dc738cce)

![Clash Meta for Android 界面截图 9](https://github.com/user-attachments/assets/43c6563a-a4a2-4230-89ed-fc5e866a7a63)

## 官方来源

- [Clash Meta for Android GitHub 项目](https://github.com/MetaCubeX/ClashMetaForAndroid)
- [Clash Meta for Android GitHub Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases)
- [Clash Meta for Android README](https://raw.githubusercontent.com/MetaCubeX/ClashMetaForAndroid/main/README.md)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clashmetaforandroid.org 的 Clash Meta for Android 下载页](https://clashmetaforandroid.org/clash-meta-for-android-download/)：第三方站点，非项目官方。
- [clashmetaforandroid.org 首页](https://clashmetaforandroid.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash for Android 备份与迁移](Clash-for-Android)
- [FlClash Android 安装](FlClash)
- [v2rayNG Android 安装](v2rayNG)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
