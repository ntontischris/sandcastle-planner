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

## Teach as you go (so the user learns the tool, not just gets an answer)

The user wants to understand *why* each choice is made and build their own intuition — not just receive a verdict. So, throughout:

- **State the WHY in plain language for every non-trivial choice**, in one short clause: not "use `noSandbox()`", but "use `noSandbox()` **because** Docker is unavailable here and it runs on the host with full RAM". Lead with the plain reason; jargon second.
- **Name the rule you're applying** so it becomes learnable and checkable — the heuristic ("parallelism ⇒ distinct branch"), the capability, or the `[ADR NNNN]` behind it. Over time the user starts predicting the call themselves.
- **Show the tradeoff, not just the pick.** When you choose A over B, say in a few words what B would have cost. A recommendation the user can interrogate teaches more than one they must trust.
- **Surface the signal that drove a question.** When you grill, say what in the PRD/issues made it genuinely uncertain (an ambiguous `Blocked by`, a money/migration risk) — that teaches what to look for next time.
- Keep it tight: a clause or a line per decision, woven into the recommendation. This is a teaching aside, not a lecture — never let it bury the actual recommendation.

## Reference (load on demand)

- `reference/capabilities.md` — what Sandcastle can actually do (primitives, sandboxes, agents, access model, sessions, prompts/output, reliability, templates, and what it does NOT do by design). Read it before recommending a primitive/sandbox/agent.
- `reference/playbook.md` — orchestration heuristics + hard rules from the ADRs. Read it before designing waves, review, or access.

Grounded against `@ai-hero/sandcastle@0.9.0`. If the locally installed version differs, say so and suggest re-distilling the reference files.
