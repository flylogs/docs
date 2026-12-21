---
audience: [developers]
plan: api
---

# Users

## User groups

`user_group_id` identifies the caller's role. Every access rule in this reference is expressed with it, so the values are listed here once. They are ordered from **most** to **least** privileged, which is what phrases like *Chief Pilot and above* mean throughout these pages: that role plus every role above it in this table.

| `user_group_id` | Role |
|---:|---|
| 1 | Flylogs Administrator *(internal Flylogs staff, never a customer account)* |
| 100 | Company Administrator |
| 105 | Operations Manager |
| 110 | Compliance & Safety Manager |
| 120 | Human Resources Manager |
| 130 | Financial Manager |
| 135 | Trainings Manager |
| 140 | Crew Scheduling |
| 145 | Flight Dispatcher |
| 150 | Chief Pilot |
| 170 | Flight Instructor |
| 175 | Theory Knowledge Instructor (training companies only, `school` and `club`; never more access than 170 — see [Trainings → Theory Knowledge Instructors](trainings.md#theory-knowledge-instructors-175)) |
| 180 | Captain |
| 190 | Pilot |
| 200 | Student Pilot |
| 240 | Cabin Crew (companies other than SPO) |
| 245 | Specialist (SPO companies only; same level and permissions as 240) |
| 250 | Auditor |
| 300 | Mechanic |

Note that a numerically **higher** `user_group_id` means **less** access. See [Account types](../company-management/account-types.md) for what each role can do in the application.


The endpoints on this page act on **the caller's own account** (the user an API key is bound to). Every role may call them unless stated otherwise. To manage other people's accounts see [Manager Users](manager-users.md) and [Pilots](pilots.md). All of them must be called with the `.json` extension; any other request is refused with `400 Only JSON requests allowed`.

## User Profile

<mark style="color:blue;">`GET`</mark> `/users/view.json`

<mark style="color:blue;">`GET`</mark> `/users/view/{userId}.json`

Retrieve the authenticated user's profile, including personal details, notification preferences and user group. With a `userId`, users with `user_group_id` ≤ 170 (Flight Instructor and above) read the profile of another user of their company; for every other role the id is ignored and their own profile is returned. A user that does not exist in the company answers `404`.

#### Response

```json
{
  "User": {
    "id": "1234",
    "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "active": true,
    "pilot": true,
    "self_booking_pic": true,
    "schedule_notify_all": false,
    "billing": true,
    "user_group_id": "190",
    "base_id": "5",
    "supervisor_id": null,
    "email": "pilot@example.com",
    "created": "1673778600",
    "expiration": null,
    "two_factor_onboarded": true,
    "two_factor": "EMAIL",
    "language": "en",
    "whatsapp": false,
    "newsletter": true,
    "alerts": true,
    "message_alerts": true
  },
  "UserDetail": {
    "id": "1234",
    "name": "John",
    "surname": "Doe",
    "licence_number": "ES.FCL.12345",
    "passport": "AB123456",
    "companyid": "EMP-001",
    "crew_code": "JDO",
    "dob": "1990-05-20",
    "phonecode": "+34",
    "phone": "600123456",
    "phonecode2": null,
    "phone2": "",
    "emergency_contact": "Jane Doe +34600654321",
    "public_phone": "",
    "address": "123 Airport Road",
    "pc": "28001",
    "city": "Madrid",
    "country_id": "195",
    "timezone_id": "85",
    "nationality": "Spanish",
    "birthcountry_id": "195",
    "photo": "https://static.flylogs.com/users/1234_1718000000.jpg",
    "flight_hours": "1250:30",
    "color": "#3498db",
    "lock_screen": true,
    "modified": "1741616520",
    "Timezone": { "id": "85", "name": "Europe/Madrid" }
  },
  "UserGroup": { "name": "Pilot", "id": "190" },
  "UserCredential": { "id": "13580", "two_factor": "EMAIL", "language": "en", "whatsapp": false, "newsletter": true, "alerts": true, "message_alerts": true }
}
```

* `created`, `expiration` and `UserDetail.modified` are Unix timestamps; `expiration` is `null` for an account that never expires.
* `UserDetail.flight_hours` (flight hours before Flylogs) is returned as `hours:minutes`.
* `UserDetail.photo` is a full URL, or a placeholder image when the user has no photo.
* `User.two_factor` is the second sign-in step: `OFF`, `EMAIL`, `TOTP` (authenticator app) or `PASSKEY`. `two_factor`, `language`, `whatsapp`, `newsletter`, `alerts` and `message_alerts` belong to the person's login, which is shared by every company the email address belongs to; they are copied into `User` for convenience. `two_factor_onboarded` is only returned on the caller's own profile.
* `User.two_factor_mandatory` (own profile only): `true` when two-factor authentication cannot be turned off for this person, because one of their profiles in **any** company is a manager (`user_group_id` ≤ 150) or a Mechanic (300).
* Called with an [API key](api-keys.md), `User.two_factor` is always `OFF` and `two_factor_mandatory` is `false`: two-factor authentication never applies to API keys.

---

## Edit Profile

<mark style="color:green;">`POST`</mark> `/users/edit.json`

Update the authenticated user's own profile. A deactivated user gets `404` (`Inactive users cannot edit their profile, please contact your administrator.`).

#### Request Body

```json
{
  "UserDetail": {
    "phonecode": "+34",
    "phone": "600123456",
    "address": "456 New Street",
    "city": "Barcelona",
    "country_id": "195",
    "timezone_id": "85"
  },
  "User": {
    "language": "en",
    "newsletter": 1,
    "alerts": 1,
    "message_alerts": 1,
    "schedule_notify_all": 0,
    "two_factor": "EMAIL",
    "current_password": "only when lowering two_factor"
  }
}
```

A `User` object is required (it may be empty); every field is optional — only include fields you want to update.

* **`UserDetail`** fields written: `name`, `surname`, `dob`, `licence_number`, `passport`, `phonecode`, `phone`, `phonecode2`, `phone2`, `public_phone`, `address`, `city`, `pc`, `flight_hours`, `country_id`, `timezone_id`, `nationality`, `birthcountry_id`, `lock_screen`. Anything else is ignored. For `user_group_id` > 150, `name`, `surname`, `passport`, `companyid` and `flight_hours` are ignored too: those are set by the company.
* **`UserDetail.crew_code`** (the 3-letter crew code) is written only when the caller is a Company Administrator, Operations Manager, Compliance & Safety Manager, Human Resources Manager or Chief Pilot (`user_group_id` 100, 105, 110, 120, 150), who may set their own code here. For everyone else it is ignored: the code is assigned by the operator through [`POST /pilots/edit.json`](pilots.md#edit-pilot) or [`POST /manager/users/edit.json`](manager-users.md#edit-user).
* **`User.email`** is not changed here; use [Change Email](#change-email).
* **`User.language`, `newsletter`, `alerts`, `message_alerts`** are saved on the login. A preference left out keeps its value.
* **`User.whatsapp`**: `0` or `false` turns WhatsApp notifications off. Turning them on needs a confirmation code, see [WhatsApp notifications](#whatsapp-notifications).
* **`User.self_booking_pic`** (pilots with `user_group_id` ≤ 170 only; ignored otherwise).
* **`User.schedule_notify_all`** (managers only, `user_group_id` < 151; ignored for other groups): when `1`, the user also receives the push/WhatsApp/email roster notification for every schedule booking, change and cancellation in their company, not only the ones where they are PIC, SIC or supervisor. It is stored per company account and defaults to `0`.
* **`User.two_factor`**: `EMAIL` is always accepted. `PASSKEY` needs at least one registered passkey, otherwise `EMAIL` is stored. `TOTP` is only kept when the authenticator app is already set up; it is switched on through [Authenticator app](#authenticator-app).
  * **Mandatory two-factor.** When any profile of the person, in any company, is a manager (`user_group_id` ≤ 150) or a Mechanic (300), `OFF` is refused with `{ "result": false, "two_factor_mandatory": true, "message": "Two-factor sign-in cannot be turned off. ..." }` and nothing in the request is saved. A login already stored as `OFF` is moved to `EMAIL` on its next save.
  * **Weaker method.** Moving to a weaker method (`TOTP` or `PASSKEY` to `EMAIL`, `EMAIL` to `OFF`) needs **`User.current_password`**. Without it, or with a wrong one, the answer is `{ "result": false, "password_required": true, "message": "Enter your current password to change your sign-in method." }` and nothing is saved. Wrong passwords count towards the [password check limit](#password-check-limit).
  * External Auditors stay on `EMAIL`, unless the same person also works for another company as something else and uses `TOTP` or `PASSKEY` there.
  * Called with an [API key](api-keys.md), `two_factor` is ignored.

Changes to personal details are recorded in the account history.

#### Response

```json
{
  "result": true,
  "data": { "language": "en", "newsletter": 1, "alerts": 1, "message_alerts": 1, "two_factor": "EMAIL" },
  "message": "Changes saved successfully"
}
```

`data` holds the login preferences as stored. On a validation failure:

```json
{
  "result": false,
  "message": "Changes could not be saved, try again please.",
  "errors": { "dob": ["Invalid date"] }
}
```

---

## Change Email

<mark style="color:green;">`POST`</mark> `/users/email.json`

Starts a change of the authenticated user's email address. **Nothing changes yet**: a link is sent to the new address, and the change is applied by [Confirm Email Change](#confirm-email-change) when that link is opened, within 6 hours. Until then the user keeps signing in with the current address.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| new_email | string | Yes | New email address |
| new_email_repeat | string | Yes | Must match `new_email` |
| password | string | Yes | Current account password |

#### Response

The answer is the same whether or not the new address already belongs to another account. When it does, its owner gets an email saying that nothing was changed, instead of a link.

```json
{
  "result": true,
  "message": "Check your mailbox at user@example.com and click the link to confirm the change. Until then you keep signing in with your current email."
}
```

#### Errors

| Status | Condition |
|--------|-----------|
| 400 | Missing fields, same email as current, or emails don't match |
| 404 | Wrong password |
| 429 | Too many wrong passwords, see [Password check limit](#password-check-limit) |

---

## Confirm Email Change

<mark style="color:green;">`POST`</mark> `/users/confirm_email_change.json`

Public (no session needed): the target of the link sent by [Change Email](#change-email). Body: `token` (from the link `https://neo.flylogs.com/confirm-email-change/{token}`).

The token is valid for 6 hours, and only while the account still has the old address and the same login. The new address must still be free. On success, every profile of the person (all companies) moves to the new address, marked as confirmed, and the old address is told by email.

```json
{ "result": true, "message": "Your email is now user@example.com. Sign in with it from now on." }
```

An expired, altered or already superseded link answers `{ "result": false, "message": "This link is not valid any more. Change your email again from your profile." }`. Opening a link again after it was applied answers `result: true`.

---

## Change Password

<mark style="color:green;">`POST`</mark> `/users/password.json`

Change the authenticated user's password. The password belongs to the login, so it changes for every company the email address belongs to. Every other session of the login is closed, and the user is told by email (and WhatsApp, when enabled).

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| password | string | Yes | Current password |
| newpassword | string | Yes | New password: at least 6 characters, at least one digit, different from the current one |
| newpasswordrepeat | string | Yes | Confirm new password |

#### Response

```json
{
  "result": true,
  "currentUser": {
    "User": { "id": "1234", "email": "pilot@example.com" },
    "UserDetail": { "name": "John", "phonecode": "+34", "phone": "600123456" },
    "UserCredential": { "whatsapp": false }
  }
}
```

#### Errors

`400` with a message for a missing field, a new password equal to the current one, a confirmation that does not match, a password that is too short or has no digit, or a wrong current password (`Incorrect password!`). `429` after too many wrong passwords, see [Password check limit](#password-check-limit).

---

## Check Password

<mark style="color:green;">`POST`</mark> `/users/check.json`

Confirms the current password before a sensitive step, without signing in again. Body: `password`. Answers `{ "result": true }` or `{ "result": false }`; a missing password is `400`.

### Password check limit

Every check of the current password (`/users/check.json`, `/users/email.json`, `/users/password.json`, and lowering `two_factor` in `/users/edit.json` or `/users/two_factor_setup.json`) counts towards one limit per user: after **10 wrong passwords within 15 minutes**, these calls answer `429` with a `Retry-After` header (seconds), even with the right password, until the 15 minutes have passed.

---

## Signature

<mark style="color:blue;">`GET`</mark> `/users/signature.json`

Returns the caller's stored signature image (a data URL string), or `null`.

<mark style="color:green;">`POST`</mark> `/users/signature.json`

Saves it. Body: `signature` (string, or `null` to clear it). Answers `{ "result": true, "message": "Signature saved successfully" }`.

---

## Profile Photo

<mark style="color:green;">`POST`</mark> `/users/photo.json`

<mark style="color:green;">`POST`</mark> `/users/photo/{userId}.json`

Uploads a profile photo as `multipart/form-data`, file field **`logo`**: PNG, JPEG or GIF, at most about 8 MB. It is rotated to its EXIF orientation and resized to 160 × 160. With a `userId`, users with `user_group_id` ≤ 170 change the photo of another user of their company; for other roles the id is ignored.

```json
{ "result": { "url": "https://static.flylogs.com/users/1234_1718000000.jpg", "expiration": null, "encryption": "AES256" }, "file": "https://static.flylogs.com/users/1234_1718000000.jpg", "error": null, "face": null }
```

On failure `result` is `false` and `error` holds the reason. `face` is the detected face position, for JPEG uploads to the caller's own profile.

<mark style="color:green;">`POST`</mark> `/users/removePhoto.json`

<mark style="color:green;">`POST`</mark> `/users/removePhoto/{userId}.json`

Removes the photo. With a `userId`, users with `user_group_id` ≤ 150 remove another user's photo; for other roles the id is ignored. Answers `{ "result": true, "error": null }`.

---

## Menu Badges

<mark style="color:blue;">`GET`</mark> `/users/badges.json`

What is waiting on the caller, one count per section of the app menu. Always about the caller only.

```json
{
  "badges": {
    "flight_drafts": 2,
    "schedule_pending": 1,
    "signatures_pending": 0,
    "safety_actions_open": 3,
    "flight_authorizations_pending": 0,
    "documents_to_read": 1
  }
}
```

| Field | Counts |
|-------|--------|
| flight_drafts | The caller's flights still in draft |
| schedule_pending | Bookings waiting for the caller to accept them |
| signatures_pending | Records waiting for the caller's signature, unsigned class registers included |
| safety_actions_open | Open safety actions assigned to the caller (`0` on plans without Safety) |
| flight_authorizations_pending | Flight authorization requests waiting for the caller as a signer |
| documents_to_read | Documents the caller still has to read |

---

## Two-factor authentication

### Authenticator app

<mark style="color:blue;">`GET`</mark> `/users/authenticator.json`

Starts setting up an authenticator app for the caller's own login. A new secret is generated and returned with its QR code, ready to scan. **Nothing is stored**: the current method stays until the `POST` below confirms a code. Called with an [API key](api-keys.md), both `GET` and `POST` answer `403` (`Sign-in protection cannot be changed with an API key.`).

```json
{
  "secret": "JBSWY3DPEHPK3PXP",
  "qrCodeUrl": "data:image/svg+xml;base64,PHN2ZyB...",
  "otpauthUrl": "otpauth://totp/Flylogs:pilot%40example.com?secret=JBSWY3DPEHPK3PXP&issuer=Flylogs"
}
```

`qrCodeUrl` is the QR code itself as an image (a `data:` URI you can put in an `<img src>`). It is generated by Flylogs; the secret is never sent to another service. `otpauthUrl` is the text the QR code holds, to draw it yourself or hand to an authenticator app.

<mark style="color:green;">`POST`</mark> `/users/authenticator.json`

Finishes it. Body: `code` (6 digits from the app) and `secret` (from the `GET`). A valid code switches the login to `TOTP` and answers `{ "result": true }`; a wrong one is `400 Invalid code`. A login whose only profiles are External Auditor stays on `EMAIL`; when the same person also has a non-auditor profile in another company, `TOTP` is kept.

### First sign-in choice

<mark style="color:green;">`POST`</mark> `/users/two_factor_setup.json`

Stores the method chosen on the first-sign-in screen and marks it as done. Body: `two_factor` = `EMAIL`, `TOTP` or `PASSKEY`. `TOTP` and `PASSKEY` are accepted only once they work (authenticator set up, a passkey registered); otherwise the answer is `400` with `result: false`, `Finish setting up this method first, or choose the email code.` and the current `two_factor`. Two-factor authentication cannot be turned off here, and an [API key](api-keys.md) caller gets `403`. Once the login has finished this screen before, moving to a weaker method (`TOTP` or `PASSKEY` to `EMAIL`) also needs `password` (the current password); without it the answer is `400` with `result: false`, `password_required: true`, `Enter your current password to change your sign-in method.` and the current `two_factor`.

```json
{ "result": true, "message": "Your sign-in protection is set up.", "two_factor": "PASSKEY" }
```

### Passkeys

| Endpoint | Description |
|---|---|
| <mark style="color:blue;">`GET`</mark> `/users/webauthn_register_options.json` | WebAuthn creation options for a new passkey on the caller's login. The challenge is valid for 5 minutes |
| <mark style="color:green;">`POST`</mark> `/users/webauthn_register_verify.json` | Body `clientDataJSON`, `attestationObject` (base64url) and optional `nickname` (64 characters). Answers `true`; a failed check is `400` |
| <mark style="color:blue;">`GET`</mark> `/users/webauthn_credentials.json` | The caller's passkeys: array of `{ "id", "nickname", "last_used", "created", "attestation_fmt" }` (Unix timestamps) |
| <mark style="color:green;">`POST`</mark> `/users/webauthn_revoke/{id}.json` | Deletes one of the caller's passkeys (`DELETE` accepted too). Answers `true` |

Passkey registration needs a browser or device that performs the WebAuthn ceremony; it cannot be completed from a server-side integration.

---

## WhatsApp notifications

<mark style="color:green;">`POST`</mark> `/users/whatsapp.json`

Turns on WhatsApp notifications in two calls. Without a body, a confirmation code is sent by WhatsApp to the phone number in the profile (`phonecode` + `phone`); with no phone number on file the answer is `result: false`. Then post `code` to confirm:

```json
{ "result": true, "message": "WhatsApp notifications enabled successfully." }
```

A wrong code answers `result: false`, `Invalid code, please try again.` To turn them off, post `User.whatsapp = 0` to [Edit Profile](#edit-profile).

---

## Login History

<mark style="color:blue;">`GET`</mark> `/users/logins.json`

Recent sign-ins (10 per page, newest first; `?page=2` for more) and the sessions still open on the caller's account.

#### Response

```json
{
  "logins": [
    {
      "UserLogin": {
        "id": "626649",
        "city": "Barcelona",
        "browser": "Google Chrome 152.0.0.0 - Mac",
        "country": "ES",
        "provider": "AS12479 Example ISP",
        "ip": "192.0.2.10",
        "modified": "1788513386"
      }
    }
  ],
  "sessions": [
    {
      "UserSession": {
        "id": "2a943ea564d015bedb10b7a8ab90b4e8",
        "device": "Chrome / macOS",
        "ip": "192.0.2.10",
        "expires": "1796767339",
        "modified": "1796162539",
        "city": "Barcelona",
        "country": "ES"
      }
    }
  ],
  "currentSession": "2a943ea564d015bedb10b7a8ab90b4e8"
}
```

#### Fields

| Field | Type | Description |
|-------|------|-------------|
| logins | array | Recent sign-ins. `country` is the ISO code, `provider` the network the sign-in came from, `modified` a Unix timestamp |
| sessions | array | Sessions that have not expired. `expires` and `modified` are Unix timestamps; `city` and `country` come from an earlier sign-in from the same IP, or `null` |
| currentSession | string | Session id of the current request (with an API key, an id that matches none of the sessions) |

---

## Close Session

<mark style="color:green;">`POST`</mark> `/users/closesession/{sessionId}.json`

Terminate one of the caller's own sessions (remote logout). Answers `{ "result": true }`; a session that is not the caller's is `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| sessionId | string | Session ID to terminate |

---

## User Groups

<mark style="color:blue;">`GET`</mark> `/users/user_groups.json`

All user groups (roles) except Flylogs Administrator, as a map of `id → name`.

<mark style="color:blue;">`GET`</mark> `/users/user_groups/1.json`

Staff groups only (`user_group_id` < 150).

The list depends on the company type: 175 (Theory Knowledge Instructor) is only listed for `school` and `club` companies, 245 (Specialist) only for `spo` companies and 240 (Cabin Crew) for the others.

#### Response

```json
{
  "100": "Company Administrator",
  "105": "Operations Manager",
  "110": "Compliance & Safety Manager",
  "190": "Pilot",
  "200": "Student Pilot"
}
```

---

## Countries

<mark style="color:blue;">`GET`</mark> `/users/countries.json`

List all countries. Returns a map of `id → name`. Public: no key needed.

#### Response

```json
{
  "1": "Afghanistan",
  "195": "Spain",
  "230": "United States"
}
```

---

## Timezones

<mark style="color:blue;">`GET`</mark> `/users/timezones.json`

List all timezones, sorted by name. Returns a map of `id → IANA timezone name`. Public: no key needed.

#### Response

```json
{
  "1": "Pacific/Midway",
  "85": "Europe/Madrid",
  "160": "America/New_York"
}
```

---

## Languages

<mark style="color:blue;">`GET`</mark> `/users/languages.json`

The languages a user can choose, as a map of `locale → name` (for example `{ "en": "English", "es": "Español" }`). Public: no key needed.

---

## Organizations

<mark style="color:blue;">`GET`</mark> `/users/organizations.json`

List all companies the authenticated person belongs to (every company where their email address has an account).

#### Response

Returns a map keyed by company ID:

```json
{
  "5eb83b98-16a8-4e19-aa62-603bb22030ad": {
    "id": "1234",
    "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "active": true,
    "group": "Pilot",
    "name": "Acme Flight School",
    "color": "#3498db",
    "logo": "https://static.flylogs.com/companies/logo.jpg"
  }
}
```

`id` is the person's user id in that company and `group` the name of their role there. `active` is `false` for a deactivated company, and for a company that has restricted employee access when the person's role is below Operations Manager.

---

## Switch Organization

<mark style="color:blue;">`GET`</mark> `/users/switch/{companyId}.json`

Moves the current session to another company the person belongs to. The session token stays the same: keep using it. Applies to session tokens of the Flylogs apps; an API key is always bound to one user of one company.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| companyId | string | Target company ID, one of the keys of [Organizations](#organizations) |

#### Response

```json
{
  "result": true,
  "two_factor": "OFF",
  "message": "",
  "email_status": "confirmed",
  "user_id": 5678,
  "active": true,
  "token": "2a943ea564d015bedb10b7a8ab90b4e8"
}
```

`user_id` is the person's user id in the target company. Switching to the company the session is already in answers `false`. A company the person does not belong to is `400` (`Company not found in user organizations`), and a session whose login changed since it signed in is `403` (`Please log in again to switch organizations.`).

{% hint style="warning" %}
The company belongs to the session, not to the browser tab: every tab or device that shares the token follows the switch.
{% endhint %}
