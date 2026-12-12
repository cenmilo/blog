---
url: /posts/4e2ee21e7c1df5709b9d28b7d2cf73af/
title: 068 - layers 目录：自动注册、每层都要有 nuxt.config 与优先级阶梯
date: 2026-12-07T09:00:00+08:00
updated: 2026-12-07T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1487058792275-0ad4aaf24ca7?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：layers 目录中的本地层会被 Nuxt 自动注册，这个功能从 Nuxt 3.12.0 起可用。每个子目录被视为一个独立层，并且必须包含 nuxt.config.ts，即使文件内容为空。层可以带上与标准 Nuxt 应用相近的结构，自动扫描的目录包括 app/components、app/composables、app/utils、app/pages、app/layouts、app/middleware、app/plugins、server 与 shared。项目文件优先级最高，layers 目录中的层按字母序排序，extends 数组里的第一项高于后续项。
categories:
  - 前端开发
tags:
  - nuxt4
  - 目录结构
  - 配置
  - 约定
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1487058792275-0ad4aaf24ca7?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="068 封面 层结构" alt="代码屏幕与项目分层示意" style="max-width:100%;border-radius:8px;"/>

## 自动注册与必备文件

我把 nuxt.com 的 layers 页面和 Authoring Nuxt Layers 页面对照着读。两页都把 `layers` 目录描述为本地层的自动注册入口，官方文档标注这个功能从 Nuxt 3.12.0 起可用。

`layers` 下的每个子目录都会被当成一个独立层。一个层可以拥有与标准 Nuxt 应用接近的结构，例如 `app/components`、`app/composables`、`app/pages`、`server/api`。

每个层都必须有 `nuxt.config.ts`。官方文档特别强调即使文件为空也要保留，因为它决定这个子目录能否被识别成有效层。

## 层里放什么

层里的配置会与主项目配置合并。官方列出的自动扫描内容包括 `app/components`、`app/composables`、`app/utils`、`app/layouts`、`app/middleware`、`app/plugins`、`app/pages`、`app/app.config.ts`、`server` 和 `nuxt.config.ts`。

这些目录延续主项目里的命名和自动导入方式。层里的组件和组合式函数会进入自动导入，页面和布局会参与路由与布局系统，服务端文件则进入 Nitro 那一侧。

自动扫描的层还会得到命名别名。官方示例用 `#layers/base` 访问 base 层，用 `#layers/admin/composables/useAdmin` 访问 admin 层。命名层别名从 Nuxt 3.16.0 起可用。

## 优先级阶梯

多层定义同一资源时，优先级高的层生效。官方给出的阶梯里，项目自身文件最高，其次是 `~~/layers` 中自动扫描的层，然后是 `nuxt.config` 的 `extends` 数组。

自动扫描的层按字母序排序，后面的字母优先级更高，也就是 Z 高于 A。想改变这个顺序，可以给目录名加数字前缀，例如 `1.base` 与 `2.features`，数字大的后扫描，优先级更高。

`extends` 的顺序规则不同。官方写明数组第一项的优先级高于第二项，示例里 `extends: ['~~/layers/admin', '~~/layers/base']` 会让 admin 排在 base 前面。

官方对使用场景也给了分界。项目内的本地层放在 `~~/layers`，npm 包、远程仓库或项目目录外的层放进 `extends`。

## 路径解析细节

层里的组件和组合式函数如果使用 `~/` 或 `@/` 这类全局别名，路径会按用户项目解析。官方给出的绕法是用相对路径，或者使用层别名。

层自己 `nuxt.config` 中的相对路径也按用户项目解析，嵌套 `extends` 是示例里提到的例外。需要指向层自身文件时，官方建议用完整解析路径，例如从 `import.meta.url` 计算当前目录，再拼出 CSS 文件路径。

## 自查

- [ ] `layers` 自动注册从哪个版本可用
- [ ] 每层为什么必须有 `nuxt.config.ts`
- [ ] 层里的哪些目录会被自动扫描
- [ ] `#layers` 别名怎样指向自动扫描的层
- [ ] 自动扫描层按什么顺序比较优先级
- [ ] `extends` 数组中哪一项优先级最高

## 下一篇

069 - test 目录：为什么 Nuxt 不扫描它，默认带类型上下文的又只有两个子目录

## 本文依据

- https://nuxt.com/docs/4.x/directory-structure/layers
- https://nuxt.com/docs/4.x/guide/going-further/layers
- https://nuxt.com/docs/4.x/api/kit/layers
