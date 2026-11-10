# Sparkle 覆写与内核切换：改规则前要确认的两件事

<img alt="Sparkle 规则配置说明题图" src="https://github.com/user-attachments/assets/742d8aac-812e-4979-bbbb-b5626598b911" />

Sparkle 是 Mihomo 的图形客户端，README 列出了覆写、内核切换、WebDAV 和 Sub-Store 等功能。改规则时有两件事先确认：你的修改是否放在覆写里，以及当前用的是哪个内核。

## 1. 修改放在覆写里

直接修改订阅原文的内容，会在下次更新订阅时丢失。Sparkle 提供覆写功能，把你自己的规则放在覆写中，订阅更新后仍会叠加上去。覆写的具体合并方式以项目说明为准；如果你的覆写里写了完整的 `rules:` 列表，先确认它是“追加”还是“替换”，否则可能把订阅原有规则整份换掉。

## 2. 当前内核

README 提到可以切换内核。不同内核版本对规则类型的支持可能不同，换内核后规则表现变化，先查日志里有没有不认识的规则类型报错。

## 一个最小的验证方法

不要一次加一整套规则。先加一条容易验证的：

```yaml
- DOMAIN-SUFFIX,example.com,DIRECT
```

访问对应网站，在连接或日志里确认它命中了这条规则，再逐步加其他规则。规则从上到下匹配，命中即停止，新规则要放在 `MATCH` 之前，并放在会先匹配到同一域名的宽泛规则之前。

## Sub-Store 不是规则编辑器

Sub-Store 用于管理和转换订阅，节点从哪里来由它处理；规则顺序、策略组仍要在配置或覆写里确认。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [对照：Clash Verge Rev 扩展配置的整体替换规则](Clash-Verge-Rev)
- [另一款桌面客户端的排错顺序](Clash-Nyanpasu)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Sparkle 项目仓库](https://github.com/xishang0128/sparkle)
- [Sparkle Releases](https://github.com/xishang0128/sparkle/releases)
- [Sparkle README](https://github.com/xishang0128/sparkle/blob/master/README.md)
- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [getsparkle.org：下载页](https://getsparkle.org/sparkle-download/)
- [getsparkle.org：首页](https://getsparkle.org/?utm_source=github&utm_medium=clashrules)
