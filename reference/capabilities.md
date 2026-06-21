# Sandcastle — capabilities (what the tool can do)

> Distilled from `@ai-hero/sandcastle@0.9.0` (`dist/*.d.ts`, `README.md`, `dist/templates/`) and the repo ADRs (`github.com/mattpocock/sandcastle/docs/adr`), on 2026-06-21.
> Latest published at distill time: `0.10.0` (non-breaking — adds `verbose` logging + a `{type:"raw"}` stream event only).
> **Re-distill when the installed version changes.** This file describes the library, not any project or machine.

---

## 1. Four execution primitives

Sandcastle exposes four top-level primitives. The key mapping is: **AFK (unattended) work → `run()`; HITL (human-in-the-loop) work → `interactive()`**.

| Primitive | Signature | Purpose |
|---|---|---|
| `run()` | `(RunOptions) => Promise<RunResult>` | One-shot AFK: spins up a sandbox, drives the agent for up to `maxIterations`, collects commits, tears down. The canonical AFK entry point. |
| `interactive()` | `(InteractiveOptions) => Promise<InteractiveResult>` | Human drives the agent TUI directly. The sandbox is started, the agent's terminal is handed to the user (built-in HITL), and Sandcastle collects commits on exit. |
| `createSandbox()` | `(CreateSandboxOptions) => Promise<Sandbox>` | Creates one long-lived container bound to an explicit branch. The returned `Sandbox` handle exposes its own `run()` and `interactive()` so multiple agent invocations share the same container and branch — useful for implement→review pipelines where installed packages should persist between steps. |
| `createWorktree()` | `(CreateWorktreeOptions) => Promise<Worktree>` | Creates a git worktree as a first-class object independent of any sandbox. Enables interactive→AFK handoff: start an `interactive()` call in the worktree, then hand the same worktree to a sandboxed `run()` when the human is done. Only `branch` and `merge-to-head` strategies are accepted (`head` is a compile-time error — `head` means no worktree). |

Only `createSandbox()` and `createWorktree()` return handles (`Sandbox` / `Worktree`) that implement `[Symbol.asyncDispose]` and therefore support `await using` for automatic cleanup. `run()` and `interactive()` return plain promises (`RunResult` / `InteractiveResult`) and do not support `await using`.

---

## 2. Six sandbox providers

### `noSandbox` — host, no isolation

Imported from `@ai-hero/sandcastle/sandboxes/no-sandbox`. Runs the agent directly on the host process with no container. Accepted by `run()`, `interactive()`, and `createSandbox()` `[ADR 0015]`. All three branch strategies (`head`, `merge-to-head`, `branch`) are supported.

**Critical**: `noSandbox()` does **not** pass `--dangerously-skip-permissions` to the agent. Permission management is the caller's responsibility — use `claudeCode({ permissionMode: "bypassPermissions" })` or another mode when running AFK `[ADR 0015]`.

Options: `env`, `maxOutputTailChars`.

Trade-off: zero isolation overhead; the agent has full host filesystem access. Appropriate when running inside an already-isolated environment (containerized CI, VM) or for subscription-billed users without API key access.

---

### `docker` — Linux bind-mount container

Imported from `@ai-hero/sandcastle/sandboxes/docker`. Starts a Docker container with the worktree and `.git` directory bind-mounted. On **Windows hosts**, the `.git` worktree pointer is patched to a deterministic POSIX path (`/.sandcastle-parent-git`) before the container starts so git operations work correctly `[ADR 0006]`.

Options:
- `imageName` — Docker image (default: derived from repo directory name)
- `containerUid` / `containerGid` — must match the UID/GID baked into the image; used for `--user` and a pre-flight mismatch check. Default: host UID/GID via `process.getuid()/getgid()`, or 1000
- `mounts` — additional `{ hostPath, sandboxPath, readonly? }` bind-mounts; `hostPath` supports `~` expansion
- `network` — string or string array; maps to `--network`
- `groups` — group names or GIDs; maps to `--group-add` (useful for Docker-outside-of-Docker)
- `devices` — `host[:container[:permissions]]` specs; maps to `--device`
- `selinuxLabel` — `"z"` (shared, default), `"Z"` (private), or `false` (disabled); no-op on non-SELinux systems
- `cpus` — fractional CPU limit via `--cpus`
- `env`, `maxOutputTailChars`

Trade-off: strong isolation with bind-mount performance; requires Docker on PATH and a pre-built image. UID alignment via `containerUid/Gid` is manual (or use the `AGENT_UID` build-arg convention `[ADR 0014]`).

---

### `podman` — rootless Linux bind-mount container

Imported from `@ai-hero/sandcastle/sandboxes/podman`. Identical knobs to `docker`, plus:
- `userns` — `"keep-id"` (default, maps host UID into container via `--userns=keep-id:uid=N,gid=N`) or `false` (rootful Podman)

On macOS/Windows, Sandcastle verifies that a Podman Machine is running before container creation. Same Windows `.git` patching applies `[ADR 0006]`.

Trade-off: rootless-by-default; no daemon required. UID alignment is handled automatically by `keep-id` without a build-arg. Requires `podman` on PATH.

---

### `vercel` — isolated Firecracker microVM

Imported from `@ai-hero/sandcastle/sandboxes/vercel`. Creates ephemeral Vercel Firecracker microVMs via the `@vercel/sandbox` SDK (optional peer dep).

Options:
- `resources: { vcpus }` — each vCPU allocates 2048 MB of memory (e.g. `vcpus: 4` = 8 GB)
- `runtime` — e.g. `"node24"` (default), `"node22"`, `"python3.13"`
- `networkPolicy` — pass-through to `@vercel/sandbox`
- `ports` — up to 4 exposed port numbers
- `source` — `{ type: "git", url }`, `{ type: "tarball", url }`, or `{ type: "snapshot", snapshotId }`
- `token` — Vercel access token; falls back to `VERCEL_OIDC_TOKEN` or `VERCEL_TOKEN`
- `env`, `maxOutputTailChars`, `timeout`/`timeoutMs`

Trade-off: strongest isolation (hardware VM boundary); no local container runtime needed; runs in the cloud so it's portable from any OS including Windows. RAM is bounded by vCPUs (2 GB per vCPU); OOMs are possible with resource-heavy builds. Each sandbox is ephemeral — one VM per `run()` call; startup overhead is higher than a pre-warmed container.

---

### `daytona` — isolated remote VM

Imported from `@ai-hero/sandcastle/sandboxes/daytona`. Creates ephemeral Daytona sandboxes via `@daytona/sdk` (optional peer dep).

Options: `apiKey`, `apiUrl`, `target` (all fall back to `DAYTONA_*` env vars), `create` (pass-through `CreateSandboxFromImageParams | CreateSandboxFromSnapshotParams`), `env`, `maxOutputTailChars`.

Trade-off: remote isolated VM like Vercel; requires a Daytona account and API key. Each sandbox is ephemeral per `run()` call.

---

### Custom providers — `createBindMountSandboxProvider` / `createIsolatedSandboxProvider`

Exported from the package root. Allow authoring a new `SandboxProvider` that integrates into the same lifecycle hooks, branch strategies, and `run()`/`interactive()`/`createSandbox()` API surface. Bind-mount providers suit container runtimes; isolated providers suit remote VMs.

---

## 3. Six agent providers

All providers are functions: `agentName(model: string, options?) => AgentProvider`. They are **mixable within a single orchestration script** — use one provider for the implement step and a different one for the review step, as long as the sandbox supports both.

| Provider | Key options | Notes |
|---|---|---|
| `claudeCode` | `effort`: `"low" \| "medium" \| "high" \| "xhigh" \| "max"`; `permissionMode`: `"default" \| "acceptEdits" \| "plan" \| "auto" \| "dontAsk" \| "bypassPermissions"`; `captureSessions` (default `true`); `env`; `sessionStorage` override | Sets `--dangerously-skip-permissions` by default on AFK runs; `permissionMode` replaces that flag (mutually exclusive). Session capture enabled by default. |
| `codex` | `effort`: `"low" \| "medium" \| "high" \| "xhigh"`; `approvalsReviewer`: `"user" \| "auto_review"`; `captureSessions` (default `true`); `env`; `sessionStorage` override | `"auto_review"` swaps the bypass flag for `-a on-request` + `-s danger-full-access` — the reviewer agent becomes the safety boundary. |
| `opencode` | `variant` (effort variant string e.g. `"high"`); `agent` (OpenCode internal agent/mode e.g. `"build"`, `"plan"` — maps to OpenCode's `--agent` flag); `env` | Not resumable: OpenCode sessions are SQLite-backed, not filesystem JSONL `[ADR 0016]`. |
| `copilot` | `effort`: `"low" \| "medium" \| "high"`; `env` | GitHub Copilot CLI agent. |
| `cursor` | `env` | Cursor agent. |
| `pi` | `thinking`: `"off" \| "minimal" \| "low" \| "medium" \| "high" \| "xhigh"`; `captureSessions` (default `true`); `env`; `sessionStorage` override | Resumable (filesystem-backed sessions). |

All providers inject their own `env` record at launch, merged with the sandbox provider's `env`. The two `env` maps must not overlap — Sandcastle does not define a winner when they do.

---

## 4. Access model — how the sandboxed agent gets what it needs

### `copyToWorktree`

Host-relative paths copied into the worktree **before** the sandbox container starts. Useful for files that must exist in the repo tree (e.g. `.env`, `node_modules` symlinks). **Not valid with `branchStrategy: { type: "head" }`** — `head` means no worktree exists to copy into.

### `mounts` (bind-mount providers only)

Each `{ hostPath, sandboxPath, readonly? }` entry is bind-mounted at container start. `hostPath` supports `~` expansion. If `hostPath` does not exist on the host at launch time, sandbox creation fails with a clear error. Read-only mounts are respected by the container runtime.

### `hooks`

Lifecycle hooks structured by execution location:

```
hooks.host.onWorktreeReady   — array of { command, timeoutMs? }, run on the host after the worktree is ready
hooks.host.onSandboxReady    — array of { command, timeoutMs? }, run on the host after the sandbox is up
hooks.sandbox.onSandboxReady — array of { command, sudo?, timeoutMs? }, run inside the sandbox after it is up
```

**Ordering**: `copyToWorktree` copy → `host.onWorktreeReady` (sequential, on host) → sandbox starts → `host.onSandboxReady` (parallel with) `sandbox.onSandboxReady` (parallel, inside sandbox).

`createWorktree()` executes only `host.onWorktreeReady` at creation time; the remaining hooks are passed through to subsequent `run()`, `interactive()`, or `createSandbox()` calls on the worktree.

### Provider `env`

Key-value pairs injected into the agent process and sandbox environment at launch. Both sandbox provider and agent provider accept `env`; the two maps must not overlap.

### Custom `Dockerfile` / `Containerfile`

The recommended pattern for Docker/Podman: bake git, gh CLI, jq, the Claude CLI, and a non-root `agent` user into the image. The `AGENT_UID` build-arg aligns the image UID to the host UID `[ADR 0014]`. Sandcastle does not prescribe image structure beyond these conventions.

### PROMINENT RULE — skills and global config inside sandboxes

A file living on the host at `~/.claude/...` (global skills, MCP config, keybindings, CLAUDE.md) is **absent inside a container sandbox** unless it is explicitly `mount`-ed or `copyToWorktree`-ed into the worktree. A project's `.claude/` directory rides along only when it is committed to the repo or worktree — uncommitted project config does not appear inside the container. When writing orchestration scripts that depend on skills or MCP servers, ensure those files are available inside the sandbox via a mount entry.

**Scope — this trap is sandbox-only.** It applies to the isolated/container providers (`docker`, `podman`, `vercel`, `daytona`). Under **`noSandbox()` (host) the agent runs on the host and already sees the host's `~/.claude`**, so global skills/agents/MCP config are present with no copy/mount — the trap does not apply. Only project `.claude/` that is uncommitted is still subject to the branch/worktree visibility rules.

---

## 5. Sessions

### Capture

`claudeCode`, `codex`, and `pi` capture agent session JSONL files to the host by default (`captureSessions: true`). Each `IterationResult` exposes `sessionId?`, `sessionFilePath?`, and `usage?` (token snapshot). The library handles cwd rewriting when transferring sessions between sandbox and host `[ADR 0012]`.

Subagent transcripts (`Agent`/`Workflow` calls made by the agent) are captured to the host (0.9.0) as part of the session JSONL when Claude Code's native capture is enabled `[ADR 0012]`.

`opencode` does **not** support capture (`captureSessions: false`, no `sessionStorage`) because its state lives in a SQLite database, not a discrete filesystem file per session `[ADR 0016]`.

### `resume`

`RunResult.resume(prompt, options?)` continues the **last captured session** for **exactly one iteration** — no more `[ADR 0011]`. Multi-step continuation is expressed by the caller chaining `.resume()` calls. `resumeSession` (the lower-level option on `run()`) is incompatible with `maxIterations > 1` for the same reason. Requires a filesystem-backed agent (`claudeCode`, `codex`, `pi`) `[ADR 0016]`.

### `fork`

`RunResult.fork(prompt, options?)` leaves the parent session JSONL byte-for-byte intact and gives the child run a new session ID (`claude --fork-session` / `codex exec fork`). **Session isolation only** — fork does not isolate the branch or sandbox `[ADR 0018]`. Safe concurrent fan-out (`Promise.all([r.fork(a), r.fork(b)])`) requires the caller to give each fork a **distinct branch** via `branchStrategy`; `head` and `merge-to-head` are not safe for concurrent forks because they share a working directory or race to merge into `HEAD` `[ADR 0018]`.

---

## 6. Prompts and structured output

### Prompt sources

- `promptFile` — path to a Markdown file processed through the full pipeline: `` !`cmd` `` shell expressions (run in the sandbox, executed in parallel), `{{KEY}}` placeholder substitution against `promptArgs`, and built-in `{{SOURCE_BRANCH}}` / `{{TARGET_BRANCH}}` injection. `promptFile` resolves against `process.cwd()`, not against the `cwd` option.
- `prompt` — inline string delivered **verbatim** to the agent with no processing `[ADR 0008]`. `{{KEY}}` patterns in an inline prompt are not substituted — this is intentional so that forwarded issue bodies, PR descriptions, or transcript content cannot accidentally trigger substitution. `promptArgs` combined with an inline `prompt` is therefore an error.

Shell expressions in `promptFile` fail fast on any error — timeout, non-zero exit, or transient exec code. No retry or graceful degradation; the retry decision belongs to the caller's orchestration layer `[ADR 0020]`.

### Structured output

`Output.object({ tag, schema })` — scans the agent's stdout for a named XML tag, JSON-parses the tag contents (with fence-aware unwrapping of ` ```json...``` `), and validates against any Standard Schema validator (Zod, Valibot, etc.). Returns typed `output: T` on `RunResult`.

`Output.string({ tag })` — same extraction, no JSON parsing; returns `output: string`.

Constraints `[ADR 0010]`:
- `maxIterations` must be `1`
- The resolved prompt must contain the configured opening tag literal
- Last-match-wins when the tag appears multiple times (supports agent self-correction)
- Failure throws `StructuredOutputError` carrying `tag`, `rawMatched`, `cause`, `commits`, `branch`, `preservedWorktreePath?`, `sessionId?`, `sessionFilePath?` — callers can resume the failing session and ask for corrected output

---

## 7. Reliability knobs

| Option | Default | Notes |
|---|---|---|
| `idleTimeoutSeconds` | 600 (10 min) | Resets on each agent output event. Fires `AgentIdleTimeoutError` if the agent goes silent. |
| `completionTimeoutSeconds` | 60 | Grace window after the completion signal is observed but the agent process has not exited — typically a spawned `gh`/git child or long-lived MCP server holding stdout open. Resets on each subsequent output line so trailing token usage and structured-output tags are still captured. Force-completes the iteration successfully with a warning `[ADR 0019]`. Independent of `idleTimeoutSeconds`. |
| `completionSignal` | `"<promise>COMPLETE</promise>"` | String or string array the agent emits to stop the iteration loop early. Matched via `includes` against agent output. |
| `maxIterations` | 1 | Upper bound on agent iterations per `run()` call. |
| `signal` | — | `AbortSignal`; kills the in-flight agent subprocess and rejects with `signal.reason`. The worktree is preserved on disk after abort (error-path behavior) `[ADR 0004]`. `createWorktree()` and `createSandbox()` do not accept a signal — their lifecycle is managed via `.close()`. |
| `timeouts` | — | Override built-in lifecycle step timeouts: `copyToWorktreeMs` (60 s), `gitSetupMs` (10 s), `commitCollectionMs` (30 s), `mergeToHostMs` (30 s) `[ADR 0001]`. |
| `maxOutputTailChars` | 64 KiB | Per-stream (stdout/stderr) tail retained in `ExecResult` after the `onLine` callback delivers all output live. Prevents a long-running agent from overflowing V8's string limit. |

Per-step timeouts produce distinct typed error classes (10 varieties in `SandboxError`) so callers can narrow by step `[ADR 0001]`.

---

## 8. Templates as a complexity ladder

Each template directory under `dist/templates/` is a self-contained unit that `sandcastle init <template>` copies verbatim into `.sandcastle/` `[ADR 0009]`. Templates import only `@ai-hero/sandcastle` (plus third-party packages the `init` command tells the user to install). They share no internal helpers — duplication is intentional so each template can diverge independently `[ADR 0009]`.

| Template | Shape |
|---|---|
| `blank` | Single `run()` call; minimal scaffolding. Starting point for any custom orchestration. |
| `simple-loop` | Single `run()` with `maxIterations > 1`; no reviewer. Use when you want the agent to iterate without human review. |
| `sequential-reviewer` | Implement then review on the **same sandbox** (serial). Both agents share one container and branch; reviewer sees implementation commits before responding. |
| `parallel-planner` | Opus planner agent uses `Output.object` to emit a typed plan → `Promise.allSettled` fans out one `run()` per plan item → merge agent collects results. Requires Zod (or another Standard Schema library) for the plan schema. |
| `parallel-planner-with-review` | Extends `parallel-planner` with a per-branch reviewer after each parallel implementation run, before the merge step. |

The ladder is additive: each template adds one concept over the previous. Start at `blank`; move right only when the simpler template is not enough.

---

## What Sandcastle does NOT do — by design

The following are **absent from `@ai-hero/sandcastle`** and belong to the user's layer-2 orchestration program (the TypeScript/JavaScript script the user writes):

- **Wave / dependency-graph logic.** No concept of "run these after those succeed." The caller expresses ordering with `await` and parallelism with `Promise.all` / `Promise.allSettled`.
- **Review gates.** No built-in pass/fail gate that blocks a merge. The `sequential-reviewer` template is an orchestration shape, not a library feature.
- **Issue-tracker or PR API.** Sandcastle does not call GitHub, Linear, Jira, or any issue tracker. Prompt templates that need issue data fetch it themselves via `` !`gh api ...` `` expressions.
- **PR creation or git push.** Sandcastle commits to branches and merges locally; pushing to a remote and opening a PR is the orchestration script's responsibility (e.g. via `gh pr create` in a hook or post-run step).
- **Scheduler or concurrency pool.** No queue, no rate limiter, no worker pool. Concurrency is expressed directly in JavaScript (`Promise.all`, `p-limit`, etc.).
- **Retry.** No built-in retry on agent failure or prompt-expansion timeout. `StructuredOutputError` and typed prompt-expansion errors carry the data a caller needs to retry selectively `[ADR 0010]` `[ADR 0020]`.
- **Budget / cost control.** No token-budget enforcement, no cost ceiling. `IterationUsage` exposes token counts for the caller to inspect.
- **Type-check / build gate.** No built-in CI quality gate. Hooks can run `tsc --noEmit` or `pnpm build` inside the sandbox; the exit code surfaces as a hook error.
- **Native Windows sandbox.** Docker and Podman require a Linux container runtime (WSL2 or a VM on Windows). On Windows hosts, use `noSandbox()` (host execution) or `vercel()` / `daytona()` (remote cloud VMs). Windows `.git` pointer patching is handled transparently for bind-mount providers `[ADR 0006]`.
- **Skills / MCP awareness.** Sandcastle has no knowledge of Claude Code skills, MCP servers, or CLAUDE.md files. These must be made available inside the sandbox explicitly via mounts or `copyToWorktree` (see Section 4).

**Rationale**: the library is a thin, deterministic primitive — it provides the sandbox lifecycle, agent invocation, branch strategy, and session primitives, and nothing more. Higher-order concerns (waves, gates, queues, retries) are the user's orchestration program, not the library's `[ADR 0010]` `[ADR 0011]` `[ADR 0019]` `[ADR 0020]`.
