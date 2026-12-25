# 决策门槛

本文件是横切规则，适用于 bug 修复、功能调整、文档维护与代码审查。

## 可以直接做

确认真实调用链后，以下改动可直接完成并说明影响范围与验证方式：

- 不改变公开 API、事件载荷结构或上报时机的局部 bug 修复。
- 修正 TypeScript 类型问题、ESLint 错误、Prettier 格式或明显的未使用局部变量。
- 调整 `src/` 本地 Demo 展示逻辑或示例文案，不影响 `plugin/` 核心行为。
- 与已确认行为一致的 `README` / `docs/` 勘误，以及已确认 `.agents/` 规则的措辞微调。

## 必须先提示用户确认

若用户未明确授权，遇到以下情况不要擅自决定；用户已明确要求时，在授权范围内执行并说明影响：

### 公开 API、事件语义与兼容行为

- 新增、删除、重命名或修改 `TrackPlushConfig` 字段、默认值、指令参数语法（如 `v-track:click|exposure`）或 `clickEvent`/`browseEvent`/`exposureEvent` 签名。
- 改变 `ignoreField` 过滤清单、事件载荷字段或曝光控制字段（`threshold`/`duration`/`once`/`root`/`rootMargin`）隔离规则。
- 改变默认曝光队列存储键（`'cacheTrackData'`）或 `localStorage` 持久化格式。
- 改变 UMD 自动安装行为（`window.Vue` 存在时自动 `install`）、全局名 `VueTrackPlush` 或 `globals.vue`。
- 删除旧别名兼容逻辑（`queue.*`、`exposure.*`、`maxNum`、`track-params`）。

### 依赖、Workspace、构建与发布流程

- 修改 `package.json`、`docs/package.json` 或 `pnpm-workspace.yaml`。
- 修改 `.github/workflows/npm-publish.yml`（使用 `NPM_PUBLISH_TOKEN_VUE_TRACK_PLUSH` secret）、`.github/workflows/deploy-docs.yml`、`vite.plugin.config.ts`、`rollup.dts.config.mjs`、`tsconfig.plugin.json`。
- 切换维护分支（`3.0.0` ↔ `master`）、修改版本号、打 tag 或触发发布。
- 未获授权执行 `git commit`、`git push`、合并分支或改写历史。

### 规则沉淀

发现值得沉淀的新规则时，可按以下模板提出建议。写入 `.agents/` 前需获得用户对该规则的授权；已获批时直接写入。

```text
发现一个可能值得沉淀的新规则：
- 场景：
- 风险：
- 建议规则：
- 建议放入哪个 .agents 文件：
```

## 精简优先规则

- **防过度防御**：几乎不会发生的边界或并发问题，先讲清概率并经用户确认后再加，严禁为“理论上更稳”私自膨胀代码。
- **入口单次校验**：`TrackPlushConfig`、指令 `binding.value` 与 `localStorage` 读取数据只在边界校验一次，内部靠类型系统流转，禁止层层重复判断。
- **拒绝提前抽象**：单次使用的逻辑就近内联（至少 2 个长期真实调用方或隔离明确复杂性才抽公共模块），禁止无边界价值的换名/透传包装。
- **控制复杂度**：非必要不用 `try/catch`（禁止 `throw` + 紧邻 `catch` 当局部控制流），能单函数清晰搞定的别硬拆；语义不同路径保持分开，不硬合带开关的函数。
- 写新代码前先用 `rg` 查重，优先复用 `plugin/utils.ts` 与 `plugin/core/` 已有实现。
- TS/JS 新代码禁写 `any`；外部数据与错误边界收窄后消费。
- 改完后相关代码默认追求变少；若代码量增加，交付说明须写明新增代码承担的真实业务职责。

## 极简代码洁癖规则

- 新增或修改代码时，主动评估能否通过删除、内联、复用或合并解决，而非增加中转层或平行文件。
- 优先删除死代码、无消费方的旧兼容兜底、无效默认值、重复校验以及只调用一次的私有包装函数。
- 每次修改现有方法时核对职责归属：指令绑定在 `plugin/{click,browse,exposure}.ts`，队列/存储/载荷/传输在 `plugin/core/`，通用参数处理在 `plugin/utils.ts`。
- 方法放错层级时，在可控边界内迁移并同步更新导入、引用、类型与 JSDoc，不保留空壳转发文件。
- 公共 API、跨模块边界与复杂规则（如 Vue 2 `update`/`unbind` 清理、`localStorage` 队列恢复、XHR 重试）应写表达真实业务语义的 JSDoc/注释；签名或行为变化时同步更新。
- 不为了行数更短牺牲可读性、事件清理可靠性或 Vue 2.7 兼容性。
