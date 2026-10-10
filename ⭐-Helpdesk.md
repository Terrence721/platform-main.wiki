A real help desk app, built in this repo to show the 13 modules working together in one application, not one at a time. It replaced a port of upstream's `standalone-app` demo, dropped on 2026-10-02 for being too much like an example app. Tracked in [#303](https://github.com/Terrence721/platform-main/issues/303), **complete since 2026-10-06**; its [closing summary](https://github.com/Terrence721/platform-main/issues/303#issuecomment-6019005156) lists where every module is used. [How It Fits Together](https://github.com/Terrence721/platform-main/blob/main/docs/how-it-fits-together.md) shows the whole system in one diagram.

**Try it:** the [live demo](https://terrence721.github.io/platform-main/helpdesk/) runs entirely in the browser, with no server: the real services run against PGlite in the page.

**What it does:** tickets with a status (new → open → pending → resolved → closed), priority, customer, assignee, queue and an SLA due time. People sign in with a role:

- **Agents** take unassigned tickets, move them through the workflow, and write replies to the customer and internal notes.
- **Supervisors** assign and reassign their team's tickets, follow each member's work and 3-month history, and see their team's reports.
- **Admins** create and edit accounts, and see reports for the whole help desk, a team or one agent.
- **Customers** report an issue on a public page with no account, attach up to three files, and check progress with a reference; supervisors turn each request into a ticket or dismiss it ([#1026](https://github.com/Terrence721/platform-main/issues/1026), since 2026-10-10). Pictures are redrawn on arrival, which strips hidden data such as a photo's location.

Pages update live over server-sent events, so a change reaches everyone it concerns without a reload, and sounds mark your own actions and new work arriving (with a mute switch).

**Decisions:** Angular Material for the UI; a NestJS API; PostgreSQL through Drizzle; Docker Compose for the database, API and app, so it runs with only Docker installed ([#20](https://github.com/Terrence721/platform-main/issues/20)); real sign-in with a JWT cookie, hashed passwords and role checks on every route; an optional ClamAV virus scan of attached files, which refuses uploads rather than keep them unchecked when it can't scan ([#1293](https://github.com/Terrence721/platform-main/issues/1293)).

**Where each module is used** (checked against the code when the epic closed):

| Module                          | Where                                                                      |
| ------------------------------- | -------------------------------------------------------------------------- |
| `store`, `effects`              | Session, landing page and router state                                     |
| `signals`                       | Every working page's store: `signalStore`, `rxMethod`, `withEntities`      |
| `entity`                        | The landing page's example tickets                                         |
| `operators`                     | `tapResponse` in every page store                                          |
| `router-store`                  | Router selectors in the app shell                                          |
| `data`                          | The landing page's capabilities                                            |
| `component-store`               | The landing page's ticket preview                                          |
| `component`                     | `ngrxPush` and `ngrxLet` in the app shell and landing page                 |
| `store-devtools`                | Devtools, with passwords kept out of the log                               |
| `eslint-plugin`                 | The app's lint config                                                      |
| `schematics`, `schematics-core` | The landing page's state was generated with `nx g @ngrx/schematics:entity` |

Planned but not used, because nothing in the app needed them: `concatLatestFrom`, `router-store/data-persistence` and signals events.

**Five projects:** `helpdesk` (the Angular app), `helpdesk-contract` (types and rules both sides share), `helpdesk-api` (NestJS), `helpdesk-server` (services, schema, migrations, seed) and `helpdesk-e2e`.

**Tests:** 3,101 Vitest tests across the four app projects (app 1,575, server 788, API 480, contract 258), and 24 Playwright end-to-end tests that drive the real app in a browser against the real API and PostgreSQL ([#986](https://github.com/Terrence721/platform-main/issues/986)); all but the opt-in virus-scan test run on every pull request. Every feature landed through its own issue and pull request, on the [HelpDesk board](https://github.com/users/Terrence721/projects/11).

**Audited:** once complete, all 123 of its source files were reviewed one at a time, each with its own issue and pull request, the same way as the modules ([#1001](https://github.com/Terrence721/platform-main/issues/1001), closed 2026-10-09). The fixes include a development secret that could sign production sessions, a sign-in with no attempt limit and password hashing below OWASP's cost; every finding is in [docs/helpdesk-code-review.md](https://github.com/Terrence721/platform-main/blob/main/docs/helpdesk-code-review.md).
