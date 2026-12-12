---
url: /posts/d0ab308fd555598abb61894de72b6a33/
title: 060 - middleware 目录：三种中间件、扫描规则与不能用 useRoute 的禁令
date: 2026-11-29T09:00:00+08:00
updated: 2026-11-29T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：路由中间件分匿名内联、命名和全局三种，前两种可在 definePageMeta 定义，全局带 .global 后缀在每次路由变化时运行。名字规范化为 kebab-case，只有目录顶层文件或子目录的 index 文件会被注册，index 从所在文件夹取名。执行顺序是全局先跑再按页面声明顺序，全局之间默认按文件名字母序，可用带前导零的编号控制。返回值为空则放行，navigateTo 重定向且服务端默认 302，abortNavigation 停止导航。官方禁止在中间件里用 useRoute，要求用 to 与 from 参数，因为中间件里没有当前路由的概念。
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

<img src="https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="060 封面 路由中间件" alt="路径检查点的示意画面" style="max-width:100%;border-radius:8px;"/>

## 三种中间件

路由中间件是在导航到某条路由之前运行的代码。官方列了三种。

匿名也叫内联，直接写在页面里。命名的放在 middleware 目录，被页面用时通过异步导入加载。全局的放在同一目录、带 .global 后缀，每次路由变化都会跑。前两种可以在 definePageMeta 里声明。

名字虽然像，它和 server 目录下的中间件是两回事。路由中间件跑在应用的 Vue 那一侧，服务端中间件跑在 Nitro 那一侧，目录同名而层级不同。

## 扫描规则

中间件名会转成 kebab-case，myMiddleware 变成 my-middleware。

扫描范围有个容易踩的限制，只有目录顶层的文件，或者任意子目录里的 index 文件会被注册。index 文件从包含它的文件夹取名，auth/index.ts 注册成 auth。

也就是说子目录里的普通文件不会被注册，想按目录分组就把入口写成那个目录的 index.ts。

## 返回值决定去留

路由中间件接收 to 和 from 两个参数。和 vue-router 的导航守卫不同，这里不传第三个 next 参数，重定向或取消导航靠返回值。

```ts
export default defineNuxtRouteMiddleware((to, from) => {
  if (to.params.id === '1') {
    return abortNavigation()
  }
  if (to.path !== '/') {
    return navigateTo('/')
  }
})
```

返回值的含义官方逐条写明。什么都不返回就放行，进入下一个中间件或完成导航。navigateTo 重定向，服务端发生时默认用 302，带 redirectCode 301 则改成 301。abortNavigation 停止当前导航，带参数则以错误拒绝。

官方例子里那句提醒很实用，重定向前先检查 to.path，否则会掉进无限重定向循环。另一条建议是只用官方的助手函数做跳转，vue-router 文档里的其它返回值也许能用，但未来可能变动。

## 执行顺序

顺序是全局中间件先跑，再按页面声明的顺序跑。全局之间默认按文件名字母序。

想控制全局之间的先后，官方建议加带前导零的编号，比如 01.setup.global.ts 排在 02.analytics.global.ts 前面。这里有个字符串排序的坑，10 打头的会排在 2 打头的前面，所以个位数要补零。

还有个容易意外的行为，服务端渲染或生成的站点，初始页的中间件在渲染时跑一次，客户端还会再跑一次。想跳过可以用 import.meta.server 或 import.meta.client 判断，也可以只在首次水合时跳过。即使服务端在中间件里抛了错、渲染了错误页，浏览器里它仍会再跑一遍。

## useRoute 禁令

官方措辞最重的一条在这里，始终用 to 和 from 参数访问下一个和上一个路由，完全避免在中间件上下文里用 useRoute。

理由讲得很硬，中间件里没有当前路由这个概念，因为它可能中止导航或重定向到别的路由，useRoute 在这里永远不会准确。

还有个间接命中的情况。你调用的组合式函数内部用了 useRoute，就算中间件里没直接写，也会触发警告。解法是把函数改成接收路由参数，让调用方把 to 传进去。

插件里可以用 addRouteMiddleware 动态加中间件，也能在 pages:extend 钩子里按构建期条件挂命名中间件，后者会覆盖页面里 definePageMeta 设的同名中间件。

## 自查

- [ ] 能说出三种中间件各自的定义方式
- [ ] 知道只有顶层文件和子目录 index 会被注册
- [ ] 明白不写 return 是放行而不是阻止
- [ ] 知道 navigateTo 在服务端默认的状态码及如何改成 301
- [ ] 会解释全局中间件为什么要用前导零编号
- [ ] 能说清为什么中间件里不能用 useRoute

## 下一篇

061 - plugins 目录：自动注册、顺序控制与两种写法

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/app/middleware
- https://nuxt.com/docs/4.x/directory-structure/server
- https://nuxt.com/docs/4.x/directory-structure
