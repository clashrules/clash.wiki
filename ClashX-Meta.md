# ClashX Meta 直接编辑 config.yaml 改规则

<img alt="ClashX Meta 规则配置说明题图" src="https://github.com/user-attachments/assets/a629be7d-47bc-4751-b465-1750b79cd2ac" />

ClashX Meta 是 macOS 菜单栏客户端，没有图形化的规则编辑器。它的好处是配置就是一个普通 YAML 文件，可以直接用文本编辑器修改。

## 文件在哪

README 说明默认配置文件是 `~/.config/clash.meta/config.yaml`，在菜单的 Config 项里可以切换配置。

## 修改前先复制一份

```bash
cp ~/.config/clash.meta/config.yaml ~/.config/clash.meta/config.backup.yaml
```

改坏了就把备份复制回来，在菜单里重新加载配置。

## 远程配置的修改会被更新覆盖

如果当前配置是通过订阅链接添加的远程配置，手动修改会在下次更新时丢失。需要长期保留时，另建一份本地配置：

1. 把规则写在本地配置里；
2. 节点部分改为引用服务方提供的节点列表（`proxy-providers`），前提是服务方提供这种地址。

## 规则顺序

规则从上到下匹配，命中第一条就停止。把例外放在前面、宽泛的放在后面，最后一条是 `MATCH`：

```yaml
rules:
  - DOMAIN-SUFFIX,example.com,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

IP 类规则会触发 DNS 解析；不希望为匹配而解析域名时，可以在 IP 类规则后加 `no-resolve`。Mihomo 文档注明，如果更早的规则已经触发了解析，带 `no-resolve` 的 IP 规则仍会按解析结果匹配。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [从 ClashX 迁移配置文件](ClashX)
- [需要图形化扩展时：Clash Verge Rev](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [ClashX Meta 项目仓库](https://github.com/MetaCubeX/ClashX.Meta)
- [ClashX Meta Releases](https://github.com/MetaCubeX/ClashX.Meta/releases)
- [ClashX Meta README](https://github.com/MetaCubeX/ClashX.Meta/blob/master/README.md)
- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [clashxmeta.org：下载页](https://clashxmeta.org/clashx-meta-download/)
- [clashxmeta.org：首页](https://clashxmeta.org/?utm_source=github&utm_medium=clashrules)
