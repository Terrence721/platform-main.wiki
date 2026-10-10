A personal demonstration workspace: all 13 real, MIT-licensed `@ngrx/platform` packages added module by module, with specific pieces **redesigned by choice** — not copied verbatim — where the point is a defensible, different architectural call instead of reproducing an existing one. Not affiliated with the upstream [@ngrx/platform](https://github.com/ngrx/platform) project.

This wiki is a set of short pointers, not a duplicate of the real documentation — each page states one thing worth knowing and links to the authoritative source (`docs/`, `todo.md`, the issue/PR that did the work) rather than repeating it. For the full picture, start with [`README.md`](https://github.com/Terrence721/platform-main#readme) and [`todo.md`](https://github.com/Terrence721/platform-main/blob/main/todo.md) in the main repo.

## Cross-cutting

- [Composition over Inheritance](./⭐-Composition-Over-Inheritance) — why 6 real ngrx classes were redesigned off of `extends Observable`/`Subject`
- [Schematics Consolidation](./⭐-Schematics-Consolidation) — 8 duplicated `ng-add` schematics merged into 1, on purpose, at a real cost
- [Code Review Audit](./⭐-Code-Review-Audit) — the completed per-module, per-file review (issue [#32](https://github.com/Terrence721/platform-main/issues/32)), then the migrations and the Helpdesk's own 123 files ([#1001](https://github.com/Terrence721/platform-main/issues/1001))
- [Testing Strategy](./⭐-Testing-Strategy) — Vitest, the live HTML report, and a real 18x perf fix
- [CI and Security](./⭐-CI-and-Security) — CodeQL findings, Dependabot remediation, Nx task-graph races
- [Upstream Comparison](./⭐-Upstream-Comparison) — what real ngrx/platform has that this repo doesn't, and why (real gap vs. deliberate exclusion)
- [Helpdesk](./⭐-Helpdesk) — the real app that uses every module: a help desk with a NestJS API, PostgreSQL and sign-in ([#303](https://github.com/Terrence721/platform-main/issues/303)), where customers can now report issues with no account ([#1026](https://github.com/Terrence721/platform-main/issues/1026))

## Modules

Store-dependent (carry the composition-over-inheritance ripple):

[Store](./⭐-Store) · [Schematics Core](./⭐-Schematics-Core) · [Entity](./⭐-Entity) · [Effects](./⭐-Effects) · [Operators](./⭐-Operators) · [Router Store](./⭐-Router-Store) · [Store Devtools](./⭐-Store-Devtools) · [Data](./⭐-Data) · [Schematics](./⭐-Schematics)

No `@ngrx/store` dependency (no ripple to carry):

[Component Store](./⭐-Component-Store) · [Signals](./⭐-Signals) · [Component](./⭐-Component) · [Eslint Plugin](./⭐-Eslint-Plugin)

## Elsewhere

- [Live test report](https://terrence721.github.io/platform-main/) / [at-a-glance summary](https://terrence721.github.io/platform-main/summary.html) — redeployed on every push to `main`
- [Portfolio page](https://terrence721.github.io/platform-main/portfolio.html)
- [GitHub Project board](https://github.com/users/Terrence721/projects/2)
- [HelpDesk board](https://github.com/users/Terrence721/projects/11), the Helpdesk app's own
- [Helpdesk live demo](https://terrence721.github.io/platform-main/helpdesk/), in the browser with no server
