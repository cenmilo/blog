---
url: /posts/d0d697b0d7adc13deb5851cc1b8cb65f/
title: 010 - 不用 Nuxt 手写一个 Vue 单页应用，你要自己配哪些东西
date: 2026-10-15T10:00:00+08:00
updated: 2026-10-15T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：对照 Vue 官方的使用方式清单和 Vite 的构建说明，逐项列出脱离 Nuxt 自建单页应用时需要自己挑选并连线的路由、构建、热更新与类型配置，再和 Nuxt 默认给出的同类能力相互印证。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="010 封面 手写单页应用配置" alt="代码编辑器与开发中的网页" style="max-width:100%;border-radius:8px;"/>

## 从 createApp 开始算起

Vue 官方文档把 Vue 定义为构建用户界面的框架，它建立在标准的 HTML、CSS、JavaScript 之上，提供声明式和组件化的编程模型。文档举的最小例子只有几行，用 createApp 创建一个实例，再 mount 到一个挂载点上。

这个例子展示了 Vue 本体的两项核心能力，声明式渲染和响应性。前者让你用模板语法描述 HTML 输出，后者在状态变化时自动更新 DOM。装好 Vue 之后，你手上拿到的是模板和响应式这两样东西，离一个能上线维护的单页应用还有一段路。

官方还把 Vue 的用法分成了几档，从增强静态 HTML、嵌入 Web Components，到单页应用、服务端渲染、静态站点生成，再到桌面和移动端。单页应用只是其中一档，选这一档意味着后面几节里的东西都得自己凑齐。

## 单页应用那一档要补的清单

Vue 的用法文档专门写了单页应用这一节。它说这类应用需要前端承担复杂的交互、较深的会话和有状态逻辑，Vue 为此准备了客户端路由、构建工具链、IDE 支持、浏览器 devtools、TypeScript 集成和测试工具。

这些能力 Vue 以核心库和配套工具的形式提供，挑选、安装和把彼此连起来这件事留给使用者。同一份文档还提到，单页应用通常要求后端提供 API 接口。这一条容易被忽略，它意味着你要同时规划前端路由和后端接口两边。

单文件组件是另一处需要构建步骤的地方。官方简介说 .vue 文件把组件的逻辑、模板、样式放进同一个文件，是编写 Vue 组件的推荐方式，前提是项目配得上构建工具。没有构建步骤，这个文件浏览器读不懂。

## 路由和构建这两条线

路由这条线走 vue-router。Nuxt 官方路由页说得很直接，Nuxt 的路由建立在 vue-router 之上，从 app/pages 目录里的组件文件按文件名生成。手写单页应用时没有这层约定，routes 数组要自己写，动态参数和懒加载也要自己安排。同一页提到 Nuxt 默认给每个页面做动态导入，从而按路由拆分代码，手写时这份拆分同样要自己设计。

构建这条线，Vite 官方的 why 页面交代了它解决什么。早期工具会在浏览器显示任何内容之前处理整个应用，应用越大等得越久。Vite 把工作拆成两块，很少变动的依赖用原生工具预打包一次，经常改动的源码按原生 ESM 按需提供给浏览器，改一个文件就用热更新只替换那个模块。

这个页面还说明了生产环节的分工。未打包的 ESM 在开发时好用，上线时却会因为嵌套 import 带来大量网络往返，所以生产依然要打包。Vite 早期用 esbuild 做开发编译、用 Rollup 做生产优化，现在正把两者收拢到 Rolldown。手写项目要理解这套分工，才不会把开发时的快误当成生产时的快。

## 更长的那条线交给谁

Vue 官方的用法文档还写了服务端渲染。它说纯客户端的单页应用对 SEO 和首屏时间敏感的场景不合适，浏览器拿到的是一张大体空白的 HTML，要等 JavaScript 下载完才渲染内容。服务端渲染的做法规矩是先在服务端把 Vue 应用渲染成 HTML 字符串，客户端再接管成为可交互应用。

Nuxt 官方简介页给出的自动化清单正好覆盖了上面这些缺口。它列出基于文件的路由、代码分割、开箱即用的服务端渲染、自动导入、SSR 兼容的数据获取、零配置 TypeScript，以及配好的 Vite 构建工具。我把 Vue 的简介、用法、Vite 的 why 和 Nuxt 的简介几页对着读，发现自建单页应用的待办清单，几乎是逐条落在这份自动化清单里。

这也划清了两边各自负责的边界。Vue 提供的是声明式渲染和响应性这套内核，加上一组可选的配套工具。Nuxt 做的是把这些工具按一套目录约定预先连好，让你从写 .vue 文件开始。

## 自查

- [ ] 材料是否都能在文末的官方页面里找到对应说明
- [ ] 有没有把官方清单里没有的经历或数字写进来
- [ ] 路由和构建工具的区别是否按官方原话归纳
- [ ] 单文件组件需要构建步骤这一点是否来自 Vue 官方简介
- [ ] 服务端渲染的描述是否来自 Vue 用法文档
- [ ] 结尾是否只列了实际查阅并用到的官方地址

## 下一篇

011 - Nuxt 和 Vue 怎么分工：哪些能力是框架加的

## 本文依据

- https://vuejs.org/guide/introduction.html
- https://vuejs.org/guide/extras/ways-of-using-vue.html
- https://vite.dev/guide/why.html
- https://nuxt.com/docs/4.x/getting-started/introduction
- https://nuxt.com/docs/4.x/getting-started/routing
