---
url: /posts/2eb58201ffb9733b618fa35061a36ba3/
title: 047 - nuxt docs 与 nuxt devtools：查本项目版本的文档、开调试面板
date: 2026-10-27T11:00:00+08:00
updated: 2026-10-27T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt docs 搜索的是项目所依赖的那版 Nuxt 文档，结果按页面标题、小节标题、描述依次排序，最佳匹配默认在浏览器打开。装了 @nuxt/docs 就用本地那份，否则下载。nuxt devtools enable 会全局安装 DevTools 并在当前项目启用，偏好存进用户级 .nuxtrc，disable 则移除该项目的支持。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="047 封面 文档与面板" alt="查阅文档与调试面板的界面" style="max-width:100%;border-radius:8px;"/>

## docs 搜的是你这版的文档

docs 页最要紧的一句讲的是搜哪一版。它搜索 Nuxt 文档并为你的项目所用的版本打开最佳匹配，页末写得更细，搜索针对项目依赖的那个 Nuxt 版本的文档，不是当前已发布的版本。

这正是它和打开浏览器搜关键词的区别。线上文档是当前版，你的项目可能钉在旧版，版本不匹配时读到的行为描述对不上眼前的项目。

用法如下。

```sh
npx nuxt docs [QUERY] [--cwd=<directory>] [--open]
```

不带查询词时打开文档首页。--open 默认 true，把最佳匹配在浏览器里打开；--no-open 只打印匹配到的页面，不启动浏览器。

## 结果怎么排、怎么选

官方给了三级排序，先按页面标题，再按小节标题，最后按描述。命中项会先全部打印出来，再打开最好的那个。多个页面命中且终端可交互时，会问你打开哪一个。

查询词带上文档里真实出现的词，命中更准，官方的例子是下面这样。

```sh
npx nuxt docs "server routes"
```

@nuxt/docs 装了就用项目里那份，没装就下载一份。

## devtools 的开关写在哪

devtools 命令按项目启用或停用 Nuxt DevTools，只有两个值。

```sh
npx nuxt devtools <COMMAND> [ROOTDIR] [--cwd=<directory>]
```

COMMAND 取 enable 或 disable。enable 会把 Nuxt DevTools 全局安装，同时在当前项目里启用，这项偏好保存在用户级的 .nuxtrc 里。disable 移除某个项目的 devtools 支持。

这个差别很实用。add 改的是项目里的 package.json 和 nuxt.config，devtools enable 写的是用户目录下的 .nuxtrc。所以你有 DevTools、同事没有，是各自用户级文件的差异，不是项目配置差异。

## 自查

- [x] 说明 docs 搜索针对哪个版本的文档
- [x] 写清页面标题、小节标题、描述的排序次序
- [x] 记录 --no-open 的作用与 @nuxt/docs 的取用规则
- [x] 说明 enable 的全局安装与项目启用两件事
- [x] 写出偏好保存的用户级文件路径
- [x] 只引用 nuxt.com 官方页面

## 下一篇

048 - nuxi 与 nuxt 是什么关系：CLI 的包名、回退与全局选项

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/docs
- https://nuxt.com/docs/4.x/api/commands/devtools
- https://nuxt.com/docs/4.x/directory-structure
