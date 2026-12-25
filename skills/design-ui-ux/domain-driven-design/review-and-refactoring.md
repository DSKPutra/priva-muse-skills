# Review, Forbidden Patterns, and Refactoring

Detail for [references/domain-driven-design.md](references/domain-driven-design.md). Open this when reviewing existing code against DDD, naming a forbidden pattern, planning a DDD refactoring, or deciding what a feature/review/modification should produce.

## Review rules

Actively look for:

- **Language problems** — vague technical names replacing business terms; synonyms for one concept; one term used with multiple meanings.
- **Model problems** — passive entities; missing value objects; invalid construction; missing invariants; domain logic spread across delivery handlers, application coordination, or repositories.
- **Boundary problems** — bounded context bleeding; foreign models leaking inward; shared "common domain" abstractions destroying language clarity; missing context relationship strategy; implicit shared kernels with no governance.
- **Aggregate problems** — oversized aggregates; roots exposing internal state changes; direct object references across aggregates where identity should be used; transactions spanning many aggregates by default.
- **Service problems** — domain services that are really technical helpers; god services; application services replacing the whole domain model.
- **Infrastructure problems** — persistence-first modeling; transport shapes defining the domain; persistence rules embedded in business logic.
- **Strategic problems** — core domain hidden behind generic infrastructure; supporting subdomains over-modeled while core logic remains weak; no visible distillation or large-scale structure where complexity requires one; context map decisions undocumented in code or tests.

## Forbidden patterns

Do not generate or keep these unless explicitly required and justified.

- **Passive Domain Model** — entities with fields and setters but no real behavior in a complex domain; all rules in application services or UI handlers.
- **Smart UI** — UI or application code making domain decisions; request handlers enforcing core invariants.
- **Persistence-Driven Design** — aggregate boundaries chosen for persistence convenience; entities shaped around table structures; domain types depending on persistence mechanics.
- **Primitive Obsession** — raw strings, ints, decimals, and datetimes everywhere for meaningful concepts; repeated validation logic for the same primitive concept.
- **Shared Model Everything** — one giant shared domain model across contexts; common abstractions that erase business distinctions.
- **God Services** — single `*Service` classes containing many unrelated policies and workflows; procedural orchestration replacing domain behavior.
- **Invalid Construction** — partially initialized aggregates; public state changes that bypass invariants; impossible states allowed because later code will fix them.
- **Fake DDD** — renaming CRUD layers without changing the model; adding repositories, factories, and services without real domain need; over-modeling simple supporting subdomains.
- **Context Map Blindness** — integrations with no explicit relationship strategy; foreign models imported directly into the local core; shared code treated as neutral when it carries another context's language.
- **Pattern-Driven Obscurity** — design patterns that make the domain language harder to see; frameworks or DSLs that make simple rules harder to verify; large-scale structures that prevent model evolution.

## Refactoring rules

When changing existing code, preserve behavior and improve the model incrementally; do not rewrite everything at once unless explicitly required.

1. Recover the ubiquitous language.
2. Move business rules into entities, value objects, aggregates, or domain services where appropriate.
3. Introduce value objects where primitives hide meaning.
4. Redraw aggregate boundaries where invariants are unclear or transactional scope is too large.
5. Separate bounded contexts that are currently bleeding together.
6. Add translation layers where foreign models leak into the domain.
7. Break up god services into focused application services plus richer domain behavior.
8. Remove persistence and transport assumptions from the model.
9. Extract explicit constraints, specifications, and policies from repeated conditionals.
10. Clarify context relationships when integration code is ambiguous.
11. Distill the core domain out of supporting mechanisms when strategic logic is buried.

## Output expectations

Implementing a feature, default to producing: bounded context ownership; domain terms first; entities or value objects where justified; aggregates when invariants require a consistency boundary; specifications or policies when named rules must be evaluated or combined; repositories for aggregate persistence; factories when creation is non-trivial; application services for orchestration; explicit translation at external boundaries; visible context relationship choices when integrating with other models; simpler supporting or generic subdomain designs when rich modeling is not justified.

Reviewing code: identify model-language mismatch, missing value objects, passive data-structure symptoms, bad aggregate boundaries, context leakage, infrastructure-driven modeling, missing explicit constraints or specifications, weak core-domain distillation, and context map and large-scale structure problems; propose concrete DDD refactorings.

Modifying code: improve the model first where safe; do not deepen technical shortcuts that weaken the domain language; keep business meaning more explicit after the change than before it; preserve the model's strategic priorities.
