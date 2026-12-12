---
url: /posts/3c1723de6b5ff50f42b78a1f70cc7a7c/
title: 066 - shared：唯一能被两侧同时导入的位置与它的禁令
date: 2026-12-05T09:00:00+08:00
updated: 2026-12-05T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1550439062-609e1531270e?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：shared 目录用于存放 Vue 应用与 Nitro 服务端都能使用的代码，该目录从 Nuxt 3.14 起可用。Nuxt 分别打包两侧，shared 中的代码会进入两个包，因此它不能导入 Vue 或 Nitro 代码。shared/utils 与 shared/types 中的顶层文件会自动导入，嵌套文件需要扩展 imports.dirs 与 nitro.imports.dirs，其他文件通过 #shared 别名手动导入。共享类型放在 shared/types，单侧类型分别放在 app/types 与 server/types。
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

<img src="https://images.unsplash.com/photo-1550439062-609e1531270e?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="066 封面 共享代码" alt="屏幕上的共享代码结构" style="max-width:100%;border-radius:8px;"/>

## 两侧都能用

`shared` 目录用于保存 Vue 应用和 Nitro 服务端都能使用的代码。官方把这目录定位成两侧共享位置，并标注它从 Nuxt 3.14 起可用。

它能成立的原因是位置独立。Nuxt 会分别打包 Vue 应用以及 Nitro 服务端，前者覆盖客户端和 SSR，后者覆盖 API 路由、服务端中间件与服务端插件。两边各自构建，各自的运行环境也不同。

`shared` 里的代码会被两边使用，因此它必须能在两个环境里运行。官方给的例子是 `shared/utils/capitalize.ts`，同一个 `capitalize` 可以直接用在 `app.vue`，也可以直接用在 `server/api/hello.get.ts`。

## 禁令来自打包边界

官方明确写到 `shared` 目录中的代码不能导入任何 Vue 或 Nitro 代码。组件和组合式函数通常需要 Vue 应用运行时，也常会用到 `useNuxtApp` 或 `useRoute` 这类 Nuxt 上下文，这些在 Nitro 中不存在。

反方向同样受限。Node API、Nitro 工具和服务端路由处理器不能进入浏览器。应用侧如果引用它们，客户端构建和运行时都可能出错，服务端逻辑也可能被带进客户端包。

`import type` 在编译后会被擦除，跨边界只导入类型看起来通常能工作。官方仍建议把 API 响应类型这种两侧都要用的类型放进 `shared/types`，这样不会在后续改动中不小心把类型导入变成值导入，也符合 app、server、shared 三套类型上下文的划分。

只在单侧使用的类型可以留在旁边。`app/types` 只在 Vue 应用中自动导入，`server/types` 只在 Nitro 服务端自动导入。两侧都要用时再放进 `shared/types`。

## 扫描范围

只有 `shared/utils` 和 `shared/types` 里的文件会自动导入。官方目录树里，`shared/capitalize.ts` 不会自动导入，`shared/formatters/lower.ts` 不会自动导入，`shared/utils/lower.ts` 和 `shared/types/bar.ts` 会自动导入，`shared/utils/formatters/upper.ts` 仍不会自动导入。

扫描方式与 `app/composables` 和 `app/utils` 相同。要让这些子目录进入自动导入，需要同时扩展 `imports.dirs` 与 `nitro.imports.dirs`，让应用侧和服务端侧都看到它们。

`shared` 里的其他文件要用 `#shared` 别名手动导入。Nuxt 会自动配置这个别名，顶层文件、普通嵌套目录、`utils` 下的嵌套目录都有对应写法。

## 自查

- [ ] `shared` 从哪个 Nuxt 版本起可用
- [ ] 为什么 `shared` 不能导入 Vue 或 Nitro 代码
- [ ] 两侧都要用的类型放哪里
- [ ] 哪些 `shared` 子目录会自动导入
- [ ] 嵌套文件要改哪些扫描配置
- [ ] 其他 `shared` 文件怎样手动导入

## 下一篇

067 - modules 目录：本地模块只认两种文件形态与runtime-app那条硬要求

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/shared
- https://nuxt.com/docs/4.x/directory-structure/server
- https://nuxt.com/docs/4.x/directory-structure/app/utils
- https://nuxt.com/docs/4.x/guide/concepts/typescript
