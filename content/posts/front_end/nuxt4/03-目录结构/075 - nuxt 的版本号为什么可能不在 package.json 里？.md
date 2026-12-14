---
url: /posts/f7c9a3d18b604e2a9c0f5d7b3e81a264/
title: 075 - nuxt 的版本号为什么可能不在 package.json 里？
date: 2026-12-13T10:00:00+08:00
updated: 2026-12-13T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：Nuxt 官方的最小 package.json 把 nuxt、vue 和 vue-router 都写成 latest，npm 的 dependencies 本来就存包名到版本范围的映射，具体版本由锁文件和 node_modules 记录。nuxt info 会打印解析后的 Nuxt、Nitro、Vite 版本。pnpm catalog 更进一步，package.json 里只有 catalog:，版本写在 pnpm-workspace.yaml，nuxt upgrade 也会直接改那份 workspace 文件。不发布包时，项目自己的 version 字段也可以省略。

categories:
  - 前端开发

tags:
  - nuxt4
  - package-json
  - 版本号
  - pnpm-catalog
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="075 封面 版本号" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

新建 Nuxt 项目时，官网给的命令是 `npm create nuxt@latest <project-name>`。命令里的 `latest` 是 npm 的发布标记。建完以后打开 `package.json`，Nuxt 官方示例里 `"nuxt": "latest"` 也在那里。想在这个文件里找一个固定的 4.x 数字，很多时候找不到。

我把 npm 的 `package.json` 页、Nuxt 的 `package.json` 页、`nuxt info` 页和 `nuxt upgrade` 页对着看了一遍。下面只写这些文档能核到的东西，没有拿本地项目实测来补细节。版本这件事分成两处，一处是项目自己的 `version` 字段，另一处是 `nuxt` 这个依赖后面跟的值。两处都有理由空着或写成范围。

## 项目自己的 version 字段

npm 文档说，打算发布包时，`name` 和 `version` 是必需字段。不打算发布，这两个字段可选。Nuxt 应用通常带 `"private": true`，也不会拿去发布，所以根字段 `version` 可以没有。

官网给的最小 `package.json` 就是这样，里面没有根字段 `version`。

```json [package.json]
{
  "name": "nuxt-app",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "nuxt build",
    "dev": "nuxt dev",
    "generate": "nuxt generate",
    "preview": "nuxt preview",
    "postinstall": "nuxt prepare"
  },
  "dependencies": {
    "nuxt": "latest",
    "vue": "latest",
    "vue-router": "latest"
  }
}
```

Nuxt 这页把 `package.json` 的作用写成两样，装依赖和放脚本。它没有承诺这里一定存着当前跑起来的具体版本号。

## dependencies 存的是范围

npm 对 `dependencies` 的定义很直接，它把包名映射到版本范围。范围可以精确写到 `2.0.1`，也可以是 `~1.2`、`^4.0.0`、`latest`、tag 或一段区间。官方文档的例子里有下面这几行。

```json [package.json]
{
  "dependencies": {
    "boo": "2.0.1",
    "til": "~1.2",
    "two": "2.x",
    "lat": "latest"
  }
}
```

Nuxt 的最小示例把三个包都写成 `latest`。这个词在这里是 dist-tag，指发布时被打上 `latest` 标记的那个版本。它会随发布变化，`package.json` 里的这行字不会跟着动。看到 `latest` 查不到 4.x 数字，这是声明方式本身的结果。

## 具体版本记在别处

npm 对 `package-lock.json` 的说法很确定。npm 改动 `node_modules` 或 `package.json` 时会生成它，它描述生成出来的那棵树，让后面的安装能拿到相同结果。这个文件打算提交到源码库。`packages` 里的条目带 `version`、`resolved` 和 `integrity`。

查实际装了哪个 Nuxt，看锁文件比看 `package.json` 靠得住。`npm ls` 也会把已经装上的版本列出来，带上 `--all` 才展开整套依赖树。它的默认深度是 0，只显示根项目的直接依赖。npm 还提醒，这棵树是逻辑依赖树，不代表 `node_modules` 的物理摆放。

## nuxt info 直接给解析结果

Nuxt 自己也知道这个问题。官方 `nuxt info` 页写得明白，它会打印当前项目解析到的 Nuxt、Nitro 和 Vite 版本，还有包管理器、加载的模块和构建模块。要拿给脚本读，可以加 `--json`。

```bash
npx nuxt info [ROOTDIR] [--cwd=<directory>] [--json]
```

这条命令回答的是当前项目实际解析到什么。它比在 `package.json` 里猜 `latest` 对应哪一版更省事。我查文档时会把这一步放在锁文件前面，先看 Nuxt 自己报什么。

## catalog: 把版本放到 workspace 文件

pnpm workspace 项目里还有一种写法。`package.json` 里只有 `"nuxt": "catalog:"`，版本号写在 `pnpm-workspace.yaml` 的 catalog 里。pnpm 文档把 catalog 定义成可复用的版本范围常量，`catalog:` 协议用来引用它。Nuxt 的 `upgrade` 页专门点了这个情况，依赖用 pnpm catalog 固定时，升级改的是 `pnpm-workspace.yaml`，因为版本实际写在那里。

按 pnpm 的结构换到 Nuxt 上，大概是这样。这里的 `^4.0.0` 只用来展示结构。

```yaml [pnpm-workspace.yaml]
catalog:
  nuxt: ^4.0.0
```

```json [package.json]
{
  "dependencies": {
    "nuxt": "catalog:"
  }
}
```

## upgrade 改的是声明

`npx nuxt upgrade` 的官方说明分三件事。它会把版本写进 `package.json`，用当前包管理器重装依赖，然后清掉构建缓存。`--channel` 可以选择 stable、v4 或几种 nightly 通道。`--force` 会从头重建锁文件和 `node_modules`，`--dedupe` 在包管理器支持时去重。碰到上一节的 catalog 写法，它改的是 `pnpm-workspace.yaml` 里的那条范围。

查的时候按这三处分别看。`package.json` 负责声明想要什么范围，锁文件负责把这次安装定下来，`nuxt info` 负责告诉你现在解析到了哪一版。三件事各有文件，挤在同一个字段里反而不好用。

## 自查

- [ ] `package.json` 的 `dependencies` 存的是范围还是具体版本？
- [ ] 不发布包时，根字段 `version` 是必需的吗？
- [ ] `npx nuxt info` 能查到哪些解析后的版本？
- [ ] `npm ls` 默认显示几层依赖，树是物理布局吗？
- [ ] pnpm catalog 写法里，版本放在哪个文件？
- [ ] `nuxt upgrade --force` 会重做什么？

## 下一篇

076 接着看根 `tsconfig.json` 里为什么只有 `references`。

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/package
- https://nuxt.com/docs/4.x/api/commands/info
- https://nuxt.com/docs/4.x/api/commands/upgrade
- https://nuxt.com/docs/4.x/getting-started/installation
- https://docs.npmjs.com/cli/v11/configuring-npm/package-json
- https://docs.npmjs.com/cli/v11/commands/npm-ls
- https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json
- https://pnpm.io/catalogs

## 相关站点

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
