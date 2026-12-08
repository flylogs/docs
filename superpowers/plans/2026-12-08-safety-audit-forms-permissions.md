# Safety, Audit and Forms Permissions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let a company decide, per user type, who manages safety, who manages audits, who reads every safety report and who manages custom forms, so that safety management and compliance monitoring can be given separately.

**Architecture:** Four keys join the permission registry built by the framework plan. The existing static policy classes keep their signatures and ask `CompanyPermissions` in place of a number. Stray numeric checks are folded into those policies. NEO's helper functions take an optional permission check and fall back to today's numeric rule while the permission map is unavailable.

**Tech Stack:** CakePHP 5.4 / PHP 8.4 (`/home/inigo/code/flylogs`), PHPUnit 12; React 19 / Bun / TypeScript (`/home/inigo/code/neo`); GitBook markdown (`/home/inigo/code/docs`).

**Spec:** `docs/superpowers/specs/2026-12-08-company-permissions-and-student-scope-design.md` (step 4 of its "Order of work"). Framework already built: `docs/superpowers/plans/2026-12-08-company-permissions-framework.md`.

## Global Constraints

- With no row stored for a company, every answer equals today's, except the changes listed under "Behaviour at defaults" below.
- User types 1, 100 and 105 always hold every permission. A user type below 1, an unknown key or a failed read is denied.
- Every permission is enforced on the server. NEO hides what is denied; hiding is never the only protection.
- An ACL grant is widened only for an action that has a code gate.
- The auditor (250) keeps its fixed read access and its fixed refusals; every `isAuditor()` check stays as it is.
- Per-person grants stay: the accountable manager in audits, the owner of an action or finding, the reviewer and author of a report, "Specific people" in forms.
- Code outside an HTTP request (cron, commands) names the company explicitly; it never relies on the current company.
- Ported controllers and legacy-style libs are not `declare(strict_types=1)`; keep each file's style. No PHP short tags.
- Guard tests that pin a replaced literal are updated to pin the new call, never deleted.
- Any test that calls `CompanyPermissions::setLoader()` or `setCurrentCompany()` calls `CompanyPermissions::reset()` in `setUp()` and `tearDown()`. Policy tests that set nothing run against registry defaults.
- NEO: every new string in all seven locales (`en,de,es,fr,it,pl,pt`); `localeParity.test.ts` passes.
- flylogs and neo: no commits and no pushes unless the user asks; other sessions share the trees: never `git checkout`, `git stash` or `git reset`. Each task ends by listing its changed paths.
- Migrations: `migrations/YYYY-MM-DD-<topic>.sql` plus `.md`, idempotent, add-only; read `flylogs/migrations/README.md`. Locally apply only this plan's file.
- Screenshots and test data only in the Flylogs company (`5eb83b98-16a8-4e19-aa62-603bb22030ad`); only the existing local admin session; no new accounts; nothing that sends e-mail.

## Behaviour at defaults

1. Opening a safety report by id gets the list's rule: a user type without `SafetyReport.readAll` opens only a report its own list would show (own, reviewer, crew of the flight, or published).
2. `SafetyReportEditPolicy::allows()` no longer passes a missing user type (it cast to 0 and counted as a manager).
3. NEO shows the status and category filters of the safety reports list to Chief Pilots (150), who already receive every report from the server.

## Review Focus

1. A company unticks Compliance & Safety Manager for `Safety.manage` and ticks Trainings Manager. Expected: 110 loses and 135 gains every safety management action and the new-report notification. Pinned in Task 2 (`testCompanyChoiceMovesSafetyManagement`) and Task 1 (`testHoldersFollowRows`).
2. The nightly audit reminder runs with no logged-in user. Expected: recipients follow each company's own `Audit.manage` choice. Pinned in Task 3 (guard on `forCompany(` inside `auditManagerIds`).
3. A file check evaluates another user's access. Expected: that user's company decides, and the current company is restored afterwards even if the check throws. Pinned in Task 1 (`testWithCompanyRestoresAfterAnException`).
4. A pilot opens, by id, a submitted report of another crew. Expected: not found. Pinned in Task 4 (`testWithoutReadAllOnlyOwnReviewedCrewedOrPublished`).
5. NEO cannot load the permission map (offline, error). Expected: every screen behaves as before this plan. Pinned in Task 7 (`permissionOr falls back when the map is unavailable`).

---

### Task 1: Framework additions

**Files:**
- Modify: `flylogs/src/Lib/Permission/CompanyPermissionRegistry.php`, `PermissionSet.php`, `CompanyPermissions.php`
- Modify: `flylogs/src/Model/Table/CompanyPermissionsTable.php` (`checkAccess()`), `flylogs/src/Controller/CompaniesController.php` (`permissions()`)
- Test: `flylogs/tests/TestCase/Lib/Permission/PermissionSetTest.php`, `CompanyPermissionsTest.php`, `flylogs/tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php`

**Interfaces:**
- Produces:
  - Registry entries, exactly:

    | Key | area | default | configurable | always |
    |---|---|---|---|---|
    | `Safety.manage` | `safety` | `[110]` | `[110,120,130,135,140,145,150]` | `[]` |
    | `Audit.manage` | `safety` | `[110]` | `[110,120,130,135,140,145,150]` | `[]` |
    | `SafetyReport.readAll` | `safety` | `[110,120,130,135,140,145,150]` | `[110,120,130,135,140,145,150,170,175,180]` | `[250]` |
    | `Form.manage` | `forms` | `[110]` | `[110,120,130,135,140,145,150]` | `[]` |

  - `PermissionSet::holders(string $key): array` — sorted `int[]` of the user types above 105 that hold the key: the configurable ones that are allowed, plus the `always` ones. `[]` for an unknown key or a failed set.
  - `PermissionSet::flagsFor(int $groupId, array $exceptKeys = [], string $onlyKey = ''): array` — when `$onlyKey` names a key of the result, only that key is returned.
  - `PermissionSet::isAlwaysAllowed()` returns `false` for an `always` user type on a failed set (1–105 still `true`).
  - `CompanyPermissions::withCompany(?string $companyId, callable $fn): mixed` — sets the current company, runs `$fn`, restores the previous one in `finally`, returns `$fn`'s result.
  - `checkAccess()`: its early return applies to user types 1–105 only.
  - `permissions()`: an inactive caller gets every registry flag `false`; the `{action}` selection uses `$onlyKey`.

- [ ] **Step 1: Write the failing tests**

```php
// PermissionSetTest
public function testHoldersFollowRows(): void
{
    $entries = ['Demo.open' => ['area' => 'demo', 'default' => [110], 'configurable' => [110, 135, 150], 'always' => [250]]];
    $this->assertSame([110, 250], (new PermissionSet([], $entries))->holders('Demo.open'));
    $this->assertSame([135, 250], (new PermissionSet(['Demo.open' => [110 => false, 135 => true]], $entries))->holders('Demo.open'));
    $this->assertSame([], (new PermissionSet([], $entries))->holders('Nope.unknown'));
    $this->assertSame([], (new PermissionSet([], $entries, true))->holders('Demo.open'));
}

public function testFlagsForOnlyKey(): void
{
    $set = new PermissionSet([], self::ENTRIES);
    $this->assertSame(['Demo.open' => true], $set->flagsFor(150, [], 'Demo.open'));
    $this->assertSame(['Flight.edit' => false, 'Demo.open' => true], $set->flagsFor(150, [], 'Nope.unknown'));
    $this->assertSame(['Flight.edit' => false, 'Demo.open' => false], $set->flagsFor(0));
}

public function testAlwaysListIsNotHonouredOnAFailedSet(): void
{
    $entries = ['Demo.open' => ['area' => 'demo', 'default' => [], 'configurable' => [150], 'always' => [250]]];
    $this->assertFalse((new PermissionSet([], $entries, true))->isAlwaysAllowed(250, 'Demo.open'));
    $this->assertTrue((new PermissionSet([], $entries, true))->isAlwaysAllowed(100, 'Demo.open'));
}

public function testRealRegistryHoldsTheSafetyAuditAndFormKeysWithTodaysDefaults(): void
{
    $set = new PermissionSet([]);
    foreach (['Safety.manage', 'Audit.manage', 'Form.manage'] as $key) {
        $this->assertSame([110], $set->holders($key));
        $this->assertFalse($set->allows(120, $key));
    }
    $this->assertSame([110, 120, 130, 135, 140, 145, 150, 250], $set->holders('SafetyReport.readAll'));
    $this->assertFalse($set->allows(170, 'SafetyReport.readAll'));
}

// CompanyPermissionsTest
public function testWithCompanyRestoresAfterAnException(): void
{
    CompanyPermissions::setLoader(fn () => []);
    CompanyPermissions::setCurrentCompany('c1');
    $this->assertSame('x', CompanyPermissions::withCompany('c2', fn () => CompanyPermissions::currentCompany() === 'c2' ? 'x' : 'y'));
    $this->assertSame('c1', CompanyPermissions::currentCompany());
    try { CompanyPermissions::withCompany('c3', fn () => throw new \RuntimeException('boom')); } catch (\RuntimeException $e) {}
    $this->assertSame('c1', CompanyPermissions::currentCompany());
}
```

Guard cases: the body of `checkAccess()` contains `>= 1`; the body of `permissions()` contains `$onlyKey`-style third argument to `->flagsFor(` (assert `->flagsFor(` is followed, within the same statement, by `$action`).

- [ ] **Step 2: Run to verify they fail**

Run: `cd /home/inigo/code/flylogs && vendor/bin/phpunit tests/TestCase/Lib/Permission tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php`

- [ ] **Step 3: Implement.** In `permissions()`, pass user type `0` to `flagsFor()` when the caller is inactive.

- [ ] **Step 4: Run to verify they pass.** Same command; then `tests/TestCase/Guard/FlightAuthorizationWiringGuardTest.php tests/TestCase/Guard/FlightEditGateGuardTest.php`.

- [ ] **Step 5: List changed paths.**

---

### Task 2: `Safety.manage`

**Files:**
- Modify: `flylogs/src/Lib/SafetyReport/SafetyAssurancePolicy.php` (`canManage()` :37), `SafetyReportEditPolicy.php` (:47), `EccairsExportPolicy.php` (:53)
- Modify: `flylogs/src/Controller/SafetyReportsController.php` (:384, :1045, :1985, :2101, :802, :1230), `SafetyActionsController.php` (:461), `HomeController.php` (:184)
- Test: `flylogs/tests/TestCase/Lib/SafetyReport/SafetyAssurancePolicyTest.php`, `SafetyReportEditPolicyTest.php`; guards `tests/TestCase/Guard/SafetyReportAuditWiringGuardTest.php` (:125), `JevWiringGuardTest.php` (:130)

**Interfaces:**
- Consumes: `CompanyPermissions::groupCan(int, string)`, `forCompany(string)->holders(string)`.
- Produces: `SafetyAssurancePolicy::canManage($group)` answers `Safety.manage` for a valid user type, `false` otherwise. `canView()`, `canWorkOnReport()` and `canSeeAction()` follow it unchanged. `MANAGER_MAX` stays declared but nothing decides with it.

Replacements:
- The four inline checks in `SafetyReportsController` (`< 111` three times, `> 110` once) become `SafetyAssurancePolicy::canManage(...)` calls on the same user type value.
- `SafetyReportEditPolicy::allows()` and `EccairsExportPolicy::allows()` use `SafetyAssurancePolicy::canManage($userGroupId)` in place of `(int)$userGroupId < self::MANAGER_GROUP`.
- `SafetyActionsController` :461 passes `CompanyPermissionRegistry::ALWAYS_ALLOWED_MAX` as the "a manager" probe.
- `HomeController` :184 uses `SafetyAssurancePolicy::canManage($userGroupRuleId) && $isActive`.
- New-report recipients (:802 and :1230): the user-type list becomes `[100, 150]` plus `CompanyPermissions::forCompany($companyId)->holders('Safety.manage')`, unique, with the auditor (250) removed.

- [ ] **Step 1: Write the failing tests** (added to `SafetyAssurancePolicyTest`; every existing assertion in that file must still pass unchanged):

```php
protected function setUp(): void { CompanyPermissions::reset(); }
protected function tearDown(): void { CompanyPermissions::reset(); }

public function testCompanyChoiceMovesSafetyManagement(): void
{
    CompanyPermissions::setLoader(fn () => ['Safety.manage' => [110 => false, 135 => true]]);
    CompanyPermissions::setCurrentCompany('c1');
    $this->assertFalse(SafetyAssurancePolicy::canManage(110));
    $this->assertTrue(SafetyAssurancePolicy::canManage(135));
    $this->assertTrue(SafetyAssurancePolicy::canManage(100));
    $this->assertFalse(SafetyAssurancePolicy::canManage(250));
    $this->assertTrue(SafetyAssurancePolicy::canView(250));
    $this->assertFalse(SafetyAssurancePolicy::canView(110));
    $this->assertTrue(SafetyAssurancePolicy::canWorkOnReport(['user_id' => 9, 'reviewer_id' => 8], 5, 135));
    $this->assertFalse(SafetyAssurancePolicy::canWorkOnReport(['user_id' => 9, 'reviewer_id' => 8], 5, 110));
}

public function testInvalidUserTypeNeverManages(): void
{
    foreach ([null, '', 0, -1, 'abc', 1.5, true] as $bad) {
        $this->assertFalse(SafetyAssurancePolicy::canManage($bad));
    }
}
```

In `SafetyReportEditPolicyTest`: `testMissingUserTypeIsNotAManager` — `allows()` with a report whose author and reviewer are other users and user type `null` and `''` returns `false`.

Update the two guards to pin `SafetyAssurancePolicy::canManage(` in the same method bodies, and add `SafetyReportsController` has no `< 111` and no `> 110` left.

- [ ] **Step 2: Run to verify they fail.** `vendor/bin/phpunit tests/TestCase/Lib/SafetyReport tests/TestCase/Guard/SafetyReportAuditWiringGuardTest.php tests/TestCase/Guard/JevWiringGuardTest.php`

- [ ] **Step 3: Implement** the replacements above.

- [ ] **Step 4: Run to verify they pass**, plus every guard that names these files: `vendor/bin/phpunit tests/TestCase/Lib/SafetyReport tests/TestCase/Lib/Audit tests/TestCase/Guard --filter 'Safety|Jev|Eccairs|Audit|Hazard'`

- [ ] **Step 5: List changed paths.**

---

### Task 3: `Audit.manage` and records shared with safety

**Files:**
- Modify: `flylogs/src/Lib/Audit/AuditPolicy.php` (`canManage()` :31, `canView()` :53, `canWorkOnFinding()` :172), `flylogs/src/Lib/SafetyReport/SafetyActionRules.php` (:34)
- Modify: `flylogs/src/Controller/SafetyActionsController.php` (:291, :369, the `status` action near :438-461), `CronsController.php` (`auditManagerIds()` :1330-1334), `flylogs/src/Lib/UploadRecordResolver.php` (:307, :606)
- Test: `flylogs/tests/TestCase/Lib/SafetyReport/AuditPolicyTest.php`, `SafetyActionRulesTest.php`; guard `tests/TestCase/Guard/SafetyActionsWiringGuardTest.php` (:518)

**Interfaces:**
- Produces:
  - `AuditPolicy::canManage($group)` answers `Audit.manage` for a valid user type. `canView()` is `canManage()`, or auditor, or accountable manager. `canWorkOnFinding()` uses `AuditPolicy::canManage()`.
  - `SafetyActionRules::canManageSource(string $sourceType, $group): bool` — for an action whose source is an audit finding or a management review: `AuditPolicy::canManage($group) || SafetyAssurancePolicy::canManage($group)`; for every other source: `SafetyAssurancePolicy::canManage($group)`. Use the source-type strings the controller already stores.
  - `SafetyActionRules::transition()` gains a last optional parameter `?bool $canManage = null`; when given, it replaces the method's own `canManage($group)` decision.

Replacements:
- `SafetyActionsController`: adding an action on a management review (:291) and editing any action (:369) decide with `canManageSource()`; `status` passes `canManageSource()` into `transition()`.
- `auditManagerIds()`: the SQL condition `u.user_group_id > 1 AND u.user_group_id <= 110` becomes `u.user_group_id IN (...)` with the list `[100, 105]` plus `CompanyPermissions::forCompany($companyId)->holders('Audit.manage')` minus 250, every value cast to int.
- `UploadRecordResolver` :307 and :606 evaluate the other user's access inside `CompanyPermissions::withCompany($thatUser['company_id'], ...)`.

- [ ] **Step 1: Write the failing tests**

```php
// AuditPolicyTest (existing assertions unchanged)
public function testAuditAndSafetyManagementAreSeparate(): void
{
    CompanyPermissions::setLoader(fn () => ['Safety.manage' => [110 => false, 135 => true], 'Audit.manage' => [110 => true, 135 => false]]);
    CompanyPermissions::setCurrentCompany('c1');
    $this->assertTrue(AuditPolicy::canManage(110));
    $this->assertFalse(AuditPolicy::canManage(135));
    $this->assertFalse(SafetyAssurancePolicy::canManage(110));
    $this->assertTrue(AuditPolicy::canView(110, 5, null));
    $this->assertFalse(AuditPolicy::canView(135, 5, null));
    $this->assertTrue(AuditPolicy::canView(135, 5, 5));      // accountable manager
    $this->assertTrue(AuditPolicy::canView(250, 5, null));   // auditor
}

// SafetyActionRulesTest
public function testAuditSourcesAreManagedWithEitherPermission(): void
{
    CompanyPermissions::setLoader(fn () => ['Safety.manage' => [110 => false, 135 => true], 'Audit.manage' => [110 => true, 135 => false]]);
    CompanyPermissions::setCurrentCompany('c1');
    foreach ([/* the finding and the review source-type strings */] as $source) {
        $this->assertTrue(SafetyActionRules::canManageSource($source, 110));
        $this->assertTrue(SafetyActionRules::canManageSource($source, 135));
        $this->assertFalse(SafetyActionRules::canManageSource($source, 140));
    }
    foreach ([/* the hazard and the report source-type strings */] as $source) {
        $this->assertFalse(SafetyActionRules::canManageSource($source, 110));
        $this->assertTrue(SafetyActionRules::canManageSource($source, 135));
    }
}
```

Plus one test that `transition()` with `$canManage = true` allows a manager-only transition for a non-manager user type and with `false` refuses it for user type 110. Guard: `auditManagerIds()` contains `CompanyPermissions::forCompany(` and `->holders('Audit.manage')`, and no `<= 110`; `UploadRecordResolver` contains two `CompanyPermissions::withCompany(`.

- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass:** `vendor/bin/phpunit tests/TestCase/Lib/SafetyReport tests/TestCase/Lib/Audit tests/TestCase/Lib/AuditUploadAccessTest.php tests/TestCase/Lib/UploadRecordResolverTest.php tests/TestCase/Guard --filter 'Safety|Audit|Upload|ManagementReview'`
- [ ] **Step 5: List changed paths.**

---

### Task 4: `SafetyReport.readAll`

**Files:**
- Create: `flylogs/src/Lib/SafetyReport/SafetyReportReadPolicy.php`
- Modify: `flylogs/src/Controller/SafetyReportsController.php` (`index` :147, `view` :333-344, `_viewOptions` :459, `e5x` :1373)
- Test: `flylogs/tests/TestCase/Lib/SafetyReport/SafetyReportReadPolicyTest.php`; guard `tests/TestCase/Guard/SafetyAssuranceReportsWiringGuardTest.php` (:93)

**Interfaces:**
- Produces: `SafetyReportReadPolicy::canOpen(array $report, ?array $flight, $userId, bool $readAll): bool`. With `$readAll` it is `true`. Without it: `true` when the report's `user_id` or `reviewer_id` is the user, or its `status` is `published`, or the user is `pic_id`, `sic_id`, `user_id` or `supervisor_id` of `$flight`. Ids compare as strings; an empty user id never matches. The draft rule stays in the controller as it is.

- [ ] **Step 1: Write the failing tests**

```php
public function testReadAllOpensEverything(): void
{
    $this->assertTrue(SafetyReportReadPolicy::canOpen(['user_id' => 9, 'reviewer_id' => 8, 'status' => 'submitted'], null, 5, true));
}

public function testWithoutReadAllOnlyOwnReviewedCrewedOrPublished(): void
{
    $r = ['user_id' => 9, 'reviewer_id' => 8, 'status' => 'submitted'];
    $this->assertFalse(SafetyReportReadPolicy::canOpen($r, null, 5, false));
    $this->assertTrue(SafetyReportReadPolicy::canOpen($r, null, 9, false));
    $this->assertTrue(SafetyReportReadPolicy::canOpen($r, null, 8, false));
    $this->assertTrue(SafetyReportReadPolicy::canOpen(['status' => 'published'] + $r, null, 5, false));
    foreach (['pic_id', 'sic_id', 'user_id', 'supervisor_id'] as $seat) {
        $this->assertTrue(SafetyReportReadPolicy::canOpen($r, [$seat => 5], 5, false));
    }
    $this->assertFalse(SafetyReportReadPolicy::canOpen($r, ['pic_id' => 6], 5, false));
    $this->assertFalse(SafetyReportReadPolicy::canOpen(['user_id' => '', 'reviewer_id' => null, 'status' => 'submitted'], ['pic_id' => null], '', false));
}
```

Guard: `index` decides with `CompanyPermissions::groupCan(` and `'SafetyReport.readAll'` (no `> 150`); `view` and `e5x` call `SafetyReportReadPolicy::canOpen(` before they set the response.

- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.** `index` narrows exactly as today when the caller does not hold `SafetyReport.readAll`. `view` and `e5x` answer `NotFoundException`, as for a missing report, when `canOpen()` is false; `_viewOptions` loads the four flight seats.
- [ ] **Step 4: Run to verify they pass:** `vendor/bin/phpunit tests/TestCase/Lib/SafetyReport tests/TestCase/Guard --filter 'Safety|Eccairs'`
- [ ] **Step 5: List changed paths.**

---

### Task 5: `Form.manage`

**Files:**
- Modify: `flylogs/src/Lib/Forms/FormAccess.php` (`canManage()` :29, `seesAll()` :34)
- Test: `flylogs/tests/TestCase/Lib/Forms/FormAccessTest.php`

**Interfaces:**
- Produces: `FormAccess::canManage()` and `seesAll()` both answer `Form.manage` for the user's type (a missing or invalid type is `false`). Everything built on `seesAll()` follows.

- [ ] **Step 1: Write the failing test** (existing assertions unchanged):

```php
public function testCompanyChoiceMovesFormManagement(): void
{
    CompanyPermissions::setLoader(fn () => ['Form.manage' => [110 => false, 135 => true]]);
    CompanyPermissions::setCurrentCompany('c1');
    $this->assertFalse(FormAccess::canManage(['user_group_id' => 110]));
    $this->assertTrue(FormAccess::canManage(['user_group_id' => 135]));
    $this->assertTrue(FormAccess::seesAll(['user_group_id' => 135]));
    $this->assertTrue(FormAccess::canManage(['user_group_id' => 105]));
    $this->assertFalse(FormAccess::canManage([]));
}
```

- [ ] **Step 2: Run to verify it fails.** `vendor/bin/phpunit tests/TestCase/Lib/Forms`
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass:** `vendor/bin/phpunit tests/TestCase/Lib/Forms tests/TestCase/Guard --filter 'Form'`
- [ ] **Step 5: List changed paths.**

---

### Task 6: ACL for the configurable user types

**Files:**
- Create (only if needed): `flylogs/migrations/2026-12-08-safety-audit-forms-permissions-acl.sql` and `.md`

- [ ] **Step 1: Measure.** With a scratch script outside the repos, using `App\Lib\Acl\DbAcl::check(['model' => 'UserGroup', 'foreign_key' => $type], 'controllers/<Controller>/<action>')`, print the effective ACL of every action of `SafetyReports`, `SafetyActions`, `SafetyHazards`, `SafetyHazardSuggestions`, `SafetyIndicators`, `SafetyAssurance`, `Audits`, `AuditFindings`, `AuditFindingLinks`, `AuditAreas`, `AuditSettings`, `AuditDocuments`, `AuditChecklists`, `AuditQuestions`, `AuditCheckItems`, `ManagementReviews` and `CustomForms` for user types 110, 120, 130, 135, 140, 145, 150 (and 170, 175, 180 for the `SafetyReports` read actions). Save the table in the task report.
- [ ] **Step 2: Classify.** For every action the ACL denies to a configurable type: does the action reach one of the policies of Tasks 2–5 before it reads or writes? Read the action to decide.
- [ ] **Step 3: Write grants only for the denied actions that have a code gate**, in the README's idempotent form (UPDATE, then INSERT … WHERE NOT EXISTS, all four bits). List in the `.md` every denied action left alone because it has no code gate.
- [ ] **Step 4: Apply only this file locally** (statements through the app connection, then `bin/cake db_migrate --mark <file>`), run it a second time to prove it can run twice, then `bin/cake cache clear_all`. Re-run the script: every gated action answers `Y` for its configurable types.
- [ ] **Step 5: Run** `vendor/bin/phpunit tests/TestCase/Guard/UpdateScriptMigrationsGuardTest.php` and list changed paths. If no grant was needed, say so and create no file.

---

### Task 7: NEO permission checks in the helpers

**Files:**
- Modify: `neo/src/web/context/CompanyPermissionsContext.tsx`, `neo/src/web/lib/companyPermissions.ts` (+ test)
- Modify: `neo/src/web/lib/safety/assurance.ts` (+ test), `neo/src/web/lib/audits/audits.ts` (+ test), `neo/src/web/lib/menu.ts` (+ test)
- Create: `neo/src/web/lib/forms/access.ts` (+ test)

**Interfaces:**
- Produces:
  - `type PermissionCheck = (key: string) => boolean | undefined` and `permissionOr(can: PermissionCheck | undefined, key: string, fallback: boolean): boolean` in `companyPermissions.ts` (`can?.(key) ?? fallback`).
  - Context: state gains `failed: boolean`; `useCan(): PermissionCheck` returns `undefined` for every key until the map is loaded and whenever the fetch failed.
  - `canManageAssurance(groupId, can?)` → `Safety.manage`, fallback `groupId >= 1 && groupId <= 110`. `canViewAssurance(groupId, can?)` and `canWorkOnReport(..., can?)` pass `can` through.
  - `canManageAudits(groupId, can?)` → `Audit.manage`, same fallback, no longer delegating to the safety helper. `canViewAudits`, `auditTabs`, `auditsMenuLink` pass `can` through.
  - `canReadAllSafetyReports(groupId, can?)` in `assurance.ts` → `SafetyReport.readAll`, fallback `(groupId >= 1 && groupId <= 150) || groupId === 250`.
  - `canManageForms(groupId, can?)` in `lib/forms/access.ts` → `Form.manage`, fallback `[1, 100, 105, 110].includes(groupId)`.
  - `menu.ts`: the menu context gains optional `can`; lines :152 (forms), :346 (safety analytics, hazard log) and the audits link use the helpers above.

- [ ] **Step 1: Write the failing tests**

```ts
test("permissionOr falls back when the map is unavailable", () => {
  expect(permissionOr(undefined, "Safety.manage", true)).toBe(true);
  expect(permissionOr(() => undefined, "Safety.manage", false)).toBe(false);
  expect(permissionOr(() => false, "Safety.manage", true)).toBe(false);
  expect(permissionOr((k) => k === "Safety.manage", "Safety.manage", false)).toBe(true);
});

test("safety and audit management are separate once the map is loaded", () => {
  const can = (k: string) => k === "Audit.manage";
  expect(canManageAudits(110, can)).toBe(true);
  expect(canManageAssurance(110, can)).toBe(false);
  expect(canManageAudits(110)).toBe(true);        // no map: today's rule
  expect(canManageAssurance(120)).toBe(false);
  expect(canViewAssurance(250, () => false)).toBe(true);   // auditor stays
});

test("forms and read-all helpers", () => {
  expect(canManageForms(135, (k) => k === "Form.manage")).toBe(true);
  expect(canManageForms(110, () => false)).toBe(false);
  expect(canManageForms(120)).toBe(false);
  expect(canReadAllSafetyReports(150)).toBe(true);
  expect(canReadAllSafetyReports(170)).toBe(false);
  expect(canReadAllSafetyReports(170, () => true)).toBe(true);
});
```

Extend `menu.test.ts`: with `can` granting only `Audit.manage` to user type 135, the audits link is present and the safety analytics and forms entries are not.

- [ ] **Step 2: Run to verify they fail.** `cd /home/inigo/code/neo && bun test src/web/lib`
- [ ] **Step 3: Implement.** Existing call sites keep compiling because `can` is optional.
- [ ] **Step 4: Run to verify they pass:** `bun test src/web/lib && bun run typecheck`
- [ ] **Step 5: List changed paths.**

---

### Task 8: NEO call sites, labels and the end-to-end check

**Files:**
- Modify (pass `useCan()` into the helpers): `neo/src/web/pages/safety_reports/HazardViewPage.tsx`, `SafetyReportViewPage.tsx` (:120, :130, :133-134, :494, :518, :525), `SafetyActionsPage.tsx`, `SafetyPage.tsx` (:35), `SafetyReportCreatePage.tsx` (:115); `neo/src/web/components/safety/actions/AllActionsList.tsx`, `components/safety/assurance/AssuranceTab.tsx`, `components/safety/hazards/HazardList.tsx`; the nine pages of `neo/src/web/pages/audits/` that call `canManageAudits`; `components/audits/AuditsTabs.tsx`; the component that builds the menu context; `components/dashboard/RecentFormsWidget.tsx`; `lib/forms/offlineForms.ts` (:68) and `components/forms/OfflineFlightFormsStep.tsx` (:121); the nine `canWaive` expressions (`pages/flights/FlightViewPage.tsx` :1579, :2691, :2693, :2695, :3142; `components/schedule/DispatchModal.tsx` :493; `pages/manager/trainings/StudentViewPage.tsx` :739, `StudentsPage.tsx` :541, `ApprovalsPage.tsx` :355)
- Modify: `neo/src/web/i18n/locales/{en,de,es,fr,it,pl,pt}.json`

Decisions:
- `SafetyReportViewPage.tsx` :133-134: the findings card and "raise a finding" use `canManageAudits`, not the safety helper.
- `SafetyPage.tsx` :35 and `SafetyReportCreatePage.tsx` :115 use `canReadAllSafetyReports` and `canManageAssurance`.
- Left on today's numeric rule, on purpose: `menu.ts` :364, `SafetyReportCreatePage.tsx` :744, `SafetyReportViewPage.tsx` :139, `lib/forms/subjectLink.ts` :19, `components/layout/AdminLayout.tsx` :85, and every `=== 250` check.
- Code that cannot use a hook (`offlineForms.ts`) receives the flag map as an argument from its caller.
- New locale keys in `companies`, English:

| Key | English |
|---|---|
| `permArea_safety` | Safety and compliance |
| `permArea_forms` | Custom forms |
| `perm_Safety_manage` | Who can manage safety |
| `perm_Safety_manage_desc` | Review, edit and delete any safety report, and manage hazards, safety actions and indicators. |
| `perm_Audit_manage` | Who can manage audits |
| `perm_Audit_manage_desc` | Plan and run audits, manage findings, checklists and management reviews. |
| `perm_SafetyReport_readAll` | Who can read every safety report |
| `perm_SafetyReport_readAll_desc` | See all submitted reports. Others see their own, the ones they review, those of their flights and published ones. |
| `perm_Form_manage` | Who can manage custom forms |
| `perm_Form_manage_desc` | Create and edit forms and see every response. |

- [ ] **Step 1: Add the locale keys** (real translations) and run `bun test src/web/i18n/localeParity.test.ts`.
- [ ] **Step 2: Wire the call sites.**
- [ ] **Step 3: Check.** `bun run typecheck`, `bun run lint`, `bun run test` (the failing names must equal the baseline's), and the build command `check` uses.
- [ ] **Step 4: See it work** on the local stack, Flylogs company, existing admin session (method and scripts of the framework plan's Task 7 report):
  1. Settings → Permissions shows two new sections with four permissions; Compliance & Safety Manager is ticked for the three management ones; "Always allowed: Auditor" under read-all.
  2. Untick Compliance & Safety Manager and tick Trainings Manager for "Who can manage safety"; save. One change row per cell.
  3. With a scratch PHP script (current company set to Flylogs): `SafetyAssurancePolicy::canManage(110)` is false, `canManage(135)` is true, `AuditPolicy::canManage(110)` is still true, `forCompany()->holders('Safety.manage')` is `[135]`.
  4. `GET /companies/permissions.json` from the page (type 100) carries the four keys as `true`.
  5. Restore both cells through the page, delete the change rows the test created, and show the company's rows are as before.
- [ ] **Step 5: List changed paths.**

---

### Task 9: Guards, suites and documentation

**Files:**
- Modify: `flylogs/tests/fixtures/neo_endpoints.json` (regenerated)
- Modify: `docs/company-management/company-settings/permissions.md`, `docs/company-management/account-types.md`, the safety, audit and custom-forms pages that say who can do what, `docs/API/safety-reports.md`, `docs/API/audits.md`, the API page of custom forms, `docs/API/company.md`, `docs/whats-new/README.md`, a new article in `docs/whats-new/`, `docs/SUMMARY.md`; screenshots in `docs/.gitbook/assets/`

- [ ] **Step 1:** `cd /home/inigo/code/neo && bun tools/export-api-endpoints.ts && cd ../flylogs && vendor/bin/phpunit tests/TestCase/Guard/NeoEndpointsExistGuardTest.php`. Expected: OK; this plan adds no endpoint.
- [ ] **Step 2:** full `vendor/bin/phpunit` (baseline: green) and NEO `bun run test` (baseline: 12 failing names).
- [ ] **Step 3: Documentation.**
  - `permissions.md`: the two new sections, each permission with what it allows and its starting user types; how to give safety management and audit management to different user types; the auditor always reads every report; the three behaviour changes in customer wording with no fault admitted.
  - Other pages: correct every sentence that names a fixed user type for something a permission now decides, pointing to Settings → Permissions.
  - API pages: the access tables follow the permissions; `permissions.json` carries the four keys.
  - What's new article, listed in `SUMMARY.md` and at the top of the current month.
  - Two screenshots, light theme, English, Flylogs company, nothing saved to the server.
- [ ] **Step 4:** `cd /home/inigo/code/docs/website && npm run build` (no `npm install`, lockfile untouched).
- [ ] **Step 5:** one docs commit naming the paths, not pushed. flylogs and neo stay uncommitted.
