---
title: "U30 Air、F50 也能用 OpenAppFilter 啦！OpenWrt 上网管控适配分享📡"
date: "2026-12-13 00:00:00"
slug: "u30-air-f50-openappfilter"
permalink: "posts/u30-air-f50-openappfilter/"
summary: "给 MU300、U30 Air、F50 刷了 OpenWrt，想做应用识别和上网行为管控？这次把 OpenAppFilter 7.0.3 适配好了，5.4、6.18.67、7.3.8 三种内核包都已实机验证。内含插件功能介绍、内核包怎么选、安装命令和源码入口，照着 `uname -r` 对号入座，少踩内核不匹配的坑📦"
read: "4 分钟"
layout: post
tags:
  - "OpenWrt"
  - "OpenAppFilter"
  - "U30 Air"
  - "F50"
categories:
  - 工具
---

OpenAppFilter（OAF）是一款运行在 OpenWrt 上的上网行为管理插件，能识别并管理游戏、视频、聊天、下载等应用流量，可用于家长控制和终端上网管理。它采用七层 DPI 识别协议，不只依赖 DNS；还支持自定义应用规则和特征库，并提供 LuCI 网页管理界面。原插件源码来自 [https://github.com/destan19/OpenAppFilter](https://github.com/destan19/OpenAppFilter)。

这次整理的是面向 U30 Air、F50、MU300 的适配包，目标系统为 [https://github.com/dikeckaan/mu300-linux](https://github.com/dikeckaan/mu300-linux) 项目中的 kann OpenWrt。适配发行版基于 OpenAppFilter 7.0.3，源码和下载包放在 [https://github.com/linote99/OpenAppFilter](https://github.com/linote99/OpenAppFilter)。

适配的关键在内核模块。`kmod-oaf` 必须和设备当前运行的内核版本相匹配，因此这份发行版按内核分别提供了三个压缩包，且都已实机验证：

1. `5.4.254-gb50db5b6224c`：`oaf-5.4-apks.tar.gz`
2. `6.18.67`：`oaf-6.18.67-apks.tar.gz`
3. `7.3.8`：`oaf-7.3.8-apks.tar.gz`

每个压缩包包含 9 个 OpenWrt APK 软件包，包括 `kmod-oaf`、`appfilter`、`luci-app-oaf`、中文语言包和所需依赖。用户态组件共用，内核模块则按对应内核分别编译。这里的 APK 是 OpenWrt 的软件包格式，不是安装到安卓手机里的应用。

安装前先在设备上运行 `uname -r`，按完整输出选择对应压缩包。下载后在设备上解压并安装：

`tar xzf oaf-<内核>-apks.tar.gz`

`apk add --allow-untrusted *.apk`

安装后重启设备，再进入 LuCI 的“服务 → 家长控制（应用过滤）”。这是较早的 Lua CBI 插件，菜单由 controller 注册，没有 `menu.d` 文件属于正常情况。如果页面暂时没显示菜单，可以刷新 LuCI 页面，或重启 `uhttpd`。

选择内核包时要对照 `uname -r` 的完整版本号，不能只看 5.4、6.18 这样的主版本。选错后 `kmod-oaf` 无法加载；设备升级内核小版本后，也需要匹配的新包。

这次适配也处理了 Linux 7.3 的源码兼容变化：针对 `strncpy` 的移除增加了版本判断兼容实现，并为 `fwx_client.c` 补上 `netfilter_ipv4.h` include。同一份源码分别构建三个内核版本，减少了维护多套代码的负担。

发行版与三个内核包见 [https://github.com/linote99/OpenAppFilter/releases/tag/v7.0.3-mu300](https://github.com/linote99/OpenAppFilter/releases/tag/v7.0.3-mu300)。下载前先确认设备当前内核，再选对应压缩包。
