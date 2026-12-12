---
url: /posts/c0705b160198d1c3cfbee5e017f3636f/
title: 037 - nuxt build 与 --target：构建目标怎么选
date: 2026-10-24T10:00:00+08:00
updated: 2026-10-24T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt build 产出 .output 目录，并把 NODE_ENV 设为 production。--target 指定服务端构建器的部署目标，旧名 --preset 依然可用。--prerender 会把目标固定成 static，--profile 的完整计时报告需要 Nuxt v4.4。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="037 封面 构建目标" alt="终端中运行的 Nuxt 构建命令" style="max-width:100%;border-radius:8px;"/>

## build 到底产出什么

我把命令页和部署页对着读了一遍。npx nuxt build 会在项目里造出 .output 目录，应用代码、服务端和依赖都在里面，命令结束还会报一次构建耗时。ROOTDIR 位置参数默认是点号，也能用 --cwd 另指一个根目录。

build 会把 process.env.NODE_ENV 设成 production。--envName 没给时按 production 解析配置覆盖，同一个配置在 dev 下按 development 解析。--dotenv 可以重复给，靠后的文件覆盖靠前的。

## --target 填的是预设名

--target 接收的是服务端构建器的部署目标，命令页举的例子有 node-server 和 vercel，netlify 也在其中。旧参数 --preset 仍然收得到，两个都不传时，CLI 依次读 NITRO_PRESET 和 SERVER_PRESET 这两个环境变量。

预设也能写进配置。下面这段用 node-server，部署页说它是没有指定也没有自动探测到目标时的默认输出格式。

```ts
export default defineNuxtConfig({
  nitro: {
    preset: 'node-server',
  },
})
```

用 node-server 构建完，可以直接跑 .output/server/index.mjs 起一个 Node 服务。部署页给的启动方式是 NODE_ENV=production node .output/server/index.mjs，默认监听 3000 端口。想要多进程，部署页建议把 NITRO_PRESET 设成 node_cluster，工作按轮询分给各个进程。

## --prerender 会把目标钉成 static

--prerender 让 build 顺带把静态路由预渲染出来。命令页专门提醒，这个开关总会把 target 设成 static，所以 --target 和它同时出现时，目标按 static 走。部署页提到 nuxt build --prerender 会生成 200.html 和 404.html 两个单页回退页，静态主机按自己的规则指过去就行。

## --profile 的计时报告

--profile 会在项目根写一份 nuxt-build.cpuprofile，退出时再写 JSON 报告。命令页说 perf-report.json 和 perf-trace.json 这类构建计时来自 Nuxt 自身的性能采集，要 Nuxt v4.4 或更新版本才有，老版本仍然会写 CPU profile。--profile=verbose 会把完整报告打到控制台。

## 自查

- [x] 写清 build 产物目录与 NODE_ENV 的取值
- [x] 覆盖 --target 的取值和环境变量回退顺序
- [x] 说明 --prerender 对 target 的影响
- [x] 记录 --profile 输出文件与版本下限
- [x] 只引用 nuxt.com 官方页面
- [x] 每段都对照了命令页或部署页的事实

## 下一篇

038 - nuxt generate 的真实身份：prerender 为 true 的 build

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/build
- https://nuxt.com/docs/4.x/getting-started/deployment
- https://nuxt.com/docs/4.x/api/commands
