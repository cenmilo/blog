---
url: /posts/b7c9121203e087ad43337e065a163552/
title: 021 - 项目从哪来：create nuxt 的模板、参数与非交互模式
date: 2026-10-19T09:00:00+08:00
updated: 2026-10-19T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：依据 Nuxt 官方 create nuxt 命令页与安装页，说明项目初始化使用的命令、基于 giget 的脚手架流程、常用参数、非交互模式必须给全的项，以及 npm create 需要分隔符的原因。
categories:
  - 前端开发
tags:
  - nuxt4
  - 认知奠基
  - 原理
  - 构建
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="021 封面 项目初始化" alt="终端中的初始化命令" style="max-width:100%;border-radius:8px;"/>

## 用哪条命令

010 讲说过先跑起来，这一讲把第一步做实。安装页给出的创建命令是 npm create nuxt@latest 加项目名。

命令页有一条提示会让旧教程失效。nuxt init 已从 @nuxt/cli 移除，请改用 npm create nuxt@latest，或者你的包管理器的等价写法。看到写 nuxt init 的文章，依据的是旧文档。

## 这条命令做了什么

命令页说 create-nuxt 使用 unjs/giget 初始化一个全新的 Nuxt 项目。它会询问从哪个模板开始、是否安装模块、用哪个包管理器，然后安装依赖并打印接下来要运行的命令。

理解这个链条之后，不被询问和在持续集成里跑就变成同一件事，把答案用参数给全。

模板注册表也能改。命令页列出环境变量 NUXI_INIT_REGISTRY 可以设为自定义模板注册表，默认注册表来自 nuxt/starter/templates。做企业内部私有模板时会用到这一条。

## 常用参数

命令页给出的完整形态包含目录参数和若干选项。目录参数 DIR 是项目目录。cwd 指定在哪个目录里创建，默认是当前目录。logLevel 指定构建时日志级别，可取 silent、info、verbose。

template 指定模板名，force 覆盖已存在目录。offline 强制离线模式，preferOffline 偏好离线模式。install 默认是 true，脚手架完成后安装依赖，no-install 跳过安装。gitInit 初始化 git 仓库，no-gitInit 跳过。shell 在安装完成后进入项目目录启动 shell。

packageManager 选择包管理器，命令页列出的可选值包括 npm、pnpm、yarn、bun、deno、aube、nub 和 upm。modules 用逗号分隔且不带空格地指定要安装的 Nuxt 模块，对应 no-modules 跳过模块安装提示。nightly 指定 nightly 发布频道的 dist-tag，默认 latest。

三处值得单独记住。install 默认会装依赖，只要文件不要装依赖就得显式写 no-install。modules 的值里不能带空格。nightly 和 016 讲那条警告连着，官方说当前 latest nightly 正在跟踪 v4 分支，此刻特别可能出现破坏性变更，用它建项目就是主动进入这个状态。

## 非交互模式要给全

命令页说，在没有终端可以提示的情况下，它本来要问的答案必须以参数形式给出，包括目录、template、packageManager 和 gitInit。任何缺失的项都会被报告出来，并附上可用模板列表，命令以状态码 2 退出。

```bash
npm create nuxt@latest my-app -- --template minimal --packageManager pnpm --no-gitInit
```

这条是持续集成脚本里最容易写错的一行，因为它同时有分隔符和四个必答项。少给一个，得到的是一个非零退出码，脚本不会自己挑默认值。

## 为什么 npm create 要加分隔符

命令页解释了一个很具体的现象。用 npm create 时需要那个双横线作为分隔符，因为 npm 会把初始化器之后任何形似 flag 的内容读成 npm 自己的配置，报出 Unknown cli config，而不是把它们转发给初始化器。其它包管理器会把整条命令行原样转发，所以直接把标志传过去即可。

同一页给出的对照例子是 pnpm create nuxt@latest my-app --template minimal，这里不需要分隔符。这类报错完全不指向真正的原因，值得单独记一条。

## 建完之后

安装页在项目管理这一节给出下一步。可以用代码编辑器打开项目目录，或者从终端切换到新项目目录，命令页和安装页都把 cd 到项目目录列为常规做法。

随后启动开发服务器。安装页给的示例里，npm 用 npm run dev 加 -o 参数打开浏览器，并说明一个浏览器窗口会自动打开到本地的 3000 端口。前置条件在 016 讲提过，Node.js 要 22.x 或更新。安装页另外建议，如果用 Docker 或者想让各机器的开发环境一致，可以考虑 dev container。

## 自查

- [ ] 初始化新项目用的是 create nuxt 还是已移除的 nuxt init
- [ ] npm create 后面有没有加分隔符
- [ ] 持续集成脚本里目录和三项参数是否给全
- [ ] 只想生成文件不装依赖时用的是 no-install 吗
- [ ] modules 参数的值里有没有混入空格
- [ ] 用 nightly 建项目时是否清楚它跟踪的分支

## 下一篇

022 - Vapor Mode：让个别组件跳过虚拟 DOM 渲染

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/init
- https://nuxt.com/docs/4.x/getting-started/installation
- https://github.com/unjs/giget
