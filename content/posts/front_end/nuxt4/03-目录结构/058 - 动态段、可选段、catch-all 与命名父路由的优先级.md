---
url: /posts/29fe2ecba921d34131f17448776b0cde/
title: 058 - 动态段、可选段、catch-all 与命名父路由的优先级
date: 2026-11-27T09:00:00+08:00
updated: 2026-11-27T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1524661135-423995f22d0b?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：文件名里的方括号决定路由形态，单层方括号生成动态参数，文件名或目录名可混用多个参数与固定文本，双层方括号让参数可选并同时匹配根路径与带值路径，三个点的 catch-all 文件会匹配该路径下所有路由且参数是数组。官方的优先级规则是命名父路由胜过嵌套动态路由，对 /foo/hello 而言 foo.vue 优先于 foo/[slug].vue，想分别匹配应改用 foo/index.vue 加 foo/[slug].vue。嵌套路由靠父页面再放一个 NuxtPage，路由分组用圆括号目录名且不进 URL。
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

<img src="https://images.unsplash.com/photo-1524661135-423995f22d0b?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="058 封面 动态路由" alt="路线与分支的示意画面" style="max-width:100%;border-radius:8px;"/>

## 单层方括号生成动态参数

方括号里的内容会被转成动态路由参数，文件名或目录名里可以混入多个参数，也能和写死的文本拼在一起。

官方给的结构把固定前缀和两层参数放在一条路径上。

```bash
-| pages/
---| index.vue
---| users-[group]/
-----| [id].vue
```

访问 /users-admins/123 时，模板里读 $route.params.group 和 $route.params.id，渲染出 admins 和 123。

组合式 API 里用 useRoute 拿同一个对象，它的等价物是选项式 API 的 this.$route。

## 双层方括号让参数可选

想让参数可选，要写两层方括号。官方给了两种落法，[[slug]]/index.vue 和 [[slug]].vue，两者都会同时匹配根路径和带值的路径。

写成单层就不是可选的了。判据是缺这个参数时路由还要不要命中，要，就用双层。

## catch-all 给你的是数组

想接住某个路径下的所有路由，文件名写成三个点加参数，比如 [...slug].vue。

访问 /hello/world 时，$route.params.slug 是一个数组，内容是 hello 和 world。参数和普通动态段的类型差别就在这里，一个是字符串，一个是数组，处理时别拿错。

## 命名父路由优先

官方写了一条明确的优先级，命名父路由胜过嵌套动态路由。对 /foo/hello 而言，foo.vue 会优先于 foo/[slug].vue。

想让 /foo 和 /foo/hello 分别命中不同页面，得改成 foo/index.vue 加 foo/[slug].vue。只写 foo.vue 的话，它会把 /foo/hello 一起抢走。

症状看起来像参数页没生效，实际是优先级在起作用。按官方给的写法调整目录就能分开。

## 嵌套路由和分组

嵌套路由靠父页面里再放一个 NuxtPage 显示子页面。官方生成的路由对象里，父路由叫 parent，子路由叫 parent-child，子路由的路径是相对的 child，不带斜杠。父到子传值靠给 NuxtPage 加属性，子页面用 defineProps 收。

分组用圆括号目录名，不进 URL。把文件放进 (marketing) 目录，生成的还是 about 和 contact 这样的路径，分组名只留在路由元数据里。

## 自查

- [ ] 知道单层方括号生成动态参数
- [ ] 能说出可选参数为什么要写双层方括号
- [ ] 知道 catch-all 的参数是数组不是字符串
- [ ] 明白 /foo/hello 为什么命中 foo.vue
- [ ] 会写出分开 /foo 与 /foo/hello 的目录
- [ ] 了解嵌套路由要在父页面放 NuxtPage

## 下一篇

059 - layouts 目录：布局名怎么生成、props 怎么传、集中管理怎么走

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/app/pages
- https://nuxt.com/docs/4.x/directory-structure
- https://nuxt.com/docs/4.x/directory-structure/app/app
