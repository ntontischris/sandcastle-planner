# sandcastle-planner — Design Spec

**Date:** 2026-06-21
**Status:** Approved design, pre-implementation
**Type:** Advisory skill (recommendation-only). Portable, self-contained (intended to become its own git repo).
**Grounded against:** `@ai-hero/sandcastle@0.9.0` (installed). Latest published: `0.10.0` (delta is non-breaking — adds `verbose` logging + a `raw` stream event).

## Purpose

A skill that, given a PRD and its issues, designs the **optimal Sandcastle AFK-agent orchestration from first principles** and delivers a **clean written recommendation** — which execution primitive, which sandbox, how agents are configured, how the work is split into parallel/serial waves, what review strategy fits the risk, and what the agent needs access to. It grounds its advice in the *real* capabilities of the Sandcastle library, not in any past bespoke setup.

The skill does ONE thing perfectly: produce the recommendation. It writes no code, scaffolds nothing, and runs nothing.

## Terminology — three layers, do not conflate (the skill is layer 3)

This distinction is load-bearing; the skill and its docs must keep it explicit so a reader never thinks the skill "orchestrates":

1. **Sandcastle (the library)** — the thin, deterministic primitive (`run()`, `interactive()`, …). Deliberately does NOT do retry/waves/gates/PR.
2. **The orchestration program** — the runnable `.mts` a user writes (e.g. a template or their own script) that loops, retries, computes waves, gates reviews, and opens PRs. This is **where retry/waves/gates/PR live**. It is code that runs. **It is NOT this skill.**
3. **This skill (`sandcastle-planner`)** — an **advisor**. It reads the PRD/issues and **recommends how layer 2 should be set up**. It runs nothing and writes no code. When the recommendation says "retry/waves/gates/PR should be handled like X," it is describing what the user's layer-2 program must do — not doing it, and not claiming the skill does it.

Turning a recommendation into an actual layer-2 program is the deferred **second skill** (see Open follow-ups). Throughout this spec, "the orchestration program" or "layer 2" always means the runnable script the user writes — never this skill.

## Non-goals (explicit)

- **No code generation.** No `.mts` run-scripts, config files, or commands. (A separate future skill may turn a recommendation into a program — out of scope here.)
- **No execution.** Never launches an agent, run, or `gh`/`git` operation.
- **No coupling to any existing orchestrator.** Must not carry, assume, or hold up as a template any project-specific pipeline. If a project has AFK tooling, the skill may note it as a constraint, but it designs the orchestration on the library's own terms.
- **No history bias.** Machine-specific or project-specific war stories are NOT baked in. Only facts true of the Sandcastle tool itself (sourced from the package + its ADRs).

## Why a skill (context economics)

Skills are on-demand by construction: only the one-line `description` stays resident. The body (`SKILL.md`) loads on invocation; the heavy `reference/` files load only when the skill reads them (progressive disclosure). This is the "deep knowledge, light context" property the user wants.

## Layout

```
sandcastle-planner/
  SKILL.md              # thin: when it activates, the workflow, pointers to reference/
  reference/
    capabilities.md     # the real power of Sandcastle, distilled from the package + ADRs
    playbook.md         # general AFK-orchestration principles + ADR-derived heuristics
  DESIGN.md             # this spec
```

Two reference files only. Resist adding more.

## Knowledge base

### `reference/capabilities.md` — grounded, version-stamped

Distilled from the **installed `@ai-hero/sandcastle` package** (`dist/*.d.ts`, `README.md`, the 5 bundled `dist/templates/`) and the project's **20 ADRs** (`github.com/mattpocock/sandcastle/docs/adr`). States what the tool can do — no machine-specific opinions. Header records source package + version `0.9.0` + date distilled + "re-distill on version change" note (and that `0.10.0` adds `verbose` logging only).

Must cover:

- **Four execution primitives** (this is the spine — not just `run()`):
  - `run()` — one-shot AFK: one agent, one sandbox, commits on a branch.
  - `interactive()` — a human drives the agent's TUI inside the sandbox; commits/merge handled like `run()`. **The built-in HITL mechanism.**
  - `createSandbox()` — one long-lived container, many `run()` calls on the same branch (deps/artifacts persist) — e.g. implement→review in one container.
  - `createWorktree()` — the worktree as a first-class object; run `interactive()` then hand the same worktree to an AFK agent.
  - Map to the input contract: **AFK slice → `run()`, HITL slice → `interactive()`.**

- **Six sandbox providers** with their *real* knobs and trade-offs (reason from these, not from a default):
  - `noSandbox` — host, no isolation; officially AFK-capable (ADR 0015); does NOT pass skip-permissions → needs `permissionMode`.
  - `docker` / `podman` — bind-mount Linux containers; `mounts`, `network`, `groups` (Docker-out-of-Docker), `devices` (`/dev/kvm`), `cpus`, `selinuxLabel`, UID alignment (`containerUid/Gid`, build-arg `AGENT_UID`); Windows-host git-worktree pointers are patched pre-start (ADR 0006).
  - `vercel` — isolated cloud microVM; **`resources:{vcpus}` where each vCPU = 2048 MB** (so `vcpus:4` = 8 GB), plus `runtime`, `networkPolicy`, `ports`, `source`, `template`.
  - `daytona` — isolated remote cloud VM (`@daytona/sdk`, optional peer dep).
  - custom — `createBindMountSandboxProvider` / `createIsolatedSandboxProvider`.

- **Six agent providers** and their options: `claudeCode` (`effort` up to `max`, `permissionMode`, `captureSessions`), `codex` (`approvalsReviewer:"auto_review"`), `opencode` (`--agent`), `copilot`, `cursor`, `pi` (`thinking`). Agents are **mixable** (implement with one, review with another).

- **Access model** — how the sandboxed agent gets what it needs (the key operational concern):
  - `copyToWorktree: string[]` — copy host paths into the worktree pre-start (e.g. `.claude/skills`, `.claude/agents`, `.mcp.json`). Not valid with `head` strategy.
  - `mounts` (docker/podman) — bind-mount host dirs, `readonly`, `~` expansion.
  - `hooks` — `host.onWorktreeReady` (sequential) / `host.onSandboxReady` / `sandbox.onSandboxReady` (parallel, `sudo`, `timeoutMs`); ordering: copy → host.onWorktreeReady → sandbox up → onSandboxReady (parallel).
  - provider `env` (agent + sandbox; must not overlap) — secrets/tokens.
  - custom `Dockerfile` (default bakes Node, git, gh, jq, Claude Code CLI, non-root `agent` user).
  - **Rule to surface prominently:** a skill/agent living in `~/.claude/...` does NOT exist inside a sandbox unless copied/mounted. Project `.claude/` rides along only if it is in the repo/worktree.

- **Sessions:** capture (incl. `Agent`/`Workflow` **subagent** transcripts — ADR 0009/0.9.0), `resume` (exactly one iteration — ADR 0011), `fork` (session-only fan-out; safe concurrent only with distinct branch — ADR 0018). Resume requires filesystem-backed sessions: Claude/Codex/Pi yes, OpenCode no (ADR 0016).

- **Prompts & output:** `promptFile` supports `` !`cmd` `` (runs in sandbox, parallel) + `{{KEY}}` + built-in `{{SOURCE_BRANCH}}`/`{{TARGET_BRANCH}}`; inline `prompt` is literal (ADR 0008). `Output.object/string` + Standard-Schema → typed structured output (`maxIterations:1`, tag must be in prompt, last-match-wins, `StructuredOutputError` carries `sessionId` for resume-recovery — ADR 0010).

- **Reliability knobs:** `idleTimeoutSeconds` (600), `completionTimeoutSeconds` (60, for hanging gh/MCP — ADR 0019), `completionSignal` (default `<promise>COMPLETE</promise>`), `maxIterations`, `signal` (AbortSignal; worktree preserved on abort — ADR 0004), `timeouts`, `maxOutputTailChars`, per-step timeouts (ADR 0001).

- **The 5 bundled templates as a complexity ladder** (the author's own blessed shapes; each self-contained — ADR 0009):
  `blank` → `simple-loop` (no review) → `sequential-reviewer` (implement→review same sandbox, serial) → `parallel-planner` (Opus planner + `Output.object` plan + `Promise.allSettled` + merge agent) → `parallel-planner-with-review` (+ per-branch reviewer).

- **What Sandcastle does NOT do — by design** (ADRs 0010/0011/0019/0020 state this explicitly): no waves/dependency-graph logic, no review/gate concept, no issue-tracker API (uses `` !`gh` `` in prompts), no PR creation/push, no scheduler/concurrency pool, no retry, no budget/cost control, no type-check/build gate, no native Windows sandbox (host or cloud only there), no skills/MCP awareness (you provide access). **These belong to layer 2 — the runnable orchestration program the user writes** — and the recommendation tells the user which of them their program must implement.

### `reference/playbook.md` — general orchestration principles + ADR heuristics

Implementation-agnostic reasoning applied to any PRD/issue set:
- **Dependency graph** — from `Blocked by` to a partial order; parallel vs serial; conservative when ambiguous.
- **Parallelism ⇒ distinct branches** — hard rule from ADRs 0007 (worktree locking: same-branch concurrency fails fast) and 0018 (fork needs distinct branch). Never schedule two concurrent agents on one branch.
- **Risk per slice** — auth/money/migrations/irreversible/broad-blast-radius raise review depth and HITL likelihood.
- **Review strategy** — generalist vs focused/specialist lens (security, data-migration, perf); how many independent passes per risk tier; `codex auto_review` and same-sandbox reviewer patterns.
- **HITL recognition** — work that cannot merge unattended → `interactive()`.
- **Primitive + sandbox + agent fit** — match work shape (memory-heavy build? isolation needed? quick mechanical edits? Windows host?) to primitive, sandbox, and agent, reasoning from capabilities (e.g. OOM → `vercel resources:{vcpus:4}` or host/daytona; no Docker on host → `noSandbox`/cloud).
- **Access planning** — for each slice, name what the agent needs (skills, subagents, MCP, secrets) and the mechanism to grant it (`copyToWorktree`/`mounts`/`onSandboxReady`/`env`); flag the "`~/.claude` not present in sandbox" trap.
- **Fragility awareness** — `` !`gh` `` prompt expansion fails fast under contention (ADR 0020) → recommend retry at the orchestration layer; host mode leaks the agent process after force-complete (ADR 0019).
- **Layer 2 owns retry/waves/gates/PR** — the recommendation must state which of these the user's runnable orchestration program must supply, since the library won't (and this skill doesn't).

## Input contract — the PRD / issue format

Input is produced by the user's `to-prd` and `to-issues` skills. Orchestration-relevant signals:

**PRD (`to-prd`):** `## User Stories`, `## Implementation Decisions`, `## Testing Decisions` (the test seam a review checks against), `## Out of Scope`; published with a `ready-for-agent` triage label.

**Each issue (`to-issues`, vertical-slice/tracer-bullet):** `## What to build`, `## Acceptance criteria` (what review verifies), `## Blocked by` (the dependency edges — primary input to wave computation), `## Parent`, and the **HITL vs AFK** type (the single most important signal: AFK → `run()`, HITL → `interactive()`). Note: `to-issues` surfaces HITL/AFK in its quiz, and `ready-for-agent` marks AFK-ready, but the published body may lack an explicit `Type:` field. The skill therefore treats `ready-for-agent` as the AFK signal where present, and where the type is not explicit, applies the playbook's risk assessment and **asks the user to confirm** rather than assuming.

Degrade gracefully: if a field is missing or the source isn't in this exact format, read what's available and grill for the rest.

## Workflow (advisory, grilling-style)

1. **Take input** — a PRD reference and/or a set of issues.
2. **Read & parse** — dependency graph, acceptance criteria, testing seam, HITL/AFK signals.
3. **Assess** — per slice: complexity, coupling, risk, and what the agent needs access to.
4. **Grill** — only where genuinely uncertain (ambiguous dependency, unclear risk, missing HITL/AFK signal), one focused question at a time. Never decide silently.
5. **Design from scratch** — choose the primitive(s), sandbox, agent(s), wave/parallelization plan (distinct branch per concurrent agent), review/HITL plan, and access plan. Reason from `capabilities.md` + `playbook.md`, not from any default.
6. **Deliver** — a clean written recommendation with rationale:
   - chosen primitive + sandbox + agent config and *why*,
   - wave/parallelization plan tied to the actual dependency graph,
   - review/HITL plan tied to per-slice risk and acceptance criteria,
   - access plan (what to copy/mount/install/inject so the agent can work),
   - explicit list of what the user's **layer-2 orchestration program must own** (retry, waves, gates, PR) since the library does not (and this skill doesn't),
   - caveats / capabilities the work needs that the available tooling may lack (flagged, not solved).

   Nothing else — no code, no commands, no execution.

## Portability

- **No hardcoded project paths.** `capabilities.md` describes the library; `playbook.md` is general. Project-specifics are discovered or asked at runtime.
- **Self-contained folder** so it can later be `git init`-ed, pushed to its own GitHub repo, and dropped into other projects/machines unchanged.
- **Version awareness:** `capabilities.md` is pinned to a package version; the skill notes when the locally installed Sandcastle version differs and recommends a re-distill.

## Testing the skill

Validate against the user's current real PRD/issues before generalizing:
- Parses the `to-prd`/`to-issues` structure correctly (deps, criteria, HITL/AFK)?
- Dependency/wave reasoning correct, with distinct-branch-per-concurrent-agent respected?
- Grills only where genuinely uncertain?
- Recommendation grounded in real capabilities, names the access plan and the orchestrator-owned gaps, and is free of code/execution?

## Open follow-ups (deliberately deferred)

- A **second skill** that turns an approved recommendation into a runnable Sandcastle program. Only after this one is proven excellent.
