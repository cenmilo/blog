---
url: /posts/9cec4048c47f7f5b85c170f041e005ae/
title: 015 - ESM 与 CommonJS 互操作：库引进来就报语法错误的真实原因
date: 2026-10-17T09:00:00+08:00
updated: 2026-10-17T09:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：依据 Node 官方模块文档，解释 ESM 与 CommonJS 互操作时报语法错误的原因，说明两套加载器、三类文件后缀、模块语法探测、import 与 require 各自能加载什么，以及 ESM 缺失的 CommonJS 变量与独立缓存。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="015 封面 模块互操作报错" alt="终端里的一段报错信息" style="max-width:100%;border-radius:8px;"/>

## 两套系统各有自己的加载器

Node 官方文档开头就写明，Node.js 有两套模块系统，CommonJS 模块和 ECMAScript 模块。文档还给出一条关键规则，调用 require 总是使用 CommonJS 加载器，调用 import 总是使用 ESM 加载器。

这条规则是很多怪现象的源头。同一行代码写成 require 还是 import，走的是两条完全不同的加载路径，连缓存都是分开的。文档明确说 require.cache 不被 import 使用，ESM 加载器有自己独立的缓存。

## 三类后缀决定身份

Node 靠后缀和 package.json 判断一个文件按哪套系统解析。文档列出的显式标记有三类。以 .mjs 结尾的文件保留给 ESM，以 .cjs 结尾的文件保留给 CommonJS，以 .js 结尾的文件要看最近的 package.json 里 type 字段的值。

.js 是绝大多数事故的来源。文档说，当最近的 package.json 没有 type 字段，或者父目录里根本没有 package.json，.js 文件默认按 CommonJS 处理，除非源码里出现了只有 ESM 才成立的语法。

文档还给了探测规则。没有显式标记时，Node 会检查源码，若含顶层 await、静态 import、静态 export 或 import.meta，就按 ESM 运行，否则按 CommonJS。顶层用 const、let、class 声明 require、exports、module、__filename、__dirname 这些包装变量名，也会被判为 ESM。

## 语法错误是怎么来的

ESM 用 import 和 export 定义模块，文档里写得很清楚。这些语法在 CommonJS 的解析上下文里不合法。当一个含 export 的文件被 Node 当成 CommonJS 解析时，解析器就会抛出 SyntaxError，报出 Unexpected token export 一类的话。反过来，import 语句只允许出现在 ESM 里，CommonJS 中要用只能写成动态的 import 表达式。

所以报错的位置在语法层，根因在模块身份判定。文件后缀、最近的 package.json 和源码语法三者共同决定身份，任一环节和预期不符，就会走到错误的加载器里。

Nuxt 自己的产物也在这套规则里。官方部署文档给的启动命令是 NODE_ENV 等于 production 时运行 .output/server/index.mjs，用 .mjs 后缀就是在明确告诉 Node 把这个入口当原生 ESM 加载。

## import 和 require 各能加载什么

import 语句可以引用 ESM，也可以引用 CommonJS。文档说从 CommonJS 导入时，module.exports 对象作为默认导出提供，具名导出则由静态分析推断，作为兼容性便利提供。ESM 里没有 require、exports 和 module.exports，需要时可以用 module.createRequire 构造一个 require。

require 这一侧限制更多。文档说 CommonJS 的 require 目前只支持加载同步的 ESM，也就是不使用顶层 await 的模块。被 require 的模块若含顶层 await，或者它 import 的模块图里有顶层 await，就会抛出 ERR_REQUIRE_ASYNC_MODULE，这种情况要改用动态 import。

动态 import 是跨系统的通用方式。文档说它在 CommonJS 和 ESM 里都受支持，可以加载 CommonJS，也可以加载 ESM，是异步的。

## ESM 里缺席的 CommonJS 变量

文档用一节专门列差异。ESM 里没有 __filename 和 __dirname，这两个 CommonJS 变量不可用，对应需求可以用 import.meta.filename 和 import.meta.dirname 复现。也没有 require.main，可以用 import.meta.main 替代。没有 require.resolve，可以用 import.meta.resolve。

还有几条容易忽略。NODE_PATH 不参与 import 说明符解析，需要类似行为就用符号链接。require.extensions 不被 import 使用。ES modules 按 URL 解析和缓存，特殊字符要转义，比如 # 写成 %23，问号写成 %3F。用 import 解析相对或绝对说明符时必须写完整扩展名，目录入口也要写全。

这些差异单独看都很小，凑在一起就是迁移老库时的主要工作量。库作者若想同时兼容两端，得逐条处理。

## 相对路径带来的重复加载

文档提到一个不显眼但真实的行为。模块的 import 说明符若查询串或片段不同，会被加载多次。写成 import foo from 带 query 等于 1 和 query 等于 2 的同一个文件，Node 会当成两个模块各加载一次。

这类细节在热更新和动态拼接路径时容易踩到，排查重复初始化问题时值得回头看一眼 import 说明符。

## 自查

- [ ] 报错含 Unexpected token export 时是否先检查文件后缀和最近的 package.json
- [ ] 是否知道 require 和 import 走不同加载器且缓存不共享
- [ ] 是否理解 .js 在默认情况下按 CommonJS 解析
- [ ] require 加载含顶层 await 的模块会出现哪个错误
- [ ] ESM 里如何复现 __filename 和 __dirname 的用途
- [ ] import 相对路径时有没有写全扩展名

## 下一篇

016 - Nuxt 的版本规则：发布节奏、维护期限与 nightly 频道

## 本文依据

- https://nodejs.org/docs/latest/api/modules.html
- https://nodejs.org/docs/latest/api/esm.html
- https://nuxt.com/docs/4.x/getting-started/deployment
