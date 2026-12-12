---
url: /posts/41281857c43ef6e43b2d5a57d2641170/
title: 064 - assets 与 public：一个会被构建改写，一个原样提供
date: 2026-12-03T09:00:00+08:00
updated: 2026-12-03T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1504384308090-c894fdcc538d?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 用 public 与 app/assets 两类目录处理样式表、字体和图片。public 里的文件在服务器根路径按原样提供，文件名保持不变，适合 robots.txt 与 favicon.ico 这类文件。app/assets 里的文件交给 Vite 或 webpack 处理，转换常用于压缩与缓存失效，引用路径使用 ~/assets 前缀，并且不会获得 /assets 开头的静态 URL。模板中的静态字符串 src 会被构建工具改写，public 路径会在渲染时应用 app.baseURL，打包路径还会解析成带哈希的输出文件；运行时拼出的绑定路径不会被改写，也不会自动加 baseURL。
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

<img src="https://images.unsplash.com/photo-1504384308090-c894fdcc538d?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="064 封面 静态资源" alt="桌面上的开发工作区与资源文件" style="max-width:100%;border-radius:8px;"/>

## 两个目录的分工

我把 nuxt.com 的 `public`、`app/assets` 和入门资源页放在一起看。官方把样式表、字体和图片分成两类位置。

`public` 目录里的文件在服务器根路径提供，并且不被构建过程修改。官方举例说它适合必须保留文件名的 `robots.txt`，也适合大概率不会变化的 `favicon.ico`。`public/img/nuxt.png` 会对应到 `/img/nuxt.png`。

`app/assets` 目录按约定存放希望被 Vite 或 webpack 处理的文件。构建工具会通过插件或 loader 处理样式表、字体、SVG 等资源，转换通常服务于性能或缓存失效，例如样式表压缩和浏览器缓存更新。

这个目录没有自动扫描功能，官方也允许换一个名字。引用时使用 `~/assets` 前缀。Nuxt 不会把这里的文件作为 `/assets/my-file.png` 这样的静态 URL 提供，需要固定 URL 时应使用 `public`。

## 静态字面量会被改写

官方专门写了静态 `src` 与动态 `src` 的差别。模板里的 `src` 是字符串字面量时，构建工具会把它改写成运行时 helper，用来解析最终 URL。

`/img/nuxt.png` 这样的 public 路径会被包一层，渲染时应用 `app.baseURL`。`~/assets/img/nuxt.png` 这样的打包路径还会变成 import，解析到带哈希的输出文件。

因为 `app.baseURL` 在运行时应用，静态 public 路径在部署时才确定 base URL 的场景里也能工作。这个改写只发生在构建工具能看见的字面路径上。

## 绑定路径不会得到同样待遇

绑定 src 的值如果在运行时组装，构建工具就看不到它，也就不会做上面的改写。字符串会按写出来的样子使用。

```vue
<template>
  <img :src="`~/assets/img/${name}.png`">
</template>
```

这个写法不会工作，因为 Vite 没有机会把它识别成 import。运行时拼出的 `/img/${name}.png` 虽然可以命中 `public` 里的文件，却不会被自动加上 `app.baseURL`。应用部署在站点子路径时，需要自己用 `useRuntimeConfig().app.baseURL` 拼前缀，官方举例提到 `joinURL`。

## 运行时才知道路径时

文件不需要处理和哈希时，放进 `public`，再用 URL 访问。官方说明 `public` 文件保留原文件名，组件里可以用 `computed` 拼出 `/img/${name}.png`。

使用 Vite 且候选文件有限时，可以逐个写动态 import。每个 import 都带字面路径，构建期能找到文件，运行时只加载被选中的模块。

候选文件很多且同目录同扩展名时，可以用变量动态 import。官方限制只有文件名部分可以动态，目录和扩展名要留在 import 里，构建期才能收集可能的文件。

需要更宽的模式时，`import.meta.glob` 可以一次建立映射表。官方说明 glob 导入默认懒加载，把 `eager` 设为 `true` 会同步拿到 URL，但每个匹配资源仍然进入构建输出，初始 JavaScript 可能变大，小资源也可能被内联。

在服务端渲染标记里使用懒导入得到的 URL 之前，要先等待导入结果。官方同时提醒 Vite 的 `new URL(..., import.meta.url)` 模式不适用于 SSR。

## 自查

- [ ] `public` 文件在构建中会不会改名
- [ ] 哪些文件适合放进 `public`
- [ ] `app/assets` 文件能不能用 `/assets` 静态 URL 访问
- [ ] 静态字符串 `src` 会被怎样改写
- [ ] 运行时拼出的路径为什么拿不到 `app.baseURL`
- [ ] glob 导入设置 `eager` 后有什么代价

## 下一篇

065 - server 地图：api、routes、middleware、plugins、utils、types

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/public
- https://nuxt.com/docs/4.x/directory-structure/app/assets
- https://nuxt.com/docs/4.x/getting-started/assets
