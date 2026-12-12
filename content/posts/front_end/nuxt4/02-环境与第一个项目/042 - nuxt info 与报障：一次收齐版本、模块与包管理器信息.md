---
url: /posts/4317cdaf9c544de926f94140ab4ed37f/
title: 042 - nuxt info 与报障：一次收齐版本、模块与包管理器信息
date: 2026-10-26T09:00:00+08:00
updated: 2026-10-26T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt info 打印项目解析到的 Nuxt、Nitro、Vite 版本，以及包管理器、加载的模块和配置中的构建模块。命令接受 ROOTDIR、--cwd 与 --json，dev 面板的 i 视图也能复制同一张版本表。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="042 封面 版本信息" alt="显示项目版本信息的终端" style="max-width:100%;border-radius:8px;"/>

## info 一次给出什么

info 命令页列得很清楚，它打印当前项目或指定目录下解析到的 Nuxt、Nitro 和 Vite 版本，还有包管理器、加载的模块，以及配置里写的构建模块。报障时经常要先说清楚这些，一条命令就把它们收在一起。

命令只接受 ROOTDIR、--cwd 和 --json。ROOTDIR 默认是点号。要给脚本读就用 --json，输出是机器能解析的结构。

## 解析到的版本和声明的版本

版本这一栏值得多看一眼。info 打出来的是项目实际解析到的版本。package.json 里写的是声明范围，两者可能不同。依赖树不同，同一份声明可能落到不同版本上，报障时把 info 的输出贴出来，对方才知道你实际跑的是哪一份。

模块分两栏。加载的模块是这轮真正生效的，配置里的构建模块是声明。装了却没加载，或者配置写了却没生效，两边一对就能看出来。

## dev 面板里的那份表

dev 的交互面板按 i 会显示版本、URL、二维码和会话信息，其中版本表就是 info 的内容。按 shift-y 能把这张表复制到剪贴板，不用另开终端。面板不支持交互时，这些内容按普通日志流输出。

## 自查

- [x] 列出 info 打印的版本、模块与包管理器
- [x] 写清 ROOTDIR 默认值与 --json 用途
- [x] 区分解析版本与 package.json 声明范围
- [x] 记录 dev 面板 i 视图与 shift-y 复制
- [x] 只引用 nuxt.com 官方页面
- [x] 没有把推测写成官方结论

## 下一篇

043 - nuxt analyze：看清生产包里每一块占了多少

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/info
- https://nuxt.com/docs/4.x/api/commands/dev
- https://nuxt.com/docs/4.x/api/commands
