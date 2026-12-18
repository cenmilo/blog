---
url: /posts/c3e8a1f76d9045b2ae0c8d3f17b6a259/
title: 079 - rootDir、srcDir、dir、typesDir 各自相对谁？
date: 2026-12-17T10:00:00+08:00
updated: 2026-12-17T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：rootDir 是项目根目录，平时不用手动配。srcDir 的相对路径按 rootDir 算，Nuxt 4 默认 app。dir 是一组默认目录，带 app/ 的落在源码目录，modules、public、shared 落在项目根目录。typesDir 放生成的类型和 tsconfig，相对路径也按 rootDir 算，默认就是 .nuxt。我判断路径时先看它属于哪一组，别看到一个目录名就从当前文件夹算起。

categories:
  - 前端开发

tags:
  - nuxt4
  - nuxt-config
  - rootDir
  - srcDir
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="079 封面 Nuxt 配置路径" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

这四个名字看着像一组，基准并不一样。`rootDir` 定项目根目录。`srcDir` 定源码目录。`dir` 是一组默认目录。`typesDir` 指定生成类型和 tsconfig 的落点。

`rootDir` 是应用根目录，文档默认值写成 `/<rootDir>`，也就是项目自己。它通常不用改。执行 `nuxt ./my-app/` 时，Nuxt 会把 `rootDir` 设成当前工作目录下 `./my-app/` 的绝对路径。也就是说，命令行传了目录，配置里就不用再手写一遍。

`srcDir` 的相对路径按 `rootDir` 算。Nuxt 4 默认是 `app`，Nuxt 3 在 `compatibilityMode: 3` 下默认是 `.`。新结构里 `~` 指向 `app/`，所以 `~/components` 会落到 `app/components/`。真要把源码目录拉回项目根目录，官方给的写法是 `srcDir: '.'`。

`dir` 这块官方没多讲，只给默认值。默认值本身已经分得很清楚。

```ts
export default defineNuxtConfig({
  dir: {
    app: 'app',
    assets: 'app/assets',
    layouts: 'app/layouts',
    middleware: 'app/middleware',
    modules: 'modules',
    pages: 'app/pages',
    plugins: 'app/plugins',
    public: 'public',
    shared: 'shared',
  },
})
```

这些默认值拼在一起大概长这样，平时不用整段写进配置。带 `app/` 的几项落在源码目录，`modules`、`public` 和 `shared` 落在项目根目录。升级页还把 `layers/`、`modules/`、`public/` 和 `serverDir` 放到 `rootDir` 这一层说明。尤其 `serverDir`，现在默认是 `<rootDir>/server`，以前那种放到源码目录里的想法要改掉。

`typesDir` 放 Nuxt 生成的类型和 `tsconfig.json` 文件。相对路径按 `rootDir` 算，默认跟着 `buildDir`，也就是 `<rootDir>/.nuxt`。官方把它从 `buildDir` 里单独拆出来，是为了 Nuxt 在别处构建时，项目 `tsconfig.json` 引用的那些配置还留在原来的位置。我改这个值会更小心，根配置指向的就是这些生成文件。

真要判断一行配置从哪算起，我先看它属于哪一组。`srcDir` 和 `typesDir` 都按 `rootDir` 算。`dir` 里带 `app/` 的从源码目录看，不带的那几项从项目根目录看。`rootDir` 自己就是最外面那层，平时别乱动。

这么分还有个实际好处。应用代码集中在 `app/`，`server/`、`shared/`、`public/` 留在外面，编辑器的类型提示会更准，文件监听也少扫很多无关目录。改路径之前先想清楚它在哪一层，比事后到处找文件省事。

自查可以过这几句。

- [ ] `rootDir` 平时要不要手动配？
- [ ] `srcDir` 的相对路径按谁算？
- [ ] Nuxt 4 默认的 `srcDir` 是什么？
- [ ] `dir` 里带 `app/` 和不带 `app/` 的项分别在哪？
- [ ] `typesDir` 放什么文件，相对谁解析？
- [ ] `srcDir: '.'` 会把源码目录拉回哪里？

下一篇看一个仓库放多个 Nuxt 项目，基准怎么配合。

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/api/nuxt-config
- https://nuxt.com/docs/4.x/getting-started/upgrade
- https://nuxt.com/docs/4.x/directory-structure

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
