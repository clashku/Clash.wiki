# v2rayNG Android 安装：APK 选择、分享链接导入与路由文件

v2rayNG 是 2dust 开发的 Android 客户端，README 写明支持 Xray 和 v2fly 内核。它读取分享链接类订阅，不是 Clash 客户端，从 Clash for Android 换过来时需要换用通用订阅。

<img alt="v2rayNG" src="https://github.com/user-attachments/assets/a1bca437-eda2-495e-a61e-2eda47b1f79f" />

## 选 APK

官方 Wiki 的 Android 发布文件说明区分了 `arm64-v8a`、`armeabi-v7a`、`x86`、`x86_64`、`universal` 以及 F-Droid 构建，并写明 arm64-v8a 是大多数手机的首选，F-Droid 构建与标准版只是包名不同。在 [v2rayNG GitHub Releases](https://github.com/2dust/v2rayNG/releases) 中，不确定时选 `universal`。

## 导入

- 分享链接（`vmess://`、`vless://` 等）或服务商提供的通用订阅。
- Clash YAML 不是它的标准导入格式。

## 授权

首次连接前，Android 会显示“连接请求”对话框，请你确认信任该 VPN 应用（[Android 开发者文档：VPN](https://developer.android.com/develop/connectivity/vpn)）。同一用户或工作资料同一时间只有一个 VPN 服务处于活动状态，启动新的会自动停止原来的；为了便于排查，建议先在旧应用里手动断开。

## 路由文件

README 说明 geoip.dat 和 geosite.dat 位于 `Android/data/com.v2ray.ang/files/assets`（路径可能因设备而异），可在应用内下载更新；分流结果异常时，先确认这些文件已更新。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![v2rayNG 界面截图 1](https://github.com/user-attachments/assets/0d143e20-31d8-4564-b161-4834fe925adc)

![v2rayNG 界面截图 2](https://github.com/user-attachments/assets/ccd8b36f-d28f-4b56-aeca-8b1f7b76fc5b)

![v2rayNG 界面截图 3](https://github.com/user-attachments/assets/17259e5c-eedb-4827-a796-5db3860b56ae)

![v2rayNG 界面截图 4](https://github.com/user-attachments/assets/6ba13da4-3307-4df5-8717-48962ff93640)

![v2rayNG 界面截图 5](https://github.com/user-attachments/assets/fe3cb078-d88a-4561-87ee-c48206beee9a)

![v2rayNG 界面截图 6](https://github.com/user-attachments/assets/6c304ac2-439b-41b6-87bb-0b75f05e9e5d)

![v2rayNG 界面截图 7](https://github.com/user-attachments/assets/0c338364-ae59-4023-99c4-de8068daff9a)

## 官方来源

- [v2rayNG GitHub 项目](https://github.com/2dust/v2rayNG)
- [v2rayNG GitHub Releases](https://github.com/2dust/v2rayNG/releases)
- [v2rayNG README](https://raw.githubusercontent.com/2dust/v2rayNG/master/README.md)
- [v2rayNG 官方 Wiki：Android 发布包说明](https://github.com/2dust/v2rayNG/wiki/Release-files-introduction-for-Android)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [v2rayng.org 的 v2rayNG 下载页](https://v2rayng.org/v2rayng-download/)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [v2rayN 电脑端配合](v2rayN)
- [Clash Meta for Android 安装与 VPN 授权](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
