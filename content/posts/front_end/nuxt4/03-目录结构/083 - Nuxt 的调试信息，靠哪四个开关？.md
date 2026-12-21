---
url: /posts/d92b4e7a1c8f3056b9d2e4a7f1c80635/
title: 083 - Nuxt 的调试信息，靠哪四个开关？
date: 2026-12-18T10:00:00+08:00
updated: 2026-12-18T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：想让 Nuxt 多说点或者少说点，配置里主要动四处。debug 打开调试模式，服务端打印钩子的名字和耗时，浏览器里打印参数。sourcemap 管服务端和客户端的源码映射，默认只给服务端。logLevel 调构建日志的详细程度，CI 里会自动变安静。devtools 打开开发期的面板。我排查问题一般先把 sourcemap 和 debug 打开，日志级别留默认。

categories:
  - 前端开发

tags:
  - nuxt4
  - nuxt-config
  - debug
  - sourcemap
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="083 封面 Nuxt 调试开关" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

排查问题的时候想让 Nuxt 多吐点信息，或者嫌它太吵想让它安静些，配置里能动手的地方主要四处。这四处各有各的管法，混在一起容易改错地方。

先说 `debug`。官方的说法是设成 `true` 打开调试模式，眼下会在服务端打印钩子的名字和耗时，在浏览器里把钩子的参数也打出来。类型是布尔，默认 `false`。它还能设成一个对象去开某几项调试，不过配置页没把对象里有哪些键列出来，只说了可以这么设，所以我没照着写具体键名。想让它干活，最稳的就是写个 `true`。

```ts
export default defineNuxtConfig({
  debug: true,
})
```

再说 `sourcemap`。它管的是服务端和客户端的源码映射怎么生成，类型是对象，默认是服务端开、客户端关。传一个布尔值就同时作用于两端，除此之外还有 `hidden` 和 `nosource` 两种取值。官方把四种取值的意思说得很细，`true` 生成映射并且把引用写进最终产物，`false` 不生成，`hidden` 生成但不把引用写进产物，`nosource` 生成映射但不带原始源码，只有文件名和行号对应关系。

这里有个细节值得记一下。服务端构建的源码映射默认是开的，客户端在开发模式下也开。用 Vite 的时候，从 `future.compatibilityVersion: 5` 起，开发期的 CSS 源码映射关掉了，这是跟着 Vite 的默认走的，Nuxt 也不给 SSR 构建开。真要在客户端开 CSS 映射，得走 `vite.dev.sourcemap.css`。我一般不改这处默认值，客户端映射平时用不上，真需要堆栈对回源码再单独开。

第三处是 `logLevel`。它调的是构建日志的详细程度，类型字符串，默认 `info`。有个自动的行为我第一次看到觉得挺省事，跑在 CI 里或者没有 TTY 的时候，它会自己变成 `silent`，在 Vite 里对应 `silent`，在 webpack 里对应 `none`。也就是说日志吵不吵，有时候跟你的配置没关系，是运行环境替你决定了。

第四处是 `devtools`。它是打开开发期的 Nuxt DevTools 面板，配置页对这一项只写了一句话，说它是给开发期用的，类型和默认值都没给。我想了下，这类工具开关多数靠开发模式自己带出来，平时不用专门配，就没去猜它该填什么值。

这四处分管的事不一样。`debug` 是运行时的钩子信息，`sourcemap` 是源码映射，`logLevel` 是构建日志，`devtools` 是开发面板。配置页是把它们分别列在各处的，并没有专门写一段说这四个是一组。标题里说四个，指的就是这几个跟调试输出有关的配置项，我按各自的原文讲。

调试指南页里还写了另外一套办法，`nuxt dev --inspect` 起 Node inspector，再配 VS Code 或者 JetBrains 的调试文件，可以在 IDE 里打断点。这条走的是命令行和编辑器，跟上面四个配置项不是一回事。我排查构建阶段的问题用那四个，要断点跟服务端代码才上 inspector。

真要动手，我的顺序是先开 `sourcemap` 和 `debug`，日志级别留默认让它按环境自己调，devtools 交给开发模式带。这样能看到钩子的耗时和参数，堆栈也能对回源码，够用了。等定位到具体位置，再把临时开的东西关掉，免得留着影响正常开发。

自查可以过这几句。

- [ ] `debug` 默认是什么值，打开后服务端和浏览器各打印什么？
- [ ] `sourcemap` 默认给谁开，`hidden` 和 `nosource` 分别是什么意思？
- [ ] `logLevel` 在什么环境下会自动变 `silent`？
- [ ] `devtools` 这一项配置页给了哪些信息？
- [ ] `--inspect` 这套办法和四个配置项有什么不同？

下一篇看命令行那几个调试办法，和配置里的开关怎么分工。

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/api/nuxt-config
- https://nuxt.com/docs/4.x/guide/going-further/debugging

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
