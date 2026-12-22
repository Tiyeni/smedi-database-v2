# SME feature → Laravel Go port plan

Source of truth for the old feature: the SME module of the v1 Goravel codebase (`Tiyeni/smedi-database`, including PRs #8–#10 through Dec 4, 2026).
Target: this repository (`Tiyeni/smedi-database-v2`), scaffolded with `laravel new --go` on **`go.laravel.com v0.4.0`** (module `app`, Go 1.27+, PostgreSQL, Inertia v3 + React 19 + Tailwind v4 + Vite Plus).
Out of scope: multi-tenancy, BDSPs, Events, Procurement, Opportunities, Applications (signup + amendments). Each gets a hook noted below so it can follow later.

---

## 1. Scope: what "the SME feature" is

| Area | Old size (lines) | Port? |
|---|---|---|
| Models: Sme, PrimaryBusinessOwner, AdditionalBusinessMember, BusinessFormalisation, BusinessEmployeeSummary, Config (lookups) | 284 | Yes (embed `model.Model`) |
| Services (`sme_service` alone is 1,749) | 2,465 | Rewritten as a small domain package |
| Controllers: smes, owners, members, formalisation, directory, members/portal | 1,314+ | Yes, as handlers (including v1 PR #8 server-side directory gating & portal tenancy fixes) |
| Requests + Malawi validation | 2,558 | Yes, as typed forms + custom `validation` rules |
| Commands: `sme:import`, `sme:recalculate` | 2,277 | Yes, simplified (isolatable commands + `simple-excel-go`) |
| Migrations | 1,196 | Rewritten as ~6 clean forward migrations |
| Frontend: Sme pages, Directory, Portal, dashboard SME charts, shared, types | ~12,700 | Mostly kept; targeted fixes + `@inertiajs/react` v3 |
| Tests | 7,400+ | Rewritten against `tests.New(t)` using the parity checklist (§9, including v1 PR #8's `sme_tenancy_test.go` cases) |

Hard dependency to cut: `applications.sme_id` + signup approval creating the SME user/owner. Without Applications, an admin links users to SMEs (§4.3) — and we can carry over v1 PR #10's copyable welcome-email credentials flow when admin user management is wired up.

---

## 2. Permissions: `spatie/laravel-permission-go`

Spatie now ships an official Laravel Go port: **[`github.com/spatie/laravel-permission-go`](https://github.com/spatie/laravel-permission-go)** (`v0.1.5`, requires Go 1.27+ and `go.laravel.com v0.4.0`). We adopt it directly instead of building and maintaining a custom RBAC package.

### 2.1 Installation & schema

Register `permission.New(...)` in `bootstrap/app.go` under `laravel.Options.Packages`:

```go
permission.New(func(c *permission.Config) {
	c.Wildcard = true
	c.Before = func(ctx context.Context, subject permission.Subject, _ permission.Ref) (handled, allowed bool, err error) {
		u, err := permission.From(ctx).User(subject)
		if err != nil {
			return false, false, err
		}
		isSuper, err := u.HasRole(ctx, permission.Name("super-admin"))
		if err != nil || !isSuper {
			return false, false, err
		}
		return true, true, nil
	}
})
```

The package registers its own migration (`2026_12_02_000000_create_permission_tables`), creating `permissions`, `roles`, `role_has_permissions`, `model_has_roles`, and `model_has_permissions` (with hard-deleted pivot rows, avoiding the v1 PR #9 stale soft-deleted join-table bug). Keep `c.Teams = false`; the package also supports PHP-compatible tables (`PHPModels`) if cross-runtime PHP Laravel interop is ever required.

### 2.2 Go API & Laravel Go integration

```go
// Roles & permissions on a saved *models.User
permission.AssignRole(ctx, &user, permission.Name("sme-user"))
permission.HasRole(ctx, &user, permission.Name("admin"))
permission.Can(ctx, &user, permission.Name("smes.update"))             // applies Config.Before (super-admin)
permission.HasPermissionTo(ctx, &user, permission.Name("smes.update")) // inspects persisted grants only

// Full subject operations (sync/remove/direct/all)
grants, err := permission.For(ctx, &user)
grants.SyncRoles(ctx, permission.Name("admin"))
grants.AllPermissions(ctx)

// Role grants via registrar
registrar := permission.From(ctx)
registrar.GivePermissionToRole(ctx, permission.Name("admin"), "web", permission.Name("smes.*"))
registrar.SyncRolePermissions(ctx, permission.Name("admin"), "web", ...)

// Typed Laravel Go policy ability (context-aware since v0.2.0)
auth.Authorize(r, registrar.Ability(subjectOfUser, permission.Name("smes.update")))

// Route middleware
gate := permission.Authorize(resolveSubject) // resolves *permission.Subject from auth.User[models.User](r)
route.Get("/smes", smes.Page).Through(gate.Permissions(permission.Name("smes.view")))
route.Post("/smes/bulk-activate", smes.BulkActivate).Through(gate.Roles(permission.Name("admin")))
```

Built-in package behaviours we rely on:
- **Super-admin** via `Config.Before`: applies to `Can`, `Ability`, and permission middleware, while `HasPermissionTo` still reflects actual stored grants for admin UIs. Replaces `users.is_super_admin`.
- **Wildcards** (`Config.Wildcard = true`): supports `smes.*` and comma subparts like `smes.view,update`.
- **No cross-request cache:** `spatie/laravel-permission-go` intentionally queries the database directly (so there is no `permission:cache-reset` command). Within a single request, memoize `auth.roles` and `auth.permissions` for `inertia.Middleware{Share}` using **`laravel.Once`** so shared props and handlers don't duplicate queries.
- **Built-in commands:** `permission:create-role`, `permission:create-permission`, and `permission:show` ship with the package.
- **Frontend:** `inertia.Middleware{Share}` sends `auth.permissions` and `auth.roles`. The UI hides controls with them; handlers still enforce `auth.Authorize` or route middleware.

### 2.3 Dropping the old scopes

The old `role_permissions.scope` (`by_me` / `by_my_role` / `by_all`) and `roles.level` have no Spatie equivalent. Spatie's answer is "permissions for what, policies for whose", so:

- Admin-wide access = a permission (`smes.view`, `smes.update`…).
- Own-SME access = a **policy** that checks the user↔SME link (§4.3). There is no `by_me` permission.
- `by_my_role` / `level` is not used by the SME feature. Leave it out; revisit with user management.

### 2.4 Permission names

Spatie convention is `resource.action`. Old slugs map like this:

| Old (Goravel) | New |
|---|---|
| `smes_read` | `smes.view` |
| `smes_create` / `_update` / `_delete` / `_export` | `smes.create` / `.update` / `.delete` / `.export` |
| `smes_manage` | `smes.manage` (bulk activate, recalc-all) |
| `primary_business_owners_*`, `additional_business_members_*`, `business_formalisation_*` | Folded into `smes.*`: they are parts of one SME aggregate, never managed separately |
| `configs_*` | `configs.view`, `configs.manage` |

Seeded roles: `super-admin` (bypass via `Config.Before`), `admin` (`smes.*`, `configs.*`), `sme-user` (**no `smes.*`**, only the own-SME policy). SME users never hold resource-wide permissions; their access always goes through the ownership policy.

---

## 3. Data model (clean forward migrations)

One `schema.Create` per table and no legacy alter chain. Use `TimestampsTZ()` and `SoftDeletesTZ()` (added in Laravel Go `v0.4.0`) for PostgreSQL `timestamptz` columns. Changes from the old schema are in **bold**.

```
smes
  id, usme_number varchar(32) UNIQUE, name, registration_number, tax_identification_number,
  operational_start_date date, business_category, sector, sub_sector, business_description text,
  contact_phone, contact_email, physical_address, postal_address, website,
  region, district, traditional_authority,
  is_active bool default true, classification varchar(20) default 'Unclassified',
  improvement_aspects jsonb default '[]', accessed_financing jsonb default '[]',   -- db.JSON[[]string]
  created_by, updated_by, deleted_at, timestamps

sme_owners            -- was primary_business_owner
  id, sme_id UNIQUE FK cascade, first/last/other names, nationality, national_id_number,
  date_of_birth, gender ('MALE'|'FEMALE'), education_level, malawian_status,
  has_special_needs, special_needs_description, phone/landline/alt phone, email,
  addresses, region, district, traditional_authority, alt_contact_name/relationship, audit

sme_members           -- was additional_business_members
  id, sme_id FK cascade, names, nationality, national_id_number, date_of_birth, email,
  phone_number, gender, is_intern, is_part_time, audit

sme_formalisations    -- was business_formalisation
  id, sme_id UNIQUE FK cascade, 7 bools, annual_turnover numeric(18,2),
  estimated_value_of_assets numeric(18,2), formalisation_score, compliance_score,
  team_structure_score, financial_score, audit

sme_employee_summaries -- was business_employee_summary
  id, sme_id UNIQUE FK cascade, 10 headcount ints, audit

sme_user              -- NEW: explicit user↔SME link
  sme_id FK, user_id FK, relation ('owner'|'member'), PK(sme_id,user_id)

lookups               -- was sme_config (generic reference data)
  id, type, code, name, description, audit; index(type, code)

usme_sequences        -- NEW: atomic UBI numbering
  prefix PK ('MW-2026-LL-SP-'), last_value int
```

Laravel Go `v0.4.0` model conventions:
- **Embed `model.Model`** by value on every model (`Sme`, `SmeOwner`, `SmeMember`, `SmeFormalisation`, `SmeEmployeeSummary`, `Lookup`, `User`). This enables `RelationLoaded(...)` and lets `json:"owner,omitzero"` omit unloaded relations while sending `"owner": null` when an eager load found no match.
- **`models.User` implements `auth.Authenticatable`** (`AuthIdentifier`, `AuthPassword`, `AuthRememberToken`, value receivers — compile-time checked since `v0.3.0`).
- **Relations & types:** `Owner *SmeOwner \`json:"owner,omitzero" model:"has_one"\``, `Members []SmeMember \`json:"members,omitzero" model:"has_many"\``, `Users []User \`json:"users,omitzero" model:"belongs_to_many,table=sme_user"\``. Money uses `numeric.Decimal`; arrays use `db.JSON[[]string]` (in `v0.4.0`, `db.Values` accepts plain values, pointers, and `validation.Sometimes` directly for JSON columns). JSON tags are camelCase everywhere, removing the dual camel/snake TS types.
- **Soft deletes (verified):** `schema` provides `SoftDeletesTZ()`, but `model` has no built-in soft-delete global scope or `SoftDelete` method. Add a shared `NotDeleted` query `Scope` (`WhereNull("deleted_at")`) and a `SoftDelete` helper that stamps `deleted_at` across the SME aggregate inside a transaction.

---

## 4. Domain rules: one implementation each (`features/smes/`)

The old code has **three** classification implementations and **three** score implementations, and they disagree. The port keeps one of each, as pure functions with table-driven tests.

### 4.1 `Recalculate(ctx, smeID)` runs synchronously inside the write transaction
- It runs after every write to an SME, owner, member, formalisation or summary.
- There is **no queued listener**. The old async listener overwrote imported headcounts and ran after the scores were already computed from stale data.
- It calls `Classify` and `Score`, and writes `smes.classification` and the four score columns.

### 4.2 Rules (defaults to confirm; see decisions D1–D2)
- **Headcount** = 1 (owner) + summary FT + PT + intern + contract + temporary. Named members are **not** added on top; they are a contact list. This removes the double count.
- **Classify** (keeps the current service + unit-test behaviour): OR rule, highest tier wins. Medium is 21–99 staff or turnover in (50M, 500M]. Small is 5–20 or (5M, 50M]. Micro is 1–4 or (0, 5M]. Assets are ignored.
- **Score**: compliance 10 points per bool (max 70), team 4×5 (max 20), financial 2×5 (max 10), capped at 100. Never accepted from the client.
- **UBI** `MW-YYYY-DD-CT-NNNNNN-C`:
  - The sequence comes from `usme_sequences` (`UPDATE … RETURNING` inside the transaction), not `LIKE max+1`.
  - The Luhn check digit is unchanged.
  - An unknown district is a validation error, caught before insert.
- **Region from district**: derive it on save from one canonical district table. This fixes `region = NULL` on SMEs created in the UI.

### 4.3 User↔SME link & ownership policy
- The `sme_user` pivot is the only way a user is linked to an SME (no implicit linking by email).
- An admin links a user with `POST /smes/{sme}/users`. When Applications is ported, signup approval will create the same link.
- Because `auth.Ability[models.User]` receives `ctx context.Context` first (since `v0.2.0`), `policies.ManageOwnSme(&sme)` checks `permission.Can(ctx, user, permission.Name("smes.update"))` **or** a `sme_user` lookup directly inside the ability without threading `ctx` through the constructor. Wrap the user's linked-SME lookup in **`laravel.OnceFor`** so policies, handlers, and shared Inertia props hit the database at most once per request.
- Use `auth.AttemptThrottled` (`v0.4.0`) for login throttling (replacing v1 PR #8's custom rate limiter).

### 4.4 Malawi validation as custom rules (`features/smes/malawi`)
- Implement custom rules with `Validate(ctx context.Context, field validation.Field) error` (or inline `rule.Func`). `malawi.Phone` checks normalized `+265…`; `malawi.BRN` checks `BRNR-XXXXXX`; `malawi.TIN` checks 8 digits; `malawi.NationalID` checks 8 alphanumeric characters.
- Because Laravel Go's `transform` struct tag only supports `lowercase`/`uppercase`, normalize Malawi phone numbers (`099…`/`088…` → `+265…`) before validation using request-level `r.Transform` middleware or a shared pre-bind normalizer. In `v0.4.0`, text rules read transformed strings and nested slice rules receive bound Go values, fixing the ordering bug from v1's generic controller.
- The rules apply to create **and** update, and to owners **and** members.

---

## 5. HTTP surface (handlers + forms)

Session auth for both the Inertia pages and `/api` JSON. The JSON routes go in the `web` middleware group so the session and CSRF work with axios.

- **CSRF (verified):** `middleware.ValidateCSRFToken` sets the `XSRF-TOKEN` cookie and checks `Sec-Fetch-Site` plus `X-XSRF-TOKEN` / `X-CSRF-TOKEN`. Note `v0.3.0`: CSRF mismatches return **`403`** with `middleware.ErrCSRFTokenMismatch` and `X-CSRF-Error: token-mismatch` (not `419`). Handle expired Inertia forms with `errors.Is(err, middleware.ErrCSRFTokenMismatch)` in `Errors.Render` in `bootstrap/app.go`.
- **Filtering & sorting:** Use [`spatie/laravel-query-builder-go`](https://github.com/spatie/laravel-query-builder-go) (`v0.1.1`) or explicit allow-listed `WhereContains` / `WhereContainsIf` / `WhereEqIf` (`v0.4.0`) — never interpolate client column names into SQL (preventing the custom-filter SQLi fixed in v1 PR #8).
- **Route model binding:** Use `model.FromRoute[models.Sme](r)` (infers `{sme}` in `v0.4.0`) and `WithWhere` / `WithRequiredWhere` for constrained eager loads.

| Route | Handler | Auth |
|---|---|---|
| `GET /smes` (Inertia page) | `smes.Page` | `smes.view` |
| `GET /api/smes` (list, search, sort, filter) | `smes.Index` | `smes.view` |
| `GET /api/smes/{sme}` (eager loads owner, members, formalisation, summary) | `smes.Show` | `smes.view` or own |
| `POST /api/smes` (**nested**: SME + owner + formalisation + members[] in one transaction; optional `.Precognitive()`) | `smes.Store` | `smes.create` |
| `PUT /api/smes/{sme}` / `PUT /api/smes/{sme}/owner` / `PUT /api/smes/{sme}/formalisation` / `PUT /api/smes/{sme}/employees` | partial updates per tab | `smes.update` or own |
| `POST/PUT/DELETE /api/smes/{sme}/members[/{member}]` | members | `smes.update` or own |
| `DELETE /api/smes/{sme}` | soft delete, cascading | `smes.delete` |
| `POST /api/smes/bulk-activate`, `/bulk-deactivate` | | `smes.manage` |
| `POST /api/smes/{sme}/recalculate`, `/api/smes/recalculate` | | `smes.manage` |
| `GET /api/smes/stats` (KPIs, trend, region, category, sector, district, gender, youth, age pyramid, classification) | | `smes.view` |
| `GET /api/smes/export` (server-side CSV/XLSX of the whole filtered set) | | `smes.export` |
| `GET /portal`, `GET/PUT /api/my-sme` | own SME through the pivot (memoized once via `laravel.Once`, shared via `inertia.Middleware{Share}`) | authenticated + linked |
| `GET /directory`, `GET /api/directory` | active SMEs only; **server-side contact gating** (blank `contactPhone`, `contactEmail`, `website` unless viewer's linked MSME meets `DIRECTORY_CONTACT_VIEW_MIN_SCORE`, default `70`, per v1 PR #8) | public (D4) |
| `GET/POST/PUT/DELETE /api/lookups` | | `configs.*` |

Forms are typed structs with `Rules()`:
- `StoreSme` holds `Owner StoreOwner`, `Formalisation StoreFormalisation`, and `Members []StoreMember` checked with `rule.Each`.
- Updates use `validation.Sometimes[T]`.
- Every write, including `/my-sme`, goes through a typed form. Nothing binds a raw map, and system/FK fields (`sme_id`, `is_active`, `usme_number`, scores, audit columns) are never client-writable.
- **Precognition (`v0.4.0`):** Calling `.Precognitive()` on `POST /api/smes` (or the edit routes) lets Inertia's `useForm` validate fields live against `StoreSme` (including Malawi rules and DB uniqueness) without saving until final submit. Keep all DB writes after `r.Validate` / `web.Fail(err)`.

Sub-resources use nested routes (`/smes/{sme}/owner`) instead of separate top-level resources with an `sme_id` in the body. That makes every ownership check a single policy call on the parent SME.

Response shapes (verified):
- Helpers: `web.JSON(v)`, `web.Created(v)` (`201`), `web.NoContent()` (`204`), `web.Fail(err)`, `web.Abort(status)`.
- Lists: `model.Query[T]().Paginate(r, r.Page(perPage))` returns `*pagination.Paginator[T]`, whose native JSON is flat (`{current_page, data, from, last_page, links, per_page, to, total, ...}`). Wrap it in a small `crud.List[T]` adapter to keep `{data: {data, pagination}}` so `CrudPage` stays unchanged.
- Errors use Laravel Go's native `422` `{message, errors}`. The frontend API client gets one adapter (and handles `403` + `X-CSRF-Error: token-mismatch` for expired sessions).

---

## 6. Frontend

Kept mostly as is: `Sme/Index`, the columns, the detail view, the edit tabs, the dashboard charts, the Directory and the Portal.

Changes:
1. Create wizard: **one** `POST /api/smes` with the nested payload instead of four calls with client-side compensation (optionally using Inertia v3's built-in Precognition `form.validate(...)` per step). Add **gender** to the member step; it was missing, so member creates failed silently.
2. Remove the dual camel/snake fields from `types/sme.ts`, the `x.fooBar || x.foo_bar` reads, and `snakeifyKeys`.
3. Filters: "Min Score" becomes a real `gte` filter. Category, sector and district become selects fed by lookups.
4. Detail view: show the contract and temporary headcounts.
5. Export: call the server endpoint instead of exporting only the current page.
6. Gate on `auth.permissions` from shared props, not on role names.
7. Portal: data comes from one shared prop (`laravel.Once`) instead of ~9 email lookups.
8. Delete the dead components: `SmeRegionChart`, `SmeCategoryChart`, `SmeDistributionCharts`, and the `SmePageConfig` stubs.
9. Upgrade frontend deps to match the `laravel/go v0.4.0` starter (`@inertiajs/react ^3.8.0`, React 19, Tailwind CSS v4, Vite Plus `vp dev`/`vp build`), and check `X-CSRF-Error: token-mismatch` on `403` instead of `419`.

---

## 7. Commands

- **`sme:import --file=x.xlsx [--dry-run] [--update-existing]`**
  - Mark isolatable (`console.Isolation{Always: true}`, `v0.4.0`) so concurrent imports cannot collide; use `Console.ConfirmToProceed` in production.
  - Can use [`spatie/simple-excel-go`](https://github.com/spatie/simple-excel-go) (`v0.1.2`) for iterator-based XLSX/CSV reading (and reuse it for streaming `/api/smes/export`).
  - Keeps the column map and the sanitisers.
  - **Upserts** on `registration_number`, falling back to `usme_number`. It never deletes all SMEs and applications.
  - Unknown gender becomes `NULL` plus a warning, not `MALE`.
  - Uses the same `Recalculate` as the app.
  - Drop the `--db-host` mode.
- **`sme:recalculate [--sme=ID] [--dry-run]`**: isolatable command (`console.Isolation{Always: true}`), looping over `Recalculate` with `ChunkByID` and printing changes. No second set of rules.
- **`legacy:import-smes --from=<goravel DSN>`** (one-off cutover):
  - Copies the old tables into the new schema.
  - Backfills `sme_user` by email match across primary owner email, additional member email, and SME contact email (matching v1 PR #8's `LinkedSmeIDs` resolution).
  - Reports duplicate owners, formalisations and UBIs that the new unique constraints reject.
  - **Ignores soft-deleted / inactive `user_roles` and `role_permissions` rows** (per v1 PR #9) and maps active old role slugs to new permission names using the §2.4 table.

---

## 8. Phases

| # | Phase | Exit criteria | Rough size |
|---|---|---|---|
| 0 | App skeleton: `laravel new --go` (`v0.4.0`), Air dev setup, `User` (`auth.Authenticatable`), session auth + `AttemptThrottled`, Docker/CI on Go 1.27 | `/up` green in CI | 2 d |
| 1 | Wire `spatie/laravel-permission-go` (`v0.1.5`), `Config.Before` super-admin hook, wildcards, seeders, `laravel.Once` Inertia shared props, ownership policy helper | Handler & policy tests pass for roles, direct grants, wildcards, super-admin bypass, and own-SME allow/deny | 0.5–1 d |
| 2 | SME schema (`TimestampsTZ`/`SoftDeletesTZ`), `model.Model` structs, soft-delete scope, factories, lookups + seeder | `migrate:fresh --seed` works; factories create a full SME aggregate | 2 d |
| 3 | Domain rules: Classify, Score, UBI, region derivation, Malawi `validation` rules + normalizer, `Recalculate` | Table-driven tests port the 851-line classification suite (with the decided rules) and the UBI format tests | 2–3 d |
| 4 | Handlers, typed forms (optional Precognition), policies, stats, export (`simple-excel-go`), portal, directory (with server-side score gate), optional `spatie/laravel-activitylog-go` | Feature tests for every route in §5, including tenancy cases ported from v1 `sme_tenancy_test.go` | 4–5 d |
| 5 | Frontend changes from §6 (Inertia v3, Tailwind v4, Vite Plus, `X-CSRF-Error`) | Create → edit → detail → delete flow works in the browser; dashboard charts render | 4–6 d |
| 6 | `sme:import`, `sme:recalculate`, `legacy:import-smes` (isolatable commands) | Real export imports with a clean report; legacy import works on a copy of production (excluding stale v1 role rows) | 2.5–3 d |
| 7 | Parity sweep (§9) + cutover rehearsal | Checklist ticked; counts match old vs new | 2–3 d |

Total is roughly **3.5–5 weeks** for one developer (down from 4–6 weeks now that `spatie/laravel-permission-go` removes custom RBAC development). Phases 1 and 2 can run in parallel; so can 5 and 6.

---

## 9. Parity checklist (from the old tests + v1 PRs #8–#10)

- [ ] SME CRUD, validation (invalid email, required arrays with at least one item), pagination, sort (including formalisation score), search (including `usme_number`)
- [ ] Allow-listed filter/sort fields only; arbitrary field names rejected (no SQL injection)
- [ ] All sub-resources returned on show (`omitzero` emits `null` when loaded-but-absent); 404 on a missing SME
- [ ] JSON arrays: empty, single item, special characters round-trip
- [ ] Delete soft-deletes the whole aggregate
- [ ] UBI matches `^MW-\d{4}-[A-Z]{2}-[A-Z]{2}-\d{6}-\d$`, has district and category codes, is sequential and unique **under concurrency**
- [ ] Classification boundaries (4→5 staff, turnover-only, zero financials gives Micro, assets ignored)
- [ ] Recalculation fires on owner, member, formalisation and summary create/update/delete
- [ ] The client cannot set the score, classification, `is_active`, `usme_number`, or `sme_id` (including via `/api/my-sme`)
- [ ] Formalisation upsert creates no duplicates (enforced by unique constraint)
- [ ] Member CRUD, partial update, max lengths, nullable fields, read-only user is denied
- [ ] Dashboard: youth split, age/gender pyramid, recent activity
- [ ] Directory: anonymous callers and viewers whose linked MSME is below `DIRECTORY_CONTACT_VIEW_MIN_SCORE` receive blanked `contactPhone`, `contactEmail`, and `website` from the API (not just blurred in UI)
- [ ] Login throttling via `auth.AttemptThrottled`
- [ ] `sme-user` confinement (from v1 `sme_tenancy_test.go`): can read/update only their own linked SME, gets 403/404 on others, cannot list/search/bulk-update
- [ ] Nested create rolls back fully when the owner or a member is invalid
- [ ] Legacy import ignores stale soft-deleted `role_permissions` / `user_roles` rows from v1

---

## 10. Decisions needed (defaults in bold)

- **D1 Classification rule:** **OR, assets ignored** (the current service and tests), or AND with assets (the recalculate command's remote path). This is a business call for the client.
- **D2 Headcount source:** **summary counts are the authority, members are a contact list**; or derive FT/PT/intern from members as the old listener did.
- **D3 User↔SME link:** **`sme_user` pivot backfilled by email** (matching owner, member, and contact emails).
- **D4 Public directory:** public, with **server-side contact blanking unless the viewer's linked MSME meets `DIRECTORY_CONTACT_VIEW_MIN_SCORE` (default `70`)** — matches v1 PR #8; or always hide from anonymous visitors regardless of score.
- **D5 Applications (signup + amendment):** **next phase**. Until then, an admin links users to SMEs (optionally carrying over v1 PR #10's copyable welcome-email credentials dialog).
- **D6 API style:** **JSON + session in the `web` group** so `CrudPage` is reused (with optional **Precognition** on `POST /api/smes` for the Create Wizard); or full Inertia-native `useForm` posts everywhere.
- **D7 Where the port lives:** **Decided — this repository (`Tiyeni/smedi-database-v2`)**.

---

## 11. Framework reference (verified against `go.laravel.com v0.4.0`)

All items flagged before Phase 2 are now verified:

| Topic | Verified `v0.4.0` behaviour |
|---|---|
| Soft deletes | `schema.SoftDeletes()` / `SoftDeletesTZ()` exist, but `model` has **no** built-in soft-delete scope or `SoftDelete` method → add a shared `NotDeleted` scope + helper. |
| Per-request shared values | Use `laravel.Once` / `laravel.OnceFor` (memoized per request/job/command) or `r.WithContext(context.WithValue(...))`. |
| JSON response helpers | `web.JSON`, `web.Created` (201), `web.NoContent` (204), `web.Fail`, `web.Abort`, `.WithStatus`, `.WithBody`. |
| `Paginate` shape | Returns `*pagination.Paginator[T]`; native JSON is flat (`current_page`, `data`, `last_page`, `links`, `per_page`, `total`, …) → wrap with `crud.List[T]` for `CrudPage`. |
| XSRF cookie for axios | `middleware.ValidateCSRFToken` emits `XSRF-TOKEN` cookie and checks `Sec-Fetch-Site` + `X-XSRF-TOKEN` / `X-CSRF-TOKEN`. Mismatches return **`403`** + `X-CSRF-Error: token-mismatch` (`middleware.ErrCSRFTokenMismatch`), not `419`. |
| Migrations table | `migrations`. |
| `cache` API | `cache.Get[T]`, `cache.Remember`, `cache.Flexible`, `cache.Put`, `cache.Forget`, `cache.Flush`, `cache.Memo()`, `cache.Lock(name, ttl)` (lazy selectors since `v0.2.0`). |
| Custom `rule` API | Implement `Validate(ctx context.Context, field validation.Field) error` (or `rule.Func`), plus optional `Implicit() bool`. `transform` tags cover `lowercase`/`uppercase` only; use `r.Transform` middleware for phone normalisation. |
| On `0.x` (post-`v0.4.0`, to watch for `v0.5.0`) | Localization (`lang.Get`/`lang.Choice`, changes `Mailable.Build` & `Notification.Messages` to take `ctx`), Laravel AI SDK (`go.laravel.com/ai`), IPv6 `/64` rate limiting, and automatic single retry on lost DB connections. |
