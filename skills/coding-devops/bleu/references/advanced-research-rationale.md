# Advanced architecture — research rationale

Detail for `advanced-architecture.md`: why the reflection loop, proposer-validator separation, and memory split are shaped as they are. Open when the user pushes back on the design (e.g. "why can't the Curator just lint its own work?"), not for routine setup.

## Proposer-validator separation

Anthropic's January 2026 harness post:

> "When asked to evaluate work they've produced, agents tend to respond by confidently praising the work - even when, to a human observer, the quality is obviously mediocre. This problem is particularly pronounced for subjective tasks like design, where there is no binary check equivalent to a verifiable software test."

Galileo's production data agrees: separate evaluator models consistently outperform single-model self-correction; RAG-augmented verification achieves 0.76–0.92 AUROC for hallucination detection, while internal consistency checks fail against plausible-but-incorrect content.

For frontend design, Anthropic's evaluator uses Playwright MCP to navigate live pages — functional testing, not just code review. The blueprint analog: the Auditor reads the actual files a proposal references, not the proposal's summary.

The same pattern in three independent strands:

- **Reflexion** (Shinn et al., 2023): Actor / Evaluator / Self-Reflection as separate components, memory bound to 1–3 stored experiences.
- **Anthropic harness** (2026): Planner / Generator / Evaluator, GAN-inspired. Iteration cycles of 5–15 per run, sometimes four hours of autonomous work.
- **PubNub's pipeline**: pm-spec / architect-review / implementer-tester, each a different subagent with its own tool whitelist and status slug it transitions to.

Self-evaluation is a documented production failure mode, not an aesthetic preference. The bleu's reflection loop is the Self-RAG principle with a separate evaluator gating the critique: the wiki notices its own drift and proposes fixes, but the human still controls the schema, so the LLM cannot quietly turn the wiki into something the human didn't ask for.

## Reflection vs Reflexion

- **Reflection** (lowercase): a single meta-cognitive step critiquing output and proposing corrections; intra- or post-episode, ephemeral or persistent.
- **Reflexion** (capitalized): Shinn et al. 2023 frameworks combining critique, **memory**, and **planning across episodes**. Persistence and cross-episode learning are the difference.

The bleu loop is closer to Reflexion — Auditor verdicts and schema evolutions persist across cycles — but not pure: its memory bound is the schema rules file (effectively unlimited if rules stay short), not the paper's 1–3 experience cap.

## Sleep-time computation

Oracle's writeup of OpenAI's internal data agent:

> "Agents that 'think' during idle time (reorganizing, consolidating, refining their memories) perform better and cost less at query time. OpenAI's internal data agent already runs this pattern in production."

Hence the Reflector ideally runs in the user's idle time, not their session (options in `advanced-architecture.md` §1).

## Three-layer verification (Galileo)

In order of trust, with the bleu mapping:

1. Internal consistency checks during generation → the Curator's Phase 0–7 output discipline.
2. RAG-based factual verification against trusted sources → the Linter reading actual `blueprint/` files.
3. Separate evaluator models with an explicit rubric → the Auditor agent hook approving/escalating/rejecting on file evidence, not "is this proposal good?"

## Episodic/semantic memory and semantization

The split is the CoALA taxonomy (Cognitive Architectures for Language Agents, Princeton 2023), used by Letta/MemGPT, LangChain LangMem, MIRIX, and A-MEM. MemGPT's "semantization":

> "When MemGPT encounters information across multiple contexts, it gradually decouples the core information from its specific contextual details. For example, if a user repeatedly mentions preferring morning meetings, this preference might transition from being stored as a specific instance ('yesterday the user said they like mornings') to a general semantic fact ('this user prefers morning meetings')."

Applied: "Per the user's intake (raw/intake.md), the system must support up to 10K concurrent users" — not "the user said 'we need to support like 10K users at peak'." The 2025 position paper "Episodic Memory is the Missing Piece for Long-Term LLM Agents" argues explicit episodic memory unlocks long-term continuity other approaches can't; `raw/` is that episodic store, re-readable in any future session.

MemGPT's **cognitive triage** — evaluate future value, aggressively prune low-value content — is the basis for the strategic-forgetting rule in `advanced-architecture.md` §2B.

## Agent team vs Anthropic's three-agent baseline

| Anthropic's role | This skill's agent | Why four instead of three |
|---|---|---|
| Planner | (the user, in Phase 0–1) | Intake is human-led; the user defines problem, scope, features. Not automated. |
| Generator (research) | **Researcher** | Own tool whitelist (WebFetch, WebSearch, no edit); outputs land in `raw/research/` for independent audit. |
| Generator (compile) | **Curator** | Compiles `raw/` into `plan/`, rebuilds index — where the wiki is actually written. |
| Evaluator | **Linter** + **Auditor** | Split for proposer-validator separation: Linter proposes, Auditor validates. |
