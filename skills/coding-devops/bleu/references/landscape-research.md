# Landscape Research

Evidence behind this skill's design choices: how frontline teams implement the patterns bleu borrows, what worked, and what did not. Read this for the citation behind a choice or to justify a recommendation against an alternative. Examples, study specifics, and attributed statistics live in the detail files at the end; re-fetch canonical sources before relying on any number.

## Conclusions that shape the skill

- **Start simpler than you think.** Most blueprints need only the base file-only workflow (Phases 0–7). Reach for `claude-code-integration.md` when the workspace will be revisited frequently, `advanced-architecture.md` only when substantial and maintainable. Agent teams, graphs, schema-as-code, multimodal ingest, and observability are for cases where they pay off, not defaults.
- **Structure pays off at size.** Planning before code expands the safe delegation window from 10–20 minute tasks to multi-hour features (EPAM). For a small bug fix that structure is overhead; for greenfield or multi-month work it keeps the user in control. Phase 0 makes this sizing call — never ~38 action points for a one-day task.
- **The bookkeeping is the point.** "The tedious part of maintaining a knowledge base is not the reading or the thinking — it's the bookkeeping… Humans abandon wikis because the maintenance burden grows faster than the value. LLMs don't get bored, don't forget to update a cross-reference, and can touch 15 files in one pass."
- **Separate the evaluator from the producer.** Agents asked to judge their own work confidently praise mediocre output. Proposer–validator separation (Curator vs Auditor, and neither doubling as Linter) is enforced in production systems for this reason.
- **Audit the harness as models improve.** "Are you running complex context management because the model actually needs it, or because you designed the system six months ago when the model did need it?" Over-engineered orchestration wastes tokens, adds latency, and introduces failure points the current model could handle alone.

## 1. Markdown wiki over RAG

The pattern: an LLM acts as research librarian, compiling raw materials into an interlinked markdown wiki instead of chunking + vector search.

- **Coverage tags** on every compiled section tell the agent when to trust the wiki (from `ussumant/llm-wiki-compiler`): `[coverage: high]` trust it and skip raw files; `[coverage: medium]` good overview, check raw sources for granular questions; `[coverage: low]` incomplete, defer to raw. The same plugin reports roughly 10× context reduction per session (INDEX + 2 topic articles instead of 13+ raw files).
- **Topic vs concept articles.** Topic articles are factual — one per concept across raw materials. Concept articles are interpretive, span 3+ topics ("what does this pattern mean?"), and are generated automatically into `wiki/concepts/`.
- **Layers and directories.** Three layers: raw / wiki / schema, where schema is an explicit file (`CLAUDE.md`, `AGENTS.md`, `schema.md`) defining structure, citation rules, ingest, Q&A, and linting — what makes a disciplined wiki maintainer. Three directories: `raw/` (immutable sources), `wiki/` (LLM-compiled and maintained), `outputs/` (query responses and reports, so every query leaves an auditable record). For bleu, `blueprint/outputs/` holds what the human asked the wiki to produce; the compiler does not write there.
- **Contamination control.** Obsidian's founder advises a separate "agent playground" vault so LLM content does not contaminate the high-signal personal vault. For bleu: human-authored docs (READMEs, committed ADRs) stay separate from `blueprint/`, the LLM's domain. "You rarely ever write or edit the wiki manually." The human sources, steers, and asks; hand-editing `blueprint/plan/` means the workflow has gone wrong.
- **Trust and audit.** "Confluence pages don't silently rewrite themselves. An LLM wiki can. Human audit checkpoints are non-negotiable." For bleu: every Curator cycle produces a reviewable diff, git auto-commits provide the recoverable trail, the index health score the rollup, reflection escalations the human checkpoint.
- **Citation accuracy.** Compiling a PDF into a wiki article loses precise page numbers unless explicitly instructed to preserve them; the model paraphrases by default and cannot link a claim back to "page 47, paragraph 3" on its own. Research-heavy blueprints must mandate page-level provenance (see `research-and-citations.md`).

## 2. CLAUDE.md / AGENTS.md — lean or absent

ETH Zurich's AGENTbench (Feb 2026, https://arxiv.org/abs/2602.11988) is the first rigorous test of repository context files: 138 real Python tasks from 12 less-popular repositories with maintainer-committed context files, four agents, three conditions (none / LLM-generated / human-written).

- LLM-generated context files **reduce task success by ~3%** on average versus no file.
- Context files of any kind **increase inference cost 14–22%** (2–4 extra tool calls per task).
- Human-written files give a marginal **~4% improvement** — and still incur the cost.
- Context files do not help agents find files faster; agents follow the instructions faithfully, but the broader exploration triggered does not improve outcomes.
- Claude Code loads CLAUDE.md with a reminder that it may not be relevant and should be ignored unless highly relevant (HumanLayer) — the more bloated the file, the more likely it is ignored.

Rules that follow:

- **Start with no `CLAUDE.md`.** README and existing docs are enough for most tasks.
- **Add rules iteratively, only for recurring failures** — a pattern, not a one-off mistake.
- **Write for the gap, not the overview.** Tool choices that diverge from defaults (`use uv, not pip`), non-obvious test configurations, custom build commands. Skip everything inferable from `package.json`, `pyproject.toml`, `README.md`, `tsconfig`.
- **Target under 150 lines.** Frontier models follow ~150–200 instructions reliably and the system prompt already spends ~50.
- **Hooks over instructions for anything that must happen every time** (see §7).
- **Delete most of what `/init` generates** — obvious filler competes for attention with the work.
- The hidden value is forcing articulation: writing the schema rules makes implicit conventions explicit, which helps future humans as much as the agent.

AGENTS.md was donated to the Agentic AI Foundation (AAIF) under the Linux Foundation in December 2025, alongside MCP and Goose, and is becoming the cross-tool standard; for multi-tool teams, `CLAUDE.md` as a symlink to `AGENTS.md` prevents drift. Context files can sit at any directory level; the file closest to the file being edited wins, and more deeply nested files take precedence in conflicts.

## 3. Harnesses for long-running agents

Anthropic's engineering posts are the canonical reference. Core problem: agents work in discrete sessions with no memory of the last, like shift engineers arriving with no memory of the previous shift. https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

- **Initializer + coding agent.** The initializer runs only first, setting up feature list, git repo, and progress file (`claude-progress.txt`). The coding agent runs every later session: reads progress and feature list, advances one feature, updates progress, leaves a clean state (mergeable, documented, no major bugs). Same agent, different initial prompts.
- **Failure modes.** Premature completion (declaring done at ~60%) is mitigated by the feature list the agent must walk through. Context anxiety (wrapping up early near a believed limit) is mitigated by resets plus structured handoffs.
- **Reset vs compaction.** Reset: clean slate plus handoff artifact — solves anxiety, adds complexity, overhead, latency. Compaction: summarize in place — preserves continuity, does not fix anxiety. Newer larger-window models favor compaction; anxiety-prone models need resets.
- **Planner / generator / evaluator.** The GAN-inspired follow-up (https://www.anthropic.com/engineering/harness-design-long-running-apps) makes the evaluator a separate agent with explicit criteria and tools to test the running app — production backing for proposer–validator separation in `advanced-architecture.md`.
- **Bleu mapping.** Phases 0–1 are the initializer, 2–6 the coding agent. `index.md` plus `.telemetry/health.md` are the progress file (surfaced first by the SessionStart hook); `action-points/` plus its README dependency graph are the feature list; "clean state" means each Curator cycle ends with `index.md` updated, referenced files existing, lint clean or violations in `.reflection/proposals/`.

## 4. Spec-driven development

GitHub Spec Kit, AWS Kiro, and BMAD-METHOD converge on similar shapes. Spec Kit is the reference mapping: **Constitution → Specify → Clarify → Plan → Tasks → Implement** — non-negotiable principles (stack versions, naming, layering, allowed/forbidden libraries, auth/logging/accessibility), requirements with acceptance criteria, explicit clarification before planning, technical plan, reviewable tasks, implementation within those constraints, human approval at each phase. The bleu blueprint is a high-fidelity Specify + Plan output for Implement (see `handoff-formats.md`).

- **Size the workflow to the work.** Martin Fowler found Kiro turning a small bug fix into 4 user stories with 16 acceptance criteria — "a sledgehammer to crack a nut." Bleu's ~38 action points are a granularity guideline, not a quota; small projects get fewer.
- **Living spec beats static spec.** Static-spec tools (Spec Kit, BMAD, Kiro) structure requirements upfront but drift from implementation within hours without manual reconciliation. Living-spec platforms keep docs synchronized as agents work. The bleu wiki should be living: the Curator's compile mode is the synchronization mechanism and coverage tags make divergence visible.

## 5. Agent patterns and multi-agent production lessons

Anthropic's decision tree ("Building Effective Agents", https://www.anthropic.com/research/building-effective-agents): single well-defined task → single specialist (the default, ~70% of tasks); clear sequential steps → prompt chaining; independent parallel subtasks → sectioning, or voting when consensus is needed; dynamic subtasks → orchestrator-workers; iterative refinement with clear criteria → evaluator-optimizer; open-ended exploration → autonomous agent. Escalate only when the simpler pattern demonstrably fails; most teams over-architect.

- **Tools before orchestration.** Anthropic spent more time on tool interfaces than prompts for SWE-bench. Invest in clear schemas, sensible defaults, and useful error messages before adding agents.
- **Ground truth over LLM opinion.** Validate with test results, compiler output, linters, type checkers. The Auditor consults `.claude/rules/blueprint-schema.md` and actual filesystem state, not vibes. The Curator + Auditor loop is the evaluator-optimizer pattern, and it only works because the schema supplies clear evaluation criteria.
- **File-based pipelines work.** PubNub's production pipeline (pm-spec → architect-review → implementer-tester) uses status slugs (`READY_FOR_ARCH`, `READY_FOR_BUILD`, `DONE`) as a visible state machine, with hooks suggesting the next step and a person explicitly running it: "Repeatable progress, less chaos." Pick one repo, one slug, run it end-to-end.
- **Fork context for messy work.** Implementer and QA subagents run in forked contexts — tests, giant diffs, iterative debugging — and return a clean summary, so the main conversation does not "slowly turn into a landfill."
- **Whitelist subagent tools.** Omitting `tools` grants everything. Run long subagent work in the background rather than blocking the user.

From Anthropic's multi-agent research system in production (https://www.anthropic.com/engineering/multi-agent-research-system):

- Agents are non-deterministic even with identical prompts. **Full tracing is non-optional** — bleu's `.telemetry/events.jsonl` — but monitor decision patterns (tools fired, phase durations, handoffs), not message contents.
- Best prompts are frameworks for collaboration, not rigid rules. Encode skilled-human strategies: decompose hard questions, evaluate source quality, adjust search on new information, judge depth vs breadth. The Researcher needs source-ranking guidance; Anthropic's early agents picked SEO farms over academic PDFs until heuristics were added.
- Guardrails — iteration limits, escalation paths — prevent spiraling. Manual testing remains essential: "Multi-agent systems have emergent behaviors that arise without specific programming." Test the whole cycle (lint → proposals → audit → verdicts → apply → re-lint), not agents in isolation.
- Multi-agent systems are stateful webs: deployment, rollback, and versioning need deliberate coordination.

## 6. Reflection, memory, and context

**Reflection vs Reflexion.** Reflection is any critique step — intra- or post-episode, ephemeral or persistent. Reflexion (Shinn et al.) combines Actor / Evaluator / Self-Reflection with memory bound to 1–3 experiences. Production findings: a separate evaluator beats single-model self-correction; verification works in three layers (internal consistency → RAG factual verification → separate evaluator for coherence), because internal checks fail against plausible-but-incorrect content; cheaper models can critique while stronger models produce final output; plans can be cached for common task signatures. Risks — bloat, enshrined mistakes, drift — need versioned memories, decay, confidence thresholds, and shadow-mode validation before promoting lessons. Reflexion refines incrementally; it does not escape local minima creatively.

**Memory (CoALA, Princeton 2023).** Working (context window), procedural (prompts and decision logic), semantic (facts and preferences), episodic (interaction logs). Updates are hot-path (before responding — immediate, adds latency) or background (delayed, no latency); storage is programmatic (developer-defined) or agentic (agent decides), the field moving agentic. For bleu:

- **Semantization:** episodic raw transcripts in `blueprint/raw/transcripts/` become semantic articles in `blueprint/plan/` and `blueprint/research/`; the Curator's compile mode is that transformation.
- **Strategic forgetting:** prune aggressively — older transcripts summarized and archived, semantic articles kept pristine. Not all memory is equally valuable.
- **Sleep-time computation:** agents that reorganize and consolidate during idle time perform better and cost less at query time, so the reflection cycle should run idle (Stop-hook counter or scheduled task), not inside the user's session.

**Context engineering** (Anthropic, Sept 2025): the question is "what configuration of context is most likely to generate our model's desired behavior?" — prompt engineering is a subset. Aim for the Goldilocks altitude (not brittle-hardcoded, not vague) and "the smallest possible set of high-signal tokens." Four failure modes the Curator and Auditor exist to prevent: **poisoning** (wrong information enters and compounds), **distraction** (too much past information, repeating past behavior instead of reasoning fresh), **clash** (contradictions mislead), **anxiety** (wrapping up early near a believed limit). Keep files short with critical rules early — instructions buried mid-file get lost — and prefer agentic search (glob/grep just-in-time) over pre-computed embeddings that go stale: `index.md` is a navigation aid, not a substitute for looking.

## 7. Decomposition and hooks

**Decomposition granularity.** Smaller tasks fit an agent's effective working set and succeed far more often (attributed figures in the detail file); long tasks degrade and failure rate grows faster than duration. Rules from a production task-decomposition skill, enforced by `action-point-template.md`:

- Each task addresses exactly **one concern**; split multi-concern tasks.
- **Never combine "find the problem" with "fix the problem"** — diagnosis and remediation are separate tasks.
- Each task completable in **one iteration**, roughly one context window.
- Every acceptance criterion is a **boolean check** an agent can pass or fail without human interpretation.
- Name the granularity strategy at Phase 0: coarse (3–5 action points) for a simple fix, fine (~38) for a greenfield system. Planning with a capable model and executing with cheaper ones is where the cost saving lives.

**Hooks.** The durability ladder: CLAUDE.md instructions are advisory, hooks are enforced gates that cannot be bypassed, permission rules are hard architectural constraints. "Use uv, not pip" belongs in CLAUDE.md; "run tests before commit" in a hook; "block writes to .git" in a permission rule.

- Hooks fire for subagent actions too, so safety gates compose — a subagent cannot bypass a `PreToolUse` block.
- **Block at commit time, not write time.** Let the agent finish its plan and iterate freely; enforce lint/tests at the cycle boundary (Stop hook, or a commit gate behind a test-and-fix marker), not on every edit. The Curator likewise writes intermediate states unblocked.
- Telemetry hooks run async; security and commit gates stay synchronous. `if:` filters keep hooks from firing on every tool call. Parallel dispatches that could clobber each other need worktree isolation. Hooks themselves need tests — shell scripts break silently.
- Beware the auto-format token tax: format → re-read → reason over diff → format again can burn enormous context. Keep auto-format minimal or run it between sessions.

## 8. Graphs, observability, skills — only when they pay

**Knowledge graphs.** Graphiti-style temporal graphs (real-time, hybrid semantic + keyword + traversal, incremental) suit agentic memory; batch GraphRAG suits static corpora but is expensive to index and recompute. Graphs help when relationships matter (multi-hop, blast radius); vector search suffices when chunks suffice. Add `.graph/graph.json` only with 30+ action points with overlapping dependencies, blast-radius questions, cycle detection, or a multi-agent consumer. Small linear blueprints are fine with `index.md`.

**Observability.** Five dimensions, not just reliability and cost: reliability, quality (accuracy, groundedness, relevance, tool selection, coherence), safety, cost, governance. A 200 status says nothing about semantic quality. Code-based evaluators for deterministic checks, LLM-as-judge for semantic ones, sampled continuously from production traces. Adopt OpenTelemetry LLM conventions for interoperable telemetry.

**Skills.** SKILL.md files are portable across coding agents (Claude Code, Cursor, Amp, Goose). Versioning/testing were still maturing in the research snapshot — document the version in SKILL.md, pin where behavior matters, treat reference files as the versioning unit, and verify the current spec before relying on this.

## Detail Files

- `references/landscape-wiki-context-memory.md` — wiki adopter/tooling detail, AGENTbench specifics, reflection statistics, memory-framework catalogue, context components. Open with `muse.read` to verify a wiki, context-file, reflection, or memory claim.
- `references/landscape-agents-workflows-hooks.md` — spec-driven tools, multi-agent examples/catalogues, subagent constraints, decomposition statistics, hooks at scale, simplicity quotes. Open with `muse.read` to verify a workflow, agent, decomposition, or hooks claim.
- `references/landscape-graphs-observability-sources.md` — graph costs/example, observability detail, skills versioning/testing, canonical source index. Open with `muse.read` to verify a graph, observability, or skills claim, or re-fetch a primary source.
