---
url: /posts/5c6aa340242590d30986636e2000b4db/
title: 049 - nuxt build-module：模块的构建、打包与类型声明
date: 2026-10-28T10:00:00+08:00
updated: 2026-10-28T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt build-module 运行 @nuxt/module-builder，在项目根生成 dist 目录，放着模块的完整构建。它是项目里的 nuxt-build-module 二进制，不是 CLI 自带命令。四个开关默认都是 false，--build 为分发构建、--stub 做开发存根、--sourcemap 生成映射、--prepare 准备本地开发。产物含 module.mjs、module.json 和 types.d.mts 等文件，输出只有 ES 模块。
categories:
  - 前端开发
tags:
  - nuxt4
  - CLI
  - 命令
  - 工具链
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="049 封面 模块构建" alt="构建 Nuxt 模块产物的目录" style="max-width:100%;border-radius:8px;"/>

## 它从哪来

前面几条命令构建的是应用，这一条构建的是模块本身。按 CLI 总览页的机制，CLI 不提供的命令会按项目里的 nuxt-<command> 二进制查找，build-module 跑的就是 @nuxt/module-builder 安装的 nuxt-build-module。

所以它要求项目里装了 @nuxt/module-builder，普通应用项目里跑不了。想看行为细节，权威来源是 module-builder 那份仓库，命令页末尾也把链接指向那里。

命令页的定义是，build-module 运行 @nuxt/module-builder，在 rootDir 里生成一个 dist 目录，里面是你的模块的完整构建，用途是在发布之前构建模块。

## 四个开关

用法如下，四个功能开关默认都是 false。

```sh
npx nuxt build-module [ROOTDIR] [--cwd=<directory>] [--logLevel=<silent|info|verbose>] [--build] [--stub] [--sourcemap] [--prepare]
```

--build 为分发而构建，--stub 给开发做存根而不真构建，--sourcemap 生成 source map，--prepare 为本地开发准备模块。--cwd 优先于 ROOTDIR，这点和总览页的全局规则一致，这里在单页里重申了一次。

这里没有 --prerender，也没有 --target，因为模块不是一个可运行的站点，预设和预渲染的概念不适用。

## dist 里有哪些文件

module-builder 的输出页给了这样一份布局。以 src/module.ts、src/runtime 加一个额外入口为例，dist 下有 module.mjs 和它的声明 module.d.mts，有承载模块元信息的 module.json，有根导出的类型入口 types.d.mts，还有额外入口打包出的 utils.mjs 与 utils.d.mts，加上逐文件转出的 runtime 目录。

输出只有 ES 模块。module.mjs 由 tsdown 打包 src/module.ts 得到，编译时按模块 engines.node 里的最低版本定语法。加 --sourcemap 或在 tsdown.config.ts 里设置，会在每个脚本旁生成映射文件。

## 类型声明怎么来

构建会对照模块自己的 .nuxt 生成声明，.ts 和 .vue 文件都覆盖，并写出类型垫片，让 nuxt.config 能对模块的选项和钩子给出补全。

types.d.mts 重导出 module.d.mts 的值和类型，并把模块的类型接进 Nuxt 自己的类型，.module 和 @nuxt/schema 的相应接口都会扩展。src/module.ts 没有导出 ModuleOptions 时，它从默认导出推出来。

runtime 目录下的文件逐个转出。脚本变成 .js 并带 .d.ts，.vue 去掉 TypeScript 后仍是 .vue，另带 .d.vue.ts 和 .vue.d.ts，样式会被压缩，测试和 story 文件不输出。构建结束还会打印一份体积报告。

构建模块本身要 Node 22.18、24.11 或 26 以上版本，并装上 tsdown 和 typescript。

## 自查

- [x] 说明这条命令靠哪个二进制运行
- [x] 写出它在 rootDir 生成 dist 这件事
- [x] 区分四个默认 false 的开关各管什么
- [x] 列全 dist 里的主要文件与模块格式
- [x] 说明声明和类型垫片的作用
- [x] 依据取自 nuxt.com 与 module-builder 官方仓库

## 下一篇

050 - 目录树全景：Nuxt 项目里每个位置各自决定什么

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/build-module
- https://nuxt.com/docs/4.x/api/commands/overview
- https://github.com/nuxt/module-builder
- https://github.com/nuxt/module-builder/blob/main/docs/6.output.md
