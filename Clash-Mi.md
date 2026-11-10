# Clash Mi 的覆写层级与规则集：iOS 内存限制下怎么写规则

<img alt="Clash Mi 规则配置说明题图" src="https://github.com/user-attachments/assets/2bf4dbcc-cbf3-44da-b506-621d2e42574d" />

Clash Mi 使用 Mihomo 内核，但官方 FAQ 说明了它和原版 Mihomo 的几处差异，其中有几条直接影响规则：geosite/geoip 会被强制转换成 geo ruleset，iOS 上不支持 IP-ASN 数据库，geo ruleset 只能自动更新。

## 覆写分三层

官方 FAQ 写明 Clash Mi 的覆写由三部分组成：订阅配置、自定义覆写配置、应用内置覆写设置。

- 有自定义覆写配置时：先用自定义覆写配置覆写订阅配置，再用内置覆写覆写结果；
- 没有自定义覆写配置时：内置覆写直接覆写订阅配置。

添加订阅时不想要应用的默认覆写，FAQ 给出的方法是在订阅链接参数里加 `overwrite=false`。

## iOS 上规则不宜过多

FAQ 说明 iOS 对 VPN 扩展有约 50 MB 的内存上限，超出后系统会结束 VPN 进程，表现为“连接后立即断开”。官方建议：

- 减少 geosite、geoip、ip-asn 等规则数量；
- 改用 mrs 格式的规则集。

Mihomo 文档写明，`mrs` 格式目前只支持 `behavior` 为 `domain` 或 `ipcidr` 的规则集，`classical` 类型不能用 mrs。

## 其他与规则有关的事实

- 全局模式下 GLOBAL 组默认可能是直连，需要手动选成节点组，否则看起来像“规则不生效”；
- iOS 收不到某些应用的推送通知时，FAQ 给出 TUN 相关选项和“附加 Apple 推送通知规则”的做法；
- 连接报错里出现 `yaml:line` 时，是配置本身的语法问题，先修正配置。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [同团队、sing-box 内核的 Karing](Karing)
- [Android 上的 Clash Meta for Android](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Clash Mi 项目仓库](https://github.com/KaringX/clashmi)
- [Clash Mi Releases](https://github.com/KaringX/clashmi/releases)
- [Clash Mi 官网（README 写明的唯一官网）](https://clashmi.app)
- [Clash Mi 官方下载页](https://clashmi.app/download)
- [Clash Mi 官方 FAQ](https://clashmi.app/guide/faq)
- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [clash-mi.org：下载页](https://clash-mi.org/clash-mi-download/)
- [clash-mi.org：首页](https://clash-mi.org/?utm_source=github&utm_medium=clashrules)
