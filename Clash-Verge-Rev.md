# Clash Verge Rev 规则覆写：扩展配置、扩展脚本与规则前置

<img alt="Clash Verge Rev 规则配置说明题图" src="https://github.com/user-attachments/assets/cc8adee3-d319-4ff0-9764-3c870eb82798" />

在 Clash Verge Rev 里改规则，正确的位置是“扩展”，而不是直接改服务方下发的订阅文件：订阅一更新，直接改过的内容就会被覆盖。本页按 Clash Verge Rev 官方文档说明扩展的执行顺序、`rules` 为什么会被整体替换，以及怎样只在最前面加几条规则。

## 扩展按什么顺序生效

官方文档给出的执行链路：

```
订阅原文 → 应用设置 → 全局扩展配置 → 全局扩展脚本 → 订阅扩展配置 → 订阅扩展脚本 → 应用设置回写
```

- “扩展配置”是 YAML，用来覆写或合并字段；“扩展脚本”是 JavaScript，可以做更灵活的修改。v1.7.x 起，旧的 Merge 改名为扩展配置，Script 改名为扩展脚本。
- “全局”对所有订阅生效，“订阅”只对某一张配置卡片生效，后执行的会覆盖先执行的。
- 右键配置卡片，选择编辑扩展或脚本即可打开编辑器。

## 最容易踩的坑：在扩展配置里写 `rules`

文档写明：扩展配置里写出的列表字段（包括 `rules`）是**整体替换**。如果你在扩展配置里写：

```yaml
rules:
  - DOMAIN-SUFFIX,example.com,DIRECT
```

结果是订阅里原有的规则全部消失，只剩这一条。扩展配置在 v1.7.x 起也不再处理 `prepend-rules` 这类写法。

## 只在最前面加规则的两种做法

1. 订阅右键菜单的“编辑规则”，在 prepend 部分添加（官方文档说明前置/后置功能移到了这里）。
2. 用扩展脚本把新规则合并到原有规则前面（参照官方脚本文档的写法，另加了 `|| []` 以防订阅里没有 rules）：

```javascript
const prependRule = [
  "DOMAIN-SUFFIX,example.com,DIRECT",
];
function main(config) {
  config["rules"] = prependRule.concat(config["rules"] || []);
  return config;
}
```

规则最后一项写的是策略名，必须和你订阅里实际存在的策略组或节点名称完全一致（包括中文和大小写），写错时内核可能拒绝加载这份配置，日志里会有提示。v1.7.3 起 `main` 还能接收第二个参数 `profileName`，用来只对某个订阅生效。

## 扩展改不动的字段

文档列出一批由应用设置接管的字段，例如 `mode`、`log-level`、`mixed-port`、`allow-lan`、`tun.enable` 等：扩展里写了也会在链路末尾被丢弃，并在该扩展的日志里记录。改这些项请去设置页。v2.5.5 起，扩展配置里写出的 `dns` 子字段和 `hosts` 也是整体替换。

## 改坏了怎么回退

1. 清空或禁用刚改的那份扩展配置/扩展脚本，保存；
2. 重新应用配置，确认恢复正常；
3. 再一次只加一条规则，逐步排查。

修改前把扩展里的原内容复制一份另存，回退时直接粘回去。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [原 Clash Verge 的 Merge/Script 迁移](Clash-Verge)
- [FlClash 的自定义规则与版本差异](FlClash)
- [Sparkle 的覆写入口](Sparkle)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Clash Verge Rev 项目仓库](https://github.com/clash-verge-rev/clash-verge-rev)
- [Clash Verge Rev Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)
- [Clash Verge Rev 官方文档](https://www.clashverge.dev/)
- [Clash Verge Rev 快速入门](https://www.clashverge.dev/guide/quickstart.html)
- [Clash Verge Rev 订阅导入文档](https://www.clashverge.dev/guide/profile.html)
- [Clash Verge Rev Windows 常见问题](https://clash-verge-rev.github.io/faq/windows.html)
- [Clash Verge Rev 文档：扩展配置与脚本](https://www.clashverge.dev/guide/extend.html)
- [Clash Verge Rev 文档：自定义脚本](https://www.clashverge.dev/guide/script.html)
- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [clashvergerev.org：下载页](https://clashvergerev.org/clash-verge-rev-download/)
- [clashvergerev.org：首页](https://clashvergerev.org/?utm_source=github&utm_medium=clashrules)
