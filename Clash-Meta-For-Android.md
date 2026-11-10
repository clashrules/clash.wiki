# Clash Meta for Android 规则：在本地配置里修改并验证

<img alt="Clash Meta for Android 规则配置说明题图" src="https://github.com/user-attachments/assets/ebc007de-688a-4743-b7eb-73d34450d66e" />

Clash Meta for Android 使用 Mihomo 内核，规则写法和 Mihomo 文档一致。项目 README 没有详细说明应用内的覆写功能，所以本页只讲 README 能支撑的做法：通过你自己维护的配置文件修改规则。

## 为什么不直接改订阅

从 URL 导入的配置会在更新时重新下载，手动改动会被覆盖。需要长期保留的规则，有两条路：

1. 让服务方在订阅中提供你要的分流（适合通用需求）；
2. 自己维护一份完整的配置文件，规则写在里面，节点通过 `proxy-providers` 引用服务方的订阅（前提是服务方提供可用作 provider 的节点列表地址，它和完整客户端订阅不是一回事）。

## Android 上常用的规则类型

Mihomo 文档写明，`PROCESS-NAME` 在 Android 平台可以匹配**应用包名**。例如让某个应用直连：

```yaml
- PROCESS-NAME,com.example.app,DIRECT
```

包名可以在系统设置的应用信息里查到。这一类规则只对 Android 有意义，同一份配置拿到电脑上不会按包名生效。

## 规则集（rule-providers）在手机上的注意点

```yaml
rule-providers:
  my-direct:
    type: http
    behavior: domain
    format: yaml
    url: "https://example.com/direct.yaml"
    interval: 86400
rules:
  - RULE-SET,my-direct,DIRECT
  - MATCH,PROXY
```

`behavior` 必须与规则集文件的实际内容一致（`domain`、`ipcidr` 或 `classical`）；`interval` 单位是秒。手机上流量和后台时间都有限，更新间隔不必设得太短。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [Android 上带分应用代理的 FlClash](FlClash)
- [从 Clash for Android 迁移规则](Clash-for-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Clash Meta for Android 项目仓库](https://github.com/MetaCubeX/ClashMetaForAndroid)
- [Clash Meta for Android Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases)
- [Clash Meta for Android README](https://github.com/MetaCubeX/ClashMetaForAndroid/blob/main/README.md)
- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [clashmetaforandroid.org：下载页](https://clashmetaforandroid.org/clash-meta-for-android-download/)
- [clashmetaforandroid.org：首页](https://clashmetaforandroid.org/?utm_source=github&utm_medium=clashrules)
