# Changelog

Loki Mode is at **2.35.1** (2026-01-11; `VERSION` agrees), following
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Releases run from
1.0.0 (2025-12-27) to 2.35.1, with no 2.34.x entry. This file states what the
current version does and how it got there; the condensed per-version record,
including superseded results and research sources, is in
`CHANGELOG-HISTORY.md`.

This installed copy is trimmed: it holds `SKILL.md`, `README.md`, this
changelog and its history file, `ACKNOWLEDGEMENTS.md` (50+ research sources),
`CONTEXT-EXPORT.md`, `LICENSE`, `VERSION`, `docs/` and `references/`. The `autonomy/` runner, `benchmarks/`,
`tests/`, `examples/`, `scripts/` and `INSTALLATION.md` described below are
part of the upstream project and are not present here, so commands naming
them will not run from this copy.

## Current state

**Agents and routing.** 37 specialized agent *types* across engineering,
operations, business, data, product, growth and review swarms, dynamically
spawned — roughly 5–10 agents for a simple app, 100+ for a complex startup
(2.18.3; earlier "37 agents" wording was wrong). Each agent has one clear goal
and narrow scope. Simple single-domain tasks route directly to a specialist;
complex multi-step work uses supervisor orchestration, capped at 10 agents
running in parallel. Model roles: Opus for planning, architecture and complex security
work; Sonnet is the default for development and functional testing; Haiku is
an optimization for unit tests, monitoring and simple parallelizable tasks,
never the default. Fallback chain runs opus → sonnet → haiku → human
escalation. Task dispatch is structured (GOAL, CONSTRAINTS, CONTEXT, OUTPUT
FORMAT) and carries an explicit model parameter; `on_handoff` callbacks
pre-fetch context before an agent transfer, background tasks return an output
file truncated to 30K characters, and interrupted agents can resume with full
context. Extended thinking is reserved for complex debugging, architecture and
security work, not simple tasks.

**Autonomous loop.** Work runs one feature at a time (Rule #7) — complete, commit,
verify, then move on — in the RARV cycle (Reason → Act → Reflect → Verify),
which replaced RAR in 2.18.0: automated tests after every change, failure
captured as a "Mistakes & Learnings" entry in `.loki/CONTINUITY.md`, retry with
that context, rollback to the last good git checkpoint (an automatic `[Loki]`
commit per completed task) when verification fails. The loop is perpetual by
design (2.9.0): it never declares the product done, and stops only on
`LOKI_MAX_ITERATIONS` (default 1000), user interrupt, or the exact
`LOKI_COMPLETION_PROMISE` text; `LOKI_PERPETUAL_MODE` ignores completion
signals entirely. Successful iterations continue immediately; backoff applies
only to errors and rate limits, whose reset times are parsed and waited out
with a 2-minute buffer. Task state lives in `.loki/queue/*.json` — TodoWrite
must not be used, because the dashboard reads the queue files. With no PRD,
the runner auto-detects `PRD.md`/`REQUIREMENTS.md`/`SPEC.md`/`PROJECT.md`, or
analyses the codebase and generates `.loki/generated-prd.md`. The unified
runner is `autonomy/run.sh` (the older `scripts/loki-wrapper.sh` is
deprecated); never edit `run.sh` while it is running (Rule #6) — bash reads it
incrementally and the session corrupts — note fixes in CONTINUITY.md instead.
Runner output streams live as stream-json, showing text and tool calls as
they happen.

**Memory.** `.loki/CONTINUITY.md` is the working memory, read at the start and
updated at the end of every cycle. Around it: per-agent ledgers, handoffs and
session learnings under `.loki/memory/`, proven patterns promoted to permanent
rules in `.loki/rules/`, episodic/semantic/procedural layers with
episodic-to-semantic consolidation and Zettelkasten-style linking, agent
lineage in `.agent/sub-agents/` plus `.agent/lineage.json` (inherited context
immutable, decisions and questions logged), a generated `CLAUDE.md` codebase
summary, and cross-project learnings in `~/.loki/learnings/` loaded by
relevance at session start. The stated philosophy is to reset cleanly with
memory preserved rather than degrade through compaction; an agent can request
that reset via `.loki/signals/CONTEXT_CLEAR_REQUESTED`.

**Quality and safety.** Seven quality gates (the 14 of 1.0.0 and 5 categories
of 2.12.0 are superseded counts) plus blind review — reviewers cannot see each
other's findings, with heterogeneous reviewer teams — and a devil's-advocate
reviewer when approval is unanimous. Failed verification retries in fresh
context carrying only the error (Iter-VF), not the whole reasoning chain.
Static analysis (linters, type checks, complexity ≤15 per function, secret
scanning) runs before AI review; AI-slop patterns auto-fail and re-dispatch;
every task ends with a decision report (why, what, trade-offs, risks, test
results) in `.loki/logs/decisions/`. Input guardrails block (scope, injection,
constraints), output guardrails validate (code quality, spec compliance, no
secrets), tripwires halt execution; human escalation triggers on retry_count
> 3, payments/auth/pii domains, confidence < 0.6, wall time over 3× expected,
or tokens over 80% of budget. Production patterns bound autonomous runs to
3–5 steps before human review, with confidence-based routing, deterministic
rule-based validation rather than LLM-as-judge, manually curated context, and
sub-agents used for context isolation. Explore-Plan-Code, constitutional
self-critique against 8 principles, hierarchical planner/executor reasoning,
and debate verification for architecture and security decisions come from the
lab-research patterns. Enterprise features are **off by default** (2.19.1) and
opt-in: staged autonomy (plan approved via `.loki/signals/PLAN_APPROVED`),
JSONL audit logging, blocked commands (`rm -rf /`, `dd if=`, `mkfs`, fork
bomb), parallel-agent limit, and `LOKI_ALLOWED_PATHS` restrictions. A resource
monitor checks CPU and memory every 5 minutes against 80% thresholds, writes
`.loki/state/resources.json`, and the loop throttles spawning on warnings.
Efficiency is tracked per task in `.loki/metrics/` with outcome, efficiency
and preference rewards weighted 60/25/15, agent counts scaled by classified
complexity (1 agent trivial to 12 critical, within the 10-parallel cap), and
metrics for correlation ID, tool reliability, recovery rate and goal
adherence, evaluated across technical, human, safety and economic axes.

**Planning, specs and tooling.** Spec-driven development: an OpenAPI 3.1 spec
in `.loki/specs/` is written before code and outranks PRD, code and docs, with
contract tests first and Mermaid diagrams required for complex features.
Plan Mode (research, plan with no code, approval, then implement) covers
multi-file and architecture work. The engineering, operations and business
swarms are exposed as MCP servers, with external GitHub, Playwright and Notion
MCP; UI features are not complete until verified through Playwright browser
automation (which cannot see browser-native alert modals). Pre/post-tool hooks
block bad writes and auto-run type checks and formatters. The target project's
`AGENTS.md` is read for context. The built-in dashboard (default
`http://127.0.0.1:57374`, `LOKI_DASHBOARD`/`LOKI_DASHBOARD_PORT` to control)
shows the task Kanban and an active-agents grid with model, status, current
work and runtime, refreshing every 3 seconds; `.loki/STATUS.txt` updates every
5 seconds. Eleven SDLC test phases (unit, API, E2E, security, integration,
code review, web research, performance, accessibility, regression, UAT) are on
by default and individually skippable via `LOKI_PHASE_<NAME>=false`. Timeouts
run 10 minutes for builds, 15 for tests, 30 for deploys, with heartbeat-based
stuck-agent detection; the task queue provides priority scheduling, retry
backoff, a dead-letter queue, idempotency keys and file locking, and circuit
breakers isolate per-type failures. Deployment targets span Vercel, Netlify,
Railway, Render, AWS, GCP, Azure and Kubernetes.

**Benchmarks (January 2026, self-reported).** HumanEval: Loki multi-agent
162/164 (98.78%) vs direct Claude 161/164 (98.17%) and MetaGPT 85.9–87.7%.
SWE-bench Lite: 299/300 (99.67%) — that is *patch generation*, matching the
direct-model baseline, not issue resolution. The benchmark runner
(`benchmarks/run-benchmarks.sh --execute`, with `--loki`, `--limit`, `--model`,
`--timeout`, `--parallel`) and SWE-bench submission preparation (trajectory
logs, `prepare-submission.sh`) are upstream-only in this copy. An audit of external
projects at 2.35.1 found no critical missing features and rejected LSP/AST
integration, a knowledge graph, and WAL-based storage as complexity without
core value.

## How it got here

- **2025-12-27 — 1.0.0–2.3.0:** initial release (37 types, task queue, circuit
  breakers, checkpoint recovery); example PRDs and a 53-test suite; autonomous
  wrapper with auto-resume, then the unified `autonomy/run.sh`; optional Vibe
  Kanban dashboard.
- **2025-12-28 — 2.4.0–2.7.0:** live streaming output and the built-in
  dashboard; 11 SDLC test phases; codebase-analysis mode when no PRD exists.
- **2025-12-29–31 — 2.8.0–2.10.1:** rate-limit-aware waiting; queue-file task
  tracking; perpetual Ralph Wiggum mode with completion promise; ledger/
  handoff/learnings memory; three release-zip formats.
- **2026-01-02 — 2.11.0–2.16.0:** CONTINUITY.md protocol; quality-control
  principles and decision reports; spec-driven development and MCP; Claude
  Code best practices (CLAUDE.md, Plan Mode, hooks); SKILL.md dedup; model
  selection strategy with parallel Haiku.
- **2026-01-04 — 2.17.0–2.19.0:** git checkpoints, agent lineage and
  constitution; RARV self-verification and Mistakes & Learnings; corrected
  model defaults and "37 types" wording; agent dashboard; resource monitoring;
  benchmark infrastructure, enterprise security and cross-project learnings
  (defaults turned off in 2.19.1).
- **2026-01-05–06 — 2.20.0–2.28.0:** benchmark execution, then HumanEval and
  SWE-bench results direct and multi-agent, submission support; episodic/
  semantic/procedural memory, blind review and devil's advocate; ToolOrchestra
  efficiency and reward system.
- **2026-01-07–08 — 2.29.0–2.35.0:** research-pattern waves — multi-agent best
  practices, OpenAI guardrails/tripwires/fallbacks, DeepMind/Anthropic
  constitutional and debate patterns, HN production patterns, run.sh bug
  fixes and acknowledgements, AWS direct-vs-supervisor routing, Anthropic
  harness patterns (one feature at a time, Playwright verification).
- **2026-01-11 — 2.35.1:** audit of 11 external projects; nothing critical missing,
  three additions evaluated and rejected.

## Detail Files

- `~/workspace/custom-skills/loki-mode/CHANGELOG-HISTORY.md` — condensed
  per-version record for every release 1.0.0–2.35.1: what each added or fixed,
  superseded intermediate benchmark runs, research source lists, env vars,
  file paths and migration notes. Open it with `muse.read` when a question is
  about a specific version, an older behaviour, or where a pattern came from;
  the summary above is enough for current behaviour.
