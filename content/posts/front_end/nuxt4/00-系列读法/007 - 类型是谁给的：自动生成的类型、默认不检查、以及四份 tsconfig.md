---
url: /posts/e067dbe87fc3466d776d8d5d75c714ad/
title: 007 - 类型是谁给的：自动生成的类型、默认不检查、以及四份 tsconfig
date: 2026-10-14T10:00:00+08:00
updated: 2026-10-14T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：官方介绍页承诺零配置 TypeScript 支持，靠自动生成的类型与 tsconfig 写类型安全的代码。类型页给出两个常被读漏的事实。默认出于性能不在 nuxt dev 或 nuxt build 时检查类型，要检查需装 vue-tsc 与 typescript 并运行 nuxt typecheck，或设 typescript.typeCheck。类型文件生成在 .nuxt 目录，包含推荐基础配置、自动导入引用、API 路由类型与路径别名，运行 dev、build 或 nuxt prepare 时产出。Nuxt 用项目引用拆出 app、node、server、shared 四份 tsconfig，类型增强要放进对应目录。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="007 封面 类型系统" alt="类型定义与配置文件示意" style="max-width:100%;border-radius:8px;"/>

## 承诺的到底是什么

我把介绍页和类型页放在一起读。介绍页写的是零配置 TypeScript 支持，不用学 TypeScript 也能写类型安全的代码，靠的是自动生成的类型与 tsconfig。

注意措辞。承诺的是类型信息存在，并没有说类型会被检查。这一讲就把这两件事分开。

## 默认不检查类型

类型页第一句就说，出于性能原因，Nuxt 默认不在运行 nuxt dev 或 nuxt build 时检查类型。所以代码跑起来了但类型有错，属于默认行为。

要打开检查，官网给了两条路。一条是装依赖再跑命令，把 vue-tsc 与 typescript 装成开发依赖，官网特意提醒 vue-tsc 还不兼容 TypeScript 7，先装 TypeScript 6，然后执行 npx nuxt typecheck。另一条是配置，把 typescript.typeCheck 设为 true，也可以只写 build 或 dev，分别只在构建或只在开发时检查。

两条路适合不同场合。命令式放进 CI，构建前单独跑一次。配置式会让每次开发和构建都变慢，这正好是默认关掉它的原因。

## 类型生成在 .nuxt

Nuxt 项目依赖自动生成的类型才能正常工作。这些类型放在 .nuxt 目录，运行开发服务器或构建时生成，也可以手动执行 nuxt prepare 生成。

生成的 tsconfig 里有几样东西值得记住。推荐的基础 TypeScript 配置、对自动导入的引用、API 路由类型，以及 #imports、~/file、#build/file 这类路径别名。这解释了三件常让人困惑的事。自动导入为什么有类型，因为配置里引用了它。#imports 为什么能被识别，它是生成的别名而不是一个真实的包。刚克隆的项目为什么满屏报红，因为 .nuxt 还没生成，跑一次 dev、build 或 nuxt prepare 就好。

官网还有一条警告。Nuxt 模块也可能扩展这份配置，所以不推荐直接改根目录的 tsconfig.json，那样可能覆盖掉重要设置，要改应通过 nuxt.config.ts。

## 四份 tsconfig 上下文

执行 nuxt dev、nuxt build 或 nuxt prepare 时，Nuxt 会为应用不同部分生成多份配置。tsconfig.app.json 管 app 目录里的应用代码，tsconfig.node.json 管 nuxt.config.ts 以及不属于其它上下文的文件，tsconfig.server.json 管服务端代码，tsconfig.shared.json 管应用与服务端共享的类型和工具函数。为了向后兼容，.nuxt/tsconfig.json 仍然生成，但官网说它以后会移除。

官网给的理由是性能与 IDE 体验，项目引用让 TypeScript 把代码库拆成更小、更易管理的部分。

这里有一条会咬人的规则。项目被分成多个类型上下文后，类型增强必须放进正确的上下文，否则不会被识别。想增强 app 上下文就放 app 目录，server 的放 server 目录，两端共享的放 shared 目录。

## 严格检查是另一个开关

严格检查在启用 typescript.typeCheck 时默认开启，以提升类型安全性。正在把代码库迁到 TypeScript 的项目可以临时把 typescript.strict 设为 false。

两个开关的关系要摆正。typeCheck 决定要不要检查，strict 决定检查时有多严。迁移旧项目时一个合理的组合是打开 typeCheck、关掉 strict，先把错误收集出来再逐步收紧。

## 自查

- [ ] 能区分类型被生成与类型被检查这两件事吗
- [ ] 打开类型检查有哪两条路
- [ ] 生成的类型放在哪个目录
- [ ] #imports 是一个包还是一条路径别名
- [ ] 四份 tsconfig 分别对应哪些上下文
- [ ] 类型增强文件要放在哪些目录里才会被识别

## 下一篇

008 - 服务端组件与岛屿：第一次见到这两个词该记住什么

## 本文依据

- https://nuxt.com/docs/4.x/guide/concepts/typescript
- https://nuxt.com/docs/4.x/getting-started/introduction
- https://nuxt.com/docs/4.x/api/nuxt-config
- https://www.typescriptlang.org/docs/handbook/project-references.html
