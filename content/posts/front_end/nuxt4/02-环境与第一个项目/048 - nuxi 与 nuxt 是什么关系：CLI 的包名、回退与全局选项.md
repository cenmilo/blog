---
url: /posts/0aefeb0d009e6f44fbc1ad434185dfa0/
title: 048 - nuxi 与 nuxt 是什么关系：CLI 的包名、回退与全局选项
date: 2026-10-28T09:00:00+08:00
updated: 2026-10-28T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：@nuxt/cli 就是 nuxt 命令，是 nuxt 的依赖，二进制也装成 nuxi、nuxi-ng 和 nuxt-cli。nuxi 另是一个无依赖的独立包，给项目之外或全局安装用。它把命令交给项目里的 @nuxt/cli 执行，在没有项目 CLI、版本早于 v3.26 或不认识该命令时回退到自带实现。CLI 要求 Node v22.21 以上、v24.11 以上或 v26 以上。
categories:
  - 前端开发
tags:
  - nuxt4
  - CLI
  - 命令
  - 工具链
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="048 封面 CLI 包名" alt="命令行工具名称关系示意" style="max-width:100%;border-radius:8px;"/>

## 几个名字分别是什么

总览页第一句就定了主从关系。@nuxt/cli 就是 nuxt 这个命令，它起开发服务器、构建应用、脚手架文件、管理模块。它是 nuxt 的依赖，所以项目里本来就有它，不用单独装。

同一个二进制还装成 nuxi、nuxi-ng 和 nuxt-cli，用来兼容更早的配置。脚手架新项目是另一个包 create-nuxt，这样它能在还没有项目可装的时候运行。

nuxi 这个名字身兼两职，既是 @nuxt/cli 的兼容别名，又是一个独立的包。独立包是无依赖的 CLI，用于在项目之外运行命令或全局安装。读到 nuxi 时得看上下文说的是哪个。

## 它要求什么 Node

CLI 跑在 Node v22.21 以上、v24.11 以上或 v26 以上，在这些版本上原生导入 TypeScript 配置。Nuxt 2 和 @nuxt/bridge 不受支持。

## 交给谁执行，什么时候回退

在项目里，包管理器跑的是项目所依赖的那份版本。

```sh
pnpm nuxt dev
npm exec nuxt dev
yarn nuxt dev
bun nuxt dev
```

在项目之外或全局安装时，npx nuxi 跑同样的命令，并把它交给项目里的 @nuxt/cli，这样执行的代码与项目锁定的 Nuxt 版本匹配。只有三种情况会回退到它自己捆绑的命令，项目里没有 CLI，项目那份早于 v3.26，或者项目那份不认识这条命令。因此钉在旧版的项目也能用到较新的命令。

这条规则能解释同一条命令在两个项目里行为不同。排查时先看版本，再确认你在哪一层执行。

## 全局选项和拼错的处理

--cwd 可以写在命令名前面，也可以写在后面，在 monorepo 里很有用。

```sh
npx nuxt --cwd apps/web dev
```

带 ROOTDIR 位置参数的命令把显式 --cwd 当作覆盖。--help 打印某条命令的参数与选项，--version 打印 CLI 版本。

命令名或开关拼错时，CLI 会拿它跟已有的命令和声明过的开关比对。交互终端里给出可以运行的纠正，非交互场景报一条警告，所以拼错的开关不会再看起来像没起作用。

## 项目自带的命令和更新提示

CLI 不提供的命令会按项目里的 nuxt-<command> 二进制去查，依赖因此可以自带命令。build-module 就是这么来的，它跑的是 @nuxt/module-builder 安装的 nuxt-build-module。

补全脚本用 nuxt complete <shell>，由 @bomb.sh/tab 提供，能补命令、开关和部分取值，比如 dev 的端口主机、build --preset 的预设和日志级别。

更新提示每天在后台查一次，有新版本就在命令结束后提示运行 nuxt upgrade。同一 minor 内的补丁要落后至少五个才会提示，CI、StackBlitz 和非终端输出时跳过。想关掉，可以设 NUXT_IGNORE_UPDATE_CHECK 或 NO_UPDATE_NOTIFIER，或在用户级 .nuxtrc 里写 updateCheck.enabled=false。

## 自查

- [x] 说明 @nuxt/cli、nuxi、create-nuxt 三者的分工
- [x] 写出 nuxi 交给项目 CLI 执行以及三种回退情况
- [x] 列出 CLI 要求的 Node 版本与不支持的 Nuxt
- [x] 写清 --cwd 与 ROOTDIR 的覆盖关系
- [x] 说明项目命令查找与更新提示的关闭方式
- [x] 只引用 nuxt.com 官方页面

## 下一篇

049 - nuxt build-module：模块的构建、打包与类型声明

## 本文依据

- https://nuxt.com/docs/4.x/api/commands
- https://nuxt.com/docs/4.x/api/commands/overview
- https://nuxt.com/docs/4.x/api/commands/build-module
