# Clash for Windows 的规则配置：导出后在 Mihomo 客户端里验证

<img alt="Clash for Windows 规则配置说明题图" src="https://github.com/user-attachments/assets/fe0e195c-9066-40c3-b1d0-93bf59213465" />

Clash for Windows 的原发布仓库在 2026-11-06 核对时返回 404，无法确认它内置的核心版本。因此不建议在它上面试验新的规则写法：一条规则在它上面不生效，你很难判断是写错了，还是核心不支持。

## 把现有规则带走

1. 在 Profiles 里找到正在使用的配置，复制订阅链接；本地配置或你改过的部分另存为文件。
2. 如果你在 Clash for Windows 里用过它自带的配置预处理功能，把相关内容也另存一份。
3. 在 Clash Verge Rev 中导入订阅，再把你的规则按 Clash Verge Rev 的扩展脚本方式加回去。

## 搬过去后先核对

- 规则顺序是否与原来一致（从上到下匹配，命中即止）；
- 规则里引用的策略组名称在新订阅里是否仍然存在；
- 使用了 `RULE-SET` 的规则，对应的 `rule-providers` 是否一起搬了过去，`behavior` 是否与文件内容一致。

以下截图为 Clash for Windows 的历史界面。

![Clash for Windows 1](https://github.com/user-attachments/assets/fe0e195c-9066-40c3-b1d0-93bf59213465)

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [在 Clash Verge Rev 里用扩展脚本加回规则](Clash-Verge-Rev)
- [原 Clash Verge 的 Merge/Script 迁移](Clash-Verge)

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

- [clashforwindows.org：标注为“GitHub 下载”的页面（实际不在 github.com）](https://clashforwindows.org/clash-for-windows-github/)
- [clashforwindows.org：下载页](https://clashforwindows.org/clash-for-windows-download/)
- [clashforwindows.org：首页](https://clashforwindows.org/?utm_source=github&utm_medium=clashrules)
