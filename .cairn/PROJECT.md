# Project Architecture

Mode: DDD (layered, one module per bounded context)

Product: Écolio, multi-tenant private-school management (registry, tuition receipts, absences, Excel import; later grades, parent portal), sold by subscription in Madagascar. Source of truth: `docs/SPEC_ecolio_2026-11-18_v2.md` (rules `RG-*`, criteria `CA`, phases in section 11). `[Hypothèse]` / `[À confirmer]` items are not facts.

## Detected Architecture

- Language: PHP 8.5
- Framework: Laravel 13, Filament 5 panel (Livewire) for the whole web UI, InterNACHI/Modular modules. No Node toolchain.
- Pattern: layered DDD per bounded context in `app-modules/<context>/src/` (`Http` → `Application` → `Domain` ← `Infrastructure`), one Filament plugin per module.
- Test command: `./vendor/bin/pest` (in-memory SQLite; module tests found via `Pest.php` `in('Feature', '../app-modules/*/tests/Feature')`)
- Lint command: `./vendor/bin/pint --test` (fix with `./vendor/bin/pint`)
- DB: PostgreSQL in prod, SQLite in tests: avoid SQLite-only SQL; `lockForUpdate` is a no-op on SQLite.

## Modules (`app-modules/`, namespace `Modules\<Name>\`)

tenancy (shared kernel), platform, identity, audit, scolarite, eleves, finance, absences, dynamique (custom fields, saved views), imports. Planned: notes, communications.
`app/` holds only the shell: `EcolePanelProvider` (`/ecole/{slug}`, `->tenant(Ecole::class)`), `routes/api.php` (`/api/v1`, imports module controllers), `routes/web.php` (redirect to panel), demo seeder.

## Layer Rules

- `Domain/`: models, enums, value objects (`Money`, integer ariary), events, exceptions, repository interfaces. Imports nothing from other layers.
- `Application/`: Services and Actions (business logic), DTOs (the only thing crossing layers). Depends on Domain interfaces only.
- `Infrastructure/`: Eloquent repositories, PDF/Excel/SMS adapters, bound to interfaces in the module service provider.
- `Http/`: thin controllers, FormRequests (→ DTO), API Resources. `Policies/` read Shield permissions.
- `Filament/`: resources, pages, widgets; as thin as controllers, mutations call an Application Service, domain exceptions become notifications.
- Each module's provider binds its interfaces, declares policies and attaches its plugin via `Panel::configureUsing`.

## Invariants

- Multi-tenancy: every business table has `ecole_id`; `BelongsToEcole` global scope + fill on create; composite unique indexes; jobs carry `ecole_id`; `TenantContext` fails closed. One isolation test per model.
- Receipts: gapless per school and year from `compteurs` under `SELECT ... FOR UPDATE` in the payment transaction; never edited or deleted, only voided (mandatory reason + audit).
- Checkbox creates a payment, uncheck voids it. No paid state without a receipt. Echeance status derived and recomputed in the same transaction.
- Amounts are integer ariary (`*_ar`). Custom fields (`champs_perso`) never feed money or grades.
- Offline writes carry `client_uuid` idempotency keys; offline receipts get `PROV-xxxx` until sync.

## Conventions

- French domain vocabulary and table/column names without accents (`eleves`, `paiements`); English identifiers, comments, commits.
- Roles: `super_admin` (platform, `ecole_id` null), `administration`, `enseignant`; fine-grained rights via Filament Shield permissions.
- TDD mandatory; comments explain why. Conventional Commits, user approval before commit/push (`.cairn/skills/commit.md`).
- Branch `dev` for all work, merged into `main` via PR after green CI. `main` serves the client demo.
- New context: `php artisan make:module <name>` then `composer update modules/<name>` (user runs Composer with `COMPOSER_AUTH`).
