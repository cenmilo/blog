---
url: /posts/406a489d9ece74f5c4867d22a061b45b/
title: 043 - nuxt analyze：看清生产包里每一块占了多少
date: 2026-10-26T10:00:00+08:00
updated: 2026-10-26T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt analyze 先构建 Nuxt，再分析生产包，官方把整条命令标为实验特性。结束后默认起一个本地服务展示报告，除非传 --no-serve 或环境里有 CI。报告分客户端与 Nitro 服务端两份，每次运行按 --name 存进 analyzeDir 下自己的目录。--json 改写出 client.json 和 nitro.json，含每个模块的大小与引用关系。解析期间默认不预渲染路由。
categories:
  - 前端开发
tags:
  - nuxt4
  - CLI
  - 命令
  - 工具链
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="043 封面 包体分析" alt="分析生产包体积的终端报告" style="max-width:100%;border-radius:8px;"/>

## 它先构建再分析

我把 analyze 的命令页对着 build 页读了一遍。analyze 会构建 Nuxt 并分析生产包，官方把这条命令整体标为实验特性。构建结束时，结果默认由一个本地服务器提供，除非你传 --no-serve，或者环境里设了 CI。

它会自己跑一次构建，所以用的不是现成的 .output。命令同样把 NODE_ENV 设成 production，--cwd、--logLevel、--dotenv 和 --extends 的写法与 build 一致。

本地服务默认取 PORT 环境变量，没有就落到 3000，端口被占用时会在 3000 到 3100 之间另找一个。

## 两份报告和它们的去处

服务会链接到两份报告，一份给客户端包，一份给 Nitro 服务端包。只有一份报告时，服务直接显示那一份。

每次运行写进 analyzeDir 下自己的目录，名字取自 --name，省略时用 default。想并排留几次结果，就分别给 before 和 after 这样的名字，同名再跑只替换那一次。名字里除了字母、数字、下划线和短横线，其余字符会被换成下划线，所以 after/fix 与 after_fix 落在同一目录。

客户端报告的路径可以用 build.analyze.filename 改，Nuxt 3 和 4 里 Nitro 报告对应 nitro.analyze.filename。

## json 模式给脚本读

加 --json 会写出 client.json 和 nitro.json，采用 rollup-plugin-visualizer 的 raw-data 格式，里面记着每个模块的大小、落入的 chunk，以及静态和动态引用。这个模式不起服务。若自定义报告名以 .html 结尾，实际文件会改成 .json 后缀。用 webpack 或 rspack 构建器时，client.json 是 webpack 的 stats 文件，不是 raw-data。

Nuxt 5 的 Nitro 报告需要项目里装了 rollup-plugin-visualizer，缺了就跳过这份；用 Vite 构建器时，Nuxt 会提出把它装成开发依赖。

## 为什么不预渲染

分析期间默认不预渲染路由。官方给的理由是预渲染会运行构建好的应用，它的输出并不是要测量的东西。确实需要时再传 --prerender。

## 自查

- [x] 写明 analyze 先构建再分析且属于实验特性
- [x] 记录本地服务的端口范围与 --no-serve
- [x] 说明 --name 决定报告目录及同名替换
- [x] 列出 --json 的两个文件与数据格式
- [x] 写出默认不预渲染的官方理由
- [x] 只引用 nuxt.com 官方页面

## 下一篇

044 - nuxt upgrade：改版本、重装依赖、清构建缓存一条命令做完

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/analyze
- https://nuxt.com/docs/4.x/api/commands/build
- https://nuxt.com/docs/4.x/api/commands
