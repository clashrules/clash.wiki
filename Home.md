# Clash Meta（Mihomo）规则配置与分流排错指南

本 Wiki 讲 Mihomo（原 Clash Meta）内核的规则怎么写、改在哪里、怎样确认命中、改坏了怎样回退。语法以 Mihomo 官方文档为准，客户端操作以各客户端的官方文档为准。前提是你的客户端已经能用服务方的原始订阅正常连接；还连不上的话，先解决连接问题，再动规则。

## 1. 规则怎么匹配

Mihomo 文档写明：规则**从上到下**依次匹配，命中第一条就停止，上面的规则优先级更高。每条规则的格式是“类型,匹配内容,策略”：

```yaml
rules:
  - DOMAIN-SUFFIX,example.com,DIRECT
  - DOMAIN-KEYWORD,example,PROXY
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

- `DOMAIN-SUFFIX,example.com` 匹配 `example.com`、`www.example.com`，不匹配 `content-example.com`；
- `MATCH` 匹配所有请求，放在最后作为兜底；
- 策略名（如 `PROXY`）必须与配置里实际存在的策略组或节点名称一致，包括中文和大小写；
- 文档还提到：请求为 UDP 而所选节点不支持 UDP 时，会继续向下匹配。

**写例外时**，把具体的规则放在宽泛规则之前。否则宽泛规则先命中，后面的例外永远不会生效。

## 2. 用规则集（rule-providers）代替长列表

```yaml
rule-providers:
  my-direct:
    type: http
    behavior: domain
    format: yaml
    url: "https://example.com/direct.yaml"
    path: ./ruleset/my-direct.yaml
    interval: 86400
rules:
  - RULE-SET,my-direct,DIRECT
  - MATCH,PROXY
```

按 Mihomo 文档核对这几项：

| 字段 | 要点 |
|---|---|
| `type` | `http`、`file` 或 `inline`；`http` 必须填 `url` |
| `behavior` | `domain`、`ipcidr` 或 `classical`，必须与规则集文件的实际内容一致 |
| `format` | `yaml`（默认）、`text` 或 `mrs`；`mrs` 只支持 `domain` / `ipcidr` |
| `interval` | 更新间隔，单位是秒 |
| `path` | 出于安全原因只能在内核工作目录内，写到别处会被拒绝 |

`RULE-SET` 后面的名字必须与 `rule-providers` 下的名字一致。

## 3. 改在哪里：别直接改订阅原文

服务方下发的订阅在每次更新时会重新下载，直接改它的内容会丢失。可以长期保留的位置：

- 客户端的覆写/扩展功能。例如 [Clash Verge Rev 的扩展配置与扩展脚本](Clash-Verge-Rev)：其官方文档写明，扩展配置里写出的 `rules` 列表会**整体替换**订阅规则；只想在前面加几条时，用订阅右键菜单的“编辑规则”或扩展脚本。
- 你自己维护的本地配置文件，例如 [ClashX Meta 直接编辑 config.yaml](ClashX-Meta)。

各客户端的覆写机制不同，同一段内容在不同客户端里可能是“追加”也可能是“替换”。在哪个客户端里改，就看哪个客户端的文档。

## 4. 确认规则是否命中

1. 改完后重新应用配置（有的客户端需要手动重载）；
2. 访问目标网站，在客户端的连接视图或日志里看这条连接命中的规则和策略；
3. 需要更多信息时，临时把日志级别调高。Mihomo 的 `log-level` 可选 `silent`、`error`、`warning`、`info`、`debug`，排查完调回 `info` 或更低。

有些客户端由应用设置接管日志级别等字段，在扩展或配置里改无效，需要去设置页改，例如 Clash Verge Rev。

## 5. 改坏了怎么回退

- 修改前，把要改的那份配置或扩展内容复制另存；
- 出错后先恢复到备份，确认连接恢复正常；
- 再一次只加一条规则，逐步定位是哪一条出问题。

规则集下载失败、规则语法错误、策略名不存在，日志里一般都会有记录。先看日志里的第一条错误，比凭现象猜更快。

## 各客户端的规则入口

| 客户端 | 规则体系 | 页面 |
|---|---|---|
| Clash Verge Rev | Mihomo；扩展配置 + 扩展脚本 | [扩展执行顺序与规则前置](Clash-Verge-Rev) |
| FlClash | Mihomo；0.9.0 起覆写机制有变化 | [自定义规则与版本差异](FlClash) |
| Clash Mi | Mihomo；三层覆写，iOS 有内存限制 | [覆写层级与 mrs 规则集](Clash-Mi) |
| Clash Nyanpasu | 取决于所选核心 | [先查核心，再查规则](Clash-Nyanpasu) |
| Clash Meta for Android | Mihomo；可按应用包名匹配 | [本地配置与包名规则](Clash-Meta-For-Android) |
| Karing | sing-box 分支，兼容部分 Clash 字段 | [哪些规则可能不被支持](Karing) |
| Surfboard | Surge 格式 | [与 Clash 规则的区别](Surfboard) |
| v2rayN / v2rayNG | 自有路由设置 | [系统代理与路由两层](v2rayN) |

从旧客户端迁移规则：[Clash Verge 的 Merge/Script](Clash-Verge)、[Clash for Windows](Clash-for-Windows)、[ClashX](ClashX)。

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 官方资料

- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)
- [Mihomo 文档：全局配置（运行模式、日志级别）](https://wiki.metacubex.one/config/general/)
- [Clash Verge Rev 文档：扩展配置与脚本](https://www.clashverge.dev/guide/extend.html)
- [Clash Verge Rev 文档：自定义脚本](https://www.clashverge.dev/guide/script.html)
