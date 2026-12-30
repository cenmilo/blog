---
url: /posts/4c1f8a3e9d2b7056ac8e1f3d9b2a7065e/
title: 091 - NuxtPage 与 RouterView，为什么必须用前者？
date: 2026-12-29T10:00:00+08:00
updated: 2026-12-29T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1516321165247-4aa89a48be28?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：NuxtPage 是 RouterView 外面包了一层，官方明确说要用前者替代后者，因为它多管了内部状态，直接用 RouterView 时 useRoute 可能拿到错的路径。这层包装里默认带 Suspense，Transition 和 KeepAlive 可以按需打开。开过渡时页面得有单个根元素。我写 app.vue 一律用 NuxtPage，不会去手换 RouterView。

categories:
  - 前端开发

tags:
  - nuxt4
  - NuxtPage
  - RouterView
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1516321165247-4aa89a48be28?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="091 封面 NuxtPage 与 RouterView" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

Nuxt 的入口 `app.vue` 里，页面出口写 `<NuxtPage />`。官方文档要求用它替掉 `<RouterView />`，少了这一层，`useRoute()` 有可能返回不对的路径。

按官方的说法，`<NuxtPage>` 是在 `<RouterView>` 外面包了一层，多管了一部分内部状态。它显示 `app/pages/` 里的顶层或嵌套页面，`name` 和 `route` 两个属性 Nuxt 扫目录就自己解析好了，不用传。

这层包装里到底套了什么，官方文档给了模板。

```vue
<template>
  <RouterView v-slot="{ Component }">
    <Transition>
      <KeepAlive>
        <Suspense>
          <component :is="Component" />
        </Suspense>
      </KeepAlive>
    </Transition>
  </RouterView>
</template>
```

最里面是 `<Suspense>`，外面可选的 `<KeepAlive>` 和 `<Transition>`。默认情况下 Nuxt 不打开 `<Transition>` 和 `<KeepAlive>`，要开就在 `nuxt.config` 里配，或者在 `<NuxtPage>` 上写 `transition`、`keepalive` 属性，也可以针对某一页在 `definePageMeta` 里定。

`<Suspense>` 是默认就在的，带来的一个差别得知道。普通 Vue 应用切页时，新页面组件要等旧的完全卸载后才挂载；Nuxt 因为用了 `<Suspense>`，新页面会在旧页面卸载之前就挂载。这点跟纯 Vue 的直觉不一样，碰上页面生命周期的钩子顺序时别被绕进去。开 `<Transition>` 还有个前提，页面得有单个根元素，HTML 注释也算元素，根元素不唯一的话客户端切路由时过渡会失败、页面干脆不渲染。

几个常用的属性也顺带记一下。`pageKey` 控制 `<NuxtPage>` 什么时候重新渲染，可以传个不变的字符串让它只渲染一次，也可以传 `route => route.fullPath` 按路径变；更推荐在页面里用 `definePageMeta` 写 `key`。官方特意提醒这里别用 `$route` 对象，会跟 `<Suspense>` 的渲染冲突。`name` 对应命名视图，按 `name@view.vue` 的文件名约定来。此外传下去的自定义属性会透传给页面组件，页面用 `defineProps` 或者 `useAttrs` 接。

嵌套路由也是靠它。父页面 `app/pages/parent.vue` 里再放一个 `<NuxtPage />`，就能把 `app/pages/parent/child.vue` 显示出来，不用另写路由配置。

我的做法很简单。入口和嵌套父页面里一律写 `<NuxtPage />`，不去手换成 `<RouterView />`，省得 `useRoute()` 出些查起来费劲的怪问题。真要调过渡或缓存，优先用它的属性，别自己在模板里另搭一套 `<RouterView>`。想把这些属性和页面 meta 的写法挨个试一遍，我常开 https://tools.cmdragon.cn/zh 查点零碎细节，顺手放在这儿。

自查可以过这几句。

- [ ] 官方为什么说要用 `<NuxtPage>` 替代 `<RouterView>`？
- [ ] `<NuxtPage>` 的包装里默认开了哪一层，`Transition` 和 `KeepAlive` 默认开吗？
- [ ] 开 `<Transition>` 时页面为什么必须有单个根元素？
- [ ] `pageKey` 怎么控制重新渲染，这里为什么别用 `$route`？
- [ ] 嵌套路由里，子页面靠什么显示出来？

下一篇看 NuxtPage 的五个 prop 怎么用，子页面怎么嵌套。

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/api/components/nuxt-page
- https://nuxt.com/docs/4.x/directory-structure/app/pages

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
