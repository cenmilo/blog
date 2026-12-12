---
url: /posts/e5fcd9d314b60e4b17f7c47bc2325b75/
title: 020 - Nuxt 术语表：文档里那些高频词到底指什么
date: 2026-10-18T11:00:00+08:00
updated: 2026-10-18T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：按 Nuxt 官方渲染、部署、自动导入、图层与运行时配置文档，把高频术语对齐到官方原话，覆盖渲染方式、架构产物、代码组织与版本频道四类，并标出三组容易混淆的同名概念。
categories:
  - 前端开发
tags:
  - nuxt4
  - 认知奠基
  - 原理
  - 构建
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="020 封面 术语对照" alt="词条与释义排列表" style="max-width:100%;border-radius:8px;"/>

这一篇不引入新知识，把前面几讲和官方文档里反复出现、又很少集中解释的词对齐放在一起。读到后面的篇目遇到拿不准的词，回这一页查一遍，查到能用自己的话说出来为止。

## 渲染这一组名字

官方默认用的是通用渲染。浏览器请求一个开启通用渲染的 URL 时，Nuxt 在服务端环境运行 Vue 代码，返回渲染完整的 HTML。等 HTML 下载完，曾在服务端跑过的同一份 JavaScript 在客户端再运行一次，启用交互并把监听器绑定到 HTML 上，这一步叫水合。水合完成后，页面才能用上动态界面和页面过渡。一份代码在两侧各跑一遍，这就是通用这个词的含义。

SSR 是服务端渲染的缩写，Nuxt 默认内置，官方说你不必自己配一台服务器。和它相对的是客户端渲染，配置里把 ssr 设为 false 就切过去，官方建议这时在 app/spa-loading-template.html 放一个加载屏。

预渲染和静态托管是另一回事。用 nuxt generate 或 nuxt build --prerender 部署到静态托管时，Nuxt 默认把每个页面渲染成单独的静态 HTML 文件。混合渲染则按路由定义缓存规则，决定服务器对新请求怎么响应，官方给的例子里首页预渲染、商品页 swr、后台 ssr 为 false。

边缘侧渲染容易和 SSR 混。官方说它让渲染通过 CDN 的边缘服务器、更靠近用户来进行，并且点明它更像一个部署目标，而非一种真正的渲染模式。

这几组里最容易混的是预渲染和混合渲染。前者整站都在构建期变成 HTML，后者按每条 URL 决定这次怎么响应。

## 架构与产物

Nitro 是 Nuxt 的服务端引擎。官方介绍说它在构建时把应用和服务端一起打进一个 .output 目录，产物经过压缩、移除 Node.js 模块，polyfill 除外，因此能部署在多种运行时上。产物目录文档说 Nuxt 为生产构建创建 .output，用它部署，不该碰里面的文件。

和它配对的几个名字也常出现。h3 是 Nitro 内部使用的 HTTP 层，$fetch 是全局可用的请求辅助函数，在浏览器里发 API 调用，在服务端直接调函数，省掉一次额外调用。官方部署文档里启动服务的命令指向 .output/server/index.mjs，末尾的 .mjs 后缀是在明确告诉 Node 按原生 ESM 加载。

载荷这个词值得先记牢。官方说 Nuxt 在服务端渲染页面时，会把 useAsyncData 和 useFetch 的取数结果以及 useState 的状态序列化进 payload，让客户端不必重新取数就能水合。它解释了为什么水合不会重复请求，也解释了为什么函数、Set、Map 和组件实例进不了这份数据，它们在序列化那一步就过不去。

## 代码组织这一组

约定这个词指 Nuxt 用有主见的目录结构自动化重复工作，配置文件仍可以定制并覆盖默认行为。自动导入是约定的一部分，在自己的目录里写组合式函数和组件，不用写 import 就能用，同时保留 tree-shaking 和优化后的包。

图层来自 layers 目录。官方说这个目录允许组织并共享可复用的代码、组件、组合式函数和配置，目录内的层会被自动注册进项目，还能用 extends 从本地目录、npm 包或远程仓库扩展。

同名的两组中间件最容易认错。路由中间件运行在 Nuxt 应用的 Vue 部分，不会为 /api 这样的服务端路由运行。服务端中间件在 Nitro 一侧对每个请求执行，生命周期文档特别说它不该返回值，从中间件返回值会终止请求并把该值当响应发出，一般应避免。

## 版本与实验频道

nightly 频道由仓库最新提交直接构建，官方说当一个提交合并进主分支并通过全部测试后才触发自动发布，仅在 nightly 才有的特性会在文档里用 alert 标出。experimental 下的选项是官方允许出现破坏性变更的地方，用之前要知道它可能随时改名或改行为。future.compatibilityVersion 则是提前采用未来默认行为的开关。

三组长得像的词，我在这里点一下，读到对应篇目时会有印象。模块是构建期顺序执行的异步函数，插件在应用创建时运行，放在 app/plugins 下。路由中间件在 Vue 侧，服务端中间件在 Nitro 侧，运行时机和能不能返回值都不同。runtimeConfig 的值可被 NUXT_ 环境变量覆盖、私有键只在服务端，app.config.ts 里的值则是构建期确定的公开值，不能被环境变量覆盖。

## 自查

- [ ] 能否用自己的话说出通用渲染与水合的关系
- [ ] 预渲染和混合渲染的关键差别是否记住
- [ ] 为什么说边缘侧渲染更像部署目标
- [ ] 载荷里放不下函数与 Map 的原因是什么
- [ ] 两组中间件各运行在应用的哪一部分
- [ ] 三组同名词的区分是否能各用一句话说清

## 下一篇

021 - 项目从哪来：create nuxt 的模板、参数与非交互模式

## 本文依据

- https://nuxt.com/docs/4.x/guide/concepts/rendering
- https://nuxt.com/docs/4.x/getting-started/deployment
- https://nuxt.com/docs/4.x/guide/concepts/auto-imports
- https://nuxt.com/docs/4.x/getting-started/layers
- https://nuxt.com/docs/4.x/guide/concepts/nuxt-lifecycle
- https://nuxt.com/docs/4.x/guide/going-further/runtime-config
