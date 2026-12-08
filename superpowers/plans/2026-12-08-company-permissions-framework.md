# Company Permissions Framework Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the three per-company flight permissions into a general permission framework (registry, resolver, safe storage, change record, API, NEO Permissions tab) that later plans add permissions to.

**Architecture:** A pure registry declares each permission with its default and configurable user types. A pure `PermissionSet` answers "may this user type do this" from a company's stored rows, falling back to the registry default. A request-scoped façade loads the rows once per company. Saving becomes validated upserts with a change record. NEO renders the matrix from a catalog the server sends.

**Tech Stack:** CakePHP 5.4 / PHP 8.4 (`/home/inigo/code/flylogs`), MariaDB, PHPUnit 12; React 19 / Bun / TypeScript (`/home/inigo/code/neo`); GitBook markdown (`/home/inigo/code/docs`).

**Spec:** `docs/superpowers/specs/2026-12-08-company-permissions-and-student-scope-design.md`. This plan covers step 2 of its "Order of work" (the framework). Steps 3 to 7 each get their own plan once this one has landed, so they can cite the real names.

## Global Constraints

- The three flight permissions (`Flight.create`, `Flight.confirm`, `Flight.edit`) behave exactly as today: user types 1, 100 and 105 always pass; for the others a missing row means denied.
- `GET /companies/permissions.json` keeps its flat map, including integer `1` values for user types below 110. Additive changes only.
- The existing settings fields `CompanyPermissionFlightCreate`, `CompanyPermissionFlightConfirm` and `CompanyPermissionFlightEdit` keep working for reads and writes (installed native apps send them).
- A save touches only the cells it sends. Never `legacyDeleteAll` followed by re-creating rows.
- An unknown key or a failed read gives `false` for every user type above 105.
- Migrations: `migrations/YYYY-MM-DD-<topic>.sql` plus a same-named `.md`, idempotent, add-only. Read `flylogs/migrations/README.md` first. After a schema change run `bin/cake schema_cache clear && bin/cake cache clear_all`.
- Ported controllers are not `declare(strict_types=1)`. No PHP short tags. New files under `src/Lib/Permission/` may be strict.
- NEO: every new string in all seven locales (`en,de,es,fr,it,pl,pt`); `localeParity.test.ts` must pass.
- flylogs and neo: do not commit or push unless the user asks. Other sessions have uncommitted work in both trees: never `git checkout`, `git stash` or `git reset`. Each task ends by listing its own changed paths with `git status --short -- <paths>`.
- flylogs tests run as `vendor/bin/phpunit <file>` (no Docker). NEO checks run as `bun run check`.
- Screenshots and demo data only in the Flylogs company (`5eb83b98-16a8-4e19-aa62-603bb22030ad`) or a demo company.

## Review Focus

1. An installed app posts the old `CompanyPermissionFlight*` fields with only some user types. The user types it did not send must keep their rows. Pinned in Task 4 (`testCellsNotSentAreNotInThePlan`).
2. A company with no permission rows at all. Flight permissions must answer `false` above 105, with no error. Pinned in Task 1 (`testNoRowsDeniesFlightKeysAbove105`).
3. A posted cell with an unknown key, a user type that is not configurable, or a non-scalar value. The whole save is refused and nothing is written. Pinned in Task 4 (`testUnknownKeyIsRefused`, `testNonConfigurableGroupIsRefused`, `testNonScalarValueIsRefused`).
4. Reading the rows fails (database error). User types above 105 are denied, 1 to 105 still pass, and the request does not throw. Pinned in Task 3 (`testFailedLoadDeniesAbove105`).
5. The same cell saved twice, or by two administrators at once. One row remains and one change record per real change. Pinned in Task 4 (`testUnchangedCellProducesNoChangeRecord`) and by the unique key in Task 2.

---

## File structure

flylogs:
- Create `src/Lib/Permission/CompanyPermissionRegistry.php`: the list of permissions. Pure.
- Create `src/Lib/Permission/PermissionSet.php`: one company's answers. Pure.
- Create `src/Lib/Permission/PermissionSavePlan.php`: validates posted cells and works out upserts and change records. Pure.
- Create `src/Lib/Permission/CompanyPermissions.php`: request-scoped façade, memo per company.
- Modify `src/Model/Table/CompanyPermissionsTable.php`: `rowsForCompany()`, `saveCells()`, `checkAccess()` rerouted.
- Modify `src/Controller/AppController.php`: set the current company in `beforeFilter()`.
- Modify `src/Controller/CompaniesController.php`: `permissions()`, `manager_settings()` save and load.
- Create `migrations/2026-12-08-company-permissions-framework.sql` and `.md`.
- Tests under `tests/TestCase/Lib/Permission/` and `tests/TestCase/Guard/`.

neo:
- Create `src/web/lib/companyPermissions.ts` and `.test.ts`: types, parsing, form encoding. Pure.
- Modify `src/web/context/CompanyPermissionsContext.tsx`: general `can(key)`.
- Modify `src/web/pages/manager/companies/SettingsPage.tsx`: new Permissions tab; flight grids leave the Flights tab.
- Modify `src/web/i18n/locales/{en,de,es,fr,it,pl,pt}.json`.

docs:
- Modify `API/company.md`, the company settings reference page, `whats-new/`, `SUMMARY.md`.

---

### Task 1: Registry and PermissionSet

**Files:**
- Create: `flylogs/src/Lib/Permission/CompanyPermissionRegistry.php`
- Create: `flylogs/src/Lib/Permission/PermissionSet.php`
- Test: `flylogs/tests/TestCase/Lib/Permission/PermissionSetTest.php`

**Interfaces:**
- Produces:
  - `CompanyPermissionRegistry::ALWAYS_ALLOWED_MAX = 105`
  - `CompanyPermissionRegistry::entries(): array` returning `array<string, array{area: string, default: int[], configurable: int[]}>`
  - `new PermissionSet(array $rows, ?array $entries = null, bool $failed = false)` where `$rows` is `array<string, array<int, bool>>` (key, then user type) and `$entries` defaults to `CompanyPermissionRegistry::entries()`
  - `PermissionSet::allows(int $groupId, string $key): bool`
  - `PermissionSet::flagsFor(int $groupId, array $exceptKeys = []): array` returning `array<string, bool>` for every registry key not in `$exceptKeys`
  - `PermissionSet::matrix(): array` returning `array<string, array<int, bool>>`: for every key, the effective value of each configurable user type
  - `PermissionSet::catalog(): array` returning `list<array{key: string, area: string, configurable: int[], default: int[]}>`

Registry content for this plan, exactly:

| Key | area | default | configurable |
|---|---|---|---|
| `Flight.create` | `flights` | `[]` | `[110,120,130,135,140,145,150,170,175,180,190,200,240,245,250,300]` |
| `Flight.confirm` | `flights` | `[]` | same |
| `Flight.edit` | `flights` | `[]` | same |

An empty default is what makes "missing row means denied" hold for the flight keys.

- [ ] **Step 1: Write the failing tests**

```php
private const ENTRIES = [
    'Flight.edit' => ['area' => 'flights', 'default' => [], 'configurable' => [130, 150, 170]],
    'Demo.open'   => ['area' => 'demo', 'default' => [110, 150], 'configurable' => [110, 150, 170]],
];

public function testBypassTypesAlwaysPass(): void
{
    $set = new PermissionSet(['Demo.open' => [100 => false]], self::ENTRIES);
    foreach ([1, 100, 105] as $g) {
        $this->assertTrue($set->allows($g, 'Demo.open'));
        $this->assertTrue($set->allows($g, 'Flight.edit'));
        $this->assertTrue($set->allows($g, 'Nope.unknown'));
    }
}

public function testRowWinsOverDefault(): void
{
    $set = new PermissionSet(['Demo.open' => [110 => false, 170 => true]], self::ENTRIES);
    $this->assertFalse($set->allows(110, 'Demo.open'));
    $this->assertTrue($set->allows(170, 'Demo.open'));
    $this->assertTrue($set->allows(150, 'Demo.open'));   // no row: default
    $this->assertFalse($set->allows(190, 'Demo.open'));  // no row, not in default
}

public function testNoRowsDeniesFlightKeysAbove105(): void
{
    $set = new PermissionSet([]);   // real registry
    foreach (['Flight.create', 'Flight.confirm', 'Flight.edit'] as $key) {
        $this->assertFalse($set->allows(110, $key));
        $this->assertFalse($set->allows(150, $key));
        $this->assertTrue($set->allows(105, $key));
    }
}

public function testUnknownKeyIsDeniedAbove105(): void
{
    $this->assertFalse((new PermissionSet([], self::ENTRIES))->allows(110, 'Nope.unknown'));
}

public function testFailedSetDeniesAbove105EvenWithDefaults(): void
{
    $set = new PermissionSet([], self::ENTRIES, true);
    $this->assertFalse($set->allows(150, 'Demo.open'));
    $this->assertTrue($set->allows(100, 'Demo.open'));
}

public function testFlagsForListsEveryKeyExceptTheExcluded(): void
{
    $set = new PermissionSet(['Flight.edit' => [150 => true]], self::ENTRIES);
    $this->assertSame(['Demo.open' => true], $set->flagsFor(150, ['Flight.edit']));
    $this->assertSame(['Flight.edit' => true, 'Demo.open' => true], $set->flagsFor(150));
}

public function testMatrixHoldsEffectiveValuesOfConfigurableTypesOnly(): void
{
    $set = new PermissionSet(['Demo.open' => [170 => true]], self::ENTRIES);
    $this->assertSame([110 => true, 150 => true, 170 => true], $set->matrix()['Demo.open']);
    $this->assertSame([130 => false, 150 => false, 170 => false], $set->matrix()['Flight.edit']);
}

public function testCatalogShape(): void
{
    $this->assertSame(
        ['key' => 'Demo.open', 'area' => 'demo', 'configurable' => [110, 150, 170], 'default' => [110, 150]],
        (new PermissionSet([], self::ENTRIES))->catalog()[1]
    );
}

public function testRealRegistryKeysFitTheColumnAndHaveTheThreeFlightKeys(): void
{
    $entries = CompanyPermissionRegistry::entries();
    $this->assertSame(['Flight.create', 'Flight.confirm', 'Flight.edit'], array_slice(array_keys($entries), 0, 3));
    foreach ($entries as $key => $e) {
        $this->assertLessThanOrEqual(64, strlen($key));
        $this->assertSame([], array_filter($e['configurable'], fn ($g) => $g <= 105));
    }
}
```

- [ ] **Step 2: Run to verify they fail**

Run: `cd /home/inigo/code/flylogs && vendor/bin/phpunit tests/TestCase/Lib/Permission/PermissionSetTest.php`
Expected: FAIL, class `App\Lib\Permission\PermissionSet` not found.

- [ ] **Step 3: Implement both classes** with the signatures above. Rows hold booleans; cast on the way in.

- [ ] **Step 4: Run to verify they pass**

Run: same command. Expected: `OK (9 tests, ...)`.

- [ ] **Step 5: List changed paths**

Run: `git status --short -- src/Lib/Permission tests/TestCase/Lib/Permission`

---

### Task 2: Storage migration

**Files:**
- Create: `flylogs/migrations/2026-12-08-company-permissions-framework.sql`
- Create: `flylogs/migrations/2026-12-08-company-permissions-framework.md`

**Interfaces:**
- Produces: unique key `uniq_company_group_action (company_id, user_group_id, action)` on `company_permissions`; `company_permissions.action` as `varchar(64)`; table `company_permission_changes (id int unsigned auto_increment primary key, company_id char(36) not null, user_id int unsigned not null, user_group_id int unsigned not null, action varchar(64) not null, old_allowed tinyint(1) null, new_allowed tinyint(1) not null, created int not null, key company_created (company_id, created))`, same engine, charset and collation as `company_permissions` (`utf8mb4_general_ci`).

- [ ] **Step 1: Write the SQL**, four statements in this order, each able to run twice:

```sql
DELETE p FROM company_permissions p
  JOIN company_permissions k
    ON k.company_id = p.company_id AND k.user_group_id = p.user_group_id AND k.action = p.action AND k.id > p.id;

ALTER TABLE company_permissions MODIFY `action` varchar(64) NOT NULL DEFAULT '';

ALTER TABLE company_permissions ADD UNIQUE INDEX IF NOT EXISTS uniq_company_group_action (company_id, user_group_id, action);

CREATE TABLE IF NOT EXISTS company_permission_changes ( ... );
```

The DELETE keeps the newest row of each duplicate group (the last save). The local database has 365 duplicate rows and none that disagree on `allowed`.

- [ ] **Step 2: Write the `.md`**: what and why, plus these check queries:

```sql
-- before: duplicates that disagree (expected 0; if not, the newest row wins)
SELECT COUNT(*) FROM (SELECT 1 FROM company_permissions GROUP BY company_id, user_group_id, action HAVING COUNT(DISTINCT allowed) > 1) x;
-- after: no duplicates
SELECT COUNT(*) FROM (SELECT 1 FROM company_permissions GROUP BY company_id, user_group_id, action HAVING COUNT(*) > 1) x;
SHOW CREATE TABLE company_permissions;
SHOW CREATE TABLE company_permission_changes;
```

Add a line that nodes still on the previous release keep working during the deploy: their delete-then-create save never inserts two rows for one cell.

- [ ] **Step 3: Dry-run, apply locally, clear caches**

Run: `cd /home/inigo/code/flylogs && bin/cake db_migrate --dry-run --acl` (expected: lists the new file as pending), then `bin/cake db_migrate --acl`, then `bin/cake schema_cache clear && bin/cake cache clear_all`.

- [ ] **Step 4: Verify**

Run the two "after" queries. Expected: `0`, and both `SHOW CREATE TABLE` outputs show the key, the `varchar(64)` column and the new table. Run `vendor/bin/phpunit tests/TestCase/Guard/UpdateScriptMigrationsGuardTest.php`. Expected: OK.

- [ ] **Step 5: List changed paths**

Run: `git status --short -- migrations/2026-12-08-company-permissions-framework.sql migrations/2026-12-08-company-permissions-framework.md`

---

### Task 3: Façade, loader and the request hook

**Files:**
- Create: `flylogs/src/Lib/Permission/CompanyPermissions.php`
- Modify: `flylogs/src/Model/Table/CompanyPermissionsTable.php` (`checkAccess()` near line 124; add `rowsForCompany()`)
- Modify: `flylogs/src/Controller/AppController.php` (`beforeFilter()`, after line 300)
- Test: `flylogs/tests/TestCase/Lib/Permission/CompanyPermissionsTest.php`
- Test: `flylogs/tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php`

**Interfaces:**
- Consumes: `PermissionSet` (Task 1).
- Produces:
  - `CompanyPermissionsTable::rowsForCompany(string $companyId): array` returning `array<string, array<int, bool>>`
  - `CompanyPermissions::setCurrentCompany(?string $companyId): void`
  - `CompanyPermissions::forCompany(string $companyId): PermissionSet` (memo per company for the life of the process; a load that throws is logged with `LegacyLog` and memoised as a failed set)
  - `CompanyPermissions::groupCan(int $groupId, string $key): bool` (current company; with none set, an empty `PermissionSet`, that is registry defaults)
  - `CompanyPermissions::userCan(array $user, string $key): bool` (`false` when `$user['active']` is set and falsy; uses `$user['company_id']` when present, else the current company)
  - `CompanyPermissions::setLoader(?callable $loader): void` (test seam: `fn (string $companyId): array`), `CompanyPermissions::reset(): void`
  - `CompanyPermissions::forget(string $companyId): void` (drops one memo; Task 4 calls it after a save)

- [ ] **Step 1: Write the failing tests**

```php
protected function setUp(): void { CompanyPermissions::reset(); }
protected function tearDown(): void { CompanyPermissions::reset(); }

public function testLoadsOncePerCompany(): void
{
    $calls = 0;
    CompanyPermissions::setLoader(function (string $id) use (&$calls) { $calls++; return ['Flight.edit' => [150 => true]]; });
    $this->assertTrue(CompanyPermissions::forCompany('c1')->allows(150, 'Flight.edit'));
    $this->assertFalse(CompanyPermissions::forCompany('c1')->allows(170, 'Flight.edit'));
    $this->assertSame(1, $calls);
}

public function testGroupCanUsesTheCurrentCompany(): void
{
    CompanyPermissions::setLoader(fn (string $id) => $id === 'c1' ? ['Flight.edit' => [150 => true]] : []);
    CompanyPermissions::setCurrentCompany('c1');
    $this->assertTrue(CompanyPermissions::groupCan(150, 'Flight.edit'));
    CompanyPermissions::setCurrentCompany('c2');
    $this->assertFalse(CompanyPermissions::groupCan(150, 'Flight.edit'));
}

public function testNoCurrentCompanyFallsBackToRegistryDefaults(): void
{
    CompanyPermissions::setLoader(fn () => throw new \LogicException('must not load'));
    $this->assertFalse(CompanyPermissions::groupCan(150, 'Flight.edit'));
    $this->assertTrue(CompanyPermissions::groupCan(100, 'Flight.edit'));
}

public function testFailedLoadDeniesAbove105(): void
{
    CompanyPermissions::setLoader(fn () => throw new \RuntimeException('db down'));
    CompanyPermissions::setCurrentCompany('c1');
    $this->assertFalse(CompanyPermissions::groupCan(150, 'Flight.edit'));
    $this->assertTrue(CompanyPermissions::groupCan(105, 'Flight.edit'));
}

public function testUserCanRefusesInactiveUsersAndPrefersTheUsersCompany(): void
{
    CompanyPermissions::setLoader(fn (string $id) => $id === 'c1' ? ['Flight.edit' => [150 => true]] : []);
    CompanyPermissions::setCurrentCompany('c2');
    $this->assertTrue(CompanyPermissions::userCan(['user_group_id' => 150, 'company_id' => 'c1', 'active' => 1], 'Flight.edit'));
    $this->assertFalse(CompanyPermissions::userCan(['user_group_id' => 150, 'company_id' => 'c1', 'active' => 0], 'Flight.edit'));
    $this->assertFalse(CompanyPermissions::userCan(['user_group_id' => 150], 'Flight.edit'));
}

public function testForgetDropsOneMemo(): void
{
    $rows = ['Flight.edit' => [150 => false]];
    CompanyPermissions::setLoader(function () use (&$rows) { return $rows; });
    $this->assertFalse(CompanyPermissions::forCompany('c1')->allows(150, 'Flight.edit'));
    $rows = ['Flight.edit' => [150 => true]];
    CompanyPermissions::forget('c1');
    $this->assertTrue(CompanyPermissions::forCompany('c1')->allows(150, 'Flight.edit'));
}
```

Guard test (reads source, in the style of `tests/TestCase/Guard/MaintenanceViewCompanyScopeGuardTest.php`):

```php
public function testBeforeFilterSetsTheCurrentCompanyAfterLoadingTheUser(): void
{
    $body = /* body of AppController::beforeFilter() */;
    $user = strpos($body, "\$this->params['User'] = \$this->grabUserPreferences();");
    $set  = strpos($body, 'CompanyPermissions::setCurrentCompany(');
    $this->assertNotFalse($user);
    $this->assertNotFalse($set);
    $this->assertLessThan($set, $user);
}

public function testCheckAccessAnswersFromThePermissionSet(): void
{
    $body = /* body of CompanyPermissionsTable::checkAccess() */;
    $this->assertStringContainsString('CompanyPermissions::forCompany(', $body);
    $this->assertStringNotContainsString('legacyFind(', $body);
}
```

- [ ] **Step 2: Run to verify they fail**

Run: `vendor/bin/phpunit tests/TestCase/Lib/Permission/CompanyPermissionsTest.php tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php`
Expected: FAIL, class not found.

- [ ] **Step 3: Implement**

- `rowsForCompany()`: one query on `company_id`, fields `action, user_group_id, allowed`, grouped into the nested array. No association loading.
- `checkAccess($companyId, $groupId, $active, $action)`: keep the signature and the `!$active` early `false`; answer with `CompanyPermissions::forCompany($companyId)->allows((int)$groupId, $action)`.
- `AppController::beforeFilter()`: `CompanyPermissions::setCurrentCompany(...)` with the company id of `$this->params['User']`, or `null` when there is no user.
- The default loader calls `LegacyModels::get('CompanyPermission')->rowsForCompany()`.

- [ ] **Step 4: Run to verify they pass**, then the flight guards that read this code:

Run: `vendor/bin/phpunit tests/TestCase/Lib/Permission tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php tests/TestCase/Guard/FlightAuthorizationWiringGuardTest.php tests/TestCase/Guard/FlightEditGateGuardTest.php tests/TestCase/Lib/Flight/FlightEditPolicyTest.php`
Expected: all OK.

- [ ] **Step 5: Check one real company against the old logic**

Write a scratch script (outside the repo) that, for one company of the local database and user types `100, 110, 130, 150, 170, 190`, compares `checkAccess()` with a direct `SELECT allowed FROM company_permissions WHERE company_id=? AND user_group_id=? AND action=?` for the three flight keys. Expected: every pair equal (with types up to 105 always `true`).

- [ ] **Step 6: List changed paths**

Run: `git status --short -- src/Lib/Permission src/Model/Table/CompanyPermissionsTable.php src/Controller/AppController.php tests/TestCase/Lib/Permission tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php`

---

### Task 4: Saving cells

**Files:**
- Create: `flylogs/src/Lib/Permission/PermissionSavePlan.php`
- Modify: `flylogs/src/Model/Table/CompanyPermissionsTable.php` (add `saveCells()`)
- Modify: `flylogs/src/Controller/CompaniesController.php` (`manager_settings()` save block, lines 982-1030)
- Test: `flylogs/tests/TestCase/Lib/Permission/PermissionSavePlanTest.php`
- Test: `flylogs/tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php` (add cases)

**Interfaces:**
- Consumes: `PermissionSet`, `CompanyPermissions::forget()`, table `company_permission_changes` (Task 2).
- Produces:
  - `PermissionSavePlan::build(array $currentRows, array $cells, ?array $entries = null, bool $strict = true): array` returning `array{upserts: list<array{action: string, user_group_id: int, allowed: bool}>, changes: list<array{action: string, user_group_id: int, old_allowed: ?bool, new_allowed: bool}>}`. `$cells` is `array<string, array<int|string, mixed>>`. With `$strict`, an unknown key, a user type that is not configurable for the key, or a non-scalar value throws `\InvalidArgumentException`. Without `$strict`, such cells are skipped. Accepted values: `true`, `false`, `1`, `0`, `"1"`, `"0"`.
  - `PermissionSavePlan::fromLegacyFields(array $data): array` mapping `CompanyPermissionFlightCreate`, `...Confirm`, `...Edit` to cells under `Flight.create`, `Flight.confirm`, `Flight.edit`; absent fields give no cells.
  - `CompanyPermissionsTable::saveCells(string $companyId, int $userId, array $plan): bool` running the plan in one transaction: `INSERT ... ON DUPLICATE KEY UPDATE allowed = VALUES(allowed), modified = VALUES(modified)` per upsert, one `company_permission_changes` row per change, then `CompanyPermissions::forget($companyId)`.
  - Settings POST accepts `data[CompanyPermission][<key>][<user type>]` (strict) next to the three legacy fields (not strict).

Every accepted cell is upserted. A change is recorded only when the new value differs from the effective value before the save: the row's value, or the registry default when there was no row. `old_allowed` is `null` when there was no row.

- [ ] **Step 1: Write the failing tests**

```php
private const ENTRIES = [
    'Flight.edit' => ['area' => 'flights', 'default' => [], 'configurable' => [130, 150, 170]],
    'Demo.open'   => ['area' => 'demo', 'default' => [150], 'configurable' => [150, 170]],
];

public function testCellsNotSentAreNotInThePlan(): void
{
    $plan = PermissionSavePlan::build(
        ['Flight.edit' => [130 => true, 150 => true, 170 => true]],
        ['Flight.edit' => [150 => '0']],
        self::ENTRIES
    );
    $this->assertSame([['action' => 'Flight.edit', 'user_group_id' => 150, 'allowed' => false]], $plan['upserts']);
    $this->assertSame([['action' => 'Flight.edit', 'user_group_id' => 150, 'old_allowed' => true, 'new_allowed' => false]], $plan['changes']);
}

public function testUnchangedCellProducesNoChangeRecord(): void
{
    $plan = PermissionSavePlan::build(['Flight.edit' => [150 => true]], ['Flight.edit' => [150 => '1']], self::ENTRIES);
    $this->assertCount(1, $plan['upserts']);
    $this->assertSame([], $plan['changes']);
}

public function testFirstSaveEqualToTheDefaultRecordsNoChange(): void
{
    $plan = PermissionSavePlan::build([], ['Demo.open' => [150 => '1', 170 => '0'], 'Flight.edit' => [130 => '0']], self::ENTRIES);
    $this->assertCount(3, $plan['upserts']);
    $this->assertSame([], $plan['changes']);
}

public function testFirstSaveAgainstTheDefaultRecordsTheChange(): void
{
    $plan = PermissionSavePlan::build([], ['Demo.open' => [150 => '0']], self::ENTRIES);
    $this->assertSame([['action' => 'Demo.open', 'user_group_id' => 150, 'old_allowed' => null, 'new_allowed' => false]], $plan['changes']);
}

public function testUnknownKeyIsRefused(): void
{
    $this->expectException(\InvalidArgumentException::class);
    PermissionSavePlan::build([], ['Nope.unknown' => [150 => '1']], self::ENTRIES);
}

public function testNonConfigurableGroupIsRefused(): void
{
    $this->expectException(\InvalidArgumentException::class);
    PermissionSavePlan::build([], ['Flight.edit' => [100 => '1']], self::ENTRIES);
}

public function testNonScalarValueIsRefused(): void
{
    $this->expectException(\InvalidArgumentException::class);
    PermissionSavePlan::build([], ['Flight.edit' => [150 => ['1']]], self::ENTRIES);
}

public function testNonNumericGroupIsRefused(): void
{
    $this->expectException(\InvalidArgumentException::class);
    PermissionSavePlan::build([], ['Flight.edit' => ['abc' => '1']], self::ENTRIES);
}

public function testLenientModeSkipsWhatStrictRefuses(): void
{
    $plan = PermissionSavePlan::build([], ['Flight.edit' => [100 => '1', 150 => '1'], 'Nope.unknown' => [150 => '1']], self::ENTRIES, false);
    $this->assertSame([['action' => 'Flight.edit', 'user_group_id' => 150, 'allowed' => true]], $plan['upserts']);
}

public function testLegacyFieldsMapToFlightKeys(): void
{
    $this->assertSame(
        ['Flight.create' => [130 => '1'], 'Flight.edit' => [150 => '0']],
        PermissionSavePlan::fromLegacyFields(['CompanyPermissionFlightCreate' => [130 => '1'], 'CompanyPermissionFlightEdit' => [150 => '0'], 'Other' => 1])
    );
}
```

Guard cases:

```php
public function testSettingsSaveNeverDeletesPermissionRows(): void
{
    $body = /* body of CompaniesController::manager_settings() */;
    $this->assertSame(0, preg_match("/legacyAssoc\('CompanyPermission'\)->legacyDeleteAll/", $body));
    $this->assertStringContainsString('PermissionSavePlan::build(', $body);
    $this->assertStringContainsString('->saveCells(', $body);
}

public function testSaveCellsUpsertsInsideATransaction(): void
{
    $body = /* body of CompanyPermissionsTable::saveCells() */;
    $this->assertStringContainsString('ON DUPLICATE KEY UPDATE', $body);
    $this->assertStringContainsString('transactional(', $body);
    $this->assertStringContainsString('company_permission_changes', $body);
    $this->assertStringContainsString('CompanyPermissions::forget(', $body);
}
```

- [ ] **Step 2: Run to verify they fail**

Run: `vendor/bin/phpunit tests/TestCase/Lib/Permission/PermissionSavePlanTest.php tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php`
Expected: FAIL, class not found; the two new guard cases fail.

- [ ] **Step 3: Implement**

- In `manager_settings()`, replace the three delete-and-recreate blocks. First validate `$this->data['CompanyPermission']`, when present, with a strict `build()`; an `\InvalidArgumentException` becomes a `BadRequestException`. This validation sits above the first save in the action, so a refused request writes nothing on the page. Then merge the cells: start from `PermissionSavePlan::fromLegacyFields($this->data)` and let the cells of `CompanyPermission` replace the same cells. Build the final plan once from the merged cells, not strict, and pass it to `saveCells()`. With no permission field in the request, do nothing.
- `saveCells()` binds every value; no string interpolation of posted data. `modified` and `created` are `time()`.

- [ ] **Step 4: Run to verify they pass**

Run: `vendor/bin/phpunit tests/TestCase/Lib/Permission tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php tests/TestCase/Guard/CompanyPreferencesSaveGuardTest.php`
Expected: all OK.

- [ ] **Step 5: List changed paths**

Run: `git status --short -- src/Lib/Permission src/Model/Table/CompanyPermissionsTable.php src/Controller/CompaniesController.php tests/TestCase`

---

### Task 5: Read side of the API

**Files:**
- Modify: `flylogs/src/Controller/CompaniesController.php` (`permissions()` lines 249-279; `manager_settings()` load, lines 1124-1155)
- Modify: `docs/API/company.md` (permissions section near lines 384-410; settings payload near 213-236)
- Test: `flylogs/tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php` (add cases)

**Interfaces:**
- Consumes: `CompanyPermissions::forCompany()`, `PermissionSet::flagsFor()`, `matrix()`, `catalog()`.
- Produces:
  - `GET /companies/permissions.json`: the existing output for the three flight keys, unchanged, merged with `flagsFor($groupId, ['Flight.create','Flight.confirm','Flight.edit'])`. With an `{action}` argument naming a non-flight key, only that key.
  - `GET /manager/companies/settings.json` gains `CompanyPermissionCatalog` (the `catalog()` list) and `CompanyPermissionMatrix` (the `matrix()` map; user types as object keys). The three `CompanyPermissionFlight*` fields stay.

- [ ] **Step 1: Capture the baseline**

From the logged-in browser page, with `fetch(location.origin + '/api/...')`, save the bodies of `GET /companies/permissions.json` and `GET /manager/companies/settings.json` for one user of type 100 and one of type 150 in the Flylogs company, into the session scratch directory.

- [ ] **Step 2: Write the failing guard cases**

```php
public function testPermissionsEndpointKeepsTheFlightBranchAndAddsRegistryFlags(): void
{
    $body = /* body of CompaniesController::permissions() */;
    $this->assertStringContainsString("\$this->params['User']['user_group_id'] < 110", $body);
    $this->assertStringContainsString("->flagsFor(", $body);
    $this->assertStringContainsString("'Flight.create', 'Flight.confirm', 'Flight.edit'", $body);
}

public function testSettingsLoadSendsCatalogAndMatrix(): void
{
    $body = /* body of CompaniesController::manager_settings() */;
    $this->assertStringContainsString("'CompanyPermissionCatalog'", $body);
    $this->assertStringContainsString("'CompanyPermissionMatrix'", $body);
    $this->assertStringContainsString("'CompanyPermissionFlightCreate'", $body);
}
```

- [ ] **Step 3: Run to verify they fail**

Run: `vendor/bin/phpunit tests/TestCase/Guard/CompanyPermissionsWiringGuardTest.php`. Expected: the two new cases fail.

- [ ] **Step 4: Implement** both changes. Do not touch the `< 110` branch or the row-based branch for the flight keys.

- [ ] **Step 5: Run to verify they pass**, then capture the four bodies again and diff them against the baseline.

Expected: `permissions.json` byte-identical for both users; `settings.json` identical except for the two new fields.

- [ ] **Step 6: Update `docs/API/company.md`**: the two new settings fields with an example, the new `data[CompanyPermission][<key>][<user type>]` save field, and that the legacy fields stay supported.

- [ ] **Step 7: List changed paths** in both repos.

---

### Task 6: NEO permission library and context

**Files:**
- Create: `neo/src/web/lib/companyPermissions.ts`
- Test: `neo/src/web/lib/companyPermissions.test.ts`
- Modify: `neo/src/web/context/CompanyPermissionsContext.tsx`

**Interfaces:**
- Produces:
  - `type PermissionCatalogEntry = { key: string; area: string; configurable: number[]; default: number[] }`
  - `type PermissionMatrix = Record<string, Record<string, boolean>>`
  - `FLIGHT_PERMISSION_KEYS = ["Flight.create", "Flight.confirm", "Flight.edit"] as const`
  - `parsePermissionFlags(data: Record<string, unknown>): Record<string, boolean>` (only the literal `true` counts, as today)
  - `parseCatalog(raw: unknown): PermissionCatalogEntry[]` (drops malformed entries; numbers may arrive as strings)
  - `parseMatrix(raw: unknown): PermissionMatrix`
  - `appendMatrixToBody(body: URLSearchParams, matrix: PermissionMatrix, catalog: PermissionCatalogEntry[], visibleGroupIds: string[]): void` appending `data[CompanyPermission][<key>][<gid>]` as `"1"` or `"0"` for every catalog key and every user type that is both configurable and visible
  - `permissionLabelKey(key: string): string` returning `companies.perm_<key with "." replaced by "_">`
  - `areaLabelKey(area: string): string` returning `companies.permArea_<area>`
  - Context: `useCompanyPermission(key: string): { loading: boolean; loaded: boolean; allowed: boolean }`; `useCompanyFlightPermissions()` keeps its exact return shape.

- [ ] **Step 1: Write the failing tests**

```ts
test("only literal true is a granted flag", () => {
  expect(parsePermissionFlags({ "Flight.edit": true, "Flight.create": 1, "Demo.open": "1", x: false }))
    .toEqual({ "Flight.edit": true, "Flight.create": false, "Demo.open": false, x: false });
});

test("catalog parsing coerces numbers and drops bad entries", () => {
  expect(parseCatalog([
    { key: "Flight.edit", area: "flights", configurable: ["130", 150], default: [] },
    { key: 5, area: "x" }, null, "nope",
  ])).toEqual([{ key: "Flight.edit", area: "flights", configurable: [130, 150], default: [] }]);
  expect(parseCatalog(undefined)).toEqual([]);
});

test("matrix parsing keeps booleans per user type", () => {
  expect(parseMatrix({ "Flight.edit": { "130": true, "150": false, "170": 1 } }))
    .toEqual({ "Flight.edit": { "130": true, "150": false, "170": false } });
});

test("body holds one field per configurable and visible cell", () => {
  const body = new URLSearchParams();
  appendMatrixToBody(body,
    { "Flight.edit": { "130": true, "150": false } },
    [{ key: "Flight.edit", area: "flights", configurable: [130, 150, 240], default: [] }],
    ["130", "150", "170"]);
  expect([...body.entries()]).toEqual([
    ["data[CompanyPermission][Flight.edit][130]", "1"],
    ["data[CompanyPermission][Flight.edit][150]", "0"],
  ]);
});

test("label keys", () => {
  expect(permissionLabelKey("Flight.create")).toBe("companies.perm_Flight_create");
  expect(areaLabelKey("flights")).toBe("companies.permArea_flights");
});
```

- [ ] **Step 2: Run to verify they fail**

Run: `cd /home/inigo/code/neo && bun test src/web/lib/companyPermissions.test.ts`. Expected: FAIL, module not found.

- [ ] **Step 3: Implement** the library; in the context, keep one fetch and one state holding the parsed flag map, derive the three flight booleans from it, and add `useCompanyPermission`. On a failed fetch every flag is `false`, as today.

- [ ] **Step 4: Run to verify they pass**

Run: `bun test src/web/lib/companyPermissions.test.ts src/web/lib/flightEditAccess.test.ts && bun run typecheck`. Expected: pass, no type errors.

- [ ] **Step 5: List changed paths**

---

### Task 7: NEO Permissions tab

**Files:**
- Modify: `neo/src/web/pages/manager/companies/SettingsPage.tsx` (state near line 91, load 138-142, save 197-202, tab list near 337, `TabFlights` 465-528, `PermGrid` 3197)
- Modify: `neo/src/web/i18n/locales/{en,de,es,fr,it,pl,pt}.json` (namespace `companies`)

**Interfaces:**
- Consumes: Task 6 library; `CompanyPermissionCatalog` and `CompanyPermissionMatrix` from the settings payload (Task 5).

Decisions:
- New tab key `permissions`, label `companies.permissionsTab`, icon `fa-user-shield`, placed after the Flights tab in the same tab group.
- State: `catalog: PermissionCatalogEntry[]` and `matrix: PermissionMatrix`, replacing `perms`.
- Layout: one `Section` per area (title `areaLabelKey(area)`), one block per permission (title `permissionLabelKey(key)`, muted description from the same key plus `_desc`), and under it a `PermGrid` of the user types that are both in the company's user-type list and configurable for the key.
- Save: `appendMatrixToBody(...)` replaces the three `CompanyPermissionFlight*` appends.
- The "flightPermissions" section leaves `TabFlights`.
- New locale keys, with the English text below; the three flight labels reuse the text of `whoCanCreateFlights`, `whoCanConfirmFlights`, `whoCanEditFlights` in each locale:

| Key | English |
|---|---|
| `permissionsTab` | Permissions |
| `permissionsIntro` | Choose what each user type can do. Administrators and Operations Managers always have every permission. |
| `permArea_flights` | Flights |
| `perm_Flight_create` | Who can create flights |
| `perm_Flight_create_desc` | Log a new flight for themselves or others. |
| `perm_Flight_confirm` | Who can confirm flights |
| `perm_Flight_confirm_desc` | Confirm a logged flight so it counts in logbooks and totals. |
| `perm_Flight_edit` | Who can edit flights |
| `perm_Flight_edit_desc` | Change a flight after it has been confirmed. |

- [ ] **Step 1: Add the locale keys** to all seven files.

- [ ] **Step 2: Run the parity test**

Run: `bun test src/web/i18n/localeParity.test.ts`. Expected: pass.

- [ ] **Step 3: Implement the tab** per the decisions above.

- [ ] **Step 4: Check**

Run: `bun run check`. Expected: typecheck and lint clean; the test suite shows no failure that was not there before this task (record the failing test names before starting, from `bun run test`).

- [ ] **Step 5: See it work**, logged in as the local `claude-admin` account in the Flylogs company at `https://192.168.11.4/manager/companies/settings`:

1. The Permissions tab lists the three flight permissions with the same toggles the Flights tab showed.
2. Untick one user type for "Who can edit flights", save, reload: it stays off, and the other user types are unchanged.
3. In the database, `company_permission_changes` holds exactly one new row for that cell, and the cells of user types 110 and 120 for that company are untouched.
4. Tick it again and save: a second change row; `company_permissions` still has one row for the cell.

- [ ] **Step 6: List changed paths**

---

### Task 8: Endpoint guard and documentation

**Files:**
- Modify: `flylogs/tests/fixtures/neo_endpoints.json` (regenerated)
- Modify: the company settings reference page in `docs/company-management/` that describes Settings > Flights; `docs/whats-new/README.md`; a new article in `docs/whats-new/`; `docs/SUMMARY.md`
- Create: screenshots in `docs/.gitbook/assets/`

- [ ] **Step 1: Regenerate and run the endpoint guard**

Run: `cd /home/inigo/code/neo && bun tools/export-api-endpoints.ts && cd ../flylogs && vendor/bin/phpunit tests/TestCase/Guard/NeoEndpointsExistGuardTest.php`. Expected: OK. If the regenerated fixture's diff holds endpoints from another session's work, leave those hunks alone.

- [ ] **Step 2: Run the full flylogs suite**

Run: `vendor/bin/phpunit`. Expected: no failure that was not there before this plan (record the failing names before Task 1).

- [ ] **Step 3: Update the docs**

- Reference page: the flight permissions now live under Company settings > Permissions; say who can open the tab (Company Administrator and Operations Manager) and that it is on every plan. Two screenshots, light theme, Flylogs company: the Permissions tab, and one permission with a user type switched off.
- What's new article "Permissions have their own tab", added at the top of the current month in `whats-new/README.md` in the shape given in that file's header comment, listed in `SUMMARY.md` under "Latest updates", linking to the reference page.
- Before saving each screenshot, check the company name, logo and people's names in it.

- [ ] **Step 4: Build the docs site**

Run: `cd /home/inigo/code/docs/website && npm run build`. Expected: build succeeds.

- [ ] **Step 5: Commit and push `docs` only**, naming the paths of this task. flylogs and neo stay uncommitted until the user asks.
