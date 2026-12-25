# Landscape detail — wiki, context files, reflection, memory

Detail for `landscape-research.md`: adopter examples, study specifics, framework catalogues, and attributed numbers that support the main conclusions but are not needed on every read. Claims tied to a model, product version, or secondary write-up are dated by their source; verify before treating them as current.

## Markdown-wiki adopter detail

Source: `ussumant/llm-wiki-compiler`, https://github.com/ussumant/llm-wiki-compiler

- The plugin reports going from 13+ raw files / ~3,200 lines per session to INDEX + 2 topic articles / ~330 lines — roughly 10× context reduction at similar answer quality. This is an adopter report, not a benchmark guarantee.
- Topic articles answer "what happened?" — one per concept found across raw materials. Concept articles are interpretive, span 3+ topics, and are generated into `wiki/concepts/` by scanning topic articles for recurring patterns. Examples: "Speed vs Quality Tradeoff" across retention, push notifications, and experiment design; "Working with the Platform Team" synthesized from 24 meetings; "Evolution of Retention Thinking" over six months.
- Tooling tips from practitioners:
  - Log entries with a grep-parseable prefix, e.g. `## [2026-04-02] ingest | Article Title`; `grep "^## \[" log.md | tail -5` shows the last five.
  - `qmd` is a CLI/MCP local search engine for markdown with hybrid BM25/vector search plus LLM re-ranking.
  - Marp generates slides from wiki content; Dataview queries YAML frontmatter.
  - Multimodal limit: an LLM cannot read markdown with inline images in one pass. Read the text first, then view referenced images separately.
- APQC (2024) is cited for knowledge workers losing 1.8 hours a day searching for information — the problem a structured, traceable wiki attacks. Treat as a cited value statistic, not bleu-specific evidence.

## AGENTbench study specifics (Feb 2026)

Gloaguen, Mündler, Müller, Raychev, Vechev (ETH Zurich + LogicStar), "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?" AGENTbench: 138 real-world Python tasks from 12 less-popular repositories (chosen to avoid SWE-bench memorization bias) where maintainers had committed real context files. Agents tested: Claude Code with Sonnet 4.5, Codex with GPT-5.2 and GPT-5.1 Mini, Qwen Code. Conditions: no context file, LLM-generated, human-written.

Model-specific observations, useful as cautionary detail rather than standing rules:

- Stronger models did not produce better context files: GPT-5.2-generated files improved SWE-Bench performance but degraded AGENTbench performance.
- GPT-5.1 Mini spent extra steps re-reading context files already in its context window.
- Agents followed instructions faithfully — a file mentioning `uv` led to `uv` use 1.6× per instance versus <0.01× without — but the broader exploration the file triggered did not improve outcomes, and agents did not reach relevant files faster.

HumanLayer reported that Claude Code loads CLAUDE.md wrapped in a system reminder saying the context may or may not be relevant and should not be responded to unless highly relevant. The practical reading: the more bloated the file, the more likely it is ignored. Source: https://www.humanlayer.dev/blog/writing-a-good-claude-md

The articulation value, in a practitioner's words: "I've maintained a CLAUDE.md file for about 3 months across two projects and the improvement is noticeable but not for the reasons you'd expect. The actual token-level context it provides matters less than the fact that writing it forces you to articulate things about your codebase that were previously just in your head. Stuff like 'we use this weird pattern for X because of a legacy constraint in Y.' Once that's written down, the agent picks it up, but so does every new human on the team."

Sources: paper https://arxiv.org/abs/2602.11988 · InfoQ https://www.infoq.com/news/2026/03/agents-context-file-value-review/ · DAIR.AI https://academy.dair.ai/blog/agents-md-evaluation · Augment https://www.augmentcode.com/guides/how-to-build-agents-md · Upsun https://devcenter.upsun.com/posts/agents-md-less-is-more/

## Reflection numbers and framing

Secondary-source figures (Galileo write-up, https://galileo.ai/blog/self-evaluation-ai-agents-performance-reasoning-reflection) — attribute, do not generalize:

- Self-reflection improving problem-solving by 9.0–18.5 percentage points depending on strategy.
- GPT-4 baseline accuracy 78.6% rising to 97.1% with unredacted reflection; similar figures reported for Claude 3 Opus (97.1%), Gemini 1.5 Pro (97.2%), Mistral Large (92.2%), all p < 0.001.
- RAG-augmented verification at 0.76–0.92 AUROC for hallucination detection; internal consistency checks fail against plausible-but-incorrect content.

Framing references: Reflexion, Shinn et al., https://arxiv.org/pdf/2303.11366 (Actor / Evaluator / Self-Reflection, memory bound to 1–3 stored experiences). Reflection is Pattern 1 of Andrew Ng's four agent design patterns (Reflection / Tool Use / Planning / Multi-Agent). OODA (Observe–Orient–Decide–Act) governs decisions inside one task attempt; Reflexion learns across attempts — complementary, not competing. Distinction source: https://sider.ai/blog/ai-tools/reflection-vs_reflexion-in-ai-agents-strategy-implementation-and-the-path-to-self-optimization · OODA source: https://tao-hpu.medium.com/agent-feedback-loops-from-ooda-to-self-reflection-92eb9dd204f6

The compounding-asset argument: "In a world where models converge, the compounding asset shifts to the loop and its data." For bleu, the wiki, schema rules, and accumulated proposal/verdict history compound across sessions in a way bare prompt engineering does not.

## Memory framework catalogue

CoALA taxonomy: https://arxiv.org/abs/2309.02427

- **Letta (formerly MemGPT)** — OS-inspired hierarchy, context window as RAM and external storage as disk; self-edits memory via tool calls. https://docs.letta.com/concepts/memgpt/
- **LangChain LangMem SDK** — supports hot-path and background memory updates.
- **Zep / Graphiti** — temporal knowledge graphs, sub-200ms retrieval.
- **Mem0** — self-improving memory with automatic conflict resolution.
- **A-MEM** — Zettelkasten-inspired dynamic indexing and linking; each memory gets a structured note with descriptions, keywords, tags. https://arxiv.org/abs/2502.12110
- **MIRIX** — six memory types (Core, Episodic, Semantic, Procedural, Resource, Knowledge Vault) coordinated by a multi-agent framework. https://arxiv.org/html/2507.07957v1
- "Episodic memory is the missing piece" (2025 position paper): https://arxiv.org/pdf/2502.06975

Sleep-time computation: OpenAI's internal data agent is described as running a daily offline pipeline that aggregates table usage, human annotations, and code-derived enrichment into a normalized representation converted to embeddings — agents that reorganize during idle time perform better and cost less at query time. Source: https://blogs.oracle.com/developers/agent-memory-why-your-ai-has-amnesia-and-how-to-fix-it

Semantization example (MemGPT): repeated mentions of preferring morning meetings move from episodic ("yesterday the user said they like mornings") to semantic ("this user prefers morning meetings"). Source: https://informationmatters.org/2025/10/memgpt-engineering-semantic-memory-through-adaptive-retention-and-context-summarization/

## Context engineering detail

Anthropic, "Effective context engineering for AI agents" (Sept 2025, alongside Claude Sonnet 4.5): https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

Weaviate's write-up (https://weaviate.io/blog/context-engineering) names six interacting components: Agents, Query Augmentation, Retrieval, Prompting, Memory, Tools. Its four failure modes — poisoning, distraction, clash, anxiety — are summarized in the main document.
