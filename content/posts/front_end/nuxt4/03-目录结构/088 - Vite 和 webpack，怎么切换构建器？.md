---
url: /posts/b4e7c2a1d9f30856ae2c4b7d1e9f3058a/
title: 088 - Vite 和 webpack，怎么切换构建器？
date: 2026-12-26T10:00:00+08:00
updated: 2026-12-26T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：切构建器靠顶层 builder，默认 @nuxt/vite-builder，也就是 Vite。换 webpack 就把 builder 写成 webpack，还得显式装 @nuxt/webpack-builder。切换后 vite 那一组配置不再生效，要改写到 webpack 下面。typescript.builder 默认跟着 builder 推断，写模块的话建议设成 shared。另外顶层的 server.builder 管的是服务端 Nitro，跟前端这个不是一回事。我平时没特殊依赖就不动默认。

categories:
  - 前端开发

tags:
  - nuxt4
  - nuxt-config
  - builder
  - vite
  - webpack

---
<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="088 封面 Nuxt 构建器" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

决定打包用 Vite 还是 webpack，靠的是顶层一个 `builder`。官方定义说它是用来打包应用里 Vue 那部分的，默认 `@nuxt/vite-builder`，也就是 Vite。要换 webpack，写一行就够。

```ts
export default defineNuxtConfig({
  builder: 'webpack',
})
```

不过只改这一行还不够。官方特意提醒，用 `webpack` 或者 `rsbuild`，得自己在项目里显式装上 `@nuxt/webpack-builder` 或 `@nuxt/rsbuild-builder`，Nuxt 不会替你带。所以切 webpack 是两步，装包加改配置，少一步都会报错。

这一项的类型给得挺宽，`'vite' | 'webpack' | 'rsbuild' | 'rspack' | string | { bundle }`，除了几个内置名字，还能填包名或者一个带 `bundle` 函数的对象自己写构建器。官方目前带了三个，Vite、webpack、Rspack，其中 Rspack 从 Nuxt 4.7 起被弃用，推荐换 Rsbuild。要我说，多数项目用不上这些，默认 Vite 就挺好，只有老项目迁过来、或者依赖里卡了个只在 webpack 下能跑的 loader，才值得折腾。

切换之后最容易被忽略的，是配置键也跟着换。`vite` 那一组是传给 Vite 的，切到 webpack 后它就不起作用了，得把要调的东西挪到 `webpack` 下面。比如 CSS 提取走 `webpack.extractCSS`，默认是 `true`；开发期要不要往终端打客户端构建错误，走 `webpack.friendlyErrors`，默认也是 `true`；想看打包体积分布，用 `webpack.analyze`。这些名字都挂在 `webpack` 下，跟 `vite` 那套是平行的两套，别切了构建器还留着旧配置等它生效。

```ts
export default defineNuxtConfig({
  builder: 'webpack',
  webpack: {
    extractCSS: true,
    friendlyErrors: true,
  },
})
```

还有个和类型有关的地方。Nuxt 4 会按上下文生成好几份 tsconfig，`typescript.builder` 决定把哪套构建器类型包含进来。它默认跟着你的 `builder` 推断，默认就是 Vite，也可以设成 `false` 关掉，或者设成 `'shared'`。官方建议写模块的用 `'shared'`，好同时兼容几种构建器；普通项目不用管，让它自己推断就行。

另外别把两个 builder 弄混。顶层 `builder` 管的是前端 Vue 应用怎么打包，另有个 `server.builder` 管的是服务端 Nitro，默认是 `@nuxt/nitro-server`。官方构建器指南里讲得很清楚，builder 产出交给 Nitro，最终 `.output` 是 Nitro 打的，跟前端用 Vite 还是 webpack 无关。所以我换前端构建器时，压根不去动 `server.builder`。

真要动手我会先想清楚值不值得切。没有非 webpack 不可的依赖，就留在默认。确实要切，先装 `@nuxt/webpack-builder`，再把 `builder` 改过去，然后逐条把 `vite` 下的配置搬到 `webpack` 下，最后跑一次 dev 和 build 看插件、loader 有没有对不上的。真到动手这一步，查个包名、对照一下配置这类零碎事，我一般在 https://tools.cmdragon.cn/zh 上顺手就办了。

自查可以过这几句。

- [ ] `builder` 默认是什么，切 webpack 要改哪一行？
- [ ] 切 webpack 除了改配置，还要装哪个包？
- [ ] 切完之后 `vite` 下的配置还生效吗，该挪到哪？
- [ ] `typescript.builder` 默认怎么定，写模块建议用什么？
- [ ] 顶层 `builder` 和 `server.builder` 分别管哪一头？

下一篇看目录约定速查表，每个目录由哪个配置项决定、基准是谁。

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/api/nuxt-config
- https://nuxt.com/docs/4.x/guide/going-further/builders
- https://nuxt.com/docs/4.x/getting-started/upgrade

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
