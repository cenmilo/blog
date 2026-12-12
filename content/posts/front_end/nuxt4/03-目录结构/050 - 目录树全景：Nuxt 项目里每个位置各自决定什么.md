---
url: /posts/963c160137cda3cc34a37c7da472a6fd/
title: 050 - 目录树全景：Nuxt 项目里每个位置各自决定什么
date: 2026-10-28T11:00:00+08:00
updated: 2026-10-28T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：官网按目录位置划分 Nuxt 4 项目的职责，根目录由 nuxt.config.ts 定位，app 目录集中放浏览器应用代码，server 目录交给 Nitro，shared 目录两端共用，public 目录原样提供静态文件，另外还有 nuxt.config.ts、.nuxtrc 和 .nuxtignore 三个配置文件分别承担设置。
categories:
  - 前端开发
tags:
  - nuxt4
  - 目录结构
  - 配置
  - 约定
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="050 封面 目录树全景" alt="项目目录结构的示意画面" style="max-width:100%;border-radius:8px;"/>

## 先看根目录怎么分区

Nuxt 4 用位置本身表达用途。官方文档把根目录定义为放着 nuxt.config.ts 的那一层，配置文件在哪，哪就是项目根。根下面分出 app、server、shared、public 几个平级目录，各自对应应用的不同运行阶段。

app 目录是浏览器应用的主场。assets 放构建工具要处理的资源，components 放 Vue 组件。composables 收组合式函数，utils 放通用函数。

再往下，pages 走文件路由，layouts 给页面当外壳。middleware 挂在导航前，plugins 在应用创建时执行。这样切分之后，看一个目录名基本就能猜到里面装什么。

app 里还有四个单文件。app.vue 是根组件，app.config.ts 暴露响应式配置，error.vue 决定报错时显示什么，spa-loading-template.html 是关掉服务端渲染后的加载画面。目录结构页面把它们和上面的子目录列在同一层。

## 根目录里其余位置

public 目录里的文件按原名直接提供，构建过程不会改动它们。robots.txt 和 favicon.ico 这类必须保持文件名的东西适合放这里。

server 目录归 Nitro 管。api 与 routes 放服务端路由，middleware 在路由处理前运行，plugins 在服务器创建时加载，utils 放只在服务端用的函数。

shared 是少数两端都能引用的位置，Vue 应用和 Nitro 服务器都可以从这里取代码。test 是官方建议放测试的地方，单元测试、运行时测试和端到端测试都放这里。

content 目录要装了 Nuxt Content 模块才生效，它用 Markdown 文件搭出文件式内容管理。modules 放本地模块，layers 里的分层会自动注册，用来共享组件、组合式函数和配置。

## 三个点文件各管一段

根目录有三个容易略过的文件。nuxt.config.ts 是主配置，扩展名可以是 js、ts 或 mjs。.nuxtrc 提供另一种写法，适合放全局设置。至于 .nuxtignore，它让构建阶段跳过根目录里指定的文件。

主配置变化时 Nuxt 会做一次完整重启，.env、.nuxtignore 和 .nuxtrc 的变动也触发同样的行为。调试配置时改完不用手动重启，但要知道当前状态会被重置。

## 自查

- [ ] 能说出根目录由 nuxt.config.ts 的位置决定
- [ ] 能列出 app 目录下的八个子目录
- [ ] 能区分 public 与 assets 的处理方式
- [ ] 知道 server 与 shared 分别服务哪一端
- [ ] 说得出三个点文件各自的用途
- [ ] 了解配置变动会触发完整重启

## 下一篇

051 - 路径别名与 srcDir：~、~~、#build 各指到哪一层

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure
- https://nuxt.com/docs/4.x/directory-structure/nuxt-config
- https://nuxt.com/docs/4.x/directory-structure/nuxt
- https://nuxt.com/docs/4.x/directory-structure/output
