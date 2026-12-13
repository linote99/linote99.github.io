---
title: "把 CLNC 免流模块移植成 OpenWrt 插件"
date: "2026-12-13 00:00:00"
slug: "clnc-openwrt-plugin"
permalink: "posts/clnc-openwrt-plugin/"
summary: "手里有一堆安卓端的 CLNC 免流模块（Magisk 版），想让 MU300 路由器直接跑，局域网设备连上就免流，不用每台手机都装模块。折腾了一晚上，做成了 LuCI 插件 `luci-app-clnc`， MU300上实测通过。"
read: "4 分钟"
layout: post
tags:
  - "OpenWrt"
  - "MU300"
  - "免流"
  - "CLNC"
categories: [玩机]
---

# 把 CLNC 免流模块移植成 OpenWrt 插件

手里有一堆安卓端的 CLNC 免流模块（Magisk 版），想让 MU300 路由器直接跑，局域网设备连上就免流，不用每台手机都装模块。折腾了一晚上，做成了 LuCI 插件 `luci-app-clnc`， MU300上实测通过。

## 免流原理

CLNC 的思路不是改 SNI，而是借运营商的定向免流通道：

- **TCP** 走百度云加速的 CONNECT 代理（或电信 WAP 网关、UC/王卡代理），运营商按目标 IP/Host 计费，命中定向包就不扣通用流量；
- **UDP 和特殊端口** 经 CNS 服务器中转，请求伪装成头条的 HTTP 请求，真实目标写在 `Meng:` 头里。

所以插件预置六种模式，配置来自各家模块合集：

- **百度直连（联通）**：TCP 走百度云加速 CONNECT 代理，UDP 经 CNS；
- **彩信直连（电信）**：TCP 走电信 WAP 网关 10.0.0.200，伪造 Host `mmsc.vnet.mobi`，UDP 经 CNS；
- **UC 动态（联通）**：TCP 走 UC 浏览器代理（带 Proxy-Authorization），UDP 经 CNS；
- **王卡动态（联通）**：TCP 走 QQ 浏览器代理，注入 Q-GUID/Q-TOKEN 和免流 Host，UDP 经 CNS；
- **电信域名**：TCP 走百度域名 `cloudnproxy.n.shifen.com:443`，UDP 经 CNS；
- **电信联通**：TCP 走百度 IP CONNECT，UDP 经 CNS。

## 第一个坑：核心架构

合集里的 clnc/tiny 二进制全是 32 位 ARM，而 MU300 内核没开 `CONFIG_COMPAT`，根本跑不了。好在官方仓库 [mmmdbybyd/CLNC](https://github.com/mmmdbybyd/CLNC) 的 v1.2 Release 有 linux_arm64 静态二进制，直接拿来当核心，合集只引用配置文本。

## 第二个坑：全局引流

只开 socks5 的话，UDP 经 socks5 associate 会让核心直接 buffer overflow 崩溃（老二进制的 bug），所以必须上 TUN 全局模式：clnc 建 tunDev，nft 给本机和局域网流量打 fwmark 999，策略路由进 table 101，默认路由指向 tunDev；clnc 自己用 gid 3004 绕过标记，局域网、私有地址、Tailscale 全部放行。

这里踩了个 procd 的坑：`start_service()` 只是登记服务，函数返回后核心才真正启动，在里面等 tunDev 出现必然超时，规则一条都装不上。改法是 procd 双 instance：核心一个，`clnc-rules.sh` 守护一个，守护等 tunDev 出现后再装 nft 和路由，tunDev 重建时自动重装。

还有个细节：不放行 Tailscale 的 fwmark 和 UDP 41641 端口，tailscaled 的 DERP 流量会被引进 tun，SSH 隧道慢到推个 800KB 的包要十分钟。

## LuCI 界面

- **首页**：状态（运行/模式/出口 IP/延迟）、连通性测试，设置只有免流模式、IPv6、全局 TUN、启用四项；
- **配置编辑页**：六个模式的配置文件直接在线编辑，支持上传、下载，保存自动重启；占位符和真实配置一键切换查看；下方附「改配置改哪里」说明和各地区百度 IP 参考。

配置文件里的 `__BAIDU_IP__`、`__CNS_SERVER__` 等占位符启动时替换成默认值，想改直接把占位符换成写死的值。

## 实测

设备 2（联通卡）百度直连全局模式：

- TCP 出口 157.0.147.x，百度代理段；
- UDP DNS 经 CNS 正常返回；
- 模式切换（百度直连 ↔ 电信联通）正常。

是否真的免流计费，还得看联通 App 里的定向包消耗，通道本身是通的。默认 CNS 是合集自带的公共服务器，别人架的，长期用建议自建换掉。

## 下载

apk 为 aarch64_generic，OpenWrt 25.12 实测。

夸克网盘下载：https://pan.quark.cn/s/7da7ec5ef740
