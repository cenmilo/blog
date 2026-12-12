---
url: /posts/7963c93deb844605a73243584c326c98/
title: 030 - 五种包管理器写出来的命令到底差在哪：create、dev、锁文件与 npx
date: 2026-10-22T09:00:00+08:00
updated: 2026-10-22T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 安装页把 npm、yarn、pnpm、bun 和 deno 放在同一组标签下。npm 文档说明 npx 走 npm exec，远程包会进入 npm 缓存；pnpm 的 pnx 从注册表取包临时运行，pnpm exec 使用项目 node_modules 里的可执行文件；yarn dlx 建临时环境且不记录版本；bunx 先查本地再装到全局缓存。锁文件负责固定依赖树，npm 与 pnpm 文档都要求把它用于一致安装。
categories:
  - 前端开发
tags:
  - nuxt4
  - CLI
  - 开发环境
  - 命令
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="030 封面 包管理器" alt="多种包管理器命令并排的界面" style="max-width:100%;border-radius:8px;"/>

## 同一页里的五种写法

我把 Nuxt 安装页和几个包管理器的官方命令页对照着读。安装页把 npm、yarn、pnpm、bun、deno 放在一组标签里，创建项目和启动开发服务器都给了对应写法。npm 那一列写的是 `npm create nuxt@latest <project-name>` 和 `npm run dev -- -o`。

这些命令分成两层。create 用来拉取初始化器并生成项目，dev 用来调用项目脚本。项目里的 `package.json` 才是脚本所在的清单，包管理器负责把脚本叫起来。

npm 文档说明从 npm 7 起，npx 使用 npm exec 的命令解析和安装流程。远程包会装到 npm 缓存的目录里，再加入执行进程的 PATH。npm exec 还建议用两条短横线告诉 npm 停止解析自己的选项，后面的内容交给被执行的命令。

## 临时执行与项目内执行

pnpm 的 pnx 有 pnpm dlx 和 pnpx 两个别名。它从注册表取包，临时运行包暴露的默认命令，不把这个包装进项目依赖。pnpm exec 做另一件事，它把 `node_modules/.bin` 加进 PATH，执行项目依赖里的命令。

yarn dlx 同样建立临时环境，运行包的二进制脚本。官方明确说不要拿它替代 `yarn add`，因为 Yarn 不会记录通过 dlx 安装的包名和版本，项目会失去确定性。

bunx 是 `bun x` 的别名，随 Bun 一起安装。它先检查本地是否已有包，再从 npm 自动安装，并把包放进 Bun 的全局缓存。带版本号的写法不会使用本地包。

这几条文档放在一起，create 这一类命令的位置就清楚了。它把初始化器临时请进来，生成项目后交给项目自己的脚本和锁文件。

## dev 命令与双横线

安装页给的 `npm run dev -- -o` 里，两条短横线有实际作用。npm exec 文档说明 `--` 用来阻止 npm 继续解析开关，把后面的参数原样传给命令。Nuxt 的 `-o` 因此到达 dev 命令，浏览器才会自动打开。

pnpm exec 文档说命令名之后的选项会直接传给被执行的命令，它自己只读取命令名之前的选项。这一条解释了同一参数在不同包管理器写法里位置不同的原因。

`npx nuxt preview` 这类写法属于直接调命令。它不经项目脚本，适合命令页给出的用法。项目脚本已经存在时，`npm run preview` 走的是清单里那条命令。

## 锁文件固定依赖树

npm 文档把 `package-lock.json` 定义成依赖树的精确描述。它会在 npm 改动 `node_modules` 或 `package.json` 时自动生成，目的是让后续安装得到相同的树，并适合提交到源码仓库。

pnpm 把这一步写得更硬。`pnpm install --frozen-lockfile` 不更新 `pnpm-lock.yaml`，锁文件与清单不同步就失败。文档还说明 CI 环境里检测到锁文件时，默认就按冻结模式安装。

Yarn 的配置文档给出 `enableImmutableInstalls`，开启后安装过程不得增删 lockfile 条目，CI 环境默认是开启状态。checksum 不一致时，默认行为 `throw` 会直接报错。

换包管理器时，锁文件也要跟着换。原来的锁文件记录的是上一套解析结果，留着它会让安装结果继续受旧树影响。

## 自查

- [ ] 五种写法来源取自 Nuxt 安装页
- [ ] npx 与 npm exec 关系取自 npm 文档
- [ ] pnx 与 pnpm exec 区别取自 pnpm 文档
- [ ] yarn dlx 与 bunx 行为取自各自官方文档
- [ ] npm 与 pnpm 的锁文件说明取自各自官方文档
- [ ] 双横线作用取自 npm exec 文档

## 下一篇

031 - 编辑器与语言服务：VS-Code、JetBrains、Neovim 各要配什么

## 本文依据

- https://nuxt.com/docs/4.x/getting-started/installation
- https://docs.npmjs.com/cli/v11/commands/npm-exec
- https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json
- https://pnpm.io/cli/pnx
- https://pnpm.io/cli/exec
- https://pnpm.io/cli/install
- https://yarnpkg.com/cli/dlx
- https://bun.sh/docs/cli/bunx
