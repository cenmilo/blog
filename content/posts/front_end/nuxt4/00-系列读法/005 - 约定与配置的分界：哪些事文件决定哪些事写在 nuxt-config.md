---
url: /posts/20a994440210cc6067c90be0cc8c2798/
title: 005 - 约定与配置的分界：哪些事文件决定哪些事写在 nuxt-config
date: 2026-10-13T11:00:00+08:00
updated: 2026-10-13T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 把决策分在两处，一处是文件位置形成的约定，一处是根目录的 nuxt.config。介绍页说明约定与有主见的目录结构负责自动化重复工作，配置文件仍可定制并覆盖默认行为。nuxt.config 页写明扩展名可以是 js、ts 或 mjs，defineNuxtConfig 全局可用，改动主配置、.env、.nuxtignore 与 .nuxtrc 会触发完整重启。配置 API 给出若干默认值，ssr 为 true，imports.scan 为 true，imports.global 为 false，typescript.strict 为 true 而 typeCheck 为 false。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="005 封面 配置分界" alt="文件树与配置文件示意" style="max-width:100%;border-radius:8px;"/>

## 分界来自两句话

我把介绍页和 nuxt.config 页对照着读，找到分界的两侧。介绍页说 Nuxt 用约定和有主见的目录结构自动化重复工作，让开发者专注推进功能，配置文件仍然可以定制并覆盖默认行为。nuxt.config 页说整个应用用一个文件配置，扩展名可以是 js、ts 或 mjs。

两句合起来就是一条线。文件放哪里决定它是什么，配置文件决定它怎么运行。

## 文件位置决定什么

目录结构页写明，根目录是放 nuxt.config.ts 的那一层，app 目录是应用主体。app/pages 下的文件结构生成路由，app/components 里的文件成为可用组件，app/composables 与 app/utils 里的函数进入自动导入，app/middleware 在导航前运行，app/plugins 在应用创建时加载。

server 目录另有一套。server/api 生成接口路由，server/routes 生成服务端路由，server/middleware 在服务端路由处理前运行。shared 目录放应用与服务端共用的代码，public 目录里的文件按原名提供且不经过构建处理。

这些都由位置产生，不需要在某处登记名字。判断一件事归不归约定，看它能不能只靠移动文件就生效。

## 配置决定什么

配置 API 里能找到另一类决策。ssr 决定是否渲染 HTML，默认值为 true。routeRules 给匹配的路由分配缓存与重定向等规则。modules 与 plugins 数组登记要加载的扩展，extends 从本地或远程来源扩展项目。runtimeConfig 放运行时配置，只有 public 与 app 下的键会暴露给客户端。

构建与类型也在这里调。builder 选打包器，imports 管自动导入，components 管组件扫描目录，typescript 管类型相关选项。这些都不由文件位置决定，只能在配置里写。

## 默认已经覆盖多数场景

配置 API 列了不少默认值，读一遍能省掉很多多余配置。imports.scan 默认为 true，imports.global 默认为 false。typescript.strict 默认为 true，而 typescript.typeCheck 默认为 false。components 的扫描目录包含 ~/components/global 与 ~/components，前者被标为全局组件。

app.baseURL 默认是根路径，buildAssetsDir 默认是 /_nuxt/。runtimeConfig.app 里带 buildId、baseURL、buildAssetsDir 与 cdnURL，这些值会在运行时被同名环境变量覆盖。写配置前先核对默认值，能避免把默认行为又手写一遍。

## 最小配置与热重启

nuxt.config 页给出的最小写法是导出一个 defineNuxtConfig 包裹的对象。这个 helper 全局可用，不需要 import，也可以显式从 nuxt/config 引入。

同一页提醒，Nuxt 检测到主配置文件、.env、.nuxtignore 或 .nuxtrc 发生变化时会做一次完整重启。这解释了为什么改配置不像改组件那样热更新，也提醒你把不同环境的变量放进 .env 而不是直接改配置文件。

## 覆盖默认行为的几个口子

约定几乎都配着开关。自动导入页写明，把 imports.autoImport 设为 false 会完全关闭自动导入，仍可用 #imports 显式引入。把 imports.scan 设为 false 时，框架自带的 ref 与 computed 仍然自动导入，自己的组合式函数则要手写 import，官网提醒这会破坏图层的覆盖特性。组件单独由 components.dirs 管，把它设为空数组就不再扫描你自己的 components 目录，但模块加入的组件不受影响。

## 自查

- [ ] 路由与组件名由位置决定还是由配置决定
- [ ] defineNuxtConfig 需不需要 import
- [ ] 改 .env 会不会触发完整重启
- [ ] 类型检查默认是开还是关
- [ ] imports.scan 设为 false 时框架自带的 ref 还能自动导入吗
- [ ] runtimeConfig 里哪些键会暴露给客户端

## 下一篇

006 - 代码风格这一页在讲什么：一条命令装 ESLint 规则文件自动生成

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/nuxt-config
- https://nuxt.com/docs/4.x/directory-structure
- https://nuxt.com/docs/4.x/api/nuxt-config
- https://nuxt.com/docs/4.x/getting-started/introduction
- https://nuxt.com/docs/4.x/guide/concepts/auto-imports
