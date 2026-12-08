---
url: /posts/423ccc41a05d53dd02945bf7909e000b/
title: 065 - server 地图：api、routes、middleware、plugins、utils、types
date: 2026-12-04T09:00:00+08:00
updated: 2026-12-04T09:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：server/ 目录用来给你的应用注册 API 与服务端处理器，Nuxt 会自动扫描这些目录里的文件并以 HMR 支持注册，官方给的树把三件事一次说清：server/api/hello.ts 对应 /api/hello、server/routes/bonjour.ts 对应 /bonjour、server/middleware/log.ts 记录所有请求。每个文件应导出一个用 defineEventHandler() 或它的别名 eventHandler() 定义的默认函数，处理器可以直接返回 JSON 数据、一个 Promise，或用 event.node.res.end() 发送响应。这一节有一条 important 级别的边界：不要在你的服务端路由或工具函数里导入 Vue 应用侧代码（组件、组合式函数或其它 app-only 工具），也不要在应用里导入服务端专用代码。另外三条规则各管一个子目录：api 里的文件路径会自动加 /api 前缀而 routes 不加，服务端中间件会在任何其它服务端路由之前对每个请求运行但官方要求它不应返回任何东西（也不关闭或响应请求）、只能检查或扩展请求上下文或抛出错误，server/plugins 里的文件被注册为 Nitro 插件以便扩展运行时行为并挂钩生命周期事件。v4.3 起还有 #server 别名可以从 server/ 内任意位置导入，但官方明确它只能在 server/ 目录内使用，在客户端代码里从 #server 导入会导致一个错误。

categories:
  - 前端开发

tags:
  - nuxt4
  - 服务端
  - nitro
  - h3
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="065 封面：服务端" alt="团队协作的开发工作台" style="max-width:100%;border-radius:8px;"/>

063 说过，`server/` 里只有 `server/utils` 会被自动导入。这个目录确实自成一体，规矩跟应用侧那几个目录不一样，一个一个看。

`server/` 目录用来给你的应用注册 API 与服务端处理器。Nuxt 会自动扫描这些目录里的文件并注册，带 HMR 支持，改了立刻生效。

树里三个文件，路径到 URL 的映射直接写在注释里：

```bash [Directory Structure]
-| server/
---| api/
-----| hello.ts      # /api/hello
---| routes/
-----| bonjour.ts    # /bonjour
---| middleware/
-----| log.ts        # log all requests
```

处理器的写法有个固定格式：每个文件导出一个默认函数，用 `defineEventHandler()` 定义，`eventHandler()` 是它的别名。函数体可以直接返回 JSON 数据，可以返回 `Promise`，也可以用 `event.node.res.end()` 自己发响应。

```ts [server/api/hello.ts]
export default defineEventHandler((event) => {
  return {
    hello: 'world',
  }
})
```

现在页面和组件里就能通用地（universally）调这个 API 了。

```vue [app/pages/index.vue]
<script setup lang="ts">
const { data } = await useFetch('/api/hello')
</script>

<template>
  <pre>{{ data }}</pre>
</template>
```

028 讲取数时我借了 `/api/count` 这种路径，当时接口还没出处。到这儿就齐了——`server/api/hello.ts` 返回对象，`useFetch('/api/hello')` 拿到数据，前后台对上了。

接下来是条硬边界：不要在服务端路由或工具函数里导入 Vue 应用侧代码，组件、组合式函数、其它 app-only 工具都不行；反过来，应用里也不要导入服务端专用代码。

为什么不行，解释写在 shared 页的 Why You Cannot Mix Vue and Nitro Code 一节里，066 讲。

这条与 063 那条 important 是一件事的两面：063 说的是自动导入只认 `server/utils`，这里说的是导入方向——两侧谁都不许把对面的代码拉进来。

要两侧共用，位置是 `shared/`，066 讲。

`api/` 和 `routes/` 只差一个前缀：`~~/server/api` 里的文件路径自动带上 `/api`；想不要这个前缀，就把文件放进 `~~/server/routes`。

```ts [server/routes/hello.ts]
export default defineEventHandler(() => 'Hello World!')
```

上例为准，`/hello` 路由可以在 http://localhost:3000/hello 访问到。

选哪个就看你要不要 `/api` 命名空间。要，放 `api/`；要自定义根路径，比如官方举的动态 `/sitemap.xml`，050 那张表里写的也是它，就放 `routes/`。

不过有一条限制得知道：目前服务端路由并不支持像页面那样完整的动态路由功能。

我照 058 那套方括号语法写过服务端路由，行为对不上，官方这句话就是解释——页面那套动态段规则在这里不整套适用。支持到什么程度，这一节没给清单。

`middleware/`，跑在所有请求之前，但不许返回东西。Nuxt 会自动读取 `~~/server/middleware` 里的文件创建服务端中间件，它会在任何其它服务端路由之前、对每一个请求运行，用来添加或检查请求头、记录请求，或扩展事件 request 对象。

有条禁令要注意：中间件处理器不应返回任何东西，也不关闭或响应请求，只做检查或扩展请求上下文，最多抛出一个错误。

一个记录请求，一个扩展上下文：

```ts [server/middleware/log.ts]
export default defineEventHandler((event) => {
  console.log('New request: ' + getRequestURL(event))
})
```

```ts [server/middleware/auth.ts]
export default defineEventHandler((event) => {
  event.context.auth = { user: 123 }
})
```

第二个例子是关键：往 `event.context` 上挂东西，后面的处理器再读它。服务端中间件就是这样把信息传给路由的。

注意它跟 060 讲的路由中间件是两套东西，名字像而已。这里在每个请求上跑、不许返回值；那里在导航到某个路由之前跑，靠返回值控制重定向与取消。

`plugins/`，注册的是 Nitro 插件。Nuxt 会自动读取 `~~/server/plugins` 里的文件并注册，用来扩展 Nitro 的运行时行为、挂钩生命周期事件。

```ts [server/plugins/nitroPlugin.ts]
export default defineNitroPlugin((nitroApp) => {
  console.log('Nitro plugin', nitroApp)
})
```

027 那个改 HTML 的 `render:html` 插件就是这儿的用法，当时给的文件路径也是 `server/plugins/extend-html.ts`。两边对照记：`app/plugins/` 注册成 Nuxt 插件、用 `defineNuxtPlugin`、时机是 Vue 应用创建时；`server/plugins/` 注册成 Nitro 插件、用 `defineNitroPlugin`、时机是 Nuxt 服务器创建时。

061 那整页规则，顺序编号、`parallel`、对象式静态分析，不适用于这里，那是应用侧插件的机制。

`utils/`，服务端路由由 h3 驱动，它已经带了一批顺手的助手，自己的助手加在 `~~/server/utils` 里。比如定义一个包住原处理器的工具，在返回最终响应之前做点额外的事。

这种包一层、前后都能插手的写法，服务端做日志、鉴权这类横切逻辑时用得上：

```ts [server/utils/handler.ts]
export const defineWrappedResponseHandler = <T extends EventHandlerRequest, D> (
  handler: EventHandler<T, D>,
): EventHandler<T, D> =>
  defineEventHandler<T>(async (event) => {
    try {
      // do something before the route handler
      const response = await handler(event)
      // do something after the route handler
      return { response }
    } catch (err) {
      // Error handling
      return { err }
    }
  })
```

```ts [server/api/hello.get.ts]
export default defineWrappedResponseHandler(event => 'hello world')
```

第二个文件名是 `hello.get.ts`，这个 `.get` 后缀不是装饰，后面马上讲。

`types/`，只服务端可见，而且只扫这一层。放在 `~~/server/types/` 里的类型只在服务端上下文里被自动导入，服务端路由、中间件、插件与工具函数里引用它们无需 import。同样要在 Vue 应用里用的类型，就属于 `shared/types/`。

```ts [server/types/todo.ts]
export interface Todo {
  id: string
  title: string
  completed: boolean
}
```

```ts [server/api/todos.get.ts]
export default defineEventHandler((): Todo[] => {
  return []
})
```

只有直接位于 `server/types/` 里的文件会被扫描，嵌套子目录里的文件不会被自动导入，这与 `shared/types/` 的工作方式一致。

只扫顶层这条，跟 063 的 `composables/nested/utils.ts` 不被扫描是同一族规则，`shared/types/` 也一样。而 `server/plugins/`、`server/api/` 那些是递归生成路由的。扫类型和建路由是两套逻辑，别混。

`#server` 别名是 v4.3 加的：你可以从 `server/` 目录内的任何位置导入文件，无论导入方文件在哪里。

```ts [server/api/users/[id]/profile.ts]
// Instead of relative paths like this:
// import { formatUser } from '../../../utils/formatUser'

// Use the #server alias:
import { formatUser } from '#server/utils/formatUser'
```

这个别名确保了你服务端代码里一致的导入，在深层嵌套的路由处理器里尤其有用。

限制也在这：`#server` 只能在 `server/` 目录内使用，客户端代码里这么导入会直接报错。

051 的默认别名表里 `#server` 就指向 `<rootDir>/server`，加上客户端报错这条限制，你会发现它跟开头那条 important 是一件事——导入路径层面把两侧隔开。

文件名后缀是真生效的。处理文件名可以用 `.get`、`.post`、`.put`、`.delete` 作后缀，匹配请求的 HTTP 方法。

```ts [server/api/test.get.ts]
export default defineEventHandler(() => 'Test get handler')
```

```ts [server/api/test.post.ts]
export default defineEventHandler(() => 'Test post handler')
```

上例为准，用 GET 方法取 `/test`，返回 `Test get handler`，用 POST，返回 `Test post handler`，任何其它方法，返回 405 错误。

也可以在目录里使用 `index.[method].ts` 来换一种组织方式，这对创建 API 命名空间很有用。

比如 `server/api/foo/index.get.ts` 是 `api/foo` 的 GET，`index.post.ts` 是 POST，`server/api/foo/bar.get.ts` 是 `api/foo/bar` 的 GET。

方法还跟 body 有关系。文件名写 `submit.post.ts`，就是为了匹配能收请求体的 `POST`；在 GET 请求里调 `readBody`，会直接抛 `405 Method Not Allowed`。

动态段在 `api/` 里怎么写。服务端路由可以在文件名里使用方括号内的动态参数，例如 `/api/hello/[name].ts`，并通过 `event.context.params` 访问。

```ts [server/api/hello/[name].ts]
export default defineEventHandler((event) => {
  const name = getRouterParam(event, 'name')

  return `Hello, ${name}!`
})
```

现在你可以通用地调用 `/api/hello/nuxt` 这个 API 并得到 `Hello, nuxt!`。

还有个 tip 值得记：改用 `getValidatedRouterParams` 配 Zod 或 Valibot 这类 schema 校验器，运行时与类型安全一起拿到。query 与 body 有同样的配套，`getValidatedQuery`、`readValidatedBody`。

catch-all 在这里的写法跟页面略有不同：

```ts [server/api/foo/[...].ts]
export default defineEventHandler((event) => {
  // event.context.path to get the route path: '/api/foo/bar/baz'
  // event.context.params._ to get the route segment: 'bar/baz'
  return `Default foo handler`
})
```

用 `~~/server/api/foo/[...slug].ts` 给这个 catch-all 路由起一个名字，并通过 `event.context.params.slug` 访问它。

`[...]` 与 `[...slug]` 的差别就在参数名，匿名段落在 `event.context.params._` 上，命名了就用 `params.slug` 读。

## 自查

- [ ] `server/routes/hello.ts` 与 `server/api/hello.ts` 分别对应哪个 URL？
- [ ] 服务端中间件为什么不能返回值？它靠什么把信息交给后面的处理器？
- [ ] `server/plugins/` 与 `app/plugins/` 各注册成什么、用哪个宏？
- [ ] `server/types/nested/x.ts` 会被自动导入吗？想在 Vue 应用里也用到某类型该放哪？
- [ ] 在页面组件里 `import ... from '#server/...'` 会发生什么？
- [ ] `test.get.ts` 加 `test.post.ts` 之外用 DELETE 请求会拿到什么状态码？
- [ ] 服务端路由的动态段比页面那套弱在哪？官方原话怎么说？

## 下一篇

066 讲 `shared/`：官方给的那个「为什么不能混用 Vue 与 Nitro 代码」的解释就在这里，而它同时也是 065 那条 important 禁令的原因。
