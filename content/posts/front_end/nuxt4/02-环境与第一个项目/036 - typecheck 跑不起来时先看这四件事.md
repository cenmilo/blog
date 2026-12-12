---
url: /posts/6941f7b0cb71176d786840f32d1e4b6e/
title: 036 - typecheck 跑不起来时先看这四件事
date: 2026-10-24T09:00:00+08:00
updated: 2026-10-24T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：排查 nuxt typecheck 先核对四项前置。检查器要装 vue-tsc 与 typescript@6，也可用 --checker 改用 Golar。类型文件来自 dev、build 或 prepare，CI 中常由 postinstall 生成。根 tsconfig.json 只列 references，定制应走 typescript.tsConfig 或按上下文配置。app、node、server、shared 四个上下文各自引用依赖，文件放错位置会产生找不到名字的报错。命令还会把 NODE_ENV 设为 production。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="036 封面 类型排错" alt="类型检查报错的排查路径示意" style="max-width:100%;border-radius:8px;"/>

## 先核对检查器

我把 typecheck、prepare、tsconfig 和 TypeScript 概念页按排错顺序重排了一次。第一件事是检查器本身。命令运行 `vue-tsc` 或 Golar，两者都没装时会给出当前包管理器对应的安装命令。

官方要求装两个开发依赖。

```sh
npm install --save-dev vue-tsc typescript@6
```

`vue-tsc` 处理 `.vue` 文件，`typescript` 提供编译器。文档还写明 `vue-tsc` 尚未兼容 TypeScript 7，当前要装 TypeScript 6。

`--checker` 可以指定另一个检查器。项目里存在 `golar.config.*` 文件会让 Golar 成为默认配置，缺失时命令会写一份。检查行为突然变了，先看这个配置文件在不在。

## 再看类型有没有生成

第二件事是 `.nuxt` 里的类型文件。TypeScript 页说，Nuxt 项目依赖自动生成的类型，这些类型在 dev、build 时生成，也可以用 prepare 手动生成。

```sh
npx nuxt prepare
npx nuxt typecheck
```

这两步的顺序要按生成在前、检查在后走。prepare 创建 `.nuxt` 并生成类型，适合 CI 和 `postinstall` 场景。正常安装依赖时，脚手架的 `postinstall` 会运行一次 prepare。CI 跳过安装，或者手工搬过 `node_modules`，就要显式补一次。

Nuxt v4.7 起，增量类型信息放在 `.nuxt/cache/typecheck`，prepare 和 dev 会保留它。缓存与类型文件分开，删缓存后仍要先保证 `.nuxt` 配置存在。

## 第三件看根配置

根 `tsconfig.json` 的官方形态只列 references，`files` 留空。TypeScript 项目引用文档把这个形态叫 solution-style 文件，空 `files` 可以避免重复编译。

```json
{
  "files": [],
  "references": [
    {
      "path": "./.nuxt/tsconfig.app.json"
    },
    {
      "path": "./.nuxt/tsconfig.server.json"
    },
    {
      "path": "./.nuxt/tsconfig.shared.json"
    },
    {
      "path": "./.nuxt/tsconfig.node.json"
    }
  ]
}
```

typecheck 认出这个形态后会自动使用 build mode，`--build` 可以强制开启，`--no-build` 可以关掉。往这份文件里加编译选项会改变它的形态，检查模式也可能跟着变。

Nuxt 文档不建议直接改根配置，因为模块也可能扩展它。定制入口在 `nuxt.config.ts`。

```ts
export default defineNuxtConfig({
  typescript: {
    tsConfig: {
      compilerOptions: {},
    },
    appTsConfig: {},
    sharedTsConfig: {},
    nodeTsConfig: {},
    serverTsConfig: {},
  },
})
```

共享的 `tsConfig` 有几项例外。`lib`、`jsx` 和 `jsxImportSource` 只作用于应用上下文。`types`、`paths` 和 `noEmit` 由 Nuxt 按上下文管理，写在 `tsConfig` 里不会改变它们。要覆盖，需用对应的按上下文配置。

## 第四件看文件所在上下文

TypeScript 概念页把生成配置分成 app、node、server、shared 四类，每类引用自己的依赖。同一个名字在页面组件里能解析，在服务端接口里报找不到，可能来自文件所在上下文。

排查时先确定文件落在哪一类，再判断那个位置是否可见这个 API。这一步查的是位置，报错内容常常是找不到名字或属性不存在。

上下文之外还有环境差异。typecheck 把 `process.env.NODE_ENV` 设为 `production`，dev 设为 `development`。本地与 CI 报错不一致时，先看 `.env` 和配置覆盖是否因为在两个环境下取值不同。typecheck 提供 `--dotenv`，没有 `--envName`，要控制读取哪些文件只能从这两处入手。

`nuxt info` 可以作为这一步的旁证。它打印解析到的 Nuxt、Nitro、Vite 版本、包管理器和加载的模块，能排除版本与插件差异。

## 自查

- [ ] 检查器依赖取自 typecheck 与 TypeScript 页
- [ ] Golar 默认配置行为取自 typecheck 命令页
- [ ] 类型生成命令与场景取自 prepare 命令页
- [ ] 根配置形态与 build mode 取自 tsconfig 页和 TypeScript 文档
- [ ] 上下文划分与配置例外取自 TypeScript 与 tsconfig 页
- [ ] NODE_ENV 与 info 输出取自对应命令页

## 下一篇

037 - nuxt build 与 --target：构建目标怎么选

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/typecheck
- https://nuxt.com/docs/4.x/api/commands/prepare
- https://nuxt.com/docs/4.x/api/commands/info
- https://nuxt.com/docs/4.x/guide/concepts/typescript
- https://nuxt.com/docs/4.x/directory-structure/tsconfig
- https://www.typescriptlang.org/docs/handbook/project-references.html
