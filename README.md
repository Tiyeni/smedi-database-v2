# SMEDI Database v2

A registry of Malawian small and medium enterprises (SMEs), rebuilt on [Laravel Go](https://laravel.com/go/docs/installation) with an Inertia + React frontend.

v2 is a port of the SME module of the v1 Goravel application. It keeps the domain (SMEs, owners, members, formalisation scores, classification, the public directory and the SME portal) and moves it onto Laravel Go's typed validation, model layer, session auth and first-class Inertia support.

## Status

**Planning.** No application code yet. The plan is in [`docs/sme-port-plan.md`](docs/sme-port-plan.md).

## Highlights of the plan

- **Permissions modelled on [spatie/laravel-permission](https://github.com/spatie/laravel-permission).** Same tables and API shape (`AssignRole`, `GivePermissionTo`, `HasPermissionTo`, wildcards, super-admin bypass, cached registry), implemented in Go and wired into Laravel Go's `auth.Authorize`. Ownership is handled by policies.
- **One implementation of each business rule** (classification, formalisation score, USME/UBI number generation, Malawi field validation), as pure functions with table-driven tests.
- **Transactional nested create** for an SME and its owner, formalisation record and members.
- **Clean forward-only schema** with the unique constraints the domain needs.

## Stack

- Go 1.27+, Laravel Go (beta, 0.x)
- PostgreSQL
- React, TypeScript, Inertia, Tailwind, Vite

## Contributing

Feedback on the plan is welcome. Open an issue, especially on the open decisions in section 10 of the plan.

## License

[MIT](LICENSE)
