# Karing 导入 Clash 配置时，哪些规则可能不被支持

<img alt="Karing 规则配置说明题图" src="https://github.com/user-attachments/assets/a01584e1-f083-4951-94bc-70388d625169" />

Karing 使用 sing-box 分支内核。官方说明它兼容 Clash 配置和部分 clash.meta 字段，但兼容不等于全部支持：在 Clash Verge Rev 等 Mihomo 客户端里正常的规则，搬到 Karing 后可能有个别类型不被识别。

## 迁移规则前的检查

1. 先导入服务方的原始订阅，确认能连接；
2. 再逐段加入你自己的规则，每加一段测试一次；
3. 某段规则加入后报错或不生效，优先怀疑其中使用了 Mihomo 专有的规则类型或字段。

Mihomo 文档里有一些类型属于扩展功能，例如 `DOMAIN-WILDCARD`、`SUB-RULE`、`IN-USER`、`DSCP` 以及 `mrs` 格式规则集。迁移到 Karing 时，这些是需要重点确认的对象；确切的支持范围以 Karing 官方文档为准。

## 规则与模式是两回事

Karing FAQ 区分了接管方式（系统代理 / TUN）和分流模式（规则 / 全局）。全局模式下规则不参与分流，“规则不生效”时先看是不是处于全局模式。

## 导入失败与规则无关的情况

FAQ 把 403/404、空响应、User-Agent 问题、DNS 解析失败、端口占用分别列出。这些是订阅或网络层面的错误，修改规则解决不了。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [同团队、Mihomo 内核的 Clash Mi](Clash-Mi)
- [在 Mihomo 客户端里先验证规则：Clash Verge Rev](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Karing 项目仓库](https://github.com/KaringX/karing)
- [Karing Releases](https://github.com/KaringX/karing/releases)
- [Karing 官网](https://karing.app)
- [Karing 快速入门](https://karing.app/en/quickstart/)
- [Karing FAQ](https://karing.app/en/faq/)

第三方站点（非项目官方）：

- [getkaring.org：下载页](https://getkaring.org/karing-download/)
- [getkaring.org：首页](https://getkaring.org/?utm_source=github&utm_medium=clashrules)
