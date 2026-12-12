---
url: /posts/e9cdd91827b673734b60063b10a33caf/
title: 046 - nuxt add-template：十六种模板与它们各自落在哪个目录
date: 2026-10-27T10:00:00+08:00
updated: 2026-10-27T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt add-template 把文件脚手架到项目结构对应的目录，取代已废弃的 nuxt add <template> <name>。TEMPLATE 有十六个取值，从 api、app 到 server-route、server-util。文件相对 srcDir 写，服务端文件相对 serverDir 写。文档给出九个带路径的例子，比如 component 落在 app/components，api 落在 server/api。会解析到项目之外的名字会被拒绝。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="046 封面 文件模板" alt="生成项目文件模板的目录示意" style="max-width:100%;border-radius:8px;"/>

## 十六个取值

add-template 把一个文件脚手架到项目结构所对应的位置，取代旧的 nuxt add <template> <name>，旧写法仍能跑但已废弃。它的价值在于替你决定路径，Nuxt 的目录靠位置生效，放错目录等于没写。

用法如下。

```sh
npx nuxt add-template <TEMPLATE> <NAME> [--cwd=<directory>] [--logLevel=<silent|info|verbose>] [--force] [--mode=<client|server>] [--method=<connect|delete|get|head|options|patch|post|put|trace>] [--global] [--api] [--pages] [--client] [--server] [--get] [--post] [--put] [--delete] [--connect] [--head] [--options] [--trace] [--patch]
```

TEMPLATE 一共十六个取值，api、app、app-config、component、composable、error、layer、layout、middleware、module、page、plugin、server-middleware、server-plugin、server-route、server-util。NAME 是生成文件的名字。

## 路径从哪算起

官方在举例前先给了全局规则。文件相对 srcDir 写出，srcDir 默认是 app/；服务端文件相对 serverDir 写出。下面这些路径都假定在默认值下。若你改过 srcDir，例子里的 app/ 要整体换算。

文档给了九个带示例的小节，生成路径如下。

| 模板 | 命令示例 | 生成路径 |
| --- | --- | --- |
| component | add-template component TheHeader | app/components/TheHeader.vue |
| composable | add-template composable foo | app/composables/foo.ts |
| layout | add-template layout custom | app/layouts/custom.vue |
| plugin | add-template plugin analytics | app/plugins/analytics.ts |
| page | add-template page about | app/pages/about.vue |
| middleware | add-template middleware auth | app/middleware/auth.ts |
| api | add-template api hello | server/api/hello.ts |
| server-route | add-template server-route webhook | server/routes/webhook.ts |
| layer | add-template layer subscribe | layers/subscribe/nuxt.config.ts |

另外七个取值，app、app-config、error、module、server-middleware、server-plugin、server-util，这一页没有独立小节和示例，我不替它们猜生成路径。

## 修饰符怎么写

有些模板接受额外开关，给生成的文件名加后缀，比如 .client 或 .get。--mode 与 --method 的每个取值本身也是一个开关，所以 --mode client 与 --client 是同一件事。

component 和 plugin 吃 --mode，api 吃 --method，其余模板下标修饰符的只有这几个。plugin sockets 配 --mode client 生成 app/plugins/sockets.client.ts。带方括号的动态段要把整个 NAME 加引号，page "category/[id]" 生成 app/pages/category/[id].vue。

--force 默认 false，文件已存在时才会覆盖。--global 创建全局路由中间件。--pages 给 app 模板带上 NuxtPage 与 NuxtLayout。--api 把 server-route 写到 server/api 下，默认写在 server/routes。

## 一条安全限制

会解析到项目之外的名字会被拒绝。NAME 要传项目内的相对路径，不带前导斜杠，也不带 .. 段，所以写不出去也不行。

## 自查

- [x] 数清 TEMPLATE 的十六个取值
- [x] 写出 srcDir 与 serverDir 这两个路径基准
- [x] 列全文档给出的九个示例路径
- [x] 说明 --mode client 与 --client 的等价关系
- [x] 写清 --force 默认值与项目外路径的拒绝
- [x] 没有为无示例的模板编造路径

## 下一篇

047 - nuxt docs 与 nuxt devtools：查本项目版本的文档、开调试面板

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/add-template
- https://nuxt.com/docs/4.x/directory-structure
- https://nuxt.com/docs/4.x/api/nuxt-config
