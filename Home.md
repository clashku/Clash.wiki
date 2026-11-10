# Clash for Android 迁移到 Clash Meta for Android：备份、导入与 VPN 授权指南

这个 Wiki 面向 Android 用户，重点说明怎么从 Clash for Android 换到 Clash Meta for Android 等仍在维护的客户端：迁移前备份什么、怎么导入订阅、怎么授权 VPN、怎么确认可用和回退。Clash for Android 的原 GitHub 项目与 Releases 地址本次（2026-11-06，太平洋时间）无法打开，本 Wiki 不据此写它的停更日期。

## 两个应用的关系

[Clash for Android](Clash-for-Android) 和 [Clash Meta for Android](Clash-Meta-For-Android) 是两个不同的项目，后者在 MetaCubeX 组织下，使用 Mihomo（Clash Meta）内核，不是前者的自动升级版。两者可以同时安装，但需要手动迁移订阅和设置。

## 迁移步骤

### 1. 备份

- **订阅链接**：登录服务商后台重新复制，这是最可靠的来源。
- **本地配置文件**：如果当初从文件导入，确认原文件还在。
- **手动改过的设置**：截图保存。
- 暂时不要卸载旧应用。

### 2. 安装 Clash Meta for Android

从 [Clash Meta for Android GitHub Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) 下载 APK。README 写明最低 Android 5.0、推荐 7.0。大多数手机选 `arm64-v8a`，不确定时选 `universal`。

### 3. 导入订阅

在应用内粘贴订阅链接，或使用服务商面板的一键导入。README 列出的 URL Scheme 是 `clash://install-config?url=` 和 `clashmeta://install-config?url=`。订阅需要是 Clash 格式；拿到的是 `vmess://` 之类的分享链接时，向服务商要 Clash / Mihomo 格式。

### 4. 授权 VPN

先在旧应用中停止连接，再在新应用中连接。首次连接前，Android 会显示“连接请求”对话框，请你确认信任该 VPN 应用（[Android 开发者文档：VPN](https://developer.android.com/develop/connectivity/vpn)）。同一用户或工作资料同一时间只有一个 VPN 服务处于活动状态，启动新的会自动停止原来的；为了便于排查，建议先在旧应用里手动断开。

Android 13 及以上：Android 13 起，应用发送通知需要你授权（[Android 开发者文档：通知运行时权限](https://developer.android.com/develop/ui/views/notifications/notification-permission)）。如果拒绝，前台服务的提示只出现在系统的任务管理器中，不显示在通知栏；文档同时说明，应用不需要通知权限也能启动前台服务。

### 5. 验证与回退

- 打开几个常用网站，确认能访问。
- 导入报错时看错误信息里的字段名，判断是订阅格式问题还是个别字段不支持。
- 新应用暂时不能用时，断开它，在旧应用中重新连接即可回退。稳定后再卸载旧应用。

## 迁移后的两个常见问题

- **锁屏后断开**：锁屏后断开时，可以检查系统的电池优化设置。Android 开发者文档给出的位置是“设置 > 电池 > 电池优化”（[Doze 与应用待机](https://developer.android.com/training/monitoring-device-state/doze-standby)），不同品牌手机的名称和位置可能不同。这是 Android 的系统设置，不是本客户端官方文档的步骤。
- **只想让部分应用走代理**：FlClash 的 README 和 Karing 的官方教程写明支持按应用代理；其他客户端本 Wiki 没有根据官方文档核对具体菜单名称，以你安装版本的界面为准。

## 其他 Android 客户端

按订阅格式选：

| 客户端 | 内核 / 格式 | 官方资料中的系统要求 |
|---|---|---|
| [FlClash](FlClash) | Mihomo，Clash 格式；桌面版界面相近 | Android（README 另列 Android TV） |
| [Bettbox](Bettbox) | Mihomo，Clash 格式 | Android 8+，含 Android TV |
| [Clash Mi](Clash-Mi) | Mihomo，官方 FAQ 写明仅支持 Clash 订阅 | Android 8+ |
| [Karing](Karing) | sing-box 分支，兼容 Clash 订阅及多种订阅类型 | Android 8+ |
| [Surfboard](Surfboard) | Surge 格式，不是 Clash YAML | 本次未核实 |
| [v2rayNG](v2rayNG) | Xray / v2fly，分享链接订阅 | README 正文未写明 |

## 电脑端对应的客户端

这些客户端没有 Android 版，对应页面说明了电脑和手机怎么配合：[Clash Verge Rev](Clash-Verge-Rev)、[Clash Nyanpasu](Clash-Nyanpasu)、[Sparkle](Sparkle)、[ClashX Meta](ClashX-Meta)、[V2rayU](V2rayU)、[v2rayN](v2rayN)，以及旧版 [Clash Verge](Clash-Verge)、[Clash for Windows](Clash-for-Windows)、[ClashX](ClashX)。

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
