---
url: /posts/95318d75cddb231d8505d6ab129fa2ae/
title: 051 - 路径别名与 srcDir：~、~~、#build 各指到哪一层
date: 2026-10-29T09:00:00+08:00
updated: 2026-10-29T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 4 的 srcDir 默认指向 app，相对路径以 rootDir 为基准，别名里单波浪号指向 app、双波浪号指向根目录、#build 指向 .nuxt 构建目录，这些别名还会写入生成的 tsconfig，webpack 上下文中引用别名需要单波浪号前缀。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="051 封面 路径别名" alt="路径指向关系的示意画面" style="max-width:100%;border-radius:8px;"/>

## srcDir 把源码根挪到 app

Nuxt 4 的 srcDir 默认指向 app，Nuxt 3 在兼容模式下则是点号。这个路径可以写成相对路径，相对的是 rootDir。换句话说，Nuxt 4 一上来就把浏览器应用的代码收进 app 目录，server、public、shared 这些仍留在根目录。

自定义 srcDir 时有个容易漏掉的点。官方特别提醒要把 app.config 放到新 srcDir 的根上。

## ~ 与 ~~ 分别指哪

别名表里，单个波浪号指向 rootDir 下的 app，@ 与它一样。两个波浪号指回 rootDir 本身，@@ 跟它相同。差别只在层级，写一个就少爬一层相对路径。

文档里的默认别名可以这样看。

```json
{
  "~": "/<rootDir>/app",
  "@": "/<rootDir>/app",
  "~~": "/<rootDir>",
  "@@": "/<rootDir>",
  "#shared": "/<rootDir>/shared",
  "#server": "/<rootDir>/server",
  "#build": "/<rootDir>/.nuxt",
  "assets": "/<rootDir>/app/assets",
  "public": "/<rootDir>/public"
}
```

## 井号别名各有去处

#shared 指向 shared 目录，#server 指向 server 目录，两端代码因此有稳定的入口。

#build 指向 .nuxt，也就是构建目录。#internal/nuxt/paths 单独指向 .nuxt 下的 paths.mjs。assets 指向 app/assets，public 指向根目录的 public。这些名字和目录一一对应，记起来比数相对层数省事。

## webpack 上下文的写法限制

在 webpack 场景里，图片地址和 CSS 中引用别名必须带单个波浪号前缀，JavaScript 不受这条限制。文档给的例子是在模板的 img 地址和 CSS 的 url 里写以 ~images 开头的路径。

## 别名会进生成的 tsconfig

这些别名会被写进生成的 tsconfig.app.json 和 tsconfig.server.json，编辑器因此能给出路径提示和类型补全。想加自己的别名，用 alias 配置往里补。buildDir 默认是 rootDir 下的 .nuxt，dir 选项则能改各目录的默认值，比如把 pages 从 app/pages 换成别的名字。官方在 dir 那节劝了一句，非必要保持默认。

## 自查

- [ ] 知道 Nuxt 4 的 srcDir 默认是 app
- [ ] 能说出 ~ 指向 app 而 ~~ 指向 rootDir
- [ ] 记得 #build 落在 .nuxt 构建目录
- [ ] 了解 webpack 上下文里别名要带单波浪号
- [ ] 知道别名会写进生成的 tsconfig
- [ ] 能说出 buildDir 与 dir 配置的区别

## 下一篇

052 - .nuxt 目录：生成物、虚拟文件系统与为什么不能手改

## 本文依据

- https://nuxt.com/docs/4.x/api/nuxt-config
- https://nuxt.com/docs/4.x/directory-structure/app/app-config
- https://nuxt.com/docs/4.x/directory-structure/nuxt-config
