# sandcastle-planner Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build `sandcastle-planner` — an advisory skill that reads a PRD + its issues and outputs a written recommendation for how to set up a Sandcastle AFK-agent orchestration (primitive, sandbox, agents, waves, review, access), grounded in the real Sandcastle library.

**Architecture:** A self-contained skill folder using progressive disclosure: a thin `SKILL.md` (the only thing resident in context) plus two heavy `reference/` files loaded on demand — `capabilities.md` (what Sandcastle can do, distilled from the installed package + its ADRs) and `playbook.md` (general orchestration heuristics + ADR-derived rules). The skill is advisory only: it produces a recommendation, writes no code, runs nothing.

**Tech Stack:** Markdown only. Grounding sources are the installed `@ai-hero/sandcastle@0.9.0` package (`dist/*.d.ts`, `README.md`, `dist/templates/`) and the repo's 20 ADRs (`github.com/mattpocock/sandcastle/docs/adr`). No build, no runtime, no dependencies.

## Global Constraints

Every task implicitly includes these (copied verbatim from `DESIGN.md`):

- **Advisory / recommendation-only.** The skill writes no code (no `.mts`, configs, or commands), scaffolds nothing, and runs nothing.
- **Three layers, never conflated:** (1) Sandcastle the library, (2) the runnable orchestration program the user writes — where retry/waves/gates/PR live, (3) THIS skill = an advisor that recommends how to set up layer 2. The skill is layer 3.
- **No history / project bias.** No devremedia paths, no machine-specific war stories, no reference to any past bespoke pipeline. Only facts true of the Sandcastle tool itself.
- **Grounded + version-stamped.** Every capability claim traces to the package or an ADR. `capabilities.md` header records source `@ai-hero/sandcastle@0.9.0` + distill date + "re-distill on version change"; note `0.10.0` adds only `verbose` logging + a `raw` stream event.
- **Progressive disclosure.** Only `SKILL.md` is resident; `reference/*` load on demand. Keep `SKILL.md` thin.
- **Exactly two reference files** (`capabilities.md`, `playbook.md`). Resist adding more.
- **Portable / self-contained** so the folder can become its own git repo unchanged.
- **Input contract** is the `to-prd` / `to-issues` format: PRD sections (User Stories, Implementation Decisions, Testing Decisions, Out of Scope, `ready-for-agent` label); issues as vertical slices with `What to build`, `Acceptance criteria`, `Blocked by`, `Parent`, and HITL/AFK type.

## Source paths (used by verification steps)

- Package root: `node_modules/.pnpm/@ai-hero+sandcastle@0.9.0/node_modules/@ai-hero/sandcastle`
- Skill folder: `~/.claude/skills/sandcastle-planner`
- ADRs already downloaded for reference: `/tmp/scadr/*.md` (re-fetch from GitHub if absent)

## File Structure

| File | Responsibility |
|---|---|
| `~/.claude/skills/sandcastle-planner/SKILL.md` | Thin entrypoint: frontmatter (name + trigger description), the 6-step advisory workflow, the three-layer terminology guardrail, pointers into `reference/`. |
| `~/.claude/skills/sandcastle-planner/reference/capabilities.md` | Grounded "what Sandcastle can do": 4 primitives, 6 sandboxes, 6 agents, access model, sessions/fork, prompts/output, reliability knobs, templates-as-ladder, "what it does NOT do — by design". |
| `~/.claude/skills/sandcastle-planner/reference/playbook.md` | Implementation-agnostic orchestration heuristics + ADR-derived rules: dependency→waves, parallelism⇒distinct branch, risk→review depth, HITL recognition, primitive/sandbox/agent fit, access planning, fragility, layer-2-owns-retry/waves/gates/PR. |
| `~/.claude/skills/sandcastle-planner/DESIGN.md` | The spec (already written). Not modified by this plan. |
| `~/.claude/skills/sandcastle-planner/PLAN.md` | This plan. |

---

### Task 1: Scaffold + git init + SKILL.md

**Files:**
- Create: `~/.claude/skills/sandcastle-planner/reference/` (directory)
- Create: `~/.claude/skills/sandcastle-planner/SKILL.md`
- Existing: `~/.claude/skills/sandcastle-planner/DESIGN.md`, `PLAN.md` (leave as-is)

**Interfaces:**
- Produces: a loadable skill whose `SKILL.md` references `reference/capabilities.md` and `reference/playbook.md` by relative path (those files are authored in Tasks 2–3). The workflow and terminology text here are the contract Tasks 2–3 must stay consistent with.

- [ ] **Step 1: Initialize the folder as its own git repo** (enables frequent commits + the future standalone-repo goal)

```bash
cd ~/.claude/skills/sandcastle-planner
git init
printf '%s\n' '/.git' > /dev/null  # no-op; folder already isolated
git add DESIGN.md PLAN.md
git commit -m "chore: spec + plan for sandcastle-planner advisory skill"
mkdir -p reference
```

- [ ] **Step 2: Write `SKILL.md`** — frontmatter + thin body. Use this exact content:

```markdown
---
name: sandcastle-planner
description: Use when you have a PRD and a set of issues and want advice on how to set up a Sandcastle AFK-agent run — which execution primitive, sandbox, agent(s), parallel/serial waves, review strategy, and what access the agent needs. Produces a written recommendation only; it writes no code and runs nothing.
---

# Sandcastle Planner

Advisory skill. Given a PRD and its issues, it designs the optimal **Sandcastle** AFK-agent orchestration from first principles and hands back a **written recommendation** — nothing else.

## Three layers — do not conflate (this skill is layer 3)

1. **Sandcastle (library)** — the thin, deterministic primitive (`run()`, `interactive()`, …). It deliberately does NOT do retry, waves, review gates, or PRs.
2. **The orchestration program** — the runnable `.mts` the user writes (a template or their own script) that loops, retries, computes waves, gates reviews, opens PRs. This is where that logic lives. **It is NOT this skill.**
3. **This skill** — an **advisor**. It recommends how to set up layer 2. It runs nothing and writes no code. When it says "retry/waves/gates/PR should work like X," it is describing what the user's layer-2 program must do.

If you catch yourself about to write a `.mts`, run `gh`/`git`, or launch an agent — stop. That is layer 2's job, not this skill's.

## When to use

The user has (or will paste) a PRD and its issues — typically from the `to-prd` / `to-issues` skills — and wants to know how to run them through Sandcastle most effectively.

## Workflow

1. **Take input** — a PRD reference and/or a set of issues.
2. **Read & parse** the input contract: from issues, the dependency graph (`Blocked by`), acceptance criteria, and the HITL vs AFK type; from the PRD, the testing seam (`Testing Decisions`) and scope. `ready-for-agent` = AFK signal; if a slice's HITL/AFK type is not explicit, infer risk and **ask** — never assume.
3. **Assess** each slice: complexity, coupling to others, risk (auth / money / migrations / irreversible / broad blast radius), and what the agent will need access to.
4. **Grill** only where genuinely uncertain (ambiguous dependency, unclear risk, missing HITL/AFK signal) — one focused question at a time. Never decide silently.
5. **Design from scratch** the orchestration, reasoning from the reference files (do not default): pick the **primitive** (AFK→`run()`, HITL→`interactive()`, implement→review→`createSandbox()`, handoff→`createWorktree()`), the **sandbox**, the **agent(s)**, the **wave plan** (a distinct branch per concurrent agent — mandatory), the **review/HITL plan**, and the **access plan**.
6. **Deliver** a clean written recommendation with rationale: chosen primitive + sandbox + agent(s) and why; wave/parallelization plan tied to the real dependency graph; review/HITL plan tied to per-slice risk and acceptance criteria; access plan (what to `copyToWorktree`/`mounts`/`onSandboxReady`/`env`); an explicit list of what the user's **layer-2 program must own** (retry, waves, gates, PR — the library and this skill do not); and any caveats. No code, no commands, no execution.

## Reference (load on demand)

- `reference/capabilities.md` — what Sandcastle can actually do (primitives, sandboxes, agents, access model, sessions, prompts/output, reliability, templates, and what it does NOT do by design). Read it before recommending a primitive/sandbox/agent.
- `reference/playbook.md` — orchestration heuristics + hard rules from the ADRs. Read it before designing waves, review, or access.

Grounded against `@ai-hero/sandcastle@0.9.0`. If the locally installed version differs, say so and suggest re-distilling the reference files.
```

- [ ] **Step 3: Verify the frontmatter loads and the skill is advisory-clean**

```bash
cd ~/.claude/skills/sandcastle-planner
head -4 SKILL.md   # expect: ---, name: sandcastle-planner, description:, ---
grep -niE 'devremedia|\.sandcastle/pipeline|write the .mts|run the agent' SKILL.md || echo "OK: no code/exec/project leakage"
```
Expected: header present; the grep prints `OK: …` (no forbidden phrases).

- [ ] **Step 4: Commit**

```bash
cd ~/.claude/skills/sandcastle-planner
git add SKILL.md
git commit -m "feat: thin SKILL.md (advisory workflow + 3-layer guardrail)"
```

---

### Task 2: reference/capabilities.md (grounded)

**Files:**
- Create: `~/.claude/skills/sandcastle-planner/reference/capabilities.md`

**Interfaces:**
- Consumes: the workflow vocabulary fixed in `SKILL.md` (primitive names, "access plan", "what layer 2 owns").
- Produces: canonical capability facts the `playbook.md` heuristics (Task 3) reference by name (primitive names, provider names, option names, ADR numbers).

- [ ] **Step 1: Create the file with a version-stamped header**

```markdown
# Sandcastle — capabilities (what the tool can do)

> Distilled from `@ai-hero/sandcastle@0.9.0` (`dist/*.d.ts`, `README.md`, `dist/templates/`) and the repo ADRs (`github.com/mattpocock/sandcastle/docs/adr`), on 2026-06-21.
> Latest published at distill time: `0.10.0` (non-breaking — adds `verbose` logging + a `{type:"raw"}` stream event only).
> **Re-distill when the installed version changes.** This file describes the library, not any project or machine.
```

- [ ] **Step 2: Write the eight capability sections.** Each must state only package/ADR-grounded facts. Required sections and their must-include content:

  1. **Four execution primitives** — `run()` (one-shot AFK), `interactive()` (human drives TUI = built-in HITL), `createSandbox()` (one container, many `run()` on same branch — implement→review), `createWorktree()` (worktree as first-class; interactive→AFK handoff). State the mapping: AFK slice→`run()`, HITL slice→`interactive()`.
  2. **Six sandbox providers** — `noSandbox` (host, no isolation, AFK-capable per ADR 0015, needs `permissionMode`), `docker`/`podman` (bind-mount Linux containers; `mounts`/`network`/`groups`/`devices`/`cpus`/`selinuxLabel`/UID alignment; Windows-host `.git` pointer patch per ADR 0006), `vercel` (isolated microVM; `resources:{vcpus}` = 2048 MB each; `runtime`/`networkPolicy`/`ports`/`source`), `daytona` (isolated remote VM, optional peer dep), custom (`createBindMount…`/`createIsolated…`). Give the trade-off (isolation vs RAM vs platform) for each.
  3. **Six agent providers** — `claudeCode` (`effort` to `max`, `permissionMode`, `captureSessions`), `codex` (`approvalsReviewer:"auto_review"`), `opencode` (`--agent`), `copilot`, `cursor`, `pi` (`thinking`). Note they are mixable (implement vs review).
  4. **Access model** — `copyToWorktree` (not with `head`), `mounts` (readonly, `~`), `hooks` (host.onWorktreeReady sequential / *.onSandboxReady parallel, `sudo`, `timeoutMs`; ordering copy→host.onWorktreeReady→up→onSandboxReady), provider `env` (agent+sandbox, must not overlap), custom `Dockerfile` (bakes git/gh/jq/Claude CLI/non-root agent). **Prominent rule:** a skill/agent in `~/.claude/...` is absent inside a sandbox unless copied/mounted; project `.claude/` rides along only if in the repo/worktree.
  5. **Sessions** — capture incl. `Agent`/`Workflow` **subagent** transcripts (ADR 0009 / 0.9.0); `resume` = exactly one iteration (ADR 0011); `fork` = session-only fan-out, safe concurrent only with distinct branch (ADR 0018); resume needs filesystem-backed sessions — Claude/Codex/Pi yes, OpenCode no (ADR 0016).
  6. **Prompts & structured output** — `promptFile` supports `` !`cmd` `` (runs in sandbox, parallel) + `{{KEY}}` + built-in `{{SOURCE_BRANCH}}`/`{{TARGET_BRANCH}}`; inline `prompt` is literal (ADR 0008). `Output.object/string` + Standard Schema → typed output (`maxIterations:1`, tag must be in prompt, last-match-wins, `StructuredOutputError` carries `sessionId` — ADR 0010).
  7. **Reliability knobs** — `idleTimeoutSeconds` (600), `completionTimeoutSeconds` (60, hanging gh/MCP — ADR 0019), `completionSignal` (default `<promise>COMPLETE</promise>`), `maxIterations`, `signal` (AbortSignal; worktree preserved — ADR 0004), `timeouts`, `maxOutputTailChars`, per-step timeouts (ADR 0001).
  8. **Templates as a complexity ladder** (each self-contained — ADR 0009): `blank` → `simple-loop` (no review) → `sequential-reviewer` (implement→review same sandbox, serial) → `parallel-planner` (Opus planner + `Output.object` + `Promise.allSettled` + merge agent) → `parallel-planner-with-review` (+ per-branch reviewer).

- [ ] **Step 3: Write the "What Sandcastle does NOT do — by design" section.** List: no waves/dependency-graph, no review/gate concept, no issue-tracker API (uses `` !`gh` ``), no PR/push, no scheduler/concurrency pool, no retry, no budget/cost control, no type-check/build gate, no native Windows sandbox (host or cloud only), no skills/MCP awareness. State the rationale verbatim-in-spirit from ADRs 0010/0011/0019/0020: the library is a thin deterministic primitive; **these belong to the user's layer-2 program**.

- [ ] **Step 4: Verify grounding — every named provider/primitive exists in the package**

```bash
P="node_modules/.pnpm/@ai-hero+sandcastle@0.9.0/node_modules/@ai-hero/sandcastle"
for s in docker podman vercel daytona no-sandbox; do test -f "$P/dist/sandboxes/$s.d.ts" && echo "OK sandbox $s" || echo "MISSING $s"; done
grep -oE 'claudeCode|codex|opencode|copilot|cursor|\bpi\b' "$P/dist/index.d.ts" | sort -u
grep -E 'interactive|createSandbox|createWorktree|\brun\b' "$P/dist/index.d.ts" | head
```
Expected: all 5 sandboxes `OK`; all 6 agent factory names appear; the 4 primitives appear. Any `MISSING` or absent name = remove or correct that claim.

- [ ] **Step 5: Verify no project/machine leakage and version stamp present**

```bash
F=~/.claude/skills/sandcastle-planner/reference/capabilities.md
grep -niE 'devremedia|HP ProDesk|VT-x|tzeni|FIXES\.md|\.sandcastle/pipeline' "$F" && echo "LEAK — remove" || echo "OK: no leakage"
grep -q '0.9.0' "$F" && echo "OK: version stamped" || echo "MISSING version stamp"
```
Expected: `OK: no leakage` and `OK: version stamped`.

- [ ] **Step 6: Commit**

```bash
cd ~/.claude/skills/sandcastle-planner
git add reference/capabilities.md
git commit -m "feat: grounded capabilities reference (primitives, sandboxes, agents, access, ADRs)"
```

---

### Task 3: reference/playbook.md (heuristics + ADR rules)

**Files:**
- Create: `~/.claude/skills/sandcastle-planner/reference/playbook.md`

**Interfaces:**
- Consumes: capability names from `capabilities.md` (primitives, providers, options) and the input-contract fields named in `SKILL.md` (`Blocked by`, HITL/AFK, acceptance criteria).
- Produces: the decision heuristics step 5 of the workflow applies.

- [ ] **Step 1: Create the file with a scope note**

```markdown
# Sandcastle orchestration — playbook (how to decide)

> Implementation-agnostic reasoning for designing an AFK orchestration from any PRD/issue set. No project specifics. Capability facts and provider/option names live in `capabilities.md`; this file is about *choosing* among them. Rules tagged `[ADR NNNN]` come from the library's design decisions.
```

- [ ] **Step 2: Write the heuristic sections.** Required sections and content:

  1. **Dependency graph → waves** — turn `Blocked by` into a partial order; what may run in parallel vs must serialize; be conservative when a dependency is ambiguous (serialize).
  2. **Parallelism ⇒ distinct branches (hard rule)** — `[ADR 0007]` two concurrent runs on the same branch fail fast (worktree lock, no wait/retry); `[ADR 0018]` concurrent `fork` is git-safe only with a distinct branch. Never schedule two concurrent agents on one branch.
  3. **Risk per slice → review depth & HITL** — signals that raise risk (auth, money, data migrations, irreversible ops, broad blast radius) and what each implies for number/kind of review passes and whether a human gate (`interactive()`) is warranted.
  4. **Review strategy** — generalist vs focused/specialist lens (security, data-migration, perf); how many independent passes per risk tier; same-sandbox reviewer (`createSandbox`) and `codex auto_review` options.
  5. **HITL recognition** — work that cannot merge unattended → `interactive()`; tie to the issue's HITL type and to high-risk inference.
  6. **Primitive + sandbox + agent fit** — map work shape to choices reasoning from capabilities: memory-heavy build/test → `vercel resources:{vcpus:4}` (8 GB) or host/daytona, not a default 2 GB microVM; no Docker on host → `noSandbox` (+`permissionMode`) or cloud; quick mechanical edits → cheap agent/effort; mixable implement-vs-review agents.
  7. **Access planning** — for each slice, name what the agent needs (skills, subagents, MCP, secrets) and the grant mechanism (`copyToWorktree`/`mounts`/`onSandboxReady`/`env`). Always flag the `~/.claude`-not-in-sandbox trap from `capabilities.md`.
  8. **Fragility awareness** — `[ADR 0020]` `` !`gh` `` prompt expansion fails fast under contention → recommend retry at layer 2; `[ADR 0019]` host/no-sandbox leaks the agent process after force-complete → note it.
  9. **Layer 2 owns retry / waves / gates / PR** — the recommendation must explicitly tell the user which of these their runnable program must implement, because the library and this skill do not.

- [ ] **Step 3: Verify every ADR tag cited is a real ADR**

```bash
F=~/.claude/skills/sandcastle-planner/reference/playbook.md
for n in $(grep -oE 'ADR [0-9]{4}' "$F" | grep -oE '[0-9]{4}' | sort -u); do
  ls /tmp/scadr/${n}-*.md >/dev/null 2>&1 && echo "OK ADR $n" || echo "CHECK ADR $n (re-fetch from github.com/mattpocock/sandcastle/docs/adr)"
done
```
Expected: each cited ADR prints `OK`. Any `CHECK` → confirm the ADR number/claim against GitHub before keeping it.

- [ ] **Step 4: Verify no leakage and the hard rule is present**

```bash
F=~/.claude/skills/sandcastle-planner/reference/playbook.md
grep -niE 'devremedia|\.sandcastle/pipeline|tzeni' "$F" && echo "LEAK — remove" || echo "OK: no leakage"
grep -niE 'distinct branch' "$F" >/dev/null && echo "OK: parallelism rule present" || echo "MISSING parallelism rule"
```
Expected: `OK: no leakage` and `OK: parallelism rule present`.

- [ ] **Step 5: Commit**

```bash
cd ~/.claude/skills/sandcastle-planner
git add reference/playbook.md
git commit -m "feat: orchestration playbook (heuristics + ADR-derived rules)"
```

---

### Task 4: End-to-end validation against a real PRD + portability sweep

**Files:**
- No new files. Validates Tasks 1–3 together. May produce small fixes to `SKILL.md` / `reference/*` (commit them).

**Interfaces:**
- Consumes: the finished skill (all three files).
- Produces: confidence that the skill triggers, stays advisory, parses the real input contract, and is portable.

- [ ] **Step 1: Dry-run the skill against the user's current real PRD/issues.** Invoke the skill (`sandcastle-planner`) with a real PRD number and its issues. Observe that it: parses `Blocked by` into waves; honors distinct-branch-per-concurrent-agent; identifies HITL vs AFK (asking when not explicit); names an access plan; lists what layer 2 must own; and outputs **only a recommendation** — no code, no `gh`/`git`, no agent launch.

- [ ] **Step 2: Confirm the advisory boundary held.** Re-read the produced recommendation. Verify it contains no `.mts`/code blocks meant to be run, no shell commands to execute, and no claim that the skill itself will orchestrate. If any appeared, tighten the guardrail wording in `SKILL.md` and re-run.

- [ ] **Step 3: Portability sweep — no project/machine coupling anywhere**

```bash
cd ~/.claude/skills/sandcastle-planner
grep -rniE 'devremedia|HP ProDesk|VT-x|tzeni|FIXES\.md|C:\\\\Users|/Users/ntont|\.sandcastle/pipeline' SKILL.md reference/ \
  && echo "LEAK — must be generic" || echo "OK: portable, self-contained"
```
Expected: `OK: portable, self-contained`.

- [ ] **Step 4: Spec coverage check.** Open `DESIGN.md` and confirm each part is realized: 4 primitives, 6 sandboxes, access model, sessions/fork, templates-ladder, "what it doesn't do", input contract, 6-step workflow, three-layer terminology, version stamp. Fix any gap in the relevant file.

- [ ] **Step 5: Commit any fixes + tag a baseline**

```bash
cd ~/.claude/skills/sandcastle-planner
git add -A
git commit -m "test: validate sandcastle-planner against real PRD; portability sweep" || echo "nothing to commit"
git tag v0.1.0-grounded-0.9.0
```

---

## Self-Review (run after writing the plan)

- **Spec coverage:** Tasks 1–3 author SKILL.md / capabilities.md / playbook.md covering every `DESIGN.md` section; Task 4 validates input-contract parsing, advisory boundary, and portability. ✔
- **Placeholders:** none — each file's required sections and exact verification commands are spelled out; SKILL.md content is given verbatim.
- **Type/name consistency:** primitive names (`run`/`interactive`/`createSandbox`/`createWorktree`), provider names, and ADR numbers are used identically across SKILL.md, capabilities.md, and playbook.md.
- **Note:** this folder is its own git repo (Task 1) so the future standalone-repo goal and frequent commits are satisfied without touching the devremedia repo.
