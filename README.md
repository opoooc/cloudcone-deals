# CloudCone 低价 VPS 全系选购指南：圣诞大硬盘、SSD、SC2 与 Windows 怎么挑

 
CloudCone 是一家 2017 年成立的美国主机商，主打年付十几美元的低价 VPS，硬盘和流量给得比较大方，机房位于洛杉矶和圣路易斯，付款支持支付宝与 PayPal。目前圣诞促销仍在进行，年付 $14.24 起，续费同价。需要提前说明的是，今年该商家发生过一次较严重事故，因此更适合作为备用机、备份机或练手机，不建议承载重要数据。下面把圣诞特价、常规 SSD、按小时计费的 SC2 以及 Windows 套餐整理成一份速查汇总。

官网域名：cloudcone.com；活动入口：[CloudCone 促销页](https://lihi2.me/LMpLm)。

### 先看怎么选

| **使用场景** | **建议机型** | **年付价格** | **推荐理由** | **下单** |
| --- | --- | --- | --- | --- |
| 预算优先 | 圣诞大硬盘 1G | $14.24/年 | 55G 硬盘、4T 流量，跑探针和小站足够 | [购买](https://app.cloudcone.com/vps/562/create?token=xmas26-stor-vps-1&ref=10768) |
| 性价比、放备份 | 圣诞大硬盘 2G | $21.66/年 | 2核 2G，110G 硬盘，7T 流量，比同内存 SSD 款更便宜 | [购买](https://app.cloudcone.com/vps/563/create?token=xmas26-stor-vps-2&ref=10768) |
| 跑 Docker、多项目 | 圣诞大硬盘 4G | $40.88/年 | 6核 4G，220G 硬盘，10T 流量 | [购买](https://app.cloudcone.com/vps/564/create?token=xmas26-stor-vps-3&ref=10768) |
| 数据库、小文件读写多 | 圣诞 SSD 4G | $50.49/年 | 7核 4G，60G 纯 SSD | [购买](https://app.cloudcone.com/vps/559/create?token=xmas26-ssd-vps-3&ref=10768) |
| 需要 Windows 远程桌面 | WC2-1 | $17.48/月 | 2核 4G，自带 Windows 授权 | [购买](https://app.cloudcone.com/compute/1418/create-windows?ref=10768) |

一句话结论：预算优先看圣诞大硬盘款；需要纯 SSD 再追加预算；常规款在促销期性价比不高。下单前建议先通过 [CloudCone 官方活动页](https://lihi2.me/LMpLm) 核对实时库存与价格。

### 机房和测试 IP

| **机房** | **测试 IP** | **圣诞大硬盘** | **圣诞 SSD、常规 SSD** | **SC2、Windows** | **测速地址** |
| --- | --- | --- | --- | --- | --- |
| 洛杉矶 | 148.135.114.94 | 可选 | 可选 | 可选 | [lg-la](https://lg-la.us.cloudc.one/) |
| 圣路易斯 | 66.154.118.2 | - | 可选 | - | [lg-stl](https://lg-stl.us.cloudc.one/) |
| 弗吉尼亚 Reston | 66.154.126.2 | - | - | - | [lg-rstn](https://lg-rstn.us.cloudc.one/) |

国内访问建议选洛杉矶。圣路易斯位于美国中部，更适合面向美国用户的业务。弗吉尼亚机房是去年新开的，目前这些套餐暂时都选不到。

洛杉矶机房没有回国优化，线路情况大致如下，数据来自 2026 年 7 月的第三方公开评测：

| **运营商** | **回程线路** | **延迟** | **说明** |
| --- | --- | --- | --- |
| 电信 | NTT 转 163 | 约 158 到 173 ms | 三地整体较规整，高峰期可能拥堵 |
| 联通 | Cogent 或 NTT 转 4837 | 约 176 到 196 ms | 上海会绕香港 |
| 移动 | CMI | 深圳约 153 ms，上海约 183 ms，北京 240 ms 以上 | 深圳直连最好，北京会绕欧洲 |

---

### 圣诞特价大硬盘套餐，优先看这个

| **套餐** | **CPU** | **内存** | **硬盘** | **月流量** | **带宽** | **年付** | **折合每月** | **库存** | **下单** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 大硬盘 1G | 1核 | 1G | 55G | 4T | 1G | $14.24 | $1.19 | 有货 | [购买](https://app.cloudcone.com/vps/562/create?token=xmas26-stor-vps-1&ref=10768) |
| 大硬盘 2G | 2核 | 2G | 110G | 7T | 1G | $21.66 | $1.81 | 有货 | [购买](https://app.cloudcone.com/vps/563/create?token=xmas26-stor-vps-2&ref=10768) |
| 大硬盘 4G | 6核 | 4G | 220G | 10T | 1G | $40.88 | $3.41 | 有货 | [购买](https://app.cloudcone.com/vps/564/create?token=xmas26-stor-vps-3&ref=10768) |
| 大硬盘 8G | 10核 | 8G | 440G | 15T | 1G | $77.26 | $6.44 | 有货 | [购买](https://app.cloudcone.com/vps/565/create?token=xmas26-stor-vps-4&ref=10768) |

仅洛杉矶机房可选，每个账号每款限购 3 台。硬盘采用机械盘加 SSD 缓存，RAID-10，放文件和跑小站够用，小文件读写不如纯 SSD。

---

### 圣诞特价 SSD 套餐

| **套餐** | **CPU** | **内存** | **硬盘** | **月流量** | **带宽** | **洛杉矶年付** | **圣路易斯年付** | **限购** | **库存** | **下单** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SSD 1G | 2核 | 1G | 20G | 4T | 1G | $16.99 | $15.99 | 3 台 | 有货 | [购买](https://app.cloudcone.com/vps/557/create?token=xmas26-ssd-vps-1&ref=10768) |
| SSD 2G | 3核 | 2G | 30G | 7T | 1G | $29.99 | $28.99 | 3 台 | 有货 | [购买](https://app.cloudcone.com/vps/558/create?token=xmas26-ssd-vps-2&ref=10768) |
| SSD 4G | 7核 | 4G | 60G | 10T | 1G | $50.49 | $49.49 | 2 台 | 有货 | [购买](https://app.cloudcone.com/vps/559/create?token=xmas26-ssd-vps-3&ref=10768) |
| SSD 8G | 10核 | 8G | 150G | 15T | 1G | $104 | $103 | 2 台 | 有货 | [购买](https://app.cloudcone.com/vps/560/create?token=xmas26-ssd-vps-4&ref=10768) |
| SSD 16G | 12核 | 16G | 300G | 20T | 1G | $204 | $203 | 1 台 | 缺货 | [看补货](https://app.cloudcone.com/vps/561/create?token=xmas26-ssd-vps-5&ref=10768) |

硬盘为纯 SSD RAID-10。活动页上标注的 $15.99 是圣路易斯价格，下单页默认选择洛杉矶，每款会贵 $1。

去年万圣节还有一款更便宜的机型，洛杉矶 2核 2G、27G SSD、2T 流量，$13.49/年，目前缺货，可以留个链接[看补货](https://app.cloudcone.com/vps/435/create?token=halloween-25-fs-ssd-vps-2&ref=10768)。

---

### 常规 SSD 套餐

| **套餐** | **CPU** | **内存** | **硬盘** | **月流量** | **带宽** | **洛杉矶年付** | **圣路易斯年付** | **下单** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SSD VPS 1 | 2核 | 1G | 30G | 4T | 1G | $28 | $26 | [购买](https://app.cloudcone.com/vps/516/create?token=ssd-vps-1&ref=10768) |
| SSD VPS 2 | 4核 | 2G | 60G | 7T | 1G | $46 | $44 | [购买](https://app.cloudcone.com/vps/517/create?token=ssd-vps-2&ref=10768) |
| SSD VPS 3 | 6核 | 3G | 90G | 8.5T | 1G | $69 | $67 | [购买](https://app.cloudcone.com/vps/518/create?token=ssd-vps-3&ref=10768) |
| SSD VPS 4 | 8核 | 4G | 120G | 10T | 1G | $92 | $90 | [购买](https://app.cloudcone.com/vps/519/create?token=ssd-vps-4&ref=10768) |
| SSD VPS 5 | 12核 | 8G | 240G | 15T | 1G | $174 | $172 | [购买](https://app.cloudcone.com/vps/520/create?token=ssd-vps-5&ref=10768) |
| SSD VPS 6 | 14核 | 16G | 480G | 25T | 1G | $322 | $320 | [购买](https://app.cloudcone.com/vps/521/create?token=ssd-vps-6&ref=10768) |

全部有货，仅支持年付。SSD 容量比圣诞款更大，但价格也高出不少，下单时每增加 1 核约 $6/年。圣诞款仍在售时没必要考虑这一组；16G 内存圣诞款缺货，急用才看 SSD VPS 6。

---

### SC2 云服务器，按小时计费

| **套餐** | **CPU** | **内存** | **硬盘** | **月流量** | **带宽** | **每小时** | **每月** | **链接** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SC2 1G | 1核 | 1G | 20G | 3T | 1G | $0.00699 | $5.20 | [查看](https://app.cloudcone.com/compute/create?cpu=1&ram=1024&disk=20&ref=10768) |
| SC2 2G | 2核 | 2G | 40G | 3T | 1G | $0.01390 | $10.34 | [查看](https://app.cloudcone.com/compute/create?cpu=2&ram=2048&disk=40&ref=10768) |
| SC2 3G | 3核 | 3G | 60G | 3T | 1G | $0.01950 | $14.51 | [查看](https://app.cloudcone.com/compute/create?cpu=3&ram=3072&disk=60&ref=10768) |
| SC2 4G | 3核 | 4G | 80G | 3T | 1G | $0.02360 | $17.56 | [查看](https://app.cloudcone.com/compute/create?cpu=3&ram=4096&disk=80&ref=10768) |
| SC2 8G | 5核 | 8G | 160G | 3T | 1G | $0.04300 | $31.99 | [查看](https://app.cloudcone.com/compute/create?cpu=5&ram=8192&disk=160&ref=10768) |
| SC2 16G | 11核 | 16G | 320G | 3T | 1G | $0.08480 | $63.09 | [查看](https://app.cloudcone.com/compute/create?cpu=11&ram=16384&disk=320&ref=10768) |

仅洛杉矶机房，纯 SSD，按实际使用时长计费，可加快照和自动备份。官网活动页目前显示缺货，但下单页仍可打开，能否开通需登录后确认，不建议为了它提前充值大额余额。

---

### Windows 套餐

| **套餐** | **CPU** | **内存** | **硬盘** | **月流量** | **带宽** | **月付** | **下单** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WC2-1 | 2核 | 4G | 60G | 3T | 1G | $17.48 | [购买](https://app.cloudcone.com/compute/1418/create-windows?ref=10768) |
| WC2-2 | 2核 | 8G | 120G | 5T | 1G | $32.90 | [购买](https://app.cloudcone.com/compute/1419/create-windows?ref=10768) |
| WC2-3 | 4核 | 16G | 240G | 8T | 1G | $62.75 | [购买](https://app.cloudcone.com/compute/1420/create-windows?ref=10768) |
| WC2-4 | 8核 | 32G | 500G | 10T | 1G | $125.75 | [购买](https://app.cloudcone.com/compute/1421/create-windows?ref=10768) |

仅洛杉矶机房，系统可选 Windows Server 2016 和 2019，价格已包含授权。

表中编号、配置、价格与库存均取自官网，查询时间为 2026 年 12 月 30 日，实际以下单页显示为准。

---

### 优惠码

目前没有查到可用的 VPS 优惠码。黑五期间流传的 `PREBF26`，在圣诞大硬盘 1G 下单页测试后提示无效。特价款本身已是折后价，直接购买即可。

### 今年的事故，买之前要知道

| **时间** | **发生了什么** | **影响** |
| --- | --- | --- |
| 1 月 30 日到 2 月 11 日 | 第三方管理平台存在漏洞被入侵，洛杉矶部分 VPS 的硬盘被破坏 | 官方确认数据无法恢复，机器只能重装，补偿了一个月余额，之后两次续费各送两个月 |
| 7 月 7 日到 7 月 14 日 | 洛杉矶 VPS 整体搬迁到新机房 | 原计划 24 小时，实际第二天才恢复一半，14 日才宣布全部完成 |
| 9 月 1 日前 | 上游重新分配 IPv4 | 受影响的老机器需要更换 IP，新 IP 启用后旧 IP 只保留 48 小时 |

以上信息来自官方的[事故说明](https://app.cloudcone.com/incident-346624)、[状态页](https://status.cloudcone.com/)和帮助中心。官方表示客户资料和账单未受影响，状态页目前显示一切正常。但一年内折腾多次，稳定性确实需要打个问号。

### 网上实测参考

以下是第三方公开评测数据，并非本站实测：

| **机型** | **CPU** | **硬盘读写** | **网络表现** | **时间** |
| --- | --- | --- | --- | --- |
| 洛杉矶 1G SSD | E5-2697 v2 | 约 707 MB/s | 本地测速 900 Mbps 以上，回国是普通线路 | 2026-07 |
| 洛杉矶 4G SSD | E5-2697 v2 | 约 300 MB/s | 三网平均约 195 ms，晚高峰移动、联通丢包约 9% | 2026 年 |
| 洛杉矶 1G 大硬盘 | E5-2680 v2 | 4K 约 16 MB/s，大文件约 640 MB/s | 三网都是普通线路，搬机房之前测的 | 2025-04 |

CPU 是十来年前的老 E5，核心数给得多，但单核性能偏弱。流媒体解锁表现尚可，美区 Netflix、ChatGPT 都能用，Gemini 则因机器而异。

### 购买前注意

| **项目** | **说明** |
| --- | --- |
| 退款 | VPS 和特价款均不退款，也不能换款。开通 7 天内确认是商家技术问题，才可能退成账户余额 |
| 付款 | 先充值到账户余额再下单，支持支付宝、PayPal、信用卡，按订单金额充值即可 |
| 争议 | 条款写明，对付款发起争议会永久停掉所有服务，退单另收至少 $75，有问题先发工单 |
| 升级 | 圣诞特价款不能升级，配置需一次选够 |
| 换 IP | IP 在国内打不开可申请更换，$2 一次，每台 3 天最多一次 |
| IPv6 | 默认不开，在面板的 Networking 里点击一下，免费加 3 个 |
| 备份 | 年付 VPS 需自行做异地备份，今年的事故就是教训 |
| 到期 | 逾期可能不通知直接停机，记得提前续费 |
| 资源 | 不能长时间占满 CPU 和硬盘，带宽超过 500 Mbps 不要连续跑 2 小时以上 |
| 禁止用途 | BT 等 P2P 下载、端口扫描、群发邮件、盗版内容 |

### 总结

优势在于价格低、硬盘和流量给得大方，$21.66/年就能拿到 2G 内存和 110G 硬盘，续费同价，支付宝即可付款。建议优先考虑圣诞特价款：存东西选大硬盘，跑数据库选 SSD。缺点是没有回国优化、CPU 较老、不退款，今年还出现过用户数据丢失事故。适合当备用机、备份机和练手机，数据一定要在别处再存一份，重要业务不要放上去。拿不准线路的话，先测一下洛杉矶 IP 再下单。

官方活动入口：[CloudCone 官方活动页](https://lihi2.me/LMpLm)

 
