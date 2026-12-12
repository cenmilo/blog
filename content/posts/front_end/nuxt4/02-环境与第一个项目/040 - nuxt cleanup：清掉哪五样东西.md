---
url: /posts/ef9de6db005e96355cdcc0d79712b324/
title: 040 - nuxt cleanup：清掉哪五样东西
date: 2026-10-25T10:00:00+08:00
updated: 2026-10-25T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt cleanup 删除五类生成物，包括构建目录、.output、dist、node_modules/.vite 和 node_modules/.cache。构建目录默认叫 .nuxt，可由 buildDir 改。命令只接受 ROOTDIR 与 --cwd，ROOTDIR 默认是点号。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="040 封面 清理缓存" alt="清理构建缓存的命令示意" style="max-width:100%;border-radius:8px;"/>

## 一条只删生成物的命令

cleanup 的命令页只列了删除项，没有别的动作。它清的是 Nuxt 跑出来的文件和缓存，源码不在清单里。命令形式很短，npx nuxt cleanup 后面可以跟 ROOTDIR，也可以用 --cwd 指根目录，ROOTDIR 默认是点号。

## 被清掉的五处

构建目录排在最前，默认叫 .nuxt，nuxt.config 里改过 buildDir 就按改后的路径清。紧跟着的是 .output，build 造出来准备投产的那一份就在里面。dist 也在清单里，很多打包流程把它当输出目录。

node_modules 下有两条。一条是 node_modules/.vite，Vite 的缓存落在那里。另一条是 node_modules/.cache，更通用的一层缓存。这五处清掉后下次构建会重新生成，不用手动补回来。

## 什么时候用它

命令页没有给自动触发的条件，它是一条手动命令。缓存或旧产物导致结果对不上时，先跑一次 cleanup，再重新构建，能把上一轮留下的 .output 和构建目录一起清掉。--cwd 在多项目共存的目录里有用，指错目录就清不到目标项目。

## 自查

- [x] 列全命令页给出的五类清理对象
- [x] 说明构建目录受 buildDir 影响
- [x] 写清 ROOTDIR 默认值和 --cwd 的作用
- [x] 记录清理物会在下次构建时重建
- [x] 只引用 nuxt.com 官方页面
- [x] 没有把源码列入清理范围

## 下一篇

041 - nuxt curl 与 nuxt task：不用记端口就能打你的服务

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/cleanup
- https://nuxt.com/docs/4.x/api/commands/build
- https://nuxt.com/docs/4.x/api/nuxt-config
