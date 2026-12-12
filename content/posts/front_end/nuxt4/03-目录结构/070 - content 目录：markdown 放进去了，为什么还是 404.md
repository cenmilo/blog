---
url: /posts/fe5d1b847a5ddd0b16e573dcfe8c9622/
title: 070 - content 目录：markdown 放进去了，为什么还是 404
date: 2026-12-09T09:00:00+08:00
updated: 2026-12-09T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1510915228340-29c85a43dcfe?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：content 目录由 Nuxt Content 模块启用，模块会解析 md、yml、csv 与 json 文件，并提供内容渲染组件、类 MongoDB 查询接口、MDC 语法和自动生成导航。官方启用入口是 npx nuxt add content。文件被解析后还需要应用自己添加 catch-all 路由，用 queryCollection 按 route.path 取内容，再用 ContentRenderer 渲染。只把 markdown 放进目录，既没有模块解析，也没有页面承接路径，访问时就会得到 404。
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

<img src="https://images.unsplash.com/photo-1510915228340-29c85a43dcfe?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="070 封面 内容目录" alt="编辑器中的文档写作界面" style="max-width:100%;border-radius:8px;"/>

## 谁在读这个目录

我把 nuxt.com 的目录索引和 `content` 页面对照着读。索引把 `content` 标成由 Nuxt Content 模块启用的目录，用来创建基于文件的 CMS。

模块会读取项目里的 `content` 目录，并解析 `.md`、`.yml`、`.csv` 和 `.json` 文件。官方列出模块提供的能力，包括内置渲染组件、类 MongoDB 的查询接口、在 Markdown 中用 MDC 语法写 Vue 组件，以及自动生成导航。

官方给出的启用入口是安装 `@nuxt/content` 并把它加入 `nuxt.config.ts`，页面里写的命令是 `npx nuxt add content`。目录本身不会触发这些能力，创建 `content` 文件夹也不等于模块已经在工作。

## 404 卡在哪里

文件解析和页面路由是两件事。模块负责读取和解析内容，官方示例仍然要求你在应用里添加 catch-all 路由，才能把某个 URL 对应到某条内容。

```vue
<script lang="ts" setup>
const route = useRoute()
const { data: page } = await useAsyncData(route.path, () => {
  return queryCollection('content').path(route.path).first()
})
</script>

<template>
  <ContentRenderer
    v-if="page"
    :value="page"
  />
</template>
```

`queryCollection('content')` 按当前路径查询内容，`route.path` 同时作为 `useAsyncData` 的键。`ContentRenderer` 负责把查到的内容渲染出来，`v-if` 则处理路径没有对应内容的情形。

所以 markdown 放进目录仍然 404，可以按这条顺序查。模块有没有启用，文件有没有被解析，应用有没有 catch-all 路由，路由里有没有按 `route.path` 查询并渲染。目录管存放，页面管显示，这两段缺一段都到不了浏览器。

## 自查

- [ ] `content` 目录由谁启用
- [ ] 官方列出模块解析哪几种文件
- [ ] 模块提供哪些内容能力
- [ ] 启用模块的官方入口是什么
- [ ] 渲染内容需要哪类路由
- [ ] `route.path` 在示例里承担哪两个作用

## 下一篇

071 - node_modules：为什么发成 npm 包，自动导入就失灵了

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure
- https://nuxt.com/docs/4.x/directory-structure/content
- https://nuxt.com/docs/4.x/directory-structure/app/pages
