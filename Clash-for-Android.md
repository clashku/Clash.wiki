# Clash for Android 备份与迁移到 Clash Meta for Android

Clash for Android 的原 GitHub 项目与 Releases 地址本次（2026-11-06，太平洋时间）都无法打开，本页不写它的最后版本或停更日期。Clash Meta for Android（MetaCubeX）是另一个项目，不是它的升级版。下面是从前者换到后者的备份、导入、验证和回退步骤。

<img alt="Clash for Android" src="https://github.com/user-attachments/assets/63e4cd19-6c88-4836-929a-579c57649a40" />

## 1. 备份

- **订阅链接**：登录服务商后台重新复制，这是最可靠的来源。
- **本地配置文件**：如果当初是从文件导入的，确认原文件还在。
- **手动改过的设置**：截图保存，迁移后对照设置。
- 先不要卸载 Clash for Android，它是迁移失败时的回退手段。

## 2. 安装 Clash Meta for Android

从 [Clash Meta for Android GitHub Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) 下载 APK。大多数手机选 `arm64-v8a`，不确定时选 `universal`。README 写明最低 Android 5.0、推荐 7.0。两个应用可以同时安装。

## 3. 导入订阅

在应用内粘贴订阅链接，或使用服务商面板上的一键导入。README 列出的 URL Scheme 是 `clash://install-config?url=` 和 `clashmeta://install-config?url=`。

## 4. 切换连接

先在 Clash for Android 中停止连接，再在新应用中启动。首次连接前，Android 会显示“连接请求”对话框，请你确认信任该 VPN 应用（[Android 开发者文档：VPN](https://developer.android.com/develop/connectivity/vpn)）。同一用户或工作资料同一时间只有一个 VPN 服务处于活动状态，启动新的会自动停止原来的；为了便于排查，建议先在旧应用里手动断开。

## 5. 验证与回退

- 打开几个常用网站，确认能访问。
- 导入时报错：看错误信息中的字段名，判断是订阅格式问题还是个别字段不支持。
- 新应用暂时无法使用时，断开它，重新在旧应用中连接即可回退。确认稳定后再卸载旧应用。

## 界面截图

以下是旧版界面截图，仅供迁移时对照。截图对应的版本没有逐张核对，实际界面以你安装的版本为准。

![Clash for Android 界面截图 1](https://github.com/user-attachments/assets/9b1cc0a8-951c-49c2-9f61-58d1f7144572)

![Clash for Android 界面截图 2](https://github.com/user-attachments/assets/2def4db5-68f5-4111-b54d-d12b342cc02f)

![Clash for Android 界面截图 3](https://github.com/user-attachments/assets/e6bec959-0a02-4d5b-afbf-3a98bd40a0ef)

![Clash for Android 界面截图 4](https://github.com/user-attachments/assets/32bb341d-520b-4391-b4e4-e70cd7f49002)

![Clash for Android 界面截图 5](https://github.com/user-attachments/assets/bc962d17-2b1f-40c3-bb03-276d5d4a7569)

![Clash for Android 界面截图 6](https://github.com/user-attachments/assets/85075fd2-1198-49d5-a5f3-3faaa665850f)

![Clash for Android 界面截图 7](https://github.com/user-attachments/assets/ffd371e7-52c9-48be-9fb3-6e79de3b82c5)

![Clash for Android 界面截图 8](https://github.com/user-attachments/assets/c5459d26-6e3b-4c10-82bd-fc1fc535604e)

## 官方来源

原项目地址 `github.com/Kr328/ClashForAndroid` 及其 Releases 在 2026-11-06（太平洋时间）访问时无法打开，本页没有可链接的官方来源；这只说明原地址不可访问，不代表已确认停更日期或最后版本。

## 第三方介绍站（非官方）

下列都是第三方站点。原项目发布页目前无法打开，这些站点提供的文件无法与原始发布核对，是否使用请自行判断。

- [clashforandroid.org 上标为“GitHub 下载”的页面](https://clashforandroid.org/clash-for-android-github/)：第三方站点，不是 github.com，也不是原项目发布页。
- [clashforandroid.org 的 Clash for Android 下载页](https://clashforandroid.org/clash-for-android-download/)：第三方站点，非项目官方。
- [clashforandroid.org 首页](https://clashforandroid.org/?utm_source=github&utm_medium=clashku)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Meta for Android 安装与 VPN 授权](Clash-Meta-For-Android)
- [FlClash Android 安装](FlClash)
- [Karing Android 安装](Karing)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashku-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashku-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashku-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashku-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashku-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
