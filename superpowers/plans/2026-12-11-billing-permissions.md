# Billing Permissions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A company decides per user type who manages billing, who issues bills and who bills flights. The automatic re-billing endpoint and the flight-save payer fields, which today let any user re-bill a flight to anyone, are closed.

**Architecture:**
- Three keys join the registry in a new `billing` area: `Billing.manage`, `Billing.issue` and `Billing.flights`.
- `App\Lib\Billing\BillingPermissions` answers every gate through `CompanyPermissions::groupCan()`. `App\Lib\Billing\BillKind` classifies a bill as `flight`, `manual`, `package` or `payment`.
- These callers use them in place of their literals or missing checks: `BillsController`, `RefuelingsController`, `AircraftController::manager_pilot_prices` and the flight save.
- NEO gets `lib/billing/access.ts` and a route gate for `/manager/bills*`, and builds the Billing menu per key.

**Tech Stack:** CakePHP 5.4 / PHP 8.4 (`/home/inigo/code/flylogs`), PHPUnit 12; React 19 / Bun / TypeScript (`/home/inigo/code/neo`); GitBook markdown (`/home/inigo/code/docs`).

**Spec:** `docs/superpowers/specs/2026-12-08-company-permissions-and-student-scope-design.md`, step 6 (the three `Billing.*` rows).

**Measured inventories** (gitignored):
- `flylogs/.superpowers/sdd/notes/billing-rule-inventory.md`: rows B1–B39, proposal, disagreements, tests and docs.
- `flylogs/.superpowers/sdd/notes/billing-neo-inventory.md`: rows B1–B11, M1–M16, F1–F7, C1–C8, P1–P5, S1–S6.

**Patterns:**
- Server: `src/Lib/Document/DocumentPermissions.php` and `src/Lib/Certificate/CertificatePermissions.php`, with their tests and wiring guards.
- NEO: `neo/src/web/lib/documents/access.ts`, `lib/certificates/access.ts` and `hooks/useActiveCan.ts`.
- Plan shape: `docs/superpowers/plans/2026-12-11-documents-certificates-permissions.md`.

## Preamble: measured, ruled

**Baseline.** Line numbers are those of flylogs `3e268a84` and neo `e2759719`. The ACL was measured with `DbAcl::check()` on the local copy:
- There are 0 user-level rows on billing ACOs.
- `Bills::view` is public (`Auth->allow`). It is an accepted trade-off and stays.
- No `company_permissions` row starts with `Billing`.

**Owner rulings, 2026-12-11:**
1. **Bills split by kind.**
   - `Billing.issue` creates, edits and deletes **manual** bills (charges and payments typed by a manager) and recurring charges.
   - `Billing.flights` bills, re-bills and deletes **flight** bills.
   - **Payment receipts** (Stripe) and **package purchase** bills are changed only with `Billing.manage`.
   - This applies to `create` with an `id` (edit) and to `delete`.
2. **Every key starts at 110, 120, 130**, the screens NEO shows today. **The server refuses 135–150** where it admits them today: issue (≤145), flights (≤150), reading other pilots' bills (≤145) and the full export (≤150). No legacy allowance.
3. **Refuelings (fuel and excise) and aircraft pilot prices follow `Billing.manage`.**
4. **Rates stay where they are in NEO** (Settings → Billing, admins only). The server's rate actions follow `Billing.manage`.

**Decided by this plan:**
- **Shared reads follow "billing staff"**, a user type that holds any of the three keys. The issue and flight forms need them. The reads are:
  - `manager_pilots` (B5);
  - another pilot's `index`, `balance`, `packages` and `download` (B18–B21);
  - the full-company `download` (B21, which is `manager_index` content): this one follows `Billing.manage` only;
  - `package/{id}` (B22, today readable by everyone): own, or billing staff.
- `next_number` (B11) follows `Billing.issue`.
- **The `autobill` side door (B16)** follows `Billing.flights`.
- **Flight save payer fields (B17).** `bill_to_id` and `bill_rate_id` posted by a caller without `Billing.flights` are dropped: a new flight gets none, and an edited flight keeps its stored values. NEO shows the auto-billing card only at ≤130. `bill_rate_id` must name a rate of the caller's company.
- **Left fixed:**
  - own records (`index`, `balance`, `packages`, `download` self, `pay`, `checkout`);
  - the rate catalogue reads (B23);
  - billing settings (B29) and the person billing flag (B30);
  - aircraft add/edit rate fields (B28);
  - balances in the crew list and profile (B31, B32, ≤170 and ≤150);
  - flight view display (B34);
  - Stripe notification recipients (B36) and the crons;
  - "billing switched off still answers" (disagreement 11).

---

## Global Constraints (bind every implementer)

- **Behaviour at defaults:** nothing changes except the list under "Behaviour at defaults". Every task that changes a gate proves it on the local database.
- **Framework rules are unchanged.** User types 1, 100 and 105 hold every key. A type below 1, an unknown key or a failed read is refused. Server gates call `groupCan()` with the session's user type and do not look at `active`.
- **Registry entries,** exactly (area `billing`; `always` empty; no `legacy`):

  | Key | default | configurable (this release) |
  |---|---|---|
  | `Billing.manage` | 110,120,130 | 110,120,130 |
  | `Billing.issue` | 110,120,130 | 110,120,130 |
  | `Billing.flights` | 110,120,130 | 110,120,130 |

  135, 140, 145 and 150 become configurable for all three keys with `next-release/2026-12-11-billing-acl` (Task 5); the registry comment names it. Reason: the `manager_*` Bills actions, `next_number` and Refuelings deny 135–150 in the ACL, and the forms need `manager_pilots`.
- **ACL grants:** a grant ships in this release only for an action that `3e268a84` already gates in code for that user type. Every other grant waits in `migrations/next-release/`.
- **Exceptions:**
  - Existing gates keep their exception class and message: `next_number` 400, recurring 403, the `index`/`balance`/`packages` self-forcing, `download` self-forcing, Refuelings 404 and `manager_pilot_prices` 404.
  - New gates on actions that had none throw `ForbiddenException('Not authorized')` as their first statement. Those actions are B1–B10, `flight`, `delete` and `autobill`.
  - Refusals that depend on the bill kind in `create` with an `id` and in `delete` come after the company-scoped lookup. They throw `ForbiddenException('You are not authorized to change this bill')`.
- **Code style and tests:**
  - Ported controllers stay without `declare(strict_types=1)`; new `src/Lib` files declare it. No PHP short tags.
  - Guard tests that pin a replaced literal are updated, never deleted: `RecurringBillsWiringGuardTest:112-115` and `BillsDownloadAndPilotScheduleScopeGuardTest:24-28`.
  - Tests that call `CompanyPermissions::setLoader()` or `setCurrentCompany()` call `reset()` in `setUp()` and `tearDown()`.
  - New and changed PHP files pass `vendor/bin/phpcs`.
- **NEO:**
  - Every new string goes in all seven locales; `localeParity.test.ts` passes.
  - Helpers take an optional `PermissionCheck` and fall back to NEO's rule today, `groupId <= 130`. At defaults that equals the server.
  - No new raw `fetch()`.
  - `bun run typecheck`, `bun run lint`, `bun run test` (the failing names must equal the baseline recorded in Task 6) and `bun run build` all pass.
- **Implementers never commit or push.** Never `git checkout`, `git stash` or `git reset`. Touch only your task's files, and list the changed paths.
- **Local stack only** (`https://192.168.11.4/`, API on `:8443`):
  - Never call `/crons/*`, `/users/logout`, `pay`, `checkout`, or anything that e-mails, notifies or calls Stripe. Bill creation can notify: never post `notify`.
  - Write only in the Flylogs company (`5eb83b98-16a8-4e19-aa62-603bb22030ad`) and restore what you change.
  - Proof scripts are read-only, kept in `/tmp/claude-1000/s/241360813261/scratchpad/billing/`, and print aggregates only.
- **Migrations:** read `migrations/README.md`. Never run `bin/cake db_migrate` without `--dry-run`. Next-release files are never applied locally, not even in a transaction.

## Behaviour at defaults

1. **API access of 135–150 (ruling 2):**
   - 135, 140 and 145 lose `create` and the recurring actions.
   - 135–150 lose `flight` and `delete`.
   - 135–145 lose reading another pilot's `index`, `balance` and `packages`.
   - 135–150 lose `download` of another pilot and of the whole company.
   - NEO never offered them any of this.
2. **`autobill`:** only 1–130 (today every user type).
3. **Flight save:** a `bill_to_id` or `bill_rate_id` posted by a type outside `Billing.flights` is dropped. NEO offers these fields only at ≤130, so no app screen changes. A `bill_rate_id` of another company is dropped for everyone.
4. **`package/{id}`:** own packages, or billing staff (today everyone).
5. **Edits by bill kind (ruling 1):** at defaults the three keys hold the same types, so nothing changes until a company splits them.
6. **NEO:** `/manager/bills*` opened by URL without a billing key now shows "not allowed" in the app; the server already refused it.
7. **Users whose ARO parent group differs from their user type** lose what their ARO gave them on the newly gated ACL-only actions (precedent). Task 3 lists them.

## Review Focus

1. **A company unticks Financial Manager (130) for `Billing.flights` only.** Expected:
   - 130 still issues manual bills and manages packages.
   - The flight bill form, the flight view "Edit" button, `flight`, `autobill` and `delete` on a flight bill refuse 130.
   - `delete` on a manual bill still works for 130.
   - Pinned in Task 3 (`testFlightBillNeedsFlightsKey`) and Task 7.
2. **`create` with an `id` pointing at a Stripe receipt, from a holder of `Billing.issue` without `Billing.manage`.** Expected: 403, receipt unchanged. Pinned in Task 3 (`testReceiptNeedsManage`).
3. **A pilot posts `bill_to_id` of another pilot while editing their own confirmed flight** (old native build, API). Expected: the stored payer is unchanged and no bill is posted to the other pilot on confirm. Pinned in Task 4 (`testPayerFieldsDroppedWithoutFlightsKey`).
4. **NEO for a type with only `Billing.flights` once 150 becomes configurable** (next release). Expected: a Billing menu entry that lands on Flight billing, with the pilot picker loaded through `manager_pilots`, which billing staff may read. Pinned in Task 6 (`flights-only holder gets the flight billing entry`) and Task 3 (`testManagerPilotsForBillingStaff`).
5. **A failed read of the permission map in NEO.** Expected: every billing screen behaves as today (≤130). Pinned in Task 6.

---

### Task 1: Registry keys

**Files:** Modify `flylogs/src/Lib/Permission/CompanyPermissionRegistry.php`; test `tests/TestCase/Lib/Permission/PermissionSetTest.php` (and the existing loops).

- [ ] **Step 1: Write the failing test.** `testRealRegistryHoldsTheBillingKeysWithTodaysDefaults`: for each key, area `billing`, `holders()` = [110,120,130], `allows()` true for 1,100,105, `flag(135)` false.
- [ ] **Step 2: Run it and see it fail:** `vendor/bin/phpunit tests/TestCase/Lib/Permission`
- [ ] **Step 3: Implement the three entries** with a comment naming `next-release/2026-12-11-billing-acl.md`.
- [ ] **Step 4: Run it and see it pass.**
- [ ] **Step 5: List the changed paths.**

### Task 2: `BillingPermissions` and `BillKind`

**Files:** Create `flylogs/src/Lib/Billing/BillingPermissions.php`, `flylogs/src/Lib/Billing/BillKind.php` and their tests in `tests/TestCase/Lib/Billing/`.

**Interfaces:**
- `BillingPermissions` (static). Constants `MANAGE`, `ISSUE`, `FLIGHTS`. Every method takes the session's user type; a non-numeric value or one below 1 is refused.
  - `canManage(mixed $groupId): bool`
  - `canIssue(mixed $groupId): bool`
  - `canBillFlights(mixed $groupId): bool`
  - `isBillingStaff(mixed $groupId): bool`: any of the three.
  - `canChangeBill(mixed $groupId, string $kind): bool`: `flight` → `canBillFlights`; `manual` → `canIssue`; `package` and `payment` → `canManage`; an unknown kind → `canManage`.
- `BillKind::of(array $bill): string`. It returns one of `flight`, `manual`, `package` or `payment`, from the stored `UserBill` row.
  - Read `UserBillsTable` and BC:403-418, :616-840 and :1297-1460 to find the columns that mark a flight bill, a package purchase and a Stripe receipt.
  - Document the mapping in the class docblock, with each column name and value checked against `SHOW CREATE TABLE user_bills` and real local rows (counts per kind in the report).

- [ ] **Step 1: Write the failing tests.**
  - Over the 19 types with rows `[]`, each method equals the literal `[1,100,105,110,120,130]`.
  - Rows `['Billing.flights' => [130 => false]]` → `canBillFlights(130)` false, `canIssue(130)` true, `isBillingStaff(130)` true.
  - `canChangeBill` per kind.
  - `BillKind::of` on one fixture row per kind, plus an ambiguous row (documented precedence).
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run them and see them pass.** Run the read-only proof `billkind_proof.php`, which counts local `user_bills` per kind.
- [ ] **Step 5: List the changed paths.**

### Task 3: Wire `BillsController`

**Files:** Modify `flylogs/src/Controller/BillsController.php`. Create `tests/TestCase/Guard/BillingPermissionsWiringGuardTest.php`. Update `RecurringBillsWiringGuardTest.php` and `BillsDownloadAndPilotScheduleScopeGuardTest.php`.

**Wiring:**

| Gate | Actions |
|---|---|
| `canManage`, first statement | B1–B4, B6–B10: `manager_index`, `manager_stats`, `manager_balances`, `manager_packages`, `manager_flights`, `manager_purchase_package`, `manager_delete_package`, `manager_rate_edit`, `manager_rate_delete` |
| `isBillingStaff`, first statement | B5 `manager_pilots` |
| `canIssue` (keeps 400) | `next_number` |
| `canIssue` (keeps class and message) | `create` new, the four recurring actions |
| lookup, then `canChangeBill(group, BillKind::of(row))` | `create` with `id` |
| `canBillFlights`, first statement | `flight` (GET and POST), `autobill` |
| `ForbiddenException('Not authorized')` if not billing staff, then lookup, then `canChangeBill` | `delete` |
| `isBillingStaff` replaces the `>= 150` / `> 145` literal (self-forcing kept) | `index`, `balance`, `packages` |
| `isBillingStaff` decides a named pilot; `canManage` decides "no userId = every bill" (others forced to self, as today) | `download` |
| own, or `isBillingStaff` (404 otherwise) | `package/{id}` |

- [ ] **Step 1: Write the failing guard.** Every call site and its position: first statements, the kind check after the company-scoped lookup and before any write. The old literals are gone; the self-forcing branches are kept.
- [ ] **Step 2: Write the failing tests** for the Review Focus items:
  - `testFlightBillNeedsFlightsKey`
  - `testReceiptNeedsManage`
  - `testManagerPilotsForBillingStaff`

  Use the request-level or lib-level seam the existing Bills tests use; if there is none, test through `BillingPermissions` plus the guard, and say so.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run them and see them pass,** together with the two updated guards and `tests/TestCase/Lib/Billing`.
- [ ] **Step 5: Real-data proof (read-only), `bills_proof.php`.** For every company and the 19 types, compare per action the effective access today (literal ∧ `DbAcl::check`) with the new one (new call ∧ `DbAcl::check`). Expected: differences only under "Behaviour at defaults" items 1, 2 and 4. Also list ARO-mismatch users per action (item 7).
- [ ] **Step 6: List the changed paths.**

### Task 4: Refuelings, pilot prices, flight save fields

**Files:** Modify `flylogs/src/Controller/RefuelingsController.php` (`BILLING_MANAGER_GROUP`, RC:45, :57-59), `flylogs/src/Controller/AircraftController.php` (`manager_pilot_prices` AC:2376-2380) and the flight save path (FC:745 and `FlightConfirmation.php:109`; `UserBillsTable:1225` for the rate's company). Create a guard and tests.

**Rules:**
- Refuelings and `manager_pilot_prices` use `canManage` and keep their 404.
- **Flight save:**
  - When the caller lacks `canBillFlights`, drop `bill_to_id` and `bill_rate_id` from the posted data before the save. A new flight then has none; an edit keeps the stored values.
  - For everyone, `bill_rate_id` must be a rate of the caller's company, else it is dropped.
  - `FlightConfirmation` bills the stored payer as today.

- [ ] **Step 1: Write the failing tests:**
  - `testPayerFieldsDroppedWithoutFlightsKey`
  - `testForeignRateDropped`
  - the guard on the three call sites
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run them and see them pass,** plus the flight save guards under `tests/TestCase/Guard/` (grep `bill_to_id`).
- [ ] **Step 5: Proof (read-only):**
  - Refuelings and pilot prices: old literal ∧ ACL = new ∧ ACL for every company and type. Expected: 0 differences.
  - Count local flights whose `bill_to_id` is not the flight's creator and whose creator's type is above 130, as an indication of past use of the field by non-billing types.
- [ ] **Step 6: List the changed paths.**

### Task 5: ACL file for the next release

**Files:** Create `flylogs/migrations/next-release/2026-12-11-billing-acl.sql` and `.md`.

**The SQL flips the explicit deny rows to allow** (UPDATE, then INSERT … WHERE NOT EXISTS, all four bits `1`) for 135, 140, 145 and 150 on:
- `controllers` > `Bills` > the B1–B10 actions and `next_number`;
- `controllers` > `Refuelings` > its 11 actions (140, 145 and 150; 135 already passes).

Measure first; flip only rows that exist as deny.

**The `.md` covers:**
- why it waits: B1–B10 have no code gate at `3e268a84`;
- the code gate that must be live first (Task 3 guard);
- the registry change when it moves: all three keys configurable += 135, 140, 145, 150;
- the NEO change: none, because helpers read the map;
- that the explicit allows on `autobill` for 180, 240, 245 and 250 are harmless and may be removed later;
- check queries, the measured ACL, and that production must be measured before moving it.

- [ ] **Step 1: Measure.**
- [ ] **Step 2: Write the two files.**
- [ ] **Step 3:** run `bin/cake db_migrate --dry-run --acl` (check only) and `vendor/bin/phpunit tests/TestCase/Guard/UpdateScriptMigrationsGuardTest.php`.
- [ ] **Step 4: List the changed paths.**

### Task 6: NEO helpers

**Files:** Create `neo/src/web/lib/billing/access.ts` and `.test.ts`.

**Interfaces:**
- `canManageBilling(groupId, can?)` → `Billing.manage`.
- `canIssueBills(groupId, can?)` → `Billing.issue`.
- `canBillFlights(groupId, can?)` → `Billing.flights`.

  Each falls back to `groupId <= 130`, and is false below 1 or when non-finite.
- `isBillingStaff(groupId, can?)`: any of the three.
- `canChangeBill(groupId, kind: "flight" | "manual" | "package" | "payment", can?)`: same mapping as the server.
- `billKind(bill)`: the client mirror of `BillKind::of`, from the fields NEO receives. If NEO lacks a field the server uses, say so and use the closest available field (documented).

- [ ] **Step 0: Re-baseline.** Write the failing test names of `bun run test` to the plan workspace's `baseline-buntest.txt`.
- [ ] **Step 1: Write the failing tests:**
  - literal arrays for the 19 types, with no map and with the starting map;
  - the map wins when present, and `undefined` falls back;
  - `canChangeBill` per kind;
  - "flights-only holder gets the flight billing entry" (with Task 7's menu builder).
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run them and see them pass.**
- [ ] **Step 5: List the changed paths.**

### Task 7: NEO menu, route gate, pages, labels

**Files** (inventory rows in parentheses):
- `neo/src/web/lib/menu.ts:351-361` and `menu.test.ts` (B1–B11)
- `neo/src/web/lib/access.ts` and `app.tsx` (new AccessGate key `managerBilling` for `/manager/bills*`, which waits for the permission map, as the schedule routes do)
- the manager billing pages and modals (M1–M16)
- the flight form auto-billing card and the flight view "Edit" bill button (F1–F7)
- the crew profile billing tab and `PilotBillingSection` (C1–C8)
- `neo/src/web/pages/manager/companies/SettingsPage.tsx:617` (hide the `billing` area when `planBlocks` says billing is off)
- the 7 locales

**Rules:**
- **Menu:**
  - The manager Billing parent shows for billing staff, with today's `isBillingEnabled()` check.
  - Its sub-entries follow their key: bills list, stats, balances and packages → manage; new bill and recurring → issue; flight billing → flights; Fuel & excise → manage.
  - A flights-only holder's parent lands on Flight billing.
  - The own `/bills` entry: keep today's `else if`.
- **Bill modal:** edit and delete follow `canChangeBill(kind)`.
- **Flight form and flight view:** the auto-billing card and the "Edit" bill button follow `canBillFlights`.
- **Crew profile:** the billing tab follows `isBillingStaff`.
- **Fixed:** the "Bill to" and "Bill rate" display rows (≤150) and the crew list balance column (≤170).
- **Labels:** `companies.permArea_billing` (en "Billing"), and:
  - `perm_Billing_manage`: "Who can manage billing" / "See every bill, balance and package, statistics, fuel and excise, and pilot prices; manage packages and rates."
  - `perm_Billing_issue`: "Who can issue bills" / "Create, change and delete manual bills and recurring charges."
  - `perm_Billing_flights`: "Who can bill flights" / "Bill and re-bill flights, and change or delete a flight's bill."

  Each `perm_` key also gets its `_desc` (the second sentence above).

- [ ] **Step 1: Implement.**
- [ ] **Step 2: Check:** typecheck, lint, test (= baseline) and build; no new `fetch(`; the locale files have no foreign diff before you start.
- [ ] **Step 3: See it work** with the local admin account in the Flylogs company:
  - the Billing section in Settings → Permissions with 110, 120 and 130 ticked;
  - every billing screen as before.

  Restore any toggle you flip.
- [ ] **Step 4: List the changed paths.**

### Task 8: Endpoint fixture, suites, proofs

- [ ] Regenerate the fixture (`bun tools/export-api-endpoints.ts`) and run `NeoEndpointsExistGuardTest`. Leave out other sessions' diffs.
- [ ] Run the full `vendor/bin/phpunit`, `vendor/bin/phpcs` on the changed and new PHP files, and the NEO checks.
- [ ] Re-run the proofs. Expected: only "Behaviour at defaults".

### Task 9: Documentation (written, not committed until the code is live)

- `company-management/company-settings/permissions.md`: a Billing section in the shape of the other sections, with a screenshot from the Flylogs company.
- The billing pages under `billing/` that name roles; `company-management/account-types.md`.
- `API/bills.md` (about 20 places), `API/company.md` (three keys), and the Refuelings and aircraft pilot-price API pages.
- `whats-new/billing-permissions.md`, with entries in `whats-new/README.md` and `SUMMARY.md`.
- Customer docs do not describe API-only paths.

## Commit points (controller)

Each commit names its paths and passes `git show --stat`:
1. flylogs: one commit (Tasks 1–5).
2. neo: one commit (Tasks 6–7).
3. docs: committed once the code is live.

Push after the final review is green; the owner authorises the push in chat.

## Deploy

- Read-only check that `permissions.json` carries the three keys.
- Count the production equivalent of Behaviour 1. There is no production DB access, so report it as unknown, with the local counts.
- After the deploy, post the ticket comment: billing permissions released, and positions or custom role names (Plan A) next.
