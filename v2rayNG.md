# v2rayNG 路由依赖的 geoip / geosite 文件

<img alt="v2rayNG 规则配置说明题图" src="https://github.com/user-attachments/assets/f677194b-802f-4803-86dc-4a129678666f" />

v2rayNG 是 Android 上的 Xray/v2fly 客户端，分流使用应用内的路由设置，而不是 Clash 规则。很多路由选项依赖 geoip、geosite 数据文件，文件缺失或过旧时，按国家或网站分类的规则就无法按预期匹配。

## 数据文件

README 说明了 geoip 和 geosite 文件的存放路径与更新方法。遇到以下情况时先更新数据文件：

- 新装应用后，按国家分流的规则不起作用；
- 某些网站本应直连却走了代理，或者相反。

## 规则格式

v2rayNG 路由规则的写法由应用和 Xray/v2fly 定义，与 Mihomo 的 `类型,内容,策略` 格式不同。不要把 Clash 配置里的规则行原样粘贴进来。“路由设置”里的“域名策略”可选 `AsIs`、`IPIfNonMatch`、`IPOnDemand`，也可以“导入预定义规则集”（[v2rayNG 源码中的界面文字](https://github.com/2dust/v2rayNG/blob/master/V2rayNG/app/src/main/res/values/arrays.xml)）；具体以你安装版本的应用内选项为准。

## 修改前后

1. 修改路由设置前，记下或截图原设置；
2. 一次只改一处，改完断开再重新连接测试；
3. 表现异常时恢复原设置。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [电脑端 v2rayN 的系统代理与路由](v2rayN)
- [使用 Mihomo 规则的 Android 客户端](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [v2rayNG 项目仓库](https://github.com/2dust/v2rayNG)
- [v2rayNG Releases](https://github.com/2dust/v2rayNG/releases)
- [v2rayNG 官方 Wiki](https://github.com/2dust/v2rayNG/wiki)
- [v2rayNG Android 发布包说明](https://github.com/2dust/v2rayNG/wiki/Release-files-introduction-for-Android)

第三方站点（非项目官方）：

- [v2rayng.org：下载页](https://v2rayng.org/v2rayng-download/)
