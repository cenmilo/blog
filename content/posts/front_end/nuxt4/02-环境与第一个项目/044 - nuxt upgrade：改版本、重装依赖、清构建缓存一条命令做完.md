---
url: /posts/ecacebdf1aa928b1b4c99d6ae0e66467/
title: 044 - nuxt upgrade：改版本、重装依赖、清构建缓存一条命令做完
date: 2026-10-26T11:00:00+08:00
updated: 2026-10-26T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt upgrade 更新 package.json 里的版本、用包管理器重装依赖、移除构建缓存。--channel 默认 stable，另有 v4 与三个 nightly 频道。--force 从零重建锁文件与 node_modules，--dedupe 在包管理器支持时去重。钉在 pnpm catalog 里的 nuxt 会到 pnpm-workspace.yaml 里升级。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="044 封面 版本升级" alt="升级 Nuxt 版本的终端操作" style="max-width:100%;border-radius:8px;"/>

## 一条命令做三件事

命令页把 upgrade 的动作列得很清楚。它把 Nuxt 升到最新版本，更新 package.json 里的版本，用你的包管理器重新安装依赖，再移除构建缓存。

这三件里重装依赖那一步常被漏掉。它不只是改一个版本号，会真的跑包管理器，所以会动 package.json、node_modules 和锁文件。这也是它比前面几条命令都重的地方。

用法如下。

```sh
npx nuxt upgrade [ROOTDIR] [--cwd=<directory>] [--logLevel=<silent|info|verbose>] [--dedupe] [-f, --force] [-ch, --channel=<stable|nightly|v4|v4-nightly|v5-nightly>]
```

## channel 决定升到哪

--channel 默认 stable，也就是最新发行版。想停在某个大版本，用 v4。要跟夜间频道，可选 nightly、v4-nightly 或 v5-nightly。

默认值是 stable 这点值得留意。不加参数时它把你送到最新正式版，而夜间频道可能有破坏性变更，默认设置把你挡在这个风险之外。

## force 和 dedupe

--force 会从零重建锁文件和 node_modules，--dedupe 在升级之后对依赖去重，前提是包管理器支持这个操作。

两者时机不同。锁文件本身可疑时用 --force，代价是依赖的精确版本会重算。--dedupe 的措辞里有个限定，只在包管理器支持的范围内，官方没有在这里列出哪几个支持，跑完别默认它一定生效。

## catalog 写法的例外

pnpm catalog 是整篇最容易白跑一趟的地方。一个钉在 catalog 里的依赖，它的 nuxt 字段写成 catalog 引用，升级会发生在 pnpm-workspace.yaml 里，版本号实际住在那里，而不是 package.json。

所以跑完升级，值得去 pnpm-workspace.yaml 确认改的是不是你预期的那个版本。

## 自查

- [x] 列全 upgrade 的三件动作与受影响的目录
- [x] 写清 --channel 的默认值与夜间频道选项
- [x] 区分 --force 与 --dedupe 的时机和限定
- [x] 说明 catalog 写法升在哪个文件
- [x] 只引用 nuxt.com 官方页面
- [x] 没有替 pnpm 展开 catalog 语法

## 下一篇

045 - nuxt add 与 nuxt module：装模块、加 layer、搜索与卸载

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/upgrade
- https://nuxt.com/docs/4.x/api/commands/overview
- https://nuxt.com/docs/4.x/directory-structure/package
