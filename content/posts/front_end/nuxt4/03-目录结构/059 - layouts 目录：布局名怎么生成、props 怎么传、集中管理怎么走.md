---
url: /posts/95efea14eed378ee2e3842155bb5f093/
title: 059 - layouts 目录：布局名怎么生成、props 怎么传、集中管理怎么走
date: 2026-11-28T09:00:00+08:00
updated: 2026-11-28T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：布局通过 NuxtLayout 启用，名字规范化为 kebab-case，嵌套目录下的布局由路径和文件名拼接且重复段会被去掉，未指定时用 default.vue。使用布局有 definePageMeta 的 layout、NuxtLayout 的 name 和路由规则的 appLayout 三种入口，appLayout 适合集中管理和 catch-all 之类没有对应页面文件的路径。布局必须有单一根元素且根不能是 slot，页面里的 NuxtLayout 也不能当根元素，v4.4 起可通过 definePageMeta 的对象写法或 setPageLayout 给布局传 props 并按 defineProps 定型。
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

<img src="https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="059 封面 布局目录" alt="页面外壳与版式的示意画面" style="max-width:100%;border-radius:8px;"/>

## 先启用再谈名字

布局要靠在 app.vue 里放 NuxtLayout 才启用，通常写成 NuxtLayout 包住 NuxtPage。官方在页首给了条性能上的说法，这个目录里的组件在使用时通过异步导入加载。

布局名会转成 kebab-case，someLayout 变成 some-layout。没指定名字时，用的是 layouts 目录下的 default.vue。

## 名字从路径和文件来

布局在嵌套目录里时，名字由它自己的路径目录和文件名一起决定，重复的段会被去掉。

```bash
-| layouts/
---| desktop/
-----| default.vue
---| desktop-base/
-----| base.vue
---| desktop/
-----| index.vue
```

对应的三个名字。desktop/default.vue 得到 desktop-default，desktop-base/base.vue 得到 desktop-base，desktop/index.vue 得到 desktop。

第二个最值得看，文件名 base 和目录后缀 base 重复，去掉一段后正好是 desktop-base。第三个里 index 被吃掉，只剩目录名。官方于是建议让文件名和生成结果一致，比如直接写 DesktopDefault.vue。

## 三种入口与集中管理

使用布局有三条路。页面里用 definePageMeta 设 layout，设 NuxtLayout 的 name 属性，或者在路由规则里设 appLayout。

前两条把选择写在页面或根组件里。appLayout 是 v4.3 加的，把选择搬进 nuxt.config。

```ts
export default defineNuxtConfig({
  routeRules: {
    '/admin': { appLayout: 'admin' },
    '/dashboard/**': { appLayout: 'dashboard' },
    '/landing': { appLayout: false },
  },
})
```

官方给它的适用理由有两条，想在配置里集中管理而不逐页写，或者要覆盖没有对应页面组件的路由。catch-all 一个文件匹配一大片路径，逐页写 layout 够不着，appLayout 正好补上这一段。示例里的 appLayout false 用来关掉某个路由的布局。

运行时也能切换，用 setPageLayout。想在页面内部自己控制，就设 layout 为 false，再在页面里放 NuxtLayout 并指定名字。这时官方有条要求，页面里的 NuxtLayout 不能是根元素，除非关掉过渡。

## 布局文件的两条硬要求

和页面一样，布局文件必须有单一根元素，这样布局切换时才能应用过渡。这条根元素还不能使用 slot。

页面里放 NuxtLayout 时它是被调用的组件，不能当根；布局文件里那个根是布局本身，也不能是 slot。两条管的是不同位置。

## v4.4 起能传 props

给布局传值有两种写法。一种在 definePageMeta 里把 layout 写成对象，列出 name 和 props。

```ts
definePageMeta({
  layout: {
    name: 'panel',
    props: {
      sidebar: true,
      title: 'Dashboard',
    },
  },
})
```

另一种在运行时，setPageLayout 后面直接跟上 props。

```ts
setPageLayout('panel', { sidebar: true, title: 'Dashboard' })
```

官方说明 props 会按布局自己的 defineProps 完整定型，编辑器里能拿到自动补全和类型检查。布局那边 props 写成什么类型，页面这头的对象就得填什么。

## 自查

- [ ] 知道布局名会规范化成 kebab-case
- [ ] 能说出嵌套目录下布局名怎么拼、重复段怎么处理
- [ ] 未指定布局时默认用哪个文件
- [ ] 知道 appLayout 相比逐页设置多覆盖了哪种场景
- [ ] 了解布局根元素不能是 slot
- [ ] 会用 definePageMeta 对象写法和 setPageLayout 传 props

## 下一篇

060 - middleware 目录：三种中间件、扫描规则与不能用 useRoute 的禁令

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/app/layouts
- https://nuxt.com/docs/4.x/directory-structure/app/app
- https://nuxt.com/docs/4.x/directory-structure
