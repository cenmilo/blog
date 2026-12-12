---
url: /posts/7e940cf39a0de4e960f0b622e011f2f3/
title: 011 - Nuxt 和 Vue 怎么分工：哪些能力是框架加的
date: 2026-10-15T11:00:00+08:00
updated: 2026-10-15T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：按 Nuxt 官方对分工的说明划分边界，组件语法、响应式与生命周期沿用 Vue 的规矩，组件自动导入、文件路由与 SSR 友好的取数组合式函数由 Nuxt 增加，并补充自动导入的上下文限制这一初学者常见报错来源。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="011 封面 框架分工边界" alt="两块拼图对接示意" style="max-width:100%;border-radius:8px;"/>

## 官方对分工怎么说的

Nuxt 简介页里有一句可直接当作分界线的话，Nuxt 使用 Vue.js，并增加了组件自动导入、基于文件的路由，以及为 SSR 友好使用准备的组合式函数等功能。

这一句把能力分成两边。组件内部怎么写属于 Vue，少写 import、文件即路由、取数要考虑服务端渲染属于 Nuxt。我把这句话和 Vue 的简介页对着读，发现凡是不在这些新增清单里的，基本都还是 Vue 自己的规矩。

## 组件内部完全照 Vue 的来

Nuxt 没有发明新的组件语法。它对单文件组件的定义直接沿用 Vue 的说法，SFC 把组件的标记、逻辑与样式封装在一个文件里，Nuxt 为它提供零配置体验并带热模块替换。

这半句里也藏着分工，封装是 Vue 的定义，零配置和热更新是 Nuxt 加的。组件内部的 props、emit、插槽、`<script setup>` 和生命周期钩子，全部照 Vue 文档写。

官方本身也说明，使用 Nuxt 并不要求对 Vue 有深入知识，但建议读一遍 Vue 文档并过几个示例。这句话提示了学习顺序，先把应用跑起来，再回头补组合式 API，比反过来容易。

## 改动一 组件自动导入且未用的不进包

自动导入页给出了两层事实。在 app/components 目录里创建的每个 Vue 组件都能在项目里直接使用而无需导入，同时如果一个组件在任何地方都没有被使用，它就不会进入生产代码。

大多数人只记住了第一层。第二层说明自动导入保留了 tree-shaking 的效果，写起来省了 import，产物却没有因此变大。这和传统的全局注册不同，官方特意指出全局声明之外，Nuxt 保留了类型、IDE 补全和提示。

由此得出一个判断方法，某组件有没有真的被打进产物，看构建结果，不要看模板里有没有写 import。这两件事在 Nuxt 里已经解绑。

## 改动二 页面文件就是路由

路由页说 Nuxt 使用 app/pages 目录和命名约定，用官方的 Vue Router 库创建映射到文件的路由。

用的是官方 Vue Router，这点决定了后续很多行为。useRouter 的表现与 vue-router 提供的一致，命名路由和 params 这些概念可以直接沿用 Vue Router 的文档，路由中间件不传 next 而是通过返回值决定去向。

代价也在这里，页面对应哪个 URL 由文件位置决定。路由出了错，先看目录结构，再谈配置。目录即路由这件事在自动导入页也有对应，app/components、app/composables、app/utils 三个目录分别负责组件、组合式函数和工具函数的自动导入。

## 改动三 为服务端渲染准备的取数

第三项是分工的真正分水岭。纯 Vue 里调接口就是发一个 fetch，没有在哪一侧执行的问题。Nuxt 提供的是专门的取数组合式函数，用来处理 SSR 兼容的数据获取，并带不同策略。

服务端和客户端的数据一致这件事，官方放在水合那部分讲。用 useAsyncData 或 useFetch 能让服务端拿到的数据在水合时被复用，避免重复请求，新请求只在注水之后触发，从而避免水合错误。

## 同样是自动导入 约束并不相同

自动导入页特别提醒，Vue 的响应式 API 和生命周期钩子由 Nuxt 自动导入，Nuxt 自己的很多内置组合式函数则依赖正确的调用上下文。

原文的说明是，除了极少数例外，你不能在 Nuxt 插件、路由中间件或 Vue 的 setup 函数之外使用它们，而且必须同步使用，不能在调用组合式函数之前 await。Vue 的 ref、computed 在组件里随意用，Nuxt 那批大多有位置要求。

这就是纯 Vue 里不存在的那条新约束。官方明确说，看到 Nuxt instance is unavailable 这样的报错，通常意味着你在 Vue 或 Nuxt 生命周期的错误位置调用了组合式函数。它更像调用位置的问题，而不是依赖版本的问题。

同一页还给了一个改正示例，在 composables 文件里，把 useRuntimeConfig 的调用放进导出的组合式函数内部，而不是写在模块顶层。前者被调用时处在正确的生命周期，后者在模块求值时就执行，拿不到上下文。

## 自查

- [ ] 能否说出哪部分组件语法完全属于 Vue
- [ ] 自动导入的两层事实是否都记住了
- [ ] 文件路由带来的一条代价是什么
- [ ] SSR 兼容的取数解决的是哪一类问题
- [ ] 组合式函数的调用位置限制是否理解
- [ ] 报错 Nuxt instance is unavailable 时应先检查什么

## 下一篇

012 - 一次构建产出三样东西：客户端包、服务端程序、静态文件

## 本文依据

- https://nuxt.com/docs/4.x/getting-started/introduction
- https://vuejs.org/guide/introduction.html
- https://nuxt.com/docs/4.x/guide/concepts/auto-imports
- https://nuxt.com/docs/4.x/getting-started/routing
- https://nuxt.com/docs/4.x/guide/concepts/rendering
