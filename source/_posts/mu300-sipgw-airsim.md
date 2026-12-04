---
title: 通话网关适配 AirSIM
date: 2026-12-04 16:00:00
tags: [MU300, 通话网关, AirSIM, OpenWrt]
categories: [MU300]
---

MU300 的通话网关原来只会 SIP。12 月 3 号晚上，我让它也学会了 AirSIM 的协议，两天时间从 v0.4.0 做到 v0.5.2，通话和短信都在真机上跑通了。

## 为什么是适配网关，而不是装官方 agent

AirSIM 官方的 Go agent 只带 5.4.254 内核的音频模块，我的设备跑的是 7.2.8，官方安装器直接拒绝。而网关自己的音频链路（AT + ALSA/DSP）已经在 7.2.8 上跑通了，所以最省事的路不是去移植内核模块，而是在网关里把 AirSIM 的线协议实现一遍：配对、控制、PCM 音频，三个端口，对着上游 kai-wu-cortex/airsim-mu300 的 Go 代码（R23）照着写。

协议是三件套：

| 端口 | 作用 | 关键点 |
| --- | --- | --- |
| 8580 | 配对 | X25519 ECDH + HMAC + AES-256-GCM，6 位配对码，120 秒过期 |
| 8581 | 控制 | HMAC 签名的 HTTP：时间戳 ±30 秒，nonce 防重放 |
| 8582 | 音频 | 8 kHz 单声道 S16LE，20 ms 一帧 320 字节，握手是 `AIRSIMVWL1` |

Python 标准库里没有 X25519 和 AES-GCM，网关又坚持零第三方依赖，所以这两块是手写的纯 Python 实现，用 Go 仓库自带的测试向量验过才敢上机。只做了局域网模式，云端 Relay 和 mDNS 没做。

SIP 和 AirSIM 是二选一，不是并存：两边共用一根 AT 串口和一个音频设备，一次只能有一个主人。设置里只有一个 `mode`，`sip` 或 `airsim`，切模式就重启 daemon。

## 两天做了什么

| 版本 | 内容 |
| --- | --- |
| v0.4.0 | 配对、控制、PCM 三件套，模拟客户端端到端 53 项全过 |
| v0.4.1 | 设置页按模式联动，首页显示配对码 |
| v0.4.2 | 网页电话进 AirSIM 模式（第二部话机，单线仲裁），录音、语音信箱、骚扰拦截搬过来，插件改名“通话网关” |
| v0.4.3 | Linphone 通话也录音 |
| v0.4.4 | 修 App 显示离线：长轮询 |
| v0.4.5 | 已配对设备表（指纹、上次使用时间、可手动清除）+ 网页电话开关 |
| v0.4.6 | 关掉网页电话就隐藏入口，首页加状态行 |
| v0.4.7 | 修“音频不可用” |
| v0.4.8 | 修“收不到来电” |
| v0.4.9 | 修“接不了 + 呼出 20 秒断音频” |
| v0.5.0 | 短信进 AirSIM App + 首页显示插件版本 |
| v0.5.1 | 短信格式修正 + 短信开关 |
| v0.5.2 | SIP 模式 Linphone 发短信乱码修正 |

## 踩过的坑

### App 显示离线：SSE 和长轮询

App 轮询 `GET /api/calls/events?after=0&timeout_ms=20000`，要的是带 revision 游标的长轮询。我一开始给了个永不结束的 SSE 流，App 收到空响应就判离线。改成 revision 计数 + 有界历史 + `wait(after, timeout)`，App 立刻认出网关在线。

### 音频不可用：方法名撞了 Thread 的属性

App 拨号报“音频不可用”，查日志发现每次 PCM 连接都死在 `TypeError: '_thread._ThreadHandle' object is not callable`。原因是 `PcmServer._handle` 这个方法名，和 Python 3.13 里 `threading.Thread` 的实例属性 `_handle` 撞了——线程一启动就把方法盖掉了。设备跑 Python 3.13，虚拟机是 3.12，模拟测试永远测不出来。改名 `_handle_conn`，加一条 AST 检查防再犯。

### 收不到来电：revision 重启归零

来电明明被 modem 收到了，App 就是收不到事件。原因是 revision 计数器只存在内存里，daemon 一重启就归零，App 拿着旧的 `after` 游标来轮询，等满整个超时也等不到东西。改成 revision 落盘 + 保留最近 100 条历史，客户端游标超前时立刻返回历史，不用等。

### 接不了 + 呼出 20 秒断音频：两个错

一是事件格式：我发的是自己发明的 `{"events": [...]}`，上游要的是通话快照 `{"active", "calls", "history", "revision"}`；来电响铃的状态是 `incoming`，不是 `alerting`；而且 `history` 里从来没有出现过 `ended`，因为我是先记结束再改状态，顺序反了。二是音频：发 PCM 的循环给 socket 设了 2 秒超时，和收上行帧的 `recv` 共用同一个 socket，App 两秒不发帧就把会话撕了。两个都改掉之后，通话正常了。

### 短信进不了 App：字段名全错

短信功能做好了，App 里收件箱还是空的。对着 GameXG 的 Android 客户端源码一看：它对 `GET /api/sms` 直接 `new JSONArray(response.body)`，要的是裸 JSON 数组，我给的是对象信封；它读 `sender` / `content` / `timestamp`，我给的是 `from` / `body` / `time`；时间还得是 ISO-8601 UTC（`2026-12-04T05:45:01Z` 这种）。再对着官方 `sms.go` 核了一遍，改成裸数组 + 新字段 + 时间转 UTC，App 立刻认出了收件箱，收发都通了。顺带加了个短信开关。

### SIP 短信乱码：输入提示也被发出去了

SIP 模式下 Linphone 发短信收不到，查日志发现 daemon 发了 9 条短信，全是 197/200 字符的乱码。原因是 Linphone 发的每条 SIP MESSAGE 我都原样当短信发出去了，包括输入提示（is-composing）和送达回执（IMDN），还有 CPIM 信封。改成按 Content-Type 分发：输入提示和回执直接忽略，CPIM 只拆出里面的正文发出去。

## 现在的状态

12 月 4 日下午真机验证：AirSIM 拨打接听正常，AirSIM 短信收发正常，SIP 模式 Linphone 发短信正常（之前是旧聊天室的地址过期了，换个新聊天就通了）。还有几样没验证：Linphone 真机录音、语音信箱端到端、HTTPS 下网页电话的麦克风证书。

代码在 linote99/mu300-sipgw，当前版本 v0.5.2。网关还是那个网关，只是多会了一门语言。
