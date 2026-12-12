---
url: /posts/09b5d42fd34d4a3552e36bbbb6f780e9/
title: 069 - test 目录：为什么 Nuxt 不扫描它，默认带类型上下文的又只有两个子目录
date: 2026-12-08T09:00:00+08:00
updated: 2026-12-08T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1522252234503-e356532cafd5?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：test 目录是 Nuxt 推荐的测试位置，但 Nuxt 不按 app 或 server 那样扫描它，运行器和布局由项目自己决定。常见布局把测试分成 test/unit、test/nuxt 与 test/e2e，分别对应 Node 环境、Nuxt 环境和运行中的应用。默认进入 Nuxt 应用 TypeScript 上下文的只有 test/nuxt 与 tests/nuxt，这些文件能识别 Nuxt 别名和自动导入类型。其他目录要手动加入 typescript.tsConfig.include，路径基准是生成的 .nuxt/tsconfig.json，单元测试不应依赖 Nuxt 运行时特性。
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

<img src="https://images.unsplash.com/photo-1522252234503-e356532cafd5?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="069 封面 测试目录" alt="代码与测试界面示意" style="max-width:100%;border-radius:8px;"/>

## 推荐位置与扫描边界

`test` 目录是官方推荐的测试位置，可以放单元测试、Nuxt 运行时测试和端到端测试。Nuxt 不会像扫描 `app` 或 `server` 那样扫描它，运行器和目录布局由项目自己选择，官方通常配合 `@nuxt/test-utils`。

这条区别会改变使用方式。组件放进 `app/components` 会自动导入，服务端路由放进 `server/api` 会生成路由，测试放进 `test` 不会让 Nuxt 自动运行任何东西。

## 常见布局

官方给出的布局按运行环境分开。`test/unit` 放不依赖 Nuxt 运行时的快速 Node 测试，`test/nuxt` 放需要 Nuxt 运行时的测试，`test/e2e` 放针对运行中应用的端到端测试。

Vitest 配置也对应这三类 project。`unit` 和 `e2e` 使用普通 Node 环境，`nuxt` 使用 `defineVitestProject` 创建的 Nuxt 环境。官方说明 `defineVitestProject` 只用于 Nuxt 环境测试，端到端测试仍按普通 Node project 配置。

一个测试文件只能匹配一个 project。官方还提醒不要把 `@nuxt/test-utils/runtime` 和 `@nuxt/test-utils/e2e` 放进同一个文件，因为两者需要不同环境。用 `// @vitest-environment` 注释切换环境也不够，它不会带来 `defineVitestProject` 配好的 Vite 插件。

## 默认类型上下文

默认只有 `test/nuxt` 和 `tests/nuxt` 里的测试文件进入 Nuxt 应用 TypeScript 上下文。这些文件能识别 `~/`、`@/`、`#imports` 这些 Nuxt 别名，TypeScript 也能看到应用里可用的自动导入类型。

`test/unit` 不在默认范围内。单元测试不应依赖自动导入或组合式函数这类 Nuxt 运行时特性，这条限制与它所在的 Node 环境一致。

如果其他目录里的测试只需要从源码导入函数，例如 `~/utils/helpers`，可以在 `nuxt.config.ts` 里加入 `typescript.tsConfig.include`。官方示例写的是 `../test/other-nuxt-context/**/*`，路径基准是生成的 `.nuxt/tsconfig.json`，不是项目根目录。

## 自查

- [ ] `test` 目录会被 Nuxt 自动扫描吗
- [ ] 三个常见测试目录分别使用什么环境
- [ ] 哪些目录默认进入 Nuxt 应用 TypeScript 上下文
- [ ] `typescript.tsConfig.include` 的路径以哪里为基准
- [ ] 单元测试能否依赖自动导入
- [ ] 一个测试文件能否同时匹配多个 Vitest project

## 下一篇

070 - content 目录：markdown 放进去了，为什么还是 404

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/test
- https://nuxt.com/docs/4.x/getting-started/testing
- https://nuxt.com/docs/4.x/directory-structure
