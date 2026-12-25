# Strategic Design Patterns

Detail for [references/domain-driven-design.md](references/domain-driven-design.md). Open this when choosing context relationships, distilling the core domain, adding large-scale structure, or making a strategic design decision — not for ordinary tactical modeling.

## Model integrity across contexts

- **Continuous Integration** within a context: keep one internally consistent model, integrate terminology and model changes continuously, and resolve conflicting meanings quickly through naming, tests, and refactoring.
- Make context maps visible in package structure, integration adapters, documentation, or tests. Name adapters after the relationship they implement when that improves clarity.
- Keep foreign model terms out of the local core unless deliberately accepted as conformist.
- Forbidden: accidental shared kernels with no ownership rules; calling every integration an anticorruption layer when it does no translation; letting upstream APIs silently define downstream domain language; treating context mapping as documentation rather than code structure.

## Context relationships

Choose deliberately:

- **Shared Kernel** — only a small, jointly governed model subset shared between contexts.
- **Customer/Supplier** — an upstream team commits to downstream needs.
- **Conformist** — adopt the upstream model only when that is cheaper than translating it.
- **Anticorruption Layer** — protect the local model from a foreign or legacy model by translating at the boundary.
- **Separate Ways** — integration cost exceeds the value of shared capability.
- **Open Host Service** — a context exposes a stable integration protocol.
- **Published Language** — contexts exchange through a documented language.

### Transformations

- Move from Separate Ways to Shared Kernel only when the overlap is small, valuable, and worth the coordination.
- Move from Shared Kernel to Continuous Integration only when teams are ready to share one model frequently.
- Phase out legacy systems by protecting the new model and replacing responsibilities incrementally through translations.
- Evolve Open Host Service toward Published Language when interchange stability is needed beyond one service.

## Distillation

Choose refactoring targets by strategic importance, not just local messiness, and do not bury the core under generic mechanisms, infrastructure, or broad shared abstractions.

Use these patterns when they clarify priority and investment:

- **Domain Vision Statement** — a short statement of the core model's purpose.
- **Highlighted Core** — mark the most important elements inside a larger model.
- **Generic Subdomain** — commodity capabilities that do not deserve rich custom modeling.
- **Cohesive Mechanism** — technical mechanisms separable from domain policy.
- **Segregated Core** — separate a core tangled with supporting concerns.
- **Abstract Core** — a stable conceptual foundation for related specialized models.

Forbidden: spending equal modeling effort on every subsystem (modeling authentication utilities more richly than the pricing engine); letting technical mechanisms dominate the core; hiding the core behind generic shared packages; refactoring peripheral code while the core remains unclear.

## Large-scale structure

Structure should help people understand the system, not freeze it. Let it evolve with the model, use a guiding structure only when it reduces cognitive load across contexts, and keep it minimally restrictive. Combine bounded contexts, distillation, and large-scale structure into one coherent strategy, and revisit the structure when it no longer fits. Prefer communication and self-discipline over heavy structural machinery where possible.

- **Evolving Order** — structure emerges through iterative modeling.
- **System Metaphor** — only when it genuinely clarifies the model.
- **Responsibility Layers** — responsibilities naturally stratify across the system.
- **Knowledge Level** — rules or policies represented explicitly and changed by configuration or data.
- **Pluggable Component Framework** — variation points are stable and worth formalizing.

Forbidden: a master plan that blocks model learning; a clever metaphor that misleads design decisions; overly restrictive layers that fight the domain; framework architecture masquerading as domain structure.

## Strategic decision making

- Assess the current model and context map before prescribing a strategic structure.
- Decide explicitly who owns strategic design choices.
- Let application development inform strategy; do not impose strategy detached from implementation feedback.
- Architecture teams stay customer-focused and model-focused, not framework-focused, and technical frameworks stay subordinate to domain strategy.
- Strategic decisions remain revisable as domain understanding changes, and visible enough for teams to coordinate without a rigid master plan.
- Treat strategic design as team decision-making, not just diagram production.

Forbidden: a top-down master plan that ignores model learning; strategy owned by people disconnected from implementation; technical architecture decisions presented as domain strategy; context maps, core-domain decisions, and large-scale structures that are never revisited.
