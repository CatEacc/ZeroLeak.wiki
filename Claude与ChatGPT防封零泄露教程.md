# Claude 与 ChatGPT 防封零泄露教程（本地隔离 + 实拍体检 + 物理断网锁）

> 官网相关专栏：[6 个隐形漏流坑](https://cateacc.github.io/posts/claude-anti-ban/) · [Docker 双容器沙箱图文教程](https://cateacc.github.io/posts/claude-docker-sandbox-guide/) · [100 分在线防漏自检](https://cateacc.github.io/check.html)

很多人买了美国节点甚至真家宽，打开 Claude 或 ChatGPT 依然秒封，90% 的原因不是节点连不上，而是**本地环境把真实国内 IPv6、镜像源、时区或旧账号 Cookie 全泄露出去了**。

---

## 一、最容易触发秒封的 6 个隐形漏流坑

1. **IP 在美国，时区和浏览器语言却是 `Asia/Shanghai` + `zh-CN`**：风控系统一眼识破环境矛盾。
2. **光猫偷偷分了国内 IPv6 前缀（`240e / 2408 / 2409`）**：很多代理只接管了 IPv4，结果直连网站时直接把你的真实国内 IPv6 漏出去。
3. **WebRTC 与 DNS 泄露**：只开系统代理不开 TUN 时，网页可直接通过 WebRTC 探测本机真实网络接口；DNS 没做分流则直接走国内运营商 DNS 暴露查询。
4. **多账号共用同一个浏览器 Profile**：Cookie、LocalStorage、IndexedDB 串在一起，封一个号连坐全灭。
5. **CLI 工具（Claude Code / Codex CLI）不走系统代理或掉线回退直连**：代理软件重启闪断 1 秒，终端流量瞬间从国内宽带直连出去直接封号。
6. **在手机上挂家宽开着 GPS 刷 Google / Meta 系 App**：直接把整个 `/24` 网段投票送中（原理见 [真双 ISP 住宅家宽验真与防送中指南](https://github.com/CatEacc/ZeroLeak/wiki/%E7%9C%9F%E5%8F%8CISP%E4%BD%8F%E5%AE%85%E5%AE%B6%E5%AE%BD%E9%AA%8C%E7%9C%9F%E4%B8%8E%E9%98%B2%E9%80%81%E4%B8%AD%E6%8C%87%E5%8D%97)）。

---

## 二、第 1 步（先体检）：10 秒查出本机隐形漏流

在登录高价值 AI 账号前，先做这两项免费只读体检：

1. **浏览器在线体检**：在目标浏览器里打开 [CatEacc 100 分网络防泄漏在线自检](https://cateacc.github.io/check.html)，确认出口 IP、Claude 支持地区、WebRTC、DNS 与时区小时差全部绿灯。
2. **Windows 一行命令 6 步深度体检**（自动验 6 库出口 IP、扫光猫下发的国内 IPv6 前缀 `240e / 2408 / 2409`、扫本机国内开发镜像源 `npm / pip / uv` 并比对时区）：

```powershell
irm https://raw.githubusercontent.com/CatEacc/vps-ip-check/main/check.ps1 | iex
```

![Windows PowerShell 真机运行 check.ps1 v1.2.0 六步深度防漏体检实拍](https://raw.githubusercontent.com/CatEacc/vps-ip-check/main/docs/check_ps1_v120_real.png)

---

## 三、方案 A（90% 用户首选）：ZeroLeak 70KB 隔离工作台双击即用

如果你不想折腾 Docker + WSL，直接从 [ZeroLeak Releases](https://github.com/CatEacc/ZeroLeak/releases/latest) 下载 `ZeroLeak.exe`（仅 ~70KB，零依赖免安装），或用 PowerShell 一键下载到桌面：

```powershell
irm https://github.com/CatEacc/ZeroLeak/releases/latest/download/ZeroLeak.exe -OutFile "$HOME\Desktop\ZeroLeak.exe"
```

双击打开即可自动完成：
1. **双引擎家宽体检**：同时调用 `ip-api.com` + `ipapi.is` 交叉核验出口双 ISP 属性与纯净状态，确认环境健康再放行；
2. **原生 Chrome 独立 Profile 物理隔离**：保留真实硬件指纹（不触发魔改反检测浏览器风控），为每个账号创建独立数据目录，彻底隔离 Cookie 与缓存；
3. **环境强对齐 + 掉线拦截**：启动隔离窗口前自动对齐出口时区、语言并锁死 `WebRTC disable_non_proxied_udp`；检测到本地代理离线直接拦截，防止裸连。

---

## 四、方案 B（极致硬核 / Claude Max 专用）：Docker 双容器物理断网锁

如果你用的是顶配 Claude Max，或担心代理软件崩溃重启那 1~2 秒把国内 IP 漏出去，推荐进阶搭配 [`CatEacc/vps-ip-check`](https://github.com/CatEacc/vps-ip-check) 的 Docker 双容器物理断网锁沙箱（0 字节泄露）：

- 守门员容器内置最新版 Xray-core 与 `iptables OUTPUT DROP`，粘贴一条 `vless://` 节点链接即可 100% 纯全局走海外；
- 浏览器容器共享守门员网络且**没有任何直连默认网关**——外面电脑照常国内直连刷抖音用微信，沙箱里哪怕代理断线也半个字节不漏。

![双容器隔离沙箱真机实拍：本机浏览器打开 127.0.0.1:3000 即可进入纯净英文环境](https://raw.githubusercontent.com/CatEacc/vps-ip-check/main/docker/claude-sandbox/claude_sandbox_preview.png)

![真机实测：强行绕过代理直连被物理掐死（exit 28），国内探针同样只显示美国节点 IP](https://raw.githubusercontent.com/CatEacc/vps-ip-check/main/docker/claude-sandbox/images/step5_verify_zero_leak.png)

> 完整零基础图文安装步骤（含 Docker 装 D 盘、WSL 开启、中文汉化包与 30 秒一键启动）：[GitHub 双容器沙箱逐屏保姆教程](https://github.com/CatEacc/vps-ip-check/blob/main/docker/claude-sandbox/README.md) · [官网教程版](https://cateacc.github.io/posts/claude-docker-sandbox-guide/)

---

## 五、配套四端 AI 防漏分流规则直链

- **v2rayN / v2rayNG**：`https://raw.githubusercontent.com/CatEacc/vps-ip-check/main/rules/v2rayn_ai_antileak.json`
- **Shadowrocket（小火箭）**：`https://raw.githubusercontent.com/CatEacc/vps-ip-check/main/rules/shadowrocket_ai_antileak.conf`
- **Clash / Mihomo / FlClash / Clash Party**：`https://raw.githubusercontent.com/CatEacc/vps-ip-check/main/rules/mihomo_ai_antileak.yaml`
- **不想自己维护中转 + 住宅落地？** 可直接看自营 [LooriHost 原生双 ISP 住宅家宽](https://cateacc.github.io/residential.html)（美国 AT&T / Verizon & 台湾 HiNet + DMIT CN2 GIA 双线主备，合租/独享按需定制，实测与报价私信 Telegram 客服 [@yuanshenSHBot](https://t.me/yuanshenSHBot)）。
