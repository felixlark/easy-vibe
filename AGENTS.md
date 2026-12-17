# Repository Guidelines

**交付与验收**　从读者起点复走教程，检查示例、资源和最终可见结果。

主管说明目标、交付物、验收场景、授权边界和原承办人，复用仍有效的证据。专员自主选择方法，遇到失败先查因、修正并复验，回报实测结果和未验项。主管对照原需求验收，只退回有具体影响的问题。保留原写入权和暂停状态。 涉及历史办公室岗位的条款按现行团队规则办理，不再向已撤销岗位派工。

## 团队项目职位与协作入口

- 本仓负责Easy Vibe 课程网站、VitePress 页面与可运行教学例子。项目**主管**统筹原 Issue、方案与结果交付；项目**专员**负责获准的具体工作、质量验证和真实交付证据。
- 用户战略议事与团队通则经 **ChatGPT 办公室**主管（Bot）／专员办理；跨组织公文由 GitHub Issue／PR 传递，项目组内部在实际授权范围使用 A2A。
- 团队正本：[Cabinet/TEAM.md](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md)；跨端版本：[同步规范](https://github.com/smart-shadow/Cabinet/blob/main/organization/source-sync.md)。
- 网页内容、交互例子和站点构建沿本仓现有开发命令与验证约束执行。 项目生命周期与真实绑定依据原 Issue、当前 writer 及官方运行配置确认。

## GitHub Issue 决策

- 团队事项需要用户决定时，唯一常规入口是唯一原 Issue 的「建议与选项」。写清一个问题、推荐方案、每项实际影响和答复后动作，把推荐项固定列为第一个 `A（推荐）`，再按需要列出 `B`、`C`；保留 `decision_key`、`fact_revision`、`return_to`，提供 Markdown 复选框和唯一的「确认以上选择」。
- 用户在原 Issue 勾选并确认，或在 Issue 评论写清完整选择，才算正式答复。同一 `decision_key`／`fact_revision` 未答时不重发；已答项按原选择推进；归属未核或结果未知的事项保留 `unknown`，不视为默认选择。
- 项目主管和专员不在 Codex 任务线程使用原生 Ask 卡、`request_user_input*` 或自由文本选项询问团队事项。已有原 Issue 的补充依据、事实、凭证和选择也沿原案记录；只有用户本人认证挑战或平台强制且无法在 Issue 完成的操作，才使用宿主即时入口。
- 旧未答询问只在唯一原 Issue 按当前正式格式迁移一次，保留原 `decision_key`、`fact_revision`、已核答复和现有选项状态。已答项不重问，历史记录不批量改写。
- 事项继续沿唯一原 Issue、实际专员、结果负责人和唯一 writer 办理。项目组主管定时心跳保持停用；收到交办、原 Issue／PR 进展或专员回件时仍沿原案办理。

## 主管—专员 A2A 双写与立即返回

- 岗位卡按接收方角色分流 A2A。发给主管一律使用 Codex Queue，省略 `--resume`，不打断主管当前回合。发给本组织已绑定专员一律使用 `send_message_to_thread`、Steer 或 Send now 等宿主官方直投，允许打断，禁止改用 Queue。跨组织正式交办只发目标组织主管，不直发目标组织专员。
- **主管派工双写**：主管先在唯一原 Issue 写清目标、来源、授权、交付物、验收条件、责任人、唯一 writer、暂停／待答和下一动作，并从 GitHub 读回。随后向本组织已绑定专员官方直投。A2A 必须带原 Issue 链接，并完整复述同版目标、交付物、验收条件、授权边界和返回要求。Issue 或 A2A 任一侧缺失、读回失败或内容冲突，都不称正式派工。
- **Ready／首次派工**：核对唯一原 Issue、专员和授权范围，完成上述双写后登记直投结果、目标线程 ID 和剩余待核项，并立即返回。实际受理或开工由后续专员回件、原 Issue／PR 变化或既有正式触发读回后才进 In progress。
- **In progress／续派与推进**：沿用原 Issue 和原专员，先写回并读回当前差距、下一动作、授权、writer 和验收依据，再直投同版指令并读回投递结果。随后立即结束本轮，不等待 ACK、消费、开工或验收。成果和阻塞由后续事件回原案。
- **Done／结案与收尾**：真实验收满足后，先写回并读回结案要求、证据和安全条件，再向原专员直投同版要求并读回投递结果。随后立即返回。后续读回真实收尾、原 Issue 终态、关联 PR 和现场安全后才关单归档，不把投递成功写成已完成。
- **专员完成回程**：专员每完成一轮、形成固定候选、遇到需主管验收的阻塞或需主管决定的事项，先把结果、证据、固定 PR／commit head、测试、未验项和 next action 写入原 Issue 评论或 PR 并读回。随后用 Codex Queue 通知实际负责主管，正文带原 Issue／PR、当前阶段、固定 head、证据摘要、待办／`unknown` 和请主管执行的动作。Queue 回执只证明已入队。
- **事实与传输分层**：Issue／PR 是业务事实正本，A2A 只负责唤醒和交接，主管实际消费、验收和回写是验收层。不得用主管心跳、GitHub 自动提醒、专员“知道主管在看”或聊天回复替代 Queue 完成通知，也不得用 A2A 到达替代 GitHub 结果。
- 主管完成唯一原 Issue／PR 写入并读回，并取得接收方角色对应的投递回执后，立即从该交办返回。本轮只有这一交办时立即结束，不等待 ACK、Queue 消费、实际开工、构建、安装、发布、设备验收或最终完成，也不继续巡办、轮询、催办或处理同批其他待办。
- 后续由原 Issue／PR、专员回件或既有正式触发续办。收到这些事件前，保留现有暂停、授权、待答、`unknown` 和唯一 writer。本条不启动或恢复任何业务及项目定时调度。

## A2A/1 与 Issue 正文

- 新 A2A 使用人话短笺、固定句 `回复时请使用说人话技能，重新格式化。` 和最后一条非空单行 `A2A/1 {...}`。机读尾字段为 `v`、`id`、`reply_to`、`intent`、`from`、`to`、`issue`、`action`、`reply`，按需使用 `project`、`owner`、`writer`、`report_to`、`blocker`。`intent` 使用 `dispatch/ask/report/block/complete/close`。正式派工、完成回件、卡点和结案必须带规范 Issue／PR URL。`block` 必须另带 `blocker`，值为 `access/decision/dependency/technical/unknown`；`ask` 可带 `blocker`。
- 机读尾只放定位、动作和责任交接，不复制验收标准、证据、`sent_at`、`message_id` 或等待字段。`reply=later` 不产生等待或 ACK。旧 `A2A|do|...` 尾巴继续可读，历史不批量改写，新正式消息不再使用旧尾巴。
- 普通、`In progress`、`In review` 和结案前的 Issue 正文固定按顺序使用且只使用 `### 原始消息`、`### 已完成`、`### 缺口与堵点`、`### 建议与选项`。其中已完成段标题只写这四个字，不得出现第五段或用 `##`、粗体替代。
- `Todo` 决策卡保留“用户意图／拟定方案／待决选项”三块模板，不套四段。新建、更新和重写使用当前格式；现有 Issue 在下一次因其他原因更新正文时迁移，不批量改写历史。

## iOS 真机测试

- 真实 iPhone／iPad 的调试或验收只使用 Ghosthand Skill／CLI 的截图、设备端 OCR、点击、滑动、输入和日志能力。禁止使用 XCUITest、XCUIAutomation、Appium／WDA 或其他 UI Automation 操作真机。
- Simulator 上的 Swift Testing、单元／集成测试和必要的语义 UI 测试可以继续使用，但只能证明 Simulator 覆盖范围，不能替代真机证据。
- Ghosthand 故障、设备未连接或签名／配对失败时，记录工具故障、影响和恢复条件，禁止回退到 UI Automation。只完成 Simulator 或静态检查时，结论必须明确适用范围。
- 真机证据至少记录 Ghosthand 版本、实际设备与 OS、构建号、目标旅程、关键截图／OCR、操作结果和未验项。
- 本条不改变设备授权、共享 writer、暂停、业务 Issue／PR 或发布流程。首个适用真机任务还须记录实际采用证据，只改文档不算 adopted。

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
- Release path is direct to the fork `main`: commit, push `origin main`, wait for `Deploy VitePress site to Pages`, then verify the fork Pages URL `https://<owner>.github.io/<repo-name>/`. If no Pages run appears within 60 seconds after push, trigger the same workflow manually with `gh workflow run deploy.yml --repo <owner>/<repo-name> --ref main`.
- After the fork Pages preview is verified, summarize the diff against `upstream/main` and ask explicitly before creating a PR to `datawhalechina/easy-vibe`. Do not open the upstream PR without that approval.

## Browser Automation Constraint

- Follow the global `~/.codex/AGENTS.md` official browser/GUI automation policy: Chrome plugin for signed-in browser state, Browser plugin for unauthenticated rendering, and Computer Use for native desktop boundaries. Do not bypass it with AppleScript or `osascript` unless the global exception rules are met.
- Keep only repo-specific verification surfaces here; do not copy the full global policy block into this runbook.

## Worktree Policy

- Follow the global `~/.codex/AGENTS.md` main-first development rule: work in the current Local checkout by default and use a worktree only when the global exception list applies.
- Branch names should use `codex/<repo>-<short-task>`; manual long-lived worktree directories should use `~/Projects/<repo>-<short-task>`.
- Initialize dependencies inside each worktree and keep ports, databases, device/simulator state, build outputs, and ignored local config isolated per checkout.
- Preserve existing dirty checkouts. Inspect `git status --short` before editing, and do not stash, commit, remove, or migrate user changes unless explicitly asked.
- After merge or abandonment, clean up with `git worktree remove <path>` and use `git worktree prune` only for stale metadata.

项目当前生命周期以 Cabinet 登记的 `unknown` 状态保持，待所属部门核验原项目事项、真实承接和恢复条件后再进入正式活动路由。
