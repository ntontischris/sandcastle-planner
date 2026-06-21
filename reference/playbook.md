# Sandcastle orchestration — playbook (how to decide)

> Implementation-agnostic reasoning for designing an AFK orchestration from any PRD/issue set. No project specifics. Capability facts and provider/option names live in `capabilities.md`; this file is about *choosing* among them. Rules tagged `[ADR NNNN]` come from the library's design decisions.

---

## 1. Dependency graph → waves

Turn every `Blocked by` edge in an issue set into a directed dependency. Group issues into waves: all issues with no unresolved `Blocked by` in a given wave may run concurrently; issues that depend on wave N outputs belong to wave N+1.

**How to apply:**
- Build a topological sort over the dependency edges before writing any code.
- Issues with no `Blocked by` at all form wave 0 (fully parallelisable).
- When a `Blocked by` references a *different* PRD, a PR, or an ambiguous external artifact, treat it as a hard serialisation boundary (put it alone in a wave or mark it for HITL) rather than assuming it can run in parallel.
- When the dependency is unclear — e.g. the referenced issue is also in-flight — default to serialising. The cost of unnecessary serialisation is slower throughput; the cost of a missed dependency is an agent writing against a stale baseline and needing a redo.
- Map each wave's outputs (branches, migrations, generated files) explicitly to the next wave's inputs before proceeding.

---

## 2. Parallelism ⇒ distinct branches (hard rule)

**[ADR 0007]** A worktree lock is acquired when `WorktreeManager` hands out a worktree for a named branch. If a second concurrent call targets the same named branch, it fails fast with a clear error — there is no wait or retry. Two concurrent `run()` or `interactive()` calls on the same branch will collide. *This constraint applies to the `named branch` strategy; the `merge-to-head` strategy uses fresh timestamped branches per run, making collisions impossible there.*

**[ADR 0018]** `RunResult.fork()` provides session-level isolation only. It does **not** isolate the source branch or sandbox. Concurrent `Promise.all([r.fork(a), r.fork(b)])` fan-out is only git-safe when the caller gives each fork a **distinct branch** via `branchStrategy`. On `head` and `merge-to-head` strategies, concurrent forks share a working directory or race to merge into `HEAD`, making them unsafe for parallelism.

**Hard rule: never schedule two concurrent agents on the same branch. Give every concurrent agent its own distinct branch.**

---

## 3. Risk per slice → review depth & HITL

Before assigning review passes to a slice, assess its risk tier. Signals that raise risk:

- **Auth / identity changes** — login flows, token handling, role checks, session logic.
- **Money / payments** — billing paths, webhook handlers, payment state transitions.
- **Data migrations** — schema alterations, backfills, irreversible transforms on live data.
- **Irreversible operations** — deletes, cascades, external side effects that cannot be undone.
- **Broad blast radius** — a symbol or module called from many unrelated flows (check your project's static-analysis or call-graph tool if available).

Each risk signal independently elevates the review requirement. A slice with two or more signals warrants both a specialist review pass and a human gate before merge. A slice with none can proceed with a single generalist review pass (or none for purely mechanical changes like dependency bumps).

---

## 4. Review strategy

The two review lenses available (see `capabilities.md` for invocation):
- **Generalist** — correctness, code quality, test coverage, naming, obvious security issues.
- **Focused / specialist** — security-only pass, data-migration-only pass, performance-only pass.

**Choosing how many passes per risk tier:**

| Tier | Signals present | Recommended |
|---|---|---|
| Low | None | 0–1 generalist passes; mechanical changes may skip review entirely |
| Medium | 1 risk signal | 1 generalist pass |
| High | 2+ risk signals or any auth/money/migration signal | Generalist pass **+** at least one focused specialist pass |
| Critical | Irreversible + broad blast radius | 2 independent passes + mandatory human gate (see §5) |

**Same-sandbox review** via `createSandbox()` lets the reviewer agent see the exact environment the implementer committed to, including installed packages and local database state. Use this when the review needs to run tests or reproduce the build — it is more expensive (longer-lived container) but more faithful.

`codex` with `approvalsReviewer: "auto_review"` swaps the permission bypass for an in-process reviewer agent as the safety boundary. Suitable when the implementation agent should not self-approve tool calls and the reviewer is the appropriate human proxy.

---

## 5. HITL recognition

Work that cannot merge unattended must use `interactive()` so the human drives the agent TUI directly. The key signals:

- **Explicit HITL type on the issue** — honour it unconditionally; do not downgrade to AFK.
- **High-risk inference** — auth, payments, irreversible operations at critical tier (§3) warrant a human gate even when the issue is not explicitly typed HITL.
- **External decision required** — the agent cannot resolve a product ambiguity, a legal constraint, or a multi-stakeholder trade-off; a human must decide before the commit lands.
- **Acceptance criteria require human judgement** — e.g. "looks right", "matches design", "customer confirms".

When the HITL/AFK type is **not explicit** on an issue and risk is medium or above, surface the ambiguity and ask the user to confirm before scheduling as AFK. Never silently downgrade a HITL candidate to AFK.

`ready-for-agent` label on an issue is the AFK signal; absence of that label is a cue to ask.

---

## 6. Primitive + sandbox + agent fit

Never pick a default. Map the work shape to a choice, reasoning from capabilities (see `capabilities.md`).

**Primitive selection:**
- AFK (unattended) work → `run()`. One-shot, collects commits, tears down.
- HITL (human-in-the-loop) work → `interactive()`. Human drives the TUI; Sandcastle collects commits on exit.
- Implement-then-review pipeline where installed packages must persist between steps → `createSandbox()`. Both agents share one container and branch.
- Interactive-then-AFK handoff (human sets context, agent continues) → `createWorktree()` followed by `run()` on the same worktree.

**Sandbox selection:**
- Memory-heavy build or test (e.g. full type-check, `pnpm build` on a large repo) → `vercel({ resources: { vcpus: 4 } })` (8 GB) or `daytona`. Do not use a default ~2 GB microVM for these; expect OOM.
- No local container runtime available (no Docker/Podman, or host OS blocks Linux containers) → `noSandbox()` with `claudeCode({ permissionMode: "bypassPermissions" })`, or a remote cloud sandbox (`vercel`, `daytona`).
- Quick mechanical edits, low risk, already-isolated CI environment → `noSandbox()` with appropriate `permissionMode`. Zero isolation overhead.
- Strong isolation required (untrusted code, destructive ops) → `docker` or `podman` with a purpose-built image.

**Agent selection:**
- Agents are mixable within one orchestration: use one provider for implement, a different one for review.
- Cheaper / lower-effort agents (`effort: "low"`) suit mechanical tasks (formatting, dependency updates, boilerplate).
- Higher-effort agents suit complex reasoning (security review, migration planning, architecture decisions).
- `opencode` is not resumable (SQLite-backed sessions, not filesystem JSONL) `[ADR 0016]` — do not place it in a wave where a later step needs to resume its session.

---

## 7. Access planning

For each slice in the orchestration, name what the agent needs and the mechanism to deliver it before writing the first `run()` call.

**What agents commonly need:**
- Project secrets (API keys, database URLs) → `env` on the sandbox or agent provider.
- `.env` files or other uncommitted config → `copyToWorktree` (copies into the worktree before the container starts; **not valid** with `branchStrategy: { type: "head" }`).
- Additional filesystem paths (large data, shared credentials, tool binaries) → `mounts` on bind-mount providers (`docker`, `podman`).
- Post-worktree setup (install deps, seed data, run migrations inside the sandbox) → `hooks.sandbox.onSandboxReady`.
- Post-worktree setup on the host (generate a prompt file, write a config) → `hooks.host.onWorktreeReady` or `hooks.host.onSandboxReady`.

**Critical trap — skills and global config are absent inside container sandboxes:**
A file at `~/.claude/...` (global skills, MCP config, keybindings, CLAUDE.md) does **not** exist inside a container sandbox unless it is explicitly `mounts`-ed or `copyToWorktree`-ed. A project's `.claude/` directory is present only when committed to the repo. Any orchestration that relies on a skill or MCP server must explicitly deliver those files into the sandbox via a mount entry. Audit this requirement per slice before finalising the orchestration.

**Sandbox-only.** This trap applies to the container/isolated providers (`docker`, `podman`, `vercel`, `daytona`). Under **`noSandbox()` (host) the agent already sees the host's `~/.claude`** — global skills/agents/MCP are present with no copy/mount, so do not over-engineer an access plan for them in host mode. Only uncommitted project `.claude/` still follows the worktree-visibility rules.

---

## 8. Fragility awareness

**[ADR 0020]** Prompt-file shell expressions (`` !`cmd` ``) fail fast on any failure — timeout, non-zero exit, or transient exec code. Under contention (multiple agents running in parallel), a `gh api` or similar call that normally takes milliseconds can time out. This is by design: the library does not retry prompt expansion, and the retry decision belongs to the layer-2 orchestration program.

Practical consequence for orchestration design:
- **Fetch issue data outside the prompt.** When the orchestration passes issue content to agents, prefer fetching it in the orchestration script (e.g. a `gh` call before `run()`) and injecting it via `promptArgs` or a pre-written prompt file, rather than relying on `` !`gh` `` inside a promptFile executed under parallel-agent contention.
- **Implement retry at layer 2.** On `PromptExpansionTimeoutError`, the orchestration program should detect the typed error (it carries `elapsedMs`) and retry the whole `run()` call. On `PromptError` (non-zero exit, carries `exitCode`), the orchestration should decide whether to retry or escalate.

**[ADR 0019]** When a sandboxed agent emits its completion signal but the underlying process does not exit (e.g. a `gh` subprocess or MCP server holds stdout open), Sandcastle force-completes after `completionTimeoutSeconds` (default 60 s) and warns that the process is hanging. For container-based sandboxes, container teardown kills the orphan. For `noSandbox` (host mode), there is no `proc.kill()` and the abandoned agent process and its children **leak on the host**. When recommending host-mode execution for long-running or parallel workloads, note this limitation and ensure the orchestration program accounts for potential orphan processes.

---

## 9. Layer 2 owns retry / waves / gates / PR

Sandcastle is a thin, deterministic primitive. The following concerns are **absent from the library** and belong entirely to the runnable orchestration program (the `.mts` file the user writes):

| Concern | Layer 2 responsibility |
|---|---|
| **Retry** | Catch typed errors (`PromptExpansionTimeoutError`, `AgentIdleTimeoutError`, `StructuredOutputError`) and decide: re-run the slice, escalate, or abort the wave. |
| **Wave scheduling** | Express ordering with `await` (serialise) and parallelism with `Promise.all` / `Promise.allSettled`. No wave primitive exists in the library. |
| **Review gates** | After each review `run()`, inspect the reviewer's output or structured result and decide whether to proceed to merge, request fixes, or halt and page a human. |
| **Branch merges / PR creation** | Push branches to the remote and open PRs via `gh pr create` (in a hook or post-run step). Sandcastle commits to branches locally; it does not push or open PRs. |
| **Type-check / build gating** | Run `tsc --noEmit` or `pnpm build` inside a sandbox hook; surface the exit code and gate the next wave on it. |
| **Budget** | Inspect token usage (see `capabilities.md`) after each `run()` and enforce any cost ceiling the user has set. The library provides the data; the enforcement is yours. |
| **Concurrency pool** | Use `p-limit` or equivalent if wave fan-out must be rate-limited (API quotas, resource constraints). The library has no scheduler. |

A recommendation to the user is not complete until it explicitly lists which of these their orchestration program must implement. Omitting any of them is a gap in the design.
