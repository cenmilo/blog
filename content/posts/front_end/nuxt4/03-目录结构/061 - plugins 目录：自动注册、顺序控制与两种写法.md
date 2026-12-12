---
url: /posts/011d93307c010507397017c618d4f51d/
title: 061 - plugins 目录：自动注册、顺序控制与两种写法
date: 2026-11-30T09:00:00+08:00
updated: 2026-11-30T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1587620962725-abab7fe55159?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 在 Vue 应用创建时读取 app/plugins 目录并自动加载插件，顶层文件和子目录 index 文件会被注册，子目录里的其他文件需要在 nuxt.config 的 plugins 选项中列出。文件名可用 .server 或 .client 后缀限定运行环境，也可用数字前缀控制注册顺序。插件支持函数式写法和对象式写法，后者提供 name、enforce、order、parallel、dependsOn 与 hooks。对象式写法的这些字段会接受构建期静态分析，Nuxt 也会静态预加载钩子监听器。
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

<img src="https://images.unsplash.com/photo-1587620962725-abab7fe55159?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="061 封面 插件注册" alt="代码编辑器与插件目录示意" style="max-width:100%;border-radius:8px;"/>

## 扫描范围

我把 nuxt.com 的目录索引和 `app/plugins` 页面对照着读。官方文档说 Nuxt 在 Vue 应用创建时读取 `app/plugins` 目录，里面的插件会自动注册，不必再逐个写进 `nuxt.config`。

自动注册有边界。只有目录顶层文件，或任意子目录里的 `index` 文件会被扫描。官方示例里 `foo.ts` 会被注册，`bar/baz.ts` 与 `bar/foz.vue` 不会，`bar/index.ts` 目前会被注册但已标记为 deprecated。

要给子目录里的文件做注册，官方给的写法是在 `nuxt.config.ts` 的 `plugins` 数组里列出路径。这个入口也可以用于那些不按默认扫描规则放置的插件文件。

```ts
export default defineNuxtConfig({
  plugins: [
    '~/plugins/bar/baz',
    '~/plugins/bar/foz',
  ],
})
```

文件名还有运行环境后缀。`something.server.ts` 只在服务端加载，`something.client.ts` 只在客户端加载。官方文档在 Vue 指令一节也用这两个后缀给纯客户端指令配一个服务端桩文件。

## 两种写法

函数式写法只有一个参数，也就是 `nuxtApp`。

```ts
export default defineNuxtPlugin((nuxtApp) => {
  // use nuxtApp here
})
```

对象式写法把顺序、依赖和钩子放进同一个配置对象。

```ts
export default defineNuxtPlugin({
  name: 'my-plugin',
  enforce: 'pre',
  async setup (nuxtApp) {
    // plugin body
  },
  hooks: {
    'app:created' () {
      const nuxtApp = useNuxtApp()
    },
  },
  env: {
    islands: true,
  },
})
```

`setup` 对应函数式写法的插件本体。`hooks` 可以直接注册 Nuxt 应用运行时钩子，官方说明对象式写法会静态预加载钩子监听器，因此钩子定义不必围着注册顺序做补偿。

对象式写法对字段写法有要求。`name`、`enforce`、`order`、`parallel` 和 `dependsOn` 会在构建期被静态分析。官方建议把对象直接传给 `defineNuxtPlugin`，字段用字面量，或者用同文件顶层的 `const`。把 `import.meta.server` 放进 `enforce` 的三元表达式会让 Nuxt 退回运行时解析，并给出警告。

`env.islands` 控制插件是否在运行 island 组件或服务端专属组件时执行。官方例子把它设为 `true`，并说明设为 `false` 就会跳过那类渲染。

## 顺序和依赖

默认加载是顺序执行。文件名可用数字前缀排序，例如 `01.myPlugin.ts` 在 `02.myOtherPlugin.ts` 之前注册，后一个插件就能读到前一个插件注入的内容。

排序按字符串做，不按数值做。官方专门提醒 `10.myPlugin.ts` 会排在 `2.myOtherPlugin.ts` 前面，所以个位数编号要补零。

对象式写法还有两个控制点。`parallel` 让 Nuxt 不必等当前插件执行完就继续加载下一个，`dependsOn` 用插件名声明等待关系。插件之间出现循环依赖时，Nuxt 会警告并忽略其中一条依赖，让流程继续。

## 插件里的组合式函数

插件里可以直接调用自动导入的组合式函数和工具函数。官方同时给出两个限制。

组合式函数如果依赖稍后才注册的插件，可能拿不到需要的东西。插件会在其他应用逻辑之前按顺序调用，这个时点限制了可调用范围。

组合式函数如果依赖 Vue 生命周期，也不会按组件里的习惯工作。插件绑定的是 `nuxtApp`，普通 Vue 组合式函数通常绑定当前组件实例，两者不在同一个位置。

插件可以提供 helper。官方例子在返回值里写 `provide`，组件里通过 `useNuxtApp()` 拿到带 `$` 前缀的键。同一页又建议优先使用 `app/composables` 来放 helper，理由是避免污染全局命名空间，并让主入口包保持较小。

如果提供的 helper 是 `ref` 或 `computed`，模板里不会自动解包。官方把这一点归因于 Vue 对非顶层 ref 的处理方式。

## 自查

- [ ] `app/plugins` 里哪些文件会被自动注册
- [ ] 子目录中的插件文件怎样注册
- [ ] `.server` 与 `.client` 后缀各自限定哪一侧
- [ ] 哪些对象字段会被构建期静态分析
- [ ] 文件名数字前缀为什么要补零
- [ ] `parallel` 与 `dependsOn` 分别改变什么行为

## 下一篇

062 - components 目录：组件名怎么从路径生成、扫描顺序与手动注册

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure
- https://nuxt.com/docs/4.x/directory-structure/app/plugins
- https://nuxt.com/docs/4.x/api/composables/use-nuxt-app
- https://nuxt.com/docs/4.x/guide/concepts/auto-imports
