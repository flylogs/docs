---
audience: [developers]
plan: api
---

# Manager Users

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

Administrative endpoints for **staff accounts** (managers, office staff, mechanics, auditors). Pilots, instructors, students and cabin crew are managed through [Pilots](pilots.md); the list, view, history and edit endpoints below leave out `user_group_id` 150–201 and do not answer for them. The role needed is given for each endpoint; a role that the endpoint refuses gets `400`, `403` or the ACL's `403 ACL_DENIED`.

| Endpoint | Who may call it |
|---|---|
| List, view, account history, edit | `user_group_id` 100, 105, 110, 120 |
| Create | `user_group_id` 100, 105, 110, 120 |
| Delete | `user_group_id` 100, 105 |
| Reset two-factor | `user_group_id` 100, 105, 110, 120 |
| Users list (simplified) | `user_group_id` 100–170, except 175 |
| Resend activation | `user_group_id` 100–170 except 175, and 300 |

A manager never sees or changes an account that outranks them: a target with a lower `user_group_id` than the caller is answered as not found (`404`) or refused (`403`).

{% hint style="info" %}
**Requests made by an External Auditor (`user_group_id` 250 — Auditor)** have `email`, `phone`, `phone2`, `address`, `city`, `pc` and `passport` stripped (returned as `null`) from every `User`/`UserDetail` object in the response, except the auditor's own record. This applies to every endpoint in the API automatically, based on the **caller's** role, not the target user's.
{% endhint %}

## List Users

<mark style="color:blue;">`GET`</mark> `/manager/users.json`

All staff accounts of the company (every `user_group_id` except 150–201, 240 and 245), sorted by first name, in one page.

#### Response

```json
[
  {
    "User": {
      "id": "123",
      "active": true,
      "pilot": false,
      "email": "john@example.com",
      "email_status": "confirmed",
      "user_group_id": "105",
      "expiration": null,
      "user_credential_id": "13580",
      "two_factor": "EMAIL"
    },
    "UserDetail": {
      "name": "John",
      "surname": "Doe",
      "photo": "1234_1718000000.jpg"
    },
    "UserGroup": { "name": "Operations Manager", "id": "105" },
    "UserCredential": { "two_factor": "EMAIL", "id": "13580" }
  }
]
```

`email_status` is one of `unconfirmed`, `confirmed`, `bounced`, `invalid`, `blocked`, `removed`. `expiration` is a Unix timestamp or `null`. `UserDetail.photo` is the stored file name here, not a URL.

---

## Users List (Simplified)

<mark style="color:blue;">`GET`</mark> `/manager/users/list.json`

Every **active** user of the company (staff and crew), grouped by role name, as `id → "Name Surname"`. Useful for dropdowns.

#### Response

```json
{
  "users": {
    "Company Administrator": { "123": "John Doe" },
    "Pilot": { "124": "Jane Smith", "125": "Ann Brown" }
  },
  "groups": true
}
```

<mark style="color:blue;">`GET`</mark> `/manager/users/list/0.json` returns the same users as one flat map, without the role level:

```json
{ "users": { "123": "John Doe", "124": "Jane Smith" }, "groups": "0" }
```

---

## View User

<mark style="color:blue;">`GET`</mark> `/manager/users/view/{id}.json`

Full details of one staff account, with its latest sign-in. A pilot or student account, an account of another company or an account that outranks the caller answers `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | User ID |

#### Response

```json
{
  "User": {
    "id": "123",
    "base_id": "5",
    "user_group_id": "110",
    "active": true,
    "pilot": false,
    "self_booking_pic": true,
    "email": "john@example.com",
    "email_status": "confirmed",
    "expiration": null,
    "created": "1673778600",
    "user_login_count": "42",
    "two_factor": "TOTP"
  },
  "UserDetail": {
    "id": "123",
    "name": "John",
    "surname": "Doe",
    "color": "#3498db",
    "photo": "1234_1718000000.jpg",
    "dob": "1990-05-20",
    "address": "123 Airport Road",
    "city": "Madrid",
    "pc": "28001",
    "phone": "600123456",
    "phone2": "",
    "licence_number": null,
    "passport": "AB123456",
    "companyid": "EMP-001",
    "crew_code": "JDO",
    "country_id": "195",
    "Timezone": { "id": "85", "name": "Europe/Madrid" }
  },
  "Company": { "name": "Acme Flight School" },
  "UserGroup": { "id": "110", "name": "Compliance & Safety Manager" },
  "UserLogin": [
    {
      "id": "999",
      "user_id": "123",
      "city": "Madrid",
      "country": "ES",
      "provider": "AS12479 Example ISP",
      "browser": "Google Chrome 152.0.0.0 - Mac",
      "ip": "192.0.2.10",
      "modified": "1788513386"
    }
  ],
  "UserCredential": { "user_login_count": "42", "two_factor": "TOTP" }
}
```

`User.two_factor` is the second sign-in step of the user's login: `OFF`, `EMAIL`, `TOTP` (authenticator app) or `PASSKEY`. The authenticator secret is never returned. `created`, `expiration` and `UserLogin.modified` are Unix timestamps.

---

## Account History

<mark style="color:blue;">`GET`</mark> `/manager/users/changes/{id}.json`

The account's change log, newest first (at most 200 entries): creation, edits with old and new values, activation, role and email changes, password changes, deletion, email confirmation. Same rules as [View User](#view-user); a missing id is `400`.

#### Response

```json
{
  "changes": [
    {
      "id": "77",
      "action": "edit",
      "meta": { "name": "Edited", "color": "#2563eb", "bg": "#dbeafe", "icon": "fa-pen" },
      "fields": { "crew_code": { "old": "", "new": "JDO" } },
      "comments": "",
      "ip": "192.0.2.10",
      "actor_id": "100",
      "actor_name": "Mary Manager",
      "created": 1788513386
    }
  ],
  "fieldLabels": {
    "user_group_id": "Role",
    "email": "Email",
    "crew_code": "Crew code (3LC)"
  }
}
```

`action` is one of `create`, `edit`, `activate`, `deactivate`, `group`, `email`, `password`, `delete`, `confirm`, `welcome`. `meta` is the label and colours to show for it. `fields` maps each changed field to its old and new value, or is `null`; `fieldLabels` gives a readable name per field. `comments` carries a short note, such as `2fa_reset_email` after a [two-factor reset](#reset-two-factor-to-email). `actor_id` is `null` for changes made by the user themselves or by Flylogs.

---

## Create User

<mark style="color:green;">`POST`</mark> `/manager/users/create.json`

Create a new user account. This is also how pilot and student accounts are created (the NEO **Add Pilot** form and **Import** both post here). When an email address is given, the account is created `unconfirmed` and a welcome email with the activation link is sent.

#### Permissions

* Restricted to `user_group_id` 100, 105, 110 and 120 (Company Administrators, Operations Managers, Compliance & Safety Managers and Human Resources Managers). Every other group, including Chief Pilots (`150`), gets `403` `"You are not allowed to create users"`.
* `User.user_group_id` is required and must be between `100` and `300`; it can never be more senior (lower) than the caller's own group. These three checks answer `500` with the messages `User group is required`, `Invalid user group` and `You cannot create a user with higher permissions than yours.`
* On the `free` plan, creating a pilot (`user_group_id` 151–299) is refused with `400` once the company has more than 100 pilots.

#### Request Body

```json
{
  "User": {
    "user_group_id": 190,
    "email": "new.pilot@example.com",
    "base_id": 5,
    "supervisor_id": 170,
    "active": 1,
    "pilot": 1,
    "billing": 1,
    "self_booking_pic": 1,
    "expiration": null
  },
  "UserDetail": {
    "name": "Ann",
    "surname": "Brown",
    "country_id": 195,
    "phonecode": "+34",
    "phone": "600123456"
  },
  "PilotGroup": ["9b2c..."],
  "FlightType": ["12", "14"],
  "AttributedAircraft": ["45"]
}
```

* `User` fields accepted: `user_group_id`, `base_id`, `supervisor_id`, `email`, `active`, `pilot`, `billing`, `self_booking_pic`, `expiration` (Unix timestamp). The company is always the caller's.
* `UserDetail` fields accepted: `name`, `surname`, `dob`, `nationality`, `passport`, `companyid`, `crew_code`, `positions`, `phonecode`, `phone`, `phonecode2`, `phone2`, `public_phone`, `address`, `city`, `pc`, `country_id`, `birthcountry_id`, `timezone_id`, `color`, `emergency_contact`, `flight_hours`. The timezone defaults to the caller's.
* `PilotGroup`, `FlightType` and `AttributedAircraft` (optional) are lists of ids: the pilot groups, the flight types and the aircraft attributed to the new user. Only ids of your own company are kept; any other id is ignored. Besides these three lists, only the `User` and `UserDetail` records are read; any other key in the body is ignored.
* Password, two-factor method and notification preferences cannot be set here: they belong to the person's login.

#### Response

```json
{
  "success": true,
  "user_id": "125",
  "message": "New user created"
}
```

#### Validation Errors

```json
{
  "success": false,
  "user_id": null,
  "message": "New user could not be created",
  "errors": {
    "email": ["This email is already registered"]
  }
}
```

#### External Auditor accounts (`user_group_id: 250`)

Auditor accounts are always temporary, external, read-only. These rules are enforced server-side on both create and edit — they cannot be bypassed by the client:

* `pilot` is forced to `false`. Auditors never have flying privileges.
* `expiration` is **required** and must be no more than 90 days from the time of the request. Validation errors: `"Auditor accounts must have an expiration date"`, `"Expiration date must be in the future"`, `"Auditor accounts cannot be granted for more than 90 days from today"`.
* Two-factor authentication is forced to `EMAIL` — an auditor's credential can never be switched to `TOTP` or `OFF`, regardless of which endpoint attempts it.

```json
{
  "success": false,
  "user_id": null,
  "message": "New user could not be created",
  "errors": {
    "expiration": ["Auditor accounts cannot be granted for more than 90 days from today"]
  }
}
```

---

## Edit User

<mark style="color:green;">`POST`</mark> `/manager/users/edit.json`

Update an existing staff account (`PUT` is accepted too). The same External Auditor account validation described under **Create User** above applies here too. Pilot and student accounts are edited through [`POST /pilots/edit.json`](pilots.md#edit-pilot).

#### Request Body

```json
{
  "User": {
    "id": "123",
    "user_group_id": "110",
    "email": "john.doe@example.com",
    "base_id": "5",
    "active": 1,
    "expiration": null
  },
  "UserDetail": {
    "name": "John",
    "surname": "Doe",
    "crew_code": "JDO"
  }
}
```

* `User.id` and `User.user_group_id` are required (`400` otherwise). A user that is not a staff account of the caller's company, or is deleted, answers `404`.
* `User` fields written: `user_group_id`, `email`, `base_id`, `active`, `pilot`, `self_booking_pic`, `expiration`. Moving a user to a group from 150 to 299 sets `pilot` to `true`.
* `UserDetail` fields written: `name`, `surname`, `dob`, `phone`, `phone2`, `address`, `city`, `pc`, `passport`, `companyid`, `crew_code`, `positions`, `country_id`, `timezone_id`.
* **Role changes.** The caller can neither edit someone who outranks them nor give anyone, themselves included, a group more senior than their own: `403` `You are not authorized to assign that user group.`
* **Email changes.** A new address sets `email_status` to `unconfirmed`, moves the account to the login of that address and sends a confirmation email.
* Every change is recorded in the [account history](#account-history).

#### Response

```json
{ "result": true, "errors": [] }
```

On a validation failure `result` is `false` and `errors` holds the messages per field.

#### Crew code (`UserDetail.crew_code`)

Both **Create User** and **Edit User** accept `UserDetail.crew_code`, the operator's 3-letter crew code (3LC) printed in the [technical log](aircraft.md#technical-log-day) instead of the person's initials.

* 2 or 3 letters or digits. It is trimmed and stored in upper case (`"pkl"` is saved as `"PKL"`); anything else fails with `"The crew code must be 2 or 3 letters or digits."`.
* An empty string clears it, and the technical log goes back to the initials.
* Only these manager endpoints and [`POST /pilots/edit.json`](pilots.md#edit-pilot) write it for other people. From [`POST /users/edit.json`](users.md#edit-profile) only `user_group_id` 100, 105, 110, 120 and 150 can set their own code.
* Codes are not checked for uniqueness: two people can be given the same code.
* Changes are recorded in the account history under the `crew_code` field.

#### Positions (`UserDetail.positions`)

The positions a person holds in the organisation, for information only: they have no effect on permissions. Both **Create User** and **Edit User** accept them, and so does [`POST /pilots/edit.json`](pilots.md#edit-pilot).

* A string of up to ten codes separated by commas, for example `"head_of_training,safety_manager"`, or a list of codes. A code has 2 to 48 lower-case letters, digits or `_`; repeated and malformed codes are dropped.
* An empty string clears them (`null` when read). Leave the key out to keep the stored ones.
* A person cannot set their own from [`POST /users/edit.json`](users.md#edit-profile).
* Changes are recorded in the account history under the `positions` field.

---

## Delete User

<mark style="color:green;">`POST`</mark> `/manager/users/delete/{id}.json`

Delete a user account, in two steps. Company Administrators and Operations Managers only (`user_group_id` 100, 105; others get `400 Not authorized`). Nobody can delete their own account (`400`).

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | User ID |

**Step 1 — preview.** Without `confirm`, the call deletes nothing and returns what the account owns:

```json
{
  "userContent": {
    "Flights": 152,
    "Schedules": 40,
    "Bills": 12,
    "Students": 0,
    "Trainings": 2,
    "Subjects": 0,
    "SafetyReports": 1
  }
}
```

**Step 2 — delete.** Post the user id again as `confirm`:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| confirm | string | Yes | The same user id as in the path |

```json
{ "result": true, "user": { "id": "125", "active": true, "user_group_id": "190", "deleted": false } }
```

The account is deactivated and marked as deleted; its flights, bookings and other records are kept. `user` is the account as it was before the deletion. A user of another company answers `result: false`.

---

## Reset Two-Factor to Email

<mark style="color:green;">`POST`</mark> `/manager/users/reset_2fa.json`

Recovery for a user who lost the device holding their authenticator app (or passkey). Switches the user's sign-in back to emailed codes so they can log in and set up a new authenticator from their own profile.

What a reset does:

* Clears the authenticator app from the login and sets `two_factor` to `EMAIL`. The secret is never returned. Registered passkeys are kept, and the user can revoke them from their profile.
* Ends every session of that login on every device. The session making the call is kept.
* Emails the user that their two-factor authentication was reset, and by whom.
* Records `2fa_reset_email` in the user's account history.

The login is shared by every company the email address belongs to, so the reset applies to all of them.

#### Permissions

* Caller: **Company Administrator (100), Operations Manager (105), Compliance & Safety Manager (110) or Human Resources Manager (120)**. Anyone else gets `403`.
* Target: any user of the caller's own company (staff or crew) who does **not outrank** the caller (`user_group_id` greater than or equal to the caller's). Otherwise `403`.
* Refused with `403` (`This person also uses Flylogs with another organisation, ...`) when the target's login also has a profile in another company: one company's manager cannot change it for all of them. The person changes it from their own profile, or Flylogs support resets it.
* A manager nobody in their company can reset contacts Flylogs support.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| User.id | string | Yes | User ID |

```json
{ "User": { "id": "123" } }
```

#### Response

```json
{ "result": true }
```

| Status | When |
|--------|------|
| 400 | Not a `POST`/`PUT`, or `User.id` missing |
| 403 | Caller's role not allowed, the target outranks the caller, or the target also has a profile in another company |
| 404 | No such user in the caller's company |

---

## Resend Activation

<mark style="color:green;">`POST`</mark> `/manager/users/confirm.json`

Sends the activation email (with the sign-in instructions) to a user of the company again. Works for staff and crew accounts.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| user | string | Yes | User ID |

#### Response

```json
{ "result": true }
```

A missing `user` or a non-`POST` request is `400`; a user that is not in the caller's company, or is deleted, is `404`.

---

## Billing Pilots

<mark style="color:blue;">`GET`</mark> `/manager/bills/pilots.json`

<mark style="color:blue;">`GET`</mark> `/manager/bills/pilots/{aircraftId}.json`

The active users with billing enabled (pilots, and the caller), for billing screens. `user_group_id` 100–130. With an aircraft id, each entry also carries the user's hourly price for that aircraft, or `null` when none is set. See also [Bills](bills.md).

#### Response

```json
[
  { "id": "124", "name": "Jane Smith", "group": "190", "groupname": "Pilot", "price": "145.00" }
]
```
