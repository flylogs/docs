# Schedule Permissions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let a company decide, per user type, who manages other people's bookings, who sees drafts on the board, who publishes, who manages and who opens Review, and (Step 2) who edits the duty roster, with nothing changing for anybody until a company changes a tick.

**Architecture:** Six keys join the permission registry in a new `schedule` area. The registry learns two things: an **overlay** (a company setting that switches a key on for some user types; here the existing "FI Schedule Management" switch, `company_settings.schedule_allow_fi_management`) and a **legacy server allowance** (user types the server keeps admitting whatever the cell says, because the server admits them today while NEO hides the control). A new static `App\Lib\Schedule\SchedulePermissions` answers every schedule gate; the literals of `SchedulesController` and `BasesController` call it. NEO helpers in `src/web/lib/schedule/access.ts` take the permission map and fall back to today's numeric rule. The Permissions tab shows the overlay cells ticked and locked while the switch is on.

**Tech Stack:** CakePHP 5.4 / PHP 8.4 (`/home/inigo/code/flylogs`), PHPUnit 12; React 19 / Bun / TypeScript (`/home/inigo/code/neo`); GitBook markdown (`/home/inigo/code/docs`).

**Sources:** inventory `flylogs/.superpowers/sdd/notes/schedule-rule-inventory.md` (rows S1–S32, N1–N26, families F1–F12); design `docs/superpowers/specs/2026-12-08-company-permissions-and-student-scope-design.md` (step 7 of its "Order of work"); earlier plans in this folder: `2026-12-08-company-permissions-framework.md`, `2026-12-08-safety-audit-forms-permissions.md`, `2026-12-08-trainings-permissions-and-student-scope.md`.

Shorthand: SC = `flylogs/src/Controller/SchedulesController.php`, BC = `flylogs/src/Controller/BasesController.php`, NEO paths are under `neo/src/web/`. ADM = 1, 100, 105. M135 = 110, 120, 130, 135. M140 = M135 + 140. M150 = M140 + 145, 150. "FI" = `company_settings.schedule_allow_fi_management` (TINYINT(1) UNSIGNED NOT NULL DEFAULT 0; on in 35 of 494 local companies).

---

## Preamble: what was verified, and where this plan departs from the brief

Every file:line below was re-read on flylogs `20f9f320` and neo `bd70128e` (both trees clean except one untracked file in flylogs) on 2026-12-09. ACL figures come from `App\Lib\Acl\DbAcl::check()` on the local database (production copy), group-level AROs; there are 0 user-level rows on `Schedules/*` and `Bases/*`; `company_permissions` holds 0 rows with an action starting `Schedule`.

**Corrections to the inventory (verified in code):**

1. **Line numbers moved.** SchedulesController grew by about 200 lines since the inventory was written. The inventory's SC:1076 is now SC:1080, SC:1416 → 1421, SC:5628 (`scheduleManagerGroupLimit`) → 5833, SC:5807 → 6008-6013, SC:5866 → 6084, SC:5899 → 6117, SC:5953-5957 → 6171-6175, SC:6829/6848/6853 → 7069/7088/7093, SC:3560 → 3616, SC:3625/3700/3812/4075 → 3681/3770/3885/4267, SC:4201-4222 → 4393-4412, SC:4341-4357 → 4533-4549, SC:4404 → 4596, SC:3111/3198/3312/4275/4860 (manager_cancel, manager_cancellation_reason, manager_cancellations, manager_history, manager_availabilities) → 3167/3254/3368/4467/5065. `AutoPilotCrewTest`'s pinned literal is at :174, not :141. This plan uses the new numbers.
2. **A row the inventory does not have.** `SC:6020-6027` (Auto Pilot flag on a new booking, added with `migrations/2026-12-09-schedule-autopilot-flag.sql`) passes `$this->Auth->User('user_group_id') <= $this->scheduleManagerGroupLimit()` to `SchedulesTable::acceptsAutopilotFlag()`. It is the F1 rule and moves to `Schedule.bookings.manage` with the others. `ScheduleAutopilotGuardTest.php:38` pins it.
3. **Auto Pilot ACL.** Locally `manager_autopilot_settings` and `manager_autopilot_mission_kinds` admit 1–175, 190, 200 and 300 (not 180), but `migrations/2026-11-03-schedule-autopilot-settings-acl.md` describes deny rows for 145, 150, 170, 190, 200 and 300 that are absent locally; production may hold them. The grant file of this release therefore writes allows for 145 and 150 on all four Auto Pilot actions (the code of the release live now refuses above 140 on all four), not only on snapshot and crew.
4. **`$viewOnly` in `get` does three things**, not one: hides DRAFT bookings (SC:1094), marks other people's bookings not editable (SC:1260-1267), and computes a narrowed fleet (SC:1096-1135) that is never applied to the bookings query (inventory "looks like a bug"). `Schedule.board.drafts` takes the whole of `$viewOnly`, unchanged.
5. **`manager_review`'s own-rows branch (SC:4393-4412) becomes dead code once the new gate is in place** (every holder of `Schedule.review.view` is ≤150 in every configuration this release offers; today the ACL already makes it unreachable). It is removed in Task 7 rather than kept with the FI literal, so that a later release adding 170 to `Schedule.review.view` does not silently narrow 170 to its own rows when FI is off.

**Departures from the proposal in the brief, with the reason:**

1. **The "legacy server allowance 150 on `manager_reminders` only" is an action-level fixed rule, not a registry allowance.** A registry allowance belongs to a key and would apply to every action that asks `Schedule.publish`: Auto Pilot settings and mission kinds (ACL admits 150 locally) would then open to 150 in code, a change at the starting settings. It lives as `SchedulePermissions::PUBLISH_ALL_ALSO = [150]`, used only by `canPublishAll()` (manager_reminders). It is a kept literal like the fixed `> 170` checks; it does not depend on the rows (so it also holds on a failed read, as the literal does today). The registry's `legacy` list is used by `Schedule.bookings.manage` and `Schedule.review.manage` only.
2. **`Schedule.publish` is configurable M140 only this release** (only removal). Ticking 145 or 150 would give them Auto Pilot but not `manager_publish` (ACL denies 145/150; the live release admits ≤150 in code, so the grant must wait) nor, for 145, `manager_reminders`. 145 and 150 become tickable in the next release with `next-release/2026-12-09-schedule-publish-acl`. The four Auto Pilot grants for 145/150 ship now (safe: the live code refuses above 140); they open nothing this release because the cells are not tickable.
3. **Inactive users.** Server gates ask `CompanyPermissions::groupCan()` with the caller's user type, which does not look at `active`, exactly like the literals they replace (`userCan()` would refuse an inactive caller; locally `users.active = 0` holds 11 rows of user type 135, 7 of 140, 23 of 150 and 152 of 170, and an inactive user's session works). `GET /companies/permissions.json` answers every flag `false` to an inactive caller (framework rule, unchanged), so NEO treats an inactive session as "map unavailable" for the schedule helpers (`scheduleCheck(can, active)`), and they fall back to today's rule. Otherwise those users' NEO screens would change.
4. **Review-row dispatch (N11) and "edit dispatch" stay out of `Schedule.review.manage` alone:** they follow `Schedule.review.manage` AND the fixed dispatcher tier (user type ≤150, `FlightsTable::isDispatcherTier`, flights area, out of scope) AND, for dispatch, `Flight.create` as today. Reason: the server action (`Schedules::flight`, S14) is decided by the dispatcher tier; `review.manage` is what moves the row actions from 140 to 145/150 when ticked, and the dispatcher tier keeps a later 170 tick from showing a button the server refuses. **Delay** (N10) follows `Schedule.review.manage` AND the NEO flag of `Schedule.bookings.manage`, because it saves through `Schedules::edit` on somebody else's booking.
5. **N6 (on-duty pilots strip, ≤135)** is ANDed with `Schedule.bookings.manage` (the strip sits on the editable board to help assign crew; its server action `Bases::schedule` has no key). N15's **Edit** entry keeps its fixed rule; N15's **Review** entry and N16's **Availabilities** and **Cancellations** entries are ANDed with `Schedule.review.view`; N16's FTL, Roster and Stats entries stay fixed (no key governs their server actions).
6. **Commit points.** "One commit" per step means one commit in each repo the step changed (flylogs and neo are separate git repos): Step 1 ends with one flylogs commit and one neo commit; Step 2 likewise. Docs are written and left uncommitted until the code ships.

**The ACL is checked per user, the new gates per user type.** `AuthComponent.php:239` checks `['User' => $user]`, so a user whose ARO parent group differs from `users.user_group_id` gets the ACL of the ARO parent. The new code gates on actions that today are ACL-only (`manager_cancel`, `manager_cancellation_reason`, `manager_cancellations`, `manager_history`, `manager_availabilities`, `manager_review` including the removed own-rows branch; Step 2: `Bases/add_schedule`, `edit_schedule`, `delete_schedule`) decide by the user type and refuse such users. This is accepted (owner ruling): every permission in this product decides by the user type, and a user whose ACL node says "manager" while the user type says Pilot is stale data. It is the one exception to "nothing changes", listed under "Behaviour at defaults". AROs are not re-parented in this plan (a separate data fix the owner may order).

**Owner rulings recorded (2026-12-09):**
- Customer docs do not describe API-only paths: the grid shows what the app shows; Flight Dispatcher and Chief Pilot start unticked for "manage other people's bookings" (FI off) and "manage bookings from Review" because their app has no such controls. The legacy allowance is documented only in the API pages and in this plan.
- Menu entries for Flight Instructor (170) follow `Schedule.review.view` when 170 becomes tickable (next release), not now. The next-release review file's `.md` names that NEO change as part of moving it.

---

## Global Constraints (bind every implementer)

- **Nothing changes at the starting settings**, on the server or in NEO, for any user type and either value of FI, until a company changes a tick. Every task that changes a gate proves it on the local database (see each task's "real-data proof").
- User types 1, 100 and 105 always hold every permission. A user type below 1, an unknown key or a failed read of the permission rows is denied (framework rules, unchanged). A failed read of the overlay setting switches the overlay off for that request (Task 2).
- "FI Schedule Management" stays where it is (Settings → Schedule) and keeps working exactly as today; old clients keep reading and writing `company_settings.schedule_allow_fi_management`. No migration touches that column.
- The existing keys (`Flight.create`, `Flight.confirm`, `Flight.edit`, `Safety.manage`, `Audit.manage`, `SafetyReport.readAll`, `Form.manage`, `Training.students.all`, `Training.students.taught`, `Training.enrollments.manage`, `Training.attendance.manage`, `Training.revisions.approve`) keep their exact behaviour; Task 1's characterisation test pins it before any framework change.
- Out of scope, stay fixed: `schedule_allow_see_master` and `schedule_require_availability`; crew/creator rules (SC:6084-6125 "involved" checks, SC:6672 `cancel`, S4); aircraft-manager exceptions; dispatcher tier (S14, N18); documents exemption (S15); type-rating override (S27); grounded aircraft (S24); self-booking modes (S25); student/instructor seat branches (S26, S32, N24); restricted profiles 240/245; the auditor 250; the mechanic 300 literals; S12/S13; S16/S17/S30 (legacy endpoints NEO does not call); S31/N22 (notification preference); F11 availability reads (S11); F12 statistics. The oddities in "Known, not changed" are not fixed.
- An ACL grant ships in this release only for an action that the release live now (`20f9f320`) already gates in code for that user type; every other grant waits in `migrations/next-release/` (not scanned by `db_migrate`), and the user type is not tickable until it ships.
- Every server gate keeps the exception class and message the action throws today for a refused caller (e.g. `manager_publish` keeps `BadRequestException('Not authorized')`, `manager_reminders` keeps `NotFoundException`). New gates on actions that had none throw `ForbiddenException('Not authorized')` as their first statement, before reading the request or the database.
- Ported controllers are not `declare(strict_types=1)`; keep each file's style. New `src/Lib` files may declare it (the `Permission` libs do). No PHP short tags.
- Guard tests that pin a replaced literal are updated to pin the new call, never deleted. Any test that calls `CompanyPermissions::setLoader()`, `setSettingsLoader()` or `setCurrentCompany()` calls `CompanyPermissions::reset()` in `setUp()` and `tearDown()`.
- NEO: every new string in all seven locales (`de, en, es, fr, it, pl, pt`), `localeParity.test.ts` passes; helpers take an optional `PermissionCheck` and fall back to today's rule (pattern of `src/web/lib/trainings/access.ts`); no new raw `fetch()`; `bun run typecheck`, `bun run lint`, `bun run test` (the failing test names must equal the re-recorded baseline, see below), `bun run build`. The NEO baseline is re-recorded in Task 9 Step 0 (neo moved since 12-08) into `/home/inigo/code/flylogs/.superpowers/sdd/2026-12-09-schedule-permissions/baseline-buntest.txt`; from then on the failing names must equal that file's.
- **Implementers never commit.** The controller commits at the two commit points, naming the paths. Never push. Touch only the files of your task. Never `git checkout`, `git stash` or `git reset` (other sessions share the trees). Each task ends by listing its changed paths.
- Local stack only (`https://192.168.11.4/`, API on `:8443`). Never call `/crons/*`, `/users/logout`, or anything that e-mails or pushes: **`Schedules::manager_reminders`, `Schedules::notify` and `Bases::notify_roster` send e-mail — never call them; prove their gates by calling `SchedulePermissions` directly.** No new user accounts; use the existing local admin session and the Flylogs company (`5eb83b98-16a8-4e19-aa62-603bb22030ad`) for anything written; restore what you change and delete change rows you create.
- Real-data proofs are read-only PHP scripts outside the repos, in `/tmp/claude-1000/s/191411043065/scratchpad/schedule-perms/`, bootstrapped with `chdir('/home/inigo/code/flylogs'); require 'vendor/autoload.php'; require 'config/bootstrap.php';`. They read customer data from the local copy; nothing from them goes into docs, screenshots or commits.
- Migrations: `migrations/YYYY-MM-DD-<topic>.sql` plus `.md`, idempotent (UPDATE then INSERT … WHERE NOT EXISTS, all four bits `1`), add-only; read `flylogs/migrations/README.md`. **Never run `bin/cake db_migrate --acl` (or `db_migrate` without `--dry-run`) locally:** the local `schema_migrations` lacks 15 files of other work, one of them destructive (`2026-12-07-drop-main-backup-events.sql`). `--dry-run` is a check only. Apply only this plan's own non-next-release file, by hand through a bootstrap PHP script (twice, to show it is idempotent), then record it with `bin/cake db_migrate --mark <file>`. `next-release/` files are never applied locally.

## Behaviour at defaults

One accepted exception (owner ruling): **users whose ACL node (ARO parent group) differs from their user type** lose, on the newly gated ACL-only actions, what their ARO parent gave them. Local copy, not deleted: one active 190 and one active 200 under group 100, and one inactive 170 under group 100, can today reach `manager_cancel`, `manager_cancellation_reason`, `manager_review`, `manager_history`, `manager_cancellations`, `manager_availabilities` (and in Step 2 the three Bases roster edit actions) through group 100's ACL; the gates refuse them by user type. Other mismatches change nothing here: 100 under 1, 120 under 100, 135 under 100 (their type already holds the keys), five 245 under 240 and one 300 under 200 (neither ACL parent nor type reaches these actions). Tasks 7 and 14 prove the list per user; "Deploy" lists the production counts before the push.

Otherwise none. Every gate answers as today for user types 1, 100, 105, 110, 120, 130, 135, 140, 145, 150, 170, 175, 180, 190, 200, 240, 245, 250, 300, with FI on and off, active or not. Two edge cases follow the framework's existing rules and are accepted: a request during which `company_permissions` cannot be read refuses user types above 105 where the literals admitted them; a session with no user type (not possible for a logged-in user) is refused where `null <= 150` used to pass.

## Review Focus

1. A company with FI on. Expected: the grid shows 145, 150, 170 ticked and locked for "manage other people's bookings" and 140, 145, 150, 170 for "see drafts on the board", with the note naming the switch; the server and NEO answer as today. Pinned in Task 2 (`testOverlayOnlyWhileSettingOn`), Task 4 (proof) and Task 11.
2. NEO posts the whole `CompanySetting` form (FI included) with the changed cells, and auto-saves 800 ms after a change (`SettingsPage.tsx:213-228`, `:331-337`). Expected: the posted FI value is saved first and the cells are judged against it, so "switch FI off, tick Flight Instructor" in one save stores the row; a stale page writes its own FI value first, as today, and its cells are judged against that. A client that posts cells without the switch (an old build, a script) while FI is on gets its locked cells skipped. Pinned in Task 3 (`testLockedCellsAreSkipped`, guard on the order in `manager_settings`).
3. A company unticks Crew Scheduling (140) for `Schedule.publish`. Expected: 140 loses Publish, Publish all, Auto Pilot, Copy week and Clear week in NEO, and `manager_publish`, the four Auto Pilot actions and `manager_reminders` refuse 140; 150 still reaches `manager_reminders` (fixed rule). Pinned in Task 4 and Task 6.
4. A company unticks Chief Pilot (150)… nothing to untick: 150 is unticked by default and admitted by the legacy allowance. Expected: unticking 145 or 150 never removes their server access to `edit`/`delete`/`manager_cancel`/`notify` this release. Pinned in Task 2 (`testLegacyAllowanceIsServerOnly`).
5. NEO cannot load the map, or the user is inactive. Expected: every schedule screen behaves as before. Pinned in Task 9 (`falls back when the map is unavailable`, `inactive session uses the fallback`).

---

# STEP 1 — five schedule permissions with the FI overlay

### Task 1: Characterisation of the existing keys (before any framework change)

**Files:**
- Create: `flylogs/tests/TestCase/Lib/Permission/ExistingKeysCharacterisationTest.php`, `flylogs/tests/fixtures/permissions/existing_keys_20f9f320.json`
- Scratch (not in the repo): `/tmp/claude-1000/s/191411043065/scratchpad/schedule-perms/characterise.php`

**Interfaces:**
- Consumes: `PermissionSet` and `CompanyPermissionRegistry` as they are at `20f9f320`.
- Produces: a JSON fixture holding, for the 12 existing keys and every integer user type 0–300 (so it covers 1, 100, 105, the `always` types of each key such as 110 for the flight keys and 250, user types a key does not offer, and non-existent ones such as 155, as `PermissionSetTest.php:66` does), under three scenarios (`defaults`: no rows; `flipped`: one stored row per configurable cell of every existing key, set to the opposite of its default; `failed`: the failed set): per key the sorted list of user types for which `allows()` is true, the same for `isAlwaysAllowed()`, `holders()`, `matrix()`, the `catalog()` entries of those keys, and `flagsFor($t)` restricted to those keys for every `$t`. The test rebuilds each value from the live code and compares.

- [ ] **Step 1: Write the generator** `characterise.php` (scratch) using the code as it is now; run it; write `tests/fixtures/permissions/existing_keys_20f9f320.json`. Record in the test's docblock the commit and the command that produced it.
- [ ] **Step 2: Write the test.** It filters `CompanyPermissionRegistry::entries()` to the 12 keys of the fixture (so a change to any of them is caught, and new keys are ignored), builds the three sets, and asserts every value. Construct the sets as `new PermissionSet($rows, $entries, $failed)`; Task 2 adds the fourth argument (overlay settings) to the same calls and two more scenarios (`['schedule_allow_fi_management' => true]` and `false`), which must give the same values (existing keys have no overlay and no `legacy`).
- [ ] **Step 2b: Pin the entry points too.** In the same test, with `CompanyPermissions::setLoader()` returning each scenario's rows (and a throwing loader for `failed`), `setCurrentCompany('c1')`, assert `CompanyPermissions::forCompany('c1')->allows()` and `CompanyPermissions::groupCan()` give the fixture's values for every key and type 0–300; `reset()` in `setUp()`/`tearDown()`. Task 2 adds the same loop with `setSettingsLoader()` answering FI on and off, and with the AppController seed (Task 2), all expecting the same values.
- [ ] **Step 3: Run it; it must pass now** (it describes today): `cd /home/inigo/code/flylogs && vendor/bin/phpunit tests/TestCase/Lib/Permission/ExistingKeysCharacterisationTest.php`
- [ ] **Step 4: List changed paths.**

---

### Task 2: Framework — overlay and legacy allowance

**Files:**
- Modify: `flylogs/src/Lib/Permission/CompanyPermissionRegistry.php` (docblock :6-12; `entries()` :29-47; new `overlaySettings()`), `PermissionSet.php` (`__construct` :27-35, `allows()` :37-59, `holders()` :84-100, `flagsFor()` :107-121, `matrix()` :126-136, `catalog()` :141-155; new `flag()`, `lockedTypes()`, static `lockedCells()`), `CompanyPermissions.php` (`forCompany()` :47-62, `reset()` :101-106; new `setSettingsLoader()`)
- Modify: `flylogs/src/Model/Table/CompanyPermissionsTable.php` (new `overlaySettingsForCompany()` next to `rowsForCompany()` :144), `flylogs/src/Controller/AppController.php` (seed the overlay settings right after `$this->params['Settings'] = $myCompany['CompanySetting'];` at :789)
- Test: `flylogs/tests/TestCase/Lib/Permission/PermissionSetTest.php`, `CompanyPermissionsTest.php`, `ExistingKeysCharacterisationTest.php` (add the settings argument and the settings-loader and seed loops), `flylogs/tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php`

**Interfaces:**
- Registry entry shape gains two optional fields:
  - `overlay => ['setting' => string, 'types' => int[]]`: while the company setting is on, these user types hold the key, on the server and in the flags sent to NEO. Rules checked by a test: every overlay type is in `configurable` and not in `default`; `setting` matches `/^[a-z_]+$/`.
  - `legacy => int[]`: user types the server admits whatever the cell (server checks only, never in the flags, never in the matrix).
  - `CompanyPermissionRegistry::overlaySettings(): string[]` — the distinct `overlay.setting` names, sorted.
- `new PermissionSet(array $rows, ?array $entries = null, bool $failed = false, array $settings = [])` — `$settings`: setting name → bool. Existing callers unchanged.
- Evaluation (private `cell($g, $key)` = today's `allows()` from line 46 on: failed or unknown → false; `always` → true; a stored row for a configurable type; else `default`):
  - `allows(int $g, string $key): bool` (server): `$g < 1` → false; `$g <= 105` → true; otherwise `cell() || overlayOn() || legacy()`, where `overlayOn` and `legacy` are false on a failed set (same rule as `always`).
  - `flag(int $g, string $key): bool` (NEO): as `allows()` without `legacy`.
  - `flagsFor()` uses `flag()`. `CompaniesController::permissions()` therefore sends cell-or-overlay, never the allowance; it needs no change.
  - `matrix()` returns `cell()` per configurable type: the underlying value, without overlay and allowance, so NEO can show what the cell becomes when the switch is turned off.
  - `catalog()` adds `'overlay' => ['setting' => …, 'types' => […]]` **only to entries that have one**, so the JSON of every existing entry stays byte-identical. `legacy` is not sent.
  - `holders(string $key)`: the user types above 105 for which `allows()` is true, taken from `always ∪ configurable ∪ legacy ∪ overlay types`, sorted (server meaning; no schedule caller uses it this plan).
  - `lockedTypes(string $key): int[]` — overlay types while the setting is on (none on a failed set). `static lockedCells(array $entries, array $settings): array<string,int[]>` — the same for every key, for the save (Task 3).
- **Where the overlay settings come from (no extra query on a normal request):** `CompanyPermissions::seedSettings(string $companyId, array $companySetting)` keeps only the columns named by `CompanyPermissionRegistry::overlaySettings()` (each `!empty()`). `AppController` calls it right after :789 (`$this->params['Settings'] = $myCompany['CompanySetting'];`, loaded by `findMyCompany(…, true)` for every authenticated request), for the session's company. `forCompany($id)` uses, in this order: the seed for `$id`; `self::$settingsLoader` if set; when a rows loader is injected and no settings loader, `[]` (tests never reach the database); otherwise the database loader `LegacyModels::get('CompanyPermission')->overlaySettingsForCompany($id, overlaySettings())` — the fallback for crons, commands and `withCompany()` on another company. **When `overlaySettings()` is empty** (Tasks 2–3, before Task 4 adds the schedule keys) no settings are read at all and no query runs. A throwing settings loader logs `CompanyPermissions: could not load overlay settings of company {id}` (warning) and uses `[]` (overlay off: the narrower answer) while the rows still count. Rows and settings are memoised together per company; `forget($id)` drops the memo **and the seed**, so the next read in the same request goes to the database. `setSettingsLoader(?callable)`; `reset()` clears the loader, the memo and every seed.
- `CompanyPermissionsTable::overlaySettingsForCompany(string $companyId, array $columns): array<string,bool>` — one bound query `SELECT <columns> FROM company_settings WHERE company_id = ? LIMIT 1`; each column name must match `/^[a-z_]+$/` (else `InvalidArgumentException`); a company with no settings row gives every column `false`; a value is on when `!empty()` (the same truthiness SC uses on `$this->params['Settings']`).

- [ ] **Step 1: Write the failing tests** (existing assertions unchanged):

```php
// PermissionSetTest
private const OVERLAY_ENTRIES = [
    'Demo.manage' => ['area' => 'demo', 'default' => [110, 140], 'configurable' => [110, 140, 145, 150, 170], 'always' => [],
        'overlay' => ['setting' => 'demo_switch', 'types' => [145, 170]], 'legacy' => [145, 150]],
];

public function testOverlayOnlyWhileSettingOn(): void
{
    $off = new PermissionSet([], self::OVERLAY_ENTRIES, false, ['demo_switch' => false]);
    $on = new PermissionSet([], self::OVERLAY_ENTRIES, false, ['demo_switch' => true]);
    $this->assertFalse($off->flag(170, 'Demo.manage'));
    $this->assertTrue($on->flag(170, 'Demo.manage'));
    $this->assertTrue($on->allows(170, 'Demo.manage'));
    $this->assertSame([], $off->lockedTypes('Demo.manage'));
    $this->assertSame([145, 170], $on->lockedTypes('Demo.manage'));
    // A stored "no" does not beat the overlay while it is on, and is the answer again once it is off.
    $rows = ['Demo.manage' => [170 => false]];
    $this->assertTrue((new PermissionSet($rows, self::OVERLAY_ENTRIES, false, ['demo_switch' => true]))->allows(170, 'Demo.manage'));
    $this->assertFalse((new PermissionSet($rows, self::OVERLAY_ENTRIES, false, ['demo_switch' => false]))->allows(170, 'Demo.manage'));
}

public function testLegacyAllowanceIsServerOnly(): void
{
    $set = new PermissionSet(['Demo.manage' => [145 => false]], self::OVERLAY_ENTRIES, false, ['demo_switch' => false]);
    $this->assertTrue($set->allows(150, 'Demo.manage'));
    $this->assertTrue($set->allows(145, 'Demo.manage'));
    $this->assertFalse($set->flag(150, 'Demo.manage'));
    $this->assertSame(['Demo.manage' => false], $set->flagsFor(145, [], 'Demo.manage'));
    $this->assertSame([110 => true, 140 => true, 145 => false, 150 => false, 170 => false], $set->matrix()['Demo.manage']);
    $this->assertSame([110, 140, 145, 150], $set->holders('Demo.manage'));
}

public function testMatrixIsTheUnderlyingCell(): void
{
    $on = new PermissionSet([], self::OVERLAY_ENTRIES, false, ['demo_switch' => true]);
    $this->assertFalse($on->matrix()['Demo.manage'][170]);
}

public function testFailedSetIgnoresOverlayAndAllowance(): void
{
    $failed = new PermissionSet([], self::OVERLAY_ENTRIES, true, ['demo_switch' => true]);
    foreach ([140, 145, 150, 170] as $t) {
        $this->assertFalse($failed->allows($t, 'Demo.manage'));
    }
    $this->assertTrue($failed->allows(105, 'Demo.manage'));
    $this->assertSame([], $failed->lockedTypes('Demo.manage'));
}

public function testCatalogCarriesOverlayOnlyWhereDeclared(): void
{
    $catalog = (new PermissionSet([], self::ENTRIES + self::OVERLAY_ENTRIES))->catalog();
    $byKey = array_column($catalog, null, 'key');
    $this->assertArrayNotHasKey('overlay', $byKey['Flight.edit']);
    $this->assertSame(['setting' => 'demo_switch', 'types' => [145, 170]], $byKey['Demo.manage']['overlay']);
    $this->assertArrayNotHasKey('legacy', $byKey['Demo.manage']);
}

public function testRegistryOverlaysAreWellFormed(): void
{
    foreach (CompanyPermissionRegistry::entries() as $key => $e) {
        foreach ($e['overlay']['types'] ?? [] as $t) {
            $this->assertContains($t, $e['configurable'], $key);
            $this->assertNotContains($t, $e['default'], $key);
        }
        if (isset($e['overlay'])) {
            $this->assertMatchesRegularExpression('/^[a-z_]+$/', $e['overlay']['setting'], $key);
        }
    }
}

// CompanyPermissionsTest
public function testSettingsAreLoadedOnceWithTheRows(): void
{
    $calls = 0;
    CompanyPermissions::setLoader(fn () => []);
    CompanyPermissions::setSettingsLoader(function () use (&$calls) { $calls++; return ['schedule_allow_fi_management' => true]; });
    CompanyPermissions::forCompany('c1');
    CompanyPermissions::forCompany('c1');
    $this->assertSame(1, $calls);
}

public function testAFailedSettingsReadSwitchesTheOverlayOffOnly(): void
{
    CompanyPermissions::setLoader(fn () => ['Flight.edit' => [150 => true]]);
    CompanyPermissions::setSettingsLoader(fn () => throw new \RuntimeException('down'));
    $set = CompanyPermissions::forCompany('c1');
    $this->assertTrue($set->allows(150, 'Flight.edit'));
    // Task 4 adds: $this->assertFalse($set->flag(170, 'Schedule.bookings.manage'));
}
```

```php
public function testTheSeedSavesTheQueryAndForgetDropsIt(): void
{
    $calls = 0;
    CompanyPermissions::setLoader(fn () => []);
    CompanyPermissions::setSettingsLoader(function () use (&$calls) { $calls++; return ['schedule_allow_fi_management' => false]; });
    CompanyPermissions::seedSettings('c1', ['schedule_allow_fi_management' => '1', 'other_column' => 1]);
    CompanyPermissions::forCompany('c1');
    $this->assertSame(0, $calls);
    CompanyPermissions::forget('c1');
    CompanyPermissions::forCompany('c1');
    $this->assertSame(1, $calls);
}
```

(With the real registry before Task 4 there is no overlay setting: assert in a second test that the settings loader is never called.)

Guard (`CompanyPermissionsWiringGuardTest`): `AppController` calls `CompanyPermissions::seedSettings(` after `$this->params['Settings'] = $myCompany['CompanySetting'];`; `overlaySettingsForCompany()` contains `preg_match('/^[a-z_]+$/'` and a `?` placeholder for `company_id`; `forCompany()` calls `overlaySettings()` and catches the settings failure separately from the rows failure.

- [ ] **Step 2: Run to verify they fail:** `vendor/bin/phpunit tests/TestCase/Lib/Permission tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php`
- [ ] **Step 3: Implement.** Add the fourth constructor argument to the calls in `ExistingKeysCharacterisationTest` and the two extra scenarios (settings on and off).
- [ ] **Step 4: Run to verify they pass**, plus the characterisation test (unchanged fixture) and `vendor/bin/phpunit tests/TestCase/Guard --filter 'Permission|Flight|Safety|Audit|Form|Training'`.
- [ ] **Step 5: Real-data proof (read-only).** Scratch `framework_proof.php`: for every company id in `company_settings`, build `CompanyPermissions::forCompany($id)` with the real loaders and compare, for the 12 existing keys and user types 1–300, `allows()` and `flagsFor()` with a second set built with `new PermissionSet($rows)` (no settings, i.e. today's behaviour). Expected: 0 differences; print the number of companies and of FI-on companies read.
- [ ] **Step 6: List changed paths.**

---

### Task 3: Saving — locked cells are skipped

**Files:**
- Modify: `flylogs/src/Lib/Permission/PermissionSavePlan.php` (`build()` :88-129), `flylogs/src/Model/Table/CompanyPermissionsTable.php` (`saveCells()` :173-228), `flylogs/src/Controller/CompaniesController.php` (`manager_settings()`: after the `CompanySetting` save near :940, `$save = $this->Company->legacyAssoc('CompanySetting')->legacySave(...)`)
- Test: `flylogs/tests/TestCase/Lib/Permission/PermissionSavePlanTest.php`, guard `CompanyPermissionsWiringGuardTest.php`

**Decision: skip, do not refuse.** A locked cell posted under `CompanyPermission` is dropped (no row, no change record), in strict and lenient mode alike. Facts: NEO posts the whole `CompanySetting` form, FI included, together with the changed cells, and auto-saves 800 ms after any change (`SettingsPage.tsx:213-228`, `:331-337`); `manager_settings()` saves `CompanySetting` (near :940) before `saveCells()` (:1036). Reasons: (1) for NEO the cells are judged against the FI value the same POST saved, so "switch off and tick 170" works in one save, and a stale page writes its own FI value first, as it does today, and its cells are judged against it; (2) the skip matters for clients that post cells **without** the switch (an old build, a script) while FI is on: they must not store a row that takes effect silently the day the switch is turned off; (3) the lock is known only inside `saveCells()`, after `cellsFromRequest()` has validated the request, so refusing there could only use the stale value; (4) refusing would fail the whole settings page for a harmless stale cell.

**The seed within `manager_settings`:** the request was seeded by `AppController` with the FI value from before the save. `forget()` right after the `CompanySetting` save drops that seed and the memo, so any later read in the request (none today besides `saveCells()`, which reads the setting itself inside its transaction) goes to the database and sees the saved value.

**Interfaces:**
- `PermissionSavePlan::build(array $currentRows, array $cells, ?array $entries = null, bool $strict = true, array $locked = [])` — `$locked`: key → int[]; a cell whose user type is locked for its key is left out of `upserts` and `changes` without refusing.
- `saveCells()`: inside the transaction, after the `FOR UPDATE` read, reads the overlay settings with `$this->overlaySettingsForCompany($companyId, CompanyPermissionRegistry::overlaySettings())` (same connection) and passes `PermissionSet::lockedCells(CompanyPermissionRegistry::entries(), $settings)` to `build()`.
- `manager_settings()`: right after a successful `CompanySetting` save, `CompanyPermissions::forget($this->Auth->User('company_id'))`, so the rest of the request (and the next read) sees the new switch.

- [ ] **Step 1: Write the failing tests:**

```php
public function testLockedCellsAreSkipped(): void
{
    $entries = ['Demo.manage' => ['area' => 'demo', 'default' => [140], 'configurable' => [140, 170], 'always' => [],
        'overlay' => ['setting' => 'demo_switch', 'types' => [170]]]];
    $cells = ['Demo.manage' => [170 => '1', 140 => '0']];
    foreach ([true, false] as $strict) {
        $plan = PermissionSavePlan::build([], $cells, $entries, $strict, ['Demo.manage' => [170]]);
        $this->assertSame([['action' => 'Demo.manage', 'user_group_id' => 140, 'allowed' => false]], $plan['upserts']);
        $this->assertCount(1, $plan['changes']);
    }
    $this->assertCount(2, PermissionSavePlan::build([], $cells, $entries, true, [])['upserts']);
}
```

Guards: `saveCells()` contains `overlaySettingsForCompany(` after `FOR UPDATE` and passes `lockedCells(` into `PermissionSavePlan::build(`; in `manager_settings()` the `CompanyPermissions::forget(` call comes after `legacyAssoc('CompanySetting')->legacySave(` and before `->saveCells(`.

- [ ] **Step 2: Run to verify they fail:** `vendor/bin/phpunit tests/TestCase/Lib/Permission/PermissionSavePlanTest.php tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php`
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass**, plus the characterisation test.
- [ ] **Step 5: List changed paths.**

---

### Task 4: Registry keys and `SchedulePermissions`

**Files:**
- Modify: `flylogs/src/Lib/Permission/CompanyPermissionRegistry.php`
- Create: `flylogs/src/Lib/Schedule/SchedulePermissions.php`, `flylogs/tests/TestCase/Lib/Schedule/SchedulePermissionsTest.php`
- Test: `flylogs/tests/TestCase/Lib/Permission/PermissionSetTest.php` — including the **existing** `testNoRowsAnswersTheDefaultAndAlwaysListsForEveryKeyAndUserType` (:81-95), `CompanyPermissionsTest.php` (the commented assertion of Task 2 becomes live)

**Interfaces:**
- Registry entries, exactly (area `schedule`; `always` empty):

  | Key | default | configurable (this release) | overlay (`schedule_allow_fi_management`) | legacy |
  |---|---|---|---|---|
  | `Schedule.bookings.manage` | 110,120,130,135,140 | 110,120,130,135,140,145,150,170 | 145,150,170 | 145,150 |
  | `Schedule.board.drafts` | 110,120,130,135 | 110,120,130,135,140,145,150,170 | 140,145,150,170 | — |
  | `Schedule.publish` | 110,120,130,135,140 | 110,120,130,135,140 | — | — |
  | `Schedule.review.manage` | 110,120,130,135,140 | 110,120,130,135,140,145,150 | — | 145,150 |
  | `Schedule.review.view` | 110,120,130,135,140,145,150 | 110,120,130,135,140,145,150 | — | — |

  Comments in the registry name the next-release files that add 145/150 to `Schedule.publish` and 170 to the two review keys (Task 8).
- Ticking 145/150/170 for `bookings.manage` or `board.drafts` needs no ACL work: `get`, `view`, `edit`, `delete` admit every user type and `fi_availabilities` admits ≤170 (measured), and each has a code gate today (`SC:1080`, `SC:1421`, `SC:6084/6117/6173`, `SC:7069`, `SC:788`). Ticking 145/150 for `review.manage` changes NEO only: the server already admits them (allowance).
- `App\Lib\Schedule\SchedulePermissions` (static; every method takes the caller's user type as given by `$this->Auth->User('user_group_id')`, string or int; a non-numeric or < 1 value answers `false`; each asks `CompanyPermissions::groupCan()` for the current company, which `AppController` sets at :302):
  - constants `BOOKINGS_MANAGE`, `BOARD_DRAFTS`, `PUBLISH`, `REVIEW_MANAGE`, `REVIEW_VIEW` (key strings); `PUBLISH_ALL_ALSO = [150]`.
  - `canManageBookings($groupId): bool` — F1: edit/delete anybody's booking, book as a manager, repeat series, Auto Pilot flag, series siblings.
  - `seesBoardDrafts($groupId): bool` — S1: `get` is not view-only.
  - `canSeeInstructorAvailability($groupId, $pilot): bool` — S10: `canManageBookings($groupId) && ((int)$groupId <= 150 || !empty($pilot))`.
  - `canPublish($groupId): bool` — S18, S19.
  - `canPublishAll($groupId): bool` — S22: `canPublish($groupId) || in_array((int)$groupId, self::PUBLISH_ALL_ALSO, true)` (fixed rule, see preamble).
  - `canManageReview($groupId): bool` — manager_cancel, manager_cancellation_reason, S21.
  - `canViewReview($groupId): bool` — S20, manager_history, manager_cancellations, manager_availabilities.

- [ ] **Step 1: Write the failing tests.** **One existing assertion changes, on purpose:** `testNoRowsAnswersTheDefaultAndAlwaysListsForEveryKeyAndUserType` (:81-95) loops over every registry key with `new PermissionSet([])` and expects `allows()` = `≤105 || default || always`; with `legacy [145,150]` on `Schedule.bookings.manage` and `Schedule.review.manage` that expectation is no longer the rule. Change it to `≤105 || default || always || legacy` (no settings, so the overlay is off), rename it `...DefaultAlwaysAndLegacyLists...` and keep its docblock's point; add beside it the same loop for `flag()` (the NEO answer) expecting `≤105 || default || always` (no `legacy`). Its second assertion (every default holder is configurable or always) is unchanged. `PermissionSetTest::testRealRegistryHoldsTheScheduleKeysWithTodaysDefaults`: for each key, `holders()` with settings off and on equals the "effective today" column of the tables in Tasks 5–7; `flag()` for 145, 150, 170 follows FI for `bookings.manage`. `SchedulePermissionsTest` (calls `CompanyPermissions::reset()` in `setUp()` and `tearDown()`), with `setLoader(fn () => [])`, `setSettingsLoader(fn () => ['schedule_allow_fi_management' => $fi])` for `$fi` in both values and `setCurrentCompany('c1')`, over the 19 real user types: each method equals the "before" column of its table below (written out as literal arrays in the test, not computed); `canManageBookings('140')` (string) is true; `canManageBookings(null)` and `(0)` are false; with rows `['Schedule.publish' => [140 => false]]`, `canPublish(140)` and `canPublishAll(140)` are false and `canPublishAll(150)` is true; with rows `['Schedule.review.manage' => [145 => false]]`, `canManageReview(145)` stays true (allowance); with rows `['Schedule.bookings.manage' => [170 => true]]` and FI off, `canManageBookings(170)` is true and `canSeeInstructorAvailability(170, false)` false.
- [ ] **Step 2: Run to verify they fail:** `vendor/bin/phpunit tests/TestCase/Lib/Permission tests/TestCase/Lib/Schedule/SchedulePermissionsTest.php`
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass**, plus the characterisation test.
- [ ] **Step 5: Real-data proof (read-only).** Scratch `gates_proof.php`: for every company in `company_settings` (expect 494; 35 with FI on), set `CompanyPermissions::setCurrentCompany($id)` with the real loaders, and for each of the 19 user types (and `pilot` true/false for S10) compare each `SchedulePermissions` method with today's literal evaluated from that company's FI value, as quoted in Tasks 5–7 (`$limit = FI ? 170 : 150`; `FI ? 170 : 135`; `<= 140`; `<= 150`; `> 150 && (!pilot || !FI)`). For the ACL-only actions compare `DbAcl::check(type, action)` with `DbAcl::check(type, action) && method(type)`. Expected: 0 differences; print the totals per gate.
- [ ] **Step 6: List changed paths.**

---

### Task 5: Wire `Schedule.bookings.manage` and `Schedule.board.drafts`

**Files:**
- Modify: `flylogs/src/Controller/SchedulesController.php`
- Test: `flylogs/tests/TestCase/Guard/SchedulePermissionsWiringGuardTest.php` (new), `ScheduleSeriesGuardTest.php` (:36), `ScheduleAutopilotGuardTest.php` (:38)

**Interfaces:**
- Consumes: `SchedulePermissions` (Task 4).
- Produces: `private function isScheduleManager(): bool` in SC = `SchedulePermissions::canManageBookings($this->Auth->User('user_group_id'))`. `scheduleManagerGroupLimit()` (SC:5822-5836) is deleted; nothing in SC compares a user type with it.

Replacements (quote → new):

| Where | Today | New |
|---|---|---|
| SC:1080-1081 `get` | `$scheduleEditorLimit = ($this->params['Settings']['schedule_allow_fi_management'])?170:135;` / `$viewOnly = ($this->Auth->User('user_group_id') > $scheduleEditorLimit)? true:false;` | `$viewOnly = !SchedulePermissions::seesBoardDrafts($this->Auth->User('user_group_id'));` |
| SC:1421 `view` (S5) | `... && $this->Auth->User('user_group_id') <= $this->scheduleManagerGroupLimit()` | `... && $this->isScheduleManager()` |
| SC:783-789 `fi_availabilities` (S10) | `if ($groupId > 170) throw new ForbiddenException();` / `if ($groupId > 150 && (!$this->Auth->User('pilot') \|\| !$this->params['Settings']['schedule_allow_fi_management'])) throw new ForbiddenException('FI schedule management is not enabled for your company');` | keep the first line (fixed bound, same exception); second becomes `if (!SchedulePermissions::canSeeInstructorAvailability($groupId, $this->Auth->User('pilot'))) throw new ForbiddenException('FI schedule management is not enabled for your company');` |
| SC:6012 `edit` series (S8) | `$this->Auth->User('user_group_id') <= $this->scheduleManagerGroupLimit()` | `$this->isScheduleManager()` |
| SC:6025 `edit` Auto Pilot flag | same | `$this->isScheduleManager()` |
| SC:6084, 6117 `edit` (S6) | `if ($this->Auth->User('user_group_id') > $this->scheduleManagerGroupLimit())` | `if (!$this->isScheduleManager())` |
| SC:6171-6175 `edit` (S7) | `$selfSchedule = ( (... self_schedule == '1') \|\| $this->Auth->User('user_group_id') > 170 \|\| (!$this->params['Settings']['schedule_allow_fi_management'] && $this->Auth->User('user_group_id') == 170) );` | `$selfSchedule = ( (... self_schedule == '1') \|\| !$this->isScheduleManager() );` |
| SC:7069, 7088, 7093 `delete` (S9) | `$this->Auth->User('user_group_id') > $this->scheduleManagerGroupLimit()` | `!$this->isScheduleManager()` |

Update the comments that name `scheduleManagerGroupLimit()` (SC:6082, 7067, 4533) to name the permission.

Truth tables, starting settings (Y = may; the same for active and inactive users; ACL: `get`, `view`, `edit`, `delete` admit every type, `fi_availabilities` ≤170):

`edit` (any booking, manager path), `delete` (any booking, no 12 h / PIC-accepted limit), `view` siblings, series, Auto Pilot flag:

| User type | FI off before | FI off after | FI on before | FI on after |
|---|---|---|---|---|
| 1–105, 110, 120, 130, 135, 140 | Y | Y | Y | Y |
| 145, 150 | Y | Y | Y | Y |
| 170 | N | N | Y | Y |
| 175, 180, 190, 200, 240, 245, 250, 300 | N | N | N | N |

`get` full board (drafts shown, other people's bookings editable):

| User type | FI off before | FI off after | FI on before | FI on after |
|---|---|---|---|---|
| 1–105, 110–135 | Y | Y | Y | Y |
| 140, 145, 150, 170 | N | N | Y | Y |
| 175 and above | N | N | N | N |

`fi_availabilities`:

| User type | FI off before | FI off after | FI on before | FI on after |
|---|---|---|---|---|
| 1–105, 110–150 | Y | Y | Y | Y |
| 170, pilot | N | N | Y | Y |
| 170, not pilot | N | N | N | N |
| 175 and above | N (ACL and code) | N | N | N |

- [ ] **Step 0 (optional): smoke PRE.** Only if `flylogs/tmp/write_tokens.json` still holds working sessions of the Flylogs-company users (no new login, no new account) and the tools still reach the native stack: `python3 tools/smoke/api_snapshot.py record tmp/smoke/api-sched-pre`. Otherwise skip and say so.
- [ ] **Step 1: Write the failing guards.** `SchedulePermissionsWiringGuardTest`: SC contains no `scheduleManagerGroupLimit`; `get`, `fi_availabilities` and `edit` bodies contain no `schedule_allow_fi_management`; `get` contains `SchedulePermissions::seesBoardDrafts(`; `fi_availabilities` contains `SchedulePermissions::canSeeInstructorAvailability(`; `isScheduleManager()` contains `SchedulePermissions::canManageBookings(`; `delete` calls `$this->isScheduleManager()` three times and `edit` at least five times. Update `ScheduleSeriesGuardTest.php:36` to assert `"&& \$this->isScheduleManager()"` and `ScheduleAutopilotGuardTest.php:38`'s regex to end in `\\\$this->isScheduleManager\\(\\)`.
- [ ] **Step 2: Run to verify they fail:** `vendor/bin/phpunit tests/TestCase/Guard --filter 'SchedulePermissions|ScheduleSeries|ScheduleAutopilot'`
- [ ] **Step 3: Implement.** `php -l src/Controller/SchedulesController.php`.
- [ ] **Step 4: Run to verify they pass**, plus `vendor/bin/phpunit tests/TestCase/Guard --filter Schedule` and `tests/TestCase/Lib/Schedule`.
- [ ] **Step 5: Real-data proof.** Re-run `gates_proof.php` (Task 4) with the `canManageBookings`, `seesBoardDrafts` and `canSeeInstructorAvailability` rows; 0 differences. Then, read-only, for one FI-on and one FI-off local company and user types 140, 150, 170 and 190, count the DRAFT rows `get`'s conditions would return over the next 30 days with `$viewOnly` from the old expression and from `seesBoardDrafts()` (build the conditions in the script, as `get` does at SC:1053-1094; no HTTP). Expected: identical counts.
- [ ] **Step 6: List changed paths.**

---

### Task 6: Wire `Schedule.publish`

**Files:**
- Modify: `flylogs/src/Controller/SchedulesController.php`
- Test: guard `SchedulePermissionsWiringGuardTest.php`; `flylogs/tests/TestCase/Lib/Schedule/AutoPilotSettingsTest.php` (:98), `AutoPilotSnapshotTest.php` (:81), `AutoPilotCrewTest.php` (:174), `flylogs/tests/TestCase/Lib/Trainings/MissionKindTest.php` (:48)

Replacements:

| Where | Today | New |
|---|---|---|
| SC:3616-3617 `manager_publish` (S18) | `if ($this->Auth->User('user_group_id') > 150) throw new BadRequestException('Not authorized');` | `if (!SchedulePermissions::canPublish($this->Auth->User('user_group_id'))) throw new BadRequestException('Not authorized');` |
| SC:3681-3682 `manager_autopilot_settings`, SC:3770-3771 `manager_autopilot_mission_kinds`, SC:3885-3886 `manager_autopilot_snapshot`, SC:4267-4268 `manager_autopilot_crew` (S19) | `if ($this->Auth->User('user_group_id') > 140) throw new ForbiddenException('Not authorized');` | `if (!SchedulePermissions::canPublish($this->Auth->User('user_group_id'))) throw new ForbiddenException('Not authorized');` |
| SC:4596-4598 `manager_reminders` (S22) | `if ($this->Auth->User('user_group_id') > 150) { throw new NotFoundException(); }` | `if (!SchedulePermissions::canPublishAll($this->Auth->User('user_group_id'))) { throw new NotFoundException(); }` |

Update the docblocks that say "user_group_id <= 140" (SC:3674, 3766, 3881, 4263) to name `Schedule.publish`.

Truth tables, starting settings (FI has no effect on any of these; "after" includes Task 8's grants):

| User type | `manager_publish` before → after | Auto Pilot ×4 before → after | `manager_reminders` before → after |
|---|---|---|---|
| 1–105, 110–140 | Y → Y | Y → Y | Y → Y |
| 145 | N (ACL) → N (ACL) | N (code) → N (code; ACL now allows) | N (ACL) → N (ACL) |
| 150 | N (ACL) → N (ACL) | N (code) → N (code; ACL now allows) | Y → Y (fixed rule) |
| 170, 175, 190, 200 | N → N | N (code) → N | N → N |
| 180, 240, 245, 250 | N (ACL) → N | N (ACL) → N | N → N |
| 300 | N (code) → N (code) | N (code) → N | N (ACL) → N |

- [ ] **Step 1: Write the failing guards.** Each of the six action bodies has `SchedulePermissions::canPublish(` (`canPublishAll(` for `manager_reminders`) before its first `legacyFind(`, `$this->data` read or `->publish(`; none contains `> 140` or `> 150`. In the four pinned tests replace `assertStringContainsString("user_group_id') > 140", $action)` with `assertStringContainsString('SchedulePermissions::canPublish(', $action)` and keep their other assertions.
- [ ] **Step 2: Run to verify they fail:** `vendor/bin/phpunit tests/TestCase/Guard/SchedulePermissionsWiringGuardTest.php tests/TestCase/Lib/Schedule tests/TestCase/Lib/Trainings/MissionKindTest.php`
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass.**
- [ ] **Step 5: Real-data proof.** `gates_proof.php` for `canPublish` (against `<= 140` for Auto Pilot and against `ACL && <= 150` for `manager_publish`) and `canPublishAll` (against `ACL && <= 150`), every company, 19 types; 0 differences. **Do not call `manager_reminders`** (it e-mails crews).
- [ ] **Step 6: List changed paths.**

---

### Task 7: Wire `Schedule.review.manage` and `Schedule.review.view`

**Files:**
- Modify: `flylogs/src/Controller/SchedulesController.php`
- Test: guard `SchedulePermissionsWiringGuardTest.php`

New gates (first statement of the action, before the request or the database is read):

| Action | Today | Gate |
|---|---|---|
| `manager_cancel` (SC:3167) | ACL only (M150) | `if (!SchedulePermissions::canManageReview($this->Auth->User('user_group_id'))) throw new ForbiddenException('Not authorized');` |
| `manager_cancellation_reason` (SC:3254) | ACL only (M150); first statement is the POST check | same gate, placed before `if (!$this->request->is('post'))` |
| `manager_review` (SC:4340) | ACL only (M150) + own-rows branch for `> (FI ? 170 : 150)` (SC:4393-4412) | `canViewReview` gate; delete SC:4393-4412 (dead, see preamble) |
| `manager_history` (SC:4467), `manager_cancellations` (SC:3368), `manager_availabilities` (SC:5065) | ACL only (M150) | `canViewReview` gate |

Replacement in `notify` (S21), SC:4536 and SC:4547: `$this->Auth->User('user_group_id') > 150` → `!SchedulePermissions::canManageReview($this->Auth->User('user_group_id'))` (both places; the `BadRequestException` message stays). Update the comment at SC:4533-4535.

Truth tables, starting settings (FI has no effect):

| User type | `manager_cancel`, `manager_cancellation_reason` before → after | `manager_review`, `manager_history`, `manager_cancellations`, `manager_availabilities` before → after | `notify` any booking before → after | `notify` own-created booking before → after |
|---|---|---|---|---|
| 1–105, 110–140 | Y → Y | Y → Y | Y → Y | Y → Y |
| 145, 150 | Y → Y (allowance) | Y → Y | Y → Y (allowance) | Y → Y |
| 170, 175, 180, 190, 200, 300 | N (ACL) → N | N (ACL) → N | N → N | Y → Y |
| 240, 245, 250 | N (ACL) → N | N (ACL) → N | N (ACL) → N | N (ACL) → N |

- [ ] **Step 1: Write the failing guards.** Each of the six gated actions calls its method before its first `legacyFind(`, `legacyQuery(`, `$this->data`, `$this->request->is(` or `$this->params['named']`; `manager_review` contains no `schedule_allow_fi_management` and no `$limit`; `notify` contains `canManageReview(` twice and no `> 150`.
- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass:** `vendor/bin/phpunit tests/TestCase/Guard --filter Schedule`.
- [ ] **Step 5: Real-data proof.** `gates_proof.php` for `canManageReview` and `canViewReview` against `DbAcl::check(type, 'controllers/Schedules/<action>')` for the six actions, and against `<= 150` for `notify`; every company, 19 types; 0 differences. **Do not call `notify`** (it e-mails crews). **Per-user proof:** for every ACTIVE, not deleted user of the local copy, compare `DbAcl::check(['User' => ['id' => $id, 'user_group_id' => $type]], 'controllers/Schedules/<action>')` (the check `AuthComponent.php:239` makes) with `DbAcl::check(same) && <method>($type)` for the six newly gated actions, with the user's company as the current one. The only differences allowed are users whose ARO parent group differs from their user type; print them by user id, user type and ARO parent group (no names). Expected locally: the active 190 and 200 under group 100. Read-only, for one local company with bookings: build `manager_review`'s conditions without the deleted branch for user type 140 and with the old branch (the branch is not taken for any user type the ACL admits); same row count.
- [ ] **Step 6: List changed paths.**

---

### Task 8: ACL migrations

**Files:**
- Create: `flylogs/migrations/2026-12-09-schedule-permissions-acl.sql` and `.md`
- Create: `flylogs/migrations/next-release/2026-12-09-schedule-publish-acl.sql` and `.md`
- Create: `flylogs/migrations/next-release/2026-12-09-schedule-review-instructor-acl.sql` and `.md`
- Modify: registry comments in `flylogs/src/Lib/Permission/CompanyPermissionRegistry.php` (name the two next-release files)

**This release** (`2026-12-09-schedule-permissions-acl.sql`), all four bits `1`, each ACO pinned by `controllers` > `Schedules` > action (pattern of `2026-12-02-schedule-autopilot-snapshot-acl.sql`, with `1` instead of `-1`):

| Action | User types | Locally today | Why it is safe on a node still running `20f9f320` |
|---|---|---|---|
| `manager_autopilot_snapshot`, `manager_autopilot_crew` | 145, 150 | explicit deny | SC:3885 and SC:4267 at `20f9f320`: `if ($this->Auth->User('user_group_id') > 140) throw new ForbiddenException('Not authorized');` |
| `manager_autopilot_settings`, `manager_autopilot_mission_kinds` | 145, 150 | allowed (deny rows of the 2026-11-03 note absent locally; production may hold them) | SC:3681 and SC:3770 at `20f9f320`: the same `> 140` refusal |

With the new code these four actions refuse 145 and 150 too (`Schedule.publish` is not tickable for them this release). Nothing else needs a grant this release: the keys' other configurable types already reach their actions (measured: `get`, `view`, `edit`, `delete`, `notify` for every type in their sets; `fi_availabilities` ≤170; the review actions M150).

**Next release** (`next-release/`, not scanned; the `.md` says when each may move, in the shape of `next-release/2026-12-08-trainings-enrolment-acl.md`):

| File | Grants | Why it waits | Code gate that must be on every node first | Registry change when it moves |
|---|---|---|---|---|
| `2026-12-09-schedule-publish-acl` | `manager_publish` → 145, 150; `manager_reminders` → 145 (and an allow on 150, already allowed locally) | At `20f9f320` both refuse only above 150 (SC:3616, SC:4596): a grant would let every 145/150 publish | `SchedulePermissions::canPublish` / `canPublishAll` as first statement (Task 6 guard) | `Schedule.publish` configurable += 145, 150 |
| `2026-12-09-schedule-review-instructor-acl` | `manager_cancel`, `manager_cancellation_reason`, `manager_review`, `manager_history`, `manager_cancellations`, `manager_availabilities` → 170 | At `20f9f320` these actions have no code gate; the ACL deny is their only limit | the `canManageReview` / `canViewReview` gates (Task 7 guard) | `Schedule.review.manage` and `Schedule.review.view` configurable += 170 |

The review-instructor `.md` also lists what moves with it (owner ruling): NEO's menu entries Review, Availabilities and Cancellations (N15, N16) follow `Schedule.review.view` for 170 in that release; today's fixed rules never show them to 170.

- [ ] **Step 1: Measure.** With `scratchpad/schedule-inventory/acl_read.php`, print the effective ACL of `Schedules/manager_autopilot_*` (4), `manager_publish`, `manager_reminders`, `manager_cancel`, `manager_cancellation_reason`, `manager_review`, `manager_history`, `manager_cancellations`, `manager_availabilities`, `get`, `view`, `edit`, `delete`, `notify`, `fi_availabilities` for the 19 types; paste it into the `.md`.
- [ ] **Step 2: Write the three SQL files and `.md` files.** Each `.md`: what, why, the table above with the HEAD gate quoted, check queries (`SELECT ... FROM aros_acos JOIN aros ... JOIN acos ...` per action and type).
- [ ] **Step 3: Apply only `2026-12-09-schedule-permissions-acl.sql` locally, by hand.** `bin/cake db_migrate --dry-run --acl` as a check only (it lists other sessions' pending files too: do not act on them; never run it without `--dry-run`). Apply the file with a bootstrap PHP script (scratch `apply_acl.php`: read the file, split on `;` as the runner does, execute each statement on the `default` connection), run it twice to show it is idempotent (row counts unchanged on the second run), then `bin/cake db_migrate --mark 2026-12-09-schedule-permissions-acl.sql`. Re-run the measurement: 145 and 150 now allowed on the four Auto Pilot actions, nothing else changed. Never apply the next-release files.
- [ ] **Step 4:** `vendor/bin/phpunit tests/TestCase/Guard/UpdateScriptMigrationsGuardTest.php`; re-run `gates_proof.php` (the Auto Pilot rows still show 0 differences: the code refuses 145/150).
- [ ] **Step 5: List changed paths.**

---

### Task 9: NEO helpers

**Files:**
- Create: `neo/src/web/lib/schedule/access.ts`, `neo/src/web/lib/schedule/access.test.ts`
- Modify: `neo/src/web/lib/companyPermissions.ts` (`PermissionCatalogEntry` :2, `parseCatalog()` :60-68, `appendChangedCellsToBody()` :93-109; new `lockedTypes()`), `neo/src/web/lib/companyPermissions.test.ts`
- Modify: `neo/src/web/lib/scheduleOffline.ts` (`scheduleReviewAccess()` :31-35), `scheduleOffline.test.ts` (:20-24 kept, cases added)
- Modify: `neo/src/web/lib/access.ts` (`canAccessMainSchedule()` :324-344)
- Modify: `neo/src/web/lib/menu.ts` (:303-323), `menu.test.ts`
- Modify: `neo/src/web/lib/api.ts` (`warmScheduleConsultation()` :1898-1912)

**Interfaces** (each helper returns `false` for a user type below 1; `can` is optional; fallback = today's rule):
- `scheduleCheck(can: PermissionCheck | undefined, active: unknown): PermissionCheck | undefined` — `undefined` when `active` is `false`, `0` or `"0"` (inactive session: the server's map answers all-false to it while the server's schedule gates ignore `active`; see preamble).
- `useScheduleCan(): PermissionCheck | undefined` — `scheduleCheck(useCan(), session.getProfile()?.User?.active)`.
- `canManageScheduleBookings(groupId, fiManagement: boolean, can?)` → `Schedule.bookings.manage`, fallback `groupId <= 140 || (groupId <= 170 && fiManagement)` (N1 canEdit today).
- `canPublishSchedule(groupId, can?)` → `Schedule.publish`, fallback `groupId <= 140`.
- `canManageScheduleReview(groupId, can?)` → `Schedule.review.manage`, fallback `groupId <= 140`.
- `canViewScheduleReview(groupId, can?)` → `Schedule.review.view`, fallback `groupId <= 150`.
- `mainScheduleAccess(input: { groupId: number; fiManagement: boolean; seeMaster: boolean; isPilot: boolean; managesAircraft: boolean }, can?)` → `{ show, canEdit }`: today's branches of `canAccessMainSchedule()` with `canEdit` for `groupId <= 170` = `canManageScheduleBookings(groupId, fiManagement, can)`; the aircraft-manager and see-master branches unchanged. `canAccessMainSchedule(can?)` keeps reading localStorage (`!!cv?.CompanySetting?.schedule_allow_fi_management`, as at :329) and calls it.
- `scheduleReviewAccess(userGroupId, can?)` → `{ isFullAccess: view && manage, viewOnly: view && !manage, forbidden: !view }` with the two helpers above; without `can` it answers exactly as today.
- Menu (`buildMenu`, ctx already carries `can` and `isActive`): with `sc = scheduleCheck(ctx.can, ctx.isActive)`: Review entry (:306) = today's rule AND `canViewScheduleReview(id, sc)`; Availabilities and Cancellations (:313-314) = today's rule AND `canViewScheduleReview(id, sc)`; FTL, Roster, Stats unchanged; the FI branch (:319) becomes `ctx.features?.schedule && ctx.userGroupRuleId <= 170 && canManageScheduleBookings(ctx.userGroupRuleId, ctx.fiScheduleManagement, sc)` (the plan check stays when the bare `ctx.fiScheduleManagement` condition goes).
- `warmScheduleConsultation()`: reads the map through the existing cached `fetchCompanyPermissions(token)` (no new `fetch()`), `checkFromFlags(parsePermissionFlags(raw))`, `undefined` on any error or for an inactive user; review warm-up when `!scheduleReviewAccess(groupId, check).forbidden`; availabilities warm-up = today's rule (:1910) AND `canViewScheduleReview(ruleId, check)`.
- `PermissionCatalogEntry` gains `overlay?: { setting: string; types: number[] }` (parsed only when well-formed); `lockedTypes(entry, settings: Record<string, unknown>): number[]` — `entry.overlay.types` when `settings[entry.overlay.setting]` is `true`, `1` or `"1"`, else `[]`. `appendChangedCellsToBody(..., locked?: Record<string, number[]>)` skips locked cells.

Starting-settings table the tests assert (map = the flags the server sends; "fallback" = no map):

| User type | bookings.manage FI off / on | publish | review.manage | review.view |
|---|---|---|---|---|
| 1–105, 110–140 | Y / Y | Y | Y | Y |
| 145, 150 | N / Y | N | N | Y |
| 170 | N / Y | N | N | N |
| 175 and above | N / N | N | N | N |

- [ ] **Step 0: Re-baseline NEO.** `cd /home/inigo/code/neo && bun run test 2>&1 | tee /tmp/claude-1000/s/191411043065/scratchpad/schedule-perms/buntest-pre.txt`; write the sorted failing test names into `/home/inigo/code/flylogs/.superpowers/sdd/2026-12-09-schedule-permissions/baseline-buntest.txt`. Tasks 9–11, 12 and 16 compare against this file.
- [ ] **Step 1: Write the failing tests.** For every user type in the table, FI on and off: helper(no map) = helper(map from the table) = the literal from the old code (written out in the test). The map's answer wins when present (e.g. `canPublishSchedule(140, () => false)` is false; `canManageScheduleBookings(170, false, (k) => k === "Schedule.bookings.manage")` is true); `undefined` from the map falls back; `scheduleCheck(can, false)` is `undefined` and `scheduleCheck(can, true) === can`; `mainScheduleAccess` for 140, 145, 150, 170 (FI on/off), 190 with see-master and pilot, 190 managing aircraft; `scheduleReviewAccess` keeps the existing assertions at `scheduleOffline.test.ts:20-24` and adds `scheduleReviewAccess(140, () => false).forbidden === true`; `parseCatalog` keeps an overlay and drops a malformed one; `lockedTypes` and the locked skip in `appendChangedCellsToBody`. `menu.test.ts`: with `can` denying `Schedule.review.view`, 140 has no Review, Availabilities or Cancellations entries; with an inactive profile and the same `can`, the entries are there; with FI off and `can` granting `Schedule.bookings.manage`, 170 gets the Edit entry. Tests do not use `localStorage.clear()` (not available in the bun test environment; see the baseline).
- [ ] **Step 2: Run to verify they fail:** `cd /home/inigo/code/neo && bun test src/web/lib/schedule src/web/lib/scheduleOffline.test.ts src/web/lib/menu.test.ts src/web/lib/companyPermissions.test.ts`
- [ ] **Step 3: Implement.** Existing callers keep compiling (new parameters optional).
- [ ] **Step 4: Run to verify they pass**, `bun run typecheck`.
- [ ] **Step 5: Real-data proof (read-only).** Scratch `flags_proof.php`: for one local FI-on and one FI-off company, print `CompanyPermissions::forCompany($id)->flagsFor($t)` restricted to the five schedule keys for the 19 types; compare by eye and by a small diff with the table above (it is the table the NEO test asserts). Expected: identical.
- [ ] **Step 6: List changed paths.**

---

### Task 10: NEO pages

**Files:**
- Modify: `neo/src/web/pages/manager/schedules/ScheduleEditPage.tsx` (:165, :171-172, :199, :2097, :2116, :2126), `ScheduleReviewPage.tsx` (:116, :445-463, :709), `CancellationsPage.tsx` (:40), `neo/src/web/pages/schedules/SchedulesPage.tsx` (:57-58, :77-78), `neo/src/web/pages/manager/pilots/PilotViewPage.tsx` (:1364), `neo/src/web/pages/manager/schedules/RosterPage.tsx` (:27 only; :25 is Step 2)

**Interfaces** (`sc = useScheduleCan()` in each component; `fi` = the cached company view's switch, as each page reads it today):
- ScheduleEditPage: `scheduleAccess = canAccessMainSchedule(sc)` (N1); replace `canUseAdvancedScheduleActions = userGroupId <= 140` with `canPublishHere = canPublishSchedule(userGroupId, sc)`: Publish button (:2097, N3) and Auto Pilot (:2116, N5) use `!viewOnly && canPublishHere`; Copy week (:2116) and Clear week (:2126) use the same expression — `!viewOnly` already means `canEdit`, so this is publish AND bookings.manage (N4). `canViewDuty = userGroupId <= 135 && scheduleAccess.canEdit` (N6). `isScheduleStaff` (:178, N7) unchanged.
- SchedulesPage: `canAccessMainSchedule(sc)`; `canSeeFiCalendar` = today's expression (:78) AND `canManageScheduleBookings(userGroupId, fiScheduleManagement, sc)` (N19).
- ScheduleReviewPage: `const { viewOnly, forbidden } = scheduleReviewAccess(userGroupId, sc)` (:116, N8): `forbidden` = no `Schedule.review.view`, `viewOnly` = no `Schedule.review.manage`. Row actions: publish (N9) `canPublishSchedule(userGroupId, sc) && isOnline && DRAFT`; dispatch (N11) `!viewOnly && userGroupId <= 150 && flightCreate && …`; edit dispatch `manage && userGroupId <= 150 && …`; reason, notify, cancel (N10) `manage && …` (unchanged expression, new `viewOnly`); delay (N10) `manage && canManageScheduleBookings(userGroupId, fi, sc) && …`; publish all (:709, N12) `canPublishSchedule(userGroupId, sc) && isOnline`; export (:946) unchanged expression.
- CancellationsPage: `canEditReason = scheduleReviewAccess(groupId, sc).isFullAccess` (N13).
- PilotViewPage: `canCancel = currentUserGroupId <= 135 && canManageScheduleReview(currentUserGroupId, sc)` (N14).
- RosterPage: `canReadBookings = canViewScheduleReview(userGroupId, sc)` (N21).

- [ ] **Step 1: Implement** (pages have no unit tests; the helpers are tested in Task 9).
- [ ] **Step 2: Check.** `bun run typecheck`, `bun run lint`, `bun run test` (failing names = baseline), `bun run build`. `grep -n "fetch(" ` on each changed file shows no new call.
- [ ] **Step 3: See it work** on the local stack, Flylogs company, existing admin session (user type 100): Publish, Copy week, Auto Pilot, Clear week, the Review row actions, Cancellations "edit reason", the pilot-page Cancel and the roster PDF bookings are offered as before. Other user types are covered by the helper tests of Task 9: no new account, and no editing of `localStorage` to pose as another user type.
- [ ] **Step 4: List changed paths.**

---

### Task 11: NEO Permissions tab and labels

**Files:**
- Modify: `neo/src/web/pages/manager/companies/SettingsPage.tsx` (`TabPermissions` :571-600, `PermGrid` :3269-3287, the call at :455, `tp` :135-144, the save that calls `appendChangedCellsToBody`)
- Modify: `neo/src/web/i18n/locales/{en,de,es,fr,it,pl,pt}.json`

**Interfaces:**
- `TabPermissions` receives `settings={form}` (the page's current `CompanySetting` form, so a switch flipped on the Schedule tab updates the locks before saving). Per entry: `locked = lockedTypes(entry, form)`; `PermGrid` gets `locked: Set<string>`: a locked row shows ticked, `disabled`, `aria-disabled`, `cursor: default`, a `fa-lock` icon, and ignores clicks. Under the permission, when `locked` names a user type the company has: `t("companies.permLockedBySetting", { setting: t(OVERLAY_SETTING_LABEL[setting] ?? setting), roles })`, with `OVERLAY_SETTING_LABEL = { schedule_allow_fi_management: "companies.fiScheduleManagement" }`.
- When the form's switch turns on, the page resets every newly locked cell to its saved value and removes it from `changedCells`; the save passes the locks to `appendChangedCellsToBody` (no locked cell is posted).
- The `schedule` area is hidden when `planBlocks("schedule")` (as the `trainings` area is at :575).
- Locale keys in `companies`, English (plain customer wording; real translations in the six others):

| Key | English |
|---|---|
| `permArea_schedule` | Schedule |
| `perm_Schedule_bookings_manage` | Who can manage other people's bookings |
| `perm_Schedule_bookings_manage_desc` | Create, change and delete any booking in the Schedule Manager, choose any aircraft and crew, and create repeating bookings. |
| `perm_Schedule_board_drafts` | Who sees drafts on the schedule board |
| `perm_Schedule_board_drafts_desc` | See draft bookings in the Schedule Manager and move other people's bookings there. Without it, the board shows published bookings and only their own can be moved. |
| `perm_Schedule_publish` | Who can publish the schedule |
| `perm_Schedule_publish_desc` | Publish draft bookings, publish all drafts of a period and email the crew, and use Auto Pilot. Copy week and Clear week also need "Who can manage other people's bookings". |
| `perm_Schedule_review_manage` | Who can manage bookings from Review |
| `perm_Schedule_review_manage_desc` | Cancel bookings, correct a cancellation reason, notify the crew and delay a booking from the Review and Cancellations pages. |
| `perm_Schedule_review_view` | Who can open Review |
| `perm_Schedule_review_view_desc` | Open the Review, Cancellations and Availabilities pages and the history of any booking. |
| `permLockedBySetting` | Ticked while "{{setting}}" is on in the Schedule settings: {{roles}}. Turn that switch off to choose for them here. |

- [ ] **Step 1: Add the locale keys;** `bun test src/web/i18n/localeParity.test.ts`.
- [ ] **Step 2: Implement.**
- [ ] **Step 3: Check.** `bun run typecheck`, `bun run lint`, `bun run test` (baseline names), `bun run build`.
- [ ] **Step 4: See it work** on the local stack, Flylogs company, existing admin session. The page auto-saves 800 ms after each change; wait for each save to finish before the next step. **The Flylogs company has FI on locally:** start from that state and end in it.
  1. Settings → Permissions shows a Schedule section with five permissions. With FI on: 145, 150, 170 locked and ticked under "manage other people's bookings", 140, 145, 150, 170 under "drafts", with the note naming "FI Schedule Management"; the other cells as in Task 4's table.
  2. Settings → Schedule: switch FI off (auto-save 1). Permissions: the locks are gone and the cells show their underlying values (unticked). No `company_permissions` row was written.
  3. Tick Flight Instructor under "manage other people's bookings" (auto-save 2). Show the `company_permissions` row (`Schedule.bookings.manage`, 170, allowed 1) and one `company_permission_changes` row.
  4. Switch FI on (auto-save 3): the cell shows locked; the row is unchanged and no new change row exists.
  5. Restore: switch FI off (auto-save), untick Flight Instructor (auto-save), switch FI on again (auto-save) so the company ends with FI on as it started; delete the `company_permissions` row and the change rows this test created (scratch script, Flylogs company only); show the company's rows and its FI value are as before.
- [ ] **Step 5: List changed paths.**

---

### Task 12: Endpoint fixture, suites, end-to-end proof

**Files:**
- Modify: `flylogs/tests/fixtures/neo_endpoints.json` (regenerated; expected unchanged: no endpoint is added or removed)

- [ ] **Step 1:** `cd /home/inigo/code/neo && bun tools/export-api-endpoints.ts && cd ../flylogs && vendor/bin/phpunit tests/TestCase/Guard/NeoEndpointsExistGuardTest.php`. Expected: OK, fixture diff empty.
- [ ] **Step 2:** full `vendor/bin/phpunit` (compare with `.superpowers/sdd/2026-12-08-company-permissions-framework/baseline-phpunit.txt`: no new failure); `composer cs-check` on the changed PHP files; `phpstan`.
- [ ] **Step 3:** NEO `bun run test` (the failing names equal the Task 9 Step 0 baseline, nothing else), `bun run typecheck`, `bun run lint`, `bun run build`.
- [ ] **Step 4: End-to-end proof on real data (read-only).** Re-run `framework_proof.php`, `gates_proof.php` and `flags_proof.php` against the finished code with the local ACL after Task 8: 0 differences for every company, user type, FI value and gate. Save their output in the task report.
- [ ] **Step 5 (optional): smoke loop.** If Task 5 Step 0 recorded a PRE snapshot, record POST and compare as in `tools/smoke/README.md` (regressions: 0). Otherwise say it was skipped.
- [ ] **Step 6: List changed paths.**

---

### Task 13: Documentation (written, not committed)

**Files** (in `/home/inigo/code/docs`):
- Modify: `company-management/company-settings/permissions.md` (new "Schedule permissions" section after "Trainings permissions"), `company-management/company-settings/schedule.md` (FI switch: it also ticks and locks cells in Permissions), `schedules/schedule-edit-page.md` (the role table at :17-20 points to Permissions), `schedules/schedule-review-page.md`, `schedules/schedule-cancellations.md`, `schedules/auto-pilot.md`, `schedules/publishing-multiple-schedule-records.md`, `schedules/pilot-availability-records.md`, `schedules/schedules-for-pilots-and-flight-instructors.md`, `company-management/account-types.md`
- Modify: `API/company.md` (catalog `overlay` field; the five keys in `permissions.json`; a locked cell is ignored on save), `API/schedules.md` (who may call `get` full board :98, `view` siblings, `edit`, `delete`, `fi_availabilities`, `manager_publish`, the Auto Pilot actions, `manager_reminders`, `notify`, `manager_cancel`, `manager_cancellation_reason` :527, `manager_review`, `manager_history`, `manager_cancellations`, `manager_availabilities` :741)
- Create: `whats-new/schedule-permissions.md`; modify `whats-new/README.md` (top of December 2026), `SUMMARY.md` ("Latest updates")
- Screenshots: `.gitbook/assets/` — the Schedule section of Permissions with FI on (locked cells and note) and off; light theme, English, Flylogs company only; check company name, logo and people's names before saving.

- [ ] **Step 1: Write.** The Schedule section lists each permission, what it allows, its starting user types, the user types it can be set for, and that "FI Schedule Management" ticks and locks Crew Scheduling, Flight Dispatcher, Chief Pilot and Flight Instructor cells while it is on. Explain by example: a school that lets instructors book for students without publishing; an operator that keeps publishing with Crew Scheduling only. Say that "manage other people's bookings" works best together with "drafts on the board", and that the instructors' availability calendar link on the Schedules page still appears only while "FI Schedule Management" is on. Do not describe API-only paths (owner ruling); the API pages document the server rules, including the Flight Dispatcher / Chief Pilot allowance. Customer wording, no internal names, no fault admitted; every page says roles and plans.
- [ ] **Step 2:** `cd /home/inigo/code/docs/website && npm run build` (no `npm install`; lockfile untouched).
- [ ] **Step 3: Do not commit.** The docs commit waits until the code is live (rule of this project). List changed paths.

---

## Step 1 review point

- [ ] All Task 1–12 checks green; the three proof scripts print 0 differences; the characterisation test passes on the unchanged fixture.
- [ ] Review the diff of flylogs and neo against this plan's Review Focus 1–5 and Global Constraints (code reviewer subagent, given the code and the plan, not the implementer's conclusions).
- [ ] `git -C /home/inigo/code/flylogs status --short` and the same for neo: only this step's paths are changed by us; nothing of other sessions swept in.

## Step 1 commit point (controller only)

- [ ] flylogs: one commit naming exactly the Step 1 paths (registry, Permission libs, `CompanyPermissionsTable.php`, `CompaniesController.php`, `SchedulePermissions.php`, `SchedulesController.php`, the tests and fixtures, `migrations/2026-12-09-schedule-permissions-acl.*`, `migrations/next-release/2026-12-09-schedule-publish-acl.*`, `migrations/next-release/2026-12-09-schedule-review-instructor-acl.*`, `tests/fixtures/neo_endpoints.json` if it changed). Message e.g. "Schedule permissions: five per-company keys, FI Schedule Management as a locked overlay", ending with the attribution line. Add and commit in one command; verify with `git show --stat`.
- [ ] neo: one commit naming the Step 1 paths. No push in either repo. docs stays uncommitted.

---

# STEP 2 — `Schedule.roster.manage`

### Task 14: Registry key and server gates

**Files:**
- Modify: `flylogs/src/Lib/Permission/CompanyPermissionRegistry.php`, `flylogs/src/Lib/Schedule/SchedulePermissions.php`, `flylogs/src/Controller/BasesController.php` (`add_schedule` :540, `edit_schedule` :641, `delete_schedule` :746, `notify_roster` :878-884)
- Test: `SchedulePermissionsTest.php`, `PermissionSetTest.php`, `flylogs/tests/TestCase/Guard/SchedulePermissionsWiringGuardTest.php`

**Interfaces:**
- Registry: `Schedule.roster.manage` — area `schedule`, default `[110,120,130,135,140]`, configurable `[110,120,130,135,140]` this release (only removal; comment names `next-release/2026-12-09-schedule-roster-acl.md`), no overlay, no legacy.
- `SchedulePermissions::ROSTER_MANAGE`, `canManageRoster($groupId): bool`.
- New gates, first statement: `add_schedule`, `edit_schedule`, `delete_schedule`: `if (!SchedulePermissions::canManageRoster($this->Auth->User('user_group_id'))) throw new ForbiddenException('Not authorized');`. `notify_roster`: keep the POST check first (`MethodNotAllowedException`, as today), then replace BC:883-884 `if ($this->Auth->User('user_group_id') > 150) throw new ForbiddenException('Not authorized');` with the `canManageRoster` gate and the same exception.

Truth table, starting settings (FI has no effect):

| User type | `add_schedule`, `edit_schedule`, `delete_schedule` before → after | `notify_roster` before → after |
|---|---|---|
| 1–105, 110–140 | Y → Y | Y → Y |
| 145, 150 | N (ACL) → N | N (ACL) → N |
| 170 and above, except 300 | N (ACL) → N | N (ACL) → N |
| 300 | N (ACL) → N | N (code) → N |

- [ ] **Step 1: Write the failing tests and guards:** holders of the new key equal M140; with rows `[140 => false]` `canManageRoster(140)` is false; the four actions call the gate before their first `$this->data`, `legacyFind(`, `getBody(` read (after `request->is('post')` for `notify_roster`); `notify_roster` contains no `> 150`.
- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass:** `vendor/bin/phpunit tests/TestCase/Lib/Schedule tests/TestCase/Lib/Permission tests/TestCase/Guard --filter 'Schedule|Base|Permission'`.
- [ ] **Step 5: Real-data proof.** Per user, as in Task 7: for every ACTIVE user, `DbAcl::check(['User' => …], 'controllers/Bases/<action>')` against the same `&& canManageRoster($type)` for `add_schedule`, `edit_schedule`, `delete_schedule`; only users whose ARO parent group differs from their user type may differ, listed by id and both groups (no names). Then extend `gates_proof.php`: `canManageRoster` against `DbAcl::check(type, 'controllers/Bases/<action>')` for the three actions and against `ACL && <= 150` for `notify_roster`; every company, 19 types; 0 differences. **Do not call `notify_roster`** (it e-mails crews).
- [ ] **Step 6: List changed paths.**

### Task 15: Roster ACL for the next release

**Files:**
- Create: `flylogs/migrations/next-release/2026-12-09-schedule-roster-acl.sql` and `.md`

| Grants | Why it waits | Gate that must be on every node first | Registry change when it moves |
|---|---|---|---|
| `Bases/add_schedule`, `edit_schedule`, `delete_schedule`, `notify_roster` → 145, 150 | At the release before Step 2, the three edit actions have no code gate (ACL only) and `notify_roster` admits ≤150 in code (BC:883 at `20f9f320`) | `SchedulePermissions::canManageRoster` first in each action (Task 14 guard) | `Schedule.roster.manage` configurable += 145, 150 |

No grant ships with this release for the roster. The `.md` also asks the next release to check that the roster page's other calls answer 145/150 (measured locally: `Bases/schedule` admits ≤170 + 300).

- [ ] **Step 1: Measure** the four actions for the 19 types; paste into the `.md`.
- [ ] **Step 2: Write** the SQL (idempotent, four bits) and `.md`. Do not apply it.
- [ ] **Step 3:** `vendor/bin/phpunit tests/TestCase/Guard/UpdateScriptMigrationsGuardTest.php`; list changed paths.

### Task 16: NEO roster, labels, docs

**Files:**
- Modify: `neo/src/web/lib/schedule/access.ts` (+ test), `neo/src/web/pages/manager/schedules/RosterPage.tsx` (:25), `neo/src/web/pages/bases/BaseViewPage.tsx` (:90), the seven locale files
- Modify (docs, uncommitted): `company-management/company-settings/permissions.md` (Schedule section), `schedules/crew-roster.md`, `API/bases.md`, `whats-new/schedule-permissions.md`

**Interfaces:**
- `canManageRoster(groupId, can?)` → `Schedule.roster.manage`, fallback `groupId <= 140`. RosterPage `canManage` and BaseViewPage `canManageSchedule` use it with `useScheduleCan()`.
- Locale keys: `perm_Schedule_roster_manage` "Who can edit the duty roster"; `perm_Schedule_roster_manage_desc` "Add, change and delete duty roster entries and email the roster to the crew."

- [ ] **Step 1: Write the failing helper test** (fallback for every user type, map wins, inactive falls back); run; implement; pass.
- [ ] **Step 2: Check.** Locale parity, `bun run typecheck`, `lint`, `test` (baseline names), `build`; regenerate the endpoint fixture and run `NeoEndpointsExistGuardTest` (unchanged); full `vendor/bin/phpunit`.
- [ ] **Step 3: See it work** (Flylogs company, admin session): the roster permission appears in the Schedule section, ticked for M140; untick Crew Scheduling, save, show the row and change row, restore and delete them.
- [ ] **Step 4: Docs** amended; `npm run build`; not committed. List changed paths.

## Step 2 review point

- [ ] Task 14–16 checks green; `gates_proof.php` 0 differences including the roster rows; review of the Step 2 diff against the constraints.

## Step 2 commit point (controller only)

- [ ] flylogs: one commit naming the Step 2 paths (registry, `SchedulePermissions.php`, `BasesController.php`, tests, `migrations/next-release/2026-12-09-schedule-roster-acl.*`). neo: one commit naming its Step 2 paths. No push. docs stays uncommitted.

---

## Deploy

0. **Before the push (production, read-only, run by the owner or with the owner's go).** Three checks; any non-zero result goes to the owner before the push.

   a. **Per user, not per ARO parent.** A user can hold several `User` ARO rows; the ACL answers from the user's own rows (newest first) before the group. So list, per ACTIVE user, whether the user's own ACL answer on each newly code-gated action differs from what the new code answers by `user_group_id`. Locally users 153 and 231 sit under group 100 but also hold a newer row under their own type, so they change nothing. The simplest reliable way is the bootstrap script used in Tasks 6-7 (`DbAcl::check(['User' => …], action)` against `SchedulePermissions` by `user_group_id`) run on one production node, read-only, printing user ids and both groups only. Actions: `Schedules/manager_cancel`, `manager_cancellation_reason`, `manager_review`, `manager_history`, `manager_cancellations`, `manager_availabilities` (new first-statement gates), and `manager_publish`, `manager_reminders` (the code now refuses 145/150 on publish and 145 on reminders, which today only the ACL refused). Step 2 adds `Bases/add_schedule`, `edit_schedule`, `delete_schedule`.
   b. **145/150 under a manager ARO node** are included in (a) through `manager_publish` and `manager_reminders`.
   c. **User-level `aros_acos` rows** (a grant to one user, not a group) on the eight actions of (a):

   ```sql
   SELECT act.alias, COUNT(*) AS user_level_rows
   FROM aros_acos aa
   JOIN aros aro ON aro.id = aa.aro_id AND aro.model = 'User'
   JOIN acos act ON act.id = aa.aco_id
   JOIN acos ctl ON ctl.id = act.parent_id AND ctl.alias = 'Schedules'
   WHERE act.alias IN ('manager_cancel','manager_cancellation_reason','manager_review','manager_history',
                       'manager_cancellations','manager_availabilities','manager_publish','manager_reminders')
   GROUP BY act.alias;
   ```

   Local result: 0 rows. The owner's accepted exception covers users whose ACL node is a different group than their user type; a per-user GRANT is not covered: non-zero means the owner decides before the push.

1. **flylogs** (both commits together, or Step 1 alone): `update.sh` on the first node runs `db_migrate --acl`: no new ACO; `2026-12-09-schedule-permissions-acl.sql` opens the four Auto Pilot actions to 145 and 150 in the ACL. Nodes still on `20f9f320` refuse them in code (`> 140`), the new code refuses them because the cells are not tickable. Then the other nodes.
2. **neo**, after every flylogs node runs the new release. Until then an old NEO's Permissions tab shows a "schedule" section with raw key names (also on plans without the schedule); its cells for overlay types are not locked: a click while FI is on is posted and skipped by the server; non-configurable cells are not shown. Old NEO schedule pages keep their fixed rules and ignore stored changes (e.g. unticking 140 for "open Review" makes the old Review page answer 403). An old NEO keeps its numeric rules and the FI column, which still hold; a new NEO against an old API finds no schedule keys in the map and falls back to the same rules.
3. **docs**, after neo: commit and push the pages, the screenshots and the What's new entry.
4. **Next release (not this one):** after every node runs this release and no rollback is planned, move `next-release/2026-12-09-schedule-publish-acl.*` and add 145, 150 to `Schedule.publish` configurable; move `2026-12-09-schedule-roster-acl.*` and add 145, 150 to `Schedule.roster.manage` configurable; `2026-12-09-schedule-review-instructor-acl.*` together with the NEO change that lets the Review, Availabilities and Cancellations menu entries follow `Schedule.review.view` for 170 (owner ruling).
5. **Verify on production** (read-only, through the API and the `.md` check queries; `verify-deployed-via-api`): `GET /v1/home/version.json` and neo `version.json` show the new builds; `GET /v1/companies/permissions.json` with the pre-authorised key (user 618) carries the five keys (six after Step 2) as booleans; `GET /v1/manager/companies/settings.json` carries the `schedule` entries in `CompanyPermissionCatalog`, with `overlay` on the two keys; the migration `.md` check queries show the 145/150 allows on the four Auto Pilot actions; step 0's query still shows the pairs the owner accepted.

## Known, not changed

From the inventory ("Looks like a bug"), kept as they are:

1. `get` with FI off gives 140 (Crew Scheduling), 145 and 150 no drafts and locked bars, while NEO gives 140 the editable board (N1 against S1). `Schedule.board.drafts` keeps it; a company can now tick 140 for drafts.
2. `get` computes a narrowed fleet (SC:1096-1135, `$aircraftList` at SC:1139) that is never applied to the bookings query; only the DRAFT filter takes effect.
3. `edit` filters an aircraft manager above the limit to own-created bookings (SC:6084-6086) before the "manages this aircraft" test (SC:6119-6124), so that branch never lets them edit somebody else's booking, contrary to the comment at SC:1256-1258.
4. `notify` publishes a DRAFT (SC:4553-4564) for 145 and 150 and for the creator, while `manager_publish` is ACL-denied to them.
5. `manager_reminders` ACL denies 145 but admits 150; `manager_publish` denies both (kept: 150 keeps `manager_reminders` by the fixed rule).
6. With see-master on, a pilot sees everyone's bookings on the board (S2) but `view` refuses to open them (S4).
7. `reports_event_reasons` is open to every user type with no code gate.
8. `dispatch_check` has no grant for 180, 240, 245 or 250, while `flight` has.
9. The deny rows of `migrations/2026-11-03-schedule-autopilot-settings-acl.md` are absent locally for `manager_autopilot_settings` and `manager_autopilot_mission_kinds` (that file has no `.sql`); this plan's grant file makes 145/150 explicit either way.
10. `acknowledge` (S13): only 1, 100, 105 restore a linked flight to SCHEDULED; 140 acting for crew does not.
11. NEO's menu hides Edit and Review for 130; the legacy server menu (`HomeController.php:152`) hides them for 135.

Introduced or left by this plan, accepted:

12. A company that ticks Flight Instructor (170) for "manage other people's bookings" with FI off opens `fi_availabilities` to its pilot instructors on the server, but NEO's link to the instructors' calendar (N19, `SchedulesPage.tsx:78`) still needs FI on (a NEO control narrower than the server; the page itself opens by URL). Stated in the docs (Task 13).
13. Auto-save race in the settings page: if a 170 cell is ticked and auto-saved, then FI is switched on before a pending re-save of that cell, the re-save is skipped as locked. The stored row is the one from the first save; nothing is lost, and the cell reads as locked until FI is off.

## Open questions for the owner

None. The two questions of the first draft were settled by the owner (see the preamble's "Owner rulings recorded").
