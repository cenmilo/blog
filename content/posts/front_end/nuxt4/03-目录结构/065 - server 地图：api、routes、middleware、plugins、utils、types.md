---
url: /posts/423ccc41a05d53dd02945bf7909e000b/
title: 065 - server 地图：api、routes、middleware、plugins、utils、types
date: 2026-12-04T09:00:00+08:00
updated: 2026-12-04T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 的 server 目录包含 api、routes、middleware、plugins、utils 与 types。api 下的路由带 /api 前缀，routes 下的路由从根路径提供，服务端中间件在路由处理前运行并且不应返回值，plugins 会注册为 Nitro 插件，utils 只在服务端自动导入。4.3 起可用 #server 别名从 server 目录任意位置导入服务端文件。server/types 中的类型只在服务端上下文自动导入，且只扫描顶层文件。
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

<img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="065 封面 服务端目录" alt="协作开发与服务端代码示意" style="max-width:100%;border-radius:8px;"/>

## 路由落在哪里

Nuxt 会自动读取 `server` 目录中的服务端代码。官方目录索引把 `api`、`routes`、`middleware`、`plugins` 和 `utils` 列在这一侧，并说明它们服务于 Nitro 运行环境。

`server/api` 放 API 路由，`server/routes` 放普通服务端路由。两者的文件写法接近，默认导出都用 `defineEventHandler`，也可以使用 `eventHandler`。处理器可以返回 JSON、Promise，或者用 `event.node.res.end` 直接结束响应。

前缀是这两类目录的直接区别。`server/api/hello.ts` 对应 `/api/hello`，`server/routes/sitemap.xml.ts` 则对应 `/sitemap.xml`。文件名里的方括号表示动态参数，例如 `server/api/hello/[name].ts`。

方法后缀会改变匹配条件。`test.get.ts` 处理 GET，`test.post.ts` 处理 POST，其他方法会得到 405。目录内部也可以用 `index.get.ts` 组织同名空间下的不同方法。

## 中间件与插件

`server/middleware` 里的代码会在服务端路由处理前运行。官方给的例子包括记录请求，以及向 `event.context` 写入认证信息。

服务端中间件有一条硬要求。它不应该返回值，也不应该关闭或响应请求，只做检查、扩展上下文或抛出错误。写到这里的东西位于路由之前，返回值不会按普通 API 处理器的方式传给客户端。

`server/plugins` 里的文件会注册成 Nitro 插件。官方示例用 `defineNitroPlugin` 接收 `nitroApp`，在 Nitro 运行时扩展行为并挂钩生命周期事件。

## 工具与别名

`server/utils` 用于放服务端辅助函数。官方例子写一个包装处理器的工具，再在 `server/api/hello.get.ts` 里直接调用它，这个目录里的导出会在服务端上下文自动导入。

4.3 起还有 `#server` 别名。它可以从 `server` 目录任意位置导入文件，适合层级较深的路由，写法类似 `#server/utils/formatUser`。官方明确说明这个别名只能在 `server` 目录内使用，客户端代码引用会报错。

服务端路由基于 h3，h3 自带请求辅助函数。官方还给出 `readBody`、`getQuery`、`getRouterParam` 等用法，并提醒在 GET 请求里调用 `readBody` 会抛出 405。

## 类型与边界

Nuxt 4 生成的 `tsconfig.json` 包含覆盖 `server` 目录的项目引用，让服务端和 `app` 目录使用各自的类型上下文。

放在 `server/types` 里的类型会在服务端自动导入，可以在路由、中间件、插件和工具里直接引用。这个目录只扫描顶层文件，嵌套子目录里的类型不会自动导入。应用也要用的类型应该放到 `shared/types`。

官方还提醒不要把 Vue 应用代码带进服务端路由或工具，也不要把服务端代码带进应用。组件和组合式函数依赖 Vue 应用运行时，Node API 与 Nitro 工具则不能进入浏览器包。

## 自查

- [ ] `server/api` 与 `server/routes` 的路径前缀有什么差别
- [ ] 服务端中间件为什么不应返回值
- [ ] `server/plugins` 里的文件注册成什么
- [ ] `#server` 别名从哪个版本可用，能在客户端用吗
- [ ] `server/types` 的扫描范围有多大
- [ ] 两侧都要用的类型放在哪里

## 下一篇

066 - shared：唯一能被两侧同时导入的位置与它的禁令

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure
- https://nuxt.com/docs/4.x/directory-structure/server
- https://nuxt.com/docs/4.x/directory-structure/shared
