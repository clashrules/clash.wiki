# V2rayU 分流设置：先确认版本与内核

<img alt="V2rayU 规则配置说明题图" src="https://github.com/user-attachments/assets/efae1f6a-7b95-423b-8ab0-2442136d6b4c" />

V2rayU 不使用 Clash 规则格式。它的较新版本（v5.4.0 发布说明）加入了 sing-box 连接视图和 TUN，与旧 README 描述的功能差别很大，所以改分流设置之前先确认你用的是哪一代。

## 版本决定能看到什么

- v5.4.0（发布说明所列）：概览、连接和日志页面，以及 Core/TUN/App 分类日志，可以在连接视图里看流量去向；
- 更早版本：README 里写的是菜单中的日志入口。

## `clash://` 导入不等于支持 Clash 规则

v5.4.0 支持 `clash://` 一键导入确认，这表示它能接收这种链接。Clash 配置里的规则能否被识别和使用，取决于该版本的实现，不能假定 Clash 配置中的规则会原样生效。需要精细的 Clash 规则时，在 Mac 上改用 ClashX Meta 或 Clash Verge Rev。

## 改坏了怎么办

v5.4.0 发布说明提到 ZIP 备份，修改前先备份一份。旧教程里删除偏好文件、全局关闭 Gatekeeper 之类的做法，不要当作回退手段。

## 接下来看

- [返回规则配置与分流排错首页](Home)
- [Mac 上用 Clash 规则：ClashX Meta](ClashX-Meta)
- [同类路由体系：v2rayN](v2rayN)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashrules-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashrules-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashrules-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashrules-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashrules-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据的官方资料

- [V2rayU 项目仓库](https://github.com/yanue/V2rayU)
- [V2rayU Releases](https://github.com/yanue/V2rayU/releases)
- [V2rayU README](https://github.com/yanue/V2rayU/blob/master/README.md)

第三方站点（非项目官方）：

- [v2rayu.org：下载页](https://v2rayu.org/v2rayu-download/)
- [v2rayu.org：首页](https://v2rayu.org/?utm_source=github&utm_medium=clashrules)
