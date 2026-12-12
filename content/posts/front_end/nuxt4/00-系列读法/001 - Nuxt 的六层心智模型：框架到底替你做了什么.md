---
url: /posts/1688ac2feaa84ccd3dc7d48538cf3ba5/
title: 001 - Nuxt 的六层心智模型：框架到底替你做了什么
date: 2026-10-12T10:00:00+08:00
updated: 2026-10-12T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：把 Nuxt 的工作拆成六层来看，依次是你写的 .vue 文件、目录约定、构建与打包、Nitro 服务端引擎、渲染方式以及部署形态，每层都对应官网介绍页与概念页里能查到的具体能力。官方架构页还把核心包分成 nuxt 引擎、vite 与 rsbuild 与 webpack 三类构建器、@nuxt/cli 命令行、nitro 服务端和 @nuxt/kit 开发套件。
categories:
  - 前端开发
tags:
  - nuxt4
  - 系列读法
  - 入门
  - 概念
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="001 封面 六层模型" alt="分层示意与代码屏幕" style="max-width:100%;border-radius:8px;"/>

## 把框架拆成六层来看

我把官网的介绍页、目录结构页和几个概念页对照着读了一遍，把 Nuxt 替开发者承担的工作归成六层。这个分法只是读法，官网并没有这样编号。它的用处在于，出问题时可以先把范围缩到某一层。

## 第一层是你写的 .vue 文件

官网把起点说得很直接，从一开始就能写 .vue 文件，开发时享有热模块替换，生产时得到追求性能的应用，默认带服务端渲染。一个 .vue 文件把模板、逻辑和样式放在同一个文件里，Nuxt 对这种单文件组件提供零配置体验。起点不需要你先搭骨架。

## 第二层是目录约定

框架把一部分配置藏进了目录。app/pages 下的文件结构直接变成路由，app/components、app/composables 和 app/utils 里的东西会自动导入，不必写 import。官网特别说明，这种做法保留了类型和 IDE 提示，并且只把生产代码里用到的部分打进包。这一层出问题时，代码语法往往没错，只是文件放错了位置。

## 第三层是构建与打包

官网说默认用 Vite 做开发期的热模块替换和生产打包，最佳实践已经内置。代码分割也由框架完成，它把代码切成更小的块，减少首次加载时间。构建器还能换成 rsbuild 或 webpack，架构页把这几个包并列列出。

## 第四层是 Nitro 服务端引擎

Nitro 负责后端能力。开发时它用 Rollup 和 Node.js worker 跑服务端代码，并做上下文隔离。server/api 下的文件被读成 API，server/middleware 下的文件成为服务端中间件。生产时它把应用和服务一起构建进 .output 目录，产物经过压缩，并去掉了多数 Node 模块，polyfill 除外。

## 第五层是渲染方式

默认开启服务端渲染，浏览器先拿到完整的 HTML。官网给了几个改渲染的开关，nuxt generate 生成静态站，把 ssr 设为 false 做纯客户端渲染，routeRules 按路由混合。同一份代码在服务端和浏览器各跑一次的说法来自渲染页，第二次跑的过程叫水合。

## 第六层是部署

官网说 Nuxt 没有供应商锁定，产物可以放在任何支持 JavaScript 的系统上，从 Node.js 与 Serverless 到 Workers 与边缘侧，也可纯静态部署。部署页还提到 Deno 服务器。.output 这一层的意义在于，换平台时改的是宿主，应用代码不动。

## 把六层串成一次请求

你写 app/pages/index.vue，这是第一层。目录约定把它变成根路由，这是第二层。构建时它成为单独的块，这是第三层。server/api 里的文件被读成接口，这是第四层。请求来了按路由规则决定渲染方式，这是第五层。产物跑在你选的平台上，这是第六层。以后遇到问题时，可以先问自己掉在哪一层。

## 自查

- [ ] 六层各自管什么，能不能各说一句
- [ ] 自动导入保留类型与 IDE 提示这一点有没有记住
- [ ] server/api 与 server/middleware 是不是由 Nitro 读取
- [ ] 生产产物放在哪个目录
- [ ] 渲染方式能不能按单条路由决定
- [ ] 核心包里命令行工具叫什么名字

## 下一篇

002 - 官方介绍里那份能力清单，逐条拆开讲

## 本文依据

- https://nuxt.com/docs/4.x/getting-started/introduction
- https://nuxt.com/docs/4.x/directory-structure
- https://nuxt.com/docs/4.x/guide/concepts/auto-imports
- https://nuxt.com/docs/4.x/guide/concepts/server-engine
- https://nuxt.com/docs/4.x/guide/concepts/rendering
- https://nuxt.com/docs/4.x/getting-started/deployment
