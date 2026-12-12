---
url: /posts/2bd98a990aa9032d79ef1bc9bb5fb206/
title: 038 - nuxt generate 的真实身份：prerender 为 true 的 build
date: 2026-10-24T11:00:00+08:00
updated: 2026-10-24T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt generate 触发 nuxt build 并把 prerender 设为 true，把每条路由预渲染成 HTML 文件。它的选项表与 build 对应，静态托管会得到 200.html 和 404.html 回退页，预渲染路由还写出 _payload.json。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="038 封面 预渲染" alt="生成静态页面的 Nuxt 命令" style="max-width:100%;border-radius:8px;"/>

## generate 实际调用的是 build

generate 的命令页写得很直接，这条命令把每条路由预渲染成普通 HTML 文件，放到静态托管服务上。页面还写明它触发 nuxt build，并把 prerender 参数设成 true。所以 generate 的选项表和 build 那一页几乎重合，--target、--dotenv、--envName、--extends、--profile 都在。

少了的是 --prerender。原因在上面那句里，generate 已经替你打开了它。--profile 的计时报告同样要 Nuxt v4.4 才有完整的 perf-report.json 和 perf-trace.json。

## 静态托管拿到什么

部署页给了两条静态路线。ssr 为 true 时，构建期预渲染路由，这是 generate 的默认行为，同时生成 200.html 和 404.html 两个单页回退页，用来接动态路由和 404。预渲染过的路由还会写出 _payload.json，里面是构建期抓到的数据，客户端导航时直接复用。

另一条把 ssr 设成 false。这时 generate 只输出 .output/public/index.html 入口和 JS 包，HTML 里留一个空的 div。部署页提醒这条路会丢掉预渲染的 SEO 收益，建议用 ClientOnly 包住不能服务端渲染的部分。

## fallback 页要不要自己配

nuxt generate 和 nuxt build --prerender 都会自动生成那两个回退页。如果用 build 加 routeRules 只预渲染部分路由，就得自己在配置里把 /200.html 标成 prerender。

```ts
export default defineNuxtConfig({
  routeRules: {
    '/200.html': { prerender: true },
  },
})
```

部署页还提到 experimental.prerenderErrorPages，打开后会在构建期把 error.vue 服务端渲染进 404.html。各家静态主机认的回退文件名不一样，部署后再去核对重写规则。

## 自查

- [x] 写明 generate 触发 build 并设 prerender 为 true
- [x] 对照 generate 与 build 的选项表差异
- [x] 记录 200.html、404.html 与 _payload.json 的作用
- [x] 说明 ssr 为 false 时的输出形态
- [x] 只引用 nuxt.com 官方页面
- [x] 配置片段与命令来自部署页和命令页

## 下一篇

039 - nuxt preview 与 nuxt start 的选项全表与对照 dev 的差别

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/generate
- https://nuxt.com/docs/4.x/getting-started/deployment
- https://nuxt.com/docs/4.x/api/commands/build
