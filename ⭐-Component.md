`@ngrx/component` — real source (`LetDirective`, `PushPipe`), 377/377 tests passing, 0 lint errors. No `@ngrx/store` peer dependency, audited clean, no composition-ripple to carry.

Needed the same `@nx/enforce-module-boundaries` override that `signals`/`store-devtools` already carry, for the same relative `schematics-core` import inside its migrations — a small recurring piece of Nx-workspace friction, not a defect in the module itself. Not yet covered by the [code review audit](./⭐-Code-Review-Audit) — `store-devtools` is now complete; this module is among the 8 remaining, not yet started.
