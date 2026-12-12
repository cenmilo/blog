---
url: /posts/d2815035343ec26180b69770b0a9e1dc/
title: 032 - 用 Dev Container 固定开发环境：两个文件与三种打开方式
date: 2026-10-22T11:00:00+08:00
updated: 2026-10-22T11:00:00+08:00
author: cmdragon
cover: https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg
summary:
  摘要：Nuxt 官方开发容器示例在项目根放两个文件，devcontainer.json 与 Dockerfile。配置用 Node LTS 镜像，通过 corepack 启用 pnpm，转发 3000 端口，把 node_modules 挂成卷，并在容器启动后执行命令。containers.dev 说明 devcontainer.json 用 build.dockerfile 指定 Dockerfile，forwardPorts 转发端口，portsAttributes 设置端口标签和自动转发行为，postStartCommand 在每次启动后运行。已有配置的项目可用 VS Code 提示、命令面板或 Dev Containers CLI 打开。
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

<img src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1600&q=80&fm=jpg" title="032 封面 开发容器" alt="容器内开发环境的层级示意" style="max-width:100%;border-radius:8px;"/>

## 两个文件放在哪里

Nuxt 安装页在启动开发服务器后给了一条提示，想让多台机器保持一致，可以考虑 dev container。官方开发容器页把落地动作写成在项目根目录建 `.devcontainer/` 文件夹，里面放两个文件。

第一份是 `devcontainer.json`。

```json
{
  "name": "nuxt-devcontainer",
  "build": {
    "dockerfile": "Dockerfile",
    "context": "../"
  },
  "forwardPorts": [3000],
  "portsAttributes": {
    "3000": {
      "label": "Application",
      "onAutoForward": "openPreview"
    }
  },
  "mounts": [
    "type=volume,target=${containerWorkspaceFolder}/node_modules"
  ],
  "postStartCommand": "pnpm install && pnpm dev:prepare"
}
```

containers.dev 的元数据参考说明，`build.dockerfile` 在使用 Dockerfile 时必填，路径相对 `devcontainer.json`。`build.context` 默认是当前目录，写成上级目录时可以引用兄弟目录。`forwardPorts` 用于始终转发端口，`portsAttributes` 给端口设置标签和自动转发行为，`onAutoForward` 的 `openPreview` 会在支持的工具里打开嵌入式预览。

`postStartCommand` 在容器每次成功启动后运行，`mounts` 接受与 Docker CLI 挂载参数相同的值。Nuxt 示例把 `node_modules` 挂成卷，官方说明这样能避免容器重启后重新安装依赖。

第二份是 `Dockerfile`。

```dockerfile
FROM node:lts

WORKDIR /app

RUN npm i -g corepack && corepack enable

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml  ./
RUN pnpm install --frozen-lockfile

COPY . .
```

这份示例用 Node LTS 镜像，通过 corepack 打开 pnpm，先拷清单文件并按锁文件安装，再拷其余源码。Nuxt 官方还说明，换包管理器时要替换 `corepack enable` 那一行，并同步改 `postStartCommand`。

## 前置条件

开发容器页列的前置条件只有两项，装了 Dev Containers 扩展的 VS Code，加上 Docker Desktop 或 Docker Engine。containers.dev 把开发容器定义成一种开放规范，允许把容器当作完整开发环境，也能用于持续集成和测试。

这两项属于容器工具链，Nuxt 项目本身只要提供配置。安装页也说，用 Docker 或想统一环境时才需要考虑这一步。

## 三种打开方式

项目已有配置时，官方分了三种场景。

VS Code 会在右下角提示 Reopen in Dev Containers，点它就能构建并打开项目。提示被关掉时，可以打开命令面板，搜索 Dev Containers 命令里的 Reopen in Container，再选中它。

面向高级用户和 CI 的是命令行工具。

```sh
npm install -g @devcontainers/cli
devcontainer up --workspace-folder .
devcontainer build
```

官方在这组命令里专门标注，改完 `.devcontainer` 之后要运行 `devcontainer build`。配置文件不会在容器已经运行时自动重建。

容器起来后，官方给的下一步是运行 `pnpm dev`，应用仍可在 `http://localhost:3000` 打开。端口 3000 已经写在 `forwardPorts` 里，所以预览面板能直接看到它。

## 自查

- [ ] 两个文件与目录位置取自 Nuxt 开发容器页
- [ ] Dockerfile 内容取自 Nuxt 开发容器页
- [ ] 配置字段含义取自 containers.dev 元数据参考
- [ ] 前置条件取自 Nuxt 开发容器页
- [ ] 三种打开方式取自 Nuxt 开发容器页
- [ ] 容器内的启动命令与地址取自 Nuxt 开发容器页

## 下一篇

033 - 第一个项目的验收清单：端口、首屏、报错去哪看

## 本文依据

- https://nuxt.com/docs/4.x/guide/best-practices/devcontainers
- https://nuxt.com/docs/4.x/getting-started/installation
- https://containers.dev/
- https://containers.dev/implementors/json_reference/
