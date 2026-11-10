# Surfboard 的规则：Surge 格式与 Clash 规则不能直接互换

<img alt="Surfboard 规则配置说明题图" src="https://github.com/user-attachments/assets/751adb63-c68f-45f9-85b8-d2811cda0ac2" />

Surfboard 使用 Surge 配置格式，本 Wiki 其他页面里的 Mihomo YAML 规则写法不能原样粘贴进 Surfboard 的配置。本页只说明两者的区别和 Surfboard 官方文档的位置。

## 两种格式的区别

| 方面 | Mihomo（Clash）配置 | Surfboard（Surge 格式） |
|---|---|---|
| 文件结构 | YAML，规则在 `rules:` 列表下 | 分段文本格式，规则写在配置文件的规则段落里 |
| 更新地址 | 由客户端里的订阅记录管理 | 由配置中的 `#!MANAGED-CONFIG` 行决定 |
| 规则类型 | 见 Mihomo 文档 | 见 Surfboard 官方配置格式文档 |

部分规则类型名称看起来相同，但支持范围和参数不一定一致，请以 Surfboard 的配置格式文档为准。

## 修改配置后注意更新覆盖

如果配置来自 `#!MANAGED-CONFIG` 指定的地址，更新时会重新下载并覆盖本地修改。要保留自己的规则，需要自己维护一份配置，或者使用服务方/转换工具提供的自定义选项。官方 FAQ 还提醒：转换工具生成的更新地址如果是本机地址，更新会失败。

## 想用 Clash 规则时

需要用 Mihomo 规则写法的话，在 Android 上改用 Clash Meta for Android 或 FlClash，并向服务方获取 Clash 格式订阅。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [使用 Mihomo 规则：Clash Meta for Android](Clash-Meta-For-Android)
- [另一类路由体系：v2rayNG](v2rayNG)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Surfboard 项目仓库](https://github.com/getsurfboard/surfboard)
- [Surfboard Releases](https://github.com/getsurfboard/surfboard/releases)
- [Surfboard 官方手册](https://getsurfboard.com/)
- [Surfboard 安装说明](https://getsurfboard.com/docs/installation)
- [Surfboard 配置格式说明](https://getsurfboard.com/docs/profile-format/overview/)
- [Surfboard FAQ](https://getsurfboard.com/docs/faq)

第三方站点（非项目官方）：

- [getsurfboard.org：下载页](https://getsurfboard.org/surfboard-download/)
- [getsurfboard.org：首页](https://getsurfboard.org/?utm_source=github&utm_medium=clashrules)
