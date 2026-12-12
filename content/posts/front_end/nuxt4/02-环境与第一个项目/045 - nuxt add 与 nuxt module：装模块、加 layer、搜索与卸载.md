---
url: /posts/4a26f000e16a68b0e105e8c6abf99915/
title: 045 - nuxt add 与 nuxt module：装模块、加 layer、搜索与卸载
date: 2026-10-27T09:00:00+08:00
updated: 2026-10-27T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt add 与 nuxt module add 是同一条命令，add 额外接受 layer。运行一次会用包管理器装包、写进 package.json、并在 nuxt.config 里登记，模块进 modules，layer 进 extends。nuxt module search 只列与项目版本兼容的模块并高亮命中词，remove 卸载包并从 modules 数组删除。旧的 nuxt add <template> <name> 写法已废弃。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="045 封面 安装模块" alt="安装 Nuxt 模块与图层的命令" style="max-width:100%;border-radius:8px;"/>

## add 和 module add 是同一条

add 页把关系写得很直白，它和 nuxt module add 是同一条命令，只是多了对 layer 的支持。两页的用法行一字不差。

```sh
npx nuxt add <MODULENAME...> [--cwd=<directory>] [--logLevel=<silent|info|verbose>] [--skipInstall] [--skipConfig] [--dev] [--packageManager=<npm|pnpm|yarn|bun|deno|aube|nub|upm>]
```

名字可以空格隔开一次给多个。官方例子有 npx nuxt add pinia，也有 npx nuxt add @nuxt/image @nuxt/fonts。不带名字运行时会进入交互选择，从与项目版本兼容的模块里挑。

## 跑一次会改三个地方

官方清单是这三项。用包管理器把包安装成依赖，除非传 --skipInstall；把它写进 package.json；在 nuxt.config 里登记，模块写进 modules，layer 写进 extends，除非传 --skipConfig。

模块和 layer 的登记位置不同，这是这一节要记住的分岔。装完没生效，先看登记键对不对。

--dev 把模块装成开发依赖，--packageManager 指定安装用的包管理器，--cwd 默认是点号。

## 搜索和卸载

module search 按关键词找与你 Nuxt 版本兼容的模块，输出里把命中的文字高亮。--nuxtVersion 可以显式按版本过滤，默认自动检测。--json 给机器读的结果。

```sh
npx nuxt module search pinia
npx nuxt module remove pinia
```

remove 会卸载包，并把它从 nuxt.config 的 modules 数组里删掉。它不带模块名时会列出项目当前在用的模块让你选。选项里 --skipInstall 在 remove 这页指跳过卸载，add 那页指跳过安装，同一个开关名两个方向。

按官方措辞，模块是按项目所用的 Nuxt 版本解析的。某个模块在社区列表里有、你却搜不到或装不上，先看版本兼容性这一层。

## 旧写法已经废弃

nuxt add <template> <name> 已废弃，文件脚手架改用 add-template。装第三方模块或 layer 用 add，生成一个组件、页面或接口文件用 add-template。

## 自查

- [x] 说明 add 与 module add 的关系
- [x] 列全一次 add 改动的三个位置
- [x] 区分模块与 layer 的登记键
- [x] 写清 search 的版本过滤与 remove 的卸载动作
- [x] 指出 --skipInstall 在两条命令里的方向差别
- [x] 只引用 nuxt.com 官方页面

## 下一篇

046 - nuxt add-template：十六种模板与它们各自落在哪个目录

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/add
- https://nuxt.com/docs/4.x/api/commands/module
- https://nuxt.com/docs/4.x/api/commands/add-template
