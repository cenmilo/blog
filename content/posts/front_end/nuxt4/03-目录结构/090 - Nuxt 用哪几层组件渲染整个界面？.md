---
url: /posts/2e7c4a9f1b8d3056ac3e7f1b9d4a8062c/
title: 090 - Nuxt 用哪几层组件渲染整个界面？
date: 2026-12-28T10:00:00+08:00
updated: 2026-12-28T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：Nuxt 官方把搭界面拆成四层组件，app.vue、Pages、Layouts、Components。app.vue 是入口，每条路由都渲染它；有 pages 目录就用 NuxtPage 显示当前页；layouts 是包在页面外的壳，用 slot 接住页面；components 是各处复用的小块。嵌套起来是 app.vue 套 NuxtLayout，再套 NuxtPage。我只有一个布局时干脆省掉 layouts，直接在 app.vue 里写。

categories:
  - 前端开发

tags:
  - nuxt4
  - app.vue
  - layouts
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="090 封面 Nuxt 界面组件层" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

打开官方文档的 Views 那一节，开头一句话就把这件事说清了，Nuxt 提供好几层组件来搭应用界面。数下来是四层，`app.vue`、`Pages`、`Layouts`、`Components`，从最外面一层一层往里套。

最外面是 `app.vue`。官方管它叫入口，默认会给应用的每一条路由渲染它的内容。熟悉 Vue 的人会找 `main.js`，Nuxt 在背后替你做了，不用自己写。有没有 `app/pages/` 目录，决定了它要不要自己动手。没有 pages 目录时，Nuxt 不会引入 vue-router，`app.vue` 就是整个界面，做个落地页正合适。有 pages 目录时，`app.vue` 变成可选的，你不写 Nuxt 会自动补一个默认的。还有一点得记牢，加到 `app.vue` 里的 JS 和 CSS 都是全局的，会进到每一个页面。

第二层是 Pages。`app/pages/` 里一个文件对应一条路由，想让当前路由的页面显示出来，得在 `app.vue` 里放一个 `<NuxtPage />`。就这么一句，路由匹配到哪页就渲染哪页。

第三层是 Layouts。`app/layouts/` 放的是包在页面外面的壳，页头页脚这类几页共用的界面搁这儿。布局文件是 Vue 组件，用一个 `<slot />` 把页面内容接进来，默认认 `app/layouts/default.vue`，想给某些页换布局就在页面 meta 里指定。三层套起来在 `app.vue` 里长这样。

```vue
<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
```

官方还给了个挺实在的建议，整个应用只有一种布局的话，干脆别开 `app/layouts/`，直接在 `app.vue` 里写 `<NuxtPage />`，加上页头页脚就行。我一般也这么办，多一层布局就多一处要维护的文件，没必要。

第四层是 Components。`app/components/` 里的组件会被自动导入，按钮、菜单这种反复用的小块放这儿，在页面、布局、甚至别的组件里都能直接写标签，不用一句句 import。它跟前三层不是上下级的嵌套关系，而是散在各层里被拿来复用的零件。

`<NuxtLayout>` 自己还有几个细节。`name` 默认 `default`，传 `false` 可以把布局关掉，传别的名字得跟 `app/layouts/` 里的文件名一致，而且名字会转成 kebab-case，比如 `errorLayout.vue` 要写成 `error-layout`。它是通过 `<slot />` 渲染内容的，外面还会裹一层 Vue 的 `<Transition />` 来做布局切换，所以官方建议别把它当成页面组件的根元素。另外 `error.vue` 上也能用 `<NuxtLayout>`，错误页照样能套布局。

我理解这四层时，喜欢按「谁管全局、谁管一条路由」来分。`app.vue` 管的是所有路由都要的那份东西，Pages 落到具体某一条路由上。Layouts 夹在中间，给一组页面套同一副外壳。Components 又不一样，它是被各处拿来拼的零件，不占固定的一层。要改样式或加个全局脚本，先看它该落在哪一层，别一股脑堆进 `app.vue`。真想把各层的写法挨个试一遍，我常开 https://tools.cmdragon.cn/zh 查点零碎东西，顺手放这儿。

自查可以过这几句。

- [ ] 官方 Views 一节列的四层组件是哪四个？
- [ ] 没有 `app/pages/` 目录时，`app.vue` 是什么角色？
- [ ] 让当前页显示出来，要在 `app.vue` 里放哪个组件？
- [ ] 只有一种布局时，官方建议怎么做？
- [ ] `<NuxtLayout>` 的 `name` 默认是什么，为什么不建议当页面根元素？

下一篇看 NuxtPage 与 RouterView，为什么必须用前者？

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/getting-started/views
- https://nuxt.com/docs/4.x/directory-structure/app/app
- https://nuxt.com/docs/4.x/api/components/nuxt-layout

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
