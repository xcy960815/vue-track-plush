# vue-track-plush AI 协作入口

本文件是后续 AI 进入本仓库时的薄入口与规则索引。长期有效的执行规则与稳定知识放在 `.agents/`；`docs/` 是对外发布的 **VitePress 双语文档站**（英文 `/` 与中文 `/zh-CN/`，且是 pnpm workspace 独立子包），不是临时草稿目录。

## 先读什么

开始实现或排障前，按任务影响范围建立上下文：

1. 涉及项目结构、模块职责、姊妹仓关联、workspace 文档站或发布边界时，读 [project-overview.md](.agents/core/project-overview.md)。
2. 判断改动是否可以直接执行或必须先确认、以及代码精简要求时，读 [decision-gates.md](.agents/core/decision-gates.md)。
3. 运行命令前核对 `package.json`（以及 `docs/package.json`）的真实 `scripts`，按 [verification.md](.agents/core/verification.md) 选择最小充分验证。
4. 涉及 Git 提交、分支（尤其注意当前维护分支 `3.0.0` 与默认分支 `master` 的区别）、合并或推送时，读 [git-contribution-hygiene.md](.agents/standards/git-contribution-hygiene.md)。
5. 涉及公开 API 或指令行为时，同步对照 `README.md`、`README.zh-CN.md` 与 `docs/` 对应页面。

## 规则索引

- [project-overview.md](.agents/core/project-overview.md)：项目定位、目录职责、姊妹仓、`plugin/` 调用链、VitePress workspace 文档站与发布边界。
- [decision-gates.md](.agents/core/decision-gates.md)：可直接执行与需确认的边界、规则沉淀模板、精简优先与极简代码洁癖规则。
- [verification.md](.agents/core/verification.md)：真实脚本清单与按风险分级的最小充分验证要求。
- [git-contribution-hygiene.md](.agents/standards/git-contribution-hygiene.md)：固定提交身份、默认分支 `master` 与维护分支 `3.0.0`、Merge commit 合并规则、AI 尾注禁令与推送回退通道。

## 项目事实

- 本项目是 Vue 2.7 自定义指令埋点插件，通过 `v-track:click|browse|exposure` 与手动 API（`clickEvent`、`browseEvent`、`exposureEvent`）上报点击、浏览和曝光事件；对等依赖为 `vue@^2.7.0`，运行时依赖 `intersection-observer@^0.11.0`。
- 姊妹仓库（Vue 3 版）：本机路径 `/Users/opera/Documents/my-repositories/vue3-track-plush`。调整公共配置字段、曝光队列或上报语义时可对照两边差异。
- 内置请求层采用 XHR（支持自定义 `transport` 与 `debug: true`）；曝光队列默认持久化到 `localStorage`（默认键名 `'cacheTrackData'`）。
- 当前本地维护分支为 `3.0.0`，仓库默认分支为 `master`；未获明确指令禁止随意切换分支。
- `pnpm-workspace.yaml` 包含 `.` 与 `docs`：`docs/` 拥有独立的 `docs/package.json`（使用 Vue 3.5 + VitePress 1.6），构建文档时会先将根目录 Demo 打包到 `docs/public/demo`。
- 自动化发布位于 `.github/workflows/npm-publish.yml`（监听 `v*` tag，使用 GitHub secret `NPM_PUBLISH_TOKEN_VUE_TRACK_PLUSH` 执行 `npm publish --access public`）；文档部署位于 `.github/workflows/deploy-docs.yml`（监听 `master` 分支）。

## 默认工作方式

1. 先确认需求属于哪个功能域（指令生命周期、载荷构建、曝光队列与 Storage、XHR 传输、手动上报、类型定义、Demo 或文档站）及用户可见行为。
2. 查找真实入口文件（`plugin/index.ts` → `plugin/{click,browse,exposure}.ts` / `plugin/core/*`），不只凭文件名猜测。
3. 核对上下游边界：插件配置与指令参数优先级、旧别名（`queue`、`exposure`、`maxNum`、`track-params`）、`ignoreField` 过滤列表、UMD 自动安装行为（检测到 `window.Vue` 时自动 `install`）、以及文档/类型声明是否受影响。
4. 新增函数或工具前，先用 `rg` 查重，优先复用 `plugin/utils.ts` 与 `plugin/core/` 已有实现。
5. 对照 `.agents/core/decision-gates.md` 判断是否需要先提示用户确认。
6. 保持现有分层：指令监听在 `plugin/{click,browse,exposure}.ts`，队列/存储/载荷/传输在 `plugin/core/`，公共参数解析在 `plugin/utils.ts`。
7. 做最小必要修改，不顺手重构无关模块。
8. 按 `.agents/core/verification.md` 执行最小充分验证（`pnpm lint` 等），并说明未验证项。
9. 未获用户明确授权不提交、不推送、不合并或改写历史；提交和推送遵守 `.agents/standards/git-contribution-hygiene.md`。

## 代码取舍

- **防过度防御**：几乎不会发生的边界或并发问题，先讲清概率并经用户确认后再加，严禁为“理论上更稳”私自膨胀代码。
- **入口单次校验**：外部数据（插件配置 `TrackPlushConfig`、指令 `binding.value`、`localStorage` 读取数据）只在边界校验一次，内部靠类型系统流转，禁止层层重复判断。
- **拒绝提前抽象**：单次使用的逻辑就近内联（至少 2 个长期真实调用方或隔离明确复杂性才抽公共模块），禁止无边界价值的换名/透传包装。
- **控制复杂度**：非必要不用 `try/catch`（禁止 `throw` + 紧邻 `catch` 当局部控制流），能单函数清晰搞定的别硬拆；语义不同路径保持分开，不硬合带开关的函数。
- **严格类型与减法优先**：TS/JS 新代码禁写 `any`（外部/错误边界收窄后消费）；改完默认追求相关代码变少，变多时必须是新的真实业务行为。

## 不要碰的内容

默认不要手工编辑以下生成物、依赖或缓存目录：

- `node_modules/`
- `docs/node_modules/`
- `dist/`
- `demo-dist/`
- `temp/`
- `docs/public/demo/`
- `docs/.vitepress/cache/`
- `docs/.vitepress/dist/`
- `.pnpm-store/`

`types/vue-track-plush.d.ts` 由 `pnpm build:plugin:types` 生成，仅在有意执行构建更新发布类型声明时变更。严禁在仓库文件、文档或提交说明中写入任何明文密钥或 Token（如 `NPM_PUBLISH_TOKEN_VUE_TRACK_PLUSH` 的值）。

## 交付要求

每次交付至少说明：

- 改了什么。
- 为什么这么改。
- 做了哪些验证。
- 没有验证什么或还依赖哪些外部环境。
