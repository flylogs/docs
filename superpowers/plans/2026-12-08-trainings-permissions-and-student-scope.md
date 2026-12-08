# Trainings Permissions and Student Scope Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let a company decide, per user type, who approves course revisions, who manages attendance, who manages enrolments and which students an instructor sees, down to their own students and the flight crew groups they instruct.

**Architecture:** Five keys join the permission registry. Three replace numeric checks in existing policies and add a gate to six enrolment actions that have none. Two drive a new `StudentVisibility` value that every training endpoint returning another student's record consults. Flight crew groups gain an instructors link, which feeds that visibility.

**Tech Stack:** CakePHP 5.4 / PHP 8.4 (`/home/inigo/code/flylogs`, Trainings plugin in `plugins/Trainings`), PHPUnit 12; React 19 / Bun / TypeScript (`/home/inigo/code/neo`); GitBook markdown (`/home/inigo/code/docs`).

**Spec:** `docs/superpowers/specs/2026-12-08-company-permissions-and-student-scope-design.md` (step 3 of its "Order of work"; read its "Student scope" and "Flight crew group instructors" sections). Earlier plans, already built: `2026-12-08-company-permissions-framework.md`, `2026-12-08-safety-audit-forms-permissions.md` (same folder).

## Global Constraints

- With no row stored for a company, every answer equals today's, except the changes listed under "Behaviour at defaults".
- User types 1, 100 and 105 always hold every permission. A user type below 1, an unknown key or a failed read is denied.
- Every permission is enforced on the server; NEO hides what is denied.
- An ACL grant is widened only for an action that has a code gate.
- A permission to manage records applies only to records the person may see.
- A person always sees their own training record.
- Recording a training flight stays as today: a student's missions, stage status and pending authorisations are not scoped. Class rosters and the session report stay teacher-based. Company-wide aggregate statistics stay as today.
- A teacher keeps the right to record and sign attendance for their own class inside the existing time window, whatever the matrix says.
- The crew list, pilot profiles, certificate lists and flights are not touched.
- Enrolment administration that today needs a user type up to 135 (prior experience, credit, migration, transfer) keeps that fixed rule.
- Never save linked rows by deleting all and re-creating them; a key absent from a request leaves the links untouched.
- Every endpoint that returns a student's data checks the company of the course and of the student.
- Ported controllers and legacy-style libs are not `declare(strict_types=1)`; keep each file's style. No PHP short tags. A changed course is a "revision", never a "version", in any text.
- Guard tests that pin a replaced literal are updated to pin the new call, never deleted. A test that calls `CompanyPermissions::setLoader()` or `setCurrentCompany()` resets in `setUp()` and `tearDown()`.
- NEO: every new string in all seven locales; `localeParity.test.ts` passes. NEO helpers take an optional `PermissionCheck` and fall back to today's numeric rule while the permission map is unavailable (pattern of `src/web/lib/safety/assurance.ts`).
- flylogs and neo: no commits and no pushes unless the user asks; never `git checkout`, `git stash` or `git reset`. Each task ends by listing its changed paths.
- Migrations: `migrations/YYYY-MM-DD-<topic>.sql` plus `.md`, idempotent, add-only (`-- @db trainings` where the table lives in the trainings datasource); read `flylogs/migrations/README.md`. Locally apply only this plan's files.
- Screenshots and test data only in the Flylogs company; only the existing local admin session; no new accounts; nothing that sends e-mail.

## Behaviour at defaults

1. User types 140 and 145 can call the enrolment edit action today, and 140, 145 and 170 the enrolment status action, through the ACL alone; NEO never offered them the buttons. They are refused.
2. User type 140 gains "unsign a class": the code already allowed it, the ACL did not.
3. A Theory Knowledge Instructor who is also somebody's supervisor, or an instructor of a flight crew group, sees those students in addition to the students of the courses they teach.

## Review Focus

1. A company unticks "see all students" for Flight Instructors. Expected: an instructor lists and opens only supervised students and members of groups they instruct, and gets "not found" for any other enrolment id on every scoped endpoint. Pinned in Task 6 (`testOwnTierOnly`) and Tasks 7–8 (guards per endpoint).
2. A user type holds "manage enrolments" without "see all students". Expected: it can enrol and edit only students in its scope. Pinned in Task 7 (guard: every enrolment action checks visibility after the permission).
3. An instructor is removed from a group, or a supervision ends. Expected: the students disappear from their scope on the next request; nothing is cached across requests. Pinned in Task 6 (loaders are called per request; no static cache).
4. A flight crew group is saved by a client that does not send instructors. Expected: the instructors are untouched. Pinned in Task 5 (`testAbsentKeyLeavesInstructorsUntouched`).
5. An enrolment id of another company is requested on any scoped endpoint. Expected: not found, whatever the caller's permissions. Pinned in Tasks 7–8 (guards: company check precedes the visibility check).

---

### Task 1: Registry keys and `Training.revisions.approve`

**Files:**
- Modify: `flylogs/src/Lib/Permission/CompanyPermissionRegistry.php`, `flylogs/src/Lib/Trainings/TrainingAuthority.php` (`canApprove()` :26-40)
- Modify: `flylogs/plugins/Trainings/src/Controller/ApprovalsController.php` (literal `> 135` near :128 and :190), `TrainingsController.php` (`_versionAction` near :2797)
- Test: `flylogs/tests/TestCase/Lib/Permission/PermissionSetTest.php`, `flylogs/tests/TestCase/Lib/Trainings/TrainingAuthorityTest.php`, a guard `flylogs/tests/TestCase/Guard/TrainingsPermissionsWiringGuardTest.php` (new)

**Interfaces:**
- Produces registry entries, exactly (area `trainings`):

  | Key | default | configurable | always |
  |---|---|---|---|
  | `Training.students.all` | `[110,120,130,135,140,145,150,170]` | `[110,120,130,135,140,145,150,170]` | `[250]` |
  | `Training.students.taught` | `[175]` | `[170,175]` | `[]` |
  | `Training.enrollments.manage` | `[110,120,130,135,150]` | `[110,120,130,135,140,145,150,170]` | `[]` |
  | `Training.attendance.manage` | `[110,120,130,135,140]` | `[110,120,130,135,140,145,150,170,175]` | `[]` |
  | `Training.revisions.approve` | `[110,120,130,135]` | `[110,120,130,135,140,145,150]` | `[]` |

- `TrainingAuthority::canApprove($user, $training)` keeps its signature and answers `Training.revisions.approve` for the user's type (`false` for a missing or invalid type). The three literal `> 135` checks call `TrainingAuthority::canApprove()`.

- [ ] **Step 1: Write the failing tests.** In `PermissionSetTest`: `testRealRegistryHoldsTheTrainingKeysWithTodaysDefaults` asserting `holders()` of each key equals `default` plus `always` from the table, sorted. In `TrainingAuthorityTest` (existing assertions unchanged):

```php
public function testCompanyChoiceMovesRevisionApproval(): void
{
    CompanyPermissions::setLoader(fn () => ['Training.revisions.approve' => [135 => false, 150 => true]]);
    CompanyPermissions::setCurrentCompany('c1');
    $this->assertFalse(TrainingAuthority::canApprove(['id' => 1, 'user_group_id' => 135], []));
    $this->assertTrue(TrainingAuthority::canApprove(['id' => 1, 'user_group_id' => 150], []));
    $this->assertTrue(TrainingAuthority::canApprove(['id' => 1, 'user_group_id' => 100], []));
    $this->assertFalse(TrainingAuthority::canApprove(['id' => 1], []));
}
```

Guard: `ApprovalsController` and `TrainingsController::_versionAction` contain no `> 135`; each decides with `TrainingAuthority::canApprove(`.

- [ ] **Step 2: Run to verify they fail.** `cd /home/inigo/code/flylogs && vendor/bin/phpunit tests/TestCase/Lib/Permission tests/TestCase/Lib/Trainings/TrainingAuthorityTest.php tests/TestCase/Guard/TrainingsPermissionsWiringGuardTest.php`
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass**, plus `vendor/bin/phpunit tests/TestCase/Guard --filter 'Training|Approval|Revision|Stage'`.
- [ ] **Step 5: List changed paths.**

---

### Task 2: `Training.attendance.manage`

**Files:**
- Modify: `flylogs/src/Lib/Trainings/AttendanceSignPolicy.php` (`MANAGER_GROUP_MAX` :19, `canSign()` :66-75), `JustificationPolicy.php` (`MANAGER_GROUP_MAX` :16, `canReview()` :39), `PendingSignatures.php` (:71)
- Modify: `flylogs/plugins/Trainings/src/Controller/OnsiteController.php` (inline `> 140` / `<= 140`: `class` near :193-196, `_attendance` :407-408, `store_attendance` :736-741 and :886, `sign_class` near :1608, `unsign_class` near :2238, `manager_pending_signatures` near :2601)
- Test: `flylogs/tests/TestCase/Lib/Trainings/AttendanceSignPolicyTest.php`, `JustificationPolicyTest.php`; guard `TrainingsPermissionsWiringGuardTest.php`

**Interfaces:**
- Produces: `AttendanceSignPolicy::isManager($group): bool` and `JustificationPolicy::isManager($group): bool`, both answering `Training.attendance.manage` (invalid type `false`); every place in those two classes and in `PendingSignatures` that compared with `MANAGER_GROUP_MAX` uses them. The constants stay declared; nothing decides with them. The inline checks in `OnsiteController` call `AttendanceSignPolicy::isManager()`.

- [ ] **Step 1: Write the failing tests** (existing assertions unchanged). In each policy test: with rows `['Training.attendance.manage' => [140 => false, 150 => true]]`, `isManager(140)` is false, `isManager(150)` true, `isManager(100)` true, `isManager(null)` false; and one existing "manager may always sign" scenario repeated for user type 150 passes while the same for 140 now fails outside the teacher window. Guard: `OnsiteController` has no `> 140` and no `<= 140` left.
- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass:** `vendor/bin/phpunit tests/TestCase/Lib/Trainings tests/TestCase/Guard --filter 'Attendance|Justification|Signature|Onsite|Class|Trainings'`
- [ ] **Step 5: List changed paths.**

---

### Task 3: `Training.enrollments.manage`

**Files:**
- Modify: `flylogs/plugins/Trainings/src/Controller/StudentsController.php` (`manager_enroll` near :1563, `manager_edit` :1463, `manager_finish` :1945, `manager_status` :2015, `manager_reset` :2841, `manager_unroll` :2975), `TrainingsAppController.php` (a shared gate method)
- Test: guard `TrainingsPermissionsWiringGuardTest.php`

**Interfaces:**
- Produces: `TrainingsAppController::_requireEnrollmentManager(): void` throwing `ForbiddenException` unless the caller holds `Training.enrollments.manage`. Each of the six actions calls it before it reads the request or the database. Task 7 adds the visibility check after it.

- [ ] **Step 1: Write the failing guard cases:** each of the six action bodies calls `$this->_requireEnrollmentManager();` before its first `legacyFind(`, `legacySave(` or `$this->data` read; `_requireEnrollmentManager()` contains `'Training.enrollments.manage'` and `throw new ForbiddenException`.
- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.** Do not change the fixed `> 135` refusals inside these actions.
- [ ] **Step 4: Run to verify they pass:** `vendor/bin/phpunit tests/TestCase/Guard --filter 'Training|Enroll|Student'`
- [ ] **Step 5: List changed paths.**

---

### Task 4: Migrations

**Files:**
- Create: `flylogs/migrations/2026-12-08-pilot-group-instructors.sql` and `.md`
- Create (only if needed): `flylogs/migrations/2026-12-08-trainings-permissions-acl.sql` and `.md`

**Interfaces:**
- Produces: table `pilot_group_instructors (id int unsigned auto_increment primary key, pilot_group_id char(36) not null, user_id int unsigned not null, created int not null, unique key uniq_group_user (pilot_group_id, user_id), key user_id (user_id))`, in the datasource, engine, charset and collation of `pilot_groups` (check with `SHOW CREATE TABLE pilot_groups`).

- [ ] **Step 1: Write and apply the table migration** (only this file, locally; run it twice; `bin/cake schema_cache clear && bin/cake cache clear_all`).
- [ ] **Step 2: Measure the ACL.** With `App\Lib\Acl\DbAcl::check()` in a scratch script, print the effective ACL for: the six enrolment actions (user types 110–170), `Onsite/unsign_class`, `Onsite/store_attendance`, `Onsite/sign_class`, `Onsite/manager_pending_signatures` (110–175), `Approvals/manager_decide`, `Approvals/manager_index` and the revision actions reached through `_versionAction` (110–150).
- [ ] **Step 3: Write grants for the denied actions that have a code gate** after Tasks 1–3, in the README's idempotent form. List every denied action left alone.
- [ ] **Step 4: Apply only this file locally**, twice; re-run the script; `vendor/bin/phpunit tests/TestCase/Guard/UpdateScriptMigrationsGuardTest.php`.
- [ ] **Step 5: List changed paths.**

---

### Task 5: Flight crew group instructors (API)

**Files:**
- Create: `flylogs/src/Lib/Pilot/GroupInstructors.php`, `flylogs/src/Model/Table/PilotGroupInstructorsTable.php`
- Modify: `flylogs/src/Model/Table/PilotGroupsTable.php`, `flylogs/src/Controller/PilotGroupsController.php` (`manager_index`, `manager_view`, `manager_add`, `manager_edit`, `manager_delete`), `flylogs/config/legacy_models.php` if the legacy layer needs the model registered
- Test: `flylogs/tests/TestCase/Lib/Pilot/GroupInstructorsTest.php`; guard `flylogs/tests/TestCase/Guard/PilotGroupInstructorsGuardTest.php`

**Interfaces:**
- Produces:
  - `GroupInstructors::MAX_USER_GROUP = 175`.
  - `GroupInstructors::plan(array $current, $posted, array $eligible): ?array` — `$current` and `$eligible` are `int[]` (user ids already linked; active company users with a type up to 175). `$posted` is the raw request value. Returns `null` when `$posted` is `null` (key absent: untouched); otherwise `['add' => int[], 'remove' => int[]]`, sorted, where ids not in `$eligible` are ignored for adding and an empty array or empty string removes everyone.
  - `PilotGroupsTable::instructorIds(string $groupId): int[]`, `PilotGroupsTable::syncInstructors(string $groupId, array $plan): void` (one transaction: bound inserts with `INSERT IGNORE`, bound deletes of the listed ids only), `PilotGroupsTable::groupIdsInstructedBy(int $userId, string $companyId): string[]`, `PilotGroupsTable::memberIdsOfGroups(array $groupIds, string $companyId): int[]` (not deleted users of that company).
  - Request field: `data[Instructor][Instructor][]` on add and edit. Responses of `manager_view` and `manager_index` gain `Instructor`: a list of `{id, name}`.
  - Deleting a group deletes its instructor links.

- [ ] **Step 1: Write the failing tests**

```php
public function testAbsentKeyLeavesInstructorsUntouched(): void
{
    $this->assertNull(GroupInstructors::plan([5, 7], null, [5, 7, 9]));
}

public function testPlanAddsAndRemoves(): void
{
    $this->assertSame(['add' => [9], 'remove' => [5]], GroupInstructors::plan([5, 7], ['7', '9'], [5, 7, 9]));
    $this->assertSame(['add' => [], 'remove' => [5, 7]], GroupInstructors::plan([5, 7], [], [5, 7, 9]));
    $this->assertSame(['add' => [], 'remove' => [5, 7]], GroupInstructors::plan([5, 7], '', [5, 7, 9]));
}

public function testIneligibleAndMalformedIdsAreIgnored(): void
{
    $this->assertSame(['add' => [9], 'remove' => []], GroupInstructors::plan([], ['9', '11', 'abc', ['x'], '9'], [9]));
    $this->assertSame(['add' => [], 'remove' => []], GroupInstructors::plan([5], [5, 12], [5]));
}
```

Guard: `PilotGroupsController` add and edit call `GroupInstructors::plan(` and `->syncInstructors(`; `syncInstructors()` contains `transactional(`, `INSERT IGNORE` and no `deleteAll`; `manager_delete` removes the links; the eligible query filters `company_id`, `active`, not deleted and the user type bound.

- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.** Who may edit groups does not change.
- [ ] **Step 4: Run to verify they pass**, then prove by hand with a scratch script on a group of the Flylogs company: add two instructors, save without the key (unchanged), remove one, delete the test links; show the rows.
- [ ] **Step 5: List changed paths.**

---

### Task 6: `StudentVisibility`

**Files:**
- Create: `flylogs/src/Lib/Trainings/StudentVisibility.php`, `flylogs/src/Lib/Trainings/StudentScope.php`
- Modify: `flylogs/plugins/Trainings/src/Controller/TrainingsAppController.php` (`_studentVisibility()`), `flylogs/plugins/Trainings/src/Model/Table/TrainingsUsersTable.php` (`supervisedStudentIds()`)
- Test: `flylogs/tests/TestCase/Lib/Trainings/StudentVisibilityTest.php`, `StudentScopeTest.php`

**Interfaces:**
- Consumes: `CompanyPermissions::groupCan()`, `TrainingsTable::taughtTrainingIds($userId, $companyId)` (exists), `PilotGroupsTable::groupIdsInstructedBy()` and `memberIdsOfGroups()` (Task 5).
- Produces:
  - `new StudentVisibility(int $viewerId, bool $all, array $taughtTrainingIds, array $ownStudentIds)`; `seesAll(): bool`; `seesEnrollment($studentUserId, $trainingId): bool` (all; or the viewer's own record; or a student in `$ownStudentIds`; or a training in `$taughtTrainingIds`); `seesStudent($studentUserId, array $studentTrainingIds): bool` (same, with "any of the student's trainings is taught"); `enrollmentConditions(string $alias = 'TrainingsUser'): ?array` (`null` when all; else `['OR' => [$alias.'.user_id' => int[] of own students plus the viewer, $alias.'.training_id' => taught ids]]`, omitting an empty list, and never an empty OR: with nothing visible but the viewer it is `[$alias.'.user_id' => [$viewerId]]`); `taughtTrainingIds(): array`. Ids compare as strings.
  - `StudentScope::resolve(array $user, callable $taughtLoader, callable $ownLoader): StudentVisibility` — `$user` has `id`, `user_group_id`. Holds `Training.students.all` → all, no loader called. Otherwise `$ownLoader()` is called, and `$taughtLoader()` only when the user holds `Training.students.taught`.
  - `TrainingsUsersTable::supervisedStudentIds(int $userId, string $companyId): int[]` — students of that company whose `users.supervisor_id` or any `trainings_users.supervisor_id` is the user.
  - `TrainingsAppController::_studentVisibility(): StudentVisibility` — built once per request (an instance property, not static): own students are `supervisedStudentIds()` plus `memberIdsOfGroups(groupIdsInstructedBy())`.

- [ ] **Step 1: Write the failing tests**

```php
public function testAllSeesEverythingAndNeedsNoConditions(): void
{
    $v = new StudentVisibility(5, true, [], []);
    $this->assertTrue($v->seesEnrollment(9, 'T1'));
    $this->assertNull($v->enrollmentConditions());
}

public function testOwnTierOnly(): void
{
    $v = new StudentVisibility(5, false, [], [9, 11]);
    $this->assertTrue($v->seesEnrollment('9', 'T1'));
    $this->assertTrue($v->seesEnrollment(5, 'T1'));       // own record
    $this->assertFalse($v->seesEnrollment(12, 'T1'));
    $this->assertSame(['OR' => ['TrainingsUser.user_id' => [5, 9, 11]]], $v->enrollmentConditions());
}

public function testTaughtTierIsPerCourse(): void
{
    $v = new StudentVisibility(5, false, ['T1'], [9]);
    $this->assertTrue($v->seesEnrollment(12, 'T1'));
    $this->assertFalse($v->seesEnrollment(12, 'T2'));
    $this->assertTrue($v->seesEnrollment(9, 'T2'));       // own student: every enrolment
    $this->assertTrue($v->seesStudent(12, ['T2', 'T1']));
    $this->assertFalse($v->seesStudent(12, ['T2']));
    $this->assertSame(['OR' => ['E.user_id' => [5, 9], 'E.training_id' => ['T1']]], $v->enrollmentConditions('E'));
}

public function testNothingVisibleButSelf(): void
{
    $v = new StudentVisibility(5, false, [], []);
    $this->assertSame(['TrainingsUser.user_id' => [5]], $v->enrollmentConditions());
    $this->assertFalse($v->seesEnrollment('', 'T1'));
    $this->assertFalse($v->seesEnrollment(null, 'T1'));
}
```

`StudentScopeTest`, with `CompanyPermissions::setLoader`: at registry defaults user type 170 resolves to all and calls no loader; 175 calls both loaders and is not all; with rows `['Training.students.all' => [170 => false]]` user type 170 calls only the own loader; with `['Training.students.taught' => [175 => false]]` user type 175 calls only the own loader; a missing user type resolves to "own only, viewer 0" and sees nothing.

- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass.** `vendor/bin/phpunit tests/TestCase/Lib/Trainings`
- [ ] **Step 5: List changed paths.**

---

### Task 7: Scope on the Students list, record and enrolment actions

**Files:**
- Modify: `flylogs/plugins/Trainings/src/Controller/StudentsController.php` (`manager_index` :103, `manager_list` :838, `manager_view` :313, `summary` :4180, the six enrolment actions of Task 3), `TrainingsController.php` (`manager_index` :1596)
- Test: guard `flylogs/tests/TestCase/Guard/StudentScopeWiringGuardTest.php` (new); `flylogs/tests/TestCase/Lib/UserGroup/TheoryInstructorTest.php` (its source assertions follow the new calls)

**Interfaces:**
- Consumes: `_studentVisibility()` (Task 6), `_requireEnrollmentManager()` (Task 3).
- Produces, per action:
  - `manager_list`: the query gains `enrollmentConditions('TrainingsUser')`; the taught-course early return is replaced by it.
  - `manager_view`, `summary`: after the company checks, `NotFoundException` unless `seesEnrollment(student, training)`.
  - `Trainings::manager_index` and `Students::manager_index` (course list): all courses of the company when `seesAll()`; otherwise the courses with at least one visible enrolment, plus `taughtTrainingIds()`. The existing refusal of user types above 170 that are not theory instructors is replaced by "refused when the list would be empty and the caller holds neither scope permission".
  - The six enrolment actions: after `_requireEnrollmentManager()` and the company checks, `NotFoundException` unless the caller sees the enrolment (for `manager_enroll`: unless `seesAll()` or every student being enrolled is visible through `seesStudent()`).
- `_theoryInstructorScope()` stays only where it decides which courses a theory instructor may act on (`OnsiteController` class creation and exam results).

- [ ] **Step 1: Write the failing guard cases:** each listed action calls `$this->_studentVisibility()`; in `manager_view` and `summary` the company condition (`'Training.company_id' => $this->Auth->User('company_id')` or the student company check) comes before `->seesEnrollment(`; `manager_list` contains `->enrollmentConditions(`; in each enrolment action `_requireEnrollmentManager()` comes before `_studentVisibility()`; `StudentsController` no longer calls `_theoryInstructorScope()` in `manager_list`, `manager_view`, `summary`.
- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass:** `vendor/bin/phpunit tests/TestCase/Lib/UserGroup tests/TestCase/Lib/Trainings tests/TestCase/Guard --filter 'Training|Student|Enroll|TheoryInstructor'`
- [ ] **Step 5: Prove it on real data** with a scratch script (current company = one local school company with supervised students; no HTTP): for one flight instructor with supervised students, build the visibility at defaults (all) and with `Training.students.all` denied for 170 through `setLoader`, and run the `manager_list` conditions for one course both ways; report the counts (all enrolments versus supervised only) and that every returned row's student is in the own list.
- [ ] **Step 6: List changed paths.**

---

### Task 8: Scope on the remaining student endpoints

**Files:**
- Modify: `flylogs/src/Lib/Trainings/ReportVisibility.php` (`level()` :49-51), `flylogs/plugins/Trainings/src/Controller/StudentsController.php` (`report` :3502, `subject_report` :3151, `class_report` :3219, `manager_audit` :3314, `_studentStatsGate`), `TrainingsController.php` (`certificate` :798, `manager_certificates` :942, `index` :86 with a `user_id` argument, `manager_audit` :3102), `MissionAuthorizationsController.php` (`manager_index` :88), `QuestionBankController.php` (`manager_enrollment` :887), `OnsiteController.php` (`get_student_evaluation` :2283)
- Test: `flylogs/tests/TestCase/Lib/UserGroup/TheoryInstructorTest.php` (ReportVisibility cases), guard `StudentScopeWiringGuardTest.php`

**Interfaces:**
- `ReportVisibility::level()` takes the caller's visibility of the enrolment as an input in place of its own "staff up to 170" and "theory instructor teaching the course" rules: full detail when the caller sees the enrolment (or is the student, or the enrolment supervisor as today); the masked verification level otherwise, as today.
- Single-record endpoints answer `NotFoundException` when the caller does not see the enrolment or student; list endpoints (`manager_certificates`, `MissionAuthorizations::manager_index`, the two audits, `class_report`) return only visible students. `_studentStatsGate()` uses the visibility in place of its user-type rule.
- `manager_certificates` keeps refusing callers who hold neither scope permission and have no own students.

- [ ] **Step 1: Write the failing tests and guards.** `ReportVisibility`: a visible enrolment gives the full level to user types 170 and 175; a not-visible one gives the masked level to user type 170; the student and the enrolment supervisor keep the full level. Guards: each listed action calls `_studentVisibility()` after its company check.
- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass:** `vendor/bin/phpunit tests/TestCase/Lib tests/TestCase/Guard --filter 'Training|Student|Report|Certificate|Mission|QuestionBank|TheoryInstructor|Tenant'`
- [ ] **Step 5: List changed paths.**

---

### Task 9: NEO — training gates and the Permissions tab

**Files:**
- Create: `neo/src/web/lib/trainings/access.ts` (+ test)
- Modify: `neo/src/web/pages/manager/trainings/StudentsPage.tsx` (:57, :540, :699), `StudentViewPage.tsx` (:280-284), `ManagerTrainingEditPage.tsx` (:172), `ClassesPage.tsx` (:70), `PendingSignaturesPage.tsx` (:21), `neo/src/web/pages/trainings/SessionPage.tsx` (:237, :329-345), `neo/src/web/lib/menu.ts` (training entries near :235-266), `neo/src/web/pages/manager/companies/SettingsPage.tsx` (hide the `trainings` area when the company has no trainings feature), the seven locale files

**Interfaces:**
- Produces, each with an optional `PermissionCheck` and today's rule as fallback:
  - `canManageEnrollments(groupId, can?)` → `Training.enrollments.manage`, fallback `groupId <= 135 || groupId === 150`.
  - `canManageAttendance(groupId, can?)` → `Training.attendance.manage`, fallback `groupId <= 140`.
  - `canApproveRevisions(groupId, can?)` → `Training.revisions.approve`, fallback `groupId <= 135`.
  - `seesAllStudents(groupId, can?)` → `Training.students.all`, fallback `groupId <= 170 || groupId === 250`.
  - `seesTaughtStudents(groupId, can?)` → `Training.students.taught`, fallback `groupId === 175`.
  - All return `false` for a user type below 1.
- The fixed "up to 135" administration controls (`canChangeEnrollment`, `canAdmin`) stay numeric.
- Students page subtitle: the existing theory-instructor text when the viewer does not see all and sees taught; a new text `trainings.studentsOwnOnly` ("Your students (read only)") when the viewer sees neither; "read only" is dropped when the viewer can manage enrolments.
- Locale keys in `companies`, English:

| Key | English |
|---|---|
| `permArea_trainings` | Trainings |
| `perm_Training_students_all` | Who can see all students |
| `perm_Training_students_all_desc` | See every enrolled student. Without it, a person sees their supervised students and the flight crew groups they instruct. |
| `perm_Training_students_taught` | Who can see the students of their courses |
| `perm_Training_students_taught_desc` | See everyone enrolled in the courses they teach. |
| `perm_Training_enrollments_manage` | Who can manage enrolments |
| `perm_Training_enrollments_manage_desc` | Enrol, edit, complete, reset and remove the students they can see. |
| `perm_Training_attendance_manage` | Who can manage attendance |
| `perm_Training_attendance_manage_desc` | Record, sign and reopen attendance of any class. Teachers always sign their own classes. |
| `perm_Training_revisions_approve` | Who can approve course revisions |
| `perm_Training_revisions_approve_desc` | Approve, reject and publish revisions of a course. |

- [ ] **Step 1: Write the failing tests** for the five helpers: fallback values for user types 100, 135, 140, 150, 170, 175, 250 and 0 without a map; the map's answer wins when present; `undefined` from the map falls back.
- [ ] **Step 2: Run to verify they fail.** `cd /home/inigo/code/neo && bun test src/web/lib/trainings`
- [ ] **Step 3: Implement** the helpers, the locale keys and the call sites.
- [ ] **Step 4: Check.** `bun test src/web/lib src/web/i18n/localeParity.test.ts`, `bun run typecheck`, `bun run lint`, `bun run test` (failing names equal the baseline's), build.
- [ ] **Step 5: List changed paths.**

---

### Task 10: NEO — flight crew group instructors

**Files:**
- Modify: `neo/src/web/pages/manager/pilot_groups/PilotGroupsPage.tsx`, `neo/src/web/lib/api.ts` (group types and save), `neo/src/web/lib/exportPilotGroupXlsx.ts` only if it lists group fields, the seven locale files

**Interfaces:**
- Consumes: Task 5's `Instructor` list in group responses and `data[Instructor][Instructor][]` on save.
- Produces: an "Instructors" multi-select in the group form (candidates: the company's staff and crew with a user type up to 175, from the lists the page already loads), sent on every save from this form (an empty selection sends one empty value so the server clears the list); the group list shows instructor names. New locale keys `pilotGroups.instructors` ("Instructors") and `pilotGroups.instructorsHint` ("They see the training records of this group's members.").

- [ ] **Step 1: Add the locale keys;** run the parity test.
- [ ] **Step 2: Implement.**
- [ ] **Step 3: Check.** `bun run typecheck`, `bun run lint`, `bun run test` (baseline names), build.
- [ ] **Step 4: See it work** on the local stack, Flylogs company, existing admin session: create a test group with two members and one instructor; reload: the instructor is shown; remove the instructor; delete the test group; show the `pilot_group_instructors` rows after each step.
- [ ] **Step 5: List changed paths.**

---

### Task 11: End-to-end check, guards and documentation

**Files:**
- Modify: `flylogs/tests/fixtures/neo_endpoints.json` (regenerated)
- Modify: `docs/company-management/company-settings/permissions.md`, `docs/crew-management/flight-instructor-and-chief-pilot.md`, `docs/training-courses/student-management.md`, `docs/company-management/account-types.md`, the flight crew groups page, the attendance and course revision pages that name a fixed user type, `docs/API/trainings.md`, the API page of flight crew groups, `docs/API/company.md`, `docs/whats-new/README.md`, a new article, `docs/SUMMARY.md`; screenshots

- [ ] **Step 1: End to end on the local stack** (Flylogs company; scratch scripts with the current company set; no HTTP as another user): Settings → Permissions shows the Trainings section with five permissions; untick Flight Instructor for "see all students", save; `StudentScope` for a user of type 170 with one supervised student resolves to that student only; tick it back; delete the change rows the test created.
- [ ] **Step 2:** regenerate the endpoint fixture and run `NeoEndpointsExistGuardTest`; full `vendor/bin/phpunit`; NEO `bun run test` (baseline names).
- [ ] **Step 3: Documentation.** The Trainings section of the permissions page with the three tiers explained by example (an instructor who sees all; one who sees the students of their courses; one who sees only their own students and groups); how to assign an instructor to a flight crew group; the Flight Instructor page says what an instructor sees at the starting settings and how a company narrows it, and no longer says instructors see only supervised students' profiles; the three behaviour changes in customer wording with no fault admitted; API pages; What's new article. Screenshots in the Flylogs company only.
- [ ] **Step 4:** docs site build.
- [ ] **Step 5:** one docs commit naming the paths, not pushed. flylogs and neo stay uncommitted.
