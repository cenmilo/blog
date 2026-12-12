---
url: /posts/d6d8757973c8851f1bea4418b08ce792/
title: 006 - 代码风格这一页在讲什么：一条命令装 ESLint 规则文件自动生成
date: 2026-10-14T09:00:00+08:00
updated: 2026-10-14T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：官网代码风格页很短，核心信息是 Nuxt 开箱支持 ESLint，推荐用 @nuxt/eslint 模块生成与项目匹配的规则。这条模块面向 ESLint 的 flat config 格式，该格式从 ESLint v9 起成为默认。快速上手只需 npx nuxt add eslint 一条命令，启动应用后项目根目录会生成 eslint.config.mjs，可直接修改。仍用旧 .eslintrc 的项目需要改用 @nuxt/eslint-config 手动配置，官网建议迁移到 flat config。
categories:
  - 前端开发
tags:
  - nuxt4
  - 系列读法
  - 入门
  - 概念
---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>

扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="006 封面 代码风格" alt="代码编辑器与规则示意" style="max-width:100%;border-radius:8px;"/>

## 这一页写了什么

我把 code-style 那一页从头读到尾，能确认的信息其实不多。第一句是 Nuxt 开箱支持 ESLint。接着给出推荐做法，用 @nuxt/eslint 模块启用 ESLint 支持，它会为你的项目设置一套具备项目感知的配置。

页面其余部分讲命令、生成物和旧格式的处理方式。没有列规则清单，也没有讲某条规则该开还是该关，这些都要去模块文档里查。

## 一条命令装好

官网给的快速上手只有一行，npx nuxt add eslint。执行后启动你的 Nuxt 应用，项目根目录下会生成一个 eslint.config.mjs 文件，可以按需要自定义。

这里有两个动作，装模块和启动应用。生成物出现在第二步，只装模块不启动，根目录里不会出现那个文件。理解这一点，就不会把没生成误判成安装失败。

## 为什么推荐模块方式

官网明确说这套配置是 project aware 的，具备项目感知。Nuxt 项目里有 .vue 单文件组件、自动导入、路径别名，还有 app 与 server 两套上下文。手写配置时最容易漏掉的正是这几类，把自动导入进来的名字报成未定义，认不出 .vue 里的 script setup，解析不了 #imports 这类别名。

模块生成的配置就是为这些准备的。官网在这一节只给了词和指向模块文档的链接，没有展开成功能清单，定制时要去文档里查，别凭印象猜规则名。

## flat config 与旧格式

官网专门放了一段关于配置格式的说明。该模块面向新的 ESLint flat config 格式，这个格式从 ESLint v9 起成为默认。如果还在用遗留的 .eslintrc 配置，需要用 @nuxt/eslint-config 手动配置。官网的措辞是强烈建议迁移到 flat config，以便面向未来。

所以新项目直接用 npx nuxt add eslint 拿生成的 eslint.config.mjs。带着 .eslintrc 的老项目有两条路，手动配 @nuxt/eslint-config，或者迁移到 flat config。从别处抄来的 extends 写法属于遗留格式，搬进 eslint.config.mjs 通常不会生效。

## 这一页没写的事

类型检查不在这一页。它属于 typescript 那一节，而且默认不检查，官网给的理由是性能。装了 ESLint 不等于类型安全，lint 管的是风格与可疑写法，类型由另一套机制负责。

格式化也不在这一页。整节只出现 ESLint 一个工具名，要不要再加格式化工具是项目自己的决定，官网没有代你做。

自动导入的 lint 支持才是这套组合的关键。005 讲说过配置键名拼错时文档没有承诺具体报错，自动导入的名字如果 lint 不认识，编辑器里会出现成片假报错。这正是用模块生成配置而非手写的价值。这一条是按官网定位推出来的判断，不是官网原文。

## 装完以后做什么

先启动一次 dev，确认根目录出现 eslint.config.mjs。再打开一个 .vue 文件，故意写错一个自动导入的名字，看它会不会被报出来，这是验证项目感知配置是否生效最快的办法。需要定制时先读模块文档，官网说得很清楚，文件可以自定义，细节在模块文档里。

## 自查

- [ ] ESLint 在 Nuxt 里是以什么形式装进来的
- [ ] 装完需要启动一次应用才会生成配置文件吗
- [ ] 生成的文件叫什么名字，放在哪里
- [ ] flat config 从哪个 ESLint 版本起成为默认
- [ ] 遗留的 .eslintrc 项目官网建议怎么处理
- [ ] lint 通过能不能等同于类型检查通过

## 下一篇

007 - 类型是谁给的：自动生成的类型、默认不检查、以及四份 tsconfig

## 本文依据

- https://nuxt.com/docs/4.x/guide/concepts/code-style
- https://nuxt.com/docs/4.x/guide/concepts/modules
- https://nuxt.com/docs/4.x/guide/concepts/typescript
- https://eslint.org/docs/latest/use/configure/configuration-files
