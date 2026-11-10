# ClashX 配置文件里的规则迁到 ClashX Meta

<img alt="ClashX 规则配置说明题图" src="https://github.com/user-attachments/assets/5a9be3a4-478e-4379-9b82-5836c9e5541f" />

ClashX 的原仓库在 2026-11-06 核对时返回 404。按 [ClashX 原 README](https://github.com/MetaCubeX/ClashX.Meta/blob/master/README.md)，ClashX 的默认配置目录是 `~/.config/clash/`；ClashX Meta 的默认目录则是 `~/.config/clash.meta/`。规则就在 YAML 文件里，迁移时把文件复制到新目录即可，但要换成 Mihomo 的规则语法来核对。

## 迁移步骤

1. 复制 `~/.config/clash/` 整个目录作为备份；
2. 安装 ClashX Meta，把配置文件放回同一目录，在菜单中选中；
3. 如果加载报错，查看日志里第一条错误所指的行；
4. 旧文件里的规则类型在 Mihomo 中一般仍可使用，但规则集、策略组名称要逐条确认。

## 借机整理规则

迁移时可以顺便把冗长的规则列表改成 `rule-providers` 引用，配置文件会更短。注意 `format: mrs` 只适用于 `behavior` 为 `domain` 或 `ipcidr` 的规则集。

以下截图为 ClashX 的历史界面。

![ClashX 1](https://github.com/user-attachments/assets/5a9be3a4-478e-4379-9b82-5836c9e5541f)

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [ClashX Meta 直接编辑 config.yaml](ClashX-Meta)
- [Mac 上的图形化扩展：Clash Verge Rev](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [clashx.org：标注为“GitHub 下载”的页面（实际不在 github.com）](https://clashx.org/clashx-github/)
- [clashx.org：下载页](https://clashx.org/clashx-download/)
- [clashx.org：首页](https://clashx.org/?utm_source=github&utm_medium=clashrules)
