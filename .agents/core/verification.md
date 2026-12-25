# 验证规则

按改动风险选择最小充分验证，验证通过且无未解决风险时停止扩展。以下仅列出 `package.json`（及 `docs/package.json`）中真实存在的脚本。

## 真实脚本清单

| 脚本 | 实际命令 | 用途 |
| --- | --- | --- |
| `pnpm lint` | `eslint .` | ESLint 静态检查 |
| `pnpm lint:fix` | `eslint . --fix` | ESLint 自动修复 |
| `pnpm format:check` | `prettier --check .` | Prettier 格式检查 |
| `pnpm format` | `prettier --write .` | 全仓格式化（小改动避免默认执行） |
| `pnpm build` | `run-s clean:temp build:plugin:js build:plugin:types clean:temp` | 构建插件 JS（ESM/UMD）与 `.d.ts` 类型声明 |
| `pnpm docs:prepare-demo` | `rm -rf docs/public/demo && vite build --base ./ --outDir docs/public/demo` | 将本地 Demo 构建进文档站静态目录 |
| `pnpm docs:build` | `pnpm run docs:prepare-demo && pnpm --dir docs run build` | 先构建 Demo 再构建 VitePress 文档站 |
| `pnpm dev` | `vite` | 启动本地 Vue 2.7 Demo 开发服务器 |
| `pnpm dev:plugin` | `vite build --config vite.plugin.config.ts --watch` | 插件 watch 构建 |
| `pnpm docs:dev` | `pnpm run docs:prepare-demo && pnpm --dir docs run dev` | 本地预览文档站 |
| `pnpm docs:preview` | `pnpm --dir docs run preview` | 预览已构建的文档站 |

说明：本仓库当前**没有**自动化单元测试脚本，也**没有**独立 `typecheck` 脚本（插件类型检查在 `pnpm build:plugin:types` 中通过 `tsc -p tsconfig.plugin.json && rollup -c rollup.dts.config.mjs` 执行）。

## 按改动风险分级验证

- **仅修改文档（`AGENTS.md`、`.agents/`、`docs/`、`README*.md`）**：
  - 核对文件列表、相对链接有效性、`git status --short`。
  - 若修改了 `docs/` 页面或 VitePress 配置，补充运行 `pnpm docs:build`。
- **局部 `plugin/` 逻辑修复**：
  - 运行 `pnpm lint`。
  - 如需核对格式，限定文件运行 `pnpm exec prettier --check <files>`（或 `pnpm format:check`）。
  - 涉及类型变化时补充运行 `pnpm build`（含 `build:plugin:types`）。
- **公开 API、导出类型、`plugin/type.ts`、构建配置变更**：
  - 运行 `pnpm lint` 与 `pnpm build`。
  - 若影响文档站演示或 Vue 2.7 Demo 构建，补跑 `pnpm docs:build`。
- **仅修改 `src/` Demo**：
  - 运行 `pnpm lint`；若变更会影响内嵌 Demo，补跑 `pnpm docs:prepare-demo`。
- **运行时行为验证**：
  - 由于无单测，涉及 Vue 2 指令 `bind`/`update`/`unbind`、`IntersectionObserver` polyfill、`localStorage` 队列或 XHR 重试时，说明手工验证路径或明确标注未在真实浏览器中验证。

## 交付说明清单

最终回复至少包含：

- 改了什么。
- 为什么这么改。
- 做了哪些验证（列出实际执行的命令与结果）。
- 没有验证什么或还依赖哪些外部环境（如真实浏览器、无自动化单测、Vue 2.7 宿主环境、实际埋点接收端点）。
