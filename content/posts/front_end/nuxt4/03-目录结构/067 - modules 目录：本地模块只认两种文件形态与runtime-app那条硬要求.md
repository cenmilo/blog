---
url: /posts/8831d4d6ce53a25cb230285136cb8c90/
title: 067 - modules 目录：本地模块只认两种文件形态与runtime-app那条硬要求
date: 2026-12-06T09:00:00+08:00
updated: 2026-12-06T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1531482615713-2afd69097998?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 会自动注册 modules 目录中的本地模块，匹配的文件形态只有 modules/*/index.ts 与 modules/*.ts，不必在 nuxt.config 中重复声明。本地模块可用 nuxt/kit 的 defineNuxtModule 定义，createResolver 解析自身文件，addServerHandler 注册 API 路由，addComponentsDir 注册组件目录。模块需要放进 runtime/app 的文件包括组件、页面、组合式函数以及通常位于 app 目录的其他文件，这样类型检查才正确。执行顺序为先加载 nuxt.config 中的模块，再按字母序执行 modules 目录中的模块。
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

<img src="https://images.unsplash.com/photo-1531482615713-2afd69097998?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="067 封面 本地模块" alt="团队协作与模块开发示意" style="max-width:100%;border-radius:8px;"/>

## 两种文件形态

`modules` 目录用于自动注册本地模块。官方给出的匹配模式只有两种，`modules/*/index.ts` 和 `modules/*.ts`。放到这个目录里的本地模块不必再写进 `nuxt.config` 的 `modules` 数组。

这条规则限定了入口文件的形态。一个模块可以是单个 `.ts` 文件，也可以是带 `index.ts` 的子目录。其他文件名不会进入这条自动注册规则。

官方示例中的模块从 `nuxt/kit` 导入 `defineNuxtModule`。这个子路径专门用于本地模块，项目不需要另外把 `@nuxt/kit` 加进依赖。

## 模块能注册什么

模块定义里可以先写 `meta.name`，再在 `setup` 中用 `createResolver(import.meta.url)` 得到解析器。这个解析器按模块文件的位置解析路径，适合指向模块自带的运行时文件。

官方示例用 `addServerHandler` 注册 `/api/hello`，处理器放在模块的 `runtime/api-route.ts`。Nuxt 启动时这个模块会被注册，路由也随之可用。

`addComponentsDir` 可以注册组件目录。官方示例把 `runtime/app/components` 加入扫描，并开启 `pathPrefix`，让模块组件带上前缀，避免与项目代码或其他模块的组件撞名。

Nuxt Kit 的模块文档还说明 `defineNuxtModule` 会合并默认选项与用户选项，安装声明的 hooks，并调用可选的 `setup`。模块可以用 `meta.configKey` 定义配置键，用户把这个键设为 `false` 时，模块的 `setup` 不会运行。

## runtime-app 这条要求

官方在 modules 页面写明，组件、页面、组合式函数以及通常放在 `app` 目录的其他文件，都需要放进 `modules/your-module/runtime/app`。这样做是为了让它们能被正确类型检查。

这条要求给出了目录归属。模块自己携带的运行时文件跟模块入口放在一起，API 处理器可以放在 `runtime` 下，Vue 应用那一侧的文件则继续按 `app` 目录的习惯组织，只是整体挪到 `runtime/app` 里面。

## 执行顺序

Nuxt 先加载 `nuxt.config.ts` 中定义的模块，再执行 `modules` 目录中找到的模块。本地模块按字母序执行。

要调整这个顺序，可以在目录名或文件名前加数字。官方示例用 `1.first-module/index.ts` 与 `2.second-module.ts` 表示这种写法，前缀数字参与了字母序排序。

## 自查

- [ ] 本地模块自动注册匹配哪两种文件形态
- [ ] 为什么本地模块可以直接从 `nuxt/kit` 导入工具
- [ ] `createResolver` 解决什么问题
- [ ] `addServerHandler` 与 `addComponentsDir` 分别注册什么
- [ ] 模块里的 Vue 应用文件应该放在哪个目录
- [ ] 本地模块按什么顺序执行

## 下一篇

068 - layers 目录：自动注册、每层都要有 nuxt.config 与优先级阶梯

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/modules
- https://nuxt.com/docs/4.x/api/kit
- https://nuxt.com/docs/4.x/api/kit/modules
