# Clash for Android 的规则迁到 Clash Meta for Android

<img alt="Clash for Android 规则配置说明题图" src="https://github.com/user-attachments/assets/73caac27-5854-4be0-b1dc-7ce4c7c7b0fb" />

Clash for Android 的原项目地址在 2026-11-06 核对时返回 404。迁到 Clash Meta for Android 后，规则语法改按 Mihomo 文档，可用的规则类型通常更多，但原有规则要逐条核对。

## 迁移时核对的三件事

1. **策略名**：规则最后一项引用的策略组名称，在新订阅中是否一致；
2. **规则集**：`RULE-SET` 引用的 `rule-providers` 是否一起迁移，`behavior`（`domain` / `ipcidr` / `classical`）是否与文件内容匹配；
3. **Android 专用规则**：Mihomo 文档写明 `PROCESS-NAME` 在 Android 上匹配应用包名，原来按应用分流的规则可以用包名重写。

## 操作顺序

先在 Clash Meta for Android 里只导入服务方原始订阅，确认能连接；再把自己的规则加进你维护的本地配置中，逐段测试。

以下截图为 Clash for Android 的旧界面。

![Clash for Android 1](https://github.com/user-attachments/assets/73caac27-5854-4be0-b1dc-7ce4c7c7b0fb)

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [Clash Meta for Android 的规则修改](Clash-Meta-For-Android)
- [带分应用代理的 FlClash](FlClash)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [clashforandroid.org：标注为“GitHub 下载”的页面（实际不在 github.com）](https://clashforandroid.org/clash-for-android-github/)
- [clashforandroid.org：下载页](https://clashforandroid.org/clash-for-android-download/)
- [clashforandroid.org：首页](https://clashforandroid.org/?utm_source=github&utm_medium=clashrules)
