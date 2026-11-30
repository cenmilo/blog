---
url: /posts/95efea14eed378ee2e3842155bb5f093/
title: 059 - layouts 目录：布局名怎么生成、props 怎么传、集中管理怎么走
date: 2026-11-28T09:00:00+08:00
updated: 2026-11-28T09:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary: >-
  摘要：布局文件的名字由它的路径与文件名共同决定，官方给了两张对照表并明确"重复的路径段会被去掉"：~/layouts/desktop/default.vue 得到 desktop-default、~/layouts/desktop-base/base.vue 得到 desktop-base、~/layouts/desktop/index.vue 得到 desktop；官方紧接着建议让文件名与它生成的名字一致（desktop/DesktopDefault.vue → desktop-default）。启用布局的方式有三种：在页面用 definePageMeta 设 layout 属性、设 <NuxtLayout> 的 name prop、或在路由规则里设 appLayout（官方标注 v4.3，并说明它适合在配置里集中管理布局、或用于那些没有对应页面组件的路由如 catch-all）；没有指定时使用 app/layouts/default.vue。运行时可用 setPageLayout 切换，配合 definePageMeta({layout:false}) 还可以在页面内部自己放 <NuxtLayout>，此时官方要求它不能是页面的根元素（或禁用过渡）。v4.4 起可以给布局传 props：definePageMeta 里把 layout 写成 { name, props } 对象、或 setPageLayout('panel', { sidebar: true, title: 'Dashboard' })，并且官方说明 props 会依据布局自己的 defineProps 完整定型、能在编辑器里拿到自动补全与类型检查。另外官方在页首用 tip 指出：出于最佳性能，此目录里的组件会在使用时通过异步导入自动加载。

categories:
  - 前端开发

tags:
  - nuxt4
  - 布局
  - 命名规则
  - props
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="059 封面：布局" alt="桌面上的网页设计草图" style="max-width:100%;border-radius:8px;"/>

026 那篇我讲了要不要用布局这个判断。这一篇讲剩下的三件工程事，布局名是怎么从文件路径算出来的、props 怎么传进去、以及怎么在配置里集中管理而不是逐页写。

先看性能那条 tip，很多人读布局文档会直接跳过：布局是异步导入的，用到时才加载。

这条把 012 讲过的分包落到了布局上：布局不打进主块让每个页面都背上它，而是用到才取。所以很重的公共 UI 放布局，代价比放 `app.vue` 小——054 那条 note 说 `app.vue` 里的 JS 与 CSS 会全局进每个页面，布局这层是按需的。

布局名怎么生成？官方先给了条规范化：布局名会转成 kebab-case，`someLayout` 变成 `some-layout`。

嵌套路径有专门规则：布局在嵌套目录里时，名字由路径目录与文件名共同决定，重复的段会被去掉。

三种落法放一起看：`~/layouts/desktop/default.vue` 得到 `desktop-default`，`~/layouts/desktop-base/base.vue` 得到 `desktop-base`，`~/layouts/desktop/index.vue` 得到 `desktop`。

第一种是目录名加文件名，`default` 不消失，它在子目录里就是具体那个布局。第二种最有意思，`desktop-base/base.vue` 的文件名 `base` 和目录后缀 `base` 重复，重复段被去掉，正好是官方那句 duplicate segments being removed 的落点。第三种 `index.vue` 被吃掉，只剩目录名 `desktop`。

官方配套给了条建议：让文件名和它生成的名字一致。`~/layouts/desktop/DesktopDefault.vue` 得到 `desktop-default`，`~/layouts/desktop-base/DesktopBase.vue` 得到 `desktop-base`，`~/layouts/desktop/Desktop.vue` 得到 `desktop`。

两张表并排看，差别就一个：文件名要不要长得像结果名。官方推荐后者——`DesktopDefault.vue` 生成 `desktop-default`，一眼能预期；`default.vue` 就看运气了，在不在子目录决定它变成 `desktop-default` 还是 `desktop`。

用布局有三种入口：页面里用 `definePageMeta` 设 `layout` 属性、`<NuxtLayout>` 的 `name` prop、路由规则里的 `appLayout` 属性。

外加默认那条，如果没有指定布局，会使用 `app/layouts/default.vue`。

前两种 026 讲过。这里补第三种，它的适用理由官方写得很具体。

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  routeRules: {
    // Set layout for specific route
    '/admin': { appLayout: 'admin' },
    // Set layout for multiple routes
    '/dashboard/**': { appLayout: 'dashboard' },
    // Disable layout for a route
    '/landing': { appLayout: false },
  },
})
```

官方给的适用理由很具体：想在配置里集中管理、不逐页写；或者要把布局套到没有对应页面组件的路由上——比如一个 catch-all 匹配一大片路径。

后半句是 `appLayout` 独有的能力：`/dashboard/**` 这种通配、catch-all 匹配到的众多路径，逐页的 `definePageMeta` 覆盖不到——catch-all 就一个文件，却匹配很多路径。

另外注意示例里 `appLayout: false` 这一行，它能关掉布局，这与下一节的 `layout: false` 是同一语义的两种入口。

运行时切换用 `setPageLayout`。

```vue [app/pages/index.vue]
<script setup lang="ts">
function enableCustomLayout () {
  setPageLayout('custom')
}

definePageMeta({
  layout: false,
})
</script>

<template>
  <div>
    <button @click="enableCustomLayout">
      Update layout
    </button>
  </div>
</template>
```

注意这两行的搭配，`definePageMeta({ layout: false })` 加事件里 `setPageLayout('custom')`。官方这个示例本身就说明，先声明这个页面默认不套布局，再在运行时决定套哪个。

页面也可以自己套布局：设 `layout: false`，然后在页面内部用 `<NuxtLayout>` 组件，完全控制。

官方给的这一对文件里，父页面把 `<NuxtLayout name="custom">` 放在一个 `<div>` 里面。

```vue [app/pages/index.vue]
<script setup lang="ts">
definePageMeta({
  layout: false,
})
</script>

<template>
  <div>
    <NuxtLayout name="custom">
      <template #header>
        Some header template content.
      </template>

      The rest of the page
    </NuxtLayout>
  </div>
</template>
```

```vue [app/layouts/custom.vue]
<template>
  <div>
    <header>
      <slot name="header">
        Default header content
      </slot>
    </header>
    <main>
      <slot />
    </main>
  </div>
</template>
```

有条 important 要求别漏：页面里用 `<NuxtLayout>` 时，它不能是根元素，除非禁用布局与页面过渡。

这和 026 那条布局必须有单一根元素、且根不能是 `<slot />` 是两条不同层面的规则，一条管布局文件本身，一条管布局组件在页面里的位置。上面这对示例正好同时满足两条，`custom.vue` 的根是 `<div>`，而 `index.vue` 里的 `<NuxtLayout>` 被包在 `<div>` 里。

v4.4 起布局能收 props。第一种写法是 `definePageMeta` 里把 `layout` 写成对象。

```vue [app/pages/dashboard.vue]
<script setup lang="ts">
definePageMeta({
  layout: {
    name: 'panel',
    props: {
      sidebar: true,
      title: 'Dashboard',
    },
  },
})
</script>
```

```vue [app/layouts/panel.vue]
<script setup lang="ts">
const props = defineProps<{
  sidebar?: boolean
  title?: string
}>()
</script>

<template>
  <div>
    <aside v-if="sidebar">
      Sidebar
    </aside>
    <main>
      <h1>{{ title }}</h1>
      <slot />
    </main>
  </div>
</template>
```

官方 tip：props 会按布局自己的 `defineProps` 完整定型，编辑器里直接有自动补全和类型检查。

这一条把类型闭环做上了，布局文件里 `defineProps` 写什么类型，页面里那个 `props` 对象就只能填什么，填错键名会在编辑器里被标出来。

第二种在运行时：`setPageLayout` 动态切换布局时直接带 props。

```ts
setPageLayout('panel', { sidebar: true, title: 'Dashboard' })
```

## 自查

- [ ] `~/layouts/desktop/index.vue` 与 `~/layouts/desktop/default.vue` 生成的布局名分别是什么？
- [ ] `desktop-base/base.vue` 为什么得到 `desktop-base`？官方哪句话解释了这个？
- [ ] `appLayout` 与 `definePageMeta({layout})` 相比，官方指出它多能覆盖什么场景？
- [ ] 在页面内部使用 `<NuxtLayout>` 时，官方的那条 important 要求是什么？
- [ ] 布局的 props 类型是从哪里来的？两种传法分别怎么写？
- [ ] 为什么「很重的公共 UI 放布局」比放 `app.vue` 代价小？

## 下一篇

060 讲 `app/middleware/`：官方在这一节列了三种中间件、「只扫描顶层文件与子目录的 index」这条目录规则，以及那条最容易被撞的禁令——中间件里不能用 `useRoute()`，要用函数参数或 `useRouter()` 的 `currentRoute` 代替。
