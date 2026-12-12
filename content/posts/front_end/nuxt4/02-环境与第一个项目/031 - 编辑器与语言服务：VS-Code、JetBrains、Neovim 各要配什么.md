---
url: /posts/6dd5fefb26a72aff5c47ea89485ee907/
title: 031 - 编辑器与语言服务：VS-Code、JetBrains、Neovim 各要配什么
date: 2026-10-22T10:00:00+08:00
updated: 2026-10-22T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 安装页不要求指定 IDE，推荐 VS Code 加官方 Vue 扩展，也列出 WebStorm 与其他 JetBrains IDE 的 Nuxt 支持。Neovim 用户可照 Vue Language Tools 指南配置 Vue Language Server。JetBrains 文档说明 WebStorm 的 Vue 设置页能选择语言服务，Neovim 文档说明它自带 LSP 客户端，服务器由第三方提供。编辑器类型来自 .nuxt 生成的 tsconfig，项目引用按 app、node、server、shared 分开。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="031 封面 语言服务" alt="编辑器与语言服务交互的示意" style="max-width:100%;border-radius:8px;"/>

## 官网先给了三种选择

我把安装页和三家编辑器的官方文档放在一起看。Nuxt 安装页说没有 IDE 要求，推荐 VS Code 配官方 Vue 扩展，旧名 Volar，也把 WebStorm 和其他 JetBrains IDE 列为支持 Nuxt 的选项。

WebStorm 的 Vue 文档给了更细的设置入口。TypeScript 项目可以在设置里的 Vue 页选择 Vue Language Server 或编辑器内部支持，也能勾选服务驱动的类型引擎。这个选择会影响 `.vue` 文件里的类型判断。

Neovim 的 LSP 文档把边界写得很清楚。它内置 LSP 客户端和 `vim.lsp` 框架，语言服务器由第三方提供。配置可以写在 `lsp/<config-name>.lua` 里，再用 `vim.lsp.enable()` 启用。

安装页对 Neovim 的说法与此对齐。它让用户照 Vue Language Tools 的指南配置 Vue Language Server 支持，所以这里要装的是语言服务器，编辑器本身只负责连接它。

## 类型来自 .nuxt

编辑器里的提示来自项目生成的类型文件。TypeScript 概念页说，Nuxt 项目依赖自动生成的类型，这些类型放在 `.nuxt` 目录里，运行开发服务器或构建时生成，也可以手动用 `nuxt prepare` 生成。

生成的是一组按上下文分开的配置。

```sh
npx nuxt prepare
```

`.nuxt/tsconfig.app.json` 管应用代码，`.nuxt/tsconfig.node.json` 管 `nuxt.config.ts` 与其他外部文件，`.nuxt/tsconfig.server.json` 管服务端代码，`.nuxt/tsconfig.shared.json` 管应用和服务端共享的代码。官方把这些配置分成多个上下文，用来改善类型检查性能和编辑器体验。

这套结构带来的后果很具体。同一个名字在页面组件里有提示，在服务端接口里没有提示，可能是两个文件落在不同的 tsconfig 上下文里。

## 要不要直接改 tsconfig

根目录的 `tsconfig.json` 由官方给出固定形态，主要通过 references 指向生成文件。TypeScript 文档把这种只列 references 的配置叫 solution-style 文件，`files` 留空可以避免重复编译。

Nuxt 文档不建议直接修改根 `tsconfig.json`，因为 Nuxt 和模块都可能扩展它，直接改会覆盖重要设置。要加编译选项，走 `nuxt.config.ts` 里的 `typescript.tsConfig`，或者按上下文使用 `appTsConfig`、`nodeTsConfig`、`sharedTsConfig`、`serverTsConfig`。

这条对编辑器用户尤其有用。重启开发服务器时生成文件会被重写，手工塞进根配置的内容可能消失，按配置入口写的内容会留下来。

## 编辑器红线与检查结果

默认情况下，Nuxt 在 `nuxt dev` 和 `nuxt build` 时不检查类型，理由写在 TypeScript 页开头，是性能。要检查，可以跑 `npx nuxt typecheck`，也可以在配置里打开 `typescript.typeCheck`。

```ts
export default defineNuxtConfig({
  typescript: {
    typeCheck: true,
  },
})
```

所以编辑器里没有红线，不等于类型检查已经通过。编辑器显示的是语言服务给出的诊断，构建命令默认不会替你做整体验证。

## 自查

- [ ] 编辑器建议取自 Nuxt 安装页
- [ ] WebStorm 语言服务选项取自 JetBrains Vue 文档
- [ ] Neovim 客户端与服务器边界取自 Neovim LSP 文档
- [ ] .nuxt 生成时机取自 TypeScript 概念页
- [ ] 四份 tsconfig 的上下文取自 TypeScript 概念页
- [ ] 配置扩展方式取自 tsconfig 目录页

## 下一篇

032 - 用 Dev Container 固定开发环境：两个文件与三种打开方式

## 本文依据

- https://nuxt.com/docs/4.x/getting-started/installation
- https://nuxt.com/docs/4.x/guide/concepts/typescript
- https://nuxt.com/docs/4.x/directory-structure/tsconfig
- https://www.jetbrains.com/help/webstorm/vue-js.html
- https://neovim.io/doc/user/lsp.html
- https://www.typescriptlang.org/docs/handbook/project-references.html
