# Repository Guidelines

按[团队接单规则](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#直接交办准入与执行身份绑定)核原案、授权和暂停。独立新目标一案一名新专员，补证退修沿原案。秘书直连专员，决定与成果按原案 C1–C5 读回。跨线程按[角色矩阵](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#a2a-角色矩阵)优先原生 Queue，忙碌或未知必须排队，仅确认空闲可直接启动。

按事项查[九部门入口速查](https://github.com/smart-shadow/Cabinet/blob/main/data/department-skill-catalog.md#九部门入口速查)。工程从 Development 进入，实施前读 professional-engineering-baseline，再按需加载 GSE。各功能独立使用 Codex Worktree 和 PR，仅互斥实际冲突写入。保留在途改动，未知先对账，按授权交付并实测。

涉及 iPhone／iPad 真机时，先读[真机测试与证据](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#ios-真机测试入口)。只用 Ghosthand，故障不回退 UI 自动化，模拟器不替代真机。

**交付与验收**　从读者起点复走教程，检查示例、资源和最终可见结果。

## 团队项目职位与协作入口

- 本仓负责Easy Vibe 课程网站、VitePress 页面与可运行教学例子。项目**专员**负责获准的具体工作、质量验证和真实交付证据。
- 网页内容、交互例子和站点构建沿本仓现有开发命令与验证约束执行。 项目生命周期与真实绑定依据原 Issue、当前 writer 及官方运行配置确认。

## Project Structure & Module Organization

- `docs/`: VitePress site source (Markdown content, sidebar/nav, assets referenced by docs).
- `docs/.vitepress/theme/`: custom theme, global component registration in `index.js`, shared styles in `style.css`, layout in `Layout.vue`.
- `docs/.vitepress/theme/components/appendix/*/`: interactive Vue demos used inside appendix pages (e.g. `web-basics/`, `deployment/`).
- `assets/`: repo-level images/media (if referenced, prefer linking/copying into `docs/public/` or a doc-local folder when appropriate).
- `scripts/`, `tools/`, `update_readmes.cjs`: utility scripts for maintaining docs.

## Build, Test, and Development Commands

This repo is a VitePress (Vue 3) documentation project. Requires Node.js **>= 18**.

```bash
npm install
npm run dev      # start local docs server (hot reload)
npm run build    # production build (use as CI-style check)
npm run preview  # preview the built site locally
npm run verify   # lint and production build without rewriting tracked sitemap
npm run format   # run Prettier on the whole repo
```

## Coding Style & Naming Conventions

- Formatting: Prettier (`npm run format`). Keep diffs small and avoid reformatting unrelated files.
- Vue components: Vue 3 SFCs with `<script setup>`, PascalCase filenames (e.g. `SemanticTagsDemo.vue`).
- CSS: prefer VitePress theme variables (`var(--vp-c-*)`) and keep components responsive (`@media (max-width: 720px)` when needed).
- Docs: use clear headings and short paragraphs; components are referenced in Markdown as `<ComponentName />`.

## Testing Guidelines

There is no dedicated test framework in this repo. Use `npm run build` as the primary correctness check, and manually verify interactive components in `npm run dev`.

## Commit & Pull Request Guidelines

- Commits follow a Conventional Commits style seen in history: `feat: ...`, `fix: ...`, `docs: ...` (optionally scoped like `feat(docs): ...`).
- PRs should include: a short description, screenshots/GIFs for UI or component changes, and any relevant paths touched (e.g. `docs/zh-cn/appendix/...`, `docs/.vitepress/theme/...`).

## Configuration & Deployment Notes

- `vercel.json` is present; keep builds reproducible and avoid relying on local-only assets.
- GitHub Pages deploys from `.github/workflows/deploy.yml`. Upstream `datawhalechina/easy-vibe` deploys by default; forks must opt in with repo variable `ENABLE_PAGES_DEPLOY=true`.
- Fork Pages builds should use `BASE=/<repo-name>/` and `SITE_URL=https://<owner>.github.io/<repo-name>` unless `PAGES_BASE` or `PAGES_SITE_URL` repo variables override them.

## Ship-It Workflow

- When the user says `ship it`, preserve unrelated dirty files and only stage the intended changes.
- Run `npm run verify` before release. For UI/docs rendering changes, also run a local preview and verify unauthenticated/public rendering in the official Browser plugin; use the official Chrome plugin only when the flow depends on signed-in/default-profile state.
- Release through a PR to this fork. After merge, check the Pages workflow and verify the published URL. Reconcile pending runs before any manual trigger.
- After the fork Pages preview is verified, summarize the diff against `upstream/main` and ask explicitly before creating a PR to `datawhalechina/easy-vibe`. Do not open the upstream PR without that approval.

## Browser Automation Constraint

- Follow the global `~/.codex/AGENTS.md` official browser/GUI automation policy: Chrome plugin for signed-in browser state, Browser plugin for unauthenticated rendering, and Computer Use for native desktop boundaries. Do not bypass it with AppleScript or `osascript` unless the global exception rules are met.
- Keep only repo-specific verification surfaces here; do not copy the full global policy block into this runbook.

## Worktree Policy

- Initialize dependencies inside each worktree and keep ports, databases, device/simulator state, build outputs, and ignored local config isolated per checkout.
- Preserve existing dirty checkouts. Inspect `git status --short` before editing, and do not stash, commit, remove, or migrate user changes unless explicitly asked.
- After merge or abandonment, clean up with `git worktree remove <path>` and use `git worktree prune` only for stale metadata.

项目当前生命周期以 Cabinet 登记的 `unknown` 状态保持，待所属部门核验原项目事项、真实承接和恢复条件后再进入正式活动路由。
