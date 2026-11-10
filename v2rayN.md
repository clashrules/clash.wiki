# v2rayN 的路由规则与系统代理：和 Clash 规则是两套体系

<img alt="v2rayN 规则配置说明题图" src="https://github.com/user-attachments/assets/a22d0bb2-5261-459a-8e38-ef81119f18f9" />

v2rayN 的分流由它自己的路由设置管理，不使用 Clash 的 `rules:` 列表。官方 Wiki 有专门一页说明系统代理和路由的关系，这是理解 v2rayN 分流的起点。

## 两层设置

官方 Wiki 把它们分开说明：

1. **系统代理**：决定哪些程序把流量交给 v2rayN；
2. **核心路由**：决定交过来的流量走代理、直连还是拦截。

因此，“某个程序不走代理”可能是它没有使用系统代理（第一层），而不是路由规则写错（第二层）。

## 不要把 Clash 规则粘进来

v2rayN 的发布包里带有 Xray、sing-box 和部分 mihomo 核心，但订阅说明写明它的订阅是协议链接或内部格式。Clash 配置里的 `DOMAIN-SUFFIX,xxx,PROXY` 这类规则行不能直接作为 v2rayN 的路由规则使用，需要按 v2rayN 路由设置的格式重新填写。

## 改了路由后出错

官方 FAQ 说明，“运行 core 失败”需要打开 Debug 日志查看原因，可能是配置、核心不支持或端口问题。修改路由前先记下原设置，出错时恢复原设置再逐条排查。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [Android 端的 v2rayNG 路由](v2rayNG)
- [使用 Clash 规则的桌面客户端：Clash Verge Rev](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [v2rayN 项目仓库](https://github.com/2dust/v2rayN)
- [v2rayN Releases](https://github.com/2dust/v2rayN/releases)
- [v2rayN 官方 Wiki](https://github.com/2dust/v2rayN/wiki)
- [v2rayN 发布包说明](https://github.com/2dust/v2rayN/wiki/Release-files-introduction)
- [v2rayN 订阅说明](https://github.com/2dust/v2rayN/wiki/Description-of-subscription)
- [v2rayN 系统代理与路由说明](https://github.com/2dust/v2rayN/wiki/Description-of-system-proxy-routing)
- [v2rayN FAQ](https://github.com/2dust/v2rayN/wiki/Faq)

第三方站点（非项目官方）：

- [v2rayn.org：下载页](https://v2rayn.org/v2rayn-download/)
- [v2rayn.org：首页](https://v2rayn.org/?utm_source=github&utm_medium=clashrules)
