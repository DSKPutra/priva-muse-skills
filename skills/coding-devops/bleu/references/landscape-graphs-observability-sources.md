# Landscape detail — knowledge graphs, observability, skills, source index

Detail for `landscape-research.md`: cost figures, worked examples, and the grouped source list behind the main conclusions.

## Knowledge graphs: costs and worked example

- **Graphiti (Neo4j)** — real-time, temporally aware, hybrid indexing (semantic + keyword + traversal), sub-200ms retrieval, incremental updates without full recomputation. Built for agentic memory. https://neo4j.com/blog/developer/graphiti-knowledge-graph-memory/
- **Microsoft GraphRAG** — batch-oriented, precomputed community summaries via the Leiden algorithm; strong for static large datasets, but indexing cost of $33,000 has been reported on large datasets, updates trigger expensive recomputation, and multi-step summarization makes retrieval slow (tens of seconds).
- GraphRAG entity extraction runs 3–5x the cost of baseline RAG; entity-recognition accuracy ranges 60–85% depending on domain specificity. Source: https://nstarxinc.com/blog/the-next-frontier-of-rag-how-enterprise-knowledge-systems-will-evolve-2026-2030/
- Worked example (Decoding AI Magazine): an incident-response agent — FastAPI server, Neo4j graph, MCP servers for Confluence, GitHub, Slack, Prometheus. When an alert fires at 02:13, the agent traverses the graph to reconstruct involved services, blast radius, ownership chains, and applicable runbooks, using a custom explicit agent loop with no framework for predictable, debuggable behavior. https://understandingdata.com/posts/graphrag-for-production-agents/

## Observability detail

Five dimensions, with the quality sub-dimensions spelled out: reliability (latency, error rates, rate limits); quality (factual accuracy, groundedness, faithfulness, relevance, tool-selection accuracy, planning quality, conversational coherence); safety (jailbreaks, toxicity, PII leaks); cost (token usage, retries, budget adherence); governance (audit trail, who accessed what data and why). Source: https://portkey.ai/blog/the-complete-guide-to-llm-observability/

"The fundamental gap" (https://www.getmaxim.ai/articles/agent-observability-the-definitive-guide-to-monitoring-evaluating-and-perfecting-production-grade-ai-agents/): a 200 HTTP code or low CPU usage says nothing about semantic quality — whether the agent answered the question, factually and without bias. Infrastructure metrics alone hide these failure modes until a user, compliance team, or headline exposes them.

- Code-based evaluators (AWS AgentCore Evaluations): faster, cheaper, more reliable for deterministic checks — exact data validation, format compliance, business-rule enforcement, exact value matching. LLM-as-judge: needed for semantic evaluation (factual correctness, relevance, coherence). Use both. https://aws.amazon.com/blogs/machine-learning/build-reliable-ai-agents-with-amazon-bedrock-agentcore-evaluations/
- Online evaluation: continuously sample a configurable percentage of production traces, score with the chosen evaluators, surface beside operational metrics.
- Telemetry cost: AI workloads generate 10–50x more telemetry than traditional services, and volume-priced tools (Datadog, New Relic, Splunk) were designed for roughly linear scaling. https://oneuptime.com/blog/post/2026-04-01-ai-workload-observability-cost-crisis/view
- OpenTelemetry's 2024 semantic conventions for LLM workloads give model-related spans a consistent representation; adopting them for bleu telemetry keeps it interoperable with the user's existing observability backend.

## Skills: portability, versioning, testing

Research snapshot — verify current spec before relying on it. Source: https://thenewstack.io/agent-skills-anthropics-next-bid-to-define-ai-standards/

- Skills are portable across coding agents: a SKILL.md written for Claude Code can be loaded by Cursor, Amp, Goose, etc., with the same frontmatter format and activation logic.
- Skill versioning was unsolved: no built-in version field in the spec. Recommended pattern is directory structure (`.claude/skills/v1/`, `.claude/skills/v2/`); production deployments should pin to a specific version.
- Anthropic released a Skill-Creator testing framework in March 2026: "Agent skills are notorious for fooling you into believing they work." It lets you systematically test and measure skills against expected behaviors — important for any skill shipping to production users, including bleu.
- Application: document the skill version somewhere obvious in SKILL.md so updates can flag breaking changes; users who depend on specific behavior should pin a known version in `.claude/skills/bleu/`; the reference files (knowledge-base-pattern, action-point-template, etc.) are the natural unit of versioning — small, focused, testable changes.

## Source index

Canonical sources to re-fetch when verifying a claim, grouped by topic. Secondary write-ups are in the other detail files beside the claims they support.

- Markdown wiki: https://github.com/ussumant/llm-wiki-compiler
- Context files: https://arxiv.org/abs/2602.11988 · https://www.humanlayer.dev/blog/writing-a-good-claude-md
- Harnesses: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents · https://www.anthropic.com/engineering/harness-design-long-running-apps
- Agent patterns: https://www.anthropic.com/research/building-effective-agents · https://www.anthropic.com/engineering/multi-agent-research-system
- Context engineering: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents · https://weaviate.io/blog/context-engineering
- Spec-driven development: https://github.com/github/spec-kit · https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- Reflection and memory: https://arxiv.org/pdf/2303.11366 · https://arxiv.org/abs/2309.02427
- Decomposition: https://arxiv.org/abs/2410.22457
- Graphs: https://neo4j.com/blog/developer/graphiti-knowledge-graph-memory/
