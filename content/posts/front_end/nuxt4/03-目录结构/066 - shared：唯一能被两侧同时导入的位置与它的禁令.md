---
url: /posts/3c1723de6b5ff50f42b78a1f70cc7a7c/
title: 066 - shared：唯一能被两侧同时导入的位置，以及它的禁令
date: 2026-12-05T09:00:00+08:00
updated: 2026-12-05T09:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1550439062-609e1531270e?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：shared/ 目录用来在 Vue 应用与 Nitro 服务器之间共享功能，官方给了两条前置事实：这个目录在 Nuxt v3.14+ 才可用，以及一条 important 级别的禁令——shared/ 里的代码不能导入任何 Vue 或 Nitro 代码。原因在"Why You Cannot Mix Vue and Nitro Code"那一节：Nuxt 构建两个独立的包——Vue 应用（客户端与服务端渲染）与 Nitro 服务器（API 路由、服务端中间件、服务端插件），它们各自独立打包并运行在不同上下文里，而 shared/ 里的代码会同时被用在两个包里，所以它两边都不能导入。把 Vue 侧代码引进 Nitro 的后果是组件与组合式函数需要 Vue 应用运行时、通常还需要 Nuxt 上下文（例如 useNuxtApp() 或 useRoute()），而这些在 Nitro 里都不存在，可能引发构建或运行时错误并把 Vue 应用的依赖拉进你的服务端包；反过来把服务端专用代码（Node API、Nitro 工具、服务端路由处理器）引进应用可能破坏客户端构建、在浏览器造成运行时错误，或把服务端逻辑泄漏进客户端包。至于 import type 跨边界"看起来能用"，官方说得很直：类型在编译期被擦除不会把运行时代码拉进另一个包，所以看起来也许可行，但仍要把共享类型放在 shared/types/，因为那里在两个上下文里都被自动导入。

categories:
  - 前端开发

tags:
  - nuxt4
  - shared
  - 边界
  - 自动导入
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1550439062-609e1531270e?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="066 封面：共享边界" alt="代码界面上的边界划分" style="max-width:100%;border-radius:8px;"/>

065 说过两侧代码不许互引，那两边都要用的东西放哪？放在 `shared/`，这是唯一合法的共用位置，v3.14+ 才有。它自己还背着一条更严的禁令：里面的代码不能导入任何 Vue 或 Nitro 代码——一个两侧共用的目录，反倒谁都不能导入。

为什么不能混？因为 Nuxt 构建的是两个独立的包：Vue 应用一个，管客户端与服务端渲染；Nitro 服务器一个，管 API 路由、服务端中间件、服务端插件。两个包独立打包、跑在不同的上下文里，而 `shared/` 里的代码会同时进到两个包里，所以它哪边都不能导入。

013 说同一份代码跑两个地方，这话到这里该精确化：不是一份代码两个环境，是两个独立构建产物，中间有一段可以重叠，那段就是 `shared/`。

后果分两个方向说。

把 Vue 侧代码引进 Nitro：组件与组合式函数需要 Vue 应用运行时，通常还要 Nuxt 上下文，比如 `useNuxtApp()` 或 `useRoute()`，这俩在 Nitro 里都不存在。导进去可能导致构建或运行时错误，还会把 Vue 应用的依赖拉进服务端包。

最后那半句别放过，那是包体层面的后果，不只是报错。`useRoute()` 在中间件里不准，060 讲过；它在 Vue 应用之外的上下文里根本不存在，013、065 也提过。

把服务端代码引进 Vue 应用：Node API、Nitro 工具、服务端路由处理器这类代码绝不该在浏览器里跑，导进应用可能破坏客户端构建、在浏览器里报运行时错误，或者把服务端逻辑泄漏进客户端包。

泄漏那条最要命，它不报错——你的密钥、内部调用逻辑被堂而皇之打进用户能下载的 JS 里。055 讲过别把密钥放 `app.config`，它会进客户端包，同一族风险。

`import type` 是个例外。类型在编译期被擦除，不会把运行时代码拉进另一个包，所以只跨边界导类型，多半真的能跑。尽管如此，共享类型（比如 API 响应类型）还是放 `shared/types/`，那里在两个上下文里都被自动导入。

为什么不图这个省事？一是边界清晰；二是防后患，`import type` 哪天去掉 `type` 就成了真导入，那时候才炸；三是跟项目引用的类型上下文一致，031、036 那四份 tsconfig 里的 `shared` 就是这一层。

types 目录的分工也顺出来了：只在一个上下文用的类型，留在那个上下文旁边，`app/types/` 只有 Vue 应用自动导入，`server/types/` 只有 Nitro 自动导入，两边都要的才进 `shared/types/`。063 那条 tip 的完整版就是这张表。

用法就是一个函数两侧调用。两种导出形式都行，与 063 那套一样：

```ts [shared/utils/capitalize.ts]
export const capitalize = (input: string) => {
  return input[0] ? input[0].toUpperCase() + input.slice(1) : ''
}
```

```ts [shared/utils/capitalize.ts]
export default function (input: string) {
  return input[0] ? input[0].toUpperCase() + input.slice(1) : ''
}
```

现在你可以在你的 Nuxt 应用与 `server/` 目录里使用自动导入的工具函数。

然后是两个文件的对照，`shared/` 的价值全在这对文件里。

```vue [app/app.vue]
<script setup lang="ts">
const hello = capitalize('hello')
</script>

<template>
  <div>
    {{ hello }}
  </div>
</template>
```

```ts [server/api/hello.get.ts]
export default defineEventHandler((event) => {
  return {
    hello: capitalize('hello'),
  }
})
```

同一份格式化逻辑，页面渲染和 server 接口用的是同一个函数，两边规则不会跑偏。063 结尾说过在 `server/api` 里用 `app/utils` 不行，`shared/` 就是给这种情况准备的。

扫描范围只有两个：`shared/utils/` 与 `shared/types/`，这两个目录的嵌套子目录不扫，除非把它们同时加进 `imports.dirs` 与 `nitro.imports.dirs`。哪一层算顶层，那棵树说得很直白：

```bash [Directory Structure]
-| shared/
---| capitalize.ts        # Not auto-imported
---| formatters
-----| lower.ts           # Not auto-imported
---| utils/
-----| lower.ts           # Auto-imported
-----| formatters
-------| upper.ts         # Not auto-imported
---| types/
-----| bar.ts             # Auto-imported
```

对着树看就清楚了。自动导入的只有两个：`shared/utils/lower.ts` 和 `shared/types/bar.ts`，都躺在顶层。剩下三个全不导入——`shared/capitalize.ts` 和 `shared/formatters/lower.ts` 压根不在那两个目录里，`shared/utils/formatters/upper.ts` 虽然在 `utils/` 里，但是嵌套了一层。门槛叠着两层：进对目录，还得是顶层。

扫描行为也和 063 对上了：`shared/utils` 与 `shared/types` 的自动导入怎么工作、怎么扫描，跟 `app/composables/`、`app/utils/` 完全相同。

除非那句里的"同时"是关键。063 给的例子只改了 `imports.dirs`，那是应用侧；`shared/` 被两套构建各自消费，配置就得配两遍，Nitro 那份在 `nitro.imports.dirs` 下。只配一边的症状很典型，页面里能用、`server/api` 里报找不到，或者反过来——这个因果是我按"同时"二字推出来的。

不在这两个目录里的文件，用 `#shared` 别名手动导入，这个别名由 Nuxt 自动配置。

```ts [Importing From #shared]
// For files directly in the shared directory
import capitalize from '#shared/capitalize'

// For files in nested directories
import lower from '#shared/formatters/lower'

// For files nested in a folder within utils
import upper from '#shared/utils/formatters/upper'
```

这个别名确保了你整个应用里一致的导入，无论导入方文件在哪里。

`#shared` 你也见过两次，051 那张默认别名表里 `"#shared": "/<rootDir>/shared"`，063 那张边界表里它是两侧共用的引用入口。

落到选型上就这几条。通用工具函数两侧都要用、又不想写 import，放 `shared/utils/` 顶层；共享类型放 `shared/types/` 顶层；想按目录细分，比如 `shared/utils/formatters/upper.ts`，就写 `import upper from '#shared/utils/formatters/upper'`，或者配那两条 dirs。只想给一侧用的东西别放 `shared/`，回 `app/utils/` 或 `server/utils/` 去。

## 自查

- [ ] `shared/` 需要什么版本以上才可用？它自己那条 important 禁令是什么？
- [ ] 为什么它两边都不能导入？官方的理由是「两个包」的哪两个性质？
- [ ] 把服务端代码引进应用，官方列的三种后果里最危险的是哪一个？
- [ ] `shared/utils/formatters/upper.ts` 会被自动导入吗？两种解决办法分别是什么？
- [ ] 想让嵌套目录也自动导入，官方要求改哪两个配置？只改一个会怎样？
- [ ] `app/types/`、`server/types/`、`shared/types/` 各自被谁自动导入？

## 下一篇

067 讲 `modules/` 目录：本地模块只认哪两种文件形态、为什么应用侧文件必须放进 `runtime/app/` 才拿得到正确类型，以及 `nuxt/kit` 在本地模块里为什么不用额外安装。
