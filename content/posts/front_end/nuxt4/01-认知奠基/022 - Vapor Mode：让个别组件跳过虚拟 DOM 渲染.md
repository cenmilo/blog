---
url: /posts/7a8901bf9b1944d2d99af35e9cb34bf4/
title: 022 - Vapor Mode：让个别组件跳过虚拟 DOM 渲染
date: 2026-10-19T10:00:00+08:00
updated: 2026-10-19T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：依据 Vue 官方仓库的说明，交代 Vapor 是 Vue 的一个变体，提供不依赖虚拟 DOM 的渲染，其仓库定位、当前开发位置与可用实验入口，并说明 Nuxt 官方实验特性文档目前未收录对应开关。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="022 封面 Vapor 渲染" alt="渲染管线示意" style="max-width:100%;border-radius:8px;"/>

## 它能确认的部分

把 Vue 官方仓库的说明和 Nuxt 的实验特性文档对着读，这一讲能确认的东西不多，但边界很清楚。

Vue 官方把 Vapor 定义成 Vue 的一个变体，它提供不依赖虚拟 DOM 的渲染。仓库的自我描述写明它是一个 Vue 变体，提供 without the Virtual DOM 的渲染方式。这是这一讲最扎实的一条事实。

同一份说明里还有一条同样重要的提醒。仓库写明它目前的正向开发已经转到 core 仓库的 vapor 分支上，并说明这个仓库现在不再维护。也就是说，支持与实验的入口在 Vue 核心一侧，而不是这个独立仓库。

## 这个仓库是什么

官方把它讲清楚了两层身份。它是 vuejs/core 的一个 fork，用来研究和开发无虚拟 DOM 模式。它同时给出两个可以动手的在线入口，Vapor Playground 和 Vapor Template Explorer，让你不装任何东西就能看编译结果。

团队构成也列在仓库里。Evan You 是 Vue.js 与 Vue Vapor 的创造者，Kevin Deng 是 Vue Vapor 的创造者，后面还列了几位活跃贡献者。许可证是 MIT。

## 为什么这一讲写短

Nuxt 的实验特性文档我通读了一遍，里面没有 Vapor 这一项，也没有对应的开关名。Vue 官方站上指向的独立 Vapor 指南路径已经返回页面不存在。

在这个情况下，凡是涉及具体版本号、配置键名、限制清单的说法，我都不会写进来。这些需要官方文档明确给出才能负责，凭二手材料拼出来的细节只会让排错更难。

能带走的结论是两条。Vapor 属于 Vue 的渲染变体方向，核心开发在 core 的 vapor 分支。要跟进它的用法，看 Vue 核心仓库和官方提供的两个在线入口，比看任何转述可靠。

## 自查

- [ ] 能否说出 Vapor 在 Vue 官方仓库里的定义
- [ ] 当前开发位置在哪个仓库的哪条分支
- [ ] Playground 和 Template Explorer 分别是什么
- [ ] Nuxt 实验特性文档是否收录了 Vapor 开关
- [ ] 为什么这一讲没有写具体配置键名和限制清单
- [ ] 跟进 Vapor 用法应看哪两个官方在线入口

## 下一篇

023 - 装之前先确认三件事：Node 版本、编辑器、终端

## 本文依据

- https://github.com/vuejs/vue-vapor
- https://github.com/vuejs/core
- https://nuxt.com/docs/4.x/guide/going-further/experimental-features
