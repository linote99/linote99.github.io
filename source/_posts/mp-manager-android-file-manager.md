---
title: "MP Manager：一款面向 APK 的 Android 开源文件管理器"
date: "2026-12-17 11:32:00"
slug: "mp-manager-android-file-manager"
permalink: "posts/mp-manager-android-file-manager/"
summary: "双栏文件管理、APK 分析与编辑、网络存储和内置 MCP Server，MP Manager 想把常用的安卓玩机工具整合到一个应用里。"
read: "2 分钟"
layout: post
tags:
  - Android
  - 开源软件
  - APK
  - 玩机
categories:
  - 工具
---
如果你平时会在手机上管理文件、查看或处理 APK，MP Manager 值得了解一下。它是一款免费的 Android 双栏文件管理器，项目目标之一是成为 MT Manager 的开源替代选择，界面采用 Material Design 风格。

文件管理是它的基础功能：支持双栏浏览、本地与网络存储，也能通过 Root、Shizuku 或 Dhizuku 访问相应文件。压缩包可以像文件夹一样浏览，还提供搜索、回收站和校验和等工具。网络方面支持 FTP、SFTP、FTPS、WebDAV 和 SMB，既能连接服务器，也能开启服务端功能。

对 APK 的处理是 MP Manager 的重点。应用支持 APK 安装与签名、反编译和重新构建，也提供 DEX 与资源编辑、Manifest 快速修改、多 DEX 浏览、隐私审计等工具。项目还集成 JADX 反编译、LSPatch 模式、IL2CPP Dumper 等功能，适合有一定安卓应用分析和修改经验的用户。

除了文件和 APK 工具，MP Manager 还内置命令行终端、SQLite 查看与编辑、文本和十六进制编辑器、OCR、Logcat、音视频播放器、图片编辑器与 PDF 阅读器等功能。它也支持插件和工具包扩展。

项目里比较特别的一项是内置 MCP Server。按照项目说明，AI 工具可以在受限访问策略下调用应用的文件、ZIP 和 APK 处理能力，让 AI 协助完成部分文件操作与分析。

MP Manager 最低支持 Android 6.0，采用 GPL-3.0 开源许可证。项目提供简体中文等 16 种翻译语言，语言包按需下载；安装包和更新版本可以在 GitHub Releases 查看。

项目主页：https://github.com/AbdurazaaqMohammed/MP-Manager
版本下载：https://github.com/AbdurazaaqMohammed/MP-Manager/releases
项目文档：https://abdurazaaqmohammed.github.io/mpmanager.html

对喜欢在手机上折腾 APK 和文件管理的用户来说，它把不少分散的工具集中到了一个应用里。至于能不能完全替代现有习惯用的工具，还是建议按自己的使用场景装上试试。

#Android #开源软件 #APK #玩机
