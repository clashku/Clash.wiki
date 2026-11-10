# Bettbox Android 安装、订阅导入与日志反馈

Bettbox 是多平台图形客户端，README 写明内核跟随 Mihomo 主线，Android 需 8 及以上，并支持 Android TV（另有 ARMv7 可选）。它读取 Clash 格式配置，“支持多种协议”不等于任意订阅格式都能导入。

<img alt="Bettbox" src="https://github.com/user-attachments/assets/fe4bf798-5329-4a46-a2ac-95dac74b25d1" />

## 选 APK

在 [Bettbox GitHub Releases](https://github.com/appshubcc/Bettbox/releases) 中，Android 有 `arm64-v8a`、`armeabi-v7a`、`x86_64` 和 `universal`；不确定时选 `universal`。getbettbox.org 不是已核实的官方站点。

## 导入与授权

1. 导入服务商提供的 Clash / Mihomo 格式订阅。
2. 首次连接前，Android 会显示“连接请求”对话框，请你确认信任该 VPN 应用（[Android 开发者文档：VPN](https://developer.android.com/develop/connectivity/vpn)）。同一用户或工作资料同一时间只有一个 VPN 服务处于活动状态，启动新的会自动停止原来的；为了便于排查，建议先在旧应用里手动断开。

## 出问题时

README“常见问题”的建议是：导入失败时，先到服务商后台重置订阅链接再重新导入；仍有问题，向服务商核对节点格式；确认是客户端问题后，再附上 Debug 日志反馈，记得去掉订阅链接等敏感内容。

## 后台运行

README 提醒 Android 用户确认已授予应用足够的后台运行权限。

锁屏后断开时，可以检查系统的电池优化设置。Android 开发者文档给出的位置是“设置 > 电池 > 电池优化”（[Doze 与应用待机](https://developer.android.com/training/monitoring-device-state/doze-standby)），不同品牌手机的名称和位置可能不同。这是 Android 的系统设置，不是本客户端官方文档的步骤。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Bettbox 界面截图 1](https://github.com/user-attachments/assets/7943d6f7-9723-44f1-89cb-8363bf722a86)

![Bettbox 界面截图 2](https://github.com/user-attachments/assets/fb7ec6e9-5302-40e4-a7f7-58afb41542a6)

![Bettbox 界面截图 3](https://github.com/user-attachments/assets/71a5994b-9ab8-44a2-b631-d76156fbb354)

![Bettbox 界面截图 4](https://github.com/user-attachments/assets/95dbc54f-920e-4dbe-b6f1-ead7509a88dd)

![Bettbox 界面截图 5](https://github.com/user-attachments/assets/4425fdbc-40c9-434e-9910-3e50e5a18e5b)

![Bettbox 界面截图 6](https://github.com/user-attachments/assets/4b7cdd2f-a25f-494f-8e68-64ec5346e866)

![Bettbox 界面截图 7](https://github.com/user-attachments/assets/9c050e49-86b6-4223-9eef-9bf220ff445f)

## 官方来源

- [Bettbox GitHub 项目](https://github.com/appshubcc/Bettbox)
- [Bettbox GitHub Releases](https://github.com/appshubcc/Bettbox/releases)
- [Bettbox README](https://raw.githubusercontent.com/appshubcc/Bettbox/main/README.md)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getbettbox.org 的 Bettbox 下载页](https://getbettbox.org/bettbox-download/)：第三方站点，非项目官方。
- [getbettbox.org 首页](https://getbettbox.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [FlClash Android 安装](FlClash)
- [Clash Meta for Android 安装与 VPN 授权](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
