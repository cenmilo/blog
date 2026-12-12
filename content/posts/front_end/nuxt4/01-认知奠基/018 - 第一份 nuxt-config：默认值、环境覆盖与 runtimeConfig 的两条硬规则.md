---
url: /posts/85b8a88c532f2e4f783d4ce24816e0a0/
title: 018 - 第一份 nuxt-config：默认值、环境覆盖与 runtimeConfig 的两条硬规则
date: 2026-10-18T09:00:00+08:00
updated: 2026-10-18T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：依据 Nuxt 官方配置与运行时配置文档，说明 nuxt.config 的文件位置、扩展名与重启行为，并逐条列出 runtimeConfig 的可见性、序列化限制、两条环境变量覆盖硬规则、destr 类型转换以及 appSecret 的特殊地位。
categories:
  - 前端开发
tags:
  - nuxt4
  - 认知奠基
  - 原理
  - 构建
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="018 封面 配置与运行时" alt="配置文件与环境变量示意" style="max-width:100%;border-radius:8px;"/>

## 配置文件本身

配置目录文档说 Nuxt 可以用单个 nuxt.config 文件配置，扩展名可以是 .js、.ts 或 .mjs。最小写法是导出一个 defineNuxtConfig 调用，这个 helper 全局可用，不需要导入。如果愿意，也可以从 nuxt/config 显式导入它。

这份文件还会被频繁提到，添加脚本、注册模块、改渲染模式都要经过它。配置文档另外说明，Nuxt 检测到主配置文件，以及 .env、.nuxtignore、.nuxtrc 这几个点文件变化时，会做一次完整重启。改了配置却没反应，先确认这次重启有没有发生。

## runtimeConfig 的可见性

运行时配置文档给的形状是顶层放私有键，public 下放公开键。官方说把 apiBase 加进 runtimeConfig.public 时，Nuxt 会把它加进每个页面的 payload，服务端和浏览器都能访问。公共运行时配置在 Vue 模板里还能用 $config.public 访问。

pick 一下这里的边界。public 下的值会进 payload，浏览器能看到，它属于公开常量。顶层键只在服务端可用。

两侧行为并不对称。官方用重要提示强调，在客户端只有 runtimeConfig.public 和 Nuxt 内部使用的 runtimeConfig.app 里的键可用，而且这个对象既可写又响应式。在服务端整个运行时配置都可用，但它是只读的，目的是避免上下文共享。一份进程要服务多个请求，服务端那个对象若是可写的，改一次就会把某个请求的值带给后面的请求。

## 两条硬规则

环境变量覆盖有两条必须记住的要求，官方把它们写成关键要求。

第一条，自定义的运行时配置变量必须在 nuxt.config 里声明，这样能保证任意环境变量不会被暴露给应用代码。没声明的键，环境变量写得再对也读不到。

第二条，只有特定命名的环境变量能覆盖配置属性，也就是以 NUXT_ 开头的大写变量，用下划线分隔键和大小写变化。对照官方的例子，apiSecret 对应 NUXT_API_SECRET，public 下的 apiBase 对应 NUXT_PUBLIC_API_BASE，中间的 PUBLIC 来自它的层级。

```ts
export default defineNuxtConfig({
  runtimeConfig: {
    apiSecret: '',
    public: {
      apiBase: '',
    },
  },
})
```

两条规则合起来解释了一个常见困惑。明明在部署平台设了环境变量却读不到，通常是键没在 nuxt.config 里声明，或者变量名没按 NUXT_ 加下划线的规则写。

## 三条官方明写的坑

第一条，把默认值设成另一个名字的环境变量只在构建期有效。官方说把 runtimeConfig 值设成 process.env.OTHER_VARIABLE 这样的写法只在构建时起作用，运行时会坏，建议用与 runtimeConfig 对象结构匹配的环境变量名。正解是留空值，再配对应的 NUXT_ 变量。

第二条，环境变量值会被 destr 自动转成 JavaScript 类型。官方举例 NUXT_MY_VAR 等于 4848e0 会变成数字 4848。要让值保持字符串，环境变量值本身要带字面的双引号，在 .env 里写成带引号的形式，在 shell、Dockerfile 或托管面板里要确保引号是值的一部分，没有被 shell 剥掉。纯数字的密钥会被解析成数字，这类问题只在部分环境出现，很难查。官方还专门提到这是开发者使用 runtimeConfig 时最容易犯的错误。

第三条，.env 在运行时不被读取。Nuxt CLI 内置了对开发、构建和 generate 阶段读取 .env 的支持，但运行已经构建好的服务器时，.env 不会被读取。这条直接决定部署做法，运行时的值要来自平台的变量面板或容器 env，把 .env 一起上传没有用。

## 序列化限制

官方说运行时配置在传给 Nitro 之前会被序列化，任何无法序列化再反序列化的东西，例如函数、Set、Map，都不该写在 nuxt.config 里。这些代码要放进 Nuxt 或 Nitro 插件、中间件里。

这条和配置只是数据的定位是一体两面。nuxt.config 是构建期求值的配置，但它的值要经过序列化才能到达运行时，逻辑属于插件，不属于配置。

## appSecret 是个例外

以 app 为前缀的运行时配置键被保留给 Nuxt，目前是 runtimeConfig.app 和 runtimeConfig.appSecret，官方说不要把它们用于自己的值。appSecret 是应用的根密钥，模块和端侧特性用 deriveSecret 从它派生自己的密钥，会话辅助函数默认用它来密封。它默认为空字符串，只在服务端可用。

它和别处不同的一点是可以用 NUXT_APP_SECRET 设置，而不需要在 nuxt.config 里声明键。官方给的生成命令是 openssl rand -base64 32。

配套要求也值得记。每个环境用不同的值，但在同一环境的各次部署和各实例之间保持稳定，改这个值会让依赖它的会话或签名失效。开发时只有在 appSecret 未设置的情况下，Nuxt 才生成随机密钥存进 .nuxt/app-secret，构建时永远不会生成，所以要在每个部署环境都设置 NUXT_APP_SECRET。生产环境不会替你生成这个值。

## 自查

- [ ] 自定义运行时配置键是否都在 nuxt.config 里声明
- [ ] 变量名是否按 NUXT_ 加大写加下划线的规则写
- [ ] 纯数字或形似配置文本的密钥值是否给值本身加了引号
- [ ] 部署时用的是平台变量还是随包上传的 .env
- [ ] 配置里有没有函数或 Map 这类不可序列化的值
- [ ] 每个部署环境是否都设了 NUXT_APP_SECRET

## 下一篇

019 - 一次访问的完整顺序：服务端七步、浏览器五步与每步能介入的钩子

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/nuxt-config
- https://nuxt.com/docs/4.x/api/nuxt-config
- https://nuxt.com/docs/4.x/guide/going-further/runtime-config
