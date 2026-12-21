---
audience: [developers]
plan: api
---

# Safety Reports

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

Requires a **premium** or **unlimited** company plan.

---

## Enumerations

### Severity

Severity is **scoped to the report's `type`** (see below): an Occurrence is always `incident` or `accident`; Safety Information is always `information` or `hazard`.

| Value | Name | Color | Belongs to type |
|-------|------|-------|-----------------|
| `incident` | Incident | `#fcd319` | `OCCURRENCE` |
| `accident` | Accident | `#ff260a` | `OCCURRENCE` |
| `information` | Information | `#1f6ac4` | `INFORMATION` |
| `hazard` | Hazard | `#fc19c3` | `INFORMATION` |

### Status

| Value | Name | Color |
|-------|------|-------|
| `draft` | Draft | `#64748b` |
| `open` | Open | `#ff9900` |
| `reviewed` | Reviewed | `#ffcc00` |
| `closed` | Closed | `#999999` |
| `published` | Published | `#34eb77` |

> **`draft` is private to its author.** A draft report is returned **only** to the user who created it (matched on `SafetyReport.user_id`) — it is hidden from every other user, **including managers**, in the list and view endpoints, and it is excluded from every analytics/stats/register aggregate. A draft carries **no `idn`** (the sequence number is assigned when it is submitted) and sends **no notifications**. See [Drafts](#drafts) below.

### Type (ICAO Annex 19 classification)

Chosen by the reporter when the report is created. Orthogonal to `severity` — it records *what kind of report* this is, per ICAO Annex 19, which distinguishes safety occurrences (events) from safety information (broader data/knowledge).

| Value | Name | Description |
|-------|------|-------------|
| `OCCURRENCE` | Safety Occurrence | A specific event or condition that happened (or could happen) and affects aviation safety — accidents, serious incidents, incidents, hazards that materialised. |
| `INFORMATION` | Safety Information | Broader safety data/knowledge used to improve safety (FDM/FOQA, audits, surveys, SPIs, bulletins, ADs...). May or may not describe an occurrence. |

Defaults to `OCCURRENCE`. Existing reports created before this field was introduced are `OCCURRENCE`.

### Flight Phase

| Code | Name |
|------|------|
| `APR` | Approach |
| `EMG` | Emergency Descent |
| `ENR` | En Route |
| `ICL` | Initial Climb |
| `LDG` | Landing |
| `MNV` | Maneuvering |
| `PIM` | Post-Impact |
| `PBT` | Pushback/Towing |
| `STD` | Standing |
| `TOF` | Takeoff |
| `TXI` | Taxi |
| `UND` | Uncontrolled Descent |
| `UNK` | Unknown |

### Risk Probability

| Value | Label |
|-------|-------|
| `likely` | 5 Frequent |
| `probable` | 4 Occasional |
| `possible` | 3 Remote |
| `improbable` | 2 Improbable |
| `remote` | 1 Extremely Improbable |

Numbering follows the ICAO Doc 9859 probability scale: 5 is the most likely (`Frequent`), 1 the least (`Extremely Improbable`).

### Risk Severity

| Value | Label |
|-------|-------|
| `catastrophic` | A Catastrophic |
| `hazardous` | B Hazardous |
| `critical` | C Major |
| `marginal` | D Minor |
| `negligible` | E Negligible |

### Damages

| Value | Description |
|-------|-------------|
| `none` | None |
| `minimal` | Minimal |
| `important` | Important |
| `catastrophic` | Aircraft destroyed |

### Personal Damages

| Value | Description |
|-------|-------------|
| `none` | No Injuries |
| `injuries` | Light injuries, no hospitalization |
| `serious` | Serious injuries |
| `casualties` | Loss of Life |

---

## Access Control

Access follows two company permissions, set per role in **Settings → Permissions**. Read the caller's answers with [`GET /companies/permissions.json`](company.md#company-permissions):

| Permission | While the company has not set it | Roles it can be set for |
|------------|----------------------------------|-------------------------|
| `Safety.manage` | `user_group_id` 110 (Compliance & Safety Manager) | 110, 120, 130, 135, 140, 145, 150 |
| `SafetyReport.readAll` | `user_group_id` 110, 120, 130, 135, 140, 145, 150 (Compliance & Safety Manager through Chief Pilot) | 110, 120, 130, 135, 140, 145, 150 |

Company Administrators and Operations Managers (`user_group_id` up to 105) always hold both. Auditors (`user_group_id` 250) always hold `SafetyReport.readAll`. A role with `Safety.manage` reads every report, whatever its `SafetyReport.readAll` value.

| Caller | Access |
|--------|--------|
| Holds `Safety.manage` (a *manager* in the rest of this page) | Full access: view all reports, edit any, delete |
| Holds `SafetyReport.readAll` only | View all submitted reports, edit own reports and reports they are the assigned reviewer of |
| Auditor (`user_group_id` 250) | **Read-only.** Sees every submitted (non-draft) report of the company, like a manager, but cannot create, edit, delete or suggest. The reporter of an anonymous report stays hidden. |
| Everyone else | View only own reports, reports they are the assigned reviewer of, reports of flights they crewed (PIC, SIC, supervisor or creator of the linked flight), reports that list them as an involved individual, reports they own a [safety action](safety-assurance.md#safety-actions) on (a live action whose source is the report), `published` reports, and a child report whose parent they can view; edit only own reports and reports they are the assigned reviewer of |

The same rule decides the [list](#list-safety-reports), [View](#view-safety-report), [Append METARs](#append-metars) and the [E5X export](#eccairs-e5x-export): a report the caller may not view answers `404` `Safety Report not found`, like a missing one. The list does not add the reports that only list the caller as an involved individual or as the owner of an action.

Create, edit and suggest also need a `premium` or `unlimited` plan; on any other plan they answer `400` `Not a premium account`.

{% hint style="info" %}
**Event time is UTC.** `SafetyReport.datetime` is stored and returned in UTC (`Y-m-d H:i:s`). Show it in the company timezone. Date filters (`from`, `to`, `year`, the months of [Reports by Month](#reports-by-month)) are company calendar days, months and years.
{% endhint %}

> Regardless of `user_group_id`, a `draft` report is visible **only to its author**. Drafts never appear in another user's list or view, nor in any analytics/stats endpoint.

> **Auditors (`user_group_id` 250) never enter information.** Create, edit, delete and suggest return `403`. See [Safety Assurance](safety-assurance.md#access-control).

> The [change history](#change-history) is manager-only (`Safety.manage`). It is omitted from the view payload for everyone else — including the report's author and its assigned reviewer.

---

## List Safety Reports

<mark style="color:blue;">`GET`</mark> `/safety_reports/index.json`

<mark style="color:blue;">`GET`</mark> `/safety_reports/index/{flightId}.json`

List safety reports for the company, newest first (by creation). Only top-level reports (no `parent_id`) are returned; their related reports come nested in `ChildSafetyReport`. Callers who do not read every report (neither `SafetyReport.readAll` nor `Safety.manage`, see [Access Control](#access-control); auditors, group 250, see every submitted report) see only reports where they are the reporter, the assigned reviewer, PIC, SIC, supervisor or creator of the linked flight, or the report is `published`. Results are paginated: default page size 25, maximum 100. Use the `limit` and `page` named parameters to navigate; the response includes a `paginate` object with the total count and page information.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| flightId | UUID | Optional. Filter reports linked to a specific flight. |

#### Named Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| limit | `limit:50` | Page size (default 25, max 100) |
| page | `page:2` | Page number (default 1) |
| status | `status:open` | Filter by status value |
| report_category | `report_category:3` | Filter by category ID |
| severity | `severity:incident` | Filter by severity value |
| department | `department:2` | Filter by department ID |
| search | `search:bird` | Free text: matches the report title; a number also matches the `idn` exactly. Never widens the visibility rules above |
| from | `from:2025-01-01` | Event on or after this company calendar day |
| to | `to:2025-12-31` | Event on or before this company calendar day (inclusive) |
| excel | `excel:true` | Download as Excel (requires token query param) |

#### Response

```json
{
  "reports": [
    {
      "SafetyReport": {
        "id": "150",
        "idn": "2025/00042",
        "name": "Bird strike on approach",
        "severity": "incident",
        "type": "OCCURRENCE",
        "status": "open",
        "datetime": "2025-03-10 09:15:00",
        "location": "LEMD",
        "air_space": "controlled",
        "flight_phase": "APR",
        "immediate_consequences": "go_around,delay",
        "reviewer_outcome": "corrective_action",
        "reviewer_id": "131",
        "risk_probability": "possible",
        "risk_severity": "marginal",
        "mitigated_risk_probability": "improbable",
        "mitigated_risk_severity": "negligible",
        "risk_accepted_at": null,
        "safety_report_department_id": "2"
      },
      "Reviewer": {
        "id": "131",
        "UserDetail": { "name": "Jane", "surname": "Smith" }
      },
      "Flight": {
        "user_id": "123",
        "pic_id": "123",
        "sic_id": null,
        "supervisor_id": null
      },
      "SafetyReportCategory": {
        "id": "3",
        "short": "OPS",
        "name": "Operational"
      },
      "SafetyReportDepartment": {
        "id": "2",
        "name": "Flight Operations - ATO/DTO"
      },
      "ChildSafetyReport": []
    }
  ],
  "paginate": {
    "page": 1,
    "current": 25,
    "count": 132,
    "prevPage": false,
    "nextPage": true,
    "pageCount": 6,
    "limit": 25
  },
  "status": {
    "draft":     { "name": "Draft",     "icon": "fa fa-file-pen",           "color": "#64748b" },
    "open":      { "name": "Open",      "icon": "fa fa-envelope-open",      "color": "#ff9900" },
    "reviewed":  { "name": "Reviewed",  "icon": "fa fa-envelope-open-text", "color": "#ffcc00" },
    "closed":    { "name": "Closed",    "icon": "fa fa-envelope",           "color": "#999999" },
    "published": { "name": "Published", "icon": "fa fa-newspaper",          "color": "#34eb77" }
  },
  "severity": {
    "information": { "name": "Information", "icon": "fa fa-info-circle",         "color": "#1f6ac4" },
    "incident":    { "name": "Incident",    "icon": "fa fa-exclamation-circle",  "color": "#fcd319" },
    "accident":    { "name": "Accident",    "icon": "fa fa-exclamation-triangle","color": "#ff260a" },
    "hazard":      { "name": "Hazard",      "icon": "fa fa-bolt",               "color": "#fc19c3" }
  },
  "reportTypes": { "3": "Operational", "4": "Maintenance" },
  "reportKinds": {
    "OCCURRENCE":  { "name": "Safety Occurrence",  "icon": "fa fa-flag",        "color": "#0d9488" },
    "INFORMATION": { "name": "Safety Information",  "icon": "fa fa-circle-info", "color": "#1f6ac4" }
  },
  "severities":  { "information": "Information", "incident": "Incident", "accident": "Accident", "hazard": "Hazard" },
  "statuses":    { "draft": "Draft", "open": "Open", "reviewed": "Reviewed", "closed": "Closed", "published": "Published" }
}
```

* `ChildSafetyReport` items carry `id`, `idn`, `name`, `status`, `severity`, `datetime` and their `SafetyReportCategory`. A deleted related report is not listed under its parent.
* `Reviewer` is empty when no reviewer is assigned.
* `immediate_consequences` is a comma-separated list (Occurrences only): `no_consequences`, `delay`, `injury`, `aircraft_damage`, `operational_disruption`, `diversion`, `go_around`, `emergency_declared`, `maintenance_required`, `passenger_affected`. Empty string when none.
* `reviewer_outcome` is the reviewer's conclusion, empty string when not set: `no_further_action`, `information_only`, `monitor`, `risk_register`, `safety_bulletin`, `investigation_required`, `corrective_action`, `preventive_action`, `escalate_authority`.
* `risk_accepted_at` is unix time, `null` when the risk is not [accepted](safety-assurance.md#accept-risk).

---

## View Safety Report

<mark style="color:blue;">`GET`</mark> `/safety_reports/view/{id}.json`

Full details for a single report including flight, aircraft, and reporter.

> `created` and `modified` are unix timestamps (integers, seconds since epoch). `datetime` is a `YYYY-MM-DD HH:MM:SS` string in UTC.
>
> A draft of another user, a report of another company, a deleted report and a report the caller may not view (see [Access Control](#access-control)) all answer `404`. A report filed anonymously stores no author, so its filer can view it afterwards only by another rule of that table.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | UUID | Safety report ID |

#### Response

```json
{
  "allowEdit": true,
  "report": {
    "SafetyReport": {
      "id": "150",
      "company_id": "42",
      "user_id": "123",
      "flight_id": "5678",
      "idn": "2025/00042",
      "safety_report_category_id": "3",
      "safety_report_department_id": "2",
      "reported": true,
      "parent_id": null,
      "flight_type_id": "1",
      "status": "open",
      "severity": "incident",
      "type": "OCCURRENCE",
      "name": "Bird strike on approach",
      "datetime": "2025-03-10 09:15:00",
      "location": "LEMD",
      "air_space": "controlled",
      "flight_phase": "APR",
      "events": "Single bird strike on left wing during ILS approach RWY 32L",
      "actions": "Continued approach, reported to ATC",
      "result": "No damage found on post-flight inspection",
      "corrective_measures": "Area wildlife management notified",
      "met_conditions": "CAVOK",
      "damages": "none",
      "personal_damages": "none",
      "risk_probability": "possible",
      "mitigated_risk_probability": "improbable",
      "risk_severity": "marginal",
      "mitigated_risk_severity": "negligible",
      "immediate_consequences": "go_around",
      "reviewer_id": "131",
      "reviewer_outcome": "corrective_action",
      "created": 1741608000,
      "modified": 1741617000
    },
    "Reporter": {
      "id": "123",
      "UserDetail": { "name": "John", "surname": "Doe", "id": "123" },
      "UserGroup": { "name": "Pilot" }
    },
    "Reviewer": {
      "id": "131",
      "UserDetail": { "name": "Jane", "surname": "Smith", "id": "131" },
      "UserGroup": { "name": "Compliance & Safety Manager" }
    },
    "User": [
      {
        "id": "178",
        "UserDetail": { "name": "Ann", "surname": "Lee", "id": "178" },
        "UserGroup": { "name": "Student" }
      }
    ],
    "SafetyReportCategory": { "id": "3", "short": "OPS", "name": "Operational" },
    "SafetyReportDepartment": { "id": "2", "name": "Flight Operations - ATO/DTO" },
    "ParentSafetyReport": { "idn": null, "ParentSafetyReport": [] },
    "FlightType": { "name": "Training" },
    "Aircraft": [
      {
        "id": "45",
        "registration": "EC-ABC",
        "photo": "https://...",
        "AircraftModel": {
          "name": "C172",
          "AircraftManufacturer": { "name": "Cessna", "Country": { "name": "United States" } }
        }
      }
    ],
    "Flight": {
      "id": "5678",
      "date": "2025-03-10",
      "user_id": "123",
      "callsign": "EC-ABC",
      "departure_airport": "LEBL",
      "landing_airport": "LEMD",
      "offblocks_time": "07:30:00",
      "onblocks_time": "09:25:00",
      "block_time": "6900",
      "rules": "IFR",
      "Pic": { "id": "123", "UserDetail": { "name": "John", "surname": "Doe", "id": "123" } },
      "Sic": null,
      "AircraftLog": []
    },
    "ChildSafetyReport": []
  },
  "hazards": [],
  "risk_acceptance": null,
  "status": { "open": { "name": "Open", "icon": "fa fa-envelope-open", "color": "#ff9900" } },
  "severity": { "incident": { "name": "Incident", "icon": "fa fa-exclamation-circle", "color": "#fcd319" } },
  "flightPhase": { "APR": "Approach" }
}
```

> `report.User` lists the involved individuals named on the report. `Reporter` is empty for an anonymous report. `Reviewer` is empty when no reviewer is assigned. The top-level `status`, `severity` and `flightPhase` maps (trimmed above) are the full lists of [Status](#status), [Severity](#severity) and [Flight Phase](#flight-phase) with their names, icons and colours, as in the list response.

> The response also carries a top-level `hazards` array with the hazards of the [hazard log](safety-assurance.md#hazard-log) this report is linked to (`id`, `idn`, `title` only), and a top-level `risk_acceptance` object when the report's current risk has been [accepted](safety-assurance.md#accept-risk): `{ "by_name": "Jane Doe", "at": 1789000000, "note": "…" }` (`by_name` is looked up inside the company and is `null` when that user is no longer in it; `at` is unix time). `risk_acceptance` is `null` when no acceptance is recorded.
>
> The `SafetyReport` object includes these server-maintained fields: `assessed_at` (unix time the initial risk was first set), `closed_at` (unix time the status first became `closed` or `published`), `reviewer_assigned_at` (unix time the current reviewer was set; `null` on reports that predate it, meaning "assigned at creation"), and the [risk acceptance](safety-assurance.md#accept-risk) fields `risk_accepted_by`, `risk_accepted_at` and `risk_acceptance_note`. For reports that existed before they were introduced, `assessed_at` and `closed_at` were backfilled from the last modification and are approximate. None of them can be set through create or edit.
>
> `allowEdit` is `true` for managers (`Safety.manage`), the report creator, and the assigned reviewer (`reviewer_id`), provided the report is not deleted.
>
> Being crew of the reported flight grants **view** access but not edit: the crew of a flight are the subjects of a report about it, not its owners.

> For managers (`Safety.manage`) the response also carries `report.SafetyReportChange` — the report's change history. The key is **omitted entirely** for every other user; see [Change History](#change-history).

---

#### ECCAIRS additions

`allowE5x` (boolean, sibling of `allowEdit`) is `true` when the caller may export the report to ECCAIRS: a manager (`Safety.manage`), or the report's assigned reviewer (`reviewer_id`). It is always `false` for auditors (250), drafts and deleted reports. Only when it is `true`, `report.SafetyReportEccair` is included: the stored ECCAIRS section, or `null` if never filled. When `allowE5x` is `false` the key is absent.

```json
{
  "allowE5x": true,
  "report": {
    "SafetyReportEccair": {
      "safety_report_id": "150",
      "occurrence_class": null,
      "event_types": [2060000, 3000000],
      "operation_type": null,
      "area_iso2": null,
      "weather_relevant": "no",
      "fatal_onboard": 0, "serious_onboard": 0, "minor_onboard": 0,
      "fatal_ground": null, "serious_ground": null, "minor_ground": null,
      "exported_at": null, "exported_by": null, "export_count": 0,
      "modified": 1731500000
    }
  }
}
```

---

## Append METARs

<mark style="color:green;">`POST`</mark> `/safety_reports/metar/{id}.json`

When the report's weather text (`met_conditions`) quotes no METAR, looks up the observations nearest the event and appends them under the reporter's text, followed by the line `METAR info appended automatically from Iowa Environmental Mesonet (mesonet.agron.iastate.edu), the observation nearest the event time.` NEO calls it when the report page opens.

* **Airports:** the report `location` when it is an ICAO code (or holds one in capitals), then the linked flight's departure and landing airports. Three at most.
* **Time:** the report `datetime` (UTC). When the report has a flight and that time is more than an hour outside the flight's block times, the flight's takeoff time is used for the phases PBT, STD, TXI, TOF and ICL, its landing time for APR and LDG, and the middle of the flight otherwise. The flight's departure and landing airports are looked up at its takeoff and landing times.
* **Nothing is written** for a `draft`, when the text already holds a METAR (a `DDHHMMZ` group or a wind group such as `24008KT`), when no airport or time is known, or when the archive has no observation within 45 minutes.
* The change is logged in the [change history](#change-history) as an `edit` of `met_conditions` with no `user` and the comment `METAR appended automatically from …`.

Same access as [View](#view-safety-report): a report the caller may not view answers `404`. Any other method answers `405`.

#### Response

```json
{
  "appended": true,
  "met_conditions": "Crosswind\n\nMETAR LELL 151230Z 24008KT 220V300 9999 SCT030 17/06 Q1004\nMETAR info appended automatically from Iowa Environmental Mesonet (mesonet.agron.iastate.edu), the observation nearest the event time.",
  "metars": [
    { "airport": "LELL", "observed": 1778848200, "raw": "LELL 151230Z 24008KT 220V300 9999 SCT030 17/06 Q1004" }
  ]
}
```

`met_conditions` is the text now stored. `observed` is `null` when the METAR came from the cache.

---

## Export Safety Reports (XLS)

<mark style="color:blue;">`GET`</mark> `/safety_reports/index/from:{from}/to:{to}/status:{status}/report_category:{category}/severity:{severity}/excel:true`

Download filtered safety reports as Excel. Same named params as the list endpoint. Send the `Authorization` header as on every call.

---

## Create Safety Report

<mark style="color:green;">`POST`</mark> `/safety_reports/create.json`

<mark style="color:green;">`POST`</mark> `/safety_reports/create/{flightId}.json`

Create a new safety report. By default the report is filed as `open`. Pass `status=draft` to save it privately as a **draft** instead (see [Drafts](#drafts)). Severity is derived automatically from `damages` and `personal_damages`. For a filed (`open`) report an `idn` is auto-generated (`YYYY/NNNNN`, child reports get `parentIdn-N`); a draft receives **no `idn`** until it is submitted.

On creation of an `open` report, the system sends notifications to crew members listed in `crew` and to the company's active users of these roles: Company Administrators (`user_group_id` 100), the roles the company switched on for `Safety.manage`, and Chief Pilots (150) while they hold `SafetyReport.readAll` or `Safety.manage`. Operations Managers (105) hold `Safety.manage` by rule and are not notified. **A draft sends no notifications.**

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| SafetyReport.name | string | Yes | Short event name |
| SafetyReport.status | string | No | `open` (default — files the report) or `draft` (saves it privately, no `idn`, no notifications) |
| SafetyReport.type | string | No | ICAO Annex 19 classification: `OCCURRENCE` (default) or `INFORMATION` |
| SafetyReport.severity | string | No | Only for `type` = `INFORMATION`: `information` (default) or `hazard`. Ignored for Occurrences (derived from damages). |
| SafetyReport.datetime | string | Yes | Event date/time. ISO 8601 with a zone (`2026-11-16T09:49:00Z`) is converted to UTC; a value without a zone (`2026-11-16 10:49`) is read as company local time. `SafetyReport.date` is accepted as an alias |
| SafetyReport.location | string | Yes | Event location (ICAO or free text) |
| SafetyReport.events | string | Yes | Description of what happened |
| SafetyReport.flight_phase | string | Yes | Flight phase code (see enumerations) |
| SafetyReport.safety_report_category_id | number | Yes | Category ID |
| SafetyReport.safety_report_department_id | number | No | Department ID (see [Form Options](#form-options-bulk)) |
| SafetyReport.user_id | string | No | Reporter. **Not client-controlled**: the reporter is always the authenticated user. The only value that changes anything is an **empty string**, which files the report anonymously (`user_id` stored as `NULL`). Any other value is ignored. |
| SafetyReport.flight_id | UUID | No | Linked flight ID |
| SafetyReport.flight_type_id | number | No | Flight type ID |
| SafetyReport.parent_id | UUID | No | Parent report ID (creates a child/related report). The parent must be a report of the caller's company, otherwise `404` `Linked safety report not found` |
| SafetyReport.damages | string | No | Aircraft damages (see enumerations) |
| SafetyReport.personal_damages | string | No | Personal damages (see enumerations) |
| SafetyReport.air_space | string | No | `controlled` or `uncontrolled` |
| SafetyReport.immediate_consequences | string | No | Occurrences: comma-separated list of consequence codes (see [List](#list-safety-reports)) |
| SafetyReport.actions | string | No | Immediate actions taken |
| SafetyReport.result | string | No | Outcome |
| SafetyReport.corrective_measures | string | No | Corrective measures |
| SafetyReport.met_conditions | string | No | Meteorological conditions |
| SafetyReport.risk_probability | string | No | Risk probability key (see enumerations) |
| SafetyReport.risk_severity | string | No | Risk severity key (see enumerations) |
| SafetyReport.mitigated_risk_probability | string | No | Mitigated probability key |
| SafetyReport.mitigated_risk_severity | string | No | Mitigated severity key |
| SafetyReport.crew | array | No | User IDs asked to file their own related report (top-level reports only) |
| User | array | No | Top level, beside `SafetyReport` (`data[User][]`): user IDs of the involved individuals. Each one is notified |
| Aircraft | array | No | Top level (`data[Aircraft][]`): IDs of the aircraft involved |

Any other top-level key is dropped before the save. A create always files a new report: a posted `SafetyReport.id` is ignored. A record nested inside `SafetyReport` (a key named after a related record, such as `Company`, `Flight`, `Upload` or `Comment`) is ignored too, and so is any entry of `User` or `Aircraft` that is not a plain id.

#### Severity derivation

Severity is determined by `type`:

**When `type` = `OCCURRENCE`** — derived server-side from damages; the posted `severity` is ignored.

| Condition | Derived Severity |
|-----------|-----------------|
| `damages` in `important`, `catastrophic` | `accident` |
| `personal_damages` in `serious`, `casualties` | `accident` |
| Otherwise (incl. `minimal` damage or `injuries`) | `incident` |

**When `type` = `INFORMATION`** — taken from the posted `severity`: `hazard` if the reporter marks it as a hazard, otherwise `information`. Damages do not affect it.

#### Response

The saved report itself, not wrapped in a key: every `SafetyReport` column plus the linked aircraft (`id`, `registration`).

```json
{
  "SafetyReport": {
    "id": "6a1f0c2e-3b7d-4c1e-9f0a-2d5b8e4c7a10",
    "idn": "2025/00043",
    "status": "open",
    "type": "INFORMATION",
    "severity": "information",
    "datetime": "2025-03-10 08:15:00"
  },
  "Aircraft": [
    { "id": "45", "registration": "EC-ABC" }
  ]
}
```

A rejected save answers `400` with `{"result": false, "message": "The safety report could not be saved. …", "errors": {…}}`; `message` lists the validation errors.

---

## Edit Safety Report

<mark style="color:green;">`POST`</mark> `/safety_reports/edit/{id}.json`

<mark style="color:orange;">`PUT`</mark> `/safety_reports/edit/{id}.json`

Update an existing safety report. The `id` can also be supplied in the request body as `SafetyReport.id`. It must be a single id: a list answers `404 Safety record not found`.

Edit permission follows the same rules as `allowEdit` in the view endpoint — the two are decided by the same code, so a report the view endpoint reports as editable can always be saved. Anyone else gets `400` `You are not authorized to edit this report`.

**What each editor may change.** Fields outside the caller's set are dropped silently; the rest of the save goes through.

| Editor | May change |
|--------|------------|
| Manager (`Safety.manage`) | Every field, including `reviewer_id` (only managers assign the reviewer) and `status`. `events` stays the reporter's own: a manager who is not the reporter cannot change it |
| Assigned reviewer (not a manager) | Only `actions`, `result`, `status`, `corrective_measures`, `reviewer_outcome` and the four risk fields. No involved individuals or aircraft |
| Reporter (neither of the above) | The report fields, involved individuals and aircraft. Not the risk fields, `corrective_measures`, `result`, `reviewer_outcome` or `status` (except submitting their own draft, see below) |

**Parent report.** Only a manager changes `parent_id`. The new parent must be a report of the caller's company (`404` `Linked safety report not found`) and cannot be the report itself (`400`). A changed `parent_id` posted by anyone else is ignored. An unknown report id and a report of another company both answer `404` `Safety record not found`.

**Risk acceptance.** Changing any of the four risk fields clears a recorded [risk acceptance](safety-assurance.md#accept-risk).

**Event date/time.** As on create, `date` is accepted as an alias for `datetime` — post either, with the same timezone rules. A value without a zone that equals the stored one to the minute is kept as it is.

**Immutable columns.** `user_id`, `company_id`, `idn`, `created`, `deleted`, `reported`, `assessed_at`, `closed_at`, `reviewer_assigned_at`, `risk_accepted_by`, `risk_accepted_at` and `risk_acceptance_note` are stripped from the request before the save. The reporter is fixed when the report is filed and no edit can move it — including the anonymity choice, which is a create-time decision. Posting any of these fields is not an error; they are silently ignored.

On save of a non-draft report, the report owner and the roles of the new-report notification (Company Administrators, the roles switched on for `Safety.manage`, and Chief Pilots while they hold `SafetyReport.readAll` or `Safety.manage`) are notified. If the status changed, the notification includes the old and new status. Newly added involved individuals and a newly assigned reviewer are notified too.

**Submitting a draft (`draft → open`).** The draft's author may promote their own draft to `open` by posting `status=open`. On this transition the report is assigned its `idn` and the same "new safety report" notifications a direct creation sends are fired **once**. Editing a draft that stays a draft, or any change to a draft, remains silent. A non-manager can only make the `draft → open` transition on their **own** draft; managers are unrestricted.

#### Request Body

Same fields as create (all optional on edit), wrapped under `SafetyReport`.

#### ECCAIRS section

`data[SafetyReportEccair][...]` carries the authority-reporting fields. It is stripped from the payload before the report is saved and stored separately, **only when the caller may export** (`Safety.manage` or assigned reviewer; never auditors). For anyone else it is ignored.

| Field | Type | Description |
|-------|------|-------------|
| event_types | int[] or JSON string | ECCAIRS event type ids (from [`eccairs_options`](#eccairs-options)). Duplicates removed; an empty value clears the list |
| occurrence_class | int | Occurrence class id; empty = derived from severity |
| operation_type | int | Operation type id; empty = flight type mapping, then Unknown |
| area_iso2 | string | ISO 3166 alpha-2 state of occurrence override |
| weather_relevant | string | `yes`, `no` or `unknown` |
| fatal_onboard, serious_onboard, minor_onboard, fatal_ground, serious_ground, minor_ground | int 0-9999 | Injury counts |

Values that are not valid ECCAIRS ids/codes are silently stored as `null`. `safety_report_id` and the export bookkeeping columns cannot be posted. If the report saved but the ECCAIRS upsert failed the response is `400` with an explicit message.

#### Response

```json
{
  "result": true,
  "message": "The safety report has been saved.",
  "errors": []
}
```

A rejected save answers `400` with `result: false`, a `message` that lists the validation errors, and `errors`.

---

## Drafts

A report saved with `status=draft` is a private working copy of its author:

- **Visibility:** returned only to the author (`SafetyReport.user_id`) in the [list](#list-safety-reports) and [view](#view-safety-report) endpoints, and excluded from every analytics/stats endpoint. Hidden from all other users, **including managers** — a non-author requesting a draft's `view` receives `404`.
- **No `idn`:** the yearly sequence number is assigned only when the draft is submitted, so abandoned drafts never consume a number.
- **Silent:** creating or editing a draft sends no notifications.
- **Submitting:** the author posts `status=open` to [Edit](#edit-safety-report); the report becomes `open`, receives its `idn`, and notifies crew/managers/involved individuals once.

Drafts are also what the neo client stores when a report is created offline: the queued report is replayed to `create.json` with its chosen `status` (`draft` or `open`) once connectivity returns.

---

## Change History

Every write against a safety report is appended to an audit trail. The trail is
**read-only** — there is no endpoint that edits or removes a row, and nothing in
the application updates one.

**Access.** The history is returned as `report.SafetyReportChange` on
[View Safety Report](#view-safety-report), and **only** to managers
(`Safety.manage`, the same bar `allowEdit` uses for "manager"). For every
other user, including the report's own author and an assigned reviewer, the key
is absent from the payload altogether. There is no separate endpoint.

> Reports created before this feature shipped have no history: there was nothing
> to reconstruct a trail from. A manager viewing one gets `"SafetyReportChange": []`.

#### Logged actions

| `action` | Written when |
|----------|--------------|
| `create` | The report is filed (or saved as a draft). Its diff is the opening state. |
| `submit` | A draft is promoted to `open`. Logged after the `idn` is assigned, so the row carries it. |
| `edit` | Any field change — the edit endpoint, the investigation modal and the management modal all land here. A save that moves no tracked field writes **no** row. |
| `delete` | The report is soft-deleted (also written for each child report). |
| `attachment_add` | A file is attached to the report (any upload path: direct-to-S3 `complete`, `confirm`, or the legacy multipart endpoint). `comments` holds the file name. |
| `attachment_remove` | An attached file is deleted. `comments` holds the file name. |
| `comment_add` | A comment is posted on the report. `comments` holds the comment text. |
| `comment_remove` | A comment is deleted. |

#### Response shape

```json
"SafetyReportChange": [
  {
    "id": "412",
    "action": "edit",
    "label": "Modified",
    "icon": "fa fa-pen-to-square",
    "class": "warning",
    "comments": null,
    "created": 1756636800,
    "user": { "id": "123", "name": "John", "surname": "Doe" },
    "fields": [
      {
        "field": "status",
        "label": "Status",
        "from": "open",
        "to": "closed",
        "from_label": "Open",
        "to_label": "Closed"
      },
      {
        "field": "events",
        "label": "Description of events",
        "kind": "text",
        "from": 412,
        "to": 508,
        "from_label": "412 characters",
        "to_label": "508 characters"
      },
      {
        "field": "involved_users",
        "label": "Involved individuals",
        "kind": "set",
        "from": ["12", "18"],
        "to": ["12"],
        "from_label": "Ann Lee, Bob Ray",
        "to_label": "Ann Lee"
      }
    ]
  }
]
```

Rows are ordered newest first. `user` is `null` when the actor could not be
resolved (a deleted account, or a change made outside a session).

#### Field entries

| Key | Description |
|-----|-------------|
| `field` | Column name, or `involved_users` / `aircraft` for the two association sets |
| `label` | English field name; localise from `field` if you have translations |
| `kind` | Absent for a plain value; `text` for a narrative column; `set` for an association |
| `from` / `to` | Raw stored values. For `kind: "text"` these are **character counts**, not content. For `kind: "set"` they are id arrays. |
| `from_label` / `to_label` | Display strings **resolved at write time** — see below. `—` marks an absent value. |

**Labels are historical.** `from_label` and `to_label` were resolved when the
change was made and are stored with the row. A pilot who is later renamed or
deleted, or a category that is later renamed, does not change what an old row
says. Render them as they arrive; do not re-resolve the ids.

**Narrative fields are not copied.** `events`, `actions`, `result`,
`corrective_measures` and `met_conditions` are logged as a size change only
(`kind: "text"`). Their comparison ignores markup, so a Quill re-wrap of
identical text writes no row.

#### Tracked fields

`idn`, `type`, `status`, `severity`, `name`, `datetime`, `location`,
`safety_report_department_id`, `safety_report_category_id`, `flight_phase`,
`air_space`, `damages`, `personal_damages`, `immediate_consequences`,
`flight_id`, `flight_type_id`, `parent_id`, `user_id`, `reviewer_id`,
`reviewer_outcome`, `risk_probability`, `risk_severity`,
`mitigated_risk_probability`, `mitigated_risk_severity`, `events`, `actions`,
`result`, `corrective_measures`, `met_conditions`, plus the `involved_users` and
`aircraft` sets.

`modified`, `company_id` and `deleted` are not tracked — the first is noise and
the other two never move on an edit.

---

## Suggestions

<mark style="color:green;">`POST`</mark> `/safety_reports/suggest.json`

Automated suggestions for the two judgements a report asks for. **Nothing is saved** — the caller decides whether to use them. Requires a `premium` or `unlimited` plan, like create.

Two modes, chosen by the body:

| Body (`data[SafetyReport]` or `{"SafetyReport": {...}}`) | Returns | Who may call |
|---|---|---|
| `name`, `events` (no `id`); optional `type` and `safety_report_department_id` (the form's current values) | `type` (Annex 19); for `INFORMATION`, `subtype` (`hazard`/`information`); `department` (id, only among the departments the company is offered — see [Form Options](#form-options-bulk)); `category` (id, with its `department_id`: within the suggested department, else the posted one); for occurrences, `phase` ([Flight Phase](#flight-phase) token) | anyone who may create a report |
| `id` of a saved report | `probability` and `severity` (ICAO initial risk), read from the stored report plus the company's count of reports in the same category over the last 12 months | managers (`Safety.manage`) and the report's assigned reviewer; others get `403` |

#### Response

```json
{
  "suggestion": {
    "type": null,
    "subtype": null,
    "probability": { "value": "possible", "confidence": 0.77, "alternative": null },
    "severity": { "value": "hazardous", "confidence": 0.35,
                  "alternative": { "value": "catastrophic", "confidence": 0.33 } }
  }
}
```

Each field is `null` when there is nothing to suggest (description under 40 characters, low confidence, feature disabled). In the classification mode `department`, `category` and `phase` are also returned when they match the form; the client shows only the ones that differ. Floors: department 0.8, category 0.5, phase 0.6. `value` uses the stored enumerations ([Type](#type-icao-annex-19-classification), [Risk Probability](#risk-probability), [Risk Severity](#risk-severity)). `confidence` is the probability placed on that value; `alternative` is a close second (≥ 0.25) for risk levels, when the reading is split. Floors: type 0.8, subtype 0.85, risk levels 0.3.

---

## Delete Safety Report

<mark style="color:red;">`GET`</mark> `/safety_reports/delete/{id}.json`

Soft-delete a safety report and all its child reports (sets `deleted = true`). Restricted to managers (`Safety.manage`); anyone else gets `404` `Action not allowed`, auditors `403`. The deletion is appended to the [change history](#change-history) of the report **and of every child** it cascades to.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | UUID | Safety report ID |

#### Response

```json
{
  "result": true,
  "message": "The safety report has been deleted."
}
```

---

## Stats

<mark style="color:blue;">`GET`</mark> `/safety_reports/stats.json`

Returns reference data for building statistics views: status, severity, flight phase, damages, and personal damages enumerations.

**Access:** this endpoint and the six `reports_by_*` endpoints below count every submitted report of the company, so they are for callers who read every safety report: `SafetyReport.readAll` or `Safety.manage`, auditors included (see [Access Control](#access-control)). Any other caller gets `403`. While the company has not set the permission, that is `user_group_id` up to 150 and auditors (250).

#### Response

```json
{
  "status": { ... },
  "severity": { ... },
  "flightPhase": {
    "APR": "Approach",
    "EMG": "Emergency Descent",
    "ENR": "En Route",
    "ICL": "Initial Climb",
    "LDG": "Landing",
    "MNV": "Maneuvering",
    "PIM": "Post-Impact",
    "PBT": "Pushback/Towing",
    "STD": "Standing",
    "TOF": "Takeoff",
    "TXI": "Taxi",
    "UND": "Uncontrolled Descent",
    "UNK": "Unknown"
  },
  "damages": {
    "none": "None",
    "minimal": "Minimal",
    "important": "Important",
    "catastrophic": "Aircraft destroyed"
  },
  "personalDamages": {
    "none": "No Injuries",
    "injuries": "Light injuries, no hospitalization.",
    "serious": "Serious injuries",
    "casualties": "Loss of Life"
  }
}
```

---

## Reports by Month

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_month/{months}.json`

Report counts per company calendar month, broken down by severity, oldest month first. The current month is included, so `months` = 6 returns 7 entries. Drafts are not counted. The response is a bare array, not wrapped in a key.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| months | number | Number of past months to include (default: 6) |

#### Response

```json
[
  {
    "timestamp": "2025 Jan",
    "total": 12,
    "accidents": 1,
    "incidents": 4,
    "inforepos": 6,
    "hazards": 1
  }
]
```

---

## Reports by Flight Type

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_flight_type.json`

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_flight_type/year:{year}.json`

Report counts grouped by flight type. Reports without a flight type are excluded.

{% hint style="info" %}
All the "Reports by …" endpoints leave drafts out. `year` is a company calendar year of the event date. In the category, severity and flight-phase answers `color` is a random colour, different on each call; only flight types carry a stored colour.
{% endhint %}

#### Named Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| year | `year:2025` | Filter by year |

#### Response

```json
{
  "totals": [
    { "name": "Training", "color": "#3498db", "total": 8 },
    { "name": "Revenue",  "color": "#2ecc71", "total": 3 }
  ]
}
```

---

## Reports by Category

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_category.json`

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_category/year:{year}.json`

Report counts grouped by safety report category.

#### Named Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| year | `year:2025` | Filter by year |

#### Response

```json
{
  "totals": [
    { "name": "Operational", "color": "#a1b2c3", "total": 10 },
    { "name": "Maintenance", "color": "#d4e5f6", "total": 4 }
  ]
}
```

---

## Reports by Severity

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_severity.json`

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_severity/year:{year}.json`

Report counts grouped by severity level.

#### Named Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| year | `year:2025` | Filter by year |

#### Response

```json
{
  "totals": [
    { "name": "Information", "color": "#1f6ac4", "total": 18 },
    { "name": "Incident",    "color": "#fcd319", "total": 5 },
    { "name": "Accident",    "color": "#ff260a", "total": 1 },
    { "name": "Hazard",      "color": "#fc19c3", "total": 2 }
  ]
}
```

---

## Reports by Flight Phase

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_flight_phase.json`

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_flight_phase/year:{year}.json`

Report counts grouped by flight phase.

#### Named Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| year | `year:2025` | Filter by year |

#### Response

```json
{
  "totals": [
    { "name": "Approach", "color": "#a1b2c3", "total": 7 },
    { "name": "Landing",  "color": "#d4e5f6", "total": 4 }
  ]
}
```

---

## Reports by Department

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_department.json`

<mark style="color:blue;">`GET`</mark> `/safety_reports/reports_by_department/year:{year}.json`

Report counts grouped by department. Reports with no department assigned are excluded.

#### Named Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| year | `year:2025` | Filter by year |

#### Response

```json
{
  "totals": [
    { "name": "Flight Operations - AOC", "total": 12 },
    { "name": "Maintenance & Engineering - CAMO", "total": 5 },
    { "name": "Cabin Crew", "total": 3 }
  ]
}
```

---

## Form Options (bulk)

<mark style="color:blue;">`GET`</mark> `/safety_reports/form_options.json`

Returns the departments available **to the authenticated user's company**, with their categories nested, in a single payload, both sorted by name. No login is required; without a session the full list is returned. This is the single source for the safety-report create form's dropdowns: a client caches the whole department/category tree in one request — used by the neo app at login so the form works **offline**.

**Filtered by company type.** `safety_report_department` is one global taxonomy shared by every company, so the list is narrowed here against `companies.type`:

| `companies.type` | Departments returned |
|------------------|----------------------|
| `school`, `club` | All except `Flight Operations - AOC` (1), `Flight Operations - SPO` (3), `Cabin Crew` (5) and `Flight Operations - Non-commercial (NCC/NCO)` (8) — a training organisation or aeroclub files its flights under `Flight Operations - ATO/DTO` (2) |
| `gen`, `aoc`, `spo`, unset | The full list |

The filter is on the offered list only: it never rejects a `safety_report_department_id` on create or edit, and a report already filed under a now-hidden department keeps it. A client that renders a stored department should not assume its id is present in this response.

#### Response

```json
{
  "departments": [
    {
      "id": "2",
      "name": "Flight Operations - ATO/DTO",
      "categories": [
        { "id": "131", "name": "Bird strike" },
        { "id": "133", "name": "Runway excursion" }
      ]
    },
    {
      "id": "4",
      "name": "Maintenance & Engineering - CAMO",
      "categories": [
        { "id": "142", "name": "Equipment failure" }
      ]
    }
  ]
}
```

---

## ECCAIRS (E5X) export

Builds an ECCAIRS Aviation 5.1.0.0 (RIT) `.e5x` package for a report. Used by the neo "Download E5X (ECCAIRS)" button. The XML is validated against the official XSD; a file that fails validation is never returned.

**Access:** a manager (`Safety.manage`), or the report's assigned reviewer (`reviewer_id`), on a report the caller may view (otherwise `404`, see [Access Control](#access-control)). **Auditors (250) never**, drafts and deleted reports excluded. A session whose `user_group_id` is missing or not a positive integer is refused (fail closed). No plan gating. The caller's group must also be granted `SafetyReports/e5x` and `SafetyReports/eccairs_options`.

### What is mapped

* **Date and time.** `SafetyReport.datetime` is the wall-clock time the user typed, i.e. local time in the **company timezone**. The XML carries `Local_Date` (that local date) and `UTC_Date` / `UTC_Time` (the same instant converted to UTC).
* **Aircraft.** The report's own linked aircraft (`Aircraft`, the `safety_reports_aircraft` link), not the aircraft of the linked flight. Exported: registration, serial number, manufacturer/model, and the aircraft category, propulsion type and mass group derived from the aircraft model's ICAO type description and the aircraft's max take-off mass. No engine count. A report with no aircraft omits the Aircraft entity (and lists `aircraft` as missing only for accidents/incidents).
* **Flight.** When linked, the flight adds the call sign and the departure/destination aerodromes.

### Check readiness

<mark style="color:blue;">`GET`</mark> `/safety_reports/e5x/{id}.json?check=1`

```json
{ "ok": false, "missing": ["event_types", "injury_counts", "weather_relevant"], "attachments": { "count": 4, "bytes": 25320016 } }
```

`missing` can contain `event_types`, `injury_counts`, `weather_relevant`, `aircraft`, `location`, `datetime`. `attachments.bytes` is the sum of the upload sizes and excludes the PDF, so a client can warn above the EASA 10 MB recommendation.

### Download

<mark style="color:green;">`POST`</mark> `/safety_reports/e5x/{id}`

`multipart/form-data`, no `.json` suffix:

| Field | Type | Description |
|-------|------|-------------|
| pdf | file | Optional. De-identified PDF rendered by the client; must start with `%PDF-`. Included as `report.pdf` |
| locale | string | Optional, e.g. `en` or `es_ES` (`^[a-z]{2}([_-][A-Za-z]{2})?$`). The client UI locale, used for the reporter language (`Reporter_S_Language`) only as a fallback: the reporter's own language setting (`user_credentials.language` of the report's `user_id`) wins; an anonymous report (`user_id` null) skips it. Last fallback `en` |

Success: `200`, `Content-Type: application/octet-stream`, `Content-Disposition: attachment; filename="2026-00012.e5x"` (slashes of the idn become `-`), `Cache-Control: private, no-store`. The zip holds `{idn}.xml`, `{idn}/report.pdf` and `{idn}/<each upload>`. An upload is named by its `display_name` (else its stored `filename`); when the display name has no extension the stored file's extension is appended, and duplicates become `name (2).ext`. The XML never maps a person-name field, and the server redacts the names of the people on the report (reporter, reviewer, crew) from the XML narrative (`Headline`, `Location_Name`, the long texts) and from the attachment names; any other name typed into free text cannot be detected. The PDF is rendered by the client: it omits the person-name fields but prints the narrative as written. A successful export sets `reported = 1`, increments `export_count` and writes a change-history entry (`action` `edit`, comment "Exported to ECCAIRS (E5X)").

| Code | Meaning |
|------|---------|
| 400 | `pdf` is not a PDF |
| 403 | Caller is not allowed to export (policy or ACL) |
| 404 | Report not found, belongs to another company, is deleted, or is a draft of another user (drafts are private to their author, as in [view](#view-safety-report)) |
| 405 | `GET` without `check=1` |
| 409 | Report is the caller's own draft: submit it first |
| 422 | `{ "result": false, "message": "...", "missing": [...] }` required data missing |
| 500 | XSD validation or packaging failed (details only in the server log) |

The export downloads every upload of the report from storage synchronously. The download path (`POST`, not `check=1`) raises PHP's `max_execution_time` to 300 s for that request; very large attachment sets can still approach the web server's own timeouts or memory limits. An upload missing from storage is skipped with a log warning.

### ECCAIRS options

<mark style="color:blue;">`GET`</mark> `/safety_reports/eccairs_options.json`

Value lists for the form. Requires login. Sent with `Cache-Control: private, max-age=86400`.

```json
{
  "eventTypes": [ { "id": 3000000, "parent": 0, "level": 1, "label": "Consequential Events" } ],
  "operationTypes": [ { "id": 1, "parent": 0, "level": 1, "label": "Commercial Air Transport" } ],
  "occurrenceClasses": [ { "id": 100, "label": "Accident" }, { "id": 200, "label": "Serious incident" } ]
}
```

`eventTypes` (3144 entries) and `operationTypes` (72) are flat lists describing a tree (`parent` is the parent id, `0` for roots; `level` the depth); `occurrenceClasses` (9) has no hierarchy. Labels are in English.
