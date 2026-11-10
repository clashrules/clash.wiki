# Clash Verge 的 Merge 与 Script：迁移到 Clash Verge Rev 时规则怎么改

<img alt="Clash Verge 规则配置说明题图" src="https://github.com/user-attachments/assets/262cbedc-e289-4f65-b8ed-54465e46f24e" />

Clash Verge 的原仓库已归档（2023-11-03）。原使用指南把增强配置分为 Merge 和 Script，并说明了它们的启用顺序。迁到 Clash Verge Rev 时，这两类内容不能原样照搬。

## 名称和行为的变化

| 原 Clash Verge | Clash Verge Rev（v1.7.x 起） | 迁移时要注意 |
|---|---|---|
| Merge | 扩展配置 | 不再处理 `prepend-rules` / `append-rules`；写出的 `rules` 列表会整体替换订阅规则 |
| Script | 扩展脚本 | 仍是 JavaScript 的 `main(config)`，旧脚本多数可以参考，但要逐个测试 |

## 迁移步骤

1. 在原 Clash Verge 里打开每份 Merge 和 Script，把内容复制另存；
2. Merge 里如果只有普通字段覆写（例如 DNS、`tcp-concurrent`），可以放进 Clash Verge Rev 的扩展配置；
3. Merge 里有 `prepend-rules` 的，改成扩展脚本（`prependRule.concat(config.rules)`）或用订阅右键菜单的“编辑规则”；
4. 每迁一份就应用一次，确认没问题再迁下一份。

以下截图为旧版 Clash Verge 界面，可用于找到 Merge/Script 的位置。

![Clash Verge 1](https://github.com/user-attachments/assets/262cbedc-e289-4f65-b8ed-54465e46f24e)

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [Clash Verge Rev 扩展配置与扩展脚本详解](Clash-Verge-Rev)
- [Clash for Windows 规则迁移](Clash-for-Windows)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Clash Verge 原项目仓库（已归档）](https://github.com/zzzgydi/clash-verge)
- [Clash Verge 原 Releases](https://github.com/zzzgydi/clash-verge/releases)
- [Clash Verge 原使用指南](https://github.com/zzzgydi/clash-verge/wiki/%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)
- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [clashverge.org：标注为“GitHub 下载”的页面（实际不在 github.com）](https://clashverge.org/clash-verge-github/)
- [clashverge.org：下载页](https://clashverge.org/clash-verge-download/)
- [clashverge.org：首页](https://clashverge.org/?utm_source=github&utm_medium=clashrules)
