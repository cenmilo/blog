---
url: /posts/bf553efebbe003620aa9717c02c75376/
title: 063 - composables 与 utils：自动导入的两条来源与它们的边界
date: 2026-12-02T09:00:00+08:00
updated: 2026-12-02T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：app/composables 与 app/utils 都提供自动导入，官方说明两者的扫描与导入方式相同，utils 目录的作用是给工具函数一个语义位置。具名导出按导出名注册，默认导出按文件名去掉扩展名后的驼峰形式注册。两个目录默认只扫描顶层文件，嵌套文件需要从 index 再导出，或者通过 imports.dirs 扩大扫描。类型写入 .nuxt/imports.d.ts，需要 prepare、dev 或 build 生成。app/utils 只在 Vue 应用侧可用，server/utils 才会在 server 目录自动导入，跨两侧共享的代码放在 shared。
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

<img src="https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="063 封面 自动导入" alt="屏幕上的函数与导入代码" style="max-width:100%;border-radius:8px;"/>

## 两条来源

`app/composables` 用来放 Vue 组合式函数，`app/utils` 用来放工具函数。两个目录都会把导出内容自动导入到应用的 `.js`、`.ts` 和 `.vue` 文件里。

官方在 utils 页面说得很直接，两条目录的自动导入工作方式与扫描方式相同。`app/utils` 的存在意义是语义区分，让组合式函数和其它工具函数有各自的落点。它不会给函数增加额外能力。

响应式也归在这个边界外。官方写明 `app/composables` 不提供额外响应式能力，响应式来自 Vue 的 `ref` 和 `reactive`。响应式代码同样可以写在目录之外。

## 名字从哪里来

具名导出按导出名注册。

```ts
export const useFoo = () => {
  return useState('foo', () => 'bar')
}
```

默认导出按文件名注册。官方示例中的 `use-foo.ts` 和 `useFoo.ts` 都会得到 `useFoo()`，规则是文件名去掉扩展名后转成驼峰。

```ts
export default function () {
  return useState('foo', () => 'bar')
}
```

`utils` 页给了同样的两种形态。`utils/index.ts` 里可以把 `Intl.NumberFormat` 的解构结果重命名为 `formatNumber`，随后在模板里直接用这个名字。`utils/random-entry.ts` 的默认导出会注册成 `randomEntry()`。

## 类型生成

Nuxt 会在底层生成 `.nuxt/imports.d.ts` 来声明这些自动导入的类型。官方要求先运行 `nuxt prepare`、`nuxt dev` 或 `nuxt build`，类型文件才会出现。

如果开发服务器没跑起来就新写了一个组合式函数，TypeScript 可能报 `Cannot find name 'useBar'`。官方把这个报错和类型生成时机直接连在一起。

## 扫描范围

两个目录默认只扫描顶层文件。官方给出的目录树里，`composables/index.ts` 和 `composables/useFoo.ts` 会被扫描，`composables/nested/utils.ts` 不会。

要让嵌套文件进入自动导入，官方推荐从顶层 `index.ts` 再导出一次。

```ts
export { utils } from './nested/utils.ts'
```

另一条路是改 `imports.dirs`。官方示例给出三档范围，只扫顶层，扫一层深度且限定扩展名，或者递归扫描整个目录。

```ts
export default defineNuxtConfig({
  imports: {
    dirs: [
      '~/composables',
      '~/composables/*/index.{ts,js,mjs,mts}',
      '~/composables/**',
    ],
  },
})
```

递归范围会把整个子树都变成自动导入来源，名字冲突的概率也随之增加。选择范围时只看需要的层级即可。

## 应用侧与服务端侧

`app/utils` 里的函数只在 Vue 应用部分可用。官方写明只有 `server/utils` 会在 `server` 目录里自动导入。服务端路由写好后想用一个 `app/utils` 函数，按这条规则它不会自动出现。

跨两侧共用的位置是 `shared`。官方进一步把类型拆成三处，`app/types` 给 Vue 应用，`server/types` 给 Nitro 服务端，`shared/types` 给两侧共用。类型也可以按同样的方式自动导入。

## 自查

- [ ] 两个目录在扫描规则上有什么关系
- [ ] 默认导出怎样得到注册名
- [ ] 自动导入类型写在哪个生成文件里
- [ ] 嵌套文件怎样进入扫描范围
- [ ] `server/api` 能否自动导入 `app/utils`
- [ ] 两侧共享类型放在哪个目录

## 下一篇

064 - assets 与 public：一个会被构建改写，一个原样提供

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/app/composables
- https://nuxt.com/docs/4.x/directory-structure/app/utils
- https://nuxt.com/docs/4.x/guide/concepts/auto-imports
- https://nuxt.com/docs/4.x/directory-structure/shared
