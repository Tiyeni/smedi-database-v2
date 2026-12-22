# SMEDI Database v2

A registry of Malawian small and medium enterprises (SMEs), rebuilt on [Laravel Go](https://laravel.com/go/docs/installation) (`v0.4.0`) with an Inertia + React frontend.

v2 is a port of the SME module of the v1 Goravel application (`Tiyeni/smedi-database`). It keeps the domain (SMEs, owners, members, formalisation scores, classification, the public directory and the SME portal) and moves it onto Laravel Go's typed validation, model layer, session auth and first-class Inertia support.

## Status

**Planning.** No application code yet. The plan is in [`docs/sme-port-plan.md`](docs/sme-port-plan.md) (updated for Laravel Go `v0.4.0`, Spatie's Go packages, and v1 security/portal fixes through PR #10).

## Highlights of the plan

- **Official Spatie Go packages:** Uses [`spatie/laravel-permission-go`](https://github.com/spatie/laravel-permission-go) (`v0.1.5`) for roles, permissions, wildcards, route middleware and super-admin bypass (wired into Laravel Go's `auth.Authorize`), with ownership handled by policies. Also leverages `spatie/laravel-query-builder-go`, `spatie/simple-excel-go` and `spatie/laravel-activitylog-go` where they fit.
- **One implementation of each business rule** (classification, formalisation score, USME/UBI number generation, Malawi field validation), as pure functions with table-driven tests.
- **Transactional nested create** for an SME and its owner, formalisation record and members, with optional Laravel Precognition live validation.
- **Clean forward-only schema** with PostgreSQL `timestamptz` columns and the unique constraints the domain needs.

## Stack

- Go 1.27+, Laravel Go `v0.4.0` (`go.laravel.com`)
- PostgreSQL
- React 19, TypeScript, Inertia v3 (`@inertiajs/react`), Tailwind CSS v4, Vite Plus

## Contributing

Feedback on the plan is welcome. Open an issue, especially on the open decisions in section 10 of the plan.

## License

[MIT](LICENSE)
