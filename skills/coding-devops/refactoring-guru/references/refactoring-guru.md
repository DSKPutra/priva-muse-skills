# OBEY Refactoring.Guru

## Source and Scope

Paraphrased operational rule set for AI coding agents, derived from the public Refactoring.Guru refactoring process, code-smell catalog, and refactoring technique catalog: <https://refactoring.guru/refactoring>, <https://refactoring.guru/refactoring/what-is-refactoring>, <https://refactoring.guru/refactoring/technical-debt>, <https://refactoring.guru/refactoring/when>, <https://refactoring.guru/refactoring/how-to>, <https://refactoring.guru/refactoring/smells>, <https://refactoring.guru/refactoring/catalog>, and <https://refactoring.guru/refactoring/techniques>. The crawl intentionally excluded example code, images, premium course pages, design pattern pages, legal pages, and non-refactoring navigation. This is not a copy of the site.

This file is binding engineering policy: `MUST` is binding, `SHOULD` is a strong default, and `MUST NOT` is forbidden. The full smell catalog with treatments and the full technique playbook live in the detail files at the end; this file holds the process, diagnosis, and stop rules that apply on every refactoring.

## Purpose and Primary Directive

Refactoring is the controlled process of improving code structure without adding new functionality: identify code smells before and during a change, decide whether refactoring is justified now, select the smallest technique that addresses the smell, keep each transformation behavior-preserving, and leave code simpler, clearer, and cheaper to change.

Clean code here means code that is obvious to other programmers, avoids duplicated knowledge and duplicated control flow, has a minimal number of moving parts, passes the relevant tests, and is easier and cheaper to maintain than the code it replaced.

When changing existing code, first diagnose the smell that makes the change hard, then choose the smallest refactoring that removes or isolates it while preserving behavior. Never treat refactoring as a vague cleanup pass. Every refactoring MUST have a specific smell, friction, or maintenance cost it addresses; a bounded transformation; a verification path; and no hidden feature change.

## Refactoring Process

### Keep Refactoring Separate

- MUST NOT mix direct feature development and refactoring in one indistinguishable edit; SHOULD separate them at least by commit, patch section, or clearly labeled step.
- MUST preserve existing behavior during refactoring, and MUST call out any behavior change as feature work or bug fixing, not refactoring.
- SHOULD refactor before feature work when dirty code blocks understanding or makes the feature awkward, and after feature work when the feature leaves new duplication, awkward names, or unnecessary structure.

### Work in Small Steps

- MUST apply refactoring as a sequence of small changes, keeping the program in working order after each meaningful step when practical, and SHOULD run relevant tests after each risky structural change.
- MUST stop and reduce scope when a refactoring becomes too large to reason about locally.
- SHOULD prefer several named transformations over one broad rewrite. MUST NOT use refactoring as cover for uncontrolled redesign.

### Verify Continuously

- MUST identify the relevant test or check before risky refactoring, and MUST run all relevant existing tests after it.
- If tests fail, MUST decide whether the refactoring changed behavior or the tests were too coupled to implementation details; MUST fix refactoring mistakes before continuing.
- SHOULD replace or lift brittle low-level tests when they block behavior-preserving structure changes. MUST NOT delete failing tests to make a refactoring appear successful.

### Keep the Result Cleaner

- Refactoring succeeds only if the code becomes cleaner in the area touched; MUST NOT perform one that leaves the code just as unclear, duplicated, or bloated.
- SHOULD pause and re-diagnose when a chain of small edits is not improving clarity.
- SHOULD consider a planned rewrite only when the code is extremely sloppy, tests exist or are added first, and enough time is explicitly allocated.

## When to Refactor

- **Rule of Three:** MAY implement a first occurrence directly, SHOULD tolerate a second similar occurrence when the abstraction is still uncertain, MUST consider refactoring on the third. MUST NOT abstract coincidental similarity before the repeated responsibility is clear.
- **While adding a feature:** SHOULD refactor first when existing code is too dirty to understand the change safely, reshape the local structure so the feature becomes straightforward, keep preparatory refactoring separate from the feature behavior, and pay down the specific debt that blocks it.
- **While fixing a bug:** SHOULD inspect the area around the bug for hidden complexity, duplication, and unclear ownership, and clean the structure that allowed the bug to hide when the cleanup is small and local. MUST preserve the bug fix as a separate behavior change from the supporting refactor.
- **During code review:** SHOULD use review as the last chance to catch smells before code becomes public, fix simple smells immediately when review context and ownership allow, estimate and isolate larger smells instead of smuggling them into the reviewed change, and collaborate with the author when a smell needs judgment about intent.

## Technical Debt Rules

- Treat technical debt as a cost that compounds by slowing future development. MUST NOT justify patches, kludges, missing tests, or unclear structure as harmless if they make later changes slower or riskier.
- SHOULD expose the debt source when it comes from business pressure, missing tests, weak modularity, delayed refactoring, poor documentation, isolated branches, or inconsistent standards.
- MUST prioritize debt that affects current change speed, correctness, or team understanding, and SHOULD reduce it incrementally through ordinary feature and bug work.
- MUST NOT delay all refactoring until a future cleanup project unless the current change cannot safely absorb it.

## Smell Detection

When touching existing code, scan in this order: (1) Bloaters — code grew too large to understand or change; (2) Object-orientation abusers — inheritance, type codes, or conditionals misusing the object model; (3) Change preventers — one change forces edits in too many places, or one class changes for unrelated reasons; (4) Dispensables — code without earning its maintenance cost; (5) Couplers — classes know too much about each other or delegate so much that responsibility disappears; (6) Library gaps — external classes force duplicated workarounds.

For each smell: identify the symptom, why it makes change harder, and the matching treatment; check whether the treatment creates worse coupling or unnecessary abstraction; apply the smallest useful refactoring.

### Diagnose, Treat, Verify, Stop

1. **Diagnose:** name the visible symptom and the maintenance cost, whether the smell is local, repeated, or architectural, and whether it is real or only a style preference.
2. **Treat:** pick the catalog technique that directly addresses the smell, preferring a smaller technique before a larger structural move; note the expected cleaner end state before editing; reject a treatment whose own tradeoff is worse than the smell.
3. **Verify:** identify existing tests, characterization checks, type checks, or manual checks before moving code; run the relevant check after each risky step; if behavior changes, stop treating the change as refactoring and isolate the behavior change.
4. **Stop:** when the named smell is gone or materially reduced; when the next improvement requires a different smell diagnosis; when the refactoring would cross ownership, public API, or feature scope without explicit approval; or when the code is clean enough for the requested change and further cleanup is speculative.

MUST NOT continue refactoring just because another smell was discovered. Record the next smell separately unless it blocks the current change.

### Smell Exceptions

- MUST NOT treat every smell mechanically; confirm the treatment improves clarity for this codebase.
- MAY leave a simple conditional alone when polymorphism would obscure a direct rule; duplicate fragments separate when the shared abstraction would be less obvious than the duplication; comments that explain why, external constraints, or algorithms that resisted simpler structure; a small class that communicates a real extension point or boundary; behavior separate from data when the design intentionally supports interchangeable behavior; and long parameter lists temporarily when removing parameters would create stronger unwanted dependencies.
- MUST document or report intentional non-treatment when a visible smell is left in touched code.

## Smell Index

Triggers only — full treatments, fallbacks, risky options, and cautions for each smell are in the smells detail file.

- **Bloaters:** Long Method (understanding requires scrolling, comments, or mental bookkeeping); Large Class (too many fields, methods, responsibilities, or lines for one concept); Primitive Obsession (primitives, strings, numbers, constants, or arrays standing in for meaningful concepts); Long Parameter List (more than three or four parameters, or callers must memorize argument order); Data Clumps (the same group of values in multiple fields, signatures, or calls).
- **Object-orientation abusers:** Switch Statements (complex `switch` or repeated `if` chains on type, mode, or category); Temporary Field (fields meaningful only in special circumstances, empty or invalid otherwise); Refused Bequest (a subclass inherits behavior or data it does not use or cannot honor); Alternative Classes with Different Interfaces (two classes do the same job with different method names or signatures).
- **Change preventers:** Divergent Change (one class must change for many unrelated reasons); Shotgun Surgery (one conceptual change forces many small edits across many classes); Parallel Inheritance Hierarchies (adding a subclass in one hierarchy requires a matching subclass in another).
- **Dispensables:** Comments (explaining what unclear code does rather than why it exists); Duplicate Code (identical fragments, or the same job under slightly different wording); Lazy Class (no longer does enough to justify its maintenance cost); Data Class (only stores data with crude getters/setters while clients perform the behavior); Dead Code (unused variables, parameters, fields, methods, classes, files, or unreachable branches); Speculative Generality (abstractions, parameters, hooks, fields, or classes only for imagined future needs).
- **Couplers:** Feature Envy (a method uses another object's data more than its own); Inappropriate Intimacy (classes rely on each other's internals); Message Chains (client code navigates a chain of objects to reach data or behavior); Middle Man (a class mostly forwards calls, adding no policy, coordination, or protection); Incomplete Library Class (an external library class lacks needed methods and cannot be changed directly).

## Technique Index

Each technique's symptom, use and avoid conditions, safe steps, verification, and execution-safety rules are in the technique detail files. Choose by diagnosed smell, starting with the preferred treatment in the smells detail file; use a fallback only when the preferred treatment is blocked, and treat risky options as requiring stronger tests and explicit justification.

- **Composing Methods:** Extract Method, Inline Method, Extract Variable, Inline Temp, Replace Temp with Query, Split Temporary Variable, Remove Assignments to Parameters, Replace Method with Method Object, Substitute Algorithm.
- **Moving Features Between Objects:** Move Method, Move Field, Extract Class, Inline Class, Hide Delegate, Remove Middle Man, Introduce Foreign Method, Introduce Local Extension.
- **Organizing Data:** Self Encapsulate Field, Replace Data Value with Object, Change Value to Reference, Change Reference to Value, Replace Array with Object, Duplicate Observed Data, Change Unidirectional Association to Bidirectional, Change Bidirectional Association to Unidirectional, Replace Magic Number with Symbolic Constant, Encapsulate Field, Encapsulate Collection, Replace Type Code with Class, Replace Type Code with Subclasses, Replace Type Code with State/Strategy, Replace Subclass with Fields.
- **Simplifying Conditional Expressions:** Decompose Conditional, Consolidate Conditional Expression, Consolidate Duplicate Conditional Fragments, Remove Control Flag, Replace Nested Conditional with Guard Clauses, Replace Conditional with Polymorphism, Introduce Null Object, Introduce Assertion.
- **Simplifying Method Calls:** Rename Method, Add Parameter, Remove Parameter, Separate Query from Modifier, Parameterize Method, Replace Parameter with Explicit Methods, Preserve Whole Object, Replace Parameter with Method Call, Introduce Parameter Object, Remove Setting Method, Hide Method, Replace Constructor with Factory Method, Replace Error Code with Exception, Replace Exception with Test.
- **Dealing With Generalization:** Pull Up Field, Pull Up Method, Pull Up Constructor Body, Push Down Field, Push Down Method, Extract Subclass, Extract Superclass, Extract Interface, Collapse Hierarchy, Form Template Method, Replace Inheritance with Delegation, Replace Delegation with Inheritance.

## Safety, Tradeoffs, and Anti-Patterns

- MUST choose a treatment based on the smell, not on a preferred pattern or a modern-sounding name. MUST NOT introduce polymorphism, inheritance, bidirectional links, or new classes when a simpler extraction or rename solves the problem.
- SHOULD prefer local simplification before hierarchy changes, names and extracted methods before comments, and deleting unused structure before extending it.
- MUST NOT remove parameters, associations, or abstractions if doing so creates worse coupling or hides required variation; SHOULD preserve domain meaning when replacing primitives or arrays with objects; SHOULD keep behavior with the data it changes unless a deliberate interchangeable behavior model is needed.
- SHOULD use assertions for invariants, not as substitutes for normal validation, expected absence, or recoverable error handling. MUST NOT use exceptions as routine tests when callers can cheaply check the condition first.
- MUST preserve public compatibility or provide a transition path when refactoring public interfaces.
- MUST NOT turn a simple conditional into polymorphism unless variation is stable, repeated, and owned by type/state; create a parameter object from unrelated arguments just to shorten a signature; introduce a superclass or interface from coincidental method names without a real client or shared behavior; replace duplication with an abstraction that has a worse name than the duplicated code; stop at getters and setters when the real smell is behavior living outside the data; hide feature work inside a refactoring sequence; preserve a forwarding class merely because deleting it requires caller updates; use bidirectional association as a convenience shortcut when one side can receive the collaborator as a parameter or lookup; delete speculative or dead-looking code until generated, reflected, serialized, plugin-facing, and public usages are checked; inline names that explain business intent even when the body is short; move behavior away from its data if doing so creates feature envy in the opposite direction; or continue cleanup after the diagnosed smell is fixed unless the next smell blocks the requested change.

## Workflow and Review

Before editing: identify the requested behavior change or maintenance goal; scan the touched area for smells; name the primary smell, its cost, and the smallest useful refactoring; identify the expected cleaner end state and the stop condition; identify tests or checks that prove behavior is preserved; decide whether the refactoring belongs before, after, or separate from feature work.

During editing: apply one named transformation at a time; keep the code runnable after each meaningful step; rename, extract, move, inline, or encapsulate before introducing larger design structures; re-run relevant tests after risky movement, public interface changes, or changed state flow; re-check whether the chosen technique is still the smallest treatment; stop and report the new scope if the refactoring exposes a different, larger problem.

After editing, confirm: the refactoring / feature / bug-fix boundary is clear and no broader feature change was hidden in the refactor; behavior is preserved and all relevant tests pass; the code became cleaner in the touched area and the original smell is reduced or removed; the smallest suitable technique was used, without speculative abstractions or needless polymorphism, inheritance, or bidirectional associations; duplication, bloat, coupling, or unclear control flow was reduced; any public interface change received compatibility handling; no new smell was introduced, especially middle-man, speculative generality, or inappropriate intimacy; and any remaining or intentionally untreated smell is explicitly deferred with a reason rather than hidden. Report the refactoring technique used, the stop condition reached, and the validation performed.

## Detail Files

- `~/workspace/custom-skills/refactoring-guru/references/refactoring-guru-smells.md` — full catalog of all 23 smells by category, each with trigger, treatments, cautions, and its preferred / fallback / risky treatment priority. Open with `muse.read` when a smell is diagnosed and its treatment choice or cautions are needed.
- `~/workspace/custom-skills/refactoring-guru/references/refactoring-guru-techniques-1.md` — playbook and execution-safety rules for Composing Methods, Moving Features Between Objects, and Organizing Data techniques. Open with `muse.read` when applying one of those techniques.
- `~/workspace/custom-skills/refactoring-guru/references/refactoring-guru-techniques-2.md` — playbook and execution-safety rules for Simplifying Conditional Expressions, Simplifying Method Calls, and Dealing With Generalization techniques. Open with `muse.read` when applying one of those techniques.
