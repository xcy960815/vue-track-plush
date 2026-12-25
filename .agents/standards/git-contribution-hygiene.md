# Git 贡献与合并规则

本文件约束 AI 和开发者在本仓库中的提交身份、commit message、分支与合并方式以及推送通道。

提交、推送、合并及改写历史仅在用户明确授权后执行；**授权提交不等于授权推送、合并或打 tag**。

## 默认分支与当前维护分支

- **默认分支**：`master`（GitHub 仓库默认分支，`deploy-docs.yml` 监听 `master` 分支部署文档站）。
- **当前维护分支**：`3.0.0`（对应当前 3.x 发布线，远程存在 `origin/1.4.2`、`origin/1.4.3`、`origin/1.4.4`、`origin/2.0.0`、`origin/2.0.2`、`origin/3.0.0` 等版本分支）。
- **操作约束**：在 `3.0.0` 上维护时务必保持当前分支提交并推送 `git push origin HEAD`，**不要擅自切换到 `master`**。
- 后续分支合入 `master`（或经确认合入目标维护分支）统一使用 **Merge commit**，保留源分支原始提交与合并节点。
- GitHub PR 选择 **Create a merge commit / Merge pull request**（CLI 使用 `gh pr merge --merge`），不使用 Squash and merge 或 Rebase and merge。
- 本地合并使用 `git merge --no-ff <分支名>`。

## 固定提交身份

本仓库提交身份统一使用：

```text
xcy960815 <18763006837@163.com>
```

执行已授权提交前核查：

```bash
git config user.name
git config user.email
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

若发现非上述身份，修正本仓库配置：

```bash
git config user.name xcy960815
git config user.email 18763006837@163.com
```

## 禁止 AI 协作者尾注

commit 只能归属于维护者本人。严禁在 commit message 中加入任何 AI 协作者、生成器或工具尾注，包括但不限于：

- `Co-Authored-By`
- `Generated with`
- `noreply@anthropic.com`
- `cursoragent@cursor.com`

推送前若涉及 AI 协作，检查即将推送的提交（按目标分支调整对比基线，例如 `origin/3.0.0..HEAD` 或 `origin/master..HEAD`）：

```bash
git log origin/3.0.0..HEAD --format='%an <%ae>%n%cn <%ce>%n%B' \
  | rg -n 'Claude|claude|anthropic|Cursor|cursoragent|Co-Authored-By|Co-authored-by|Generated with'
```

无输出后再推送。

## 本地 Hook 现状

- 本仓库当前**未安装** `.husky/` 钩子，也未配置 `lint-staged` 或 `commitlint`。
- 因此提交前需人工确保已完成必要验证（`pnpm lint`、必要时的 `pnpm build` 与格式检查），且 commit message 符合约定式提交习惯。

## 推送通道与网络回退

- 本仓库当前 `origin` 使用 HTTPS：`https://github.com/xcy960815/vue-track-plush.git`。
- 常规推送（保持当前分支）：`git push origin HEAD`。
- 若 HTTPS 出现 HTTP/2 framing、握手重置或超时错误，临时回退 HTTP/1.1 重试：

```bash
git -c http.version=HTTP/1.1 push origin HEAD
```

- 若本机改为 SSH 远端且 22 端口被代理拦截，可临时走 GitHub 官方 SSH over 443（`ssh.github.com:443`）：

```bash
GIT_SSH_COMMAND="ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new -o HostName=ssh.github.com -o Port=443" git push origin HEAD
```

## 发布与 Tag 约束

- `.github/workflows/npm-publish.yml` 监听 `v*` tag，使用 GitHub Actions secret `NPM_PUBLISH_TOKEN_VUE_TRACK_PLUSH` 执行 `npm publish --access public`（严禁将真实 Token 写入仓库或回复正文）。
- 打 tag 或发布前须经用户确认，并确保 tag 版本与 `package.json` 的 `version` 一致。
