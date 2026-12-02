# SME feature → Laravel Go port plan

Source of truth for the old feature: the SME module of the v1 Goravel codebase (`Tiyeni/smedi-database`).
Target: a new Laravel Go app (`laravel new <app> --go`, module `app`, Go 1.27, Postgres, Inertia + React).
Out of scope: multi-tenancy, BDSPs, Events, Procurement, Opportunities, Applications (signup + amendments). Each gets a hook noted below so it can follow later.

---

## 1. Scope: what "the SME feature" is

| Area | Old size (lines) | Port? |
|---|---|---|
| Models: Sme, PrimaryBusinessOwner, AdditionalBusinessMember, BusinessFormalisation, BusinessEmployeeSummary, Config (lookups) | 284 | Yes |
| Services (sme_service alone is 1,749) | 2,465 | Rewritten as a small domain package |
| Controllers: smes, owners, members, formalisation, directory, members/portal | 1,314 | Yes, as handlers |
| Requests + Malawi validation | 2,558 | Yes, as typed forms + custom rules |
| Commands: `sme:import`, `sme:recalculate` | 2,277 | Yes, simplified |
| Migrations | 1,196 | Rewritten as ~6 clean forward migrations |
| Frontend: Sme pages, Directory, Portal, dashboard SME charts, shared, types | ~12,700 | Mostly kept; targeted fixes |
| Tests | 6,810 | Rewritten against `tests.New(t)` using the parity checklist (§9) |

Hard dependency to cut: `applications.sme_id` + signup approval creating the SME user/owner. Without Applications, an admin links users to SMEs (§4.3).

---

## 2. Permissions: Spatie-style package for Laravel Go

There is **no Spatie Go package** (Spatie has no Go repos; Laravel Go ships policies only, no roles/gates). We build a small package that copies `spatie/laravel-permission`'s schema and API and plugs into Laravel Go's `auth.Ability`.

### 2.1 Schema (Spatie v6, no teams)

```
permissions          (id, name unique per guard, guard_name default 'web', timestamps)
roles                (id, name unique per guard, guard_name default 'web', timestamps)
role_has_permissions (permission_id, role_id)                        PK both
model_has_roles      (role_id, model_type, model_id)                 PK all three
model_has_permissions(permission_id, model_type, model_id)           PK all three
```

Keep `guard_name` and `model_type` even though we have one guard and one user type. That keeps the schema identical to Spatie's, so a PHP Laravel app could read it, and docs/knowledge transfer 1:1.

### 2.2 Go API (package `permission`, mirrors Spatie's `HasRoles` trait)

```go
// roles
permission.AssignRole(ctx, &user, "sme-user", ...)
permission.RemoveRole(ctx, &user, "sme-user")
permission.SyncRoles(ctx, &user, "admin")
permission.HasRole(ctx, &user, "admin")            // + HasAnyRole, HasAllRoles
permission.GetRoleNames(ctx, &user)

// permissions (subject = *models.User or *permission.Role)
permission.GivePermissionTo(ctx, &role, "smes.view", "smes.update")
permission.RevokePermissionTo(ctx, &role, "smes.delete")
permission.SyncPermissions(ctx, &role, ...)
permission.HasPermissionTo(ctx, &user, "smes.update")   // direct OR via roles, wildcard-aware
permission.HasDirectPermission(ctx, &user, "...")
permission.GetAllPermissions(ctx, &user)

// Laravel Go integration
auth.Authorize(r, permission.Can("smes.update"))         // Can returns auth.Ability[models.User]
route.Middleware(permission.Require{"smes.view"})        // Spatie's `permission:` middleware
route.Middleware(permission.RequireRole{"admin"})        // Spatie's `role:` middleware
```

Spatie behaviours to copy:
- **Super-admin** through a before-check (Spatie's `Gate::before` recipe): `Can()` returns `nil` early for role `super-admin`. Replaces `users.is_super_admin`.
- **Wildcards** (Spatie `enable_wildcard_permission`): `smes.*`, `smes.view,update`.
- **Cache**: the whole role→permission registry in Laravel Go `cache` for 24h, flushed on any write. Command `permission:cache-reset`.
- **Commands**: `permission:create-role`, `permission:create-permission`, `permission:show`.
- **Frontend**: `inertia.Middleware{Share}` sends `auth.permissions` and `auth.roles`. The UI hides controls with them; handlers still call `auth.Authorize`.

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

Seeded roles: `super-admin` (bypass), `admin` (`smes.*`, `configs.*`), `sme-user` (**no `smes.*`**, only the own-SME policy). SME users never hold resource-wide permissions; their access always goes through the ownership policy.

---

## 3. Data model (clean forward migrations)

One `schema.Create` per table and no legacy alter chain. Changes from the old schema are in **bold**.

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

Laravel Go models: plain structs with relation tags, for example `Owner *SmeOwner \`model:"has_one"\``, `Members []SmeMember \`model:"has_many"\``, `Users []User \`model:"belongs_to_many,table=sme_user"\``. Money is `numeric.Decimal`, the arrays are `db.JSON[[]string]`. JSON tags are camelCase everywhere, which removes the dual camel/snake TS types.

Still to confirm in the Laravel Go docs: soft deletes (`deleted_at`) support. If there is none, we add a `Scope` that filters out deleted rows, plus our own `SoftDelete` helper.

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

### 4.3 User↔SME link
- The `sme_user` pivot is the only way a user is linked to an SME (no implicit linking by email).
- An admin links a user with `POST /smes/{sme}/users`. When Applications is ported, signup approval will create the same link.
- The policy `policies.ManageOwnSme(&sme)` allows the request if the user has `smes.update` **or** is in `sme_user` for that SME.

### 4.4 Malawi validation as custom rules (`features/smes/malawi`)
- `malawi.Phone` normalises to `+265…`. `malawi.BRN` checks `BRNR-XXXXXX`. `malawi.TIN` checks 8 digits. `malawi.NationalID` checks 8 alphanumeric characters.
- Normalising happens first, through `transform` or the rule itself, and only then do length and format checks run. The old generic controller ran them in the wrong order.
- The rules apply to create **and** update, and to owners **and** members.

---

## 5. HTTP surface (handlers + forms)

Session auth for both the Inertia pages and `/api` JSON. The JSON routes go in the `web` middleware group so the session and CSRF work with axios. **Confirm** that Laravel Go issues an `XSRF-TOKEN` cookie the way PHP Laravel does.

| Route | Handler | Auth |
|---|---|---|
| `GET /smes` (Inertia page) | `smes.Page` | `smes.view` |
| `GET /api/smes` (list, search, sort, filter) | `smes.Index` | `smes.view` |
| `GET /api/smes/{sme}` (eager loads owner, members, formalisation, summary) | `smes.Show` | `smes.view` or own |
| `POST /api/smes` (**nested**: SME + owner + formalisation + members[] in one transaction) | `smes.Store` | `smes.create` |
| `PUT /api/smes/{sme}` / `PUT /api/smes/{sme}/owner` / `PUT /api/smes/{sme}/formalisation` / `PUT /api/smes/{sme}/employees` | partial updates per tab | `smes.update` or own |
| `POST/PUT/DELETE /api/smes/{sme}/members[/{member}]` | members | `smes.update` or own |
| `DELETE /api/smes/{sme}` | soft delete, cascading | `smes.delete` |
| `POST /api/smes/bulk-activate`, `/bulk-deactivate` | | `smes.manage` |
| `POST /api/smes/{sme}/recalculate`, `/api/smes/recalculate` | | `smes.manage` |
| `GET /api/smes/stats` (KPIs, trend, region, category, sector, district, gender, youth, age pyramid, classification) | | `smes.view` |
| `GET /api/smes/export` (server-side CSV of the whole filtered set) | | `smes.export` |
| `GET /portal`, `GET/PUT /api/my-sme` | own SME through the pivot (one lookup, shared via `inertia.Share`) | authenticated + linked |
| `GET /directory`, `GET /api/directory` | active SMEs only | public (D4) |
| `GET/POST/PUT/DELETE /api/lookups` | | `configs.*` |

Forms are typed structs with `Rules()`:
- `StoreSme` holds `Owner StoreOwner`, `Formalisation StoreFormalisation`, and `Members []StoreMember` checked with `rule.Each`.
- Updates use `validation.Sometimes[T]`.
- Every write, including `/my-sme`, goes through a typed form. Nothing binds a raw map, and system fields (`is_active`, `usme_number`, scores, audit columns) are never client-writable.

Sub-resources use nested routes (`/smes/{sme}/owner`) instead of separate top-level resources with an `sme_id` in the body. That makes every ownership check a single policy call on the parent SME.

Response shapes:
- Lists keep `{data:{data, pagination}}`, so `CrudPage` is unchanged. A small `crud.List[T]` helper wraps `model.Query[T]().Paginate`.
- Errors use Laravel Go's native 422 `{message, errors}`. The frontend API client gets one adapter.

---

## 6. Frontend

Kept mostly as is: `Sme/Index`, the columns, the detail view, the edit tabs, the dashboard charts, the Directory and the Portal.

Changes:
1. Create wizard: **one** `POST /api/smes` with the nested payload instead of four calls with client-side compensation. Add **gender** to the member step; it was missing, so member creates failed silently.
2. Remove the dual camel/snake fields from `types/sme.ts`, the `x.fooBar || x.foo_bar` reads, and `snakeifyKeys`.
3. Filters: "Min Score" becomes a real `gte` filter. Category, sector and district become selects fed by lookups.
4. Detail view: show the contract and temporary headcounts.
5. Export: call the server endpoint instead of exporting only the current page.
6. Gate on `auth.permissions` from shared props, not on role names.
7. Portal: data comes from one shared prop instead of about 9 email lookups.
8. Delete the dead components: `SmeRegionChart`, `SmeCategoryChart`, `SmeDistributionCharts`, and the `SmePageConfig` stubs.
9. Upgrade `@inertiajs/react` to the version the Laravel Go skeleton pins.

---

## 7. Commands

- **`sme:import --file=x.xlsx [--dry-run] [--update-existing]`**
  - Keeps the column map and the sanitisers.
  - **Upserts** on `registration_number`, falling back to `usme_number`. It never deletes all SMEs and applications.
  - Unknown gender becomes `NULL` plus a warning, not `MALE`.
  - Uses the same `Recalculate` as the app.
  - Drop the `--db-host` mode.
- **`sme:recalculate [--sme=ID] [--dry-run]`**: a loop over `Recalculate` that prints changes. No second set of rules.
- **`legacy:import-smes --from=<goravel DSN>`** (one-off cutover):
  - Copies the old tables into the new schema.
  - Backfills `sme_user` by email match.
  - Reports duplicate owners, formalisations and UBIs that the new unique constraints reject.
  - Maps old role slugs to new permission names using the §2.4 table.

---

## 8. Phases

| # | Phase | Exit criteria | Rough size |
|---|---|---|---|
| 0 | App skeleton: `laravel new`, session auth, users, Docker/CI on Go 1.27 | `/up` green in CI | 2–3 d |
| 1 | `permission` package + migrations + seeders + `permission:*` commands | Unit tests for roles, direct, wildcard, super-admin and cache flush; `auth.Authorize(r, permission.Can(..))` works in a handler test | 3–4 d |
| 2 | SME schema, models, factories, lookups + seeder | `migrate:fresh --seed` works; factories create a full SME aggregate | 2 d |
| 3 | Domain rules: Classify, Score, UBI, region derivation, Malawi rules, Recalculate | Table-driven tests port the 851-line classification suite (with the decided rules) and the UBI format tests | 2–3 d |
| 4 | Handlers, forms, policies, stats, export, portal, directory | Feature tests for every route in §5, including own-SME allow/deny | 4–5 d |
| 5 | Frontend changes from §6 | Create → edit → detail → delete flow works in the browser; dashboard charts render | 4–6 d |
| 6 | `sme:import`, `sme:recalculate`, `legacy:import-smes` | Real export imports with a clean report; legacy import works on a copy of production | 3 d |
| 7 | Parity sweep (§9) + cutover rehearsal | Checklist ticked; counts match old vs new | 2–3 d |

Total is roughly 4–6 weeks for one developer. Phases 1 and 2 can run in parallel; so can 5 and 6.

---

## 9. Parity checklist (from the old tests)

- [ ] SME CRUD, validation (invalid email, required arrays with at least one item), pagination, sort (including formalisation score), search (including usme_number)
- [ ] All sub-resources returned on show; 404 on a missing SME
- [ ] JSON arrays: empty, single item, special characters round-trip
- [ ] Delete soft-deletes the whole aggregate
- [ ] UBI matches `^MW-\d{4}-[A-Z]{2}-[A-Z]{2}-\d{6}-\d$`, has district and category codes, is sequential and unique **under concurrency**
- [ ] Classification boundaries (4→5 staff, turnover-only, zero financials gives Micro, assets ignored)
- [ ] Recalculation fires on owner, member, formalisation and summary create/update/delete
- [ ] The client cannot set the score or classification
- [ ] Formalisation upsert creates no duplicates (now enforced by a unique constraint)
- [ ] Member CRUD, partial update, max lengths, nullable fields, read-only user is denied
- [ ] Dashboard: youth split, age/gender pyramid, recent activity
- [ ] NEW: sme-user can read/update their own SME and gets 403/404 on others
- [ ] NEW: nested create rolls back fully when the owner is invalid

---

## 10. Decisions needed (defaults in bold)

- **D1 Classification rule:** **OR, assets ignored** (the current service and tests), or AND with assets (the recalculate command's remote path). This is a business call for the client.
- **D2 Headcount source:** **summary counts are the authority, members are a contact list**; or derive FT/PT/intern from members as the old listener did.
- **D3 User↔SME link:** **`sme_user` pivot backfilled by email**.
- **D4 Public directory:** public, but **hide contact phone and email from anonymous visitors**; or show them to everyone.
- **D5 Applications (signup + amendment):** **next phase**. Until then, an admin links users to SMEs.
- **D6 API style:** **JSON + session in the `web` group** so `CrudPage` is reused; or Inertia-native `useForm` posts.
- **D7 Where the port lives:** **a new repo created with `laravel new`**, or a `laravel-go/` directory inside this repo.

## 11. To verify in Laravel Go docs before Phase 2

Soft deletes; per-request values on `*web.Request` (for the shared own-SME); JSON response helper names; the `Paginate` return shape; XSRF cookie behaviour for axios; the migrations table name; `cache` API for the permission registry; `rule` extension API for custom Malawi rules.
