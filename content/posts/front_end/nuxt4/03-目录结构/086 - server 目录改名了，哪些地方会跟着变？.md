---
url: /posts/3b9e5c1a7d2f4086be9c1a5d7f3e2068b/
title: 086 - server 目录改名了，哪些地方会跟着变？
date: 2026-12-18T10:00:00+08:00
updated: 2026-12-18T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：改 server 目录的名字或位置，入口是 serverDir，默认 /<rootDir>/server，相对路径按 rootDir 算。Nuxt 4 把这个默认从 srcDir 下挪到了项目根，server 跟 app 平级。跟着受影响的有几处，#server 别名默认指向 /<rootDir>/server 且只能在 server 内用，.nuxt/tsconfig.server.json 覆盖 server 代码，启用 project references 后类型增强文件得放进 server 目录。我改之前先把这几处一起看一遍。

categories:
  - 前端开发

tags:
  - nuxt4
  - nuxt-config
  - serverDir
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="086 封面 Nuxt serverDir" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

想把 `server` 目录换个名字，或者挪到别的地方，光把文件夹改了不够。Nuxt 认这个目录靠的是 `serverDir`，改了它，还有几处会跟着受影响。

先说 `serverDir` 本身。官方给的定义是，它指定 Nuxt 应用里放 server routes、middleware 和 plugins 的那个目录。类型是字符串，默认是 `/<rootDir>/server`。相对路径按 `rootDir` 算。也就是说，Nuxt 去哪儿扫服务端代码，全看这一项指到哪。

```ts
export default defineNuxtConfig({
  serverDir: './server',
})
```

Nuxt 4 里这个默认值自己就动过。升级页写得很明白，`serverDir` 现在默认是 `<rootDir>/server`，以前是 `<srcDir>/server`。所以新结构下 `server/` 跑到了项目根，跟 `app/`、`shared/`、`public/` 平级，不再待在源码目录里。迁移不是强制的，Nuxt 会尝试自动认出旧结构。有个例外要留意，项目要是已经自定义了 `srcDir`，`server/` 会从 `rootDir` 解析而不是那个自定义 `srcDir`，这时候就得靠 `serverDir` 把它指回来。

跟着变的第一处是 `#server` 这个别名。配置页的别名默认值里写着 `#server` 指向 `/<rootDir>/server`，server 目录页也演示了用它从 `server/api` 里导入 `server/utils` 下的文件，不用一层层写相对路径。这个别名有个限制，只能在 `server/` 目录内部用，在 Vue app 里 import 会让构建失败。配置页把别名默认写成 `/<rootDir>/server`，没讲改了 `serverDir` 之后别名会不会自动跟着挪，改的时候我会自己留意这一点，不替它下结论。

第二处是 TypeScript 那一套，变化最多。Nuxt 4 会按上下文拆出几份配置，其中 `.nuxt/tsconfig.server.json` 专门管 `server/` 目录的代码，项目根那个 `tsconfig.json` 通过 project references 引用它。要是启用了 project references，server 上下文的类型增强文件必须放在 `server/` 目录里，放在 `app/`、`server/`、`shared/` 这三个之外就不生效。想单独改这份 server 配置的选项，走的是 `nitro.typescript.tsConfig`，不是 `typescript.tsConfig`，后者管的是 app 那份。目录一挪，这些指向和放置位置都得跟着调整。

```ts
export default defineNuxtConfig({
  nitro: {
    typescript: {
      tsConfig: {},
    },
  },
})
```

还有个容易混的名字。配置里另有个顶层的 `server`，它是 server builder 的配置，默认 `@nuxt/nitro-server`，管的是打包服务端用哪个构建器，跟 `serverDir` 这个目录不是一回事。改目录动 `serverDir`，别去动 `server`。之所以要分开，官方在升级页讲了原因，`server/` 和应用其余部分跑在两个完全不同的上下文，全局导入不一样，把 `server/` 挪出 `app/` 是让 IDE 类型提示变准的第一步。两边不能互相 import，共用代码放 `shared/`。

我改这类目录会按一个顺序来。先定 `serverDir` 指到哪儿，相对路径想清楚是按 `rootDir` 算的。再查 `#server` 的导入还能不能用，尤其别名和目录不一致的时候。然后看类型那头，`.nuxt/tsconfig.server.json` 管的范围对不对，类型增强的文件是不是还在 `server/` 里。一处一处对过去，比改完文件夹直接跑 dev 撞错误再回头找省事。

自查可以过这几句。

- [ ] `serverDir` 默认指向哪，相对路径按谁算？
- [ ] Nuxt 4 把 `serverDir` 的默认从哪改到了哪？
- [ ] `#server` 别名默认指向哪，在哪能用？
- [ ] 管 server 代码的类型配置是哪一份，怎么单独改它？
- [ ] 顶层的 `server` 和 `serverDir` 分别管什么？

下一篇看把 .nuxt 挪到别处，会牵动什么？

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/api/nuxt-config
- https://nuxt.com/docs/4.x/directory-structure/server
- https://nuxt.com/docs/4.x/getting-started/upgrade

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
