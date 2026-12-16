---
title: Cloudflare Pages 部署 edgetunnel 教程
date: 2026-12-16
tags: [Cloudflare, edgetunnel, Pages, 节点]
categories: [玩机]
---

# Cloudflare Pages 部署 edgetunnel 教程

[cmliu/edgetunnel](https://github.com/cmliu/edgetunnel) 是跑在 Cloudflare Workers/Pages 上的边缘隧道面板，自带管理后台和订阅生成。免费额度够个人用，部署全程在 Cloudflare 控制台点几下，不用服务器。我自己的就是 Pages 部署，本文按实际部署过程写，域名、密码、UUID 全部用占位符，照着换成自己的。

## 准备

- 一个 Cloudflare 账号。**强烈建议用小号/新号**，不要用绑了主域名的大号——这类部署有封号风险，别连累主账号和域名。
- edgetunnel 部署包：到 [cmliu/edgetunnel](https://github.com/cmliu/edgetunnel) 仓库下载 `main.zip`（Pages 上传部署法，官方推荐）。

## 第一步：创建 Pages 项目

登录 Cloudflare 控制台 → **Workers & Pages** → **Create application** → **Pages** → **Upload assets（直接上传）**：

1. 项目名随便取，例如 `edgetunnel-demo`（这决定默认域名 `edgetunnel-demo.pages.dev`）；
2. 上传下载好的 `main.zip`；
3. 点 **Deploy site**，等部署完成。

先用 `pages.dev` 默认域名上线验证，自定义域名以后再说——绑自己域名等于把域名暴露在这类流量上，风险自担，我的做法是不绑。

## 第二步：设置 ADMIN 环境变量

部署完成后进项目 → **Settings** → **Variables and Secrets**，在 **Production** 环境添加变量：

| 变量名 | 必填 | 示例 | 说明 |
|---|---|---|---|
| `ADMIN` | ✅ | `<你的强密码>` | 后台 `/admin` 登录密码，用随机长密码，别用弱口令 |
| `UUID` | ❌ | `<随机 UUIDv4>` | 固定节点 UUID，不设则自动生成；长期用建议固定，免得订阅里的 UUID 变 |
| `KEY` | ❌ | `<自定义密钥>` | 快速订阅路径，访问 `/<KEY>` 直接拿节点 |

`ADMIN` 能选 Secret/Encrypt 类型就选加密存。改完变量必须**重新部署**才生效：回 **Deployments** 页 → **Create new deployment** → 重新上传 `main.zip` → **Save and deploy**。

## 第三步：绑定 KV

edgetunnel 的配置和日志存 KV，不绑后台会报错。

1. 控制台 **Storage & Databases** → **KV** → **Create namespace**，名字随便，例如 `edgetunnel-kv`；
2. 回 Pages 项目 → **Settings** → **Bindings** → **Add** → **KV namespace**；
3. **Variable name 必须填 `KV`**（大写，代码写死的，填别的绑了也用不了），Namespace 选刚建的那个；
4. 保存后**重试/重新部署**一次。

## 第四步：进后台拿订阅

浏览器打开：

```
https://edgetunnel-demo.pages.dev/admin
```

用 `ADMIN` 密码登录。后台里能改节点配置（优选模式、订阅格式等），订阅链接也在后台复制。订阅支持多种格式，clash/mihomo 用 clash 格式那条。

## 第五步：客户端导入

单个客户端直接把订阅链接粘进订阅管理即可。

路由器上用 clashoo/mihomo 的，建议做成 http provider 自动更新，优选节点变了自动跟上，不用手动刷：

```yaml
proxy-providers:
  edgetunnel:
    type: http
    url: "https://edgetunnel-demo.pages.dev/<你的订阅路径>"
    interval: 86400
    path: ./proxyprovider/edgetunnel.yaml
    health-check:
      enable: true
      url: http://www.gstatic.com/generate_204
      interval: 300
```

然后把 provider 挂进一个策略组，组里开 url-test 自动选最快。我自己的就是这么接的：16 个优选节点，每天自动更新，实测大半存活、最好约 100ms。

## 优选 IP 说明

直连 `pages.dev` 域名时好时坏（我测过延迟 213–244ms 且经常超时），关键在**优选**：后台把优选模式设为随机优选/官方优选，订阅里会生成多个节点，入口 IP 是 Cloudflare 官方优选段，客户端测速自动挑快的。节点多、挂几个不影响用，这才是 edgetunnel 的正确打开方式，别只留一个节点直连域名。

## 注意事项

- **用小号，pages.dev 先上线**，主账号和主域名别碰这类部署。
- **出口是 Cloudflare 机房 IP**，不是住宅 IP：过不了住宅 IP 校验的注册/风控场景别指望它，它适合当备用节点和日常分流。
- **CF 出口访问 CF 托管的网站可能 403**（Cloudflare 1034，出口和目标同在 CF 网络成环）。遇到某个站打不开，先看是不是选中了 edgetunnel 节点，给那个域名单独加一条走别的出口的规则。
- `ADMIN` 密码和订阅链接别外传，订阅链接等同节点钥匙。
- 免费额度有每日请求数上限，个人用一般够，重度使用注意用量。

## 写在最后

edgetunnel 定位是免费备用节点：部署零成本、优选后延迟能看，但稳定性和出口质量不如自建 VPS。主力节点之外多一条路，断线时能顶上，就值回票价了。

博客：[Lino笔记](https://www.linote.top)
