<div align="center">

# ⇄ 线道 NetLane

**Windows 多网卡 / 双宽带可视化拖拽分流与严格隔离调度器**  
*Visual Multi-NIC App Router & Strict Isolation Tool for Windows 10 / 11*

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0284C7?style=flat-square)](#)
[![Version](https://img.shields.io/badge/Version-v1.1.5%20Latest-F59E0B?style=flat-square)](#)
[![Size](https://img.shields.io/badge/Size-~374%20KB%20Lite-10B981?style=flat-square)](#)
[![License](https://img.shields.io/badge/Edition-Free%20%2B%20Pro%20黑金尊享版-D97706?style=flat-square)](#)

**电脑同时接了两条网，却只能二选一？把软件直接拖进网卡卡片，从此各走各的宽带！**  
*No more `route add` or broken ForceBindIP — drag any app onto WiFi, Ethernet, USB LAN, or a proxy lane.*

<br/>

![线道 NetLane 主视觉](./poster_1_hero_16x9.png)

</div>

---

## 🎯 一句话解决什么问题？

Windows 默认把所有软件一锅端全走优先级最高的那一条网。**线道 NetLane** 让你像整理桌面文件一样，**把软件拖进对应网卡卡片**：
- **内外网双线办公**：网线连公司内网 OA / ERP，WiFi 连外网查资料，同时在线互不打架；
- **双宽带各司其职**：下载器 / 直播推流走千兆宽带 A，游戏 / 会议走低延迟宽带 B；
- **独立专线防串线**：为指定软件开启严格隔离，断线即阻断、封堵 IPv6 / WebRTC / DNS 泄露；
- **拯救单网卡台式机**：双网电脑一键局域网共享出口，同屋没 WiFi 的台式机也能按软件精准分流！

---

## ✨ 核心特性 / Key Features

| 功能 | 说明 |
| :--- | :--- |
| **🖱 拖拽式多网卡分流** | 自动识别 WiFi、多网口有线、USB 网卡/手机共享、PPPoE 宽带拨号、4G/5G 及虚拟网卡；支持拖入运行中软件或桌面快捷方式（`.lnk`/`.exe`）。 |
| **🔗 智能关联后台子进程** | 自动识别软件安装目录与动态派生的后台语言引擎/子进程，彻底杜绝现代多进程软件主副进程走错线路的问题。 |
| **🛡 严格隔离模式 (Pro)** | 线路断开自动阻断联网（Fail-Closed Kill-Switch）绝不串回默认宽带；自动拦截 IPv6 偷跑、WebRTC STUN 探测并绑定独立线路 DNS。 |
| **🧭 一键纯净隔离浏览器 (Pro)** | 为任意线路一键打开独立 Cookie、禁用 WebRTC 泄露的专属 Chrome/Edge 窗口，完全不干扰你的日常主浏览器。 |
| **🌐 局域网共享出口 (Pro)** | 双网电脑一键共享指定网卡给同局域网内没有 WiFi 的台式机/手机（自动放行 Windows 防火墙）。 |
| **📊 双出口测 IP & 实时监控** | 每条线路同时检测国内直连与海外/专线出口 IP；底部实时监控面板清晰展示每个进程与局域网设备实际走的线路。 |
| **🔔 智能前台联网推荐 (Pro)** | 屏蔽无窗口后台垃圾进程，仅在新前台软件首次联网时温柔提示，并结合软件签名与域名自动标出 **`★ 推荐`** 线路。 |
| **⚡ 358 KB 极简安全** | 原生 .NET 64 位桌面端，零依赖；通过 Windows Job Object 托管，退出软件自动卸载虚拟网卡并 100% 还原系统网络。 |

---

## 🔍 v1.1 重磅新增：单网卡 + 本机代理软件一键无缝分流！

电脑只有一根网线、平时用本机代理软件（Clash / Mihomo / v2rayN / Shadowsocks 小飞机等）？现在完全不用折腾复杂规则：
- **1 秒自动扫描本机 `127.0.0.1` 代理端口**，点击即生成可视化拖拽卡片；
- **底层自动防死循环**：自动保护代理软件自身核心进程直连物理网卡，绝不断网；
- **智能冲突预警**：启动分流前自动检测 Windows 系统代理 / TUN 双网卡冲突，支持**一键关闭冲突的系统代理**；
- **免费版已开放 1 个本机代理端口免费体验**，单网卡用户也能立刻上手拖拽分流！

![单网卡本机代理一键无缝接入](./poster_4_local_proxy_16x9.png)

---

## 🌐 独家杀手锏：拯救没有 WiFi 的单网卡台式机

家里或办公室只有一台双网电脑，旁边还有单网卡台式机？在双网电脑上点击任意线路卡片的 **「🌐 共享」**，同局域网的台式机粘贴地址即可立刻多出一条专属线路卡片，照样按软件拖拽精准分流！

![线道 NetLane 局域网共享架构](./poster_3_lan_share_16x9.png)

---

## 📥 下载与快速上手 / Quick Start

1. 前往本仓库右侧 **[Releases](../../releases/latest)** 下载最新版 `NetLane_Lite_Commercial.exe`（仅 ~358 KB）。
2. 双击运行并允许管理员权限（创建微软签名 Wintun 虚拟分流网卡所需）。
3. 将左侧软件（或桌面快捷方式）拖入右侧对应的网卡卡片。
4. 点击右上角 **「▶ 开启分流」**（首次运行将自动从官方开源仓库拉取 `sing-box` 路由核心，仅需一次）。

---

## 💎 免费体验版 vs Pro 黑金尊享版

- **Free 免费体验版**：永久免费，支持 **2 张物理网卡 + 1 个本机 `127.0.0.1` 代理端口**、最多绑定 **3 个软件**，包含自动扫描本机代理端口、自动防死循环、智能子进程关联与双出口测 IP。
- **👑 Pro 黑金尊享版（一次买断，终身使用）**：解锁 **黑金尊享主题** + **不限网卡数、不限代理节点数、不限软件数**，解锁严格隔离防泄露、一键纯净隔离浏览器、局域网共享出口、远程协议节点直连（SS/Trojan/VLESS/VMess/Hy2）、网站域名分流、多场景方案、开机免弹窗自启与配置导入导出。

> 🛒 **获取 Pro 终身买断激活码（早鸟特惠 ¥29.9 · 双平台 24h 自动发码）**：  
> - **面包多直购（微信/支付宝秒发）**：[https://mbd.pub/o/bread/YZaWm5hraw==](https://mbd.pub/o/bread/YZaWm5hraw==)  
> - **爱发电直购（微信/支付宝秒发）**：[https://ifdian.net/item/8e328498edb411f1acd452540025c377](https://ifdian.net/item/8e328498edb411f1acd452540025c377)（主页：[ifdian.net/a/netlane](https://ifdian.net/a/netlane)）

---

## 📄 开源组件声明 / Credits

本软件底层路由引擎采用开源项目 [sing-box](https://github.com/SagerNet/sing-box)（GPLv3 协议），本商业安装包不包含其二进制文件，由用户在首次启动时按需从官方 Release 自动下载或手动导入使用。
