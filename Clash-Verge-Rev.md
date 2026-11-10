# Clash Verge Rev 电脑端与 Android 手机共用同一订阅

Clash Verge Rev 是桌面客户端（Windows、macOS、Linux），官方 Releases 中没有 Android 安装包。电脑用 Clash Verge Rev、手机用 Android 时，能共用的只有订阅本身；电脑上的覆写、系统代理和 TUN 设置都不会出现在手机上。

<img alt="Clash Verge Rev" src="https://github.com/user-attachments/assets/64253c7f-ac8a-42c0-8479-c09b54522ce7" />

## 手机端选哪款

Clash Verge Rev 使用 Mihomo（Clash Meta）内核。手机上选同样读取 Clash 格式的客户端，同一条订阅就能直接导入：

- [Clash Meta for Android](Clash-Meta-For-Android)：同为 Mihomo 内核。
- [FlClash](FlClash)：也是 Mihomo 内核，Android 版与它自己的桌面版界面相近。

## 电脑上的覆写怎么办

在 Clash Verge Rev 里通过覆写追加的规则只保存在这台电脑上。手机上需要同样的规则时，可以选择：

1. 请服务商在订阅中直接包含这些规则；
2. 在手机客户端里另外设置。手机客户端是否有对应的覆写入口，以其版本界面为准，本页没有逐一核实。

## 两边的接管方式不同

电脑上流量通过系统代理或 TUN 进入 Clash Verge Rev；Android 上则通过系统的 VPN 服务，首次连接要在“连接请求”对话框中允许。电脑教程里的系统代理、TUN、WebView2 等步骤不适用于手机。

## 电脑端安装提示

安装包在 [Clash Verge Rev GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)：Windows 有 x64 / ARM64（含 `fixed_webview2` 包），macOS 分 Intel / Apple 芯片，Linux 有 DEB / RPM。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Verge Rev 界面截图 1](https://github.com/user-attachments/assets/8b1a2068-fe60-4d9c-977e-dc2be134e1ea)

![Clash Verge Rev 界面截图 2](https://github.com/user-attachments/assets/2284cc07-55a4-49c5-90f0-a4e0f1600a3a)

![Clash Verge Rev 界面截图 3](https://github.com/user-attachments/assets/1d14c1d6-9924-4be4-b430-7bd0432bd94b)

![Clash Verge Rev 界面截图 4](https://github.com/user-attachments/assets/012e3d3c-bf48-4dcb-bdcd-2f89d8f57f8d)

![Clash Verge Rev 界面截图 5](https://github.com/user-attachments/assets/c127ac12-c9a3-4032-bbf4-446e0464a12f)

## 官方来源

- [Clash Verge Rev GitHub 项目与 README](https://github.com/clash-verge-rev/clash-verge-rev)
- [Clash Verge Rev GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)
- [Clash Verge Rev 官方文档：快速入门](https://www.clashverge.dev/guide/quickstart.html)
- [Clash Verge Rev 官方文档：订阅](https://www.clashverge.dev/guide/profile.html)
- [Clash Verge Rev 官方 Windows 常见问题](https://clash-verge-rev.github.io/faq/windows.html)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clashvergerev.org 的 Clash Verge Rev 下载页](https://clashvergerev.org/clash-verge-rev-download/)：第三方站点，非项目官方。
- [clashvergerev.org 首页](https://clashvergerev.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Meta for Android 安装与 VPN 授权](Clash-Meta-For-Android)
- [FlClash Android 安装](FlClash)
- [原版 Clash Verge 的手机端配合](Clash-Verge)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
