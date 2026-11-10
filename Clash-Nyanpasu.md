# Clash Nyanpasu 规则排错：先查核心与配置，再查规则

<img alt="Clash Nyanpasu 规则配置说明题图" src="https://github.com/user-attachments/assets/3d74f36c-352c-4ecf-8eb2-2aa701826e9a" />

Clash Nyanpasu 可以管理多个代理核心，配置是否兼容取决于你选的核心。很多“规则不生效”其实是核心没有正常运行或配置不兼容。官方排障文档给出的检查顺序，正好把规则放在最后一步。

## 官方建议的检查顺序

1. 当前激活的是哪份配置；
2. 核心是否在运行；
3. 日志里的**第一条**错误是什么（后面的报错常常是它引起的）；
4. 配置与所选核心是否兼容；
5. 以上都正常后，再查节点、模式、连接和规则。

## 规则语法以所选核心为准

如果选择的是 Mihomo 核心，规则写法见 Mihomo 文档；换成其他核心时，有些 Mihomo 专有的规则类型（例如 `DOMAIN-WILDCARD`、`SUB-RULE`）不一定被支持。换核心后规则表现变化，先回到第 4 步检查兼容性。

## 配置类型与修改位置

官方文档支持 Remote、Local、Linked file 三类配置。Remote 订阅更新时会重新下载；想长期保留的规则，放在你自己维护的 Local 或 Linked file 配置里，修改前先备份原文件。

## 查看命中情况的日志级别

Mihomo 的 `log-level` 可选 `silent`、`error`、`warning`、`info`、`debug`。排查规则时临时调到 `info` 或 `debug`，看完再调回，`debug` 输出量很大。

公开求助时，官方文档提醒不要贴出完整订阅链接。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [对照：Clash Verge Rev 的扩展执行顺序](Clash-Verge-Rev)
- [同类桌面客户端：Sparkle](Sparkle)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Clash Nyanpasu 项目仓库](https://github.com/libnyanpasu/clash-nyanpasu)
- [Clash Nyanpasu Releases](https://github.com/libnyanpasu/clash-nyanpasu/releases)
- [Clash Nyanpasu 官方文档](https://nyanpasu.org)
- [Clash Nyanpasu 安装文档](https://nyanpasu.org/tutorial/install)
- [Clash Nyanpasu 配置与订阅文档](https://nyanpasu.org/tutorial/profiles-and-subscriptions/)
- [Clash Nyanpasu 故障排查文档](https://nyanpasu.org/tutorial/troubleshooting/)
- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [clashnyanpasu.org：下载页](https://clashnyanpasu.org/clash-nyanpasu-download/)
- [clashnyanpasu.org：首页](https://clashnyanpasu.org/?utm_source=github&utm_medium=clashrules)
