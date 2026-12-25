# OBEY Domain-Driven Design by Eric Evans

## Purpose

This repository follows **Domain-Driven Design**: optimize for a precise model, ubiquitous language, explicit bounded contexts, rich behavior where complexity exists, disciplined aggregates, protected invariants, and separation from infrastructure. `MUST` is binding, `SHOULD` a strong default, `MUST NOT` forbidden. The `.mini.md`/`.nano.md` siblings are the condensed form; this is the deep reference.

**Primary directive:** when uncertain, prefer the option that makes the domain model clearer. Do not optimize for fewer files, generic reuse, CRUD, object-relational mapping, delivery-layer or framework convenience, or short-term speed over model clarity. Business meaning comes first.

DDD here does **not** mean ceremony layers, renamed services, verbose CRUD wrappers, field-and-setter entities, everything an aggregate, every pattern everywhere, or overengineering simple subdomains. It **does** mean business concepts, rules in domain language, explicit boundaries, invariants in the model, deliberate identity/value/lifecycle/consistency, explicit translation, and aggressive simplification outside the core.

## Discovering the Model

Treat the model as discovered, not invented from technical structure: never start from database tables and call it the domain model, and never treat the first model as final.

- Before adding abstractions, identify what domain experts call the concept. Ambiguity means look for missing domain distinctions, not generic names; do not hide complexity behind `type`, `status`, or `metadata` fields.
- Ask what business rule, policy, lifecycle, or invariant the code expresses. Prefer a deeper model that clarifies behavior over a shallow one that merely stores data.
- Awkward code, contradictory language, repeated conditionals, awkward APIs, and repeated failed attempts signal a shallow model. Listen for domain language missing from code, read domain references, policies, regulations, and prior art, and try multiple model shapes for complex concepts before settling.
- Promote hidden constraints, policies, and processes into explicit concepts; name the concept before choosing its implementation form; prefer clear domain objects over anonymous helpers for business meaning. Rules do not live in comments, and contradictions are modeling signals, not edge cases.
- Expect the model to change after deeper insight. A breakthrough is a candidate for deliberate refactoring, not churn: weigh explanatory power against migration cost, preserve behavior while migrating in safe steps, and seek concepts that simplify many special cases at once. Do not reject a better model because the current one works, avoid big-bang rewrites when incremental migration is possible, and return to basics when the model grows too elaborate.
- Rename and redraw boundaries as insight improves, capturing new concepts in names, tests, APIs, and modules. Refactoring is model discovery, not just cleanup.

### Model-driven design and scenarios

The implemented design must reflect the model used in discussion; refine whichever misaligns. Domain objects carry behavior and meaning, not just persistence state, and modelers stay close to implementation. Make concepts visible in classes, functions, modules, tests, and interfaces; prefer executable tests over disconnected documentation, using examples and scenario tests as living documentation and keeping glossary explanations close to their context. Documents and diagrams stay lightweight, current, and tied to code, emphasizing boundaries, relationships, invariants, and lifecycle over class inventory; update them when terminology or boundaries change, never let them stay authoritative after understanding moves on, and never introduce vocabulary code and tests do not use. Explanatory models teach only unless they drive code.

Validate with real scenarios exercising business decisions, not only CRUD: whether entities, value objects, aggregates, repositories, and factories collaborate naturally, plus creation, lifecycle, and cross-context translation. A procedural or awkward scenario means missing concepts or wrong boundaries. Performance tuning follows clarity; do not distort the model prematurely.

## Ubiquitous Language

Inside a bounded context, use the exact terms domain experts use: one concept, one name; one name never means two concepts. Methods, tests, and modules share the vocabulary, and code is renamed as understanding improves — bad names are not kept because they exist in the database. Operation names express the domain action: in a shipping model, `Cargo`, `Itinerary`, `Handling Event`, and `Route Specification` appear directly, and operations read as changing a cargo destination, adding a handling event, checking allocation, or applying an overbooking policy. Avoid technical placeholders and synonyms where a precise term exists, and never import names from another context without translation.

## Architecture and Layers

The domain layer holds the model and business rules. Separate presentation, application coordination, domain behavior, and infrastructure when the domain is complex enough to need model-driven design; application code coordinates without owning domain decisions, and infrastructure and framework concerns stay outside domain objects. UI screens, database tables, and framework annotations must not define the vocabulary, and UI, jobs, or scripts must not carry domain rules while domain objects stay passive. Use **Smart UI** only for simple applications where rich abstraction, reuse, integration, and deep rules do not matter.

## Bounded Contexts and Strategic Design

Every substantial domain area belongs to a clearly identified bounded context, and a model is valid only inside its own context. Foreign concepts are not imported as if native, translation across contexts is explicit, and shared models are forbidden unless intentionally governed as a shared kernel — no giant company-wide model, no `shared/domain` package erasing boundaries, no aggregate type reused across unrelated contexts. Keep package/module/namespace ownership explicit, model `Customer` separately per context when meanings differ, and prefer context-specific contracts, IDs, published language, or anticorruption layers over shared classes.

Invest most care in the **core domain** — what creates strategic advantage — protecting it from foreign models, vendor schemas, and generic abstractions, and keeping it expressive and easy to find. Do not over-model supporting and generic subdomains; simpler models suffice where complexity is low. Integration relationships and translation ownership are visible in code, upstream/downstream influence shows in adapters and contracts, and legacy vocabulary must not dominate the core. Context relationships, distillation, large-scale structure, and strategic decision making are in the strategic detail file below.

## Tactical Patterns

### Entities

Use an entity when identity, lifecycle, or continuity matters — when rules depend on "which one," not only "what value." Entities have explicit, stable identity, protect their valid state transitions, and expose intention-revealing behavior, not arbitrary state changes: destination changes and handling-event additions are model operations, not procedural data edits, with state hidden behind meaning-encoding methods. In a behavior-rich domain an entity is never a passive record or persistence shell — no public setters for every field, no services manually editing all entity state, no UI or application code deciding valid transitions.

### Value objects

Use a value object when a concept is defined by attributes rather than identity, has validation or behavior, or a primitive would hide meaning. Value objects are immutable by default, construction guarantees validity, equality is by value, and the concept's validation lives inside it. Name them after the domain concept, not the primitive representation, and keep side-effect-free operations near the value. Replace primitive obsession where the concept matters — wrap named quantities, ranges, codes, measurements, descriptive wholes, and meaningful identifiers instead of repeating validation across handlers. Invalid values must not exist temporarily without an explicit model for incompleteness.

### Associations and modules

Model associations only when they support behavior or meaning; prefer simpler, navigable associations over fully connected graphs, reduce bidirectional ones unless required, and reference other aggregates by identity unless traversal is part of an invariant boundary. Associations created only because persistence supports them, and graphs that hide aggregate boundaries, are forbidden. Modules communicate concepts and context ownership, organized by model meaning rather than only technical layers, keeping together what changes together and splitting what evolves independently; package names match the ubiquitous language and concepts are discoverable from the directory structure. `models`, `services`, `utils`, and `helpers` must not dominate.

### Aggregates

Aggregates are **consistency boundaries**, not object graphs. Design them around invariants that must be consistent immediately, keep them as small as possible, and route every modification affecting their invariants through the root, which holds the invariant-protecting methods and encapsulates internal members. Reference other aggregates by identity unless stronger consistency is truly required; align transactions with invariants and never expand them across aggregates for convenience or because references make it easy. Handle cross-boundary consistency deliberately when an invariant belongs to no single aggregate. Large ORM-convenience graphs, roots exposing internal collections for arbitrary external changes, and confusing parent-child structure with aggregate boundaries are forbidden.

### Domain services

Use a domain service only when behavior is domain-significant, has no natural entity or value-object home, and belongs to the ubiquitous language. It expresses a domain concept, sounds like the business, and coordinates domain concepts, not infrastructure. Behavior that belongs on an entity or value object stays there; do not thin entities by moving behavior out or extract it prematurely. One `*Service` holding all rules for an area, a service with dozens of unrelated policies, and "domain services" wrapping repositories or technical clients are forbidden.

### Explicit concepts and specifications

Make implicit constraints explicit, and model domain processes as objects when the process has business meaning, not as scripts or transaction handlers. Extract repeated conditionals into named concepts — route specifications, overbooking policies, allocation rules — not anonymous booleans or flags hiding a named rule. A **specification** is a named, combinable rule answering whether something satisfies a criterion, in domain language, not query language; use specifications for policy, validation, selection, and compatibility, keeping persistence querying separate unless translation is deliberate. A specification is not a persistence query builder.

### Repositories

Repositories give access to aggregates as part of the model: for aggregate roots, not every table; interfaces defined by the domain or application model that uses them; returning domain objects or domain-oriented results without exposing database structure; contracts reflecting intent; never universal query utilities. They reconstitute and persist aggregates with mapping hidden in the implementation, prefer focused methods over giant generic CRUD when intent matters, keep reconstitution separate from creation when that protects invariants, and express domain-rule criteria as specifications or model concepts. Clients stay independent of implementation details that implementers must understand. Generic repositories erasing domain meaning, persistence records returned into the domain, business rules in repository implementations, one repository per table, and relational design dictating identity, associations, or boundaries are forbidden.

### Factories

Use a factory when creation is complex, rule-bound, needs multiple collaborating values, or itself has domain meaning. Factories create valid objects and encode creation rules, not technical assembly; clients, endpoints, and mappers hold no construction logic and never stitch aggregates together directly. Site the factory where creation ownership fits, use constructors directly when creation is simple and intention-revealing with no complex invariants, and keep reconstitution from storage separate from new-object creation. Never build invalid objects and fix them later, and do not use a factory to hide a trivial constructor.

## Application Layer, Infrastructure, and Translation

The application layer coordinates; it does not replace the model. Application services load aggregates, call domain behavior, persist results, and coordinate side effects, transactions, and integration publication — one focused action per operation, in the ubiquitous language, orchestration distinct from business rules. They hold no core invariants, do not contain all branching logic or manipulate entity internals, and never become procedural god classes; repositories, UI handlers, and application services must not implement overlapping rules.

Infrastructure is subordinate and adapts to the model, not the reverse. ORM, serializers, external clients, delivery, messaging, caches, and framework types stay out of the domain model, and persistence shape does not define domain shape: no concepts named after tables, no aggregates designed around lazy loading, no entity methods existing only for persistence, no transport representations as domain objects.

Translation is mandatory at context boundaries and usually between domain and transport/persistence representations. Anticorruption layers preserve the local model rather than mirror foreign ones; foreign terms do not invade the local language. Translate external IDs, statuses, and vocabularies explicitly, map transport input to local commands, and keep persistence and integration models outside the core. Passing external API models deep into the domain, reusing one representation as delivery input, persistence record, domain object, and integration message, and adopting vendor status codes as terminology are forbidden.

## Supple Design

Interfaces reveal intention in domain language, named for what the business accomplishes. Prefer side-effect-free calculations and queries, separate commands from queries where side effects would surprise, and never combine asking and mutating. Assertions and invariants are explicit, checked where invalid states enter — not only in comments or UI/application validation. Shape objects around conceptual contours, find cohesive concepts hidden in long methods, conditionals, and parameter groups, and use standalone classes without needless dependencies. Favor operations closed under meaningful domain types when that clarifies. Use declarative design when rules become easier to read, combine, and verify — AND/OR/NOT combinations only while readable, subsumption when inclusion matters, a DSL only when it simplifies real expression; declarative frameworks that obscure rules are forbidden.

## Analysis and Design Patterns

Use prior modeling knowledge when it fits, adapting analysis patterns to the context, never forcing one against local language. Search literature, prior art, and formalisms when the team lacks concepts; validate reference models against local language; use exploration teams only when findings are tested in code and returned. Use design patterns only when they express the model — `Strategy`/`Policy` for interchangeable policies, `Composite` for recognized part-whole structures — with pattern names subordinate to domain names. Familiarity-driven patterns and objects named after patterns are forbidden.

## Generating Code

1. **Identify the concept first** — bounded context, domain term, pattern kind (entity, value object, aggregate, domain service, repository, factory, specification), and the invariants that matter. Do not start from delivery code, persistence model, schema, or REST shape unless the task is purely infrastructural.
2. **Model over plumbing** — with real rules, put behavior in the model, add value objects, define aggregate boundaries, use domain language in APIs; never default to procedural services over passive records.
3. **Primitives only when meaningless** — wrap them when meaning, validation, units, or invariants matter.
4. **Invariants at the model boundary** — UI, application, or repository validation is never the primary protection.
5. **Persistence-ignorant model** — types and boundaries are not shaped for ORM convenience.
6. **Contexts visible in structure** — feature/context ownership in modules, not generic folders hiding boundaries.
7. **Explicit translation** — another context, system, transport, or persistence format means translation, not leakage.
8. **Extract implicit concepts** — conditionals, flags, validation blocks, and repeated calculations with business meaning become value objects, policies, specifications, or domain services.
9. **Strategic priorities** — more modeling care for the core than supporting/generic subdomains; context relationships and distillation choices stay visible where they affect code.

## Testing

Domain tests first: entity invariants, value-object validity, aggregate behavior, domain services, specifications and explicit constraints, application orchestration, and context translation/anticorruption layers. Tests read in the ubiquitous language — core tests like executable examples — verifying allowed and forbidden transitions, that invalid objects cannot be created through supported paths, and that translation preserves meaning so one context does not break another's assumptions. Infrastructure tests stay separate. Tests named in transport vocabulary, tests of persistence details instead of domain meaning, missing invalid-transition coverage, and generic-plumbing tests while core policy goes untested are forbidden.

## Final Checklist

Revise before shipping if any answer is no:

- Bounded context clear, ubiquitous language used consistently?
- Important concepts explicit, value objects where primitives hide meaning?
- Entities protecting transitions, aggregate boundaries clear and small?
- Cross-aggregate references by identity unless stronger consistency is required?
- Repositories aligned to aggregates, not tables?
- Specifications, policies, or explicit constraints where repeated rules need names?
- Application services orchestrating, not owning all rules; no god services, no passive domain objects in a complex domain?
- Model protected from transport, persistence, and vendor models; boundaries translated explicitly, integration relationship clear?
- Core domain visible and protected from generic mechanisms; large-scale structure helping, not freezing?
- Simple subdomains free of over-modeling?

When uncertain, choose what sharpens the language, protects invariants inside the model, keeps contexts explicit, reduces primitive obsession, and keeps infrastructure subordinate. Reject changes that make code more generic but the domain less clear.

## Detail Files

- `~/workspace/custom-skills/domain-driven-design/strategic-design-patterns.md` — context relationships and transformations, distillation, large-scale structure, strategic decisions. Open with `muse.read` when choosing how contexts relate or distilling the core.
- `~/workspace/custom-skills/domain-driven-design/review-and-refactoring.md` — review rules by category, forbidden-patterns catalog, refactoring sequence, output expectations. Open with `muse.read` when reviewing code or planning a refactoring.
