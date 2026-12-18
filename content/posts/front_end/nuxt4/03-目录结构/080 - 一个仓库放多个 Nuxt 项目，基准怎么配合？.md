---
url: /posts/f8d2c6b91a3e4705bd9c0e8a7b6f4d31/
title: 080 - 一个仓库放多个 Nuxt 项目，基准怎么配合？
date: 2026-12-18T10:00:00+08:00
updated: 2026-12-18T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：一个仓库放几个 Nuxt 项目，乱的往往是路径基准。工作区那一层管整个仓库，每个应用有各自的 rootDir，srcDir、serverDir、typesDir 都相对它算。modulesDir 在 monorepo 里要往上指到根目录的 node_modules，npm workspaces 把依赖提到根上正是这个原因。layer 的 nuxt.config 里写相对路径，是按使用它的项目算的。我判断一项路径时先看它归工作区还是归单个应用，再看它相对谁。

categories:
  - 前端开发

tags:
  - nuxt4
  - nuxt-config
  - monorepo
  - layers
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="080 封面 Nuxt 多项目仓库" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

一个仓库里放好几个 Nuxt 项目，代码各写各的倒好说，路径基准最容易乱。同一行 `srcDir`，在这个项目里指这里，换个项目就可能指到别人家去。我碰这类仓库时，先把两层根分开，再看每一项到底相对谁算。

最外面那层是工作区，也就是整个仓库。npm 的 workspaces 就是从顶层那个 `package.json` 管住底下一堆本地包，装依赖的时候把各个包软链到根目录的 `node_modules` 里。Nuxt 自己也会去认这一层，配置页里 `vite.server.fs.allow` 的默认值除了 `rootDir`，还留了一个 `/<workspaceDir>` 的位置给工作区根目录。这层平时不用手动去配。

里面那层是每个应用自己的根，也就是 `rootDir`。一个项目一个，彼此不共享。它通常也不用写，命令行跑 `nuxt ./my-app/` 的时候，Nuxt 会把 `rootDir` 设成当前目录下 `./my-app/` 的绝对路径。目录从命令行带进去，配置里就不用再重复。

应用内部的目录，大多按各自的 `rootDir` 算。`srcDir` 是源码目录，相对路径按 `rootDir` 来，Nuxt 4 默认是 `app`。`serverDir` 是 Nitro 的路由和中间件待的地方，默认 `<rootDir>/server`，也是相对 `rootDir`。`buildDir` 放构建产物，默认 `<rootDir>/.nuxt`。`typesDir` 放生成的类型和 `tsconfig.json`，默认跟着 `buildDir`，但它单独拆出来了，这样项目 `tsconfig.json` 引用的那些配置，在 Nuxt 换地方构建时还留在原处。`typesDir` 的相对路径同样按 `rootDir` 算。

`dir` 是一组默认目录名，官方只给了默认值，没多讲相对谁。值本身分得挺清楚，带 `app/` 的落在源码目录，`modules`、`public` 和 `shared` 落在应用根这一层。我按这个分组理解，不去猜它有没有别的算法。

跨项目的那几处，基准要单独留意。`modulesDir` 用来给模块解析找目录，相对的是 `options.rootDir`。文档说得很直白，项目按 yarn workspace 那种方式组织成 monorepo 时，可能就得动它，官方给的例子是 `modulesDir: ['../../node_modules']`。原因就在上面那层，依赖被提到了仓库根的 `node_modules`，应用顺着自己那一层找不到，得往上指。

npm workspaces 那套正好说明了依赖为什么会跑上去。顶层 `package.json` 用 `workspaces` 列出各个包，`npm install` 之后这些包会被软链到根目录的 `node_modules`。要单独跑某一个包的脚本，用 `npm run test --workspace=a`。当前目录已经在某个工作区里时，`workspace` 配置是隐式的，`prefix` 会自动指向仓库根。所以在这种仓库里，根目录那份 `node_modules` 才是共用的。

还有一处容易踩的是 layer。它本来就是给 monorepo 共享配置和组件用的，最小的 layer 只要一个 `nuxt.config.ts`。项目里的 `~~/layers` 会被自动注册，顺序按字母排，项目自己的文件优先级最高，往下是 `~~/layers`，再往下是 `extends` 里列的。麻烦出在路径上。layer 的 `nuxt.config` 里写相对路径，除了嵌套的 `extends`，是按使用它的那个项目算的，跟 layer 自己没关系。想写稳一点，就用 `fileURLToPath(import.meta.url)` 拼出完整路径。layer 的组件和组合式函数里用 `~/` 这样的全局别名，也是按用户项目解析，所以那边更建议用相对路径，或者给 layer 起个命名别名。

配置项摆在一起，我的判断顺序就简单了。先看这一项归工作区还是归单个应用，归应用的就按它自己的 `rootDir` 算，跨应用共用的，比如 `node_modules` 和 layer，多想一步它到底相对谁。基准定对了，剩下的路径才不会指错地方。

自查可以过这几句。

- [ ] 工作区根和应用根（`rootDir`）是不是一回事？
- [ ] `srcDir`、`serverDir`、`typesDir` 的相对路径按谁算？
- [ ] `modulesDir` 在 monorepo 里为什么要往上指？
- [ ] `dir` 里带 `app/` 和不带 `app/` 的分别落在哪层？
- [ ] `~~/layers` 的优先级排在什么位置？
- [ ] layer 的 `nuxt.config` 里写相对路径会相对谁？

下一篇看多个配置叠在一起时，谁的值会盖掉谁。

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/api/nuxt-config
- https://nuxt.com/docs/4.x/guide/going-further/layers
- https://nuxt.com/docs/getting-started/layers
- https://docs.npmjs.com/cli/v11/using-npm/workspaces

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
