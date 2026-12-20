# 真双 ISP 住宅家宽验真与防送中指南

> 官网完整原文：[挑真家宽 6 条硬规则](https://cateacc.github.io/posts/residential-isp-check/) | [`/24` 连坐送中与 SOCKS5 避坑](https://cateacc.github.io/posts/ip-send-to-china-and-socks5-trap/)

## 一、大厂真用什么库？别再迷信中文站“纯净度”

Cloudflare、Google、Meta、TikTok、Stripe、PayPal 这些平台压根不看国内中文检测站（ping0 / ippure）。它们真正依赖的是：**MaxMind**、**IP2Location**、**自建 BGP/RPKI 数据**、**RIPE Atlas / RouteViews**、**ASN 历史声誉**、**终端 GPS/Wi-Fi 定位校验**以及实打实的 **Abuse 滥用记录与欺诈分**。

国外主流库都没有“纯净度 98%”这种自造百分比——**IP 纯净度是营销伪概念，滥用记录和欺诈分才是真的**。

### 真实名场面：中文“纯净度”网站是怎么把五角大楼查成 VPN 的？

Cloudflare、Google、Meta、TikTok、Stripe、PayPal 用的是 MaxMind、IP2Location、自建 BGP/RPKI、RIPE Atlas、RouteViews……而我只相信中文小站看一眼纯净度分数并奉为圭臬。

我的评价是：*“IP2Location 的数据不对，我打算去 ping0 看看是不是家宽”*、*“不看 IPinfo / IP2Location，细品 ping0.cc 和 ippure”* 就很……你们懂吧、*“不是 ping0 显示的 Cogent 住宅家宽我不要”*。看真实实测：

- **美国国防部 `11.0.0.0/8`（`AS749 DoD`）**：在 `IPFinal` 首次查询给 **97 分 · 显然是本地居民区**；多查几次后，11 项国际黑名单全绿干净，分数却掉成 **78 分**，标出「代理、VPN、滥用记录」，机器人直接提示 Claude / OpenAI 可能风控（命中代理 / VPN / Tor）——照这算法，过两天特朗普兄弟都得找它买个“纯净静态美国家宽”。

![IPFinal 首次查询 11.0.0.0 给出 97 分](https://cateacc.github.io/img/dod-97.webp)

![IPFinal 机器人复查 11.0.0.0 跌至 78 分并提示 Claude 风控](https://cateacc.github.io/img/dod-bot-78.webp)

![IPFinal 网页端实测 11 项黑名单全绿却仍被标 VPN](https://cateacc.github.io/img/dod-78.webp)

- **全球一级骨干网 `AS174 Cogent`**：`IP2Location` 明确标为机房/IDC，中文站却拿免费库里的 `Fixed Line ISP` 硬译成“住宅宽带”凑投票，直接标成绿标「住宅宽带 82 分」，正好和市面上拿 Cogent/GTT 骨干网收割 TikTok 新手的商家一唱一和。
- **真实家庭宽带照样乱标**：澳门用户自家拉的 CTM 家庭宽带（`AS4609`），照样被标成 47% 企业网络与 26.6% 机器人流量。

## 二、挑真双 ISP 住宅家宽的 6 条硬规则

1. **先算成本账，远离几美元“独享 SOCKS5”**：真家宽有宽带月费、电费、硬件与人工，单月硬成本在 \$30–\$100+。廉价 SOCKS5 本质是一台机器切几百个端口的万人合租房，隔壁端口跑爬虫直接把同一出口 IP 干废，且明文协议极易被标记滥用。
2. **看 `asn.type` 与 `company.type` 双 `isp`**：用 `ipapi.is` 或 `IPinfo` 核对，美国真实家宽主流 ASN 为 **AT&T (`AS7018`)**、**Verizon (`AS701`)**、Comcast、Spectrum；台湾为 **中华电信 HiNet (`AS3462`)**。两项必须同时为 `isp` 且 `is_datacenter: false`。
3. **核对 IP2Location + RIR RDAP**：确认 IP2Location 非 `DCH`，ARIN/APNIC RDAP 注册主体为正规宽带运营商，打假 NTT / Cogent / GTT 等骨干网冒充家宽。
4. **看 DoH PTR 反向解析与 Scamalytics 滥用记录**：真宽带往往带规律接入 PTR（如 `*.lightspeed.*.sbcglobal.net`、`*.hinet-ip.hinet.net`），并在 `scamalytics.com` 确认无近期黑名单。
5. **避开热门 `/24` 连坐送中段**：一个 `/24` 网段就是一栋 254 户的居民楼，Google 和 Meta 会按整栋楼收集安卓/App 回传的 GPS 与 Wi-Fi 定位投票判地理位置；只要同段邻居开定位把楼投回中国，整栋楼 256 个 IP 一起送中（且 Meta 没有公开纠错表单，送中几乎拉不回来）。
6. **坚持「优化机房中转 + 真家宽隐身落地」**：IDC 机房扛晚高峰并发，家宽藏在后端走加密转发并默认封死 BT 与出站 `TCP 25`（防吃 DMCA 与垃圾邮件罚款）。

## 三、一键验真与现成方案

- Linux / VPS 端一键跑 6 大数据库原始字段：
  ```bash
  bash <(curl -fsSL https://raw.githubusercontent.com/CatEacc/vps-ip-check/main/check.sh) --ip
  ```
- 如果不想自己到处买机踩坑，可直接看我们自营的 [LooriHost 原生双 ISP 住宅家宽](https://cateacc.github.io/residential.html)（只做真可查的 **美国 AT&T / Verizon 与台湾 HiNet** + DMIT CN2 GIA 双线主备中转，购买前可私信 [@yuanshenSHBot](https://t.me/yuanshenSHBot) 看实时体检截图）。