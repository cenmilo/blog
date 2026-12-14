---
url: /posts/a1c4e7b92d8f6043ba5c1e9d7f2b8a63/
title: 076 - 根 tsconfig.json 里为什么只有 references？
date: 2026-12-14T10:00:00+08:00
updated: 2026-12-14T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：Nuxt 4 的根 tsconfig.json 很空，只有 files 空数组和四个 references。它把 TypeScript 指到 .nuxt 下生成好的几份配置，app、server、shared、node 各管各的。dev、build 或 nuxt prepare 会生成这些文件，nuxt typecheck 遇到这种根配置会自动按 build 模式检查。老项目继续 extends .nuxt/tsconfig.json 也能用，但 extends 和 references 不能同时留。要改配置，去 nuxt.config.ts，别动根文件。

categories:
  - 前端开发

tags:
  - nuxt4
  - tsconfig
  - typescript
  - project-references
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="076 封面 TypeScript 配置" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

Nuxt 4 项目的根 `tsconfig.json` 很空。里面通常只有 `files` 空数组和几个 `references`。没有 `compilerOptions`，也没有 `extends`。头一次看到会以为少了东西，这个文件本来就只干一件事，把 TypeScript 引到 `.nuxt` 下面那几份生成配置。

官方给的根文件就长这样。

```json [tsconfig.json]
{
  "files": [],
  "references": [
    {
      "path": "./.nuxt/tsconfig.app.json"
    },
    {
      "path": "./.nuxt/tsconfig.server.json"
    },
    {
      "path": "./.nuxt/tsconfig.shared.json"
    },
    {
      "path": "./.nuxt/tsconfig.node.json"
    }
  ]
}
```

Nuxt 这页直接说了，不建议手改这个文件。Nuxt 和模块会往里面塞设置，手改容易被覆盖。

TypeScript 手册把这种写法叫 solution 风格。根文件自己不收源码，只列几个路径。空数组也不是摆设，它能避免根配置把下面那些文件再编译一遍。手册还写了，从 TypeScript 3.0 起，只要配置里有一条 `reference`，`files` 就可以空着。

Nuxt 应用源码不在根文件的 `files` 里，它们归 `.nuxt/tsconfig.app.json`。`nuxt.config.ts` 和构建期代码归 `.nuxt/tsconfig.node.json`。根文件里就剩下四个路径。

四个路径怎么分，看名字基本能猜出来。

- `.nuxt/tsconfig.app.json` 对应 `app/` 里的页面、组件和 composables
- `.nuxt/tsconfig.server.json` 给服务端代码用
- `.nuxt/tsconfig.shared.json` 放 app 和 server 共用的类型与工具
- `.nuxt/tsconfig.node.json` 覆盖 `nuxt.config.ts` 和没归到别处的代码

这些生成文件里有基础配置、auto-imports、API 路由类型，还有 `#imports` 和 `~/file` 这类路径别名。模块也能接着扩展它们。类型增强要放对地方，app 的放 `app/`，server 的放 `server/`，两边都用的放 `shared/`。放错位置，TypeScript 不认。

分开之后，server 代码不会拿到客户端 API 提示，`nuxt.config.ts` 里也不会冒出 auto-import。升级文档把这几条列成收益。

这些文件都在 `.nuxt` 里。跑 dev、跑 build，或者手动执行 `nuxt prepare`，Nuxt 都会生成它们。`nuxt prepare` 命令页还写了，它会创建 `.nuxt` 目录并生成类型，CI 里能用，放进 `package.json` 的 `postinstall` 也合适。

官方最小 `package.json` 把 `"postinstall": "nuxt prepare"` 放在脚本里。装完依赖先把文件生成好，编辑器和类型检查才有东西可读。我一般不把这一步省掉。

检查类型时还有一道坑。TypeScript 手册说，`tsc` 默认不会顺手构建被引用项目，得带 `--build`，也就是 `tsc -b`。`tsc -b` 会找出被引用的项目，看看哪些过期，再按顺序构建。

Nuxt 把这一步包进了 `nuxt typecheck`。官方命令页写明，根配置只列 `references` 时，会自动按 build 模式检查。`--build` 可以强制开，`--no-build` 可以关。它跑的是 `vue-tsc` 或 Golar，没装也会给安装命令。升级文档里旧脚本 `vue-tsc --noEmit` 换成了 `vue-tsc -b --noEmit`。命令里的 `-b` 和根文件里的 `references` 是一套东西。

老项目不用急着改。Nuxt 4 升级文档说，继续 `extends` `.nuxt/tsconfig.json` 还能按原来的方式工作。TypeScript 概念页也说了，旧文件暂时还会生成，未来版本会移除。

要换成新写法，有一条硬规矩。根 `tsconfig.json` 里如果还有 `"extends": "./.nuxt/tsconfig.json"`，先删掉，再加 `references`。升级文档写得很直白，两者互斥。手工写的 `server/tsconfig.json` 也要删，别让它继续扩展 `.nuxt/tsconfig.server.json`。

我一般不碰根 `tsconfig.json`。要改 TypeScript 选项，去 `nuxt.config.ts`。共用的选项放进 `typescript.tsConfig`，`appTsConfig`、`serverTsConfig`、`sharedTsConfig` 和 `nodeTsConfig` 分别管各自那份生成配置。

还有几处例外。`lib`、`jsx` 和 `jsxImportSource` 这类 DOM 和 Vue 相关的选项，只会进 `tsconfig.app.json`。`types`、`paths` 和 `noEmit` 由 Nuxt 按上下文管着，要在某一处覆盖，就用那一处自己的配置块。根 `tsconfig.json` 只留索引，别往里塞编译器选项。

自查可以过这几句。

- [ ] 根 `tsconfig.json` 为什么要写 `files: []`？
- [ ] 四个 `references` 分别指向哪些生成配置？
- [ ] 哪些命令会生成 `.nuxt` 里的 tsconfig 文件？
- [ ] `nuxt typecheck` 遇到这种配置会怎么做？
- [ ] `extends` 和 `references` 能不能同时留着？
- [ ] 共用选项和单个上下文的选项分别写在哪里？

下一篇看 `.nuxt` 目录里哪些文件是生成的，哪些不适合手改。

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/directory-structure/tsconfig
- https://nuxt.com/docs/4.x/guide/concepts/typescript
- https://nuxt.com/docs/4.x/api/commands/prepare
- https://nuxt.com/docs/4.x/api/commands/typecheck
- https://nuxt.com/docs/4.x/getting-started/upgrade
- https://www.typescriptlang.org/docs/handbook/project-references.html

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
