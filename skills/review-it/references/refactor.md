# Refactor

Part of this guide is editorial judgement rather than a condensed source.

## Scope

Review the design and maintainability of the change: whether it fits the codebase, reuses what exists, sits in the right layer, and stays as simple as the problem allows. Judge the change, not the whole module: report what it introduces or worsens.

Belongs here:
- Duplication of logic that already exists in a helper, service, hook or component.
- Wrong layer or abstraction, coupling, leaky types, dead code, needless complexity, over-engineering.
- Inconsistency with the conventions the codebase has converged on.

Does NOT belong here:
- Wrong behaviour on unusual input, races, missing error handling: **edge-case**.
- Injection, authorization, secrets, unsafe input handling: **security**.
- Slow queries, re-renders, memory, bundle size: **performance**.
- Missing or weak tests: **tests**.
- Flows, copy, feedback to the user: **ux**. Visual polish: **ui**. Keyboard, ARIA, contrast: **accessibility**.
- Formatting, import order, quote style and anything a linter or formatter enforces.

## Code checklist

**Reuse and duplication**
- Search the codebase for an existing helper, service, hook, component, constant or type before accepting new code that does the same thing. Name the existing symbol and its path.
- Flag near-copies of a function or component with small edits, which will drift apart.
- Flag the same literal (status string, URL, limit, role name) repeated where an enum or constant already exists.
- Flag a new dependency that duplicates one already in the manifest (second date library, second HTTP client).

**Layering and boundaries**
- UI code querying the database or calling a third-party SDK directly when the project routes this through a service or API layer.
- Business rules living in controllers, views, templates or migrations instead of the domain or service layer the project uses.
- Imports reaching into another module's internals instead of its public entry point; new circular dependencies.
- Persistence or transport shapes (ORM rows, raw API payloads) leaking into callers that should receive a domain type.
- A "utils" or "helpers" file gaining unrelated responsibilities.

**Coupling and cohesion**
- A change that forces edits to N files in lockstep where a single seam would do.
- Functions doing several unrelated things; boolean or mode parameters that switch between distinct behaviours.
- Hidden dependencies: global state, singletons or environment reads deep inside logic that should receive them as arguments.
- Shotgun configuration: the same setting read or defaulted in several places.

**Types and contracts**
- `any`, unchecked casts, non-null assertions or ignore directives that silence the type system on a new path.
- Types that allow impossible states (several optional flags instead of a discriminated union or enum).
- Public signatures widened or changed without need, breaking callers one hop away.
- Return types that mix error and value inconsistently with the rest of the module.

**Complexity and over-engineering**
- Abstractions with one implementation and no second one in sight: factories, strategies, generic wrappers, plugin systems.
- Configuration options or parameters no caller uses.
- Deep nesting, long functions or long parameter lists that a guard clause or a small extraction would flatten.
- Clever code (dense one-liners, metaprogramming) where a plain version reads the same.

**Dead and leftover code**
- Unused exports, parameters, variables, branches and imports introduced by the change.
- Code made unreachable by the change but not removed: old implementation kept next to the new one, flags now always on.
- Commented-out blocks, debug logging, TODOs without an owner or issue.

**Naming and conventions**
- Names that lie about what the code does, or the same concept named differently from the rest of the codebase.
- A new way of doing something the codebase already does one way (data fetching, error handling, validation, styling, file layout). Name the established pattern and a file that follows it.
- Departures from rules written in CLAUDE.md, AGENTS.md, CONTRIBUTING or ADRs.

## Severity

Refactor never goes above High. When the design already produces a wrong result you can show, that is a finding for edge-case, not refactor.

- **High**: a structural problem that will cause bugs or block upcoming work. Example: a new pricing function copies the existing one with one rule changed; the next tax fix lands in only one copy and invoices diverge.
- **Medium**: a maintainability cost each future change will pay. Example: the new component calls the database client directly while every other screen goes through the repository layer, so caching and permission checks applied there are skipped later.
- **Low**: a local clarity issue with little blast radius. Example: a new helper named `processData` returns a formatted date; callers must read its body to use it.

## False positives

Do not report:
- Style a linter or formatter catches or could catch.
- Taste: a different but equally valid structure, naming or decomposition.
- Code that follows an existing project convention, even one you would design differently.
- Duplication of two or three trivial lines, or similar code that serves distinct concepts and will evolve separately.
- "Could be more generic" when there is one caller and no stated second use.
- Large-scale refactors of code the change does not touch.
- Abstractions or indirections required by the framework or explicitly documented in an ADR.
- Anything without a concrete scenario of what goes wrong or what costs more because of it.
