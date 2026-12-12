---
url: /posts/e015ac1cb712c9c6d0015b23de9a509a/
title: 039 - nuxt preview 与 nuxt start 的选项全表与对照 dev 的差别
date: 2026-10-25T09:00:00+08:00
updated: 2026-10-25T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt preview 在 build 之后启动本地服务，nuxt start 是同一命令的别名。端口按 NUXT_PORT、NITRO_PORT、PORT 的次序取值，默认 3000，实例记在 node_modules/.cache/nuxt/preview。dev 则用 nuxt.lock，NODE_ENV 设为 development。
categories:
  - 前端开发
tags:
  - nuxt4
  - CLI
  - 命令
  - 工具链
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="039 封面 本地预览" alt="本地预览服务的终端窗口" style="max-width:100%;border-radius:8px;"/>

## preview 和 start 是同一条命令

命令页写明 nuxt start 只是 preview 的另一个名字。它的作用是在 build 之后把产物起成一个本地服务，命令会把 NODE_ENV 设成 production，并把 .env 读进 process.env。真要上生产，部署页建议自己用 NODE_ENV=production node --env-file .env .output/server/index.mjs 来启动。

有些配置下 server.builder 根本不产出服务端，比如纯客户端构建。这时 preview 直接提供静态产物，没匹配上的路径回落到客户端入口，让客户端路由接手。个别 Nitro 预设也不产出能本地跑的服务，preview 会改跑预设自带的预览命令，并在终端告诉你跑的是什么。

## 端口和主机怎么取

-p 与 --port 依次读 NUXT_PORT、NITRO_PORT、PORT，三个都没有就用 3000。-h 与 --host 依次读 NUXT_HOST、NITRO_HOST、HOST。--strictPort 默认 false，请求端口被占时 preview 会另找空闲端口，打开它就直接退出。端口规则适用于静态预览，以及直接用 Node、Bun、Deno 跑的预览，其他预览命令自己决定端口。

## 同项目第二个 preview 怎么办

preview 把自己记在 node_modules/.cache/nuxt/preview。同项目再起一个时，处理方式取决于两边有没有连着终端。旧的没连终端、新的也没连，旧的会被停掉，新的接管端口。旧的非终端、新的带终端，会问你一声，默认接管。反过来新的不带终端，它退出并告诉你旧服务在哪。两边都带终端时默认不启动。

--takeover 强制接管，--no-takeover 强制不接管。选 Start anyway 或给一个不同的 --port，就能并起两个 preview。别的进程占用请求端口时，包括 dev，preview 会换一个空端口，除非加了 --strictPort。

## 和 dev 的差别

dev 也监听 3000，但它带热更新，NODE_ENV 设成 development，端口默认值里还多了 nuxtOptions.devServer.port 这一项。选项上 dev 多出 --open、--https、--inspect、--tui、--fork 这些，preview 这边是 --cwd、--logLevel、--envName、--extends、--port、--host、--takeover、--strictPort 和 --dotenv。dev 把实例记在构建目录的 nuxt.lock，preview 用的是另一个缓存文件。

## 自查

- [x] 说明 start 是 preview 的别名
- [x] 写清端口和主机的环境变量取值次序
- [x] 覆盖 takeover 的几种组合与 strictPort
- [x] 记录无服务端和特殊预设的行为
- [x] 对照 dev 的 NODE_ENV、端口来源和实例记录
- [x] 只引用 nuxt.com 官方页面

## 下一篇

040 - nuxt cleanup：清掉哪五样东西

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/preview
- https://nuxt.com/docs/4.x/api/commands/dev
- https://nuxt.com/docs/4.x/getting-started/deployment
