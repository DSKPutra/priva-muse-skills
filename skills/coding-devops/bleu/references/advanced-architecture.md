# Advanced Architecture

Read this when the blueprint should be more than a static markdown wiki — a **living, self-improving system**. Everything here is **opt-in**; the base skill (Phases 0–7, file-only) is fully usable alone. Offer as a menu; never install silently.

Seven groups, in rough order of how often they're worth turning on:

1. The reflection loop — self-improving memory with an auditor
2. Structure layers — knowledge graph + episodic/semantic split
3. The agent team — multi-agent collaboration beyond the KB Curator
4. Schema-as-code — symbolic rules the linter enforces
5. Multimodal ingest and derived outputs
6. Observability — wiki health score and telemetry
7. External integrations — MCPs for GitHub, Linear, meetings, web

Handoff modes live in `handoff-formats.md` — cross-reference, don't duplicate. Formats: `advanced-templates.md`. Design research: `advanced-research-rationale.md`.

---

## 1. The reflection loop

The base skill lints reactively (Phase 6 + mini-lints). The loop makes the wiki **self-improving**: a Reflector reads the wiki and nominates rules/connections, an **Auditor** validates them before schema promotion, the linter enforces the schema next cycle. The human approves rule changes rather than editing content — "the schema you steer."

### What the Reflector looks for

After each major phase, or on demand, the Reflector (the kb-linter subagent, §3) reads `blueprint/` and nominates:

- **New rules** — repeating patterns to codify ("every component file has a Failure Modes section — make it required").
- **New connections** — entities in multiple files not yet cross-linked.
- **Rule violations** — wiki vs its own rules ("AP-12 has no Verification section, violating R-01").
- **Promotion candidates** — `raw/` notes stabilized enough for `plan/` or `research/`.
- **Demotion candidates** — plan content the user overruled in conversation but never updated in file.
- **Context-engineering failure modes** (Anthropic/Weaviate, applied to the wiki): **Context Poisoning** — hallucinated info propagating, highest severity; **Context Clash** — contradictory descriptions, high, must reconcile; **Context Distraction** — decisions buried under accumulated detail, medium, propose summarization; **Context Anxiety** — plan over-scoped against scenarios that won't happen, medium, propose pruning. Examples in `advanced-templates.md`.

Nominations go one per file to `blueprint/.reflection/proposals/<timestamp>-<slug>.md`, with type, severity, confidence, observed evidence (paths, lines), the exact proposed change, why, and honest risk if approved and if rejected. Template in `advanced-templates.md`.

### The Auditor — an agent hook, not a manual subagent

The Auditor only validates proposals. Implement it as an **`agent` hook** on `SubagentStop` matched to `kb-linter`: when the linter finishes, the hook spawns a verifier (Read, Grep, Glob, plus Write scoped to `.reflection/` only — it never touches the wiki or proposals) that approves, rejects, or escalates each proposal. Approve when evidence is solid and the change doesn't touch architecture, data model, or the AP dependency graph; escalate those to the human as a yes/no question in `.reflection/escalations/`; reject proposals lacking file-path evidence or contradicting an existing schema rule without retiring it. Verdicts (rejections with reasons) land in `.reflection/verdicts/<id>.md`; escalations surface next session via the `SessionStart` hook (`claude-code-integration.md`). No separate `kb-auditor.md` agent file is needed, though one can be added for explicit invocation. Hook JSON in `advanced-templates.md`.

### When the Reflector runs — sleep-time computation

Ideally during the user's idle time, not in their session. In order of preference:

1. **Scheduled task** (Claude Code scheduled tasks, or cron calling `claude -p`) — midnight or whenever the user isn't working.
2. **Stop hook with a counter** — every Nth Stop (default 5; counter file in `blueprint/.reflection/`). Cheap, but adds latency to one in N sessions.
3. **On demand** — `@kb-linter run a reflection pass`. Always-available baseline.

### Proposer-validator separation is structural

The agent that wrote a proposal must not approve it: self-evaluation is a documented production failure mode (agents confidently praise their own mediocre work; separate evaluators outperform self-correction — evidence in `advanced-research-rationale.md`). Enforce it with disjoint writes: the Reflector writes proposals and cannot write verdicts; the Auditor writes verdicts and cannot write proposals. The Auditor reads the actual files a proposal references, not its summary. Verification is three-layered: Curator output discipline, Linter checking actual files, Auditor judging against an explicit rubric. Use a cheaper model for the Linter (Haiku; pattern-matching) and a stronger one for the Auditor (Sonnet; judgment) — invert if missed proposals, not bad approvals, are the failure pattern.

The loop is closer to **Reflexion** (Shinn et al. 2023: critique + persistent memory + cross-episode planning) than one-off reflection, because verdicts and rule evolutions persist — but its memory bound is the schema file, not the paper's 1–3 experiences. Mitigate the known Reflexion risks:

- **Memory bloat** — every rule carries `status: active|deprecated`; the Linter retires unused rules.
- **Enshrined mistakes** — architecture/data-model/AP-graph rules escalate to the human.
- **Drift** — the health score (§6) tracks rule-violation density; spikes surface at `SessionStart`.
- **Local-minima trap** (documented on WebShop) — creative escapes are explicitly the human's job, not the loop's.

---

## 2. Structure layers — graph + episodic/semantic memory

### 2A. Knowledge graph overlay

A lightweight graph of entities, concepts, and backlinks at `blueprint/.graph/graph.json` (format in `advanced-templates.md`). It is **derived** from the markdown, never authoritative: if they disagree, markdown wins and the graph is rebuilt. The Curator extracts it each compile/lint cycle — components, entities, action points, research files, and external services become nodes; cross-references (`@blueprint/...` links, "depends on", "calls into", "consumed by") become edges. Regenerate from scratch every cycle; never hand-edit.

Uses: Obsidian graph view (`[[wiki-links]]`-compatible markdown); MCP/CLI queries ("what depends on `auth-service`?"); lint signals — dangling edges high-severity, orphan nodes medium.

### 2B. Episodic vs semantic memory

- **Episodic** → `blueprint/raw/` — time-stamped, situational: transcripts (`raw/transcripts/<timestamp>.md`, written by the `PreCompact` hook), discrete decisions (`raw/decisions/<timestamp>.md`, e.g. "user chose Postgres over SQLite at 2026-04-07 14:32"), meeting notes, codebase snapshots, research dumps. High-volume, low-edit, append-only.
- **Semantic** → `blueprint/plan/` and `blueprint/research/` — synthesized knowledge detached from context. Low-volume, high-edit, carefully curated.

The Curator's compile mode is **semantization**: never copy raw content into plan files verbatim — extract the principle, name the source, link back ("Per raw/intake.md, support up to 10K concurrent users," not the user's quoted words). Link bidirectionally: every semantic article has a `## Sources` section listing its episodic inputs; every episodic file gets a Curator-added `## Synthesized into` section. Drift — a decision later overruled — then surfaces through the links.

**Strategic forgetting:** prune `raw/transcripts/` aggressively; after a few weeks, summarize and archive. Never silently prune `plan/` — that is the semantic layer. Don't treat all memory as equally valuable.

---

## 3. The agent team

Four roles, each with a locked tool whitelist and one job, handing off through files, not direct calls. The base KB Curator is the Curator role; Researcher and Linter are new files in `.claude/agents/`; the Auditor is the §1 agent hook.

| Agent | Job | Tools | Reads | Writes | Implemented as |
|---|---|---|---|---|---|
| **Researcher** | Web research; ingests external content with citations | `WebFetch, WebSearch, Read, Write` | external web | `blueprint/raw/research/` | `.claude/agents/researcher.md` |
| **Curator** | Compiles `raw/` into `plan/`; rebuilds `index.md` and `.graph/graph.json` | `Read, Write, Edit, Glob, Grep` | `blueprint/` | `blueprint/plan/`, `blueprint/index.md`, `blueprint/.graph/` | `.claude/agents/kb-curator.md` |
| **Linter** | Reflection pass; gaps, contradictions, rule violations | `Read, Write, Glob, Grep` | `blueprint/`, `.claude/rules/` | `blueprint/.reflection/proposals/` | `.claude/agents/kb-linter.md` |
| **Auditor** | Validates Linter proposals; approves/rejects/escalates | Read/Grep/Glob + Write scoped to `.reflection/` (set by hook) | `blueprint/.reflection/proposals/` | `blueprint/.reflection/verdicts/`, `.../escalations/` | Agent hook on `SubagentStop` matched to `kb-linter` |

Research paths: the Researcher stages captures in `raw/research/` (episodic); the Curator promotes synthesized, cited findings to `research/` (semantic). Without an agent team, research is written directly to `research/`.

Why four, not one: **tool isolation** (one agent with all capabilities is a wider attack surface, prone to "while I'm at it" drift), **proposer-validator separation**, **parallel execution** without contamination, **audit trail** via distinct output directories. A superset of Anthropic's Planner/Generator/Evaluator (mapping in `advanced-research-rationale.md`): user = Planner (Phase 0–1), Generator = Researcher/Curator, Evaluator = Linter/Auditor.

**Scale down when small.** Under ~10 APs, no external integrations, no team collaboration: the single KB Curator suffices; the team's files, hooks, and loop risk only pay off on substantial blueprints. On a recent Opus model with a small project, collapse to Curator + Auditor hook validating on every Stop — the minimal proposer-validator setup; add Researcher and Linter as it outgrows that.

### Handoff protocol (hooks automate the transitions)

1. **Researcher → Curator.** Researcher writes `raw/research/<topic>.md`; a `FileChanged` hook (basename match, path filtered in-script) drops a marker in `blueprint/.curator-pending/`; the next prompt or `SessionStart` surfaces the queue and the main agent invokes the Curator.
2. **Curator → Linter.** A `Stop` hook in the curator's frontmatter increments a counter; every Nth run (default 5) it invokes the kb-linter.
3. **Linter → Auditor.** `SubagentStop` on `kb-linter` fires the Auditor agent hook automatically.
4. **Auditor → Curator.** Approved verdicts are applied by the Curator next cycle; escalations wait in `.reflection/escalations/` for the human, surfaced via `SessionStart`.

### Subagent frontmatter — use the built-ins

- **`memory: project`** — persistent `.claude/agent-memory/<name>/`, its `MEMORY.md` auto-injected at startup; use instead of `raw/curator-notes.md`.
- **`skills: [bleu]`** — preloads the skill in each agent file (the Auditor hook has no agent file).
- **`isolation: worktree`** — especially the Linter: dry-run passes in an isolated worktree, auto-cleaned if unchanged.
- **`background: true`** — Linter only, and only after interactive testing; background subagents auto-deny permissions not granted up front.
- **`hooks` in frontmatter** — scoped to the agent's lifecycle, cleaner than global settings.
- **`mcpServers` inline** — give the Researcher web/docs MCPs without polluting the parent context.

Full schema and verified examples: `claude-code-integration.md`.

---

## 4. Schema-as-code

Make the base skill's implicit rules explicit and enforceable in **`.claude/rules/blueprint-schema.md`** — a path-conditional rule file (`paths: ["blueprint/**"]`) Claude Code loads automatically (`InstructionsLoaded`) whenever any agent touches `blueprint/`. No manual fetch step; rules are auditable via that event. Full file with starter rules in `advanced-templates.md`:

- **R-01** Every AP has a Verification section with a checkbox or testable assertion — ERROR.
- **R-02** Every `plan/03-components/*.md` has non-empty Failure modes — ERROR.
- **R-03** Every `research/*.md` cites ≥1 primary source (title + URL in `## Sources`) — ERROR.
- **R-04** AP file paths must exist or be named as planned in architecture/components — WARN.
- **R-05** Every component file appears in `index.md` — ERROR.

Rules are prose, not regex — the Linter is an LLM and interprets them directly. Enforcement is two-path: **passive** (auto-loading means every agent has the rules in scope, so quiet violations are unlikely) and **active** (the Linter walks the wiki each cycle and files `type: rule-violation` proposals naming file, rule ID, and suggested fix; ERRORs block Phase 7 sign-off, WARNs surface without blocking; the Auditor approves trivial fixes, escalates the rest).

Rules evolve through the reflection loop, not by hand: pattern noticed → rule proposed → Auditor reviews → human approves if escalated → rule lands and is enforced next cycle. The schema co-evolves with the wiki; the human's editorial role becomes refining the rules.

**Optional ontology** for substantial blueprints: `.claude/rules/blueprint-ontology.md` lists concept types (Component, Entity, ActionPoint, Service, Research) and allowed relationships (Component MANAGES Entity, ActionPoint IMPLEMENTS Component, …), typing the §2A graph; non-matching edges become lint findings. Template in `advanced-templates.md`.

---

## 5. Multimodal ingest and derived outputs

**Ingest.** When the user drops a PDF, image, or screenshot into `blueprint/raw/`, the Curator (or a dedicated Ingester subagent, if finer separation is wanted) processes it:

- **Images** — vision description at `raw/<image-name>.description.md` (OCR'd text, visible UI elements, holistic interpretation), image itself kept alongside.
- **PDFs** — text extracted page by page to `raw/<pdf-name>.text.md`; diagram pages also rasterized and treated as images.
- **Screenshots of conversations, whiteboards, notebooks** — as images, but emphasizing what the user is trying to communicate over literal description.

Ingested material then feeds compile mode like any text input.

**Derived outputs** live in `blueprint/derived/`: architecture diagrams (mermaid/SVG from `plan/01-architecture.md` and the graph), dependency graphs (from `action-points/README.md` and `.graph/graph.json`), one pipeline diagram per pipeline in `plan/02-pipelines.md`, wiki health charts (§6). Fully regenerable — treat as a build artifact, `.gitignore` it under git auto-commits, regenerate on demand or on schedule. Separate from hand-curated plan files, so edits aren't lost on regeneration.

---

## 6. Observability

**Telemetry:** `blueprint/.telemetry/events.jsonl`, append-only, one JSON line per event (compile, lint, audit, reflection-cycle, with agent, inputs/outputs, token counts, finding counts). Every agent writes a line at the end of its run — a cheap, complete audit trail. Examples in `advanced-templates.md`.

**Wiki health score:** one number, 0–100, from coverage (% of components with all required schema sections), linkage (% of multi-file entities bidirectionally cross-linked), citation density (% of plan claims tracing to research or codebase), lint debt (open ERRORs per component, inverted), and reflection freshness (time since last cycle, decaying). `blueprint/.telemetry/health.md` is regenerated every Curator cycle — score, per-metric trend, what to fix first, recent stats, and a one-paragraph Curator insight on what changed and what to focus on. The user sees it at every `SessionStart`, so wiki health is never a guess.

---

## 7. External integrations

MCP servers (or scheduled scripts) that bring outside material into `raw/`. Opt-in, per source:

| MCP | What it does | Lands in |
|---|---|---|
| **Web search** | Researcher fallback when primary docs lack the answer | `raw/research/` |
| **GitHub** | PRs, issues, discussions from a configured repo | `raw/github/` |
| **Linear / Jira** | Tickets and project state | `raw/tickets/` |
| **Meeting notes** (Granola, Otter, Fireflies) | Recent meeting transcripts | `raw/meetings/` |
| **Filesystem (scoped)**, **Git** | Already covered in `claude-code-integration.md` | — |

Every integration follows the same pipeline: **Pull** (raw content to a `raw/` subdirectory, filenames with timestamp + source ID) → **Detect** (`FileChanged` hook on `raw/**`, whoever wrote the file) → **Compile** (Curator decides: new entry, update, or reference-only) → **Cite** (anything carried into `plan/` cites its raw source, preserving the evidence chain).

Do **not** integrate anything destructive (deploy, send messages, charge cards) — blueprinting is read-heavy; action-capable integrations belong to execution (Phase 7's handoff target). Don't integrate sources the user can't legally or contractually feed to an LLM; ask before configuring any private-company-data source, and remind the user ingested content lands in their repo via git auto-commits.

---

## How to offer all of this

When the user asks for advanced capabilities, or the blueprint is outgrowing the base workflow, surface the menu:

> "Beyond the base wiki, I can add:
>
> 1. **Reflection loop** — Linter proposes improvements, Auditor validates, schema co-evolves.
> 2. **Knowledge graph + episodic/semantic split** — derived graph layer, separate episodic memory from synthesized articles.
> 3. **Agent team** — Researcher / Curator / Linter / Auditor with locked tool whitelists.
> 4. **Schema-as-code** — explicit rules in `.claude/rules/blueprint-schema.md` enforced on every cycle.
> 5. **Multimodal ingest** — PDFs, images, screenshots get described and compiled.
> 6. **Observability** — wiki health score and telemetry log.
> 7. **External integrations** — MCPs for GitHub, Linear, meeting notes, web search.
>
> These layer on top of the base workspace. Pick any subset. I'll show you the files I'd add before writing them."

Each capability is independently useful; dependencies are minimal: reflection benefits from schema-as-code but works without it; schema-as-code benefits from the Linter but works as a hand-checked checklist; the agent team benefits from `claude-code-integration.md` hooks but works on demand; the graph benefits from the ontology but works without it; observability and integrations stand alone.

Rollout order by marginal value for most blueprints: base workflow → reflection loop + schema-as-code together → observability → agent team → graph + episodic/semantic → multimodal → external integrations as the project demands.

## Cross-references

- Hooks, base subagent (KB Curator), git auto-commits, base MCP setup → `claude-code-integration.md`
- Wiki layout and the markdown-KB pattern → `knowledge-base-pattern.md`
- Action point file format → `action-point-template.md`
- Research and citation rules → `research-and-citations.md`
- Handoff to GSD / Superpowers / Claude Code / AP list → `handoff-formats.md`

## Detail Files

- `~/workspace/custom-skills/bleu/references/advanced-templates.md` — copy-ready proposal format, Auditor hook JSON, graph.json, schema rules R-01–R-05, ontology, telemetry/health examples. Open with `muse.read` when installing a capability.
- `~/workspace/custom-skills/bleu/references/advanced-research-rationale.md` — evidence for proposer-validator separation, Reflection vs Reflexion, sleep-time computation, three-layer verification, semantization, and the Anthropic three-agent mapping. Open with `muse.read` when the user questions the design.
