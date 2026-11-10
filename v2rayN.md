# v2rayN 用户的 Android 手机端：同一开发者的 v2rayNG

v2rayN 是桌面客户端（Windows 10+、macOS 13.6+、Linux），官方 Releases 中没有 Android 安装包。同一开发者 2dust 的 Android 客户端是 v2rayNG，两者都使用分享链接 / 通用订阅，同一条订阅可以分别导入。

<img alt="v2rayN" src="https://github.com/user-attachments/assets/dd041ab8-7d0f-436e-bd7f-78e60d7f312c" />

## 订阅

- 在 [v2rayNG](v2rayNG) 中添加与 v2rayN 相同的订阅地址。
- 如果你在 v2rayN 里用到了 mihomo 核心和 Clash 订阅，手机上改用 [Clash Meta for Android](Clash-Meta-For-Android)。

## 电脑上的两层设置，手机上只剩一层要单独配

官方《系统代理与路由》说明，v2rayN 的系统代理（哪些程序把流量交给 v2rayN）和路由规则（核心怎么转发）是两层：

- **系统代理**：Android 上没有这一层，由系统的 VPN 服务接管，首次连接要在“连接请求”对话框中允许。
- **路由规则**：v2rayN 的路由设置不会同步到 v2rayNG，需要在手机上另外设置；v2rayNG 的路由依赖 geoip / geosite 文件，README 说明了更新方式。

## 下载两端都可以校验

v2rayN 和 v2rayNG 的 Releases 都为每个文件附带 `.sig`，并提供 `v2rayN-public-key.asc` 公钥。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![v2rayN 界面截图 1](https://github.com/user-attachments/assets/93021885-c08e-4f73-987e-d5926ad14a52)

![v2rayN 界面截图 2](https://github.com/user-attachments/assets/50b5104f-082c-4c68-82af-bc1310ea6724)

![v2rayN 界面截图 3](https://github.com/user-attachments/assets/6ff0fe6f-4fbe-44fc-92d0-4e5e895641d7)

![v2rayN 界面截图 4](https://github.com/user-attachments/assets/8972b3bc-afeb-41d8-b39f-28e8218caef8)

![v2rayN 界面截图 5](https://github.com/user-attachments/assets/3415c261-c44e-445f-bc2b-d15728b27e38)

![v2rayN 界面截图 6](https://github.com/user-attachments/assets/6ec092f0-9a74-4aff-9704-373c73caa044)

![v2rayN 界面截图 7](https://github.com/user-attachments/assets/90a7921c-3ad4-441e-8d9b-2982fa25ec2f)

![v2rayN 界面截图 8](https://github.com/user-attachments/assets/b71235ed-84ec-437d-a44f-0a4ad452d4ae)

## 官方来源

- [v2rayN GitHub 项目](https://github.com/2dust/v2rayN)
- [v2rayN GitHub Releases](https://github.com/2dust/v2rayN/releases)
- [v2rayN 官方 Wiki：发布包说明](https://github.com/2dust/v2rayN/wiki/Release-files-introduction)
- [v2rayN 官方 Wiki：订阅说明](https://github.com/2dust/v2rayN/wiki/Description-of-subscription)
- [v2rayN 官方 Wiki：系统代理与路由](https://github.com/2dust/v2rayN/wiki/Description-of-system-proxy-routing)
- [v2rayN 官方 Wiki：FAQ](https://github.com/2dust/v2rayN/wiki/Faq)
- [v2rayN 官方 Wiki：支持的核心列表](https://github.com/2dust/v2rayN/wiki/List-of-supported-cores)
- [v2rayN README（含“GPG 签名校验”与公钥指纹）](https://github.com/2dust/v2rayN#readme)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [v2rayn.org 的 v2rayN 下载页](https://v2rayn.org/v2rayn-download/)：第三方站点，非项目官方。
- [v2rayn.org 首页](https://v2rayn.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [v2rayNG Android 安装](v2rayNG)
- [Clash Meta for Android 安装与 VPN 授权](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
