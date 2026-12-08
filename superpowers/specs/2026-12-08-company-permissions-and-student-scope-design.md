# Company permissions and student scope (Plan B of task #1428)

Internal design, 2026-12-08. Follows `2026-12-01-positions-catalogue.md`, which holds Plan A (positions) and the first outline of Plan B. This document replaces that outline. Plan A is not part of this work.

## Intent

A customer asked for roles it can define itself: a name, a set of permissions, a scope. Full custom roles would mean replacing about 300 hard-coded user-type checks in the API and about 200 in NEO, so they are not being built. This step delivers the part that changes what people can see and do:

1. A company can tick, per user type, a wider set of permissions than the three flight permissions it has today.
2. A company can narrow which students an instructor sees, down to their own students and the flight crew groups they are assigned to.

It is for company administrators of regulated organisations who must show their authority that access matches their approved organisation.

## Goals

- A per-company permission matrix covering trainings, safety and compliance, schedule, documents and billing.
- Safety management and compliance monitoring become separate permissions, so a company can give one without the other.
- Every permission is enforced on the server. NEO hides what is denied, but hiding is never the only protection.
- A student scope with three tiers, driven by the matrix, applied to every training endpoint that lists students or opens a student's training record. The exact set is under "Student scope".
- An instructor can be assigned to a flight crew group.

## Non-goals

- Positions, custom role names and the role held at signing (Plan A).
- Per-user permissions, permission hierarchies, permissions on API keys.
- The crew list, pilot profiles, certificates lists and flights of a scoped instructor. They stay as today. This includes the mission ratings shown on a flight and the crew audit.
- Recording a training flight. Any instructor who can create a flight for a student today can still pick the student's mission and grade it, whether or not the student is in their scope.
- The administration area: creating users, editing aircraft, managing maintenance.
- Changing how the three existing flight permissions behave, including their thresholds.
- Company-wide aggregate training statistics. They stay as today.

## Anti-goals

- A company sees different behaviour after the deploy without touching a setting, beyond the cases listed under "Behaviour at defaults".
- A permission that only hides a button.
- An ACL grant widened for an action that has no code gate.

## How it works today

- User types are numeric `user_group_id` values, the same for every company. A lower id has more rights.
- Access is decided twice. The shared ACL (`aros_acos`) grants controller actions per user type; almost every type holds the root allow, with per-action denies. On top of that, code compares the user type with a number.
- `company_permissions` stores `Flight.create`, `Flight.confirm` and `Flight.edit` per company and user type. `CompanyPermissionsTable::checkAccess()` passes types 1, 100 and 105 without a row; for the others a missing row means denied. Saving deletes all rows of an action and recreates them.
- `GET /companies/permissions.json` returns a flat map of the caller's own permissions. NEO reads it through `CompanyPermissionsContext`.
- A Flight Instructor (170) gets every enrolment of the company from `Students::manager_list` and `manager_view`. A Theory Knowledge Instructor (175) gets the enrolments of courses they teach, through `_theoryInstructorScope()`; teaching means `training_subjects.teacher_id` or `sessions.teacher_id`.
- Supervision is stored in `users.supervisor_id` (FI Assignments) and `trainings_users.supervisor_id` (per enrolment). No helper returns a person's supervised students.
- `pilot_groups` has members only.

## Approaches

**Permission matrix**

1. *Registry with defaults in code.* Each permission is declared once with its default user types, which are today's behaviour. The table stores what a company saved. No backfill and no change on deploy. **Chosen.**
2. *A row per company, permission and user type*, as the flight permissions work today. 620 companies times every new permission, a backfill for every permission added later, and "missing row means denied" turns any lost row into a lockout.
3. *Per-company ACL.* This is full custom roles: months of work and a regression pass over every endpoint.

**Student scope**

1. *Tiers driven by the matrix.* Two permissions decide whether a user type sees all students or the students of courses taught. Below both, a person sees their own students. One helper serves every endpoint. **Chosen.**
2. *One company switch for Flight Instructors and a group rule for Theory Knowledge Instructors.* Two special cases and no model to extend.
3. *Scope by class roster.* No setup, but distance courses have no classes.

The user picked the areas (trainings, safety and compliance, schedule, documents, billing) and the scope depth (training data only). The approaches and everything below are the author's calls unless marked otherwise.

## Design

### Permission framework (flylogs)

- `App\Lib\Permission\CompanyPermissionRegistry` is pure. Each entry has a key, an area, the default user types, the user types a company may configure, and an optional plan requirement.
- User types 1, 100 and 105 always hold every permission. They are not shown in the matrix, and only they may change it: a permission cell sent by any other user type is refused.
- A registry entry may also name user types that always hold that one permission (`always`). They are not shown in the matrix either; NEO names them under the permission.
- `App\Lib\Permission\CompanyPermissions` answers the single question every gate asks: may this user type, in this company, do this. It reads the company's rows once per request and company, and answers from the row when one exists, else from the registry default. An unknown key or a failed read gives `false` for every type above 105. There is no cache across requests, so a change applies at once.
- The existing policy helpers are static and receive only a user type. They keep their signatures. `AppController` sets the current company once per request, and the helpers ask `CompanyPermissions` for that company in place of their numeric constant. Code that runs outside a request (commands, jobs) names the company explicitly. With no company set, the answer is the registry default; a guard test asserts that `AppController` sets the company before any action runs.
- Stray inline copies of a threshold (for example the literal `< 111` and `> 135` checks) are folded into the helper they duplicate.
- The three flight permissions enter the registry flagged "missing row means denied", so they behave as today. `checkAccess()` stays as the entry point for them. User type 110 (Compliance & Safety Manager) always holds the three flight permissions, whatever is stored, and is not listed: the manual and NEO already treated it that way, and the server now agrees (user decision, 2026-12-08). Their configurable user types are 120 and the ones NEO offers today (130 and above). Stored rows exist for 120, written by older NEO builds, and a save no longer deletes them, so they stay visible and changeable. Stored rows of 110 are ignored.
- Storage stays in `company_permissions`. A migration removes duplicate rows, adds a unique key on company, user type and action, and widens `action` if a key needs more than 29 characters. Saving is one transaction of upserts, one per cell sent, never delete-then-recreate. Posted keys and user types are checked against the registry; anything else is rejected.
- Every changed cell is recorded: company, user, time, key, user type, old and new value. No settings change log exists today, so this needs a small table.
- ACL rule: for each new permission, a migration grants the governed actions to every configurable user type. The code gate is then the only decision for those types. A guard test per permission asserts that every governed action reaches the gate before it reads or writes.
- The defaults in the table below were taken from the effective ACL of the local database on 2026-12-08 (`App\Lib\Acl\DbAcl::check()` per user type and action) together with the numeric checks in code. The plan re-derives them per governed action. Where the table and today's effective access differ in a way not listed under "Behaviour at defaults", today's access wins and the table is corrected. The local ACL can lag production, so each ACL migration is written as idempotent grants and checked with `bin/cake db_migrate --dry-run --acl`.
- A permission to manage records applies only to records the person may see. A user type that holds `Training.enrollments.manage` without `Training.students.all` manages the students in its scope.

### v1 permissions

Defaults list the user types above 105 that hold the permission when a company has saved nothing. "Configurable" is the range a company may tick.

| Key | Governs | Default | Configurable |
|---|---|---|---|
| `Training.students.all` | Scope: sees every enrolled student | 110–170, 250 | 110–170 |
| `Training.students.taught` | Scope: sees students of the courses they teach | 175 | 170, 175 |
| `Training.enrollments.manage` | Enrol, edit, complete, change status, reset, unenrol | 110–135, 150 | 110–170 |
| `Training.attendance.manage` | Record, sign and unsign attendance of any class, outside the teacher's time window | 110–140 | 110–175 |
| `Training.revisions.approve` | Approve or reject course revisions; publish or discard a revision | 110–135 | 110–150 |
| `Safety.manage` | Safety management: edit or delete any report, risk register, safety actions, assurance | 110 | 110–150 |
| `Audit.manage` | Compliance monitoring: audits, findings, areas, checklists, management reviews | 110 | 110–150 |
| `SafetyReport.readAll` | List and open every submitted safety report | 110–150, 250 | 110–180 |
| `Form.manage` | Create and edit custom forms, see every response | 110 | 110–150 |
| `Schedule.manage` | Create, edit and delete bookings of other people, and cancel them from the manager pages | 110–150; 170 follows the existing "FI Schedule Management" setting | 110–170 |
| `Document.manage` | Add, edit, upload and delete company documents and folders | 110–135, 150 | 110–170 |
| `Certificate.edit` | File certificates for other people; rename, re-date and delete their uploaded files | 110–170 | 110–170 |
| `Certificate.delete` | Delete other people's certificates | 110–150 | 110–170 |
| `Billing.manage` | Manager billing: all bills, rates, packages, balances, statistics | 110–130 | 110–150 |
| `Billing.issue` | Create manual and recurring bills | 110–145 | 110–150 |
| `Billing.flights` | Bill a flight, delete a bill | 110–150 | 110–150 |

Notes on the table:

- The auditor (250) keeps its fixed read access and is not configurable.
- A teacher keeps the right to record and sign attendance for their own class inside the existing time window, whatever the matrix says.
- Named aircraft managers, the accountable manager in audits and "Specific people" in custom forms keep working as they do now. They are per-person grants on top of the matrix.
- `Schedule.manage` for user type 170 is the existing "FI Schedule Management" setting: the cell reads and writes `company_settings.schedule_allow_fi_management`, and that setting keeps everything it does today for instructors (editing, the full board, the fleet view, review). Older NEO builds and the existing setting stay in step. "All Flight Crew See Schedule", publishing, autopilot, review for other types, a crew member cancelling their own booking, and document reminders keep their current gates.
- `Audit.manage` and `Safety.manage` are split at `AuditPolicy::canManage`, which today delegates to `SafetyAssurancePolicy::canManage`. A corrective action of an audit finding or of a management review can be managed with either permission, so a compliance manager without `Safety.manage` keeps the follow-up of findings. A hazard or a safety report linked to a finding is worked on with `Safety.manage`; an audit manager creates, links, unlinks and reassesses it through the finding, and needs to read every report to link one.
- `SafetyReport.readAll` governs the list, opening a report by id and the safety statistics. Managing safety includes it. Without it, a person opens their own reports, the ones they review, those of flights they crewed, those they are listed in as involved, those they own a safety action on, published ones, and a child report whose parent they can open.
- A grant to a user type is tickable only once the shared ACL admits that user type to the governed actions. Where the previous release has no code gate on those actions, the ACL grant ships one release after the code, and the user type becomes tickable with it.
- Seeing only one's own bills, balance and packages stays hard-coded.

### Behaviour at defaults

Everything behaves as today, with four exceptions that follow from putting one gate where the ACL and the code disagreed:

1. User types 140 and 145 can call the enrolment edit action today, and 140, 145 and 170 the status action, through the ACL alone. NEO never offered them the buttons. At defaults they are refused. The local ACL admits 170 to the status action while the note of the migration that set it says it should not; check production before writing the migration.
2. User type 140 gains "unsign a class". The code already allowed it; the ACL did not.
3. `Schedules::get` reports a booking as editable to types up to 135, while the edit action accepts up to 150. The flag follows `Schedule.manage`, so types 140–150 see bookings as editable that they could already edit.
4. Opening a safety report by id has no user-type gate today, while the list does. At defaults, user types above 150 can no longer open a submitted report that their own list would not show them.

### Student scope (flylogs)

`App\Lib\Trainings\StudentScope` answers "which students may this person see". It returns "all" or a list of user ids, built from the tiers the person holds:

- **All**: holds `Training.students.all`.
- **Taught**: holds `Training.students.taught`. Adds the students enrolled in courses from `taughtTrainingIds()`. For this tier, visibility stays per course: only the enrolments in taught courses.
- **Own**, always: students whose `users.supervisor_id` or `trainings_users.supervisor_id` is the person, and members of flight crew groups where the person is an instructor. A visible student is visible with all their enrolments.
- A person always sees their own record.

`_theoryInstructorScope()` is replaced by `StudentScope`. At defaults a Theory Knowledge Instructor holds the taught tier and sees what they see today.

It applies to: the Students list and record, the student summary and report (`ReportVisibility`), certificates and the issued-certificates list, the manager list of mission authorisations, the question-bank enrolment view, the student evaluation, the per-student course list, the students audit and the trainings audit, the subject and class reports, and the three per-student statistics actions. Each of these also checks the company.

It does not apply to what an instructor needs to record a training flight: a student's missions, stage status and pending authorisations stay as today. Class rosters and the session report stay teacher-based. The course list for a scoped person holds the courses with at least one visible enrolment, plus taught courses when they hold the taught tier.

### Flight crew group instructors (flylogs)

- New table `pilot_group_instructors`: group, user. A group can have several instructors and a person can instruct several groups.
- Any active user of the company with a user type up to 175 can be an instructor.
- The group add, edit, view and list actions accept and return instructors. Who may edit groups does not change. The save follows the "key absent means untouched" convention used for other links.

### API contract

- `GET /companies/permissions.json` keeps its flat map and gains the new keys as booleans. Additive only.
- `GET /manager/companies/settings.json` gains the registry (key, area, configurable user types, default) and the company's matrix. The existing `CompanyPermissionFlight*` fields keep working for reads and writes.
- The settings save accepts `data[CompanyPermission][<key>][<user type>]` as `1` or `0`. NEO sends only the cells the administrator changed, so stored rows exist only for deliberate changes and registry defaults stay live for everything else.
- Responses that already carry a server flag such as `can_approve` keep it; new gates expose a flag the same way where NEO needs one.

### NEO

- `CompanyPermissionsContext` becomes a general map with `can(key)`. The four flight consumers keep their current behaviour.
- `access.ts`, `menu.ts` and the pages that mirror a gate now governed by a permission ask `can(key)`. For the new keys they fall back to today's numeric rule while the map is loading or unavailable; the flight keys keep denying on failure as they do now.
- Company settings gets a Permissions tab: one section per area, one row per permission, one toggle per configurable user type, rendered from the registry the server sends. The flight permissions and "FI Schedule Management" move into it. Labels and descriptions in all seven locales.
- The flight crew group form gets an Instructors picker; the group list shows them.
- A scoped instructor sees a subtitle on the Students page in the style of the existing theory-instructor one.
- Installed native builds keep the old numeric rules until rebuilt: they may show a button that the server refuses, or hide one that is allowed. This is accepted.

### Documentation

Reference page for the Permissions tab, updates to the account-type, Flight Instructor, student management and flight crew group pages, the API pages for company permissions and flight crew groups, and a What's new article. Screenshots in the Flylogs company only. The Flight Instructor page currently says an instructor sees only supervised students' profiles; that sentence is corrected to match the product.

## Order of work

Each step can ship on its own.

1. Hardening of existing training endpoints. The items are tracked outside this document.
2. Framework: registry, `CompanyPermissions`, storage migration, change record, API contract, NEO context and Permissions tab, with the flight permissions moved in and unchanged.
3. Trainings permissions, `StudentScope`, flight crew group instructors.
4. Safety and compliance permissions.
5. Documents and certificates permissions.
6. Billing permissions.
7. Schedule permission.
8. Documentation.

## Verification

- Unit tests for the registry, the resolver (row, default, bypass, inactive, unknown key) and `StudentScope` (each tier and their unions).
- A guard test per permission: every governed action reaches the gate.
- `NeoEndpointsExistGuardTest` after regenerating the NEO endpoint fixture; NEO `bun run check` and the locale parity test.
- End to end on the local stack, in a demo company: for each permission, one user type ticked and one unticked, checking the server answer and the NEO screen.

## Left to the builder

- Class and method layout inside the two new namespaces, and the names of migrations.
- The exact list of call sites per permission. The research notes list about 9 for revisions, 8 for attendance, 14 for enrolments, about 70 for safety and audits through one constant plus a handful of inline literals, 15 for forms, 25 for schedule, 20 for documents and certificates, and 24 for billing.
- The layout of the Permissions tab within the rule "sections per area, rendered from the server registry".
- Whether a gate exposes a server flag or NEO asks `can(key)`, case by case.
