---
url: /posts/772e2673cd54c0d2e214c19fa5bf7db4/
title: 026 - 页面与布局的分界：NuxtPage、NuxtLayout 与只有一层布局时的建议
date: 2026-10-20T11:00:00+08:00
updated: 2026-10-20T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 4 的 layouts 目录用来抽离跨页面共用界面，启用方式是在 app.vue 用 NuxtLayout 包住 NuxtPage。未指定布局时使用 layouts/default.vue，布局内用 slot 显示页面内容。页面可用 definePageMeta 指定布局，NuxtLayout 的 name 属性也能覆盖默认值。官方建议只有一层布局时直接使用 app.vue。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="026 封面 布局分界" alt="页面被布局包裹的层级示意" style="max-width:100%;border-radius:8px;"/>

## 布局负责共用界面

我把布局目录页、app 目录页和两个组件 API 页放在一起看。布局目录页把 layouts 定义成抽取共用界面模式的框架，放在这里的组件在使用时会通过异步导入加载。

启用布局只需要在 app.vue 里加一层。

```vue
<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
```

NuxtPage 负责显示当前路由的页面，NuxtLayout 负责把页面放进某个布局。两者的位置决定了层级，页面内容会出现在布局的 `<slot />` 处。

```vue
<template>
  <div>
    <p>Some default layout content shared across all pages</p>
    <slot />
  </div>
</template>
```

没有指定布局时，使用的是 `layouts/default.vue`。这个名字来自目录规则，额外的配置项不必写。

## 指定布局的几种入口

页面自己可以用 definePageMeta 声明布局。

```vue
<script setup lang="ts">
definePageMeta({
  layout: 'custom',
})
</script>
```

NuxtLayout 的 `name` 属性可以统一覆盖默认布局，属性值可以是字符串、ref 或计算属性。动态选择布局时就走这条路。`false` 会关闭布局。

路由规则里也能设置 `appLayout`，官方文档把它标成 v4.3 起可用。它适合集中管理布局，也能覆盖没有对应页面组件的路径。

布局名会规范化成短横线形式。`someLayout` 要写成 `some-layout`，`layouts/desktop/default.vue` 对应的名字是 `desktop-default`。

## 两层组件的角色差别

NuxtPage 是 `<RouterView>` 的包装。官方明确说应该用它替换 `<RouterView>`，因为它会照看内部状态，直接使用可能让 `useRoute()` 返回错误路径。

NuxtLayout 渲染传入内容时通过 `<slot />`，外层会包 Vue 的 `<Transition />`。文档建议在页面里使用 NuxtLayout 时不要把它作为根元素，这样布局过渡才能按预期工作。

布局自身有更严格的限制。它必须有单一根元素，根元素也不能就是 `<slot />`。上面的 `default.vue` 用 `<div>` 包住共用内容和插槽，正好满足这条。

## 只有一层布局时

布局目录页写得很直接，如果应用里只有单个布局，建议使用 app.vue。

这句话划清了两层职责。全站只有一套页头页脚时，把它们写进 app.vue 就够。layouts 目录留给真正需要多种包装方式的项目，比如后台和前台使用不同外壳。

如果后续出现第二种布局，再迁到 layouts 也不迟。迁移时页面里的 definePageMeta 和 app.vue 里的 NuxtLayout 会一起接上那层结构。

## 自查

- [ ] 布局定义与异步加载取自 layouts 页
- [ ] 默认布局名与 slot 用法取自 layouts 页
- [ ] 布局指定方式取自 layouts 与 NuxtLayout 页
- [ ] NuxtPage 与 RouterView 的关系取自组件 API 页
- [ ] 单一根元素限制取自 layouts 页
- [ ] 单层布局建议取自 layouts 页

## 下一篇

027 - 要动 HTML 模板本身时：render-html 与 render-response 两个钩子

## 本文依据

- https://nuxt.com/docs/4.x/guide/directory-structure/layouts
- https://nuxt.com/docs/4.x/guide/directory-structure/app
- https://nuxt.com/docs/4.x/api/components/nuxt-page
- https://nuxt.com/docs/4.x/api/components/nuxt-layout
