---
audience: [developers]
plan: api
---

# Company

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

## Company Settings

<mark style="color:blue;">`GET`</mark> `/companies/settings.json`

Retrieve the company profile, theme, operational settings and billing configuration of the caller's company. Every role may call it; the Flylogs apps load it once at sign-in.

#### Response

```json
{
  "Company": {
    "id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "name": "Acme Flight School",
    "slug": "acme",
    "disabled": false,
    "api": true,
    "plan": "premium",
    "type": "school",
    "rules": "easa",
    "plan_effective": "premium",
    "trial": false
  },
  "CompanyTheme": {
    "logo": "https://...",
    "color": "#3498db",
    "id": 42
  },
  "CompanyDetail": {
    "id": 42,
    "currency": "EUR",
    "icao": "LEMD",
    "phone": "+34 910 000 000",
    "city": "Madrid",
    "timezone_id": 85,
    "country_id": 195,
    "zip": "28001",
    "Timezone": {
      "id": 85,
      "name": "Europe/Madrid",
      "description": "Central European Time",
      "offset_hours": "1",
      "offset": "+01:00",
      "country_iso": "ES"
    },
    "Country": {
      "id": 195,
      "name": "Spain",
      "iso2": "ES"
    }
  },
  "CompanySetting": {
    "id": 42,
    "company_id": "42",
    "flight_timezone_id": 90,
    "date_format": "DD-MM-YYYY",
    "time_format": "24",
    "duration_format": "time",
    "aoc": false,
    "extracrew": false,
    "cabincrew": false,
    "max_duty_hours": "14:00",
    "max_flight_hours_year": 900,
    "aircraft_report_without_flight": true,
    "aircraft_grounding_enforced": true,
    "fuel_uplift_unit": "l",
    "FlightTimezone": {
      "id": 90,
      "name": "Atlantic/Canary",
      "description": "Western European Time",
      "offset_hours": "0",
      "offset": "+00:00",
      "country_iso": "ES"
    }
  },
  "CompanyBillingSetting": {
    "id": 42,
    "company_id": "42",
    "enabled": true,
    "billed_person": "pic",
    "tax": 21,
    "send_notification": true,
    "bill_notes": "Account holder: My FTO\nIBAN: NL00 BANK 0123 4567 89",
    "stripe_public_key": "pk_...",
    "stripe": true
  }
}
```

* `Company.plan` is the plan the company pays for (`free`, `club`, `premium`, `unlimited`). `plan_effective` is the plan features are unlocked by: during a trial it is `premium`, and `trial` is `true`.
* `Company.slug` is the company's own sign-in address (`/login/{slug}`, see [Branding](#branding)). `Company.rules` is the regulatory framework the company works under: `easa`, `faa`, `caa` or `oaci`.
* `Company.api` is `true` once the API add-on was bought (or enabled on Unlimited). It stays `true` on a downgrade; whether keys work right now also depends on the plan (see [Authentication](authentication.md#error-responses)).
* Integration tokens are never returned by this endpoint.

`CompanyBillingSetting.send_notification` is no longer used: receipts are emailed according to the kind of bill, not a company setting.

`CompanyBillingSetting.stripe` (boolean) is `true` when pilots can pay their balance by card ([`POST /bills/pay.json`](bills.md#pay-balance-by-card)): a valid publishable key and secret key of the same mode are stored. The secret key is never returned by this endpoint. In `GET /manager/companies/settings.json` it comes back as a mask (`••••…`) with `stripe_secret_set: true`. `stripe_secret_rejected` (boolean) is `true` when Stripe has refused the stored secret key since it was saved (expired, rolled, revoked, or a restricted key without the Checkout Sessions permission); it goes back to `false` when a new key is saved or Stripe accepts the key again. It is read-only: a posted value is ignored. Posting the mask back keeps the stored key, an empty value removes it, and a new `sk_`/`rk_` key replaces it after Stripe accepts it. Anything else is refused with `{"save": false, "message": "..."}` before any setting is saved. The billing row is always the caller's own company's: posted `id`/`company_id` are ignored.

`CompanyBillingSetting.bill_notes` (string | null, max 2,000 characters) is the free text printed at the bottom of every bill the company issues: bank details and payment instructions. Plain text with `\n` line breaks, no HTML. It is saved through `POST /manager/companies/settings.json` as `data[CompanyBillingSetting][bill_notes]` (company managers only) and returned on every bill by `GET /bills/view/{id}.json` under `Client.Company.CompanyBillingSetting.bill_notes`.

#### Company type

`Company.type` is one of:

| `type` | Shown as | Behaves as |
|---|---|---|
| `gen` | Non-commercial operator (NCC / NCO) | Operator |
| `aoc` | Commercial air transport (AOC) | Operator |
| `school` | Training organisation (ATO / DTO) | Training |
| `club` | Aeroclub / flying club | Training |
| `spo` | Specialised operations (SPO) | Specialised operations |

`gen` and `aoc` behave the same way, and so do `school` and `club`: wherever this documentation says a rule applies to schools, it applies to clubs too. `club` was added in December 2026; a client that switches on `type` should treat an unknown value like `gen`.

#### CompanyDetail — training organisation fields

Present on both `GET /companies/settings.json` and `GET /manager/companies/preferences.json`, saved through `POST /manager/companies/preferences.json` as `data[CompanyDetail][...]` (Company Administrators / Operations Managers only, like the rest of the preferences form).

| Field | Type | Description |
|-------|------|-------------|
| `legal_name` | string \| null | Legal entity name printed on course completion certificates; falls back to `Company.name`. |
| `approval_type` | string \| null | e.g. `ATO`, `DTO`. |
| `approval_reference` | string \| null | e.g. `ES.ATO.123`. |
| `regulatory_basis` | string \| null | Default regulatory basis; `trainings.regulatory_basis` overrides it per course. |
| `certificate_prefix` | string \| null | Substituted for `{prefix}`. |
| `certificate_pattern` | string | Certificate number pattern. Tokens `{prefix}` `{year}` `{seq}` `{seq:N}`; must contain a `{seq}` token (validation error otherwise). Default `{prefix}{year}-{seq:4}`. |
| `certificate_next_number` | int ≥ 1 | The sequence the next issued certificate receives. Bumped atomically by the certificate endpoint (`LAST_INSERT_ID()`), never by NEO. |

#### Key Settings Fields

| Field | Values | Description |
|-------|--------|-------------|
| date_format | `YYYY-MM-DD`, `DD-MM-YYYY`, `MM-DD-YYYY` | Display format for dates |
| time_format | `12`, `24` | 12-hour or 24-hour time |
| duration_format | `decimal`, `time` | Flight time as `1.5` or `1:30` |
| flight_timezone_id | timezone id or `null` | Timezone used **only** for flight times (list, view, form). `null` = use the company timezone (`CompanyDetail.timezone_id`). |
| aoc | boolean | Air Operator Certificate holder |
| extracrew | boolean | Extra crew member tracking enabled |
| cabincrew | boolean | Cabin crew tracking enabled |

{% hint style="info" %}
**Aircraft defects.** `aircraft_report_without_flight` (default `true`): every user may create an [aircraft report](aircraft-reports.md#access-control) with no `flight_id`; `false` keeps that to `user_group_id` ≤ 150, 300 and the aircraft's managers. `aircraft_grounding_enforced` (default `true`): an open report marked `GROUNDED` blocks crew bookings and all dispatch, and only maintenance may release it; `false` makes `GROUNDED` informative only (see [Grounded aircraft](aircraft-reports.md#grounded-aircraft)). Both are saved with the other settings through `POST /manager/companies/settings.json` as `CompanySetting[...]`.

**Fuel uplift unit.** `fuel_uplift_unit` (`l`, `usgal`, `impgal`, `kgs`, `lbs`, or `null`) is the unit the company uplifts (buys) fuel in, for the whole fleet: uplifts (`Flight.fuel`, `FlightLeg.fuel`), refuellings and fuel used are in it. `null` (or `""` on save) = each aircraft uplifts in its own gauge unit, `Aircraft.fuel_tracking`. An aircraft whose gauge unit and this unit are a weight and a volume needs its `fuel_type` (see [Aircraft → Fuel units](aircraft.md#fuel-units)).

**Flight timezone.** When `flight_timezone_id` is set, the resolved `CompanySetting.FlightTimezone` object is returned (same shape as `CompanyDetail.Timezone`). Flight wall-clock times (`offblocks_time`, `takeoff_time`, `landing_time`, `onblocks_time`) and the flight `date` in the [Flights API](flights.md) are interpreted and formatted in this zone; when it is `null`/absent, the company timezone is used. Schedules and trainings always use the company timezone.
{% endhint %}

---

## Manager Company Settings

<mark style="color:blue;">`GET`</mark> `/manager/companies/settings.json`

<mark style="color:green;">`POST`</mark> `/manager/companies/settings.json`

The **Company Settings** page: operational settings, training settings, billing settings, the permissions per role and the integrations stored with them. Company Administrators, Operations Managers and Compliance & Safety Managers (`user_group_id` 100, 105, 110).

Only Company Administrators and Operations Managers (`user_group_id` 100, 105) can change the permissions. From any other role, a request that carries `CompanyPermission` answers `403` and saves nothing, and the three earlier permission fields are ignored while the rest of the settings is saved. See [Saving permissions](#saving-permissions).

#### Response (GET)

```json
{
  "CompanySetting": {
    "id": 42,
    "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "date_format": "DD-MM-YYYY",
    "time_format": "24",
    "schedule_self_default_slot_time": "1:00",
    "airbly_enabled": false,
    "airbly_group_key": "",
    "airbly_has_key": false,
    "airbly_allowed": true,
    "flysto_enabled": false,
    "flysto_token": "",
    "flysto_has_key": false,
    "flysto_allowed": true,
    "cloudahoy_enabled": false,
    "cloudahoy_token": "",
    "cloudahoy_has_key": false,
    "cloudahoy_allowed": true,
    "spidertracks_enabled": false,
    "spidertracks_connected": false,
    "spidertracks_allowed": true,
    "training_exam_score": 75
  },
  "TrainingOrganisation": {
    "legal_name": "Acme Flight School S.L.",
    "approval_type": "ATO",
    "approval_reference": "ES.ATO.123",
    "regulatory_basis": null,
    "certificate_prefix": "ACME",
    "certificate_pattern": "{prefix}{year}-{seq:4}",
    "certificate_next_number": 18
  },
  "CompanyBillingSetting": {
    "enabled": true,
    "billed_person": "pic",
    "stripe_public_key": "pk_live_...",
    "stripe_private_key": "••••••••",
    "stripe_secret_set": true,
    "stripe_secret_rejected": false,
    "bill_notes": "IBAN: NL00 BANK 0123 4567 89"
  },
  "CompanyIpAddress": { "id": 3, "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad", "address": "192.0.2.10" },
  "CompanyPermissionFlightCreate": { "190": true, "200": true },
  "CompanyPermissionFlightConfirm": { "190": true },
  "CompanyPermissionFlightEdit": {},
  "CompanyPermissionCatalog": [
    {
      "key": "Flight.create",
      "area": "flights",
      "configurable": [120, 130, 135, 140, 145, 150, 170, 175, 180, 190, 200, 240, 245, 250, 300],
      "default": [],
      "always": [110]
    }
  ],
  "CompanyPermissionMatrix": {
    "Flight.create": {
      "120": false, "130": false, "135": false, "140": false, "145": false, "150": false, "170": false, "175": false,
      "180": false, "190": true, "200": true, "240": false, "245": false, "250": false, "300": false
    }
  }
}
```

(`CompanySetting` is trimmed here: it carries every company setting. `CompanyPermissionCatalog` and `CompanyPermissionMatrix` show one permission: they carry one entry for every permission the company can set, in the same shape. Read the keys from the catalog and do not assume a fixed list: permissions are added over time.)

* `CompanySetting` is the whole settings row. The self-booking slot lengths (`schedule_self_default_slot_time`, `schedule_self_min_slot_time`, `schedule_self_max_slot_time`) come back as `hours:minutes`.
* Integration secrets are never returned: `airbly_group_key`, `flysto_token` and `cloudahoy_token` come back as a mask (`••••`) when one is stored, with `*_has_key: true`. `*_allowed` says whether the company's plan includes the integration (Airbly and Spidertracks: Premium and Unlimited).
* `TrainingOrganisation` is the block described under [training organisation fields](#companydetail-training-organisation-fields).
* `CompanyIpAddress` is the first entry of the IP whitelist, absent when the list is empty.
* `CompanyPermissionCatalog` lists every permission the company can set. Each entry has the permission `key`, the `area` it belongs to (for example `flights`, `safety`, `forms`, `trainings`, `schedule`, `documents` or `certificates`; it groups the permissions on the settings page), `configurable` (the roles, by `user_group_id`, it can be set for), `default` (the roles that have it while the company has not set it) and `always` (the roles that have it whatever the company set: for example Compliance & Safety Managers, `user_group_id` 110, for the three flight permissions, and Auditors, `user_group_id` 250, for `SafetyReport.readAll` and `Training.students.all`; an empty list for most permissions). The entries of the `trainings` area are listed on every plan; the trainings endpoints they apply to need the Premium or Unlimited plan. The entries of the `schedule` area are listed on every plan too; the schedule is part of the Club Essentials, Premium and Unlimited plans. The permissions documented so far are listed under [Company Permissions](#company-permissions). A role in `always` is not in `configurable` and not in the matrix. Company Administrators and Operations Managers (`user_group_id` up to 105) always have every permission, so they are never listed.
* An entry may also carry `overlay`: `{ "setting": "schedule_allow_fi_management", "types": [145, 150, 170] }`. While that company setting (a `CompanySetting` field) is on, the roles in `types` hold the permission whatever the company set for them, in every server check and in [`GET /companies/permissions.json`](#company-permissions); NEO shows their cells ticked and locked. Entries without an overlay have no `overlay` field. Today only `Schedule.bookings.manage` (`types` 145, 150, 170) and `Schedule.board.drafts` (`types` 140, 145, 150, 170) carry one, both on **FI Schedule Management** (`schedule_allow_fi_management`).
* `CompanyPermissionMatrix` holds the current value of every permission for each of its configurable roles: permission key, then `user_group_id`, then `true` (allowed) or `false` (not allowed). It is the company's own value (stored, or the default) without the overlay: a role locked by an overlay shows the value it gets back when the setting is switched off.
* `CompanyPermissionFlightCreate`, `…Confirm` and `…Edit` list the roles (`user_group_id`) allowed to create, confirm and edit flights. They carry the same answers as the matrix for `Flight.create`, `Flight.confirm` and `Flight.edit`, and stay supported. A role that always has a permission may or may not appear in them: for those roles, read `always` in the catalog.

#### Saving (POST)

Post any of these blocks; each block that is present is saved, the others are left alone.

| Block | Notes |
|-------|-------|
| `CompanySetting[...]` | Company settings. Ignored keys: `id`, the accountable manager and audit documents (saved by the [audit settings](audits.md#settings)), Spidertracks tokens (set by the [Spidertracks connection](#spidertracks)). The Airbly key, FlySto token and CloudAhoy token are write-only: post the mask back (or nothing) to keep the stored value, a new value to replace it. A new FlySto or CloudAhoy token is checked with that service before anything is saved; `flysto_token_clear` / `cloudahoy_token_clear` remove the token. Integrations the plan does not include are switched off |
| `TrainingOrganisation[...]` | The training organisation fields, validated before saving (`certificate_pattern` must contain `{seq}`) |
| `CompanyBillingSetting[...]` | Billing settings and the Stripe keys for card payments, see [Company Settings](#company-settings) |
| `CompanyPermission[<key>][<group>]` | `1`/`0` for one permission key and one `user_group_id`, both taken from `CompanyPermissionCatalog`. Only the roles sent are changed; the others keep their value. Company Administrators and Operations Managers only: from any other role the request answers `403` and nothing is saved. See [Saving permissions](#saving-permissions) |
| `CompanyPermissionFlightCreate[<group>]`, `CompanyPermissionFlightConfirm[<group>]`, `CompanyPermissionFlightEdit[<group>]` | The earlier fields for the three flight permissions, still supported: `1`/`0` per `user_group_id`. Only the roles sent are changed. Company Administrators and Operations Managers only: from any other role these fields are ignored and the other blocks are saved |
| `CompanyIpAddress[]` | The IP whitelist, replaced as a whole |
| `Company[disabled]` | `1` restricts employee access to the company (see [Organizations](users.md#organizations)) |

```json
{ "save": true }
```

A refused Stripe key, FlySto or CloudAhoy token, or training organisation block answers `{ "save": false, "message": "..." }` and nothing is saved.

#### Saving permissions

Only Company Administrators and Operations Managers (`user_group_id` 100, 105) can change permissions. Send one field per permission and role, as form data:

```
data[CompanyPermission][Flight.create][190]=1
data[CompanyPermission][Flight.create][200]=0
data[CompanyPermission][Flight.edit][170]=1
data[CompanyPermission][Audit.manage][135]=1
data[CompanyPermission][Training.students.all][170]=0
```

* The key and the role must come from `CompanyPermissionCatalog`: the key from `key`, the role from that entry's `configurable` list.
* The value is `1` (allowed) or `0` (not allowed).
* A role that is not sent keeps its current value, so one switch can be saved on its own.
* An unknown permission key, a role the permission cannot be set for, or any other value answers `400` with a message, and nothing in the request is saved, the other blocks included.
* `CompanyPermissionFlightCreate[<group>]`, `CompanyPermissionFlightConfirm[<group>]` and `CompanyPermissionFlightEdit[<group>]` keep working for the three flight permissions. When a request sends the same permission and role both ways, the `CompanyPermission` value is the one saved.
* A cell locked by an overlay (its role is in the entry's `overlay.types` and the setting is on) is ignored: it is neither stored nor recorded as a change, and the rest of the request is saved. The lock is read after the `CompanySetting` block of the same request is saved, so a request that switches **FI Schedule Management** on ignores the locked cells it sends, and one that switches it off stores them.
* From any other role, a request that carries `CompanyPermission` answers `403` and nothing in the request is saved, the other blocks included.
* From any other role, `CompanyPermissionFlightCreate`, `CompanyPermissionFlightConfirm` and `CompanyPermissionFlightEdit` are ignored: the permissions stay as they are, and the rest of the settings in the request is saved as usual.

---

## Getting Started Checklist

<mark style="color:blue;">`GET`</mark> `/manager/companies/onboarding.json`

The getting-started checklist and trial status shown on the Home page of a new company. Company Administrators and Operations Managers (`user_group_id` 100, 105).

```json
{
  "onboarding": {
    "type": "school",
    "created": 1796942050,
    "trial": { "active": true, "ends": 1799534050, "days_left": 30 },
    "steps": [
      { "key": "aircraft", "done": false, "count": 0 },
      { "key": "people",   "done": false, "count": 0 },
      { "key": "booking",  "done": false, "count": 0 },
      { "key": "flight",   "done": false, "count": 0 },
      { "key": "training", "done": false, "count": 0 }
    ],
    "complete": false,
    "call_url": null
  }
}
```

Unlike most endpoints, numbers and booleans here are JSON numbers and booleans. `created` and `trial.ends` are Unix timestamps (UTC); `trial.ends` is the end of the 30-day trial counted from `created`; `trial.days_left` is `0` when the trial is not active. The fifth step is `training` (training courses) for training organisations and `documents` for every other company type. `people` counts the users of the company other than its Company Administrators. `call_url` is a link to book a setup call, or `null`.

## Company Information

<mark style="color:blue;">`GET`</mark> `/manager/companies/preferences.json`

<mark style="color:green;">`POST`</mark> `/manager/companies/preferences.json`

The **Company Information** page: name, type, address, timezone, currency, VAT number, logo and theme colour, and the [training organisation fields](#companydetail-training-organisation-fields). Company Administrators and Operations Managers (`user_group_id` 100, 105).

`GET` answers `{ "company": { "Company": {...}, "CompanyDetail": {...}, "CompanyTheme": {...} } }`.

`POST` accepts, as form data (`multipart/form-data` when a logo is sent):

| Block | Fields |
|-------|--------|
| `Company` | `name`, `type`, `rules`, `locale` |
| `CompanyDetail` | `description`, `url`, `address`, `zip`, `city`, `state`, `country_id`, `timezone_id`, `currency`, `icao`, `phone`, `vat_number`, `legal_name`, `approval_type`, `approval_reference`, `regulatory_basis`, `certificate_prefix`, `certificate_pattern`, `certificate_next_number` |
| `CompanyTheme` | `color`, and `logo` as an uploaded file (PNG, JPEG or GIF) |

Other fields are ignored. Success answers `{ "result": true, "message": "Changes were saved" }`. A validation error answers `422` with `result: false` and `errors` keyed `Model.field`:

```json
{ "result": false, "message": "The changes could not be saved.", "errors": { "CompanyDetail.certificate_pattern": ["The certificate number pattern must contain {seq} or {seq:N}."] } }
```

An unsupported logo file answers `422` with `The uploaded file as a non supported format.`

### Validate VAT number

<mark style="color:green;">`POST`</mark> `/manager/companies/validate_vat.json`

Body: `vat_number`. Checks the number against the official register of the company's country. Answers `{ "check": true }` or `{ "check": false }`. `user_group_id` 100–130.

---

## Operating Hours

<mark style="color:blue;">`GET`</mark> `/manager/companies/operating_hours.json`

The company's opening windows: the recurring weekly rows for every scope (the company default and each base) plus the date overrides between 7 days ago and 365 days ahead. Every role may read it (booking screens need it); only Company Administrators and Operations Managers may change it.

Kept out of `/companies/settings.json` on purpose: overrides accumulate indefinitely and that payload is cached client-side on every login.

#### Response

```json
{
  "rows": [
    { "id": "…", "base_id": null, "weekday": 0, "override_date": null, "closed": false, "start_kind": "FIXED", "end_kind": "FIXED", "start_minute": 480, "end_minute": 720 },
    { "id": "…", "base_id": null, "weekday": 5, "override_date": null, "closed": false, "start_kind": "SUNRISE", "end_kind": "SUNSET", "start_minute": 0, "end_minute": 0 },
    { "id": "…", "base_id": null, "weekday": 0, "override_date": null, "closed": false, "start_minute": 840, "end_minute": 1140 },
    { "id": "…", "base_id": null, "weekday": 6, "override_date": null, "closed": true,  "start_minute": 0,   "end_minute": 0 },
    { "id": "…", "base_id": "17", "weekday": null, "override_date": "2026-12-25", "closed": true, "start_minute": 0, "end_minute": 0 }
  ],
  "bases": [{ "id": "17", "name": "Valencia Airport", "default": true }],
  "range": { "from": "2026-08-06", "to": "2027-08-13" },
  "updated_at": 1786000000,
  "sun": { "17": { "2026-08-03": [405, 1275], "2026-08-10": [412, 1268] } }
}
```

`updated_at` is the Unix time of the last change to the company's hours (`0` when none were ever saved).

### Operating hours version

<mark style="color:blue;">`GET`</mark> `/manager/companies/operating_hours_version.json`

Only the `updated_at` above: `{ "updated_at": 1786000000 }`. A client that keeps the hours cached calls this cheap endpoint to know when to load them again. Every role may call it.

#### Row fields

| Field | Description |
|-------|-------------|
| base_id | `null` = company default scope; otherwise the base these hours belong to |
| weekday | `0` = Monday … `6` = Sunday on a recurring row; `null` on a date override |
| override_date | `YYYY-MM-DD` on a date override; `null` on a recurring row |
| closed | `true` = shut that day; the minute fields carry no meaning |
| start_kind / end_kind | `FIXED` (default), `SUNRISE` or `SUNSET`. What decides that edge of the window. A sun edge ignores its minute field (stored as `0`) |
| start_minute / end_minute | Minutes from midnight in company-timezone wall clock, `0`–`1440`, always multiples of 15. `1440` is midnight at end of day. Not used by a `SUNRISE`/`SUNSET` edge |

A window never crosses midnight: an overnight operation is two rows (`1320–1440` on one day, `0–120` on the next).

#### Sunrise and sunset (`sun`)

`sun` is the lookup for rows with a `SUNRISE`/`SUNSET` edge: base id → the Monday of a week (`YYYY-MM-DD`) → `[sunrise, sunset]` in minutes from midnight in company-timezone wall clock. Sunrise is civil twilight begin and sunset is civil twilight end (sun 6° below the horizon) at the airport of the base; the key `""` is the company's default base, used when no base applies. The Monday's pair is used for the whole week. A base or week that is missing has no usable sun data (no airport, or polar day/night): a window that needs it is **open all day**. A resolved window that would close before it opens is treated the same way.

#### How rows resolve

For a given base and date:

1. A **date override** for that base wins.
2. Otherwise a **company date override** for that date wins — so a company holiday closes every base unless the base overrides the date itself.
3. Otherwise the **weekly** rows apply. Base scope is all-or-nothing: a base with any weekly row of its own owns its whole week, and a weekday it does not define is **closed** there rather than inherited. A base with no rows at all follows the company week entirely.

A day with no resulting windows is closed. A company with no rows at all is treated as open around the clock.

---

## Save Operating Hours

<mark style="color:green;">`POST`</mark> `/manager/companies/save_operating_hours.json`

Replaces the **entire** row set of one scope. The posted rows become the complete truth for that scope, so a window is removed by leaving it out, and posting no rows at all for a base clears its customisation and drops it back to inheriting the company week. Company Administrators and Operations Managers (`user_group_id` 100, 105). Only `POST` is accepted (`400` otherwise).

The whole set is validated before anything is deleted, and the replacement runs in a transaction: a rejected save leaves the stored hours untouched.

#### Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| data[base_id] | string | No | Empty or absent = company default scope. A base id must belong to the calling company, or the request 404s |
| data[rows][n][weekday] | int | Either this or `override_date` | `0` = Monday … `6` = Sunday |
| data[rows][n][override_date] | string | Either this or `weekday` | `YYYY-MM-DD` |
| data[rows][n][closed] | int | Yes | `1` shuts the day, `0` opens it |
| data[rows][n][start_kind] | string | No | `FIXED` (default), `SUNRISE` or `SUNSET` |
| data[rows][n][end_kind] | string | No | `FIXED` (default), `SUNRISE` or `SUNSET` |
| data[rows][n][start_minute] | int | Yes when not closed and `start_kind` is `FIXED` | `0`–`1440`, multiple of 15 |
| data[rows][n][end_minute] | int | Yes when not closed and `end_kind` is `FIXED` | `0`–`1440`, multiple of 15, greater than `start_minute` |

#### Response

```json
{ "result": true }
```

On rejection:

```json
{ "result": false, "errors": { "start_minute": ["Times must fall on a 15-minute step"] } }
```

Rejections cover a row that sets both `weekday` and `override_date` (or neither), a closing time at or before its opening time, times off the 15-minute grid, and two windows overlapping on the same day (`{"rows": ["Overlapping windows on 0"]}`). A set using `SUNRISE`/`SUNSET` is also resolved against every week of the coming year for the bases it applies to and rejected if a window would close before it opens or overlap another one in some week (`{"rows": ["The sunrise/sunset times make a window close before it opens or overlap another one in the week of 2026-06-08."]}`).

> **Replaced settings.** These endpoints supersede the old `schedule_self_block_start` / `schedule_self_block_end` fields on company settings, which have been removed. A single start/end pair could not express several windows a day, different hours per weekday, per-base hours or holidays.

---

## Company Permissions

<mark style="color:blue;">`GET`</mark> `/companies/permissions.json`

<mark style="color:blue;">`GET`</mark> `/companies/permissions/{action}.json`

The permissions the company gives the caller's role, set by Company Administrators and Operations Managers in [Company Settings](#manager-company-settings) (**Settings → Permissions**). With `{action}` only that one is returned. Every role may call it.

| Key | What it decides | While the company has not set it (`user_group_id`) | Can be set for (`user_group_id`) |
|-----|-----------------|-----------------------------------------------------|----------------------------------|
| `Flight.create`, `Flight.confirm`, `Flight.edit` | Creating, confirming and editing flights ([Flights](flights.md)) | none; 110 always has them | 120 to 300 |
| `Safety.manage` | Editing and deleting any safety report, the hazard log, safety actions, indicators and risk acceptance ([Safety Reports](safety-reports.md#access-control), [Safety Assurance](safety-assurance.md#access-control)) | 110 | 110, 120, 130, 135, 140, 145, 150 |
| `Audit.manage` | The audit programme, findings, checklists, documents, settings and management reviews ([Audits](audits.md#access-control)) | 110 | 110, 120, 130, 135, 140, 145, 150 |
| `SafetyReport.readAll` | Reading every submitted safety report of the company ([Safety Reports](safety-reports.md#access-control)) | 110, 120, 130, 135, 140, 145, 150; 250 always has it | 110, 120, 130, 135, 140, 145, 150 |
| `Form.manage` | Building custom forms and seeing every response ([Custom forms](custom-forms.md)) | 110 | 110, 120, 130, 135, 140, 145, 150 |
| `Training.students.all` | Seeing the training records of every student of the company ([Trainings](trainings.md#student-scope)) | 110, 120, 130, 135, 140, 145, 150, 170; 250 always has it | 110, 120, 130, 135, 140, 145, 150, 170 |
| `Training.students.taught` | Seeing the students enrolled in the courses the caller teaches ([Trainings](trainings.md#student-scope)) | 175 | 170, 175 |
| `Training.enrollments.manage` | Enrolling students and editing, completing, re-statusing, resetting and removing enrollments, for the students the caller sees ([Trainings](trainings.md#students-management)) | 110, 120, 130, 135, 150 | 110, 120, 130, 135, 150 |
| `Training.attendance.manage` | The attendance of any class: the full roster, recording and signing with no time window, unsigning, the pending signatures, justifications and classwork ([Trainings](trainings.md#company-permissions-and-student-scope)) | 110, 120, 130, 135, 140 | 110, 120, 130, 135, 140, 145, 150, 170, 175 |
| `Training.revisions.approve` | Deciding graduations and course revisions, the approvals queue of every course, and creating, publishing and discarding a course revision ([Trainings](trainings.md#course-approvals)) | 110, 120, 130, 135 | 110, 120, 130, 135, 140, 145, 150 |
| `Schedule.bookings.manage` | Creating, editing and deleting anybody's booking as a schedule manager, repeating series, the Auto Pilot flag on a new booking and the instructors' availability ([Schedules](schedules.md#schedule-management-scope-scheduleseditjson-schedulesdeletejson)) | 110, 120, 130, 135, 140; 145, 150, 170 while `schedule_allow_fi_management` is on | 110, 120, 130, 135, 140, 145, 150, 170 |
| `Schedule.board.drafts` | The full board of `GET /schedules/get.json`: `DRAFT` bookings included and other people's bookings editable ([Schedules](schedules.md#schedule-board-feed)) | 110, 120, 130, 135; 140, 145, 150, 170 while `schedule_allow_fi_management` is on | 110, 120, 130, 135, 140, 145, 150, 170 |
| `Schedule.publish` | Publishing a draft booking, publishing every draft of a period (Chief Pilots, 150, also may, whatever this key says) and the four Auto Pilot endpoints ([Schedules](schedules.md#publish-a-draft-booking)) | 110, 120, 130, 135, 140 | 110, 120, 130, 135, 140 |
| `Schedule.review.manage` | Cancelling a booking as a manager, correcting a cancellation reason and notifying the crew of any booking ([Schedules](schedules.md#schedule-review-managers)) | 110, 120, 130, 135, 140 | 110, 120, 130, 135, 140, 145, 150 |
| `Schedule.review.view` | Schedule Review, booking history, cancellation statistics and crew availabilities ([Schedules](schedules.md#schedule-review-managers)) | 110, 120, 130, 135, 140, 145, 150 | 110, 120, 130, 135, 140, 145, 150 |
| `Schedule.roster.manage` | Adding, editing and deleting base roster blocks and emailing a crew member their roster ([Bases](bases.md#roster-permission)) | 110, 120, 130, 135, 140 | 110, 120, 130, 135, 140 |
| `Document.manage` | Adding, editing and deleting company documents and folders, their versions, read reminders, and who read a document ([Documents](documents.md#managing-the-library), [Uploads](uploads.md#documents-and-certificates)) | 110, 120, 130, 135, 150 | 110, 120, 130, 135, 150 |
| `Certificate.edit` | Filing and editing other people's certificates, their files and their medical limitations, and one's own certificates while `allow_pilot_edit_certificates` is off ([Pilots](pilots.md#certificate-permissions)) | 110, 120, 130, 135, 140, 145, 150 | 110, 120, 130, 135, 140, 145, 150, 170 |
| `Certificate.delete` | Deleting other people's certificates ([Pilots](pilots.md#certificate-permissions)) | 110, 120, 130, 135, 140, 145, 150 | 110, 120, 130, 135, 140, 145, 150, 170 |
| `Billing.manage` | Every bill, balance, package, rate and statistic of the company, package purchases and card payments, fuel and excise, and the pilots' own prices ([Bills](bills.md#billing-permissions), [Refuelings](refuelings.md)) | 110, 120, 130 | 110, 120, 130, 135, 140, 145, 150 |
| `Billing.issue` | Creating, editing and deleting manual transactions, and the recurring charges ([Bills](bills.md#billing-permissions)) | 110, 120, 130 | 110, 120, 130, 135, 140, 145, 150 |
| `Billing.flights` | Billing a flight, editing and deleting its bill, and choosing its payer and rate ([Bills](bills.md#billing-permissions)) | 110, 120, 130 | 110, 120, 130, 135, 140, 145, 150 |

`user_group_id` up to 105 (Company Administrators and Operations Managers) always has every permission. The exact lists of a company come from `CompanyPermissionCatalog`. Only a role in a key's `configurable` list has a value of its own: for any other role the answer is the default, or `always`.

The two `Schedule.*` keys with an overlay are granted to the overlay's roles while **FI Schedule Management** (`schedule_allow_fi_management`) is on, whatever the company set for them (see `overlay` in [Company Settings](#manager-company-settings)). On `Schedule.bookings.manage` and `Schedule.review.manage`, the server also admits Flight Dispatchers and Chief Pilots (145, 150) whatever their value; this map answers their value, which NEO uses to show its controls. Which endpoint asks which key is listed in [Schedules](schedules.md#schedule-permissions). The six `Schedule.*` keys are returned on every plan.

The three `Document.*` and `Certificate.*` keys are returned on every plan. Which endpoint asks which key is listed in [Documents](documents.md#managing-the-library) and [Pilots](pilots.md#certificate-permissions). The three `Billing.*` keys are returned on every plan too, while the billing endpoints themselves need a paid plan.

A caller with `user_group_id` up to 175 who does not hold `Training.students.all` still sees their own students (the ones they supervise and the members of the pilot groups they instruct), and with `Training.students.taught` the students of the courses they teach: see [Student scope](trainings.md#student-scope). The five `Training.*` keys are returned on every plan.

#### Response

A flat map of permission keys. For `user_group_id` below 110 the three flight permissions are always granted and come back as `1`. Compliance & Safety Managers (`user_group_id` 110) always have the three flight permissions too, and get `true` for each. For other roles the stored values come back as booleans. Every other key is `true` or `false` for every role:

```json
{
  "Flight.create": true,
  "Flight.confirm": false,
  "Flight.edit": false,
  "Safety.manage": false,
  "Audit.manage": false,
  "SafetyReport.readAll": true,
  "Form.manage": false,
  "Training.students.all": true,
  "Training.students.taught": false,
  "Training.enrollments.manage": false,
  "Training.attendance.manage": false,
  "Training.revisions.approve": false,
  "Schedule.bookings.manage": true,
  "Schedule.board.drafts": false,
  "Schedule.publish": true,
  "Schedule.review.manage": true,
  "Schedule.review.view": true,
  "Schedule.roster.manage": true,
  "Document.manage": false,
  "Certificate.edit": true,
  "Certificate.delete": true,
  "Billing.manage": false,
  "Billing.issue": false,
  "Billing.flights": false
}
```

Missing keys should be treated as `false`.

The map gains keys as permissions are added, so ignore the keys you do not use. With `{action}` naming a key other than the three flight ones, only that key is returned. A deactivated caller gets `false` for every key. The keys a company can set are listed in `CompanyPermissionCatalog` of [Company Settings](#manager-company-settings).

### Check one permission

<mark style="color:green;">`POST`</mark> `/user_groups/permissions.json`

Body: `action` (for example `Flight.create`) and optional `user_group_id` (default: the caller's group). Answers `true` or `false`: always `true` for `user_group_id` ≤ 105 and for a role the permission lists in `always` (see `CompanyPermissionCatalog` in [Company Settings](#manager-company-settings)), always `false` for a deactivated caller, otherwise the company's stored value. Without `action` it answers a list of permission names grouped by area. Every role may call it.

---

## Company Alerts

<mark style="color:blue;">`GET`</mark> `/companies/alerts.json`

Retrieve active alerts and notifications for the company dashboard. By default returns items expiring within ~3 months (some sources also look back ~30 days), sorted by date ascending.

Results vary by role: managers (`user_group_id < 150` — Flight Dispatcher and above) receive all alerts; instructors receive only their own aircraft documents and their students' certificates.

#### Query parameters

All parameters are optional. Called with none (the dashboard widget's usage) the endpoint behaves exactly as before.

| Parameter | Type | Description |
|-----------|------|-------------|
| `from` | integer \| string | Lower bound — unix seconds or `YYYY-MM-DD`. When supplied it **overrides** each source's baked window, so the range can reach past 3 months or into history. |
| `to` | integer \| string | Upper bound — unix seconds or `YYYY-MM-DD`. |
| `types` | string | Comma-separated subset of the type values (`Aircraft,Maintenance,AircraftUpload,Document,UserCertificate`). Only the requested sources are queried. Omitted/empty → all types. |
| `user_id` | integer | Narrow to one person's alerts: their pilot certificates plus documents for aircraft they own. Aircraft certificates/maintenance and company documents are excluded. |

**Date-window behaviour (hybrid):** with no `from`/`to`, each source keeps its default window (backward-compatible). Supplying an explicit range lifts the per-source caps and the range fully drives which items return.

**`user_id` access control:** the requested id is clamped to the caller's role-allowed set. Managers may query any company user; non-managers are restricted to themselves and their supervised students — passing another user's id returns no foreign certificates rather than leaking them.

#### Response

Array of alert objects, sorted by `date` ascending.

```json
[
  {
    "type": "UserCertificate",
    "icon": "fa fa-certificate",
    "class": "text-danger",
    "link": "/pilots/view/42",
    "name": "Medical Certificate",
    "date": 1751328000,
    "details": "Jane Smith"
  },
  {
    "type": "Aircraft",
    "icon": "fa fa-plane",
    "class": "text-warning",
    "link": "/aircraft/view/7/EC-ABC",
    "name": "EC-ABC Insurance",
    "date": 1753920000,
    "details": "Airbus H125"
  },
  {
    "type": "Maintenance",
    "icon": "fa fa-wrench",
    "class": "text-muted",
    "link": "/aircraft/view/7/EC-ABC",
    "name": "EC-ABC maintenance",
    "date": 1756598400,
    "details": "100h Check"
  },
  {
    "type": "AircraftUpload",
    "icon": "fa fa-file-pdf",
    "class": "text-muted",
    "link": "/aircraft/view/7/EC-ABC",
    "name": "EC-ABC Weight & Balance",
    "date": 1759276800,
    "details": "Airbus H125"
  },
  {
    "type": "Document",
    "icon": "fa fa-file-pdf",
    "class": "text-muted",
    "link": "/documents/view/d1e2f3...",
    "name": "Operations Manual",
    "date": 1759276800,
    "details": "Compliance"
  }
]
```

#### Fields

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Alert source — see table below |
| `icon` | string | FontAwesome CSS class |
| `class` | string | Urgency CSS class — see table below |
| `link` | string | Relative URL to the affected resource |
| `name` | string | Short label for the alert |
| `date` | integer | Unix timestamp of the expiration or due date |
| `details` | string | Secondary context (pilot name, aircraft model, folder, job name) |

#### Alert Types

| `type` | Source | `details` content |
|--------|--------|-------------------|
| `UserCertificate` | Pilot certificate expiration | Pilot first + last name |
| `Aircraft` | Aircraft certificate expiration (insurance, airworthiness, registration, W&B, radio, avionics) | Manufacturer + model |
| `Maintenance` | Scheduled maintenance job due | Job name |
| `AircraftUpload` | Uploaded aircraft document expiration | Manufacturer + model |
| `Document` | Company document expiration | Folder name |

> **Note:** Maintenance alerts were previously emitted as `type: "Aircraft"` with a wrench icon. They now use their own `type: "Maintenance"` so they can be filtered independently.

#### Alert Classes

| Class | Meaning |
|-------|---------|
| `text-danger` | Expired |
| `text-warning` | Expires within 1 month |
| `text-muted` | Expires within 3 months |

---

## Branding

<mark style="color:blue;">`GET`</mark> `/companies/branding/{slug}.json`

Public, no key needed. The name, theme colour, logo and description behind a company's own sign-in address (`/login/{slug}`), so the sign-in screen can show the company's colours. Only active companies answer; anything else answers `result: false` with every other field `null`.

```json
{
  "result": true,
  "name": "Acme Flight School",
  "color": "#3498db",
  "logo": "https://static.flylogs.com/companies/logoacme.1718000000.jpg",
  "description": "Flight training since 1998"
}
```

---

## Subscription

These endpoints back the **Subscription** page, where the company manages its Flylogs plan. Payments are taken by Stripe; the card details never pass through Flylogs. Unless stated otherwise they are for `user_group_id` 100–130 (Company Administrator, Operations Manager, Compliance & Safety Manager, Human Resources Manager, Financial Manager). See [Account limitations](../company-management/account-limitations.md) for what each plan includes.

### Plans

<mark style="color:blue;">`GET`</mark> `/home/plans.json`

Public, no key needed. The plans with their prices and limits, keyed `free`, `club`, `premium`, `unlimited`:

```json
{
  "premium": {
    "name": "Premium",
    "pricing": {
      "eu": { "annual": 990, "monthly": 99, "currency": "EUR" },
      "default": { "annual": 1190, "monthly": 119, "currency": "USD" }
    },
    "aircraft": 30,
    "maintenance": true,
    "billing": true,
    "schedule": true,
    "trainings": true,
    "safety": true,
    "cloud": true,
    "legs": true,
    "currency_items": true,
    "forms": true,
    "documents": 0,
    "storage": 53687091200,
    "emails": 5000,
    "sms": 10000
  }
}
```

`eu` prices apply to companies in Europe and Africa, `default` to everyone else. Limits are counts (aircraft, documents, emails and text messages per month; `0` means no limit) or bytes (`storage`); `true`/`false` says whether the plan includes a module.

### Subscription overview

<mark style="color:blue;">`GET`</mark> `/manager/companies/services.json`

Everything the Subscription page shows: the current plan and the plan list, usage (`users` by kind, `aircraft`, `flights`, `bases`, storage in `files` and `fileTypes`, `emails` and `notifications` sent this month, `monthlyEmails`), account activity (`userLogins`, `monthlyLogins`), the last 10 `payments`, the auto-renew `subscription` (`billing_interval`, `status`, `plan`, `next_charge`) or `false`, the billing `currency`, and `signedUrl`, a download link valid for one hour to the company's latest data backup (paid plans only, otherwise `false`).

### Start a payment

<mark style="color:green;">`POST`</mark> `/manager/companies/payment.json`

Buys or renews a plan. `user_group_id` 100–120 and 130.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| plan | string | Yes | `club`, `premium` or `unlimited` |
| interval | string | No | `year` (default) or `month` |
| auto_renew | boolean | No | `true` keeps the card and renews automatically |
| ui | string | No | `embedded` for an in-page card form instead of the Stripe checkout page |

```json
{
  "result": { "checkout_url": "https://checkout.stripe.com/c/pay/cs_live_..." },
  "payment": { "Payment": { "id": "6650f1c2-...", "plan": "premium", "total": 990, "currency": "EUR", "status": "new" } }
}
```

With `ui: embedded`, `result` is `{ "client_secret", "publishable_key", "payment_id" }` instead. The price is the plan's price in the company's billing currency, or the company's agreed price, plus the API add-on when it is active. Starting a payment while another one is pending answers `result: false` with `pending` (the pending payment's id) and `There is already a pending payment. Pay it from the Billing History before starting a new one.`

### Activate API access

<mark style="color:green;">`POST`</mark> `/manager/companies/api_payment.json`

Buys the API add-on: a one-time payment of 390 (EUR or USD), after which the same amount is added to every annual renewal (39 on monthly billing). Same answer and `ui` option as [Start a payment](#start-a-payment). On Unlimited, API access is included and is switched on at once: `{ "result": { "enabled": true }, "message": "API access enabled." }`. On Free it answers `result: false`, `API access is not available on the Free plan.` Only `POST` (`405` otherwise). `user_group_id` 100, 105, 130.

### Pay a pending bill

<mark style="color:green;">`POST`</mark> `/manager/companies/paybill/{paymentId}.json`

Pays by card a bill Flylogs issued to the company, or its latest unfinished checkout. Answers `{ "result": { "checkout_url": "..." } }` (or the embedded form, with `ui: embedded`); `{ "result": { "paid": true, "payment_id": "..." } }` when Stripe already took the payment. A bill that is not the company's, or is already paid, is `404`.

### Confirm a payment

<mark style="color:blue;">`GET`</mark> `/companies/checkout/{paymentId}.json`

Called when Stripe sends the user back. Books the payment when Stripe reports it as paid, then answers `{ "result": true, "message": "Payment success!", "payment": { "Payment": { "id": "...", "status": "succeeded" } } }`, or `result: false` while it is not complete. No key needed.

### Cancel auto-renew

<mark style="color:green;">`POST`</mark> `/manager/companies/cancel_subscription.json`

Stops the automatic renewal. The plan stays active until its expiry date. Answers `result: true`, or `result: false` with `No active subscription to cancel.` `user_group_id` 100, 105, 130.

### Update the card

<mark style="color:green;">`POST`</mark> `/manager/companies/billing_portal.json`

Answers `{ "result": { "url": "https://billing.stripe.com/..." }, "message": "" }`, a Stripe page where the saved card is changed, or `result: false` with `There is no card on file to update.` `user_group_id` 100, 105, 130.

### Invoice

<mark style="color:blue;">`GET`</mark> `/companies/bill/{paymentId}`

The invoice of a payment, as a PDF: an invoice once paid, a proforma while pending. The id can be the payment id or the invoice's verification hash, so links in emails open without signing in.

### Service agreement

<mark style="color:blue;">`GET`</mark> `/manager/companies/contract`

The company's Flylogs service agreement as a PDF, with the current plan and payment. Marked **PREVIEW ONLY** while the company has no paid plan. It opens in a browser window, so it is the one endpoint that also takes the session token as `?token=` (GET only; an API key is not accepted in the URL).

---

## Integrations

### Airbly aircraft

<mark style="color:blue;">`GET`</mark> `/manager/companies/airbly_aircraft.json`

<mark style="color:green;">`POST`</mark> `/manager/companies/airbly_aircraft.json`

Which aircraft are tracked through Airbly. Premium and Unlimited plans (`403` otherwise); Company Administrators and Operations Managers. The Airbly key itself and the on/off switch are saved with the [company settings](#manager-company-settings) (`airbly_group_key`, `airbly_enabled`).

`GET` answers every aircraft of the company:

```json
{ "aircraft": [ { "id": 45, "registration": "EC-ABC", "model": "Cessna 172", "active": true, "airbly_enabled": true } ] }
```

`POST` with `aircraft_ids` (array of aircraft ids) replaces the tracked set; ids that are not active aircraft of the company are ignored. Answers `{ "success": true }`.

### Spidertracks

Spidertracks is connected through Spidertracks' own sign-in (OAuth). Premium and Unlimited plans.

| Endpoint | Description |
|---|---|
| <mark style="color:blue;">`GET`</mark> `/manager/companies/spidertracks_connect.json` | Answers the Spidertracks authorization URL as a JSON string; the browser is sent there. The connection is tied to the signed-in session of the Flylogs app, so it is started from **Company Settings → Integrations** and not with an API key |
| `/companies/oauth_spidertracks_init` | Where Spidertracks starts a connection from its side (`spidertracks_organisation_id`, `return_url`): redirects to the Flylogs app to finish it |
| `/companies/oauth_spidertracks_callback` | Where Spidertracks sends the browser back. Redirects to the Integrations tab with the outcome |
| <mark style="color:green;">`POST`</mark> `/manager/companies/spidertracks_disconnect.json` | Removes the connection and switches the import off. Answers `true` |

### Cloud storage

Copies of the company's data are exported as CSV files to the company's own Dropbox or Google Drive, daily, weekly or monthly. Paid plans only (`403` `Cloud storage sync is not available on the Free plan`). Company Administrators and Operations Managers. The company registers its own app with the storage provider and enters its client id and secret; the provider's consent page then gives Flylogs access. User guide: [Cloud storage](../company-management/company-settings/cloud-storage.md).

| Endpoint | Description |
|---|---|
| <mark style="color:blue;">`GET`</mark> `/manager/companies/cloud_config.json` | `providers` (`dropbox`, `gdrive`, with setup steps), `datasets` (`flights`, `aircraft`, `pilots`, `trainings`, `safety`, each with its files and whether the plan includes it), the `redirect_uri` to register with the provider, and the current `settings` |
| <mark style="color:green;">`POST`</mark> `/manager/companies/cloud_credentials.json` | Saves `provider` (`dropbox`, `gdrive` or `none`), `client_id`, `client_secret` (write-only: post the mask back to keep it), `frequency` (`daily`, `weekly`, `monthly`), `datasets` (list or comma-separated) and `history` (keep dated copies). Changing the provider or the app credentials ends the current connection. Answers `{ "save": true, "settings": {...} }` |
| <mark style="color:blue;">`GET`</mark> `/manager/companies/cloud_connect.json` | `{ "authorize_url": "..." }`, the provider's consent page. Tied to the signed-in session of the Flylogs app, like Spidertracks |
| `/companies/oauth_cloud_callback` | Where the provider sends the browser back. Redirects to the Cloud tab with the outcome |
| <mark style="color:green;">`POST`</mark> `/manager/companies/cloud_disconnect.json` | Removes the connection and the stored app credentials. Answers `true` |
| <mark style="color:green;">`POST`</mark> `/manager/companies/cloud_run.json` | Runs the export now. Answers `{ "result": {...}, "settings": {...} }` |

`settings`:

```json
{
  "provider": "dropbox",
  "frequency": "weekly",
  "datasets": "flights,aircraft,pilots",
  "history": false,
  "account_label": "ops@example.com",
  "last_sync": 1786000000,
  "last_status": "Connected — first export runs on the next scheduled sync",
  "connected": true,
  "has_credentials": true,
  "client_id": "••••••••",
  "client_secret": "••••••••"
}
```

---

## FTL Profiles

The Flight Time Limitations schemes the company applies to its crew. Premium and Unlimited plans (`400 Not a premium account` otherwise). Every role except Mechanic can read them; Company Administrators, Operations Managers and Compliance & Safety Managers (`user_group_id` 100, 105, 110) change them. The crew's duty and FTL figures are in [Pilots](pilots.md).

### List

<mark style="color:blue;">`GET`</mark> `/manager/companies/ftl_profiles.json`

```json
{
  "profiles": [
    {
      "FtlProfile": {
        "id": 7,
        "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
        "name": "EASA ORO.FTL",
        "scheme": "oro_ftl",
        "rules": null,
        "effective_from": "2026-01-01",
        "active": true,
        "created": 1767225600,
        "modified": 1767225600
      }
    }
  ],
  "defaults": { "oro_ftl": {...}, "faa_117": {...}, "custom": {...} },
  "settings": { "enabled": true, "block_overtime": false, "notify_crew": true, "notify_managers": true }
}
```

Profiles are ordered by `effective_from`, newest first; a profile applies from that date. `scheme` is `oro_ftl` (EASA ORO.FTL), `faa_117` (FAA Part 117) or `custom`. `rules` holds the company's overrides of the scheme's default limits (JSON text, same keys as in `defaults`), or `null` to use the defaults.

### Save a profile

<mark style="color:green;">`POST`</mark> `/manager/companies/ftl_profile_save.json`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | string | No | Profile to update; omit to create one |
| name | string | Yes | At most 64 characters |
| scheme | string | Yes | `oro_ftl`, `faa_117` or `custom` (`400 Invalid scheme` otherwise) |
| effective_from | string | Yes | `YYYY-MM-DD` |
| active | boolean | No | |
| rules | string | No | JSON object of overrides (`400 Invalid rules JSON` otherwise) |

Answers `{ "profile": { "FtlProfile": {...} } }`. A profile of another company is `404`.

### Deactivate a profile

<mark style="color:green;">`POST`</mark> `/manager/companies/ftl_profile_delete.json`

Body: `id`. The profile is kept but set inactive. Answers `{ "deleted": true }`.

### FTL settings

<mark style="color:green;">`POST`</mark> `/manager/companies/ftl_settings_save.json`

Any of `enabled` (FTL compliance on), `block_overtime` (schedule slots that would exceed a limit are refused instead of only warned about), `notify_crew` (the pilot gets an automatic message when a violation is detected) and `notify_managers` (Company Administrators, Operations Managers and Crew Scheduling get one message each morning listing the previous day's violations; on by default), as `1`/`0`. See [Duty limits](../company-management/company-settings/duty-limits.md). Fields left out keep their value. Answers `{ "settings": { "enabled": true, "block_overtime": false, "notify_crew": true, "notify_managers": true } }`.

---

## Support tickets

Reports and requests sent to Flylogs support from the app (**Help → Report**). Every role may file a ticket and read the tickets of their own company. Replies and follow-ups are comments on the ticket: read them with `GET /comments.json?model=Task&key={id}` and add one with `POST /comments/post.json` (`data[Comment][parent_model]=Task`, `data[Comment][parent_id]`, `data[Comment][comment]`).

`status` is one of `New`, `Next` (planned), `Open` (being worked on), `On hold`, `Wont fix`, `Closed`, `Resolved`. `kind` is `Bug`, `Enhancement`, `Proposal` or `Task`; `product` is `Company`, `Aircraft`, `Pilots`, `Flights`, `Trainings`, `Schedule`, `Sms`, `Documents` or `Platform`. `created` and `modified` are UTC.

### List tickets

<mark style="color:blue;">`GET`</mark> `/tasks.json?scope=company`

The tickets filed by anyone in the caller's company, most recently changed first. Without `scope=company` the list is the Flylogs public roadmap plus the caller's own tickets.

| Query | Description |
|-------|-------------|
| scope | `company` for the company's tickets |
| status | One status, a comma-separated list or `status[]=...`. Unknown values are ignored |
| page, limit | Paging; `limit` defaults to 25, at most 200 |

```json
{
  "tasks": [
    {
      "Task": {
        "id": 1482,
        "user_id": 1234,
        "title": "Export button does nothing",
        "description": "<p>...</p>",
        "product": "Flights",
        "status": "Open",
        "kind": "Bug",
        "priority": "Major",
        "closing_comments": null,
        "merged_into_id": null,
        "created": "2026-11-30 09:12:44",
        "modified": "2026-12-01 16:03:10",
        "unread": true,
        "last_read": 1764600000
      }
    }
  ],
  "pagination": { "page": 1, "current": 1, "count": 1, "prevPage": false, "nextPage": false, "pageCount": 1, "limit": 25, ... },
  "filter": { "status": [], "scope": "company" },
  "unread_count": 1
}
```

With `scope=company`, `unread` says whether the ticket changed or got a reply since the caller last opened it, and `unread_count` counts those across the company. `closing_comments` is Flylogs' answer when the ticket is closed.

### View a ticket

<mark style="color:blue;">`GET`</mark> `/tasks/view/{id}.json`

One ticket of the caller's company (or of the public roadmap), with its status history (`StatusLog`), the reporter (`Creator`: name, email, company) and, when tickets were merged, `MergedInto` / `MergedTasks`. Opening it marks it as read for the caller. A ticket of another company answers `404`. A ticket is on the public roadmap when its `is_public` is true. On public roadmap tickets `user_details` is `null`, `Creator` and the company are `null` for readers of another company, and `StatusLog` rows carry no `user_email` or `user_name`.

### File a ticket

<mark style="color:green;">`POST`</mark> `/tasks/add.json`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| Task.title | string | Yes | Short summary |
| Task.description | string | No | What happened, or what is needed |
| Task.reason_for_request | string | No | Why it matters |
| Task.user_details | string | No | Context, such as the page the reporter was on |
| Task.product | string | No | Area, see above |
| Task.kind | string | No | Defaults to `Bug` |

The status is always `New`, and the reporter is the caller. Answers `{ "result": true, "message": "Your report has been submitted.", "taskId": "1483", "errors": [] }`.

### Before filing

<mark style="color:green;">`POST`</mark> `/tasks/suggest_help.json`

Body: `subject`, `description` and `articles` (`[{ "path", "title" }]`, help articles to choose from). Answers `{ "suggestion": { "ticket": null, "article": null } }`, filled with an open ticket that already describes the problem and the help article most likely to answer it. Advisory only: nothing is saved.

### Ticket types

<mark style="color:blue;">`GET`</mark> `/tasks/types.json`

The `kind` and `product` values with their icons: `{ "taskTypes": {...}, "productTypes": {...} }`.

### Follow a ticket

| Endpoint | Description |
|---|---|
| <mark style="color:green;">`POST`</mark> `/tasks/watch/{id}.json` | The caller follows the ticket and is emailed about its replies. Answers `{ "result": true, "message": "Watching.", "watcher": {...} }` |
| <mark style="color:green;">`POST`</mark> `/tasks/unwatch/{id}.json` | Stops following it (`DELETE` accepted too) |
| <mark style="color:blue;">`GET`</mark> `/tasks/watchers/{id}.json` | `{ "watchers": [ { "id", "task_id", "user_id", "email" } ], "watching": true }`. Emails are shown only for people of the caller's company |
