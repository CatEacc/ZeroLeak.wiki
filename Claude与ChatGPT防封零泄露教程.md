# Claude 与 ChatGPT 防封零泄露教程（本地隔离 + 物理断网锁）

> 官网相关专栏：[6 个隐形漏流坑](https://cateacc.github.io/posts/claude-anti-ban/) | [Docker 双容器沙箱图文教程](https://cateacc.github.io/posts/claude-docker-sandbox-guide/)

很多人买了美国节点，打开 Claude 或 ChatGPT 依然秒封，原因通常不是节点连不上，而是**本地环境把真实地区和历史账号全泄露出去了**。

## 一、最容易触发秒封的 6 个隐形漏流坑

1. **IP 在美国，时区和浏览器语言却是 `Asia/Shanghai` + `zh-CN`**：风控系统一眼识破环境矛盾。
2. **WebRTC 泄露真实局域网/公网 IP**：只开系统代理不开 TUN 时，网页可直接通过 WebRTC 探测到本机真实网络接口。
3. **DNS 泄露**：代理流量走了美国，但域名查询还在走国内运营商 DNS（详见 [DNS 分流与防泄露](https://cateacc.github.io/posts/dns-split-and-leak/)）。
4. **多账号共用同一个浏览器 Profile**：Cookie、LocalStorage、IndexedDB 串在一起，封一个号连坐全灭。
5. **CLI 工具（Claude Code / Codex CLI）不走系统代理或掉线回退直连**：节点闪断 1 秒，终端流量瞬间从国内宽带直连出去直接触发封号。
6. **在手机上挂家宽开着 GPS 刷 Google / Meta 系 App**：直接把整个 `/24` 网段投票送中。

## 二、方案 A（最省事）：ZeroLeak 70KB 隔离工作台双击即用

从 [ZeroLeak Releases](https://github.com/CatEacc/ZeroLeak/releases/latest) 下载 `ZeroLeak.exe`（仅 ~70KB，零依赖免安装），或用 PowerShell 一键下载到桌面：

```powershell
irm https://github.com/CatEacc/ZeroLeak/releases/latest/download/ZeroLeak.exe -OutFile "$HOME\Desktop\ZeroLeak.exe"
```

ZeroLeak 会自动帮你完成：
1. **双引擎家宽体检**：同时调用 `ip-api.com` + `ipapi.is` 交叉核验出口双 ISP 属性与纯净状态，确认环境健康再放行；
2. **原生 Chrome 独立 Profile 物理隔离**：保留真实硬件指纹（不触发魔改反检测浏览器风控），为每个账号创建独立数据目录，彻底隔离 Cookie 与缓存；
3. **环境强对齐**：启动隔离窗口前自动对齐代理端口、语言与防泄露参数（Edge 兜底自动禁用微软同步弹窗）。

## 三、方案 B（极致硬核）：Docker 双容器物理断网锁

如果你需要给 Claude Code / 长期高价值账号上**物理级断网保护（Kill Switch）**，推荐配合 [`CatEacc/vps-ip-check`](https://github.com/CatEacc/vps-ip-check) 的 Docker 双容器架构：
- 容器 A 只跑代理内核；容器 B（浏览器/终端）共享容器 A 网络且**没有任何直连默认网关**；
- 哪怕代理节点意外掉线，容器 B 瞬间彻底断网，**物理级杜绝回退国内直连**。
- 完整保姆步骤见：[Claude 双容器零泄露沙箱保姆图文教程](https://cateacc.github.io/posts/claude-docker-sandbox-guide/)。

## 四、每次登录前的 10 秒必检

登录高价值 AI 账号前，在隔离浏览器里打开 [CatEacc 100 分网络防泄漏在线自检](https://cateacc.github.io/check.html)，确认 出口 IP、Claude 支持地区、WebRTC、DNS 与时区小时差全部绿灯后再操作。