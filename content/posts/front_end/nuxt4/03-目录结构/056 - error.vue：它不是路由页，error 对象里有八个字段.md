---
url: /posts/57cf4b9c2a5bc6c6db8aa9d4ef0fc9b4/
title: 056 - error.vue：它不是路由页，error 对象里有八个字段
date: 2026-11-25T09:00:00+08:00
updated: 2026-11-25T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1584824486509-112e4181ff6b?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：error.vue 用来覆盖默认错误文件、把运行时错误展示出来，官方强调它虽然叫错误页却不是一条路由，也不该放进 pages 目录，因此不能用 definePageMeta，但可以借 NuxtLayout 指定布局名。它只有一个 prop error，对象含 status、fatal、unhandled、statusText、data、cause 以及两个被标为旧等价物的 statusCode 与 statusMessage 共八个字段，自定义字段要放进 data，生产环境服务端渲染时只带 message 和 data。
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

<img src="https://images.unsplash.com/photo-1584824486509-112e4181ff6b?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="056 封面 错误页" alt="显示错误提示的页面画面" style="max-width:100%;border-radius:8px;"/>

## 它覆盖的是默认错误文件

应用运行时会冒出意料之外的错误，error.vue 就是拿来覆盖默认错误文件、把错误展示得体面一些的那一层。

官方给的基础写法很短，从 #app 引入 NuxtError 类型，再把它声明成唯一的 prop。

```vue
<script setup lang="ts">
import type { NuxtError } from '#app'

const props = defineProps<{ error: NuxtError }>()
</script>

<template>
  <div>
    <h1>{{ error.status }}</h1>
    <NuxtLink to="/">Go back home</NuxtLink>
  </div>
</template>
```

模板里放个 NuxtLink 指回首页，用户看到错误页至少还有路可走。

## 它不是路由页

官方专门用一句提醒，虽然名字叫错误页，它并不是一条路由，也不该放进 pages 目录。出于同样的原因，definePageMeta 在这里用不了。

布局倒是能套，写法上要通过 NuxtLayout 组件并写明布局名。这一步不能省，错误页不吃默认布局那一套。

## error 对象的八个字段

错误页只有一个 prop，也就是 error。官方把这个对象的接口整个列了出来，一共八个字段。

```ts
interface NuxtError {
  status: number
  fatal: boolean
  unhandled: boolean
  statusText?: string
  data?: unknown
  cause?: unknown
  statusCode: number
  statusMessage?: string
}
```

status、fatal、unhandled 三个必带，类型分别是数字、布尔、布尔。statusText、data、cause 三个带问号，可选。

最后两个是历史遗留。接口注释里写明 statusCode 等价于 status，statusMessage 等价于 statusText，都属于旧写法。新代码直接用 status 和 statusText，在旧示例里撞见另外两个名字，知道它们是兼容层就行。

还有个范围限制值得留意。生产环境由服务端渲染错误页时，它只拿到用 createError 创建的错误的 message 和 data。应用抛出的其它错误，比如失败的 fetch，会被标成 unhandled，带着状态码和一句通用消息到达错误页，细节不会自己出现。

## 自定义字段放进 data

想往错误页带业务信息，直接挂在错误对象上的自定义字段会丢掉。官方给的做法是塞进 data。

```ts
throw createError({
  status: 404,
  statusText: 'Page Not Found',
  data: {
    myCustomField: true,
  },
})
```

data 的类型是 unknown，读的那一侧要自己 narrow，这一点在写模板之前就得想清楚。

## 自查

- [ ] 知道 error.vue 不是路由也不放进 pages 目录
- [ ] 明白为什么这里不能用 definePageMeta
- [ ] 会通过 NuxtLayout 指定布局名
- [ ] 能说出 error 对象的八个字段及三个必带项
- [ ] 知道 statusCode 与 statusMessage 是旧等价物
- [ ] 记得自定义字段要放进 data

## 下一篇

057 - pages 目录：文件名怎么变成路由与单根元素那条硬规则

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/app/error
- https://nuxt.com/docs/4.x/directory-structure/app
- https://nuxt.com/docs/4.x/guide/concepts/rendering
