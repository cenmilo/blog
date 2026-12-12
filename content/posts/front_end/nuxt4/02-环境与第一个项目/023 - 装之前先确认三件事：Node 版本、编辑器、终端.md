---
url: /posts/aa4705a26ec82e0423a173f3ee1b1574/
title: 023 - 装之前先确认三件事：Node 版本、编辑器、终端
date: 2026-10-19T11:00:00+08:00
updated: 2026-10-19T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 4 安装页要求 Node.js 22 或更新版本，推荐活动 LTS，并列出编辑器与终端前提。Node 官网提供 LTS 与新版下载入口，VS Code 文档说明集成终端可从菜单或快捷键打开。命令页注明开发服务器默认在 3000 端口运行。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="023 封面 版本确认" alt="终端窗口中的版本检查界面" style="max-width:100%;border-radius:8px;"/>

## 先看 Node 版本

Nuxt 安装页把 Node.js 22 或更新版本写在前提里，同时建议选活动 LTS 发布。Node 官网的下载页会展示当前 LTS 版本，也单独给出想尝新的人使用的版本入口。我把这两页对照着看，先确认大版本，再决定跟哪条发布线。

版本检查只需要两条命令。

```sh
node -v
npm -v
```

Node 官网的 Windows 下载页还说明，系统级安装优先用安装包。若用压缩包，解压位置要避开不可信用户能写入的目录。

## 编辑器要有语言服务

Nuxt 安装页说没有指定 IDE，推荐 VS Code 配官方 Vue 扩展，旧名 Volar。WebStorm 和别的 JetBrains IDE 被列为开箱支持 Nuxt 的选项。Neovim 也在同一段里出现，官网让它照 Vue Language Tools 的指南接上 Vue Language Server。

JetBrains 的 Vue 文档给了更细的入口。在 TypeScript 项目里，设置里的 Vue 页可以选择 Vue Language Server 或内部支持，也能勾选服务驱动的类型引擎。这个选择会影响 `.vue` 文件里的类型判断。

## 终端要能长期跑一条命令

Nuxt 安装页把终端列为前提，用途就是运行 Nuxt 命令。VS Code 文档说明集成终端从工作区根目录启动，可以用菜单打开，也能用命令面板切换。它还支持把终端拆成并排的窗格，适合一边看日志一边改文件。

这条前提看着普通，却直接决定后面的命令能不能在正确目录里执行。安装页给的创建命令和开发命令都要在项目上下文里运行。

```sh
npm create nuxt@latest <project-name>
npm run dev -- -o
```

浏览器默认打开的地址是 `http://localhost:3000`。命令页还写明开发服务器带热模块替换，改完文件不用手动重启。

## 动手前的核对

先查 Node 版本，再确认编辑器能识别 `.vue` 文件，最后找一个能稳定执行命令的终端。这里说的顺序来自官网前提的排列，也来自这些工具各自要负责的事情。

如果某项有缺，先补上再创建项目。后面遇到端口占用、类型提示缺失或命令找不到，回头看这一页通常比反复重装更快。

## 自查

- [ ] Node 版本取自 Nuxt 安装页
- [ ] 下载方式取自 Node 官网
- [ ] 编辑器建议取自 Nuxt 与 JetBrains 官方文档
- [ ] 终端说明取自 VS Code 官方文档
- [ ] 创建与开发命令取自 Nuxt 安装页
- [ ] 默认地址取自 Nuxt 命令页

## 下一篇

024 - 从一条命令到浏览器打开：新建项目与第一个 dev 服务

## 本文依据

- https://nuxt.com/docs/4.x/getting-started/installation
- https://nuxt.com/docs/4.x/api/commands/dev
- https://nodejs.org/en/download
- https://code.visualstudio.com/docs/terminal/basics
- https://www.jetbrains.com/help/webstorm/vue-js.html
