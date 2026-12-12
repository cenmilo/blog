---
url: /posts/5cf7d5094c9eca53c204cf2f54382e24/
title: 028 - 第一次取数：把数据显示出来并分清 useFetch 与 fetch
date: 2026-10-21T10:00:00+08:00
updated: 2026-10-21T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 4 的取数指南把 useFetch、useAsyncData 和 $fetch 放在一起说明。useFetch 封装 useAsyncData 与 $fetch，会把服务端响应放进 payload 供客户端水合使用。$fetch 来自 ofetch，适合浏览器事件触发的请求。useFetch 的 key 默认由 URL、选项和调用位置生成，返回值含 data、status、error 和刷新函数。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="028 封面 首次取数" alt="页面数据从接口进入模板的示意" style="max-width:100%;border-radius:8px;"/>

## 三样工具各有位置

我把取数指南、useFetch 页和 $fetch 页对照着读。官方给出的顺序很清楚，$fetch 是发起网络请求的最简单方式，useFetch 是包在 $fetch 外面的一层，useAsyncData 与 useFetch 类似但控制更细。

Nuxt 用 ofetch 暴露全局的 $fetch，浏览器和 API 路由里都能调用。在服务端渲染期间，直接调用 $fetch 访问内部 API 路由会执行对应函数，省掉一次额外请求。

首屏数据放在 setup 里用 $fetch 会取两遍。服务端渲染 HTML 时取一次，浏览器水合时再取一次。官方把后果写成水合问题、可交互时间变长和行为不可预测。

## useFetch 把数据带过水合

useFetch 是 useAsyncData 与 $fetch 的封装。它把响应加入 Nuxt payload，页面在客户端水合时可以直接用这份数据，不必重新请求。

```vue
<script setup lang="ts">
const { data: count } = await useFetch('/api/count')
</script>

<template>
  <p>Page visits: {{ count }}</p>
</template>
```

payload 是可以通过 `useNuxtApp().payload` 访问的对象。官方建议在 Nuxt DevTools 的 Payload 标签里查看这些数据。

useFetch 的默认 key 由 URL、选项和源码调用位置生成。不同组件用相同 URL 和选项调用，不会共享状态，各自发请求。要让两个组件共享 data、error 和 status，需要给它们相同的显式 key。

URL 和选项都可以是响应式的。写成 ref 或 getter 后，值变化会触发重新请求；把 watch 设为 false 可以关掉这个行为。

## 事件里的请求用 $fetch

表单提交这类由用户动作触发的请求，官方放在 $fetch 这一侧。

```vue
<script setup lang="ts">
const { data } = await useFetch('/api/data')

async function handleFormSubmit () {
  await $fetch('/api/submit', {
    method: 'POST',
    body: {},
  })
}
</script>
```

官方提醒，只用 $fetch 不会带来请求去重和导航阻止。组件初始数据应该由 useFetch 或 useAsyncData 加 $fetch 负责，浏览器事件里的调用再用 $fetch。

服务端渲染时，$fetch 默认不会转发浏览器的 cookie 和响应里的 cookie。useFetch 用相对 URL 调用时，会通过 `useRequestFetch` 代理需要的头；手动用 $fetch 时，要自己传入。

## await 改的是后续流程

官方文档里的 useFetch 调用大多带 await。await 不改变服务端渲染出的 HTML，服务端无论如何都会等请求完成后再序列化页面。

带 await 时，`<script setup>` 会停在数据就绪之后，后面的代码可以直接用 data，客户端导航也会等数据返回。不带 await 时，代码继续往下走，data 先是默认值，加载态和错误态要自己用 status 和 error 处理。

status 有四个取值，idle、pending、success 和 error。data、error、status 都是 ref，在 `<script setup>` 里要写 `.value`，模板里会自动解包。

## 自查

- [ ] 三样工具的定位取自取数指南
- [ ] payload 说明取自取数指南
- [ ] 封装关系取自 useFetch 页
- [ ] key 生成与共享规则取自 useFetch 页
- [ ] $fetch 的限制取自 $fetch 页
- [ ] await 行为取自取数指南与 useAsyncData 页

## 下一篇

029 - 构建之后本地验一遍：nuxt-preview 与真正的生产启动命令

## 本文依据

- https://nuxt.com/docs/4.x/getting-started/data-fetching
- https://nuxt.com/docs/4.x/api/composables/use-fetch
- https://nuxt.com/docs/4.x/api/composables/use-async-data
- https://nuxt.com/docs/4.x/api/utils/$fetch
