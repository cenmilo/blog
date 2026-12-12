---
url: /posts/c19761b30593a1493ea09aff3a8f5064/
title: 034 - nuxt dev 的全部开关：端口、HTTPS、调试与终端面板
date: 2026-10-23T10:00:00+08:00
updated: 2026-10-23T10:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：nuxt dev 命令提供项目定位、端口与主机、HTTPS、调试、性能剖析和终端界面等开关。端口和主机可由 NUXT_PORT、NITRO_PORT、PORT 与 NUXT_HOST、NITRO_HOST、HOST 设置。HTTPS 支持本地证书或自带证书。inspect 默认打开服务端调试端口 9229，CLI 进程使用下一个端口。交互式终端面板支持重启、打开浏览器、查看日志与请求追踪。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="034 封面 开发开关" alt="命令行参数与终端面板的示意" style="max-width:100%;border-radius:8px;"/>

## 命令形态与项目定位

我把 dev 命令页的选项表、HTTPS 段、调试段和环境变量表按用途重排了一次。唯一的位置参数是 `ROOTDIR`，默认当前目录。命令还会把 `process.env.NODE_ENV` 设为 `development`。

一组选项只负责找到项目并控制日志。`--cwd` 指定根目录，`--dotenv` 指定要加载的 `.env` 路径，可以重复传，靠后的文件优先。`--envName` 决定解析配置覆盖时使用哪个环境，开发服务器默认是 `development`。`--logLevel` 取 silent、info 或 verbose，`-e` 用来继承 Nuxt 图层。

这一组里，`--dotenv` 能叠多个文件，靠后的覆盖靠前的。它和环境变量一起决定 dev 命令实际读到哪套配置。

## 端口、主机与对外访问

`-p` 监听端口，默认顺序是 `NUXT_PORT`、`NITRO_PORT`、`PORT`，再往后才是配置里的开发端口。`-h` 监听主机，默认顺序是 `NUXT_HOST`、`NITRO_HOST`、`HOST`，再往后才是配置里的开发主机。

`--strictPort` 默认是关闭状态。端口不可用时，dev 命令默认另找端口，开启这个开关后会退出。`--takeover` 停掉本项目已经运行的 dev 服务器并在原位置启动。

对外访问有几条独立开关。`-o` 打开浏览器，`--open.url` 指定打开的路径或 URL，`--clipboard` 复制地址，`--qr` 打出二维码，`--public` 监听所有网络接口并允许任意主机连接，`--tunnel` 用 Cloudflare quick tunnel 暴露服务，`--publicURL` 设置二维码和剪贴板使用的公开地址。

## HTTPS 与本地证书

`--https` 启用 TLS。官方说明，装了 mkcert 时会生成本机可信证书，否则生成自签证书。请求按 HTTP/2 提供，WebSockets 和不兼容 HTTP/2 的客户端仍可用 HTTP/1.1。较旧的 Nitro 版本只提供 HTTP/1.1。

已有的证书可以通过子参数传入。

```sh
npx nuxt dev --https.cert ./cert.pem --https.key ./key.pem
```

还有 PKCS 格式、口令、自签有效期和生成域名等参数。`--https.pfx` 搭配 `--https.passphrase` 使用已有密钥库，`--https.validityDays` 控制生成证书的有效天数，`--https.domains` 指定生成证书用的域名。

这里有一条容易漏掉的后果。Node 不读取系统信任库，从 Node 发起、访问这类本地证书的请求不会自动信任它。官方给出的办法是把签发证书的 CA 放进 `NODE_EXTRA_CA_CERTS`。

## 调试与终端面板

`--inspect` 打开 Node 检查器，默认地址和端口是回环地址上的 9229，对应服务端代码，包括服务端路由、中间件和服务端渲染。`nuxt.config`、模块和构建钩子跑在 CLI 进程里，检查器在下一个端口，默认是 9230。

要调试加载阶段的代码，用 `--inspect-brk`。

```sh
npx nuxt dev --inspect-brk
```

CLI 进程会等调试器连上再加载 Nuxt。`--profile` 在进程退出时写出 V8 CPU profile，文件是 `nuxt-dev.cpuprofile`。`--profile=verbose` 还会在控制台打印完整报告。构建耗时那几份报告从 Nuxt v4.4 起才有。

终端面板由 `--tui` 控制，默认开启。它会固定显示服务 URL、启动进度、状态和快捷键，日志折叠在上方。`--no-tui` 改成纯日志输出。CI、输出被重定向、挂着调试器或终端太小时，也会退回纯日志。官方建议在共用终端的并行运行器里显式用 `--no-tui` 或 `NUXT_TUI=plain`。

环境变量也能代替开关。`NUXT_PORT`、`NITRO_PORT`、`PORT` 管端口，`NUXT_HOST`、`NITRO_HOST`、`HOST` 管主机，`NUXT_TUI` 控制面板，`NUXT_TERM_THEME` 设明暗主题，`NUXT_IGNORE_LOCK` 忽略已有服务器，`NUXT_IGNORE_UPDATE_CHECK` 关掉版本检查。

## 自查

- [ ] 端口与主机开关取自 dev 命令页
- [ ] HTTPS 与证书说明取自 dev 命令页
- [ ] 检查器端口与加载阶段说明取自 dev 命令页
- [ ] 性能分析文件说明取自 dev 命令页
- [ ] 终端面板与退化条件取自 dev 命令页
- [ ] 环境变量清单取自 dev 命令页

## 下一篇

035 - nuxt prepare 与 nuxt typecheck：让类型先就绪

## 本文依据

- https://nuxt.com/docs/4.x/api/commands/dev
- https://nuxt.com/docs/4.x/getting-started/installation
- https://nodejs.org/en/download
