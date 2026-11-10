# V2rayU 用户的 Android 手机端：分享链接订阅与 v2rayNG

V2rayU 是 macOS 客户端，官方 Releases 中没有 Android 安装包。它主要使用分享链接类订阅，Android 上对应的是 v2rayNG；如果你在 V2rayU 里导入的其实是 Clash 订阅，手机上则应选 Clash 客户端。

<img alt="V2rayU" src="https://github.com/user-attachments/assets/57e33216-5a87-46af-a410-7f4f72e282d2" />

## 先分清你导入的是哪种订阅

| 在 V2rayU 中导入的 | 手机上用 |
|---|---|
| 通用订阅或 `vmess://`、`vless://` 等分享链接 | [v2rayNG](v2rayNG) |
| 通过 `clash://` 一键导入的 Clash 订阅 | [Clash Meta for Android](Clash-Meta-For-Android) |
| `sing-box://` 导入的配置 | 本页未核实对应的 Android 客户端，以服务商说明为准 |

v5.4.0 的发布说明加入了这三种 URL Scheme 的导入确认，但支持 `clash://` 不代表 V2rayU 完整兼容 Clash 规则。

## 备份不能直接搬到手机

v5.4.0 提供 ZIP 备份，用于 V2rayU 自己的恢复。本页没有核实其他客户端能否读取，手机上请重新导入订阅。

## 手机端

在 v2rayNG 中导入同一条订阅；首次连接时允许 Android 的 VPN 请求。

## 官方来源

- [V2rayU GitHub 项目](https://github.com/yanue/V2rayU)
- [V2rayU GitHub Releases](https://github.com/yanue/V2rayU/releases)
- [V2rayU README](https://raw.githubusercontent.com/yanue/V2rayU/master/README.md)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [v2rayu.org 的 V2rayU 下载页](https://v2rayu.org/v2rayu-download/)：第三方站点，非项目官方。
- [v2rayu.org 首页](https://v2rayu.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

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
