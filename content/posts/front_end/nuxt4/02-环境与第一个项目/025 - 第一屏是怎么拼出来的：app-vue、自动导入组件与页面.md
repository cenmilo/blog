---
url: /posts/30d8bd3e2fce763c4850fd422111b35a/
title: 025 - 第一屏是怎么拼出来的：app-vue、自动导入组件与页面
date: 2026-10-20T10:00:00+08:00
updated: 2026-10-20T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 4 的 app.vue 是应用主组件，存在 pages 目录时它可选，官方会自动提供默认入口。components 目录下的组件会被自动导入，嵌套路径会参与组件命名。pages 目录下的文件按路径生成路由，index.vue 对应根路径，app.vue 需要用 NuxtPage 显示当前页面。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="025 封面 首屏结构" alt="组件与页面拼成首屏的结构图" style="max-width:100%;border-radius:8px;"/>

## app.vue 是主组件

我把 app 目录页、组件页、页面页和自动导入页对照着读。第一屏的起点写在 app 目录页第一句，app.vue 是 Nuxt 应用的主组件。

没有 pages 目录时，这个文件可以直接放内容。

```vue
<template>
  <h1>Hello World!</h1>
</template>
```

有 pages 目录时，app.vue 可以省略。官方会自动加入一个默认 app.vue，你也可以在自己的 app.vue 里加上全站共用的结构。这个文件里的 JavaScript 和 CSS 都是全局的，会出现在每个页面。

```vue
<template>
  <header>
    Header content
  </header>
  <NuxtPage />
  <footer>
    Footer content
  </footer>
</template>
```

## 组件靠目录自动导入

components 目录里的 Vue 组件会被 Nuxt 自动导入，模块注册的组件也会一并进来。模板里写 `<AppHeader />`，对应的文件是 `components/AppHeader.vue`，不需要在 `<script setup>` 里写 import。

嵌套目录会参与命名。文件放在 `components/base/foo/Button.vue` 时，生成的组件名是 `<BaseFooButton />`。重复的路径段会去掉，括号目录只用来分组，不进入名字。

如果组件名要完全按文件名来，可以把 `pathPrefix` 关掉。

```ts
export default defineNuxtConfig({
  components: [
    {
      path: '~/components',
      pathPrefix: false,
    },
  ],
})
```

动态组件需要显式处理。官方给的办法是用 Vue 的 `resolveComponent`，或者从 `#components` 导入后传给 `is`，让静态分析能看见名字。

## 页面要接上才显示

pages 目录是可选的。没有它时，Nuxt 不会把 vue-router 加进项目，适合只做一个落地页。有它时，每个页面文件按路径生成一条路由，`pages/index.vue` 对应根路径 `/`。

要让页面显示出来，app.vue 里需要放 `<NuxtPage />`。

```vue
<template>
  <NuxtPage />
</template>
```

页面自己必须有一个根元素。官方说明这一点关系到路由切换时的过渡，服务端渲染能显示内容，客户端导航遇到多个根节点会渲染失败。注释也被算作元素。

## 自动导入有边界

自动导入覆盖 components、composables、utils 里的文件，也覆盖 Vue 的 `ref`、`computed` 和生命周期函数。官方强调它保留类型、编辑器补全和提示，生产代码只包含实际用到的部分。

需要显式写法时，Nuxt 提供 `#imports` 别名。

```vue
<script setup lang="ts">
import { computed, ref } from '#imports'

const count = ref(1)
const double = computed(() => count.value * 2)
</script>
```

页面这一层还有 `<NuxtPage />` 自己的职责。它是 Vue Router 的 `<RouterView>` 包装，会照看内部状态，官方建议用它替换直接写 `<RouterView>`，否则 `useRoute()` 可能拿到错误路径。

## 自查

- [ ] 主组件与默认入口说明取自 app 目录页
- [ ] 组件自动导入与命名规则取自 components 页
- [ ] 页面到路由的映射取自 pages 页
- [ ] NuxtPage 的包装作用取自组件 API 页
- [ ] 自动导入范围与显式导入取自概念页
- [ ] 单一根元素要求取自 pages 页

## 下一篇

026 - 页面与布局的分界：NuxtPage、NuxtLayout 与只有一层布局时的建议

## 本文依据

- https://nuxt.com/docs/4.x/guide/directory-structure/app
- https://nuxt.com/docs/4.x/guide/directory-structure/components
- https://nuxt.com/docs/4.x/guide/directory-structure/pages
- https://nuxt.com/docs/4.x/guide/concepts/auto-imports
- https://nuxt.com/docs/4.x/api/components/nuxt-page
