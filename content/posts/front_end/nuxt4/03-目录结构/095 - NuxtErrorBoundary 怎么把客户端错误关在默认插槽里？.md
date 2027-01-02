---
url: /posts/9d4a6b1e3f827c50a9e1d3b7f6c20584/
title: 095 - NuxtErrorBoundary 怎么把客户端错误关在默认插槽里？
date: 2027-01-02T10:00:00+08:00
updated: 2027-01-02T10:00:00+08:00
author: cmdragon

cover: https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1600&q=80&fm=jpg

summary:
  摘要：页面某块组件报错就把整站换成全屏错误页，有时候不值当。NuxtErrorBoundary 用 Vue 的 onErrorCaptured 把默认插槽里的错误接住，不让它往上传，改渲染 error 插槽，页面别处照常显示。error 插槽能拿到 error 和 clearBoundaryError，点后者重新渲染默认插槽。自动导入的 clearError 清的是全局错误，别混。retryOnClient 管服务端报错后客户端重试，ssrErrorBoundary 决定要不要在服务端也拦。showError、路由中间件和 useFetch 的失败它管不着。

categories:
  - 前端开发

tags:
  - nuxt4
  - NuxtErrorBoundary
  - 错误处理
  - 目录结构

---

<img src="https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg" title="cmdragon_cn.png" alt="cmdragon_cn.png"/>


扫描[二维码](https://api2.cmdragon.cn/upload/cmder/20250304_012821924.jpg)关注或者微信搜一搜 `编程智域 前端至全栈交流与成长`

<img src="https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="095 封面 NuxtErrorBoundary 局部错误边界" alt="屏幕上的代码" style="max-width:100%;border-radius:8px;"/>

页面里某一块组件抛了错，整个站点就换成一整页错误界面，有时候代价太大。`<NuxtErrorBoundary>` 把这类错拦在它自己的默认插槽里，页面别的地方照常显示，只有出问题的那一块换成 `#error` 插槽的内容。

底层用的是 Vue 的 `onErrorCaptured`。默认插槽渲染时抛错，被它接住，不再往上冒，也就不会触发顶层那张全屏错误页。它是局部的，只管自己包住的内容。

`#error` 插槽能拿到两个东西，`error` 和 `clearBoundaryError`。

```vue
<template>
  <NuxtErrorBoundary @error="logSomeError">
    <UserCard />
    <template #error="{ error, clearBoundaryError }">
      <p>这块没加载出来 {{ error }}</p>
      <button @click="clearBoundaryError">重试</button>
    </template>
  </NuxtErrorBoundary>
</template>
```

点 `clearBoundaryError` 会让默认插槽重新渲染。前提是先把导致报错的原因解决掉，不然重新渲染一遍还会抛错，`#error` 会再出来一次。这里有个容易踩的坑，自动导入的 `clearError` 清的是全局错误，跟这个边界没关系；插槽里早年那个 `clearError` 是 `clearBoundaryError` 的废弃别名，要显式解构 `clearBoundaryError` 才调得对。

`@error` 事件在默认插槽抛错时触发，适合记日志。如果这个错是服务器渲染阶段接住的，事件只在服务端触发一次。

服务端要不要也拦，由 `experimental.ssrErrorBoundary` 决定，`future.compatibilityVersion` 设成 5 时会打开。关着的时候这个边界只管客户端错误。打开后服务端抛错也会走 `#error`，返回的 HTML 状态码是 200，错误内容直接进 HTML，再传给客户端水合到同一状态。生产环境里，非 HTTP 的服务端错误到 `#error` 会变成笼统的 500，`message` 和 `data` 不会发给浏览器；用 `createError` 造的 HTTP 错误则保留 `status`、`message` 和 `data`。

还有个属性 `retryOnClient`，默认 `false`，专门对付只在服务端挂掉的组件，比如渲染时直接摸了 `window`。配上 `<NuxtErrorBoundary retry-on-client>`，HTML 里先给 `#error` 顶着，浏览器挂载后再换成真正内容；要是客户端也抛错，`#error` 会带着客户端的错误再出来。

有几类错误它接不住。直接调 `showError`、路由中间件或导航里抛的错（比如没匹配到路由的 404），还有 `useFetch` 和 `useAsyncData` 的失败，这些都绕开了组件树，前两个会直接进全屏错误页，后两个是把失败塞进 `error` 里返回，压根没抛。另外跳到别的路由时，边界里的错误会自动清掉。

我的用法是只给页面上不太可控的那一小块套一层，比如第三方组件或依赖外部接口显示的区块，不整页套，出事时损失范围小一些，`#error` 里放个重试按钮绑 `clearBoundaryError`。这几个属性和插槽参数想挨个试一遍，我常开 https://tools.cmdragon.cn/zh 查点零碎细节，顺手放在这儿。

自查可以过这几句。

- [ ] `<NuxtErrorBoundary>` 底层靠什么接住错误，它拦在哪一层？
- [ ] `#error` 插槽能拿到哪两个参数，`clearBoundaryError` 点了之后会发生什么？
- [ ] 自动导入的 `clearError` 和 `clearBoundaryError` 差在哪？
- [ ] `retryOnClient` 解决的是什么问题，服务端捕获又由哪个配置开关控制？
- [ ] 哪几类错误这个边界接不住，为什么？

下一篇看 `<NuxtLink>` 怎么跳页面，以及它跟普通 a 标签差在哪。

这篇依据的官方页面放在下面。

- https://nuxt.com/docs/4.x/api/components/nuxt-error-boundary
- https://nuxt.com/docs/4.x/getting-started/error-handling

相关站点也放在下面。

- [CMDragon 在线工具](https://tools.cmdragon.cn/)
- [CMDragon 博客](https://blog.cmdragon.cn/)
- [LinkNest 资料收藏](https://linknest.cmdragon.cn/)
- [魔方简历](https://magic-resume.cmdragon.cn/)
