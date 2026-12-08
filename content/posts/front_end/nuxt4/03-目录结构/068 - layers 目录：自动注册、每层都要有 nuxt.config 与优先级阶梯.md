---
url: /posts/4e2ee21e7c1df5709b9d28b7d2cf73af/
title: 068 - layers 目录：自动注册、每层都要有 nuxt.config，优先级阶梯怎么排
date: 2026-12-07T09:00:00+08:00
updated: 2026-12-07T09:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1487058792275-0ad4aaf24ca7?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：layers/ 目录用来在你的应用里组织并自动注册本地 layer，这一层能装的东西几乎覆盖整个应用结构——nuxt.config.ts（会与主配置合并）、app.config.ts、app/components/、app/composables/、app/utils/、app/pages/、app/layouts/、app/middleware/、app/plugins/、server/、shared/，自动注册在 Nuxt v3.12.0+ 才可用、命名 layer 别名 #layers/[name] 指向每一层的 srcDir 则是 v3.16.0 引入。有一条 important 级别的硬要求：每个 layer 都必须有一个 nuxt.config.ts 文件才会被识别为有效 layer，即使它是空的。优先级阶梯从高到低是三条：你的项目文件永远最高、~~/layers 目录里自动扫描到的 layer 按字母序排（Z 的优先级高于 A）、写在 extends 配置里的 layer（第一项优先级高于第二项）；要控制顺序可以给目录加数字前缀（1.base/、2.features/、3.admin/），也可以不改目录名而把它们写进 extends，此时列出的第一项优先级最高，而任何没有在 extends 里列出的 layer 会保持自己的字母序扫描位置、排在 extends 里列出的那些 layer 之下。

categories:
  - 前端开发

tags:
  - nuxt4
  - layers
  - 优先级
  - extends
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜：`编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1487058792275-0ad4aaf24ca7?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="068 封面：layers" alt="屏幕上的彩色代码" style="max-width:100%;border-radius:8px;"/>

067 那张表里，layer 最容易被误解。它不是模块，是一个自带目录结构的半截应用。怎么注册、必须有什么文件、同名资源谁赢，规矩都跟模块不一样。

先说定位。`layers/` 目录用来组织并自动注册本地 layer，可复用的代码、组件、组合式函数与配置都往里放。你项目里 `layers/` 下的任何 layer 都会被自动注册。

在 `layers/` 里的每一个子目录都被当作一个独立的 layer。一个 layer 可以包含与标准 Nuxt 应用相同的结构。

版本上两条：自动注册要 Nuxt v3.12.0+，命名 layer 别名是 v3.16.0 才引入的。

所以 023 说 Node 22.x 或更新只是能装，layer 这套能力还得看 Nuxt 小版本。016 讲过版本支持期，用新特性前先确认你钉的版本。

适用场景帮你判断该不该用 layer：用领域驱动设计（DDD）组织大型代码库、做可复用的组件库或主题、跨项目共享配置预设、隔离后台管理面板或特性模块这类关注点。

还有一条 important：每个 layer 必须有一个 `nuxt.config.ts` 文件才会被识别为一个有效的 layer，即使它是空的。

这是我建了 `layers/base/` 但什么都没发生的第一顺位原因。空文件也算，但不能没有。

一份完整的 layer 结构长这样，两个 layer 各带一份配置。

```bash [Directory structure]
-| layers/
---| base/
-----| nuxt.config.ts
-----| app/
-------| components/
---------| BaseButton.vue
-------| composables/
---------| useBase.ts
-----| server/
-------| api/
---------| hello.ts
---| admin/
-----| nuxt.config.ts
-----| app/
-------| pages/
---------| admin.vue
-------| layouts/
---------| admin.vue
```

这份树里有个容易搞错的点。layer 内部用的是 `app/` 与 `server/` 这套标准结构，050 那张地图原样适用，不是 `runtime/app/`。067 那条 `runtime/app/` 硬要求是本地模块的规矩，layer 不吃这一套。

`admin` 这个 layer 同时提供了 `pages/admin.vue` 与 `layouts/admin.vue`，059 里 `appLayout: 'admin'` 那种后台共用一套壳的组织方式，靠 layer 就能装出来。

一层能装什么。每个 layer 可以包含，`nuxt.config.ts`，layer 专属配置，会与主配置合并，`app.config.ts`，响应式应用配置，055 讲过，`app/components/`，Vue 组件，自动导入，`app/composables/`，Vue 组合式函数，自动导入，`app/utils/`，工具函数，自动导入，`app/pages/`，应用页面，`app/layouts/`，应用布局，`app/middleware/`，路由中间件，`app/plugins/`，Nuxt 插件，`server/`，服务端路由、中间件与工具，`shared/`，应用与服务端之间的共享代码。

第一行那个会与主配置合并是 layer 与模块的实质区别之一，模块是执行一段逻辑，layer 是贡献一份配置加一批文件。合并细节，`app.config.ts` 的 layer 合并策略、数组用 Function Merger，055 讲过。

`#layers/[name]` 别名：指向每一层 `srcDir` 的命名 layer 别名会自动创建。你可以用 `#layers/[name]` 别名访问一个 layer。

```ts
// Access the base layer
import something from '#layers/base/path/to/file'

// Access the admin layer
import { useAdmin } from '#layers/admin/composables/useAdmin'
```

别名指向的是那一层的 `srcDir`，所以 `#layers/admin/composables/useAdmin` 对应的是 `layers/admin/app/composables/useAdmin.ts` 里 `srcDir` 之下的路径，051 讲过 `srcDir` 默认 `app`。

对照 065 的 `#server`、066 的 `#shared`，这三个别名都是绕开相对路径地狱的手段，而且都保证无论导入方在哪都能一致。

优先级阶梯。当多个 layer 定义了同一资源，组件、组合式函数、页面，谁优先级高谁赢。layer 按字母序排，靠后的字母优先级更高，Z 压过 A。

完整的阶梯从高到低是三级：你的项目文件永远最高；`~~/layers` 自动扫描到的 layer 按字母序，Z 高于 A；`extends` 配置里的 layer，第一项高于第二项。

同一个 `Button.vue` 出现在三处，看这个例子：

```bash [Directory structure]
layers/
  1.base/
    app/components/Button.vue    # Base button style
  2.theme/
    app/components/Button.vue    # Themed button (overrides base)
app/
  components/Button.vue          # Project button (overrides all layers)
```

如果只有那两个 layer，生效的是 `2.theme/Button.vue`，字母序更高。你的项目里要是有 `app/components/Button.vue`，它覆盖所有 layer。

项目文件永远赢，所以 layer 适合做成带默认值的基座，让更具体的 layer 逐步覆盖。

layer 的设计意图是被覆盖的层叠，不是必须生效的配置来源。你要覆盖它，在项目里写个同名文件就行，这条通道永远有效。

控制顺序有两条路。

最直接的是给目录加数字前缀。

```bash [Directory structure]
layers/
  1.base/        # Lowest priority
  2.features/    # Medium priority
  3.admin/       # Highest priority (among layers)
```

注意注释里那句 Highest priority (among layers)，字母序里靠后等于优先级高，所以 `3.` 最大、最优先。060、061 那两处编号只是控制执行顺序，layer 这里的数字直接对应优先级方向，我第一次用就在这儿搞反过。

不想改目录名，就写进 `extends`。在 `nuxt.config` 里把 `~~/layers` 下的 layer 引用进去，顺序由你定，第一项优先级最高。

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  extends: [
    '~~/layers/admin', // highest priority
    '~~/layers/features',
    '~~/layers/base', // lowest priority (among the listed layers)
  ],
})
```

两条路的方向是反的：目录前缀数字大优先，`extends` 列表第一项优先。

`~~/...`、`~/...` 两种别名和相对路径 `./layers/admin` 都受支持。但没被点名的 layer 不会跟着列表走，它们保持字母序的自动扫描位置，排在 `extends` 里列出的那些之下，这条最容易漏。

layer 不止能在本地。`extends` 也支持远端：

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  extends: [
    // Extend from a local layer
    '../base',
    // Extend from an installed npm package
    '@my-themes/awesome',
    // Extend from a git repository
    'github:my-themes/awesome#v1',
  ],
})
```

三种来源同一条数组，本地相对路径、已安装的 npm 包、git 仓库，带 `#v1` 这种 ref。

私有仓库要带认证，layer 也能顺手改别名。

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  extends: [
    // per layer configuration
    ['github:my-themes/private-awesome', { auth: process.env.GITHUB_TOKEN }],
  ],
})
```

note：如果没有指定分支，这会克隆 `main`。

layer 来源旁边的选项里还能覆盖它的别名：

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  extends: [
    [
      'github:my-themes/awesome',
      {
        meta: {
          name: 'my-awesome-theme',
        },
      },
    ],
  ],
})
```

这个 `meta.name` 决定的是 `#layers/[name]` 里那个名字，别名一节说的命名 layer 别名。

底层实现是 Nuxt 使用 unjs/c12 与 unjs/giget 来继承远端 layer。

021 里 create nuxt 拉模板用的也是 giget，远端内容抓取是同一套工具。

该用目录还是 `extends`，分界线在归属。`~~/layers` 放属于你项目的本地 layer，`extends` 放外部依赖：npm 包、远端仓库，或项目目录之外的 layer。

把前面的例子合起来核对一遍。如果你同时有 `~~/layers/custom`，优先级从高到低是：你的项目文件、`~~/layers/custom`、`../base`、`@my-themes/awesome`、`github:my-themes/awesome#v1`。

`custom` 没被 `extends` 点名，所以留在自动扫描那一级，反而排在了所有被点名的 extends 项之前；被点名的三项则在列表内部按顺序排。看着有点绕，其实就是那条规则在起作用。

## 自查

- [ ] 建了 `layers/base/app/components/` 但没有任何效果，那条 important 指向缺了什么？
- [ ] layer 内部为什么不用 `runtime/app/`（067 那条要求在这儿不适用）？
- [ ] 项目文件与 layer 同名组件，谁生效？
- [ ] 目录前缀法与 `extends` 列表法，「优先级高」分别对应数字大还是第一项？
- [ ] 你没在 `extends` 里点名的 `~~/layers` layer，位置会在哪里？
- [ ] `extends` 一个 git 仓库时不写分支，会克隆什么？

## 下一篇

069 讲 `test/` 目录：那份树里，只有 `test/nuxt` 与 `tests/nuxt` 会默认进入应用的类型上下文，而 `typescript.tsConfig.include` 里的路径基准是生成的 `.nuxt/tsconfig.json`，不是项目根。
