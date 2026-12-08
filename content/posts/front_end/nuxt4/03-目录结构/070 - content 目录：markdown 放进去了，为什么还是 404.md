---
url: /posts/fe5d1b847a5ddd0b16e573dcfe8c9622/
title: 070 - content 目录：markdown 放进去了，为什么还是 404
date: 2026-12-09T09:00:00+08:00
updated: 2026-12-09T09:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1510915228340-29c85a43dcfe?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：content/ 目录用来为你的应用创建一个基于文件的 CMS，但要点是它由 Nuxt Content 模块驱动而不是框架自带——Nuxt Content 读取你项目里的 content/ 目录并解析 .md、.yml、.csv 与 .json 文件，随模块带来四项能力：用内置组件渲染内容、用类 MongoDB 的 API 查询内容、用 MDC 语法在 Markdown 文件里使用你的 Vue 组件、自动生成导航。启用只需一条命令：npx nuxt module add content，同时装上 @nuxt/content 并把它登记进 nuxt.config.ts。渲染内容要自己添加一个 catch-all 路由，在里面用 useAsyncData(route.path, () => queryCollection('content').path(route.path).first()) 按当前路径取到那条内容，再用 <ContentRenderer v-if="page" :value="page" /> 渲染出来——所以「为什么我的 markdown 放进 content/ 却不显示」通常不是目录问题，而是你还没有这条 catch-all 页面。

categories:
  - 前端开发

tags:
  - nuxt4
  - 内容
  - content模块
  - markdown
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1510915228340-29c85a43dcfe?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="070 封面：内容" alt="编辑器中的文档写作界面" style="max-width:100%;border-radius:8px;"/>

050 那张目录地图上，`content/` 是唯一一个由模块启用的位置。新建 Nuxt 项目不会有这个目录，手动建一个，框架也不会扫它。要让这个目录生效，先装模块。

这个目录背后是 Nuxt Content 模块，读取你项目里的 `content/`，解析 `.md`、`.yml`、`.csv`、`.json` 四种文件，做成一个基于文件的 CMS。

所以你项目里没有 `content/` 完全正常，它跟 `app/`、`server/` 那些无条件生效的位置不是一类东西。069 的 `test/` 也是框架不管，区别在于 `test/` 的运行器你自己配，这里交给一个现成模块。

只建目录没用。我第一次用的时候建了目录、扔进去一个 index.md，刷新页面，404，琢磨半天以为路径写错了。其实就是没装模块，`mkdir content/` 什么都不会触发。

装它只要一条命令。

```bash [Terminal]
npx nuxt module add content
```

装 `@nuxt/content`、写进 `package.json`、登记进 `nuxt.config.ts` 的 `modules`，一步到位。这条命令 045 拆过，不重复。

装好之后，刚才那四种文件会被自动加载解析。模块还顺手带来几个东西，渲染内容的内置组件，一套类 MongoDB 的查询 API，自动生成导航，还有 MDC 语法，Markdown 里直接用你自己的 Vue 组件。

最后这条是我最看重的。写文档想嵌个交互演示，不用拷 HTML，直接写组件名就行，062 讲的组件命名规则在这里照样适用。这是 Nuxt 相对其它静态站生成器最舒服的一点。

内容躺平在文件里，不进数据库，写博客写文档的人对这套应该不陌生。

但坑只解决了一半。文件解析了，路由还是一条没有，浏览器里照样 404。

对，模块只管内容，不管页面。你可能觉得这有点麻烦，一个 CMS 还得自己写页面。我理解，我第一反应也是这啥玩意。但换个角度想，页面怎么渲染、导航放哪，本来就是 `pages/` 的事，模块把内容管好，页面留给你，这个边界其实挺干净。

内容要显示出来，得自己写一个 catch-all 页面。

```vue [app/pages/[...slug].vue]
<script lang="ts" setup>
const route = useRoute()
const { data: page } = await useAsyncData(route.path, () => {
  return queryCollection('content').path(route.path).first()
})
</script>

<template>
  <div>
    <header><!-- ... --></header>

    <ContentRenderer
      v-if="page"
      :value="page"
    />

    <footer><!-- ... --></footer>
  </div>
</template>
```

这段代码大半是熟面孔。catch-all 匹配该路径下所有路由，058 讲过，`route.path` 从 `useRoute()` 来，057、058 讲过，`useAsyncData(key, handler)` 是 028 的取数模式，`v-if="page"` 是那篇强调的判空。

陌生的是模块给的两样东西。`queryCollection('content')`，类 MongoDB 的查询 API，按路径把那条内容取出来。`<ContentRenderer>`，把查出来的东西渲染成 HTML。

`route.path` 顺手当了 `useAsyncData` 的缓存键。键就是路径，换页面等于换键，缓存不会串。这个写法到 210 讲键与复用的时候还会再出现。

回头看，「markdown 明明放进去了，浏览器打开 /about 怎么是 404」的答案就在这段代码里，路由不是模块生成的，页面得自己写。目录管存，页面管显示。

再往深处走就要去 content.nuxt.com 了，查询怎么写、MDC 语法怎么用都在那边。`queryCollection` 的完整方法列表在 Nuxt 主文档里找不到，别浪费时间翻。

## 自查

- [ ] `content/` 是被框架扫描的目录吗？谁在读它？
- [ ] 它解析哪四种文件扩展名？
- [ ] 只把 markdown 放进去，浏览器能访问到页面吗？还缺什么？
- [ ] 取数写法里缓存键是什么？为什么用它合适？
- [ ] 「Markdown 里用我自己的组件」这件事，模块给的名字是什么？

## 下一篇

071 讲 `node_modules/`：这一节正文只有两句，它由包管理器创建、应加进 `.gitignore`。真正值得读的是它引出的两条：`modulesDir` 这个配置项，与「自动导入不会为 `node_modules` 里的文件启用」这条性能取舍。
