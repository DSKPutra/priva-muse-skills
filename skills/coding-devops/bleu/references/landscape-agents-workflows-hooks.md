# Landscape detail — spec-driven tools, multi-agent examples, decomposition, hooks

Detail for `landscape-research.md`: tool-specific anecdotes, catalogues, attributed statistics, and platform constraints that support the main conclusions. Product counts, flags, and limits below describe the research snapshot; verify against current docs before relying on them.

## Spec-driven development tools

- **GitHub Spec Kit** — open-source CLI distributing templates and slash commands for Claude Code, Cursor, Copilot, Gemini CLI; donated to the Agentic AI Foundation (AAIF) under the Linux Foundation. Workflow Constitution → Specify → Clarify → Plan → Tasks → Implement, with explicit human approval at each phase. https://github.com/github/spec-kit · https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/
- **Kiro IDE** — VS Code fork built on `requirements.md` → `design.md` → `tasks.md`, a "steering" memory bank (`product.md`, `structure.md`, `tech.md`), and agent hooks (e.g. auto-generate a GitHub PR from a spec). One practitioner reported 86.5% test coverage on a real project and that a 2-hour FIT conversion spec "saved me 2 weeks of confusion" — anecdote, not a benchmark.
- **BMAD-METHOD** — multi-agent framework with six named personas (Analyst, Project Manager, Architect, Developer, QA Agent, Orchestrator), file-based "story file" handoffs, strict role boundaries, steep learning curve (21+ agents, YAML workflows). Fits large greenfield projects; coordination overhead outweighs structure for small teams or rapid iteration.
- Martin Fowler's review of Spec Kit, Kiro, and BMAD: "When I asked Kiro to fix a small bug, it quickly became clear that the workflow was like using a sledgehammer to crack a nut. The requirements document turned this small bug into 4 'user stories' with a total of 16 acceptance criteria." https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- Augment Code's evaluation of six SDD tools (Intent, Kiro, Spec Kit, OpenSpec, BMAD, Cursor) splits living-spec platforms (Intent: docs stay synchronized with code as agents work) from static-spec tools (Spec Kit, BMAD, Kiro: upfront structure, manual reconciliation, specs drift within hours). https://www.augmentcode.com/tools/best-spec-driven-development-tools
- EPAM experience report behind the safe-delegation-window claim: https://www.epam.com/insights/ai/blogs/inside-spec-driven-development-what-githubspec-kit-makes-possible-for-ai-engineering

## Multi-agent examples and catalogues

- **PubNub pipeline** (Aug 2025 → Feb 2026): pm-spec writes the spec and sets `READY_FOR_ARCH`; architect-review validates against platform constraints, produces an ADR, sets `READY_FOR_BUILD`; implementer-tester implements, tests, sets `DONE`. Hooks suggest the next step; a person explicitly runs it. Part I https://www.pubnub.com/blog/best-practices-for-claude-code-sub-agents/ · Part II https://www.pubnub.com/blog/best-practices-claude-code-subagents-part-two-from-prompts-to-pipelines/
- **Effloow's 14-agent content company** (Claude Code agents orchestrated through Paperclip): a Content QA agent checks Markdown for broken links, missing frontmatter, SEO issues, and factual consistency in isolation; a Dependency Auditor reports back only "3 packages updated safely, 1 requires manual migration"; code exploration uses the built-in Explore subagent instead of the main agent reading dozens of files. https://dev.to/jangwook_kim_e31e7291ad98/claude-code-advanced-workflow-subagents-commands-multi-session-50hl
- **wshobson/agents** — at research time 182 specialized agents, 16 multi-agent workflow orchestrators, 147 agent skills, 95 commands in 75 plugins, including a conductor plugin running Context → Spec & Plan → Implement. Counts are a snapshot of ecosystem scale, not a current inventory. https://github.com/wshobson/agents
- **VoltAgent** — catalogue of 100+ community subagents by role (orchestrators, research specialists, code reviewers, security auditors) sharing one frontmatter schema; useful reference for naming conventions and tool whitelists. https://github.com/VoltAgent/awesome-claude-code-subagents
- **Agent Teams** shipped as an experimental Anthropic feature with the Opus 4.6 release (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`): shared task lists, mailbox communication, direct teammate messaging. "Subagents are contractors you send on separate errands. Agent Teams is a project team sitting in the same room." Verify current status and flag before designing around it. https://claudefa.st/blog/guide/agents/agent-teams
- Subagent limits in the research snapshot: no interactive thinking mode (hard to monitor until finished) and no stepwise plans (they execute immediately) — use the main agent when observable incremental steps matter. Subagents could not spawn other subagents; nested delegation needed Skills or chaining from the main conversation. Plugin subagents did not support `hooks`, `mcpServers`, or `permissionMode` frontmatter — those required agent files in `.claude/agents/` or `~/.claude/agents/`. Claude Code's built-in `claude-code-guide` subagent (Haiku, read-only) answers documentation questions from current docs; trust it over memory for configuration questions. All of these are platform details to re-verify.

## Anthropic harness and research-system sources

- "Effective harnesses for long-running agents": https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents — context anxiety was strong in Sonnet 4.5 and mostly fixed in Opus 4.6; the GAN-inspired follow-up dropped context resets and the sprint construct when moving to Opus 4.6 because the model no longer needed them.
- "Harness design for long-running application development" (Prithvi Rajasekaran): planner / generator / evaluator; the frontend evaluator graded design quality, originality, craft, and functionality and tested running apps via Playwright MCP; runs took 5–15 iterations and up to four hours. https://www.anthropic.com/engineering/harness-design-long-running-apps
- "Building Effective Agents" (7-pattern decision tree): https://www.anthropic.com/research/building-effective-agents
- Multi-agent research system production lessons: https://www.anthropic.com/engineering/multi-agent-research-system

## Decomposition numbers and examples

Attributed figures — directionally useful, not universal constants:

- Augment's decomposition guide: multi-file task accuracy ~19% versus single-function ~87%. https://www.augmentcode.com/guides/multi-agent-ai-system-code-development
- Zylos Research's 2026 long-running-agents survey: performance degradation after ~35 minutes of human time for every agent studied; doubling task duration quadruples failure rate. https://zylos.ai/research/2026-01-16-long-running-ai-agents
- Planner–worker split: up to 90% cost reduction claimed by planning with a capable model and executing with cheaper ones. The original mapping (architect on Opus, curator on Haiku) is model-era-specific; keep the principle, re-price the models.
- METR: AI agent task-completion duration doubling roughly every 7 months, while longer tasks need more stages and failure rate grows faster than duration — decomposition is what makes longer tasks tractable. (A Devin-at-Goldman anecdote in the original research is dropped as unverifiable colour.)
- Explicitly naming a coarse-versus-fine decomposition strategy improves accuracy by letting the system adapt to complexity: https://arxiv.org/abs/2410.22457

Granularity examples from the `tasks` skill in `snarktank/compound-product` (https://deepwiki.com/snarktank/compound-product/4.4-task-generation-skill): "Test the entire signup flow" splits into load page, test inputs, test submit, test redirect, test mobile. "Fix the bug" splits into identify file, make change, verify change, test regression. "Add authentication" splits into schema, middleware, login UI, session handling. Browser-based acceptance criteria there must use `agent-browser` for autonomous UI verification.

## Hooks at production scale

- The hooks reference in the research snapshot covered 17 lifecycle events, including agent-team events (`TaskCreated`, `TaskCompleted`, `TeammateIdle`). Verify the current count and names.
- Hooks fire for subagent actions too, so a `PreToolUse` block on dangerous Bash commands also gates subagents — recursive enforcement is what stops subagents bypassing safety gates. https://blakecrosley.com/blog/claude-code-hooks-tutorial
- "Don't block at write time — block at commit time": instead of a linter in `PostToolUse` on `Write|Edit`, gate `PreToolUse` on `Bash(git commit)` behind a marker file (e.g. `/tmp/agent-pre-commit-pass`) written by a separate test-and-fix loop after the agent finishes its plan. Convergence is forced at the commit boundary; iteration stays free in between.
- From a production setup running 95+ hooks (https://dev.to/edwardkubiak/how-i-built-production-quality-gates-into-a-multi-agent-claude-code-workflow-4i55): telemetry hooks `async: true` (PostToolUse, SubagentStart/Stop, TaskCreated, Stop) to remove observability latency; security and commit gates synchronous because they must block; `if:` filters (e.g. `Bash(curl *)`) so hooks fire only when relevant; per-agent `effort: low|high` (low for commit/code-reviewer/push/test-runner, high for security/planner/researcher); `isolation: worktree` for parallel dispatches that would otherwise clobber each other's edits; 301 BATS tests for the hooks themselves, because shell scripts break silently.
- Auto-format token tax: one practitioner report cited 160k tokens in 3 rounds — hook formats, file changes, agent re-reads and reasons over the diff, hook fires again. Keep auto-format hooks minimal or format between sessions.
- `prek` is a Rust-based pre-commit hook manager replacing Python's `pre-commit`: single binary, parallel execution, git worktree support, 10x+ faster in benchmarks. https://deepwiki.com/trailofbits/claude-code-config/10.3-pre-commit-hooks
- AI technical-debt statistics cited for what hooks catch (secondary source, attribute before use): 66% productivity tax from "almost right" code, 41% code churn within 2 weeks of generation, 45% vulnerability rate in agent-generated code. https://www.pixelmojo.io/blogs/claude-code-hooks-production-quality-ci-cd-patterns

## Simplicity-bias quotes

From the Claude Code best-practices catalogue (https://rosmur.github.io/claudecode-best-practices/): "Despite multi-agent systems being all the rage, Claude Code has just one main thread. I highly doubt your app needs a multi-agent system." · "Debuggability >>> complicated hand-tuned multi-agent lang-chain-graph-node mishmash." · "If you have a long list of complex custom slash commands, you've created an anti-pattern."

From Anthropic's "Building Effective Agents": "Optimizing single LLM calls with retrieval and in-context examples is usually enough." · "Frameworks make it tempting to add complexity when a simpler setup would suffice. We suggest that developers start by using LLM APIs directly: many patterns can be implemented in a few lines of code."
