# FlClash 自定义规则与覆写：修改入口、版本差异与命中检查

<img alt="FlClash 规则配置说明题图" src="https://github.com/user-attachments/assets/81c6afc3-bb4a-4e98-8fef-97b16f5ce2a3" />

FlClash 基于 Mihomo（原 Clash Meta）内核，规则语法与 Mihomo 文档一致。项目 README 写明配置支持内置编辑器、覆写脚本，以及自定义规则、代理和代理组。

## 改规则前先分清两份东西

- **订阅原文**：服务方下发，更新订阅时会被重新下载；
- **你的修改**：放在 FlClash 提供的覆写或自定义规则入口里，而不是直接改订阅原文。

注意版本差异：FlClash 官网更新日志在 0.9.0（2026-10-14）的“破坏性变更”里写明，自定义覆写（custom overwrites）已移除，需要改建为“自定义配置”（custom profiles）。README 仍列有“覆写脚本”；它与更新日志里移除的 custom overwrites 是否为同一功能，本次没有在官方文档中找到明确说明。网上 0.9.0 之前的教程菜单路径对不上时，以官网更新日志和你所用版本的界面为准；从旧版升级前，先把旧覆写内容复制另存。

## 写一条规则时要满足的语法

Mihomo 的规则格式是“类型,匹配内容,策略”，按从上到下的顺序匹配，命中第一条就停止：

```yaml
- DOMAIN-SUFFIX,example.com,DIRECT
- GEOIP,CN,DIRECT
- MATCH,PROXY
```

`DOMAIN-SUFFIX,example.com` 匹配 `example.com` 和 `www.example.com`，但不匹配 `content-example.com`。`MATCH` 匹配所有请求，应放在最后。策略名要与配置里实际存在的策略组名称一致。

## 怎样确认规则生效

README 写明 FlClash 有连接、请求、DNS 查询和日志的实时视图。改完后访问目标网站，在连接或请求视图里看这条连接走了哪条规则、哪个策略，比只看“能不能打开网页”更可靠。

## Android 上的额外选择

FlClash 的 Android 版有分应用代理。只想让某些应用绕过代理时，用分应用代理比写一长串进程规则更直接。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [对照：Clash Verge Rev 扩展脚本的规则前置](Clash-Verge-Rev)
- [Android 上的 Clash Meta for Android](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [FlClash 项目仓库](https://github.com/chen08209/FlClash)
- [FlClash Releases](https://github.com/chen08209/FlClash/releases)
- [FlClash 官方网站（项目 GitHub Pages）](https://chen08209.github.io/FlClash)
- [FlClash README](https://github.com/chen08209/FlClash/blob/main/README.md)
- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [getflclash.org：下载页](https://getflclash.org/flclash-download/)
- [getflclash.org：首页](https://getflclash.org/?utm_source=github&utm_medium=clashrules)
