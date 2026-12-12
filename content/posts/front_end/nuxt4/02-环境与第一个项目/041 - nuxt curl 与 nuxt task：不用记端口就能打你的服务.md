---
url: /posts/87a4f11f085b03c8d674b231c65e16a8/
title: 041 - nuxt curl 与 nuxt task：不用记端口就能打你的服务
date: 2026-10-25T11:00:00+08:00
updated: 2026-10-25T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt curl 从构建目录的 nuxt.lock 找到正在运行的 dev 服务，给一个路径就能发请求，HTTP 错误时以 22 退出。nuxt task 对接 Nitro 任务，分 list 与 run 两个子命令，run 的结果以 JSON 打印，任务开关要在配置里打开。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="041 封面 请求服务" alt="终端里向本地服务发送请求" style="max-width:100%;border-radius:8px;"/>

## curl 怎么找到你的服务

nuxt curl 发出的请求打给正在跑的 nuxt dev。它从构建目录里的 nuxt.lock 读出服务地址，所以给一个路径就够，不必知道端口最后落在哪。这个文件也划出了命令的边界，dev 没起来时没有目标可打，想请求别的服务器就传完整 URL。

-X 或 --method 指定方法，默认 GET，带了请求体就变 POST。-H 或 --header 重复给请求头，写成 Name 加冒号加 Value 的形式。-d 或 --data 给请求体，@- 从标准输入读，@文件名 从文件读。

-i 会把状态行和响应头一起带上，-I 只发 HEAD 并且只显示响应头，-v 把请求和响应头打到标准错误。--pretty 默认在终端里开着，走管道时关掉，用 --pretty 和 --no-pretty 可以强制开关。JSON、HTML、XML 这类文本在终端里会重新缩进并高亮，走管道时按字节原样输出。服务端回错误状态时命令以 22 退出，和 curl --fail 一致。

## task 对接的是 Nitro 任务

task 命令对着项目暴露的 Nitro 任务说话，默认也是找正在跑的 dev 服务，--url 可以改指别处。子命令有两个，list 列任务，run 按名字执行一个。list 加 --json 出 JSON，run 的结果本来就是 JSON。

run 的参数用 --payload 给，既可以是一整个 JSON 对象，也能拆成键值。命令页举的例子如下。

```sh
npx nuxt task run db:seed --payload.count=10
```

有个前提容易漏。Nitro 只有在任务开关打开时才扫 tasks 目录，服务里一个任务都看不到时，先检查配置。

```ts
export default defineNuxtConfig({
  nitro: {
    experimental: {
      tasks: true,
    },
  },
})
```

## 自查

- [x] 说明 curl 通过 nuxt.lock 定位 dev 服务
- [x] 写清方法、请求头与请求体的给法
- [x] 记录响应显示选项与退出码 22
- [x] 覆盖 task 的 list 与 run 两个子命令
- [x] 指出 Nitro 任务开关的配置位置
- [x] 只引用 nuxt.com 官方页面

## 下一篇

042 - nuxt info 与报障：一次收齐版本、模块与包管理器信息

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/curl
- https://nuxt.com/docs/4.x/api/commands/task
- https://nuxt.com/docs/4.x/api/commands/dev
