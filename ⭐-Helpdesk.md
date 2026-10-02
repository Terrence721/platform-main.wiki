A real help desk app, built in this repo to show the 13 modules working together in one application, not one at a time. It replaces a port of upstream's `standalone-app` demo, which was dropped on 2026-10-02 for being too much like an example app. Tracked in [#303](https://github.com/Terrence721/platform-main/issues/303); the full plan is in [its plan comment](https://github.com/Terrence721/platform-main/issues/303#issuecomment-5940331619).

**What it does (first version):** tickets with a status (new → open → pending → resolved → closed), priority, requester, assignee, queue, tags and an SLA due time; public replies and internal notes on each ticket; agents and admins who sign in, with customers as the requesters; admin screens for queues, customers and canned replies; and live updates, so a ticket change reaches every signed-in agent at once.

**Decisions:** Angular Material for the UI; a NestJS API; PostgreSQL through Drizzle; Docker Compose for the database, API and app (which also covers [#20](https://github.com/Terrence721/platform-main/issues/20)); real sign-in from the start (JWT access and refresh tokens, hashed passwords, roles).

**Where each module comes in:**

| Feature                                | Modules                                                                                                 |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Ticket list and detail                 | `store`, `entity`, `effects`, `operators` (`tapResponse`, `concatLatestFrom`)                           |
| Filters and selected ticket in the URL | `router-store` selectors, `router-store/data-persistence` (`navigation`, `optimisticUpdate`)            |
| Admin screens                          | `@ngrx/data`                                                                                            |
| Session and live updates               | `signals`: `signalStore`, `rxMethod`, events                                                            |
| Reply composer                         | `component-store`                                                                                       |
| Templates                              | `component` (`ngrxLet`, `ngrxPush`)                                                                     |
| Tooling                                | `store-devtools`, `eslint-plugin` configs, `schematics`, `store/testing` in specs, Playwright e2e tests |

**Status (2026-10-02):** the scaffold is merged and renamed: an Angular Material shell in [`projects/helpdesk`](https://github.com/Terrence721/platform-main/tree/main/projects/helpdesk) (zoneless, with the root store, router-store, functional effects and devtools), 7 tests. Next is the foundations phase: a shared contract library, the NestJS API, Docker Compose with PostgreSQL, and the database schema. Every file lands through its own issue and PR, with its spec in the same PR.
