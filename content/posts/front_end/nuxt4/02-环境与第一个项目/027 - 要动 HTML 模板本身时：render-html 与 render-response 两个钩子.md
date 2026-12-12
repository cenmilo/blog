---
url: /posts/e81924574f330b899013b4b366bcd950/
title: 027 - 要动 HTML 模板本身时：render-html 与 render-response 两个钩子
date: 2026-10-21T09:00:00+08:00
updated: 2026-10-21T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 4 的 HTML 渲染钩子在服务端渲染过程中处理文档片段，响应钩子属于 Nitro 运行时并在响应发出前触发。官方示例用服务端插件注册 HTML 渲染钩子，修改 head 或 bodyAppend，再用响应钩子观察最终响应。渲染插件注册不了 Nitro 的响应钩子，只能改用文档钩子处理序列化后的 HTML。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="027 封面 HTML 钩子" alt="服务端渲染文档的修改位置示意" style="max-width:100%;border-radius:8px;"/>

## 先把分工看清

我把生命周期钩子 API 页和进阶指南页对照着读。钩子系统由 unjs/hookable 提供，构建期、应用运行时、渲染期和 Nitro 运行时各有自己的钩子集合。

只想改 `<head>` 时，官方让你走 SEO 与 meta 那条声明式路径。要改渲染完成后的文档片段，才使用渲染期钩子。要在响应发出前看一眼整份响应，才使用 Nitro 的响应钩子。

这两件事发生的时机不同。渲染期钩子在页面渲染过程中被调用，响应钩子在 Nitro 准备发送响应时被调用。

## HTML 渲染钩子改的是片段

官方把 HTML 渲染钩子的参数写成一份文档片段对象，包含 htmlAttrs、head、bodyAttrs、bodyPrepend、body 和 bodyAppend。它在这些片段拼接之前触发。

服务端插件可以这样注册。

```ts
export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook('render:html', (html, { event }) => {
    html.head.push('<meta name="description" content="My custom description" />')
    html.bodyAppend.push('<hr>Appended by custom plugin')
  })
})
```

流式响应下还有一条限制。该钩子会在 shell 发送前触发，参数里带 `streaming` 标记，此时对 body 和 bodyAppend 的修改会被丢弃。要处理流式分块和结尾，官方另给了两个专门的钩子，名字放在上面的 API 页里。

渲染插件适合注册这一类钩子，它在任何服务端构建器下都能工作。Nuxt 跑在 Nitro 上时，服务端插件也可以把这些钩子注册到 `nitroApp.hooks` 上。

## 响应钩子属于 Nitro

响应钩子的参数是响应对象和带 event 的上下文，调用时机在发送响应之前。官方把它列在 Nitro 应用钩子一节，并特别说明渲染插件注册不了它。

```ts
export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook('render:response', (response, { event }) => {
    console.log(response)
  })
})
```

渲染插件想替换序列化后的完整文档，可以使用文档钩子。它在所有 HTML 渲染钩子执行完之后触发，参数是整份 HTML 字符串，服务端组件不会触发它。

## 两个容易忽略的位置

第一，响应钩子只在 Nuxt 运行于 Nitro 时可用。换成别的服务端构建器，它不会出现。HTML 渲染钩子则被官方明确列为任何服务端构建器都会调用。

第二，注册位置决定能用哪些钩子。模块用 `addRendererPlugin` 加渲染插件，服务端插件用 `defineNitroPlugin`。两者都能访问渲染期钩子，只有后者能访问 Nitro 应用钩子。

```ts
import { addRendererPlugin, createResolver, defineNuxtModule } from '@nuxt/kit'

export default defineNuxtModule({
  setup () {
    const { resolve } = createResolver(import.meta.url)
    addRendererPlugin(resolve('./runtime/server/renderer'))
  },
})
```

到这里已经能判断该用哪一层。改片段用渲染期钩子，改响应用 Nitro 钩子，只有序列化后的文档需要替换时才用文档钩子。

## 自查

- [ ] 钩子系统来源取自生命周期进阶指南
- [ ] 渲染期钩子参数取自钩子 API 页
- [ ] 流式响应限制取自钩子 API 页
- [ ] 响应钩子归属取自 Nitro 应用钩子一节
- [ ] 渲染插件注册方式取自进阶指南
- [ ] 声明式 head 分流建议取自钩子指南

## 下一篇

028 - 第一次取数：把数据显示出来并分清 useFetch 与 fetch

## 本文依据

- https://nuxt.com/docs/4.x/api/advanced/hooks
- https://nuxt.com/docs/4.x/guide/going-further/hooks
- https://github.com/unjs/hookable
