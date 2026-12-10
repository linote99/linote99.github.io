---
title: MU300 Linux OTG 控制器 0.5.3：用 Android 手机通过 OTG 控制目标设备
date: 2026-10-27 01:40:00
layout: post
slug: mu300-linux-android-controller
permalink: posts/mu300-linux-android-controller/
summary: MU300 Linux OTG 控制器 0.5.3 发布：同步上游安装 helper，收紧 root 与 userdata 缩容检查，并优化原生界面；尚未进行真机验证。
categories:
  - 工具
tags:
  - Android
  - USB OTG
  - MU300 Linux
  - Magisk
---

## 用一部 Android 手机做 OTG 控制端

MU300 Linux OTG 控制器把上游网页安装器的主要流程搬进了独立 Android APK：用一部手机完成 Linux 安装 ZIP 的下载、校验、推送、计划预览和安装。它是非官方客户端，安装在支持 USB Host/OTG 的手机或平板上，通过 USB ADB 控制另一台 ZTE MU300、F50 或 U30 Air。控制手机本机不需要 root；目标设备需要开启 USB 调试、允许 ADB 主机密钥、具备 root，并使用 Magisk 26+。

v0.5.3 同步了上游 v2026.12.09.1 的安装 helper；安装 ZIP 仍从上游正式发布动态读取。安全方面，root 调用收紧为固定绝对路径白名单；userdata 缩容只有在设备身份与受支持设备精确匹配时才会继续，未知或身份不匹配的设备会被拒绝。

界面按设计流程优化原生 View UI，并跟随系统深浅色主题，使用圆角卡片和分层按钮。禁用按钮保留边框、去掉阴影并显示灰字，便于区分状态。

## 四步开始

1. **连接设备**：在 Android 8.0（API 26）或更新版本的控制手机安装 APK，用可靠 OTG 线连接目标，授予 USB/ADB 权限并扫描设备。
2. **选择系统与 ZIP**：选择上游 MU300 Linux 的 Magisk 安装 ZIP，填写安装问卷。应用会展示目标版本、系统、内核、设备、启动槽、region 和启动偏好等信息。管理界面方面，普通 OpenWrt 使用标准 LuCI；MU300 控制面板采用 Aurora 主题，并包含 MU300 专用管理页。请按目标设备实际运行的界面理解和选择。
3. **传输与校验**：应用推送内置 helper 和上游安装 ZIP，在控制端与目标端复核 SHA-256。USB 中断后重新连接会跟随原任务，而不是自动开启第二个安装。
4. **预览并安装**：先运行 dry-run 查看计划。只有计划完整通过，并由用户明确输入 `INSTALL` 后，才会执行正式安装。

安装或写入期间不要强制停止应用、拔线或断电。无屏幕目标需要预先解决 ADB 主机密钥授权和 OTG 供电问题。

## 实验性 userdata 缩容/清空路径

高级入口默认隐藏，连续点击应用顶部“MU300 Linux”标题 5 次可打开。32GB 机型的 userdata 缩容/清空会删除 Android 上的应用、照片、下载、账户和设置，是高风险实验性操作，不属于普通安装步骤。v0.5.3 会对设备身份做精确匹配；无法确认属于受支持设备时不会继续，但这不代表操作已通过真机安全验证。

开始前请独立备份照片、下载和其他个人文件，并准备好 Magisk 与需要恢复的应用 APK。应用 APK 备份不包含 App 数据；控制手机保存的 GPT/分区备份也不是完整 eMMC 备份。写入前需要输入 `ERASE`，重启还要单独确认。请勿把程序检查或合成测试当作个人数据已备份或缩容安全的保证。

如果准备或写入异常，不要清除应用数据或卸载应用；保留事务记录和所有备份，按恢复流程处理。清除完成后，需要重新完成 Android 初始设置、开启 ADB、恢复 Magisk/应用并重新授权目标 Shell root，才能继续恢复。

## 验证范围与限制

Release 标注 APK 版本为 0.5.3（versionCode 17，最低 Android API 26）。合成测试和 58 项 UI 静态检查通过；APK 签名、对齐、清单、权限、上游脚本校验及 SHA-256 检查通过。

本版本尚未在真实 Android、OTG、MU300、F50 或 U30 Air 设备上测试。ADB 首次授权、设备供电、实机界面显示和实验性 userdata 缩容均未进行真机验证；尤其不能据此视为已经验证可安全缩容。

## 下载与致谢

- GitHub Release：<https://github.com/linote99/mu300-linux-android-controller/releases/tag/v0.5.3>
- APK：<https://github.com/linote99/mu300-linux-android-controller/releases/download/v0.5.3/MU300-Linux-OTG-Controller-0.5.3.apk>
- 源码 ZIP：<https://github.com/linote99/mu300-linux-android-controller/releases/download/v0.5.3/MU300-Linux-OTG-Controller-0.5.3-source.zip>

本项目的 helper、安装自动化协议以及实验性 make-room/恢复逻辑参考并致谢 [dikeckaan/mu300-linux](https://github.com/dikeckaan/mu300-linux)。上游代码的 MIT 许可证和来源说明随项目保留；本 APK 不包含 GPL 内核补丁、内核源代码或内核二进制。
