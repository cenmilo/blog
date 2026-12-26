---
url: /posts/7c1b9e4a2d8f5036be1a7c4d9e2f608b3/
title: 082 - ignorePrefix 到底管哪几个目录？
date: 2026-12-20T10:00:00+08:00
updated: 2026-12-20T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：ignorePrefix 官方只列了四个目录，app/pages、app/layouts、app/middleware 和 public，默认值是个短横线，文件名以它开头，构建时就跳过。components 不在这份名单里，加横线前缀照样注册成组件。我遇到想排除的文件，先看它在不在四个目录里，不在就换成 ignore 的 glob 写法。

categories:
  - 前端开发

tags:
  - nuxt4
  - nuxt-config
  - ignorePrefix
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="082 封面 Nuxt ignorePrefix" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

有人把 `ignorePrefix` 当成全项目通用的开关，在 components 里放了个横线开头的文件，等着它被跳过，结果组件照样注册。这个配置项管的是几个写死的目录，出了那几个目录就不管用。

官方给的原话列的很清楚。文件名以 `ignorePrefix` 指定的前缀开头，并且待在这几个目录里的，构建过程会跳过它。目录一共四个，`app/pages/`、`app/layouts/`、`app/middleware/`、`public/`。类型是字符串，默认值是一个短横线 `-`。

```ts
export default defineNuxtConfig({
  ignorePrefix: '-',
})
```

所以默认情况下，往 `app/pages/` 里丢一个 `-draft.vue`，它不会变成路由。放在 `public/` 里的 `-notes.txt`，也不会被当作静态文件提供出去。官方对这件事的说法是，免得某些文件在构建出来的应用里被处理或者提供出去。我自己的理解是，给草稿和临时文件留了个不用删就能藏起来的办法。

那份名单里没有 components。给组件文件加横线前缀，不影响它被自动注册。我一开始觉得这事挺怪，既然 pages 和 layouts 都管，组件怎么就漏了。3.x 的配置文档里列的是同一批目录，也没有 components，这份清单从 3 到 4 一直没变。想让某些组件不被扫描，官方在 components 的目录配置里另给了 `pattern` 和 `ignore` 两个 glob 选项，那是另一条路。

这里还有个容易混的地方。`public/` 在项目根目录，另外三个都在 `app/` 下面。升级文档把 `public/` 归到 `rootDir` 那一层，让它留在 `app/` 外面。所以这个前缀的生效范围横跨两处，判定它管不管一个文件，别只看目录名像不像，要看它是不是这四个里的一个。

配置页还列了一个 `ignore`，跟这个是一对。`ignorePrefix` 只认文件名开头的那一段，`ignore` 收的是 glob，匹配上的文件在构建时忽略，可定制程度更高。它的默认数组里有一条 `**/-*.*`，跟短横线前缀是同一个意思，只是换成了 glob 写法。我平时按前缀藏文件就用 `ignorePrefix`，规则一复杂，比如想按后缀排除 story 文件，就用 `ignore` 加自己的 glob，不去硬改默认数组。

自查可以过这几句。

- [ ] `ignorePrefix` 管哪四个目录？
- [ ] 它的默认值是什么，什么样的文件会被跳过？
- [ ] components 里的文件加横线前缀，会被忽略吗？
- [ ] `ignorePrefix` 和 `ignore` 各按什么匹配？
- [ ] `public/` 在项目根的哪一层，为什么容易判断错？

下一篇看 Nuxt 的调试信息，靠哪四个开关。

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/api/nuxt-config
- https://nuxt.com/docs/3.x/api/nuxt-config
- https://nuxt.com/docs/4.x/directory-structure/app/components
- https://nuxt.com/docs/4.x/getting-started/upgrade

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
