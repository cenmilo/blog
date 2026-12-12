---
url: /posts/f2a91c4b7e60d835a1f4c9d2b8e76503/
title: 072 - 改了哪个文件会触发 Nuxt 完全重启？
date: 2026-12-11T09:00:00+08:00
updated: 2026-12-11T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 配置文件可用 js、ts 或 mjs 扩展名，defineNuxtConfig 全局可用，也能从 nuxt/config 显式导入。官方明确写到，为了让配置保持最新，Nuxt 检测到主配置文件、.env、.nuxtignore 或 .nuxtrc 变化时会做一次完全重启。dev 命令文档把 reload 和 restart 分开，前者原地发生，后者替换进程，配置或已安装依赖的变化需要 restart。终端会显示重启原因，并列出 nuxt.config 中真正变化的键，便于区分格式改动和配置改动。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="072 封面 配置重启" alt="屏幕上的配置文件与代码" style="max-width:100%;border-radius:8px;"/>

## 先认出配置文件

`nuxt.config` 的扩展名可以是 `.js`、`.ts` 或 `.mjs`。官方示例用 `defineNuxtConfig` 包住配置对象，并说明这个 helper 全局可用，不需要导入。想显式写来源时，可以从 `nuxt/config` 导入它。

```ts
import { defineNuxtConfig } from 'nuxt/config'

export default defineNuxtConfig({})
```

根目录也由这份文件界定。官方目录索引把 Nuxt 应用的根目录定义成包含 `nuxt.config.ts` 的目录，图层页则要求每个有效层都有一份 `nuxt.config.ts`，哪怕内容为空。

## 四类触发完全重启的文件

`nuxt.config` 页面给出一条直接规则。为了让配置保持最新，Nuxt 检测到主配置文件、`.env`、`.nuxtignore` 和 `.nuxtrc` 变化时会做一次完全重启。

`.env` 在 dev、build 和 generate 阶段被加载，里面的变量可在 `nuxt.config` 和模块里使用。官方还写明，开发期更新 `.env` 会让 Nuxt 实例自动重启，让新值进入 `process.env`。生产产物运行时不会读取 `.env` 文件，变量要由部署环境提供。

`.nuxtignore` 让 Nuxt 在构建阶段忽略根目录中的文件。它采用与 `.gitignore` 和 `.eslintignore` 相同的规范，每行是一个 glob 模式。官方示例里有 `app/layouts/foo.vue` 和 `app/pages/bar.vue` 这样的路径。

`.nuxtrc` 用扁平语法写 Nuxt 配置，底层基于 `unjs/rc9`。官方示例包含 `ssr=false` 和 `modules[]=@nuxt/image`。同名配置同时存在时，`nuxt.config` 的值会覆盖 `.nuxtrc`。

## reload 与 restart 的差别

`nuxt dev` 文档把两种行为分开写。reload 在原地发生，restart 会替换进程。配置变化或已安装依赖变化需要 restart。

终端会说明 reload 或 restart 的原因，配置变化还会列出实际不同的键。一次只改格式的编辑和一次真正改了配置的编辑，可以在这里分开看。交互终端里按 `r` 可以重启，按 `shift-r` 会以清空缓存的方式重启。

这四类文件走的是替换进程那条路。改完它们之后，页面热更新不会承接变化，进程会换一轮，首屏也会重新编译。排查时先看终端给出的原因，再回到文件本身。

## 自查

- [ ] `nuxt.config` 支持哪三种扩展名
- [ ] `defineNuxtConfig` 是否需要手动导入
- [ ] 哪四类文件变化会触发完全重启
- [ ] `.env` 在哪些阶段被读取，生产产物会读它吗
- [ ] reload 与 restart 分别意味着什么
- [ ] 终端怎样区分格式改动和真正配置变化

## 下一篇

073 - .env 为什么跑产物的时候不生效？

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/nuxt-config
- https://nuxt.com/docs/4.x/directory-structure/env
- https://nuxt.com/docs/4.x/directory-structure/nuxtignore
- https://nuxt.com/docs/4.x/directory-structure/nuxtrc
- https://nuxt.com/docs/4.x/api/commands/dev
