---
url: /posts/7b3e9c1a4d8205f6a1c3e8b9d2f4057c/
title: 092 - NuxtPage 的五个 prop 怎么用，子页面怎么嵌套？
date: 2026-12-30T10:00:00+08:00
updated: 2026-12-30T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：NuxtPage 在官方文档里列了五个 prop，name、route、pageKey、transition、keepalive。name 和 route 由 Nuxt 扫 app/pages 目录自己解析，平时空着写就行，name 配合 name@view.vue 能做命名视图。transition 和 keepalive 默认不开，可以全局配，也可以在页面里用 definePageMeta 单独定。pageKey 控制什么时候重新渲染，传固定字符串只渲染一次，传函数按地址变，这里别用 $route。嵌套子页面要在父页面里再放一个 NuxtPage，子页面用 defineProps 或 useAttrs 接传下来的值。

categories:
  - 前端开发

tags:
  - nuxt4
  - NuxtPage
  - 嵌套路由
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="092 封面 NuxtPage 的五个 prop 与嵌套" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

`<NuxtPage>` 在官方文档里列了五个 prop，`name`、`route`、`pageKey`、`transition`、`keepalive`。真写项目的时候，前两个基本轮不到你动手，Nuxt 扫一遍 `app/pages/` 自己就把值算好了。剩下三个才算常用，其中 `pageKey` 最需要想一下，嵌套子页面时又绕不开它。

`name` 是给命名视图用的，告诉 `<RouterView>` 去匹配路由记录里对应名字的组件；`route` 是已经解析好组件的路由位置。这两个值 Nuxt 扫目录时就填好了，所以 `<NuxtPage />` 空着写就行，除非你在做命名视图，才会手动传 `name`。

命名视图是 Nuxt 4.5 加进来的，一个路由可以往父组件里几个 `<NuxtPage>` 出口同时塞东西。文件按 `name@view.vue` 起名字，比如 `app/pages/parent/child.vue` 旁边再放一个 `child@sidebar.vue`，父页面里写 `<NuxtPage />` 和 `<NuxtPage name="sidebar" />`，访问 `/parent/child` 时两个文件分别进两个出口。没匹配上的出口就空着。有个细节得留意，`definePageMeta` 只读默认那个文件，写在 `child@sidebar.vue` 里的 meta 不生效。

`transition` 和 `keepalive` 管的是页面切换时的表现。默认情况下 Nuxt 两个都不开，想开可以在 `nuxt.config` 里配全局，也可以在 `<NuxtPage>` 上直接写 `transition`、`keepalive` 属性，还能针对某一页在 `definePageMeta` 里单独定。`keepalive` 打开后页面切走再切回来，组件里的状态还在，父路由底下带动态子页面时这个最有用，直接写 `<NuxtPage keepalive />` 就能保住父路由的状态。开 `transition` 有个前提，页面得有单个根元素，HTML 注释也算元素，根元素不唯一的话客户端切路由时过渡会失败，页面干脆不渲染。

`pageKey` 决定 `<NuxtPage>` 什么时候重新渲染。传个不变的字符串，比如 `<NuxtPage page-key="static" />`，页面只在第一次挂载时渲染一次，之后路由怎么变都不重来。要按地址变，就传函数 `<NuxtPage :page-key="route => route.fullPath" />`。官方特意提醒这里别用 `$route` 对象，会跟 `<Suspense>` 的渲染出问题。我更习惯在页面里用 `definePageMeta` 写 `key`，同样能接一个函数，省得在模板里堆太长。

子页面嵌套靠的是文件目录加一个 `<NuxtPage />`。建 `app/pages/parent.vue` 和 `app/pages/parent/child.vue`，Nuxt 会生成 `/parent` 和 `/parent/child` 两条路由。想让 `child.vue` 显示出来，就得在 `parent.vue` 里再放一个 `<NuxtPage />`，光建文件不会自己冒出来。子页面要接父页面传下来的值，父页面写 `<NuxtPage :foobar="123" />`，子页面用 `defineProps` 接，没声明 prop 的话用 `useAttrs` 也能拿到。子页面什么时候重渲染，同样可以用 `pageKey` 或在子页面里 `definePageMeta({ key })` 控制，做过渡时经常这么配。

我的用法是能空着就空着，`name` 和 `route` 不碰，过渡和缓存按需在 `definePageMeta` 里给单页开，嵌套父页面里老老实实补一个 `<NuxtPage />`。这几个 prop 和 `definePageMeta` 的写法想挨个试一遍，我常开 https://tools.cmdragon.cn/zh 查点零碎细节，顺手放在这儿。

自查可以过这几句。

- [ ] `<NuxtPage>` 的五个 prop 是哪五个，哪两个通常不用自己传？
- [ ] `name` 配合 `name@view.vue` 怎么把两个文件塞进同一个路由？
- [ ] `transition` 和 `keepalive` 默认开吗，开 `transition` 对页面根元素有什么要求？
- [ ] `pageKey` 传固定字符串和传函数分别是什么效果，这里为什么别用 `$route`？
- [ ] 建了 `parent.vue` 和 `parent/child.vue` 之后，子页面靠什么显示出来？

下一篇看 `<NuxtLink>` 怎么跳页面，以及它跟普通 a 标签差在哪。

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/api/components/nuxt-page
- https://nuxt.com/docs/4.x/directory-structure/app/pages
- https://nuxt.com/docs/4.x/api/utils/define-page-meta

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
