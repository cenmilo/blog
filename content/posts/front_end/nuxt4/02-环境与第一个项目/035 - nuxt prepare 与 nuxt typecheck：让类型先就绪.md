---
url: /posts/53bdbabb2db0c11506c88402de83fb29/
title: 035 - nuxt prepare 与 nuxt typecheck：让类型先就绪
date: 2026-10-23T11:00:00+08:00
updated: 2026-10-23T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt prepare 创建 .nuxt 目录并生成类型，适合 CI 或作为 postinstall 命令。nuxt typecheck 运行 vue-tsc 或 Golar 检查全项目类型，未安装检查器时会给出安装命令。官方默认不在 dev 与 build 时检查类型，可安装 vue-tsc 与 typescript@6 后单独运行，也可配置 typescript.typeCheck。两个命令都把 NODE_ENV 设为 production。
categories:
  - 前端开发
tags:
  - nuxt4
  - CLI
  - 开发环境
  - 命令
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="035 封面 类型就绪" alt="类型文件生成与检查的流程示意" style="max-width:100%;border-radius:8px;"/>

## 默认不检查类型

我把 prepare、typecheck 和 TypeScript 概念页对照着读。TypeScript 页开头写明，出于性能原因，Nuxt 默认在运行 dev 或 build 时不检查类型。

项目能启动、能构建，和类型是否正确是两件事。官方给了两条开启检查的路，手动跑 `npx nuxt typecheck`，或者在配置里打开 `typescript.typeCheck`。

```ts
export default defineNuxtConfig({
  typescript: {
    typeCheck: true,
  },
})
```

`typeCheck` 也能写成 `build` 或 `dev`，分别只在构建或开发服务器里检查。CI 里把 typecheck 单独作为一步，是官方文档给出的用法。

## prepare 生成类型

prepare 命令页的定义很短。它在应用里创建 `.nuxt` 目录并生成类型，官方把 CI 环境和 `package.json` 的 `postinstall` 列为适用场景。

```sh
npx nuxt prepare
```

它的选项只有项目根目录、工作目录、`.env` 路径、日志级别、环境名和图层继承这几个。命令末尾写明，`process.env.NODE_ENV` 被设为 `production`。

生成的文件是编辑器和检查器依赖的基础。TypeScript 页说，这些类型在 dev 或 build 时生成，也可以用 prepare 手动生成。脚手架把 prepare 放进 `postinstall`，所以正常安装依赖后类型就已经就绪。

`.nuxt` 目录页提醒，这个目录应该加进 `.gitignore`，并在开发过程中由 Nuxt 重建，不要手改里面的文件。

## typecheck 真正检查

typecheck 命令运行 `vue-tsc` 或 Golar 检查整个应用。两者都没安装时，命令会给出当前包管理器对应的安装命令。

TypeScript 页给的安装要求更具体。

```sh
npm install --save-dev vue-tsc typescript@6
```

这里要装的是两个开发依赖。`vue-tsc` 负责读取 `.vue` 文件，`typescript` 提供编译器本身。官方还提醒 `vue-tsc` 尚未兼容 TypeScript 7，当前应装 TypeScript 6。

`--checker` 用来指定检查器。选择 Golar 时，项目里的 `golar.config.*` 会成为默认配置，缺少配置文件时命令会替你写一份。

## build mode 与增量结果

根 `tsconfig.json` 只列 references 时，typecheck 会自动按 TypeScript 项目引用方式检查。`--build` 强制开启这个模式，`--no-build` 关闭它。

增量选项是 `--incremental`，默认开启。官方说明，在 build mode 下，每次运行的类型信息会写进各个引用项目的 `tsBuildInfoFile`。从 Nuxt v4.7 起，生成的项目配置把缓存放到 `.nuxt/cache/typecheck`，prepare 和 dev 会保留它。检查器或 TypeScript 版本变化后缓存会被丢弃。`--no-incremental` 会从头检查。

内存也有明确规则。检查器运行在独立进程里，未设置 `--max-old-space-size` 时，`vue-tsc` 的堆上限会提到机器或容器内存的一半，最高 8 GB，也不会低于 Node 默认值。进程被杀掉时，命令会报告信号并以相应退出码结束。

## 两个命令的共同点

prepare 和 typecheck 都把 `NODE_ENV` 设为 `production`。dev 把同一变量设为 `development`，三者读取配置和 `.env` 的结果可能不同。

typecheck 有 `--dotenv`，没有 `--envName`。prepare 两个都有。要覆盖 `NODE_ENV`，可以在 `.env` 里定义，也可以作为命令行参数传入。

到这里已经能把两者的职责分开。prepare 把类型文件准备好，typecheck 用这些文件做检查，dev 和 build 在默认设置下只管把应用跑起来。

## 自查

- [ ] 默认不检查类型的说明取自 TypeScript 概念页
- [ ] prepare 的定义与选项取自 prepare 命令页
- [ ] 检查器要求与安装命令取自 typecheck 与 TypeScript 页
- [ ] build mode 取自 typecheck 命令页
- [ ] 增量缓存位置取自 typecheck 命令页
- [ ] NODE_ENV 差异取自三个命令页

## 下一篇

036 - typecheck 跑不起来时先看这四件事

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/prepare
- https://nuxt.com/docs/4.x/api/commands/typecheck
- https://nuxt.com/docs/4.x/guide/concepts/typescript
- https://nuxt.com/docs/4.x/directory-structure/nuxt
