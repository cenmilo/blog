---
url: /posts/813b7690007a7e0adf31a4de775ee56e/
title: 057 - pages 目录：文件名怎么变成路由与单根元素那条硬规则
date: 2026-11-26T09:00:00+08:00
updated: 2026-11-26T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：pages 目录提供基于文件的路由，且为减小包体是可选的，只有 app.vue 时不含 vue-router，可用 pages true 或 router.options.ts 强制启用。页面支持 vue、js、jsx、mjs、ts、tsx 六种默认扩展名，index.vue 映射到根路由，用 app.vue 时要以 NuxtPage 显示当前页。官方的硬规则是页面必须有单一根元素且注释也算元素，服务端渲染或静态生成时内容正常，客户端导航进入时过渡失败、页面不渲染。页面分组用圆括号目录名且不进 URL。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="057 封面 文件路由" alt="文件路径映射成路由的示意画面" style="max-width:100%;border-radius:8px;"/>

## 目录可选，还影响包体

pages 提供基于文件的路由，但官方一开头就强调这个目录是可选的，目的是减小包体。只用 app.vue 时，vue-router 不会被打包进来。

想强行启用 pages 系统有两条路，在 nuxt.config 里设 pages 为 true，或者放一个 router.options.ts。这和上一篇说的取舍是同一件事的两端。

## 文件名怎么变成路由

页面就是 Vue 组件，默认支持六种扩展名，vue、js、jsx、mjs、ts、tsx。pages 目录里的每个页面，Nuxt 都会自动生成一条路由。

最基本的映射只有一条。app/pages/index.vue 对到你应用的根路由。

用 app.vue 时，得放一个 NuxtPage 才能显示当前页，这篇和根组件那篇说的是同一处配合。

## 单根元素那条硬规则

官方用加粗的 must 写了一条要求，页面必须有单一根元素，这样路由过渡才能生效。HTML 注释也算一个元素。

后果写得很具体。路由被服务端渲染或静态生成时，内容显示正常；一旦在客户端导航中进入它，过渡失败，页面出不来。

官方给了三个对照文件。能工作的那个，内容全在一个 div 里，注释写在 div 里面。

```vue
<template>
  <div>
    Page content
  </div>
</template>
```

两个不能工作的，一个在根节点外多了一行注释，另一个把三个 div 并排放在根上。差别只在最外层是不是恰好一个节点。

所以可执行版本就一句，模板最外层必须且只能有一个节点，注释写在它里面。这条约束的是页面，app.vue 和布局文件各有各的规则。

## 分组不进 URL

页面多了要分组，把文件放进圆括号包起来的目录就行。括号里的名字会被忽略，不参与 URL。

```bash
-| pages/
---| index.vue
---| (marketing)/
-----| about.vue
-----| contact.vue
```

这份结构生成的是根路由、about 和 contact 三个页面，marketing 只负责分组。

## 自查

- [ ] 知道 pages 目录可选且影响 vue-router 是否打包
- [ ] 能说出强制启用 pages 系统的两种方式
- [ ] 记得页面默认支持的六种扩展名
- [ ] 知道 index.vue 映射到哪条路由
- [ ] 能说清多根元素在服务端渲染与客户端导航下的差别
- [ ] 明白为什么注释也算一个元素

## 下一篇

058 - 动态段、可选段、catch-all 与命名父路由的优先级

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/app/pages
- https://nuxt.com/docs/4.x/directory-structure/app/app
- https://nuxt.com/docs/4.x/directory-structure
