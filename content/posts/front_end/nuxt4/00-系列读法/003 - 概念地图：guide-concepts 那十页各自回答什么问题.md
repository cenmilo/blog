---
url: /posts/3b35bb7a5f77e06782204f26dee03bde/
title: 003 - 概念地图：guide-concepts 那十页各自回答什么问题
date: 2026-10-13T09:00:00+08:00
updated: 2026-10-13T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：官网 concepts 概念区收录若干原理页，本讲按页面逐条说明它回答的问题，覆盖 Vue 开发、自动导入、模块、渲染、服务引擎、生命周期、服务端组件、TypeScript、ESM 与代码风格。每页给出一句可记忆的定义，并区分概念页讲原因、目录页讲位置的分工，帮助读者按问题定位该读哪一页。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="003 封面 概念地图" alt="地图与文档页面示意" style="max-width:100%;border-radius:8px;"/>

## 概念页按问题来读

介绍页建议把每个概念都读一遍，以建立对 Nuxt 能力与各包范围的完整视野。我把 concepts 那组页面逐页点开，发现每一页其实都在回答一个固定问题。按问题记，比按名字记更不容易迷路。下面用一句话给出每页的问题，再补上官网在该页写明的要点。

## 写 Vue 与自动导入

vuejs-development 回答在 Nuxt 里写 Vue 有什么不同。它说 Nuxt 集成 Vue 3，对单文件组件提供零配置体验和热模块替换，app/components 里的组件不用导入就能用，没被用到的组件不进生产代码。这一页还给出实验性的 Vapor Mode，需要 Vue 3.6 以上，采用互操作模式，可以通过 vue.vapor 开启。

auto-imports 回答为什么可以不写 import。它说明 Nuxt 自动导入组件、组合式函数和 Vue API，并保留类型与 IDE 补全。这一页里更要紧的是另一条规则，组合式函数要在正确的上下文里同步调用，否则会看到 Nuxt instance is unavailable 的报错。

## 模块与渲染

modules 回答扩展 Nuxt 的正道是什么。模块是 nuxt dev 或 nuxt build 时依次执行的异步函数，能覆盖模板、配置加载器、加入 CSS 库，并作为 npm 包分发，加进 nuxt.config 的 modules 数组即可使用。

rendering 回答页面由谁变成 HTML。官网列出通用渲染、客户端渲染、混合渲染和边缘侧渲染四种，默认是通用渲染。服务端先返回完整 HTML，浏览器下载后再由 Vue 接管并挂载事件，这一步叫水合。

## 服务引擎与生命周期

server-engine 回答 Nitro 是什么、后端能力从哪来。API 路由与中间件由它提供，内部用 h3，处理器可以直接返回对象或数组，服务端还能通过 $fetch 直接调用路由以省掉一次请求。

nuxt-lifecycle 回答一次请求按什么顺序执行。服务端从 Nitro 插件开始，依次经过中间件、应用插件、路由校验、页面渲染，最后输出 HTML。浏览器端再跑插件、挂载应用并完成水合。它给的是顺序，调试时知道某段代码排在第几站很有用。

## 服务端组件、类型与代码风格

server-components 回答怎么让某个组件只在服务端渲染。给组件加 .server 后缀即可，底层用 NuxtIsland，组件的 JavaScript 不进客户端包。这一页标注为实验功能，组件 Islands 默认是 auto，出现服务端组件时自动启用。

typescript 回答类型从哪来、检查要不要开。类型自动生成并放在 .nuxt 目录，默认不做类型检查，检查需要另装 vue-tsc 并运行 nuxt typecheck。

esm 回答引一个库就报语法错误怎么办。Nuxt 使用原生 ES 模块，官网建议把库文件改成 .mjs 结尾，或用 build.transpile 与 alias 处理旧包。code-style 回答推荐的代码规范怎么装。用 npx nuxt add eslint 即可生成 eslint.config.mjs。

## 概念页与目录页的分工

概念页讲原因，目录页讲位置。目录结构页把 app 下的子目录逐个说明职责，components 放 Vue 组件，composables 放组合式函数，pages 做基于文件的路由，plugins 在应用创建时使用。官方在这两处各写一次，读法是先看目录页知道东西放哪，再进概念页知道为什么这么放。后面几篇就按这个配对推进。

## 自查

- [ ] concepts 那组页面里，有几页是讲原理的
- [ ] 自动导入页里那条关于调用上下文的规则是什么
- [ ] 模块在 nuxt dev 与 nuxt build 时以什么形式执行
- [ ] 水合发生在渲染流程的哪一步
- [ ] 类型生成与类型检查分别由什么负责
- [ ] 概念页与目录页各自回答什么问题

## 下一篇

004 - 渲染方式先认全名字：同构渲染、客户端渲染、混合渲染与边缘渲染

## 本文依据

- https://nuxt.com/docs/4.x/guide/concepts/vuejs-development
- https://nuxt.com/docs/4.x/guide/concepts/auto-imports
- https://nuxt.com/docs/4.x/guide/concepts/modules
- https://nuxt.com/docs/4.x/guide/concepts/rendering
- https://nuxt.com/docs/4.x/guide/concepts/server-engine
- https://nuxt.com/docs/4.x/guide/concepts/nuxt-lifecycle
- https://nuxt.com/docs/4.x/guide/concepts/server-components
- https://nuxt.com/docs/4.x/guide/concepts/typescript
- https://nuxt.com/docs/4.x/guide/concepts/esm
