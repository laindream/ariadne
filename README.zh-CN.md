# Ariadne

**Ariadne 给 Claude Code 一根穿过复杂工作的线：从模糊目标出发，递归展开 predicate tree，沿着 evidence 找到下一个 frontier。**

[English](./README.md)

![version](https://img.shields.io/badge/version-0.9.0-blue) ![license](https://img.shields.io/badge/license-MIT-green)

[安装](#安装) · [工作方式](#工作方式) · [Skills](#skills) · [完整规范](./LAW.md) · [理论背景](./THEORY.md)

## 隐喻

Ariadne 来自 Ariadne's thread：在迷宫里不靠记忆硬撑，而是留下能回溯的线。

复杂项目也像迷宫。需求会变，计划会失效，隐藏风险会在执行中出现，agent 的 chat context 也会丢失。Ariadne 把目标拆成可验证的 predicates，把每一步判断、证据、结论写进 repo-local work graph。迷路时，顺着线回到上一个已证明的位置；继续时，从 evidence 指向的 frontier 再出发。

## 想解决的问题

Claude Code 很擅长完成明确任务，但复杂工作通常不是一开始就能写成完整 checklist：

- 目标模糊，需要先变成可验证条件。
- 关键风险未知，应该先 probe，不该盲目执行任务列表。
- 一步结果会改变下一步计划，需要持续 reassess。
- 长任务跨 session 后，不能依赖聊天记录恢复状态。
- 完成不能只靠 agent 自称 done，必须有 proof path、children、blockers、evidence。

Ariadne 的核心循环是：

```text
unknown -> predicate -> evidence -> reassess -> recursive frontier
```

Ariadne 不是 standalone agent framework。它是 Claude Code 的 plugin / skills / agents / scripts substrate：让 Claude Code 在现有 repo 内维护一张 lazy-expanded、proof-gated work graph。

## 与 Fractal Loop 的关系

Ariadne 是对 [rmolines/fractal-loop](https://github.com/rmolines/fractal-loop) 的尊重式延续。原项目提出了清晰的 recursive predicate primitive，并实现了 Claude Code plugin 形态；Ariadne 基于这份工作继续演进。

因为上游项目目前看起来已不再活跃维护，Ariadne 会保留它最有价值的思想：filesystem-as-state、predicate decomposition、human gates、evidence-driven reassessment；同时逐步强化 proof gates、risk-first selection、durable evidence receipts，以及 Ariadne 自己的产品表达。

迁移期间，部分命令、文件名和文档仍会保留 `fractal` / `Fractal Loop` 命名。

## 工作方式

<p align="center">
  <img src="assets/fractal-recursion.png" alt="Ariadne — recursive decomposition" width="600">
</p>

你给 Ariadne 一个目标。它会把目标变成可验证条件，一次拆出一个 piece，并优先选择最能降低不确定性的 piece。

```text
$ /fractal:init I want to build an open-source Granola — local meeting
  recorder that transcribes and feeds context into Claude Code via MCP

> Before I write the root predicate: are you capturing system audio
> (the call), microphone (your voice), or both?

Both. I want the full conversation, locally, no cloud.

> Predicate: "Users run a local MCP server that captures meeting audio,
> transcribes it, and exposes structured notes to Claude Code —
> no data leaves the machine."
> Create the tree?

Yes.

> Biggest risk: whether macOS even allows capturing system audio
> programmatically without a kernel extension. If it doesn't, the
> entire approach changes. Starting with a spike on ScreenCaptureKit.
```

几天后：

```text
$ /fractal:run

> Reading tree... 8 nodes. 3 satisfied, 5 pending.
> "screencapturekit-spike" satisfied — system audio capture works
> without kernel extension on macOS 13+.
> Re-evaluating parent... next risk: chunking live audio into
> segments the transcription model can handle. Starting there.
```

Session 中断后，回来再运行 `/fractal:run`。它会读取 filesystem，并从上次中断的位置继续。一个 piece 完成后，parent 会重新评价：也许还需要另一个 piece，也许整个方向错了，需要 prune branch 再换路。

## 安装

需要支持 plugin 的 [Claude Code](https://claude.ai/code)。

```bash
curl -fsSL https://raw.githubusercontent.com/rmolines/fractal-loop/master/install.sh | bash
```

启动新 session，在任意 repo 里运行 `/fractal:run`。可在 curl 前设置 `INSTALL_DIR=~/your/path` 覆盖安装路径。

## 有什么不同

其他工具通常要求你先完整拆解。你写 PRD，PRD 变成 task list，agent 按 list 执行。某个 task 证明是错的，你再修 list。

Ariadne 不需要一开始就有完整 list。你给它目标，它先找风险最大的 piece，执行后再 reassess。如果一条路走不通，它会回退并尝试另一条路。

**vs. [Task Master](https://github.com/eyaltoledano/claude-task-master) (~27k stars)：**
PRD 变成 flat task list。每个 task 后不会重新评价 parent。

**vs. [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD)：**
每个阶段有专门 agent（PM、Architect、Developer）。能力丰富，但 rigid：六个阶段固定顺序。

**vs. [CCPM](https://github.com/automazeio/ccpm)：**
GitHub Issues + worktrees。状态管理可靠，但 hierarchy 固定。不能处理 plan invalidation。

**vs. native Claude Code Tasks：**
适合 checklist。不适合 goal decomposition。

**Ariadne / Fractal primitive 的不同点：**
- Conditions，不是 tasks。`Users can authenticate with Google`，不是 `implement auth`。
- 同一个 recursive primitive 适用于任何尺度。没有固定 hierarchy。
- 一次只创建一个 child。每个 child 完成后重新评价 parent。
- Pruning 是 feature。失败路径 → 回退 → 换路。
- Tree 同时是 plan、log、state。无需维护另一套系统。

## 操作模型

一个 recursive function。任何尺度都是同一结构。

```text
fractal(predicate):
  discover(predicate)        → branch | leaf | unachievable
  if unachievable            → prune
  if leaf, patch can satisfy → patch → human validates
  if leaf, cycle needed      → prd → plan → build → review → ship → human validates
  if branch                  → find riskiest child → human validates → recurse
```

## 这是 Fractal Loop 自己的 tree

原项目用同一个 primitive 管理自己。

```text
.fractal ○  "developers using Claude Code discover fractal, understand the value..."
├── validated-market-need ✓ — "Pain confirmed, no equivalent tool exists"
├── mapped-user-journey ✓ — "8-step journey from discovery to retention"
│   ├── added-session-example ✓ — "Concrete demo in README before install"
│   └── clarified-skill-hierarchy ✓ — "Separated 'you use' from 'runs internally'"
├── picks-riskiest-piece-first ○
│   ├── defined-scoring-rubric ✓ — "Uncertainty × impact × return"
│   ├── scores-persisted ✓ — "Recorded in each node's discovery file"
│   └── auto-selection-by-score ○
├── enforces-engineering-standards ✓ — "Auto-generates, consumes, and updates standards"
├── resumes-where-you-left-off ✓ — "Each session discovers its own focus"
├── runs-parallel-sessions-safely ✓ — "Locks force concurrent work onto sibling branches"
├── recursive-skill-invocation ○
│   ├── descend-into-children ✓ — "Self-invocation pattern validated"
│   └── return-to-parent ✗
├── captures-ideas-bottom-up ○
│   └── reframes-raw-input ✓ — "/fractal:propose turns tasks into conditions"
├── outsider-validation ○
├── multi-channel-distribution ○
├── competitive-positioning ✓ — "Compared against Task Master, BMAD, CCPM, ICM"
├── validates-assumptions-first ✓ — "Web search before acting on stale knowledge"
└── html-dashboard ✓ — "Standalone viewer, no dependencies"

88 nodes · 48 satisfied · 39 pending · 1 pruned
```

被 prune 的 node（`return-to-parent`）是一条没走通的方案。系统识别失败，回退，并尝试别的路径。这就是重点。

每个 satisfied node 都会写 `conclusion.md`：做到了什么、关键决策、deferred items。未来 session 读 conclusions，不需要加载所有文件。Tree 本身就是文档。

## 实际能力

**Risk-first ordering。** Evaluator 按 uncertainty、impact、return 给 candidate 打分。最高不确定性优先处理：先杀掉 unknown，再优化 value delivery。

**Session continuity。** Sprint 中途挂掉，下周回来。`/fractal:run` 读取 filesystem，从中断处继续。不依赖冲突的 global pointer。

**Parallel sessions。** Session locks 阻止两个 session 同时处理同一个 node。可以安全地在同一项目上跑多个 Claude Code sessions。

**Fast path。** `/fractal:patch` 处理小改动，不走完整 sprint cycle。最后 validation 仍由 human 执行。

**Bottom-up capture。** `/fractal:propose` 接收 raw idea，把它重构成可验证 condition，并放进 tree。

**Objection trees。** `/fractal:init-objection` 用同一个 primitive 反向 stress-test 计划。`You can't do X` 变成 root，children 是它可能成立的原因，satisfaction 意味着 refutation。Durable refutation 要求 capability 能在 session reset 后仍存在。

**Sprint agent。** `planning → delivery → review → ship` 作为一个 subagent 运行，无 human gates。Review 是 quality gate。你只验证最终结果。

**Engineering standards。** `/fractal:init` 会从你的 codebase 生成 `.claude/standards.md`。每次 delivery 自动更新，避免 standards drift。

## Skills

**你直接使用：**
- `/fractal:init` — 说明 objective，创建 tree。
- `/fractal:run` — 推进一步。重复调用直到 root goal 收敛。
- `/fractal:init-objection` — stress-test 一个计划。拆解 challenge，而不是拆解 goal。
- `/fractal:propose` — 捕获 raw idea，重构成 condition，并放进 tree。
- `/fractal:view` — 在浏览器打开 HTML dashboard。

**内部运行：**
- `/fractal:patch` — 小改动 fast path。
- `/fractal:planning` → `/fractal:delivery` → `/fractal:review` → `/fractal:ship` — sprint cycle。
- `/fractal:doctor` — tree integrity validation。

## 完整规范

[LAW.md](./LAW.md) 是 formal specification。[THEORY.md](./THEORY.md) 是理论背景：这个 primitive 如何与 HTN planning、reinforcement learning options、model predictive control，以及其他领域收敛。
