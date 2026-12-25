# 项目概览与文档归属

## 项目定位

`vue-track-plush` 是面向 Vue 2.7 的埋点统计插件，提供 `v-track` 自定义指令与手动上报函数，支持点击（`click`）、浏览（`browse`）和曝光（`exposure`）三类事件，以及多事件组合语法（如 `v-track:click|exposure`）。

- 包名：`vue-track-plush`（MIT，对等依赖 `vue@^2.7.0`，运行时依赖 `intersection-observer@^0.11.0`）
- 入口文件：`plugin/index.ts`（默认导出 `{ install }`，具名导出 `clickEvent`、`browseEvent`、`exposureEvent` 及相关类型；若存在 `window.Vue` 会自动安装）
- 姊妹仓库（Vue 3 版）：`/Users/opera/Documents/my-repositories/vue3-track-plush`
- 文档站：`https://xcy960815.github.io/vue-track-plush/`

## 目录职责与调用链

```text
plugin/
├── index.ts                # 插件 install 入口、ignoreField 过滤、UMD 自动安装与手动上报 API
├── type.ts                 # 对外配置、事件载荷、请求配置与 Vue 2 指令扩展类型
├── click.ts                # 点击指令绑定
├── browse.ts               # 浏览指令绑定
├── exposure.ts             # IntersectionObserver 曝光指令绑定
├── fetch.ts                # XHR 请求底层封装
├── utils.ts                # 参数归一化、序列化与指令参数解析
└── core/
    ├── tracker.ts          # Tracker 核心编排
    ├── payload.ts          # 上报载荷装配
    ├── queue.ts            # 曝光批量队列与自动 flush
    ├── storage.ts          # localStorage 持久化读写
    └── transport.ts        # 内置 XHR 与自定义 transport 调度

src/                        # 本地 Vite + Vue 2.7 Demo 应用
docs/                       # 对外发布的 VitePress 双语文档站（pnpm workspace 独立子包，非临时材料目录）
types/                      # 构建生成的包级类型声明（vue-track-plush.d.ts）
.github/workflows/          # deploy-docs.yml（GitHub Pages）与 npm-publish.yml（Token 发布）
```

## 关键事实与兼容性边界

- **传输层**：默认使用 XHR（支持 `timeout`、`withCredentials`、`headers`、`retry`、`retryDelay`），可传入自定义 `transport` 替换。
- **曝光队列与旧别名**：默认 `exposureQueueStorageKey` 为 `'cacheTrackData'`；`queue.*`、`exposure.*`、`maxNum` 与 `track-params` 为既有兼容入口，移除或修改前须先确认。
- **UMD 全局约定**：`vite.plugin.config.ts` 中 `external: ['vue']`、`globals: { vue: 'Vue' }`，全局名为 `VueTrackPlush`，且检测到 `window.Vue` 时会自动调用 `install`。
- **pnpm workspace 与文档站**：`pnpm-workspace.yaml` 包含 `.` 与 `docs`。根目录使用 Vue 2.7，`docs/package.json` 独立使用 Vue 3.5 + VitePress 1.6，`pnpm docs:build` 会先执行 `docs:prepare-demo` 构建 Demo 至 `docs/public/demo`。
- **测试现状**：本仓库当前**未配置**自动化单元测试框架（无 Vitest / Jest），也未定义 `typecheck` 脚本。
- **分支事实**：默认分支为 `master`，当前活跃维护分支为 `3.0.0`。

## 文档归属规则

本项目将文档分为两类：

- **`.agents/`**：长期有效、指导 AI 与维护者实现、排障、review 的执行规则与稳定架构边界（结论优先，不堆过程记录）。
- **`docs/`**：对外发布的 **VitePress 双语文档站**（英文 `docs/index.md`、`docs/guide/`；中文 `docs/zh-CN/`；配置在 `docs/.vitepress/config.mts`），通过 `.github/workflows/deploy-docs.yml`（监听 `master` 分支）部署至 GitHub Pages。`docs/` 是正式产品文档资产，**绝不能当作临时草稿或归档目录清理**。

维护规则：

1. 长期协作约束、验证要求、模块边界写入 `.agents/`。
2. 公开配置、指令语法或行为变化时，同步更新 `docs/`（中英文）与 `README.md` / `README.zh-CN.md`。
3. 不要把临时排障草稿或一次性过程笔记提交到 `docs/`。
