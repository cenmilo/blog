---
url: /posts/00389f09960c2884e292eb402c849895/
title: 029 - 构建之后本地验一遍：nuxt-preview 与真正的生产启动命令
date: 2026-10-21T11:00:00+08:00
updated: 2026-10-21T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 4 的 preview 命令在 build 之后启动本地预览服务，start 是同名命令。preview 会设置 NODE_ENV 为 production 并加载 .env，生产环境需要自行设置变量。Node 服务器部署使用 .output/server/index.mjs 作为入口，默认监听 3000 端口，端口和主机可用 NITRO_PORT、PORT、NITRO_HOST、HOST 控制。
categories:
  - 前端开发
tags:
  - nuxt4
  - CLI
  - 开发环境
  - 命令
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="029 封面 构建预览" alt="构建产物在本地服务中运行的示意" style="max-width:100%;border-radius:8px;"/>

## build 先产出 .output

我把 build、preview 和部署页放在一起看。build 命令会创建 `.output` 目录，里面装着应用、服务端和依赖，供生产环境使用。

本地验证从两条命令开始。

```sh
npm run build
npm run preview
```

preview 页的定义是，它在 build 之后启动一个服务器来预览应用。官方还写明 `nuxt start` 是同一个命令换了个名字。生产运行方式要看部署页，两件事在这里分开。

## preview 的环境变量

preview 会把 `process.env.NODE_ENV` 设为 `production`。它也会在预览模式下把 `.env` 加载进 `process.env`，这一条是官方标出来的便利设置。

生产部署里没有这层便利。官方给的例子是自己在启动命令里带环境变量。

```sh
NODE_ENV=production node .output/server/index.mjs
```

部署页解释了 NODE_ENV 的用途。某些依赖，尤其 Vue Router，只在这个变量设置后才会去掉开发期警告。缺了它，未匹配路径的日志里会出现一条 Vue Router warn，提示找不到对应路径。

所以本地 preview 通过，只能说明构建产物在当前环境能跑。运行时配置如果只在 `.env` 里出现，上线时要由部署环境自己提供。

## 端口冲突与占用记录

preview 的端口来源有顺序，`--port`、`NUXT_PORT`、`NITRO_PORT`、`PORT`，默认是 3000。主机来源也有顺序，`NUXT_HOST`、`NITRO_HOST`、`HOST`。

当别的服务器占着请求端口，包括 `nuxt dev`，preview 会自动换一个空闲端口，不停掉那个服务器。传 `--strictPort` 会改成直接退出。

preview 把自己记录在 `node_modules/.cache/nuxt/preview`。同一项目的第二个 preview 会据此判断是否已有实例，并按终端状态决定接管、询问或退出。`--takeover` 表示总是接管，`--no-takeover` 表示从不接管。

## 两种没有本地服务端的情况

官方列了两种例外。配置的 `server.builder` 不产出服务端时，例如 client-only 构建，preview 直接提供静态产物，未匹配路径回退到客户端入口，让客户端路由继续工作。

某些 Nitro 预设产不出能在本地运行的服务端。这时 preview 会运行该预设自己的预览命令，并打印它正在运行什么。看到这行输出，说明命令换了一层，构建本身没有失败。

## 真正的生产启动

Node 服务器预设是未指定或未自动检测时的默认输出格式。它只加载渲染当前请求所需的 chunk，适合部署到任意 Node 托管环境。

生产启动命令就是前面那行 `.output/server/index.mjs`。它默认监听 3000 端口，运行时认这些变量，`NITRO_PORT` 或 `PORT` 控制端口，`NITRO_HOST` 或 `HOST` 控制主机。

`NITRO_SSL_CERT` 与 `NITRO_SSL_KEY` 同时存在时会以 HTTPS 模式启动。官方把这条限制在测试用途，正式部署应让 nginx 或 Cloudflare 这类反向代理终结 SSL。

## 自查

- [ ] build 产物目录取自 build 命令页
- [ ] preview 定义与 start 关系取自 preview 命令页
- [ ] NODE_ENV 与 .env 行为取自 preview 与部署页
- [ ] 端口与主机变量取自 preview 与部署页
- [ ] 无服务端情况取自 preview 命令页
- [ ] 生产入口命令取自部署页

## 下一篇

030 - 五种包管理器写出来的命令到底差在哪：create、dev、锁文件与 npx

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/build
- https://nuxt.com/docs/4.x/api/commands/preview
- https://nuxt.com/docs/4.x/getting-started/deployment
