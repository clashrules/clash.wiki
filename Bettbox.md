# Bettbox 规则修改：Mihomo 语法与日志反馈

<img alt="Bettbox 规则配置说明题图" src="https://github.com/user-attachments/assets/54bc6f72-c396-4c45-a48e-d0613dccb8dd" />

Bettbox 使用 Mihomo 内核，规则写法遵循 Mihomo 文档。项目 README 没有单独说明覆写入口，本页只写能确认的部分。

## 规则写在哪里

- 订阅原文：服务方下发，更新后会被覆盖；
- 本地配置：你自己维护的 YAML，规则改在这里最可控。

在本地配置里引用规则集的写法：

```yaml
rule-providers:
  my-proxy:
    type: http
    behavior: classical
    format: yaml
    url: "https://example.com/proxy.yaml"
    interval: 86400
    path: ./ruleset/my-proxy.yaml
rules:
  - RULE-SET,my-proxy,PROXY
  - MATCH,DIRECT
```

Mihomo 文档说明，`path` 出于安全原因只能放在内核的工作目录（HomeDir）里，写到别处的路径会被拒绝。

## 规则不生效时

1. 打开日志，看规则集是否下载成功、有没有语法报错；
2. 确认 `RULE-SET` 引用的名字与 `rule-providers` 下的名字一致；
3. README 的常见问题建议反馈问题时附上日志。

多协议支持不等于能读取任意格式的规则；规则集的 `behavior` 和 `format` 必须与文件实际内容一致。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [FlClash 的自定义规则与版本差异](FlClash)
- [有扩展脚本的 Clash Verge Rev](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [Bettbox 项目仓库](https://github.com/appshubcc/Bettbox)
- [Bettbox Releases](https://github.com/appshubcc/Bettbox/releases)
- [Bettbox 官方 README](https://github.com/appshubcc/Bettbox/blob/main/README.md)
- [Mihomo 文档：路由规则](https://wiki.metacubex.one/config/rules/)
- [Mihomo 文档：规则集合 rule-providers](https://wiki.metacubex.one/config/rule-providers/)

第三方站点（非项目官方）：

- [getbettbox.org：下载页](https://getbettbox.org/bettbox-download/)
- [getbettbox.org：首页](https://getbettbox.org/?utm_source=github&utm_medium=clashrules)
