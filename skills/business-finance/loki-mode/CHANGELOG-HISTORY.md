# Loki Mode — Version History (detail)

Condensed per-version record behind `CHANGELOG.md`, newest first: what each
release added, fixed, or superseded, including intermediate results and
source lists. Versions run 1.0.0 (2025-12-27) to 2.35.1 (2026-01-11), with no
2.34.x entry; upstream is `github.com/asklokesh/loki-mode`.

## 2.35.1 — 2026-01-11 — External research audit
Eleven sources reviewed (worldview plugin, trails.pieterma.es, oh-my-claude-sisyphus,
mihaileric.com "Emperor Has No Clothes", effectphp, camel-ai SETA, rush86999/atom,
penberg agentfs, npm-agentskills, tinycode, agentlint); conclusion: no critical
features missing. Evaluated and rejected: LSP/AST integration (specialized,
complexity without core value), knowledge graph (overkill for a CLI skill),
WAL-based storage (git checkpoints already serve the purpose). Bootstrap and
task-queue tests then passed 8/8 each.

## 2.35.0 — 2026-01-08 — Anthropic harness patterns
Sources: Anthropic "Effective Harnesses for Long-Running Agents", Claude Agent
SDK overview. One feature at a time (Core Autonomy Rule #7); Playwright MCP E2E
verification before a feature counts complete (cannot detect browser-native
alert modals); Task `run_in_background` (output file, truncated to 30K chars)
and `resume`. Release workflow switched to gh CLI for atomic releases.

## 2.33.0 — 2026-01-08 — AWS routing modes
Source: AWS multi-agent orchestration guidance. Direct routing for simple
single-domain tasks (straight to a specialist, Haiku) vs supervisor mode for
complex multi-step work; context depth varies by mode; 10-agent supervisor
limit matches `MAX_PARALLEL_AGENTS=10`. ACKNOWLEDGEMENTS.md gained an AWS
section with 4 citations.

## 2.32.1 — 2026-01-08 — run.sh bug fixes
Five fixes: dashboard killed when run.sh edited mid-session (bash reads scripts
incrementally — now self-copies to `/tmp/loki-run-PID.sh` before exec); PRD
quotes breaking Python literals (context now passed via `LOKI_CONTEXT` env var);
deprecated `datetime.utcnow()`; `log_warning` name mismatch (alias added);
CPU showing absurd percentages (now parses idle% from `top`). Added Protected
Files section and Rule #6 (never edit run.sh while running).
`ACKNOWLEDGEMENTS.md` added: 50+ sources (Anthropic 8, DeepMind 7, OpenAI 12,
academic 9, HN 7 + 4 Show HN, contributors); README acknowledgements expanded.

## 2.32.0 — 2026-01-07 — HN production patterns
Six HN threads analysed. New `references/production-patterns.md`: human-in-the-loop
("zero companies without humans in loop"), narrow scope 3–5 steps before
review, confidence routing, deterministic outer loops over LLM-as-judge,
context curation ("less context is more" — Simon Willison), sub-agent
isolation, event-driven orchestration, policy-first enforcement.

## 2.31.0 — 2026-01-07 — DeepMind + Anthropic patterns
Sources: SIMA 2, Gemini Robotics 1.5, Dreamer 4, debate/amplified oversight,
Constitutional AI, Building Effective Agents, Claude Code best practices,
sleeper agents, alignment faking. New `references/lab-research-patterns.md`
(world-model training, self-improvement loop, hierarchical reasoning, debate,
constitutional self-critique, defection probes, Explore-Plan-Code, thinking
levels think < think hard < ultrathink). SKILL.md gained an 8-principle
constitution for self-critique (separate from CONSTITUTION.md's 5 principles,
2.17.0) and debate verification for architecture/security decisions.

## 2.30.0 — 2026-01-07 — OpenAI agent patterns
Sources: Agents SDK, Practical Guide to Building Agents, AGENTS.md spec, Deep
Research system card, chain-of-thought monitoring, Agentic AI Foundation. New
`references/openai-patterns.md`: tracing spans (agent, generation, function,
guardrail, handoff), guardrails/tripwires (blocking vs parallel), handoff
callbacks, multi-tier fallbacks, confidence escalation, AGENTS.md integration,
session state. Escalation triggers: retry_count > 3,
domain in payments/auth/pii, confidence < 0.6, wall time > 3× expected,
tokens > 80% of budget. Guardrails also added to `quality-control.md`, tracing
spans to `tool-orchestration.md`.

## 2.29.0 — 2026-01-07 — Multi-agent best practices
15+ papers/guides (Anthropic, Stanford/Harvard demo-to-deployment gap, Maxim,
UiPath, arXiv 2512.12791, 2506.02064). New metrics: `correlation_id`,
`tool_reliability_rate`, `recovery_rate`, `goal_adherence`; single-responsibility
agents; evaluation across technical/human/safety/economic axes; model roles
clarified (Opus planning, Sonnet development, Haiku tests/monitoring).

## 2.28.0 — 2026-01-06 — ToolOrchestra efficiency system
Source: NVIDIA ToolOrchestra (GAIA #1, 37.1% HLE, ~70% cost reduction vs GPT-5).
New `references/tool-orchestration.md`: efficiency metrics under
`.loki/metrics/` (efficiency/, rewards/, dashboard.json 7-day summary);
three rewards (outcome +1/0/−1, efficiency 0–1, preference from commit/revert/
edit) weighted 60/25/15; complexity tiers from trivial (1 agent, haiku, skip
review) through moderate (4, sonnet, 3-way) to critical (12, opus, exhaustive
+ human checkpoint), classified by file scope, change type and domain;
tool-usage analytics; collect→analyse→adapt→validate loop with A/B testing.

## 2.27.0 — 2026-01-06 — 2025 research enhancements
Sources: awesome-agentic-patterns, collaboration survey (arXiv 2501.06322),
CONSENSAGENT, GoalAct, A-Mem/MIRIX, Multi-Agent Reflexion, Iter-VF.
Episodic/semantic/procedural memory with consolidation and Zettelkasten
linking; blind review + devil's advocate + heterogeneous teams (claimed 30%
fewer false positives); hierarchical planning (claimed 12% improvement);
Iter-VF verify-the-answer-only, fresh-context retry. New
`references/advanced-patterns.md`, `references/memory-system.md`.

## 2.26.0 — 2026-01-05 — SWE-bench submission support
Trajectory logging to `trajs/`; per-problem `logs/` (`patch.diff`,
`report.json`, `test_output.txt`); submission template (`metadata.yaml`,
`README.md`); `./benchmarks/prepare-submission.sh` converts results to official
format with JSONL predictions and a checklist.

## 2.25.0 — 2026-01-05 — SWE-bench, Loki multi-agent
299/300 patches generated (99.67%), matching the direct-Claude baseline, via
Architect→Engineer→QA→Reviewer with RARV; 3.5 hours; 1 failure. Architect
timeout raised 60s→120s, Reviewer 30s→60s.

## 2.24.0 — 2026-01-05 — HumanEval, Loki multi-agent
162/164 passed (98.78%) vs direct Claude 98.17% and MetaGPT 85.9–87.7%. RARV
recovered HumanEval/38 and /132; /32 and /50 failed after 3 attempts; average
1.04 attempts; 45.1 minutes. Added `--loki` and `--retries N` benchmark flags
and Architect/Engineer/QA/Reviewer/Engineer-Fix benchmark agents.

## 2.23.0 / 2.22.0 / 2.21.0 — 2026-01-05 — Direct-model benchmarks (superseded)
Full SWE-bench Lite direct run: 299/300 patches (99.67%, Claude Opus 4.5,
6.17 hours); earlier 50-problem subset: 50/50 (56.9 minutes). HumanEval direct:
161/164 (98.17%, 21.1 minutes) after fixing an indentation bug where solutions
returned unindented function bodies (pass rate had been ~2%). Results under
`benchmarks/results/<timestamp>/`; competitive analysis updated each time.
These are the baselines 2.24.0/2.25.0 compare against — patch generation, not
issue resolution.

## 2.20.0 — 2026-01-05 — Benchmark execution mode
`benchmarks/run-benchmarks.sh` gained `--execute` (actually run problems vs
setup only), `--limit N`, `--model`, `--timeout` (default 120s), `--parallel`.
HumanEval: 164 problems, solutions saved, compared to MetaGPT baseline.
SWE-bench Lite: 300 issues, patches and harness-compatible predictions saved.

## 2.19.1 — 2026-01-05 — Enterprise defaults off
All enterprise features off by default (`LOKI_AUDIT_LOG` true→false) so
behaviour with `--dangerously-skip-permissions` is unchanged; opt-in only.
Supersedes the defaults implied by 2.19.0.

## 2.19.0 — 2026-01-04 — Enterprise security, cross-project learning
Prompted by competitive analysis vs Claude-Flow, MetaGPT, CrewAI, Cursor, Devin
(see `docs/COMPETITIVE-ANALYSIS.md`; its star counts and valuations are from
then). Benchmark runner infrastructure and enterprise features in run.sh: staged autonomy (`LOKI_STAGED_AUTONOMY`, plan in
`.loki/plans/current-plan.md`, waits for `.loki/signals/PLAN_APPROVED`), audit
logging (`LOKI_AUDIT_LOG`, JSONL at `.loki/logs/audit-YYYYMMDD.jsonl` with
SESSION_START/END, AGENT_SPAWN, TASK_COMPLETE), command blocking
(`LOKI_BLOCKED_COMMANDS`; defaults `rm -rf /`, `dd if=`, `mkfs`, fork bomb),
parallel limit (`LOKI_MAX_PARALLEL_AGENTS=10`), path restrictions
(`LOKI_ALLOWED_PATHS`, empty = all allowed). Cross-project learnings in
`~/.loki/learnings/` (patterns/mistakes/successes `.jsonl`), extracted from
CONTINUITY.md at session end and read at RARV REASON via
`.loki/state/relevant-learnings.json`.

## 2.18.5 — 2026-01-04 — Resource monitoring
Background monitor checks CPU/memory every 5 minutes
(`LOKI_RESOURCE_CHECK_INTERVAL=300`, thresholds
`LOKI_RESOURCE_CPU_THRESHOLD`/`_MEM_THRESHOLD` default 80%), writes
`.loki/state/resources.json`; RARV REASON throttles agent spawning on warnings.
macOS (`top`, `vm_stat`) and Linux (`free`). Prompted by a user whose machine
became unusable under parallel agents and needed a hard restart.

## 2.18.4 — 2026-01-04 — README restructure
README refocused on value proposition, Why Loki Mode comparison, dashboard
section, 5-step quick start. `INSTALLATION.md` split out; `docs/screenshots/`
added with capture specs for the two dashboard screenshots.

## 2.18.3 — 2026-01-04 — 37 types, not 37 agents
Corrected misleading "37 agents" wording everywhere: 37 specialized types,
dynamically spawned — a todo app might use 5–10 agents, a complex startup 100+
(multiple instances per type).

## 2.18.2 — 2026-01-04 — Agent monitoring dashboard
Active-agents grid (ID, type, model badge, status, work, runtime, tasks),
3s refresh; `update_agents_state()` aggregates `.agent/sub-agents/*.json` into
`.loki/state/agents.json` every 5s.

## 2.18.1 — 2026-01-04 — Model defaults, RARV in run.sh
Sonnet marked DEFAULT for standard implementation, Haiku optimization-only,
Opus complex-only (earlier docs implied Haiku default). run.sh caught up with
SKILL.md: `rar_instruction` became `rarv_instruction` with the VERIFY step,
Mistakes & Learnings read at REASON, git-checkpoint rollback on failure.

## 2.18.0 — 2026-01-04 — RARV and self-learning
RAR became RARV (Reason→Act→Reflect→Verify): automated tests after every
change, fail→learn→update CONTINUITY.md→retry, rollback to last good git
checkpoint. "Mistakes & Learnings" section added to CONTINUITY.md
(error→root cause→prevention, timestamped per agent). Extended-thinking
guidance per model. Inspired by Boris Cherny's setup; the "2–3x quality"
figure is his observed result, quoted, not measured here.

## 2.17.0 — 2026-01-04 — Git checkpoints, lineage, constitution
Automatic `[Loki]` git commit per completed task with agent metadata and SHA
tracking. Agent lineage: `.agent/sub-agents/` context files (inherited context
immutable, agent context mutable), `.agent/lineage.json` spawn tree, decision
and question logs. `autonomy/CONSTITUTION.md`: 5 inviolable principles,
per-role contracts, YAML quality gates, runtime invariants, amendment process.
Mermaid diagrams required in `.loki/specs/diagrams/` for complex features
(3+ steps, architecture, state machines, integrations). Machine-readable rules
in `.loki/rules/` (`pre-commit.schema.json`, `quality-gates.yaml`,
`agent-contracts.json`, `invariants.ts`). No breaking changes. Inspired by
Ivan Steshov and Addy Osmani.

## 2.16.0 — 2026-01-02 — Model selection strategy
Haiku/Sonnet/Opus selection table with speed/cost matrix and 10 Haiku task
categories; parallel Haiku examples (one agent per test file/module/directory;
illustrative arithmetic: 50 test files 25 min sequential Sonnet → 3 min
parallel Haiku); model parameter added to all dispatch templates.

## 2.15.0 — 2026-01-02 — SKILL.md orientation and dedup
Quick Reference (first steps, key files, decision tree, SDLC flow, patterns,
troubleshooting), table of contents, duplicated templates replaced by single
canonical versions.

## 2.14.0 — 2026-01-02 — Claude Code best practices
CLAUDE.md codebase summary generated on bootstrap and auto-updated; three memory
levels (project committed, per-agent ledgers not, global rules committed —
later refined by 2.27.0); Plan Mode (research→plan, no code→approval→
implement); thinking mode via "Ultra think"; hooks in `.loki/hooks/` (pre-tool
block with exit 2, post-tool typecheck/format, deduplication hook); 3-step,
TDD, and performance workflows (Chalk 3.9x example); `.loki/plans/` added.

## 2.13.0 — 2026-01-02 — Spec-driven development, MCP
OpenAPI 3.1 spec written before code in `.loki/specs/openapi.yaml`; precedence
spec > PRD, code, docs; Spectral validation; generated types/SDK/stubs/docs;
contract tests first, Schemathesis fuzzing; spec semver with 6-month
deprecation. MCP: engineering, operations and business swarms as servers,
orchestrator as client, `.loki/mcp/` with servers/, orchestrator.ts,
registry.yaml; external GitHub, Playwright, Notion MCP. Architecture phase
became spec-first.

## 2.12.0 — 2026-01-02 — Quality control principles
GitHub "Speed Without Control": static analysis (CodeQL, linters, types,
complexity ≤15/function, secret scanning) before AI review; structured dispatch
(GOAL/CONSTRAINTS/CONTEXT/OUTPUT FORMAT); per-task decision documentation in
`.loki/logs/decisions/`; AI-slop auto-fail and re-dispatch; task schema
`payload.goal/constraints/context`, `result.decisionReport`.
Described then as 5 quality-gate categories (2.35.1 says 7 gates).

## 2.11.0 — 2026-01-02 — CONTINUITY.md protocol
`.loki/CONTINUITY.md` as working memory, read at the start and updated at the
end of every cycle (active goal/task, last 5 completed, next actions, blockers,
decisions, files in play). Hierarchy then: CONTINUITY > ledgers > handoffs >
learnings > rules.

## 2.10.1 — 2026-01-01 — Release artifacts
Three zips: `loki-mode-X.X.X.zip` (Claude.ai, SKILL.md at root),
`loki-mode-api-X.X.X.zip` (API console, `loki-mode/SKILL.md` wrapper),
`loki-mode-claude-code-X.X.X.zip` (Claude Code).

## 2.10.0 — 2025-12-31 — Context memory management
Inspired by Continuous-Claude-v2: ledgers (`.loki/memory/ledgers/`), handoffs,
session learnings, compound rules promoted to `.loki/rules/`, context-clear
signal (`.loki/signals/CONTEXT_CLEAR_REQUESTED`); wrapper injects ledger/handoff
context on resume. Philosophy: reset cleanly with memory preserved rather than
degrade through compaction.

## 2.9.1 — 2025-12-31 — Immediate continuation
Successful iterations (exit 0) continue immediately; exponential backoff only
on errors/rate limits (previously 17+ minute waits).

## 2.9.0 — 2025-12-31 — Ralph Wiggum perpetual mode
Products never "complete": perpetual improvement loop, interactive safety gates
stripped, loop continues even if Claude claims completion. Stops only on
`LOKI_MAX_ITERATIONS` (default 1000), user interrupt, or exact completion
promise (`LOKI_COMPLETION_PROMISE`, output as
"COMPLETION PROMISE FULFILLED: <text>"); `LOKI_PERPETUAL_MODE` ignores all
completion signals. Superseded 2.5.0's finalized/growth-loop completion
detection. SKILL.md rewritten for this philosophy.

## 2.8.1 — 2025-12-29 — Queue files, not TodoWrite
Dashboard showed all zeros because TodoWrite was used; SKILL.md now requires
`.loki/queue/*.json` and prohibits TodoWrite for task tracking.

## 2.8.0 — 2025-12-29 — Rate-limit detection
Parses "resets Xam/pm" from output, waits until reset + 2 minute buffer,
human-readable countdown, longer intervals for multi-hour waits.

## 2.7.0 — 2025-12-28 — Codebase analysis mode
No PRD: auto-detect `PRD.md`/`REQUIREMENTS.md`/`SPEC.md`/`PROJECT.md` (and docs
variants), else analyse the codebase (structure, manifests, README, entry
points) and generate `.loki/generated-prd.md` with inferred requirements, gaps,
and recommended improvements, then run the SDLC. Dashboard 404s fixed by
serving from `.loki/` root at `/dashboard/index.html`.

## 2.6.0 — 2025-12-28 — SDLC testing phases
11 phases, all on by default, each skippable via `LOKI_PHASE_<NAME>=false`:
UNIT_TESTS, API_TESTS, E2E_TESTS, SECURITY (OWASP, auth, dependency audit),
INTEGRATION (SAML/OIDC/Entra/Slack/Teams), CODE_REVIEW (3 parallel reviewers),
WEB_RESEARCH, PERFORMANCE, ACCESSIBILITY (WCAG 2.1 AA), REGRESSION, UAT.

## 2.5.0 — 2025-12-28 — Streaming output, built-in dashboard
`--output-format stream-json --verbose` with a Python parser showing text,
`[Tool: name]`, `[Session complete]` live. Dependency-free HTML dashboard
auto-starting at `http://127.0.0.1:57374`, Kanban columns, 3s refresh,
`LOKI_DASHBOARD=false` to disable, `LOKI_DASHBOARD_PORT` to configure;
`.loki/COMPLETED` marker detection. (Its finalized/growth-loop completion
detection was superseded by 2.9.0.)

## 2.4.0 — 2025-12-28 — Live output, status monitor
Pseudo-TTY streaming via `script` (superseded by 2.5.0 stream-json);
`.loki/STATUS.txt` updated every 5 seconds (phase, task counts); Vibe Kanban
auto-launch replaced by the status monitor.

## 2.3.0 — 2025-12-27 — Unified autonomy runner
`autonomy/run.sh`: prerequisite checks (Claude CLI, Python, Git, curl, Node,
jq), skill-install verification, `.loki/` init, auto-resume, backoff with
jitter, state persistence. `scripts/loki-wrapper.sh` deprecated but working.

## 2.2.0 — 2025-12-27 — Vibe Kanban integration
Optional visual dashboard: `integrations/vibe-kanban.md`,
`scripts/export-to-vibe-kanban.sh`, task/phase-to-column mapping. Superseded as
the primary dashboard by 2.5.0's built-in one.

## 2.1.0 — 2025-12-27 — Autonomous wrapper
`scripts/loki-wrapper.sh`: monitors Claude Code, auto-resumes on rate limits/
interruptions, exponential backoff with jitter (`LOKI_MAX_RETRIES`,
`LOKI_BASE_WAIT`, `LOKI_MAX_WAIT`), state in `.loki/wrapper-state.json`,
completion via orchestrator state or `.loki/COMPLETED`, SIGINT/SIGTERM traps.

## 2.0.3–2.0.1 — 2025-12-27 — Packaging and install docs
Release zips fixed to contain a `loki-mode/` folder with only essential files;
per-platform install instructions (Claude.ai vs Claude Code vs git clone vs
minimal curl) and verification steps.

## 2.0.0 — 2025-12-27 — Examples, tests, timeouts
Four example PRDs (simple-todo-app, api-only, static-landing-page,
full-stack-demo). Test suite: 53 tests in 6 files (bootstrap 8, task-queue 8,
circuit-breaker 8, agent-timeout 9, state-recovery 8, wrapper 12) plus
`tests/run-all-tests.sh`, macOS-compatible via Perl timeout fallback. Timeouts
(build 10 min, test 15, deploy 30), heartbeat stuck detection, watchdog,
SIGTERM/SIGKILL termination.

## 1.1.0 / 1.0.1 — 2025-12-27
macOS bootstrap fixes (`uuidgen` vs `/proc/sys/kernel/random/uuid`, `sed -i ''`),
real GitHub username, README formatting. (Its "37 agents" wording was corrected
by 2.18.3.)

## 1.0.0 — 2025-12-27 — Initial release
37 specialized agent types across swarms — Engineering 8 (frontend, backend,
database, mobile, API, QA, perf, infra), Operations 8 (devops, security,
monitor, incident, release, cost, SRE, compliance), Business 8 (marketing,
sales, finance, legal, support, HR, investor, partnerships), Data 3 (ML,
engineering, analytics), Product 3 (PM, design, techwriter), Growth 4 (hacker,
community, success, lifecycle), Review 3 (code, business, security).
Distributed task queue (priority, retry backoff, dead-letter queue,
idempotency keys, file locking); per-type circuit breakers; phases bootstrap →
discovery → architecture → infrastructure → development → QA → deployment →
business operations → growth loop (nine listed under an "8 phases" heading);
parallel 3-reviewer code review; checkpoint recovery with orphaned-task
re-queue; deployment to Vercel/Netlify/Railway/Render, AWS, GCP, Azure,
Kubernetes; `references/agents.md`, `deployment.md`, `business-ops.md`. QA
described then as 14 quality gates (2.35.1 says 7).
