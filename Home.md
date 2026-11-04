# Clash Verge Rev 规则怎么选改法

规则写得再漂亮，客户端连不上也白搭。本页默认你已经能用维护中的客户端上网，只是想动 `rules` / `rule-providers` / 分流；还没连通的，先回客户端页把订阅跑绿。

## 推荐底座（还在更新）

- 桌面改规则最省事：[[Clash-Verge-Rev|Clash Verge Rev]]（支持订阅覆写，不用每天手改远端 YAML）  
- 跨端：[[FlClash|FlClash]]  
- 安卓：[[Clash-Meta-For-Android|Clash Meta for Android]]  
- Mac 菜单栏：[[ClashX-Meta|ClashX Meta]]  
- 其它客户端：[[Bettbox|Bettbox]] · [[Clash-Nyanpasu|Clash Nyanpasu]] · [[Sparkle|Sparkle]] · [[Clash-Mi|Clash Mi]] · [[Karing|Karing]] · [[Surfboard|Surfboard]] · [[v2rayN|v2rayN]] · [[v2rayNG|v2rayNG]] · [[V2rayU|V2rayU]]

停更客户端不要拿来当规则实验室：[[Clash-for-Windows|Clash for Windows]] · [[Clash-Verge|Clash Verge]] · [[Clash-for-Android|Clash for Android]] · [[ClashX|ClashX]] —— 内核旧，规则字段都可能对不上。

## 改规则前的最小检查清单

1. 当前用的是 **Mihomo（Clash Meta）** 兼容客户端，而不是多年未更的旧 Clash 核心。  
2. 你改的是「本地覆写」还是「机场原始订阅」——改原始文件，下次订阅一更新就会被盖掉。  
3. `RULE-SET` / `rule-providers` 的 URL 本身能打开；规则集 404 时，表现常常是「全部走 PROXY」或「全部 DIRECT」，不一定报错。  
4. 先用少量规则验证（例如一条 DOMAIN-SUFFIX），再上大全套。

## 常见误区

- **把「全局」当银弹**：全局能救命，也会把国内流量白白送出去，延迟和流量一起涨。  
- **规则越多越快**：匹配有成本；冗余规则集拖更新、拖启动。  
- **客户端绿 = 规则生效**：有的客户端需要手动「重载配置」；改完不重载等于没改。

细节点击各客户端页的设置/覆写小节：[[Bettbox|Bettbox]] · [[Clash-Meta-For-Android|Clash Meta for Android]] · [[Clash-Mi|Clash Mi]] · [[Clash-Nyanpasu|Clash Nyanpasu]] · [[Clash-Verge-Rev|Clash Verge Rev]] · [[Clash-Verge|Clash Verge]] · [[Clash-for-Android|Clash for Android]] · [[Clash-for-Windows|Clash for Windows]] · [[ClashX-Meta|ClashX Meta]] · [[ClashX|ClashX]] · [[FlClash|FlClash]] · [[Karing|Karing]] · [[Sparkle|Sparkle]] · [[Surfboard|Surfboard]] · [[V2rayU|V2rayU]] · [[v2rayN|v2rayN]] · [[v2rayNG|v2rayNG]]

## 订阅可以先从这些瞅瞅

| 名字 | 一句话 | 入口 |
|---|---|---|
| 扬帆云 | 年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。 | [打开](https://clashrules-github.affout.com/yangfanyun/) |
| 疾风云 | 年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。 | [打开](https://clashrules-github.affout.com/jfcloud/) |
| 大哥云 | 年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。 | [打开](https://clashrules-github.affout.com/dageyun/) |
| 龙猫云 | 年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。 | [打开](https://clashrules-github.affout.com/totorocloud/) |
| 肥猫云 | 年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。 | [打开](https://clashrules-github.affout.com/fatcatcloud/) |
