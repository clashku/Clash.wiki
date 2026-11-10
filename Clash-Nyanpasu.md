# Clash Nyanpasu 用户的 Android 手机端：先看电脑上选的是哪个核心

Clash Nyanpasu 是桌面客户端（Windows 10+、macOS 12.6+、Linux glibc ≥2.39），官方 Releases 中没有 Android 安装包。它支持在多个核心之间切换，所以选手机客户端之前，先确认电脑上用的是哪个核心、订阅依赖哪种格式。

<img alt="Clash Nyanpasu" src="https://github.com/user-attachments/assets/e80fbd5a-2f55-47dc-93a0-8263e5a248b3" />

## 按电脑上的核心选手机客户端

1. 在 Clash Nyanpasu 设置里查看当前核心。
2. 如果是 Mihomo 核心、订阅是 Clash 格式：手机上用 [Clash Meta for Android](Clash-Meta-For-Android) 或 [FlClash](FlClash)，同一条订阅可以直接导入。
3. 如果电脑上换过其他核心，并且配置用到了该核心的专有写法：同一份配置在手机上的 Mihomo 客户端里可能报错。可以向服务商要一条标准的 Clash / Mihomo 订阅给手机用。

## 订阅类型要对应

Clash Nyanpasu 支持 Remote、Local、Linked file 三种配置来源。手机上能直接复用的只有 Remote（远程订阅链接）；Local 和 Linked file 指向的是电脑上的文件，需要把文件本身私下传到手机再导入，或者换成远程订阅。

## 不要公开订阅链接

官方排障文档提醒不要公开完整订阅地址。在电脑和手机之间传订阅时，用自己的私密渠道。

## 版本提示

官方文档写明 1.6.x 及更早版本已归档、不再受支持。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Nyanpasu 界面截图 1](https://github.com/user-attachments/assets/056e9e22-02b0-435b-887b-79d43fcd32e4)

![Clash Nyanpasu 界面截图 2](https://github.com/user-attachments/assets/34fc624a-4602-4b49-ba7c-e6f30492e9b7)

![Clash Nyanpasu 界面截图 3](https://github.com/user-attachments/assets/c06f69f8-445c-4d3a-8cf9-42e478fcceec)

![Clash Nyanpasu 界面截图 4](https://github.com/user-attachments/assets/dfe476dd-1697-46da-806c-277fcfd8e577)

![Clash Nyanpasu 界面截图 5](https://github.com/user-attachments/assets/d7831308-57d2-4dc3-91ef-695e220a9101)

## 官方来源

- [Clash Nyanpasu GitHub 项目](https://github.com/libnyanpasu/clash-nyanpasu)
- [Clash Nyanpasu GitHub Releases](https://github.com/libnyanpasu/clash-nyanpasu/releases)
- [Clash Nyanpasu 官方文档](https://nyanpasu.org)
- [Clash Nyanpasu 官方安装文档](https://nyanpasu.org/tutorial/install)
- [Clash Nyanpasu 官方配置与订阅文档](https://nyanpasu.org/tutorial/profiles-and-subscriptions/)
- [Clash Nyanpasu 官方排障文档](https://nyanpasu.org/tutorial/troubleshooting/)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clashnyanpasu.org 的 Clash Nyanpasu 下载页](https://clashnyanpasu.org/clash-nyanpasu-download/)：第三方站点，非项目官方。
- [clashnyanpasu.org 首页](https://clashnyanpasu.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Meta for Android 安装与 VPN 授权](Clash-Meta-For-Android)
- [Clash Verge Rev 电脑端配合](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
