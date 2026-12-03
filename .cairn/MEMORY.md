# Active Memory

<!-- Hard limit: 80 lines. Overwrite stale facts, never append a log.
     Archive finished details to .cairn/history/YYYY-MM-DD.md. -->

Last updated: 2026-12-03

## Current Focus
- Migrating agent governance from `.claude/memory` to cairn (branch `chore/cairn`, one commit ahead of `dev`).
- Then fix the red `ImportFilamentTest` (7 tests) left by the imports commit b1d1e71, pushed without running the gates.

## State
- Phase 0 done. Phase 1 (registry, tuition, receipts, absences) built on Filament; open items: grouped sibling payments, real PostgreSQL two-process check of `compteurs` concurrency, browser walk-through of the demo.
- Phase 2 built: custom fields + saved views (`dynamique`), exports, Excel import wizard (`imports`).
- Identity: Shield permissions drive policies; roles and users pages in the Paramètres cluster.
- Gates on 2026-12-03 (`vendor/` freshly installed in the main folder): Pint clean; Pest 362/369 green. All 7 red are `app-modules/imports/tests/Feature/Filament/ImportFilamentTest.php`: wizard step says `feuille` required, "asks for the name column" has no error, 5 others lose the uploaded temp file (`fopen ... does not exist`).
- The `dev` worktree (`~/chezmoi/dev/sideProjects/worktree/ecolio`) no longer exists; `ecolio/` has no `.env`.

## Open Decisions
- Spatie roles are global (teams off): one school's administration can edit `enseignant` permissions for every school. Enable teams by `ecole_id` or restrict the page before a second school.
- SMS gateway not chosen: `EnvoyeurSms` adapter only logs.
- Spec `[À confirmer]` items (real Excel file, fees, bulletin format) still unavailable: build on hypotheses, keep rules parametrable.

## Next Steps
1. Commit the cairn setup (`AGENTS.md`, `.cairn/`, `CLAUDE.md`), bring it onto `dev`.
2. Fix `ImportFilamentTest` until Pest is fully green (RED test already exists).
3. Close phase 1 leftovers (grouped payments, PostgreSQL concurrency check).
4. Real SMS adapter + mobile sync API for teachers' absences.
5. Phase 3: tutors, siblings, re-enrolment, promotion, discounts. Then phases 4, 5, 6, super_admin back-office.

## Pitfalls & Gotchas
- Without `.env` there is no `APP_KEY` and ~110 tests fail; run the suite with a throwaway key: `APP_KEY="base64:$(php -r 'echo base64_encode(random_bytes(32));')" ./vendor/bin/pest`. In the sandbox also set `TMPDIR` to the session scratchpad.
- `rtk` printed `pint: ok` when `vendor/bin/pint` did not exist: check `vendor/` before trusting a green gate.
- SQLite ignores `lockForUpdate`: receipt concurrency is not proven by the suite.
- Locale forced to `fr` in `config/app.php`; never read it from the environment.
- Filament injects closure params by NAME: a filter `->query()` closure must name its builder `$query`.
- Livewire swallows aborts: assert `->assertNotFound()`. Filament widgets are lazy: test them with `Livewire::test(Widget::class)`, not HTTP text.
- Filament array-record tables cache records per component: use a fresh `Livewire::test` after an action or failed validation.
- No Node, so no Tailwind build: prefer Filament components over custom Blade.
- Unit tests cannot touch Eloquent models with dates (app not booted): put them in `tests/Feature`.
- Old dev DBs hold pre-module class names in activity-log/permission rows: `migrate:fresh --seed`. Run `php artisan migrate` after pulling new modules.
- Claude cannot read `.env*` nor use curl/wget: rely on Pest Feature tests; use `php artisan env`. `.env.example` still says `APP_LOCALE=en`.
- Composer: never store a token; a bad one in `~/.config/composer/auth.json` is removed with `composer config --global --unset github-oauth.github.com`.
- Fee model: type de frais (periodicite) → tarif (year/level/class) → echeances per enrolment; register tabs split by `Periodicite::estPonctuelle()`.
