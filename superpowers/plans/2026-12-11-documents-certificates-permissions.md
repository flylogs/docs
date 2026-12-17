# Documents and Certificates Permissions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A company decides per user type who manages company documents, who edits other people's certificates and who deletes them. The two upload side doors that let almost anyone publish a document version, or attach a file to anyone's certificate, are closed. "Allow pilots to edit their own certificates" is enforced on the server.

**Architecture:** Three keys join the registry: `Document.manage` in a new `documents` area, and `Certificate.edit` and `Certificate.delete` in a new `certificates` area. Two static libs answer every gate: `App\Lib\Document\DocumentPermissions` and `App\Lib\Certificate\CertificatePermissions`. They call `CompanyPermissions::groupCan()` (server, legacy allowance included) and the new `groupFlag()` (the NEO answer, no legacy). `DocumentsController`, `PilotsController`, `UploadsController`, `UploadRecordResolver` and `MedicalLimitations` call them in place of their literals. NEO gets helpers in `lib/documents/access.ts` and `lib/certificates/access.ts` that fall back to a fixed rule. The Permissions tab renders the new sections from the catalog without page code.

**Tech Stack:** CakePHP 5.4 / PHP 8.4 (`/home/inigo/code/flylogs`), PHPUnit 12; React 19 / Bun / TypeScript (`/home/inigo/code/neo`); GitBook markdown (`/home/inigo/code/docs`).

**Spec:** `docs/superpowers/specs/2026-12-08-company-permissions-and-student-scope-design.md`, step 5 of "Order of work" (the `Document.manage`, `Certificate.edit` and `Certificate.delete` rows). Measured inventories, gitignored, in `flylogs/.superpowers/sdd/notes/`:
- `documents-rule-inventory.md` (rows D1–D28)
- `certificates-rule-inventory.md` (C1–C12, V1–V10, N1–N6)
- `documents-certificates-neo-inventory.md`

Pattern to copy: `docs/superpowers/plans/2026-12-09-schedule-permissions.md`, `src/Lib/Schedule/SchedulePermissions.php`, `neo/src/web/lib/schedule/access.ts`.

## Preamble: what was measured, and the owner's rulings

Line numbers are those of flylogs `6ad9cc05` and neo `8178e834`, both trees clean except other sessions' files. The inventories measured the ACL with `DbAcl::check()` on the local copy. There are 0 user-level rows on `Documents/*`, `Pilots/*` and `Uploads/*`. `company_permissions` holds 0 rows with an action starting `Document` or `Certificate`.

**Documents.**
- The six management actions have no code gate today; the ACL alone decides: `add` DC:349, `edit` :514, `upload` :660, `delete` :1907, `deletefile` :1941, `delete_folder` :2130.
- The ACL admits DM = 1–135 + 150 and holds explicit deny rows for 140, 145, 170, 175, 190, 200 and 300.
- `folder` POST (:2003), `remind` (:1764) and the `view` extras (:266, :332) use a `<= 150` literal.
- `stats` (:1420) and `user_stats` (:1581) use `<= 145`, while the ACL admits DM. Effective today: M135.
- **Side door:** `uploads/sign|complete|create|confirm` with tag `Document` are ungated, because `UploadRecordResolver::sessionUploadPermissions` returns `null` for that tag (URR:1562). Every type but 250 can publish a version that `view`, `stats` and `remind` treat as current.
- `uploads/delete|rename|expiration` use a `> 170` uploader-only literal for every tag. So 140, 145 and 170 delete, rename and re-date any document version.

**Certificates.**
- `add_certificate` (PC:2564) and `read_certificate` (PC:2476) admit others at `<= 170`. `delete_certificate` (PC:2826) narrows `> 150` to own. `MedicalLimitations::EDIT_OTHERS_MAX_GROUP = 170`.
- NEO offers editing others' certificates only at `<= 150` (`PilotCertificates.tsx:80-100`). Its Delete button rides on the edit rule (:1099-1102).
- **Side door:** `uploads/*` with tag `UserCertificate` never checks the holder or the company. Every type but 250 can attach a file to any certificate id.
- `company_settings.allow_pilot_edit_certificates` (TINYINT, default 1; locally 18 of 501 companies at 0) is read only by NEO.

**Owner rulings, 2026-12-11:**
1. **Folders, receipts and reminders join `Document.manage`.** `folder` POST, `remind` and the `view` extras (downloads, pending readers, receipt pool) follow it. At the starting settings, 140 and 145 lose folder create, rename and move, and the receipts panel, until a company ticks them.
2. **`Certificate.edit` follows the schedule precedent.** The grid shows what the app shows: default 110–150, so 170 is unticked. 170 keeps its server access through the registry's `legacy` list. Ticking 170 adds the NEO controls.
3. **`allow_pilot_edit_certificates` is enforced on the server.** When it is off, a user type above 150 without a tick on `Certificate.edit` cannot create, edit or delete their own certificates. They also cannot attach, rename, re-date or delete files on them. The AI read (`read_certificate`) writes nothing and stays open.

**Decided by this plan (not owner-level):**
- The upload side doors close under the matching key. The `Document` tag needs `Document.manage` and a document of the caller's company. The `UserCertificate` tag needs the holder (subject to ruling 3) or `Certificate.edit`, and a certificate of the caller's company.
- `stats` and `user_stats` stay fixed. Their literal folds to the effective set: `<= 135`, the same exception and message. NEO's Stats menu and route change from `<= 145` to `<= 135`; 140 and 145 got a 403 there.
- Medical limitations on others (C11) follow `Certificate.edit` through `groupCan`, so they are unchanged at defaults.
- Certificate comments (C12), viewing (V1–V10), the protected-file lock and the read scope of documents (D1–D3, D23) stay fixed.

---

## Global Constraints (bind every implementer)

- **At the starting settings, nothing changes except the list under "Behaviour at defaults".** Every task that changes a gate proves it on the local database.
- Framework rules are unchanged:
  - User types 1, 100 and 105 hold every key.
  - A type below 1, an unknown key or a failed read of the rows is refused.
  - Server gates call `groupCan()` with the session's user type and do not look at `active`.
- Registry entries, exactly (`always` empty):

  | Key | area | default | configurable (this release) | legacy |
  |---|---|---|---|---|
  | `Document.manage` | `documents` | 110,120,130,135,150 | 110,120,130,135,150 | — |
  | `Certificate.edit` | `certificates` | 110,120,130,135,140,145,150 | 110,120,130,135,140,145,150,170 | 170 |
  | `Certificate.delete` | `certificates` | 110,120,130,135,140,145,150 | 110,120,130,135,140,145,150,170 | — |

  - `Document.manage` adds 140, 145 and 170 to configurable with `next-release/2026-12-11-documents-manage-acl` (Task 5). The registry comment names that file.
  - 170 is configurable for the two certificate keys now. Its actions pass the root ACL allow, with no explicit deny (measured). The release live now gates them in code: `<= 170` on edit, and the `> 150` lookup on delete.
- An ACL grant ships in this release only for an action that `6ad9cc05` already gates in code for that user type. Every other grant waits in `migrations/next-release/`.
- Every gate that exists today keeps its exception class and message:
  - `folder`, `remind` and `stats` keep `ForbiddenException` and their text.
  - `delete_certificate` keeps the 404 through the lookup.
  - `add_certificate` and `read_certificate` keep their `ForbiddenException` texts.
- New gates on actions that had none throw `ForbiddenException('Not authorized')` as their first statement: `add`, `edit`, `upload`, `delete`, `deletefile` and `delete_folder`.
- Upload refusals throw `ForbiddenException`, as the session tags do (UC:900, 1024, 1298, 1480): `__('You are not authorized to change this document')` and `__('You are not authorized to change this certificate')`.
- Ported controllers stay without `declare(strict_types=1)`. New `src/Lib` files declare it. No PHP short tags.
- Guard tests that pin a replaced literal are updated, never deleted. Keep the strings that `SubmissionDeleteWiringGuardTest` and `AircraftCertificateUploadGuardTest` read from the Uploads bodies.
- Tests that call `CompanyPermissions::setLoader()`, `setSettingsLoader()` or `setCurrentCompany()` call `CompanyPermissions::reset()` in `setUp()` and `tearDown()`.
- NEO:
  - Every new string goes in all seven locales; `localeParity.test.ts` passes.
  - Helpers take an optional `PermissionCheck` and fall back to the fixed rule named in Task 6.
  - No new raw `fetch()`.
  - Run `bun run typecheck`, `bun run lint`, `bun run test` and `bun run build`. The failing test names must equal the baseline recorded in Task 6, Step 0.
- **Implementers never commit or push.** Never `git checkout`, `git stash` or `git reset`. Touch only your task's files. End each task by listing the changed paths.
- Local stack only (`https://192.168.11.4/`, API on `:8443`).
  - Never call `/crons/*`, `/users/logout` or `documents/remind` (it sends messages).
  - Prove the remind gate through `DocumentPermissions` and the guard.
  - Write only in the Flylogs company (`5eb83b98-16a8-4e19-aa62-603bb22030ad`) with the existing admin session. Restore what you change.
- Proof scripts are read-only PHP files in `/tmp/claude-1000/s/241360813261/scratchpad/docs-certs/`. They start with `chdir('/home/inigo/code/flylogs'); require 'vendor/autoload.php'; require 'config/bootstrap.php';` and print aggregates only. Nothing from them goes into docs or commits.
- Migrations:
  - Read `migrations/README.md` first. Grants are UPDATE then INSERT … WHERE NOT EXISTS, all four bits `1`.
  - **Never run `bin/cake db_migrate` without `--dry-run`.** Files in `next-release/` are never applied locally.

## Behaviour at defaults

Every gate answers as today for all 19 user types, except:

1. **Document versions through `uploads/*`:**
   - Only `Document.manage` holders (1–135, 150) can sign, complete, create or confirm an upload into `Document`/{id}, or into the new-document placeholder (`DocumentUploadAttach::PENDING_KEY`).
   - Only they can delete, rename or re-date a `Document` upload.
   - Everyone else loses this, including on versions they uploaded themselves (they could only have uploaded one through the side door).
   - NEO uses `documents/upload` and `documents/deletefile` for versions, so no app screen changes.
2. **140 and 145 (ruling 1)** lose `folder` POST, and in `view` the `DocumentDownload`, `remainingusers` and `DocumentReceiptFrom` extras. In NEO they lose the folder controls, the receipts panel and the add, edit, delete and version buttons (those answered 403 already). The Stats entry goes from their menu (it answered 403).
3. **Attaching a certificate file through `uploads/*`:** 175, 180, 190, 200, 240, 245 and 300 can no longer attach a file to another person's certificate. The local copy holds 57 such files from current 190/200 users; check production before the push (Deploy). Their own certificates are unchanged, except item 4.
4. **Companies with `allow_pilot_edit_certificates` off:** user types above 150 without a tick on `Certificate.edit` are refused on their own certificates by the API and the native apps, as NEO already does.
5. **Users whose ARO parent group differs from their user type** (precedent: schedule plan) lose what their ARO parent gave them on the six newly gated document actions. Task 2 lists them per user on the local copy.

## Review Focus

1. **A pilot with the setting off opens their own certificate in an old native build and saves.** Expected: 403 with the certificate message; the record is unchanged. The same pilot with the setting on saves as today. Pinned in Task 4 (`testOwnCertificateFollowsTheCompanySetting`) and its proof.
2. **The new-document flow:** NEO signs an upload with the pending key, then calls `documents/add` with `target`. Expected: a `Document.manage` holder gets through, as today; a type without it gets 403 at `sign`, before anything reaches S3. Pinned in Task 3 (`testPendingDocumentKeyNeedsManage`).
3. **`complete()` re-runs the gate with the stored `Upload.user_id`** and has no Auth context. Expected: the gate reads that user's row (group and company), as the session tags do. A user demoted between sign and complete is refused at complete. Pinned in Task 3 (`testCompleteDecidesByTheStoredUploader`).
4. **A certificate or document id of another company** in `foreign_key`. Expected: 403 at sign, create and confirm, whatever the caller's type (today it is accepted). Pinned in Task 3 (`testForeignCompanyRecordIsRefused`).
5. **A company unticks 145 for `Certificate.edit`.** Expected: 145 loses edit, AI read, file rename, re-date and delete, and medical limitations on others, in the API and NEO. A 170 tick shows the NEO controls, and unticking 170 changes nothing on the server (legacy). Pinned in Task 4 (`testUntickedTypeLosesEveryEditGate`, `testLegacyIsServerOnly`) and Task 6.

---

### Task 1: Registry keys and `groupFlag`

**Files:**
- Modify: `flylogs/src/Lib/Permission/CompanyPermissionRegistry.php`, `flylogs/src/Lib/Permission/CompanyPermissions.php`
- Test: `flylogs/tests/TestCase/Lib/Permission/PermissionSetTest.php`, `CompanyPermissionsTest.php`, `ExistingKeysCharacterisationTest.php` (unchanged; must still pass)

**Interfaces:**
- Produces:
  - the three entries in the Global Constraints table;
  - `CompanyPermissions::groupFlag(int $groupId, string $key): bool`, which is `PermissionSet::flag()` for the current company (registry defaults when none is set), mirroring `groupCan()`.

- [ ] **Step 1: Write the failing tests.**
  - `PermissionSetTest::testRealRegistryHoldsTheDocumentAndCertificateKeysWithTodaysDefaults`: `holders()` per key equals the default plus 1, 100, 105 (+170 for `Certificate.edit`, through legacy). `flag()` for 170 on `Certificate.edit` is false.
  - `CompanyPermissionsTest::testGroupFlagIgnoresLegacy`: rows `[]`, current company `c1`. `groupCan(170, 'Certificate.edit')` is true and `groupFlag(170, 'Certificate.edit')` is false. With rows `['Certificate.edit' => [170 => true]]`, both are true.
  - The existing loop test (default ∪ always ∪ legacy) covers the new keys unchanged.
- [ ] **Step 2: Run to verify they fail:** `vendor/bin/phpunit tests/TestCase/Lib/Permission`
- [ ] **Step 3: Implement.** Add the entries and `groupFlag()`, with a registry comment naming `next-release/2026-12-11-documents-manage-acl.md`.
- [ ] **Step 4: Run to verify they pass.** Also check that `GET /companies/permissions.json` (local, admin session) now carries the three keys as booleans.
- [ ] **Step 5: List changed paths.**

### Task 2: `DocumentPermissions` and the Documents controller

**Files:**
- Create: `flylogs/src/Lib/Document/DocumentPermissions.php`, `flylogs/tests/TestCase/Lib/Document/DocumentPermissionsTest.php`, `flylogs/tests/TestCase/Guard/DocumentPermissionsWiringGuardTest.php`
- Modify: `flylogs/src/Controller/DocumentsController.php`

**Interfaces:**
- `DocumentPermissions` (static, `MANAGE = 'Document.manage'`):
  - `canManage(mixed $groupId): bool`: `groupCan`; false for a non-numeric value or one below 1.
  - `STATS_MAX_GROUP = 135` and `canSeeStats(mixed $groupId): bool`: fixed, `1 <= (int)$groupId <= 135`.
- Wiring:
  - First statement of `add`, `edit`, `upload`, `delete`, `deletefile` and `delete_folder`: `if (!DocumentPermissions::canManage($this->Auth->User('user_group_id'))) throw new ForbiddenException('Not authorized');`
  - `folder` POST (:2003), `remind` (:1764) and the `view` extras (:266, :332) use `canManage` and keep their exceptions.
  - `stats` (:1420) and `user_stats` (:1581) use `!canSeeStats` and keep their exceptions.

- [ ] **Step 1: Write the failing tests.**
  - `DocumentPermissionsTest`, with `setLoader(fn () => [])` and `setCurrentCompany('c1')`. Over the 19 types, `canManage` equals the literal array `[1,100,105,110,120,130,135,150]`. `'150'` as a string is true; `null` and `0` are false. With rows `['Document.manage' => [150 => false]]`, 150 is false. `canSeeStats` equals `[1,100,105,110,120,130,135]`.
  - The guard asserts:
    - each of the six actions' bodies starts with the `canManage` check;
    - `folder`, `remind` and both `view` extras call `canManage`;
    - `stats` and `user_stats` call `canSeeStats`;
    - no `user_group_id') > 150`, `> 145` or `<= 150` literal is left in the controller.
- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass.** Also run `tests/TestCase/Guard/DocumentUploadWiringGuardTest.php` and `DocumentRemindDeferredGuardTest.php`.
- [ ] **Step 5: Real-data proof (read-only),** with scratch `docs_proof.php`.
  - For every company in `company_settings` and each of the 19 types, compare:
    - `DbAcl::check(type, action)` with `DbAcl::check(type, action) && canManage(type)` for the six actions;
    - the old literal with the new call for `folder`, `remind`, `stats` and `user_stats`, each ANDed with the ACL.
  - Expected: differences only for 140 and 145 on `folder` POST and the `view` extras (Behaviour 2).
  - Also list users whose `aros.parent_id` group differs from `users.user_group_id` and who reach any of the six actions through their ARO but not by type (counts by type pair; Behaviour 5).
- [ ] **Step 6: List changed paths.**

### Task 3: Upload tag gates (`Document`, `UserCertificate`)

**Files:**
- Modify: `flylogs/src/Lib/UploadRecordResolver.php`, `flylogs/src/Controller/UploadsController.php` (`rename` :1568-1600, `expiration` :1659-1680, `delete` :1740-1760 and the fallback lookup :1812-1828)
- Create: `flylogs/tests/TestCase/Lib/UploadRecordResolverRecordTagsTest.php`, `flylogs/tests/TestCase/Guard/UploadRecordTagsWiringGuardTest.php`
- Test: `SubmissionDeleteWiringGuardTest.php`, `AircraftCertificateUploadGuardTest.php` (must pass unchanged)

**Interfaces:**
- Consumes `DocumentPermissions::canManage` (Task 2), and `CertificatePermissions::canEditOthers` and `mayEditOwn` (Task 4). **Run order: 1, 2, 4, 3, 5–9.**
- `UploadRecordResolver::recordUploadPermissions(string $model, $foreignKey, $userId): ?array`
  - Returns `['canUpload' => bool]` for `Document` and `UserCertificate`, and `null` for every other tag.
  - It reads the uploader's `users` row (`user_group_id`, `company_id`); it does not read Auth.
  - `Document`: the document exists, is not deleted and belongs to the uploader's company, or `$foreignKey === DocumentUploadAttach::PENDING_KEY`; and `canManage(group)`.
  - `UserCertificate`: the certificate's `User.company_id` equals the uploader's company, and one of these holds:
    - the holder is the uploader and `CertificatePermissions::mayEditOwn(group, companyId)`;
    - `canEditOthers(group)`.
- `sign`, `complete`, `create` and `confirm` (retagging into these tags) call it next to `sessionUploadPermissions` and throw the matching `ForbiddenException` (see Global Constraints).
- `UploadRecordResolver::recordFileWriteAllowed(array $upload, array $authUser): ?bool`
  - Used by `rename`, `expiration` and `delete` after a lookup by id and company only. It returns `null` for other tags, which keep the `> 170` uploader-only rule.
  - `Document`: `canManage`.
  - `UserCertificate`: `canEditOthers`, or the uploader is the caller and the certificate is the caller's own with `mayEditOwn`, or the uploader is the caller (others' certificate, today's uploader rule).
  - The protected-file lock and `auditorWriteBlocked` run as today, after this.
  - The fallback lookup must not start including `UserCertificate` or `Document`.

- [ ] **Step 1: Write the failing tests.**
  - `UploadRecordResolverRecordTagsTest` uses fixture companies A and B, users of types 100, 140, 150, 170, 190 and 250, and a document and certificates in A:
    - `testDocumentNeedsManage`: 150 true, 140 and 190 false.
    - `testPendingDocumentKeyNeedsManage`
    - `testForeignCompanyRecordIsRefused`: a 100 of B on A's document and certificate.
    - `testCertificateHolderOrEditor`: 190 on own true, on another's false; 170 on another's true (legacy); 145 on another's false with rows `['Certificate.edit' => [145 => false]]`.
    - `testOwnCertificateFollowsTheCompanySetting`: with the setting off, 190 on own is false, 140 on own is true, 170 on own is false unticked and true with rows `['Certificate.edit' => [170 => true]]`; with the setting on, 190 on own is true.
    - `testCompleteDecidesByTheStoredUploader`
    - `recordFileWriteAllowed` cases mirroring these.
  - The guard asserts the call sites and that the `> 170` narrowing is applied only after the tag check.
- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass,** with the two existing guards and `vendor/bin/phpunit tests/TestCase/Lib tests/TestCase/Guard`.
- [ ] **Step 5: See it work locally** (Flylogs company, admin session): add a document with a file in NEO, upload a new version, delete it, then delete the document. Also add a certificate with a file on your own profile and remove it.
- [ ] **Step 6: List changed paths.**

### Task 4: `CertificatePermissions` and the Pilots controller

**Files:**
- Create: `flylogs/src/Lib/Certificate/CertificatePermissions.php`, `flylogs/tests/TestCase/Lib/Certificate/CertificatePermissionsTest.php`, `flylogs/tests/TestCase/Guard/CertificatePermissionsWiringGuardTest.php`
- Modify: `flylogs/src/Controller/PilotsController.php` (`read_certificate` :2476, `add_certificate` :2564 and own paths :2589-2604, `delete_certificate` :2826), `flylogs/src/Lib/Certificate/MedicalLimitations.php` (:75, :108)
- Test: `MedicalLimitationsTest.php` (:96-111 keeps its assertions; 170 now passes through legacy), `StaffOnlyFieldsWiringGuardTest.php`, `CertificateAircraftCategoryGuardTest.php`

**Interfaces:**
- `CertificatePermissions` (static; `EDIT = 'Certificate.edit'`, `DELETE = 'Certificate.delete'`, `OWN_EDIT_FREE_MAX_GROUP = 150`):
  - `canEditOthers(mixed $groupId): bool`: `groupCan(EDIT)`.
  - `canDeleteOthers(mixed $groupId): bool`: `groupCan(DELETE)`.
  - `pilotsEditOwn(string $companyId): bool`: reads `company_settings.allow_pilot_edit_certificates`, memoised per request and company. If the read fails, it logs and returns `true` (today's behaviour), in the style of `CertificateRevisionStore` :221-240.
  - `mayEditOwn(mixed $groupId, string $companyId): bool`: `pilotsEditOwn($companyId) || (int)$groupId <= 150 || groupFlag($groupId, EDIT)`. This is NEO's rule (`PilotCertificates.tsx:93-97`) with the tick added.
- Wiring:
  - `add_certificate`: `$canFileForOthers = canEditOthers(...)`. On the own paths (edit of a stored own row; new without `user_id` or with one's own), when `!mayEditOwn`: `ForbiddenException('You cannot edit your own certificates')`.
  - `read_certificate`: `canEditOthers` replaces `> 170`; same message.
  - `delete_certificate`: the lookup adds `User.id = self` when `!canDeleteOthers`. On an own certificate, when `!mayEditOwn`: `ForbiddenException('You cannot edit your own certificates')`.
  - `MedicalLimitations::mayRead…`: caller is owner, or `canEditOthers($callerGroup)`. The constant is removed, with no other users of it (grep).

- [ ] **Step 1: Write the failing tests.**
  - `CertificatePermissionsTest`, over the 19 types with rows `[]`:
    - `canEditOthers` equals literal `[1,100,105,110,120,130,135,140,145,150,170]`;
    - `canDeleteOthers` equals `[1,100,105,110,120,130,135,140,145,150]`;
    - `mayEditOwn` with the setting on is true for all; with it off it equals `[1..150]`, and also 170 when ticked.
  - `testUntickedTypeLosesEveryEditGate`: rows `['Certificate.edit' => [145 => false]]` turn `canEditOthers(145)` and `MedicalLimitations` read for 145 false.
  - `testLegacyIsServerOnly`: rows `['Certificate.edit' => [170 => false]]` leave `canEditOthers(170)` true.
  - The guard asserts the call sites and that `<= 170`, `> 170` and `> 150` are gone from the three actions.
- [ ] **Step 2: Run to verify they fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass,** with the three existing tests.
- [ ] **Step 5: Real-data proof (read-only),** scratch `certs_proof.php`:
  - For every company and type, the old literal equals the new call for the three actions and limitations. Expected: 0 differences.
  - Count active users of type > 150 in the 18 companies with the setting off (Behaviour 4).
- [ ] **Step 6: List changed paths.**

### Task 5: ACL file for the next release

**Files:**
- Create: `flylogs/migrations/next-release/2026-12-11-documents-manage-acl.sql` and `.md`

**What the file does:**
- It flips the explicit deny rows to allow (UPDATE, then INSERT … WHERE NOT EXISTS, all four bits `1`). Targets: 140, 145 and 170 on `controllers` > `Documents` > `add`, `edit`, `upload`, `delete`, `deletefile`, `delete_folder` and `remind`.
- It waits one release because at `6ad9cc05` the six actions have no code gate: the deny is their only limit.

**The `.md` covers:**
- what the file does and why it waits;
- the code gate that must be on every node first (Task 2 guard);
- the registry change when it moves: `Document.manage` configurable += 140, 145, 170;
- the NEO change: none, because the helper reads the map;
- check queries.

There is no file for this release: certificates need no grant (measured), and documents only remove access.

- [ ] **Step 1: Measure** with `scratchpad/acl/acl_read.php controllers/Documents/*` and paste the result into the `.md`.
- [ ] **Step 2: Write the two files.**
- [ ] **Step 3:** run `bin/cake db_migrate --dry-run --acl` as a check only (it does not scan `next-release/`), and `vendor/bin/phpunit tests/TestCase/Guard/UpdateScriptMigrationsGuardTest.php`.
- [ ] **Step 4: List changed paths.**

### Task 6: NEO helpers

**Files:**
- Create: `neo/src/web/lib/documents/access.ts` and `.test.ts`, `neo/src/web/lib/certificates/access.ts` and `.test.ts`
- Modify: `neo/src/web/lib/companyPermissions.ts` (add `activeCheck`), `neo/src/web/lib/schedule/access.ts` (`scheduleCheck` delegates to it), `neo/src/web/hooks/useScheduleCan.ts` (unchanged API; add `useActiveCan()` beside it, in `hooks/useActiveCan.ts`)

**Interfaces** (each returns `false` for a type below 1; `can` is optional):
- `activeCheck(can, active)`: today's `scheduleCheck` body, moved. `scheduleCheck` re-exports it.
- `canManageDocuments(groupId, can?)`: `Document.manage`, fallback `groupId <= 135 || groupId === 150` (ruling 1; the server's effective set).
- `canSeeDocumentStats(groupId)`: fixed, `groupId <= 135`.
- `canEditOthersCertificates(groupId, can?)`: `Certificate.edit`, fallback `groupId <= 150`. The map sends the flag, so 170 is false at defaults.
- `canDeleteOthersCertificates(groupId, can?)`: `Certificate.delete`, fallback `groupId <= 150`.
- `canEditOwnCertificates(groupId, pilotsEditOwn: boolean, can?)`: `pilotsEditOwn || groupId <= 150 || permissionOr(can, "Certificate.edit", false)`.
- `certificateEditable(input: { groupId: number; ownId: string; targetId: string; pilotsEditOwn: boolean }, can?)`: `false` for 250; own → `canEditOwnCertificates`; other → `canEditOthersCertificates`.
- `certificateDeletable(input, can?)`: the same with `canDeleteOthersCertificates` for others.

- [ ] **Step 0: Re-baseline NEO.** Run `bun run test`; write the sorted failing names to `flylogs/.superpowers/sdd/2026-12-11-documents-certificates/baseline-buntest.txt`.
- [ ] **Step 1: Write the failing tests.**
  - For each of the 19 types, with no map: each helper equals the literal written in the test.
  - With the map from the flags the server sends at defaults: `canManageDocuments` equals `[1,100,105,110,120,130,135,150]`; the certificate helpers equal `≤150`.
  - The map wins when present (`canEditOthersCertificates(170, k => k === "Certificate.edit")` is true; `canManageDocuments(150, () => false)` is false); `undefined` falls back.
  - `activeCheck(can, "0")` is `undefined`.
  - `certificateEditable` for 250 is false; own with the setting off for 190 is false and for 140 true.
  - `scheduleCheck` tests pass unchanged.
- [ ] **Step 2: Run to verify they fail:** `bun test src/web/lib/documents src/web/lib/certificates src/web/lib/schedule`
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run to verify they pass,** then `bun run typecheck`.
- [ ] **Step 5: List changed paths.**

### Task 7: NEO pages and labels

**Files:**
- Modify:
  - `neo/src/web/pages/documents/DocumentsPage.tsx` (:37 removed, :157, :178, :713, the receipts panel and the remind button)
  - `neo/src/web/lib/access.ts` (:23 comment, :292-295) and `neo/src/web/lib/menu.ts` (:368-371): `canSeeDocumentStats`
  - `neo/src/web/components/dashboard/PilotCertificates.tsx`: `getCanEdit` → `certificateEditable`, with `can` from `useActiveCan()` passed in; the Delete Certificate button (:1099-1102) → `certificateDeletable`; delete-file (:1020) → `canEditOthersCertificates` for others' certificates, own as today
  - `neo/src/web/lib/menu.test.ts` (Stats for 140, 145 absent; 135 present)
  - `neo/src/web/i18n/locales/{en,de,es,fr,it,pl,pt}.json`: `companies.permArea_documents`, `permArea_certificates`, `perm_Document_manage(_desc)`, `perm_Certificate_edit(_desc)`, `perm_Certificate_delete(_desc)`

**Copy (en):**
- `Who can manage documents` / `Add, edit and delete company documents and folders, publish new versions, see read receipts and send reminders.`
- `Who can edit other people's certificates` / `Add certificates to other people's profiles, change them and their files.`
- `Who can delete other people's certificates` / `Delete certificates from other people's profiles.`
- Areas: `Documents`, `Certificates`.

- [ ] **Step 1: Implement.**
- [ ] **Step 2: Check:** `bun run typecheck`, `bun run lint`, `bun run test` (the failing names equal the baseline), `bun run build`. Grep shows no new `fetch(` in the changed files.
- [ ] **Step 3: See it work** at `https://192.168.11.4/` with the admin session in the Flylogs company:
  - Settings → Permissions shows Documents and Certificates with the defaults above, and 170 unticked under certificates.
  - Toggling a cell saves and reloads.
  - Documents and own-certificate actions work as before.
- [ ] **Step 4: List changed paths.**

### Task 8: Endpoint fixture, suites, end-to-end proof

- [ ] `cd /home/inigo/code/neo && bun tools/export-api-endpoints.ts`, then `vendor/bin/phpunit --filter NeoEndpointsExistGuardTest` in flylogs.
- [ ] Full `vendor/bin/phpunit`, `composer cs-check` on the changed files, and `phpstan`.
- [ ] Re-run `docs_proof.php` and `certs_proof.php`. Expected: the differences listed under "Behaviour at defaults", nothing else.

### Task 9: Documentation (written, not committed)

**Files** (in `/home/inigo/code/docs`):
- `company-management/company-settings/permissions.md`: Documents and Certificates sections in the shape of "Schedule permissions" (table, rules that always apply), with screenshots of the two sections from the Flylogs company.
- `documents/*` (who manages documents and folders), `crew-management/*` certificate pages (who edits and deletes others' certificates; the "edit own certificates" setting now applies in every app), `company-management/account-types.md`.
- API: `API/documents.md` (:10-15, :153, :205-209, :279, :447, :475, :542, :571+), `API/pilots.md` (:1067, :1132-1143, :1163), `API/uploads.md` (:26-53, :385-462: the two tags), `API/company.md` (three keys in `permissions.json`), `SUMMARY.md` if a page is added.
- `whats-new/documents-certificates-permissions.md`.
- Customer docs do not describe API-only paths (precedent). The 170 legacy allowance appears only in `API/pilots.md`.

## Commit points (controller)

1. **flylogs:** one commit naming exactly the paths of Tasks 1–5 and the fixture, e.g. "Permissions: who manages documents, edits and deletes other people's certificates (#1428)". Add and commit in one command, then verify with `git show --stat`.
2. **neo:** one commit with Tasks 6–7.
3. **docs:** committed only once the code is live (verify via `GET /v1/home/version.json` and neo `version.json`).

## Deploy

- Before the push, on production through the API (read-only), check that `GET /v1/companies/permissions.json` answers.
- Ask the owner whether to count the production equivalent of Behaviour 3 (files on others' certificates by types above 170). There is no prod DB access from here.
- After the deploy:
  - the three keys appear in `permissions.json` and in the `manager/companies/settings.json` catalog;
  - the ticket gets a customer comment (documents and certificates permissions released; billing next).
