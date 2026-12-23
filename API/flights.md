---
audience: [developers]
plan: api
---

# Flights

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

## Who can call what

Each endpoint first needs the role permission below; a role without it gets `403 ACL_DENIED`. The endpoint's own rules (company permissions such as **Flight.create**, crew membership, company settings) then apply, as described in each section. Every endpoint only sees flights of the caller's company.

| Endpoint | Roles (`user_group_id`) with the permission |
|----------|---------------------------------------------|
| `index`, `cancel`, `adsb`, `remark_check`, `change_diff`, `flight_authorizations/withdraw` | Every role |
| `view`, `link_add`, `link_delete`, `dispatch_document` | Every role except 240 (Cabin Crew) and 245 (Specialist) |
| `create`, `confirm`, `delete` | Every role except 175 (Theory Knowledge Instructor), 240, 245 and 250 (Auditor) |
| `kml` | Every role except 240, 245 and 250 |
| `dispatch` | 1–170, 180 and 190 |
| `dispatch_edit` | 1–150 (the endpoint refuses anyone above 150) |
| `preflight_sign` | Every role except 175 and 250 (and only the flight's PIC can sign) |
| `adsb_preview` | Every role except 180, 240, 245 and 250 |
| `flight_authorizations/check` | Every role except 250 |
| `manager/flight_authorizations/index`, `decide` | 1–150 (and only signers, see [Flight authorizations](#flight-authorizations)) |
| `manager/flights/audit`, `manager/flights/annuals` | 1–135, 150, 170, 180, 250 and 300 |
| `manager/flights/months` | 1–150, 170, 180 and 250 |

## Flight status

Every flight carries a single `status` field describing where it sits in its lifecycle.
It is the only lifecycle field on a flight: the legacy `draft` and `deleted` booleans
have been removed from both the database and every API response, and are no longer
accepted in requests.

| Status | Meaning |
|--------|---------|
| `DRAFT` | Unconfirmed flight created directly, without a schedule. The default for a newly created flight. |
| `SCHEDULED` | Unconfirmed flight created from a schedule booking. |
| `DELAYED` | Computed at read time only, never stored: a `SCHEDULED` flight whose scheduled time is more than one hour past. |
| `DISPATCHED` | Dispatched through the dispatch/FRAT flow, not yet confirmed. |
| `PENDING_AUTHORIZATION` | Confirmed by the crew outside the schedule and waiting for a chief pilot's decision (see [Flight authorizations](#flight-authorizations)). Counts as unconfirmed everywhere: not in logbooks, aircraft hours, bills or duty records. Nobody can edit, cancel, delete or dispatch it until it is decided or the request is withdrawn. |
| `LANDED` | Confirmed flight. Only `LANDED` flights count toward logbooks, aircraft hours, duty records, billing and reports. |
| `CANCELED` | Removed while still unconfirmed (was `draft = 1`, `deleted = 1`). |
| `DELETED` | Removed after having been confirmed (was `draft = 0`, `deleted = 1`). |

Mapping from the old booleans, for clients migrating off them:

| Old condition | Equivalent status filter |
|---------------|--------------------------|
| `draft = 0 AND deleted = 0` | `status = LANDED` |
| `draft = 1 AND deleted = 0` | `status IN (DRAFT, SCHEDULED, DELAYED, DISPATCHED, PENDING_AUTHORIZATION)` |
| `deleted = 0` | `status NOT IN (CANCELED, DELETED)` |
| `deleted = 1` | `status IN (CANCELED, DELETED)` |

---

## List Flights

<mark style="color:blue;">`GET`</mark> `/flights/index/page:{page}/from:{from}/to:{to}/aircraft:{aircraftId}/pilot:{pilotId}/base:{baseId}/flight_type:{typeId}/.json`

Retrieve a paginated list of flight records with optional filters. With no filters, `GET /flights/index.json` returns page 1.

{% hint style="warning" %}
The old `/flights/load/…` URL is deprecated. It still returns the same response, but new integrations should use `/flights/index/…`.
{% endhint %}

#### Path Parameters

All filter parameters are optional — use empty string to skip a filter.

| Parameter | Type | Description |
|-----------|------|-------------|
| page | number | Page number (starts at 1) |
| from | string | Start date filter (YYYY-MM-DD), on the off-blocks time |
| to | string | End date filter (YYYY-MM-DD), inclusive |
| aircraft | string | Aircraft ID filter. Several ids can be sent comma-separated |
| pilot | string | Pilot user ID: flights where they are PIC, SIC or supervisor, plus their own unconfirmed flights |
| pilot_group | string | Pilot group ID(s), comma-separated: flights whose PIC or SIC is in the group. `user_group_id ≤ 150` only; ignored for others |
| base | string | Base ID filter |
| flight_type | string | Flight type ID filter |
| flight_rules | string | `VFR` or `IFR` |
| limit | number | Records per page (optional, default 20, max 20000) |

#### Which flights are listed

* Only live flights: cancelled and deleted ones are never listed.
* Confirmed (`LANDED`) flights of the company are listed to everyone. Unconfirmed flights (draft, scheduled, dispatched, awaiting authorization) are listed only to their creator, PIC, SIC and supervisor, except for `user_group_id ≤ 150`, who see every unconfirmed flight of the company.
* For `user_group_id` 151–209 (Flight Instructor, Theory Knowledge Instructor, Captain, Pilot, Student Pilot) the `pilot` filter is always their own id when they send none. A deactivated user always gets their own flights only.

#### Example

```
GET /flights/index/page:1/from:2025-01-01/to:2025-03-31/aircraft:/pilot:/base:/flight_type:/.json
```

#### Response

```json
{
  "flights": [
    {
      "Flight": {
        "id": "d8341df8-dec4-4e5e-9ee3-74780b3e0f41",
        "date": "2025-03-10",
        "status": "LANDED",
        "callsign": "EC-ABC",
        "departure_airport": "LEMD",
        "landing_airport": "LEBL",
        "offblocks_time": 1741593600,
        "takeoff_time": 1741594500,
        "landing_time": 1741598100,
        "onblocks_time": 1741598700,
        "block_time": 5100,
        "flight_time": 3600,
        "rules": "VFR",
        "landings": 1,
        "engine_starts": 1,
        "pax": "2",
        "oil": 0.5,
        "fuel": 45,
        "fuel_start": null,
        "fuel_end": null,
        "cargo": "0",
        "night_flight_time": 0,
        "ifr_flight_time": 0
      },
      "Base": {
        "id": "5",
        "name": "Madrid Base"
      },
      "Aircraft": {
        "id": 45,
        "registration": "EC-ABC",
        "multiengine": false,
        "multipilot": false,
        "simulator": false,
        "AircraftModel": {
          "name": "C172",
          "icao": "C172",
          "AircraftManufacturer": { "name": "Cessna" }
        }
      },
      "FlightType": {
        "id": 1,
        "name": "Training",
        "color": "#3498db",
        "pic_flight_time": "pic",
        "sic_flight_time": "none",
        "supervisor_flight_time": "none"
      },
      "Pic": {
        "id": 123,
        "user_group_id": 110,
        "UserDetail": {
          "name": "John",
          "surname": "Doe",
          "id": 123
        }
      },
      "Sic": null,
      "Supervisor": null,
      "UserTrainingFlight": [],
      "FlightLeg": []
    }
  ],
  "paginate": {
    "page": 1,
    "current": 1,
    "count": 156,
    "prevPage": false,
    "nextPage": true,
    "pageCount": 7,
    "limit": 25
  },
  "time": 804600
}
```

`time` is the total block time of **every** flight matching the filters (not only this page), in seconds. Each row also carries `Aircraft.fuel_tracking` and `Aircraft.fuel_type`, the flight's training missions (`UserTrainingFlight`, with `TrainingFlight.name` and `completed`) and its legs (`FlightLeg`, see [Flight legs](flight-legs.md)).

#### Pagination

| Field | Type | Description |
|-------|------|-------------|
| page | number | Requested page |
| current | number | Current page |
| count | number | Total number of records |
| prevPage | boolean | Whether a previous page exists |
| nextPage | boolean | Whether a next page exists |
| pageCount | number | Total number of pages |
| limit | number | Records per page |

#### Time Fields

Flight times (`block_time`, `flight_time`, `night_flight_time`, `ifr_flight_time`) are returned in **seconds**.

#### Timezone

The clock fields `offblocks_time`, `takeoff_time`, `landing_time` and `onblocks_time` are unix seconds (UTC). The flight `date`, the `from` / `to` filters and any wall-clock times you submit (`start`, `takeoff`, `landing`, `end`) are read in the company's **flight timezone**. This is `CompanySetting.flight_timezone_id` when set, otherwise the company timezone (`CompanyDetail.timezone_id`) — see [Company Settings](company.md). Schedules and trainings use the company timezone regardless.

---

## View Flight

<mark style="color:blue;">`GET`</mark> `/flights/view/{id}.json`

Retrieve full details for a single flight, including crew, airports, audit trail, and permissions.

Users with `user_group_id` 171–249 (Theory Knowledge Instructor, Captain, Pilot, Student Pilot) may only view flights they are involved in (creator, PIC, SIC, supervisor, or a manager of the aircraft). Otherwise returns `403 Forbidden`. Auditors (250) and every group up to 170 see any flight of the company. Cabin Crew (240) and Specialist (245) have no access (`403 ACL_DENIED`). An id outside your company returns `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Flight ID |

#### Response

```json
{
  "flight": {
    "Flight": {
      "id": "d8341df8-dec4-4e5e-9ee3-74780b3e0f41",
      "date": "2025-03-10",
      "status": "LANDED",
      "callsign": "EC-ABC",
      "departure_airport": "LEMD",
      "landing_airport": "LEBL",
      "offblocks_time": 1741593600,
      "takeoff_time": 1741594500,
      "landing_time": 1741598100,
      "onblocks_time": 1741598700,
      "block_time": 5100,
      "flight_time": 3600,
      "night_flight_time": 0,
      "ifr_flight_time": 0,
      "rules": "VFR",
      "crosscountry": true,
      "multiengine": false,
      "landings": 1,
      "fuel": 45.5,
      "oil": null,
      "pax": "1",
      "cargo": null,
      "route": "LEMD DCT LEBL",
      "remarks": "",
      "pf": "PIC",
      "pic_id": 123,
      "sic_id": null,
      "can_manage_links": true
    },
    "Base": { "id": "5", "name": "Madrid Base", "airport_id": "100" },
    "Aircraft": {
      "id": 45,
      "registration": "EC-ABC",
      "photo": "https://...",
      "adsb": "ABC123",
      "multipilot": false,
      "active": true,
      "AircraftModel": {
        "name": "C172",
        "icao": "C172",
        "AircraftManufacturer": { "name": "Cessna" }
      },
      "hours": 12500,
      "landings": 8900
    },
    "FlightType": {
      "id": 1,
      "name": "Training",
      "color": "#3498db",
      "description": "Training flights"
    },
    "Pic": {
      "id": 123,
      "active": true,
      "pilot": true,
      "deleted": false,
      "user_group_id": 110,
      "UserGroup": { "role": "pilot", "name": "Pilot" },
      "UserDetail": { "name": "John", "surname": "Doe", "photo": null, "id": 123 },
      "function": "Pilot in Command"
    },
    "Sic": null,
    "Supervisor": null,
    "DepartureAirport": {
      "id": "100",
      "name": "Adolfo Suárez Madrid–Barajas",
      "lat": 40.4719,
      "lon": -3.5626
    },
    "LandingAirport": {
      "id": "101",
      "name": "Josep Tarradellas Barcelona–El Prat",
      "lat": 41.2971,
      "lon": 2.0785
    },
    "FlightChange": [
      {
        "id": 890,
        "flight_id": "5678",
        "user_id": 123,
        "action": "create",
        "fields": null,
        "comments": null,
        "created": 1741600200,
        "User": {
          "id": 123,
          "UserDetail": { "name": "John", "surname": "Doe", "id": 123 },
          "UserGroup": { "role": "pilot" }
        }
      }
    ],
    "Upload": [],
    "SafetyReport": [],
    "FlightPassenger": [],
    "FlightFratResult": [],
    "FlightLeg": [],
    "FlightLink": [
      { "id": 12, "provider": "flysto", "external_id": "os327yac", "url": "https://www.flysto.net/logs/os327yac", "label": null, "source": "auto", "user_id": null, "created": 1741600000, "can_remove": true }
    ],
    "PreflightSignature": null
  },
  "distance": 267,
  "canConfirm": true,
  "canEdit": true,
  "canCreate": true,
  "flight_authorization": null,
  "changeNames": {
    "create": { "icon": "fa fa-pencil-ruler", "name": "Create", "class": "info" },
    "confirm": { "icon": "fa fa-check-circle", "name": "Confirmation", "class": "success" },
    "edit": { "icon": "fa fa-exclamation-triangle", "name": "Modified", "class": "warning" }
  }
}
```

`FlightChange[].action` is one of `create`, `draft`, `dispatch`, `confirm`, `edit`, `cancel`, `delete`, `legs`, `preflight` or `links`; `changeNames` gives the label of each. `created` is unix seconds.

`flight.SafetyReport` lists the safety reports linked to the flight that the caller may view, each with `id`, `idn`, `status`, `severity`, `name` and `flight_id`: every submitted report for a caller who reads every safety report, otherwise the submitted reports the caller wrote or is the reviewer of, those of a flight the caller was crew of, and the published ones. The reports a caller can open only as an involved person, as the owner of a safety action or through the report they belong to are not in this list: open them from [Safety Reports](safety-reports.md#access-control). A draft is listed only for its author, and a deleted report is not listed.

#### Aircraft log row

`flight.AircraftLog` is this flight's row in the aircraft logbook, with `total_time`, `meter` and `time`. The fields are `null` until the flight is confirmed. `meter` is the flight's Hobbs end reading on an aircraft counted on Hobbs time (`htime`), its tach end reading on one counted on Tach meter (`tmeter`), and `null` otherwise. If `total_time` is above `meter`, the reading was below the recorded hours and was not used: the flight added `time` instead. See [Aircraft logbook](../aircraft/aircraft-logbook.md#when-a-meter-reading-is-not-used).

#### Other blocks

* `Pic.function`, `Sic.function`, `Supervisor.function`: the logbook function the flight type gives each seat (for example `Pilot in Command`, `Dual Received`), or `null`.
* `flight.FlightPassenger`: the passenger list, in boarding order. `flight.FlightFratResult`: the risk assessments given at dispatch (`score`, `band` `LOW`/`MEDIUM`/`HIGH`, `data`, `user_id`), newest first.
* `flight.UserBill`, `flight.UserBillPackageFlight`, `flight.BillRate`, `flight.BillUser`: how the flight was billed. `flight.Schedule`: the booking the flight came from, if any. `flight.UserTrainingFlight`: training missions flown, each with `enrollment_id`, `requires_authorization` and the mission `authorization` it used (`granted_by_name`, `granted_at`, `limitations`, `used_by_this_flight`), when the course gates missions behind an authorization.
* `flight.PreflightSignature`: only present when the company has the technical log on; see [Preflight Signature](#preflight-signature).
* `flight.FlightLink`: links on the flight (a FlySto or CloudAhoy analysis, a video), each with `can_remove`. FlySto and CloudAhoy links are hidden from Student Pilots and the groups after them unless the company lets students see them. `Flight.can_manage_links` tells whether the caller may add links; see [Flight links](#flight-links).
* `flight_authorization`: the flight's latest [authorization](#flight-authorizations) request, or `null` when it never needed one:

```json
{
  "id": "3f0e…",
  "kind": "CONFIRM",
  "status": "PENDING",
  "reason": "SIC_CHANGED",
  "detail": "Booked: Anna Lee. Flown: Tom Hart.",
  "previous_status": "DISPATCHED",
  "decision_reason": null,
  "decided_by_name": null,
  "decided_at": null,
  "can_withdraw": true
}
```

#### Previous versions

Each edit of a confirmed flight keeps a copy of the flight as it was. `GET /flights/view/{copyId}/version:1.json`, with the `copy_id` of a `FlightChange` row, returns that copy plus `history`: the change row and `diff`, the fields that differ from the live flight (`label`, `type` — `text`, `number`, `datetime` in unix seconds or `date` — `before`, `after`). For a single change, see [Change Diff](#change-diff).

#### Flight legs

`flight.FlightLeg` lists the flight's legs (sorties such as skydiving lifts or tows), ordered by `sequence`. It is an empty array when the flight has none. Legs are read and written through their own endpoints, never through Create or Update Flight: see [Flight legs](flight-legs.md).

#### Permission Flags

| Field | Type | Description |
|-------|------|-------------|
| canConfirm | boolean | The caller's role holds the **Flight.confirm** company permission |
| canEdit | boolean | The caller's role holds **Flight.edit** (edit any flight, delete flights) |
| canCreate | boolean | The caller's role holds **Flight.create** |

These are the company permissions of the caller's role, not a verdict on this flight: the 12-hour self-edit rule, crew membership and the flight's status still apply (see [Authorization](#authorization)).

---

## Create or Update Flight

<mark style="color:green;">`POST`</mark> `/flights/create.json`

Create a flight record, or update an existing one. A new flight is **always saved as `DRAFT`**, whatever `status` you send. To make it count towards the logbook, aircraft hours, duty records and billing, [confirm it](#confirm-flight) afterwards. Creating and confirming are two separate calls, so a reviewed flight can be entered first and approved afterwards.

The flight is created in the company of the API key, and its creator (`user_id`) is the user the key is bound to.

#### Request Body

Send a JSON body with a top-level `Flight` object:

```json
{
  "Flight": {
    "aircraft_id": 45,
    "flight_type_id": 1,
    "date": "2026-10-07",
    "callsign": "EC-ABC",
    "rules": "VFR",
    "departure_airport": "LEMD",
    "landing_airport": "LEBL",
    "offblocks_time": 1791360000,
    "takeoff_time": 1791360900,
    "landing_time": 1791364500,
    "onblocks_time": 1791365100,
    "landings": 1,
    "pic_id": 123,
    "comments": "Created from approved post-flight sheet"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| aircraft_id | integer | Yes | Aircraft ID. Without it the request is rejected with `400 Missing aircraft`. |
| flight_type_id | integer | Yes (create) | Flight type ID, from [`/flight_types/index.json`](flight-types.md#list-flight-types). |
| date | string | Yes | Flight date, `YYYY-MM-DD`. |
| callsign | string | Yes | Callsign. Must not be empty. |
| rules | string | Yes (create) | `VFR` or `IFR`. |
| departure_airport | string | Yes | Departure airport, as returned in `Flight.departure_airport` by [View Flight](#view-flight). |
| landing_airport | string | Yes | Landing airport, same format. |
| offblocks_time | integer | No | Off-blocks time, unix seconds. |
| takeoff_time | integer | No | Take-off time, unix seconds. |
| landing_time | integer | No | Landing time, unix seconds. |
| onblocks_time | integer | No | On-blocks time, unix seconds. |
| night_flight_time | integer \| string | No | Night time, in seconds or `HH:MM`. Capped to the block time. Defaults to `0`. |
| ifr_flight_time | integer \| string | No | IFR time, in seconds or `HH:MM`. Capped to the block time. Defaults to `0`. |
| landings | integer | No | Number of landings (cycles). Defaults to `0`. |
| engine_starts | integer | No | Number of engine starts. Non-numeric values are stored as `null`. |
| pic_id | integer | No at creation, **required to confirm** | Pilot in command. |
| sic_id | integer | No | Second in command. |
| supervisor_id | integer | No | Supervisor. |
| tach_start, tach_end | number | Conditional | Tach readings. Required to confirm when the aircraft counts its airframe hours on the tach. The end cannot be lower than the start. `0` counts as not entered, except a `0` start on a new meter: accepted when the end is at most 1.2 × the longer of `block_time` and `flight_time` (in hours) + 0.5. The same applies to the Hobbs readings. |
| hobbs_start, hobbs_end | number | Conditional | Hobbs readings. Required to confirm when the aircraft counts its airframe hours on the Hobbs meter. The end cannot be lower than the start. |
| fuel | number | No | Fuel **uplifted** with the flight (before or after it), in the uplift unit (`CompanySetting.fuel_uplift_unit`, else the aircraft's `fuel_tracking`). Seeds the flight's refuelling, see [Refuelings](refuelings.md). |
| fuel_start, fuel_end | number | No | Fuel on board at engine start / shutdown, in the aircraft's gauge unit (`Aircraft.fuel_tracking`). Fuel used is worked out from them and the legs' uplifts, never stored: see [Flight legs → Fuel](flight-legs.md#fuel). |
| comments | string | No | Free-text change note, stored in the flight's change history. |
| id | string | No | Include the ID of an existing flight to **update** it instead of creating one. |
| client_id | string | No | Your own id for the flight, for safe retries. See [Safe retries with `client_id`](#safe-retries-with-client_id). |

Outside the `Flight` object:

| Field | Type | Description |
|-------|------|-------------|
| FlightPassenger[n] | object | Passengers: `name`, `surname`, `document`, `dob`, `seat`. Only stored when `FlightPassengerSubmitted` is sent. |
| FlightPassengerSubmitted | `1` | Send it with the list (even an empty one) to replace the stored passenger list. Leave it out and the stored list is untouched. |
| UserTrainingFlight[n] | object | Training missions flown on this flight (`training_flight_id`, `user_id`, …), as the NEO flight form sends them. Once the flight has a block time, each mission needs its own time (`MISSION_TIME_REQUIRED` below). |

Fields you send as `HH:MM` strings (`night_flight_time`, `ifr_flight_time`, `flight_time`, `block_time`) are converted to seconds. For the four event times, send unix seconds: this is the form the API returns, and it avoids any time-zone ambiguity. As a convenience the API also accepts the strings `start`, `takeoff`, `landing` and `end` (`HH:MM`), combined with `date` into the off-blocks, take-off, landing and on-blocks times.

#### Calculated fields

When all four event times are present, the API calculates `block_time` (on-blocks minus off-blocks) and `flight_time` (landing minus take-off) unless you send them. If a time falls before the previous event (for example a flight across midnight), it is moved forward one day. When any of the four times is missing, `block_time` and `flight_time` are left empty and the flight cannot be confirmed.

#### Authorization

* To **create** a flight, the caller must hold the **Flight.create** company permission; otherwise the API returns `403 Forbidden` ("not authorized to create a flight draft").
* Users above Company Administrator (`user_group_id > 110`) cannot create flights dated before today minus the company's **logbook block window** (`flights_block_days`), when one is set.
* To **update** a **confirmed** flight, the caller must be one of:
  * Company Administrator, Operations Manager or Compliance & Safety Manager (`user_group_id <= 110`): always.
  * A holder of the **Flight.edit** permission: any confirmed flight, at any time.
  * The flight's PIC or its creator: only within 12 hours of its off-blocks time.

  Anyone else gets `400` ("not authorized to edit a flight"). Other crew members (SIC, supervisor) without **Flight.edit** cannot edit a confirmed flight. The error body carries `"error": "FLIGHT_EDIT_NOT_ALLOWED"`, `"self_edit_window_hours": 12` and a `reason`:

  | `reason` | Meaning |
  |---|---|
  | `NOT_PIC_OR_CREATOR` | The caller is neither the PIC nor the creator, and has no **Flight.edit**. |
  | `SELF_EDIT_WINDOW_EXPIRED` | The caller is the PIC or creator, but more than 12 hours have passed since off-blocks. |
  | `NO_OFFBLOCKS_TIME` | The caller is the PIC or creator, but the flight has no off-blocks time, so the 12-hour window cannot apply. |

  Branch on `error` and `reason`, never on `message`.
* To update an **unconfirmed** flight (draft, scheduled, dispatched), the caller needs the **Flight.create** permission.
* Only flights in the caller's own company can be updated. Cancelled or deleted flights cannot (`400 You cannot modify a deleted flight`).
* A flight **awaiting authorization** (`PENDING_AUTHORIZATION`) cannot be changed: `400` "This flight is awaiting authorization. Withdraw the request first to change it." (a `client_id` replay gets the stored flight with `"warning": "edit_not_allowed"` instead).
* With **Block flights outside the schedule** on, an edit of a confirmed flight that changes its crew, aircraft or block times is checked against the schedule again. When the edited flight no longer matches its booking, the edit is saved and the response carries `authorization` (an `EDIT` request for a chief pilot to review, see [Flight authorizations](#flight-authorizations)). When someone on its crew already has a flight waiting for authorization, the edit is refused with `400` and `"error": "FLIGHT_AUTHORIZATION_PENDING"`.

#### Response

On success the API returns the saved flight with its aircraft and crew:

```json
{
  "Flight": {
    "id": "9a1b2c3d-...",
    "status": "DRAFT",
    "date": "2026-10-07",
    "callsign": "EC-ABC",
    "block_time": 5100,
    "flight_time": 3600
  },
  "Aircraft": { "id": 45, "registration": "EC-ABC" },
  "Pic": { "id": 123 },
  "Sic": null,
  "premium_process": true
}
```

Keep `Flight.id`: you need it to confirm, view, update or cancel the flight.

The response can also carry:

| Field | When |
|-------|------|
| `type_rating_warning` | A crew seat is not covered by a required type rating (see below). |
| `grounded_warning` | `{ message, report_id }`: the aircraft was grounded at the flight's time, and the caller may still log it (`user_group_id` 1, 100, 105, 110, 150, 300, or a manager of the aircraft). |
| `authorization` | `{ id, reason, kind, message }`: the edit opened a flight authorization request. |
| `warning` | `edit_not_allowed` or `flight_removed`, on a `client_id` replay (see below). |

#### Refusals answered with `result: false`

Some refusals answer HTTP `200` with `{ "result": false, "code": "…", "message": "…" }` and save nothing. Branch on `code`:

| `code` | When |
|--------|------|
| `AIRCRAFT_GROUNDED` | A new flight, or a draft moved to another aircraft, on an aircraft that had an open **Grounded** report at the flight's time, when the company enforces grounding. `user_group_id` 1, 100, 105, 110, 150, 300 and the aircraft's managers get `grounded_warning` instead. |
| `CERTIFICATES_REQUIRED` | The company has **Require pilot documentation** (`require_pic_docs`) and **Block pilots without certificates** (`block_pic_without_docs`) on, the caller's `user_group_id` is 150 or above, and the PIC lacks a certificate the flight type requires for the PIC seat on the flight's date. Unconfirmed flights only. |
| `MISSION_TIME_REQUIRED` | The flight has a block time and a training mission sent with it has none. |
| `FORM_REQUIRED` | A new flight still owes a mandatory before-dispatch form (preflight, first flight of the day, solo). `forms` lists them. Send the `form_token` the form was filled against to link it. |

None of these refuse a request that carries a `client_id`: an offline flight is always kept as sent.

#### Type rating warning

Logging a flight is never refused for a missing type rating: the flight has happened, and refusing it would lose the logbook record. When the aircraft requires a type rating and a crew seat is not covered (see [Type rating requirement](schedules.md#type-rating-requirement)), the saved flight carries `type_rating_warning`, with the same fields as the [compliance `type_rating` block](flight-types.md#type-rating) plus a `message`:

```json
{
  "Flight": { "id": "bcc2…", "status": "DRAFT" },
  "type_rating_warning": {
    "required": true,
    "ok": false,
    "uncovered": ["pic"],
    "message": "This aircraft requires a class or type rating. No valid class or type rating for CESSNA 172 Skyhawk: Antonio Oreilly (PIC)."
  }
}
```

It is checked on a new flight, and on an update only when the aircraft, a crew seat or the date changes. Offline-synced flights get the same answer.

#### Safe retries with `client_id`

If your integration may send the same new flight more than once (it queues requests while offline, or retries after a timeout), add a `client_id` to the `Flight` object: your own id for that flight, up to 64 characters of letters, digits, `_` and `-`, unique within your company.

* The first request creates the flight and stores the `client_id`.
* Any later request with the same `client_id` and **no** `Flight.id` updates that flight instead of creating another one, with the same rules as an update by `Flight.id`.
* If that update is refused because your company doesn't allow editing confirmed flights after 12 hours, the request still succeeds: the response is the stored flight, unchanged, with `"warning": "edit_not_allowed"`.
* If the flight has since been cancelled or deleted, the response is that flight, unchanged, with `"warning": "flight_removed"`. It is never restored.

`client_id` is set once, on create; an update never changes it.

If validation fails the HTTP status is still `200`, but the body is an error object. Always check for `error`:

```json
{
  "error": true,
  "validation": {
    "callsign": ["Callsign can not be empty"],
    "landing_time": ["Landing time can not be after OBT."]
  }
}
```

An end reading below its start is refused the same way, under `validation.hobbs_end` or `validation.tach_end`, for any aircraft that records that meter. A reading left out of the request is compared using the value stored on the flight. Saves that do not mention a reading are not checked.

#### Updating only some fields

An update (`Flight.id` set) keeps any field the request leaves out, including times, durations, night and IFR time, and landings. To clear a time, send it empty. If you send any time and leave out `block_time` or `flight_time`, those two are worked out again from the times. Updating a `DRAFT` or other unconfirmed flight still needs `aircraft_id`.

| Message | Cause |
|---------|-------|
| `Missing aircraft` | `aircraft_id` missing (`400`). |
| `Missing flight type` | `flight_type_id` missing on a new flight. |
| `Invalid flight rules` | `rules` is not `VFR` or `IFR`. |
| `Missing a valid date` | `date` missing or not `YYYY-MM-DD`. |
| `Landing time can not be after OBT.` | Landing time later than on-blocks time. |
| `Flight date is outside the allowed logbook window (N days).` | Date older than the company's logbook block window (`400`). |
| `Flight not found` | The `id` does not belong to a live flight in your company (`404`). |

#### Recommended flow for an integration

1. `POST /flights/create.json` with the flight data. Check the response for `error`.
2. Let a person review the saved draft (for example with [View Flight](#view-flight)).
3. `POST /flights/confirm/{id}.json` when approved. Confirmation needs a block time, an aircraft and a PIC. It also needs the flight to have landed already and the tach or Hobbs readings, where the aircraft requires them. It is blocked if the flight overlaps another confirmed flight on the same aircraft.

{% hint style="info" %}
Creating a flight through the API follows the same rules as the NEO flight form. Premium and Unlimited companies also get the training-mission, duty-time and schedule updates described for the NEO app, because the same endpoint serves both.
{% endhint %}

---

## Cancel Flight

<mark style="color:green;">`POST`</mark> `/flights/cancel.json`

Cancel (soft-delete) a flight record. The flight moves to `CANCELED` if it was still unconfirmed, or to `DELETED` if it had already been confirmed (`LANDED`), and a `cancel` entry is added to its change history. There is **no date restriction** — a flight can be cancelled at any time, including flights dated in the past.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | string | Yes* | Flight ID to cancel |
| client_id | string | No | Instead of `id`: the `client_id` the flight was created with (see [Safe retries](#safe-retries-with-client_id)). Use it when you can't know whether your create reached the server. Unknown `client_id` returns `404`. |
| reason | string | Yes | Reason for cancellation |
| text | string | No | Free-text note stored with the cancellation |
| notify | string | No | `"true"` to notify the other crew: an in-app message (email if urgent alerts are on) for PIC/SIC, plus a push notification to PIC, SIC and supervisor except the caller. WhatsApp (`flightchange` template) is sent only to crew with `User.whatsapp` on whom the push reached on no device. |

\* Send either `id` or `client_id`.

#### Authorization

The caller must satisfy **at least one** of the following, otherwise the request returns `400 Not authorized`:

* Has the **Flight.create**, **Flight.edit**, or **Flight.confirm** company permission, or
* Is a crew member of the flight — the **PIC** (`pic_id`), **SIC** (`sic_id`), or **Supervisor** (`supervisor_id`), or
* Is the user who created the flight (`user_id`).

Company Administrators, Operations Managers, and Compliance & Safety Managers hold these permissions by default. Note that the front-end only surfaces the Cancel action for unconfirmed flights; the endpoint itself does not restrict by status, except that a flight **awaiting authorization** cannot be cancelled (`400`, withdraw the request first). Cancelling gives back any training mission authorization the flight had used.

Only flights of the API key's company can be cancelled; any other id returns `404 Flight not found`.

#### Repeating a cancel

Cancelling a flight that is already `CANCELED` or `DELETED` is not an error: the response is `{"result": true, "warning": "already_removed"}`, nothing changes and nobody is notified. A client that queues cancellations while offline can therefore safely send one twice.

---

## Confirm Flight

<mark style="color:green;">`POST`</mark> `/flights/confirm/{id}.json`

Confirm an unconfirmed flight (moves it to `status = LANDED`, updates aircraft books, billing, and duty records). The flight must already have a block time, aircraft, and PIC, and its on-blocks time must be in the past. Requires the **Flight.confirm** company permission; when `require_flight_password` is enabled on the company, a `pass` field with the caller's password is also required.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| pass | string | Conditional | The caller's password, when the company has `require_flight_password` on |
| client_id | string | No | Confirm by `client_id` instead of the id in the URL (see below) |
| offline | `1` | No | The confirmation was given on a device without signal and is sent now |
| paper | `1` | No | A late entry of a paper technical log signed earlier |
| signed | integer | With `offline` / `paper` | Unix time the confirmation was signed. Must be no more than 5 minutes ahead and no older than 7 days; a `paper` time outside that is refused with `400` |

#### Response

```json
{
  "result": {
    "flight": "d8341df8-dec4-4e5e-9ee3-74780b3e0f41",
    "block_time": 5100,
    "flight_time": 3600,
    "callsign": "EC-ABC",
    "aircraft_time": 3330.62,
    "aircraft_landings": null,
    "status": "LANDED",
    "change": true,
    "plan": "premium",
    "billing": { "…": "…" },
    "duty": { "…": "…" }
  },
  "aircraft": { "…": "the aircraft's updated hours" },
  "adsb": { "status": "pending" }
}
```

`billing` and `duty` are left out on the Free plan.

#### Confirming by `client_id`

If you created the flight with a [`client_id`](#safe-retries-with-client_id) and don't have its `Flight.id` yet (for example, the create was queued offline), confirm it with <mark style="color:green;">`POST`</mark> `/flights/confirm.json` and a JSON body `{"client_id": "<your id>"}` (plus `pass` when required). An unknown `client_id` returns `404`.

#### Repeating a confirm

Confirming a flight that is already confirmed is not an error: the response is the flight's `result` with `status: "LANDED"` and `change: false`, and nothing changes. A cancelled or deleted flight returns `400` with `"This flight was cancelled or deleted, so it cannot be confirmed."`.

On paid plans the response's `adsb` field is the flight's ADS-B lookup (`status` `pending`, or `found` straight away when positions were already stored, e.g. from an [ADS-B Preview](#ads-b-preview)). Confirming never waits for an ADS-B provider; follow the result with [Flight ADS-B Track](#flight-ads-b-track).

Some refusals come back as HTTP `200`: when the aircraft needs a Hobbs or tach reading that the flight is missing, or an end reading is below its start, `result` carries a `message` and an `errors` object instead of `status: "LANDED"`. Treat a confirm as successful only when `result.status` is `LANDED`.

When the company has the technical log on (`CompanySetting.techlog`) and `CompanySetting.techlog_require_preflight` set, a flight with no preflight signature is refused the same way, with `result.code: "PREFLIGHT_SIGNATURE_REQUIRED"` and a `message`. This applies to every caller, managers included, and to offline confirmations (`offline` / `client_id`). Dispatch the flight and give the [preflight signature](#preflight-signature) first; a late entry signs with `paper: 1` and the time the paper was signed.

Other HTTP `200` answers with a `result.code`:

| `result.code` | Meaning |
|---------------|---------|
| `FORM_REQUIRED` | A mandatory form for this flight (before or after the flight) is missing. `result.forms` lists them. |
| `FLIGHT_AUTHORIZATION_REQUESTED` | The flight does not match the schedule and the company has **Block flights outside the schedule** on. It was **not** confirmed: it is now `PENDING_AUTHORIZATION` (`result.status`) and waits for a chief pilot. `result.authorization` is `{ id, reason, kind: "CONFIRM", message }`. Confirming a flight already waiting answers the same code with `change: false`. See [Flight authorizations](#flight-authorizations). |
| `FLIGHT_AUTHORIZATION_PENDING` | The flight does not match the schedule and someone on its crew (PIC, supervisor, or the caller) already has a flight waiting for authorization. Nothing changed. |

#### Refusals (`400`)

| Message | When |
|---------|------|
| `Flight missing block time, aircraft or Pic.` | One of the three is missing |
| `Cannot confirm a flight that has not landed yet.` | On-blocks time in the future |
| `According to your company settings, you are not authorized to confirm flights.` | No **Flight.confirm** permission |
| `Password is required` / `The entered password was not correct` | `require_flight_password` on |
| "… cannot be PIC: currency not met (…). Your company blocks pilots who do not meet currency. Add an instructor as supervisor for a requalification flight." | The company has **Block pilots that do not meet established currency** (`block_pilot_no_currency`) on, the caller's `user_group_id` is 150 or above, and the PIC fails the company's currency windows or a blocking aerodrome currency item on the route (expired, lost, not qualified). A supervisor other than the PIC aboard lifts the block. |
| The flight type's certificate message | **Require pilot documentation** (`require_pic_docs`) and **Block pilots without certificates** (`block_pic_without_docs`) on, caller's `user_group_id` 150 or above, and the PIC lacks a certificate the flight type requires. Not checked when confirming by `client_id`. |
| `This flight was cancelled or deleted, so it cannot be confirmed.` | Flight removed |

#### Overlap check

Confirmation is blocked when the flight's block times overlap another **confirmed** (`status = LANDED`) flight, or one **awaiting authorization**, on the **same aircraft**. The response is `400` with the usual `message`, plus a **`conflicts`** array naming the blocking flight(s) so a client can link to them:

```json
{
  "code": 400,
  "message": "The selected date and time are already occupied by another flight for this aircraft.",
  "url": "/flights/confirm/9a1b....json",
  "conflicts": [
    {
      "id": "9c2d3e4f-....",
      "callsign": "IBE123",
      "date": "2026-07-22",
      "offblocks_time": 1753180200,
      "onblocks_time": 1753185600,
      "link": "/flights/view/9c2d3e4f-...."
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Blocking flight ID |
| `callsign` | string \| null | Blocking flight callsign, when set |
| `date` | string | Flight date (`YYYY-MM-DD`) |
| `offblocks_time` | integer | Off-blocks time, unix seconds |
| `onblocks_time` | integer | On-blocks time, unix seconds |
| `link` | string \| null | Relative URL to the flight — populated only for flights in the caller's own company; `null` otherwise |

> The `conflicts` field is additive: clients that don't read it see the same `message`/`code` as before. Up to 20 blocking flights are returned, ordered by off-blocks time.

---

## Dispatch Flight

<mark style="color:green;">`POST`</mark> `/flights/dispatch/{id}.json`

Dispatches an existing `DRAFT` or `SCHEDULED` flight directly — the direct-dispatch
counterpart to [Dispatch Schedule](schedules.md#dispatch-schedule), used when the flight
record already exists rather than being created from a schedule. On success the flight
moves to status `DISPATCHED`, a `FlightChange` history row is recorded, and a linked
schedule (if any) has its departure/destination synced to match.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Flight UUID to dispatch |

#### Authorization

The caller must satisfy **at least one** of: the **Flight.create** or **Flight.edit**
company permission, or be a crew member of the flight (`user_id`, `pic_id`, `sic_id`, or
`supervisor_id`) — otherwise `400 Not authorized`. The flight must currently be `DRAFT` or
`SCHEDULED`, otherwise the call returns `result: false` with `"Only draft or scheduled
flights can be dispatched."`. Roles 1–170, 180 and 190 have the permission; Theory Knowledge
Instructors (175), Student Pilots (200), Cabin Crew, Specialists, Auditors and Mechanics get
`403 ACL_DENIED`.

#### MEL/CDL hard block

Exactly the same gate as [Dispatch Schedule](schedules.md#dispatch-schedule): an
**expired** MEL or CDL item on the flight's aircraft rejects the dispatch outright.

```json
{
  "result": false,
  "message": "ATA 32 blocks dispatch — MEL Category C expired."
}
```

#### Grounded aircraft hard block

Same gate as [Dispatch Schedule](schedules.md#grounded-aircraft-hard-block): while the
aircraft has an open report marked **Grounded** (see
[Grounded aircraft](aircraft-reports.md#grounded-aircraft)), nobody can dispatch it.

```json
{
  "result": false,
  "message": "TF-ABC is grounded (ATA 32 — Left brake soft) and cannot be dispatched until maintenance releases it back to service."
}
```

#### Other preconditions

Checked in order, each returning `result: false` with its own message when it fails:

| Condition | Message |
|-----------|---------|
| The aircraft requires a type rating and a crew seat is not covered (`code: TYPE_RATING_REQUIRED`, see [Type rating hard block](schedules.md#type-rating-hard-block)). A manager (`user_group_id <= 110`) proceeds by posting `type_rating_override_reason`; an override on this flight or on the booking it came from, for the same crew, also counts. | "This aircraft requires a type rating. No valid type rating for …" |
| A crew member's licences and ratings are all for another aircraft category than the aircraft (aeroplane / helicopter) and no instructor of that category is in the other seat (`code: WRONG_AIRCRAFT_CATEGORY`, see [Aircraft category requirement](schedules.md#aircraft-category-requirement)). No override. | "… cannot be booked on …: it is a helicopter and their licences and ratings are all for aeroplanes. …" |
| FRAT required (flight type `require_frat` on, dispatcher is crew) and not completed | "A completed Flight Risk Assessment (FRAT) is required to dispatch this flight." |
| Non-training company (not `school` or `club`) and no `pax` posted | "Number of passengers (PAX) is required to dispatch this flight." |
| Departure or destination missing (neither already on the flight nor posted) | "Departure and destination airports are required to dispatch this flight." |
| A mandatory before-dispatch form (preflight, first flight of the day, solo) is neither submitted nor waived (`code: FORM_REQUIRED`, with `forms`) | "Complete the form "…" before dispatching this flight." |

#### Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| departure_airport | string | conditional | Required if the flight has no departure airport yet |
| landing_airport | string | conditional | Required if the flight has no destination airport yet |
| pax | number | conditional | Required for non-training companies (not `school` or `club`) |
| pob | number | no | Persons on board |
| endurance | string | no | Fuel endurance |
| alternate_airport | string | no | Alternate airport |
| frat_score, frat_band, frat_data | — | conditional | Same FRAT fields as [Dispatch Schedule](schedules.md#dispatch-schedule). `frat_band` is `LOW`, `MEDIUM` or `HIGH`; one assessment is kept per flight and dispatcher, a new one replaces it |
| type_rating_override_reason | string | no | A manager's reason to dispatch despite an uncovered type rating (see above) |
| data[FlightPassenger][n][name\|surname\|document\|dob\|seat] | string | no | Passenger list, as in [Dispatch Schedule](schedules.md#dispatch-schedule) |
| data[FlightPassengerSubmitted] | `1` | no | Send with the list (even empty) to replace the stored list; omit to leave it untouched |

#### Response

```json
{
  "result": true,
  "flight": { "Flight": { "id": "...", "status": "DISPATCHED" } }
}
```

---

## Edit Dispatch

<mark style="color:green;">`POST`</mark> `/flights/dispatch_edit/{id}.json`

Changes the dispatch data of a flight that is already `DISPATCHED`, as the manager
Schedule Review page does with **Edit dispatch**. The flight stays `DISPATCHED` and no
dispatch gate runs again (FRAT, pre-flight forms, MEL/CDL, grounding, type rating).
`GET` answers `405`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Flight UUID |

#### Authorization

Only users with `user_group_id` ≤ 150 (Chief Pilot, Flight Dispatcher and more senior, see
[User groups](users.md#user-groups)); anyone else gets `403`. The flight must belong to
the caller's company (`404` otherwise).

#### Request Body

Only the fields posted are changed. For the optional ones, a posted blank clears the value.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| departure_airport | string | no | ICAO. A blank keeps the current value |
| landing_airport | string | no | ICAO. A blank keeps the current value |
| pax | number | conditional | A posted blank is refused for non-training companies (not `school` or `club`) |
| pob | number | no | Persons on board |
| endurance | integer | no | Fuel endurance in seconds |
| alternate_airport | string | no | Alternate ICAO |
| callsign | string | no | Max 12 characters |
| flight_type_id | integer | no | Must be one of the company's flight types |
| cargo | string | no | Cargo |
| route | string | no | Route |
| remarks | string | no | Remarks |
| data[FlightPassenger][n][name\|surname\|document\|dob\|seat] | string | no | Passenger list, as in [Dispatch Schedule](schedules.md#dispatch-schedule) |
| data[FlightPassengerSubmitted] | `1` | no | Send with the list (even empty) to replace the stored list; omit to leave it untouched |

A save that changes something records a `FlightChange` row (`action: edit`) listing the
changed fields, with a before-snapshot. A save that changes nothing records nothing.

#### Errors

All return `result: false` with the message below.

| Condition | Message |
|-----------|---------|
| Flight is not `DISPATCHED` | "Only dispatched flights can have their dispatch edited." |
| Non-training company (not `school` or `club`) and `pax` posted blank | "Number of passengers (PAX) is required to dispatch this flight." |
| `flight_type_id` not one of the company's flight types | "Flight type not found." |

#### Response

```json
{
  "result": true,
  "message": "Dispatch updated."
}
```

---

## Flight ADS-B Track

<mark style="color:blue;">`GET`</mark> `/flights/adsb/{id}.json`

The flight's ADS-B track and where its lookup stands. Not available on the Free plan (`400`).

Track lookups for confirmed flights run in the background on the server, usually within 15 minutes of on-blocks: Flylogs first uses positions it already has (live OpenSky feed, Spidertracks/Airbly imports, an earlier preview), then asks Flightradar24. This endpoint never calls a provider itself, so it is safe to poll while `status` is `pending`.

#### Response

```json
{
  "status": "found",
  "source": "fr24",
  "misses": 0,
  "next_attempt": null,
  "checked": 1791632400,
  "legs": [
    {
      "fr24_id": "3a1b2c3d",
      "orig_icao": "LELL",
      "dest_icao": "LELL",
      "takeoff": 1791628500,
      "landed": 1791631620,
      "first_seen": 1791628380,
      "last_seen": 1791631740,
      "ended": true,
      "track": "stored"
    }
  ],
  "positions": [
    { "lat": 41.5208, "lon": 2.1051, "alt": 1500, "speed": 95, "vspeed": 0, "track": "090", "ground": false, "source": "fr24", "created": 1791628500 }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| status | string | `found` · `pending` (lookup queued or a leg still being closed by the provider) · `not_found` (looked up, nothing recorded — final after the retries) · `no_data` (before the provider's history, 2024-04-07) · `invalid` (simulator, missing/implausible block times, unsearchable registration) · `untracked` (plan without ADS-B) · `unconfirmed` (draft/dispatched flight: `positions` are whatever the live feed stored in the block window) |
| source | string \| null | Where the track came from: `fr24`, `opensky`, `spidertracks`, `airbly` |
| misses | int | Lookups that found nothing so far. A miss is retried after 1 h and 6 h, then becomes `not_found`. Aircraft without any track in their last 5 resolved flights get one attempt only |
| next_attempt | int \| null | Unix time of the next lookup while `pending` |
| legs | array | Flightradar24 flights matched to this flight (several for circuits with full-stop landings). Unix times in UTC |
| positions | array | Track points, oldest first. `alt` in feet, `speed` in knots, `vspeed` in ft/min, `created` Unix time |

Company-scoped (`404 Flight not found` otherwise).

---

## ADS-B Preview

<mark style="color:blue;">`GET`</mark> `/flights/adsb_preview.json?aircraft_id={id}&start={unix}&end={unix}[&tracks=1]`

What ADS-B recorded for an aircraft in a block window, **before** the flight is saved or confirmed — used by the flight form's "Find on ADS-B". Not available on the Free plan (`400`).

| Parameter | Type | Description |
|-----------|------|-------------|
| aircraft_id | int | Aircraft of the caller's company (`404` otherwise) |
| start, end | int | Entered off-blocks / on-blocks, Unix seconds. At most 24 h apart (`400` otherwise) |
| tracks | 0/1 | Also return the track positions. Only send it when the user asks to see the track: it is the expensive provider call |

Response: `status` (`found`, `not_found`, `unavailable` — provider not reachable or pausing after a rate limit, try again in a few minutes — `no_data`, `invalid`, `future` — window has not started), `legs` and `positions` with the same shape as above. When no leg is found, `positions` carries any live-feed points in the window.

Results are stored and reused: the same window is never searched twice, and a track fetched here is linked to the flight with no further lookup when it is confirmed.

---

## Remark Check

<mark style="color:blue;">`GET`</mark> `/flights/remark_check/{id}.json`

Advisory reading of one flight's `remarks`: does it look like an aircraft defect, or a safety-relevant event? Used by the flight page to offer the aircraft/safety report forms. **Nothing is created or stored.**

#### Response

```json
{
  "check": {
    "defect": 0.91,
    "safety": 0.15,
    "suggest": ["defect"]
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| check | object \| null | `null` when there is nothing to read: empty or label-only remark (`5T`, `NIL`…), flight logged more than 7 days ago, `CANCELED`/`DELETED` flight, or the feature is not enabled on the installation |
| check.defect | number \| null | Probability (0–1) that the remark reports an aircraft fault or damage |
| check.safety | number \| null | Probability (0–1) that it describes a safety-relevant event |
| check.suggest | string[] | `defect` and/or `safety` — kinds above 0.7 for which the flight has **no** aircraft/safety report yet |

#### Authorization

Company-scoped (`404 Flight not found` otherwise). The caller must be the flight's **PIC**, **SIC** or **Supervisor**, or a manager (`user_group_id < 111`); anyone else gets `403`.

---

## Preflight Signature

<mark style="color:green;">`POST`</mark> `/flights/preflight_sign/{id}.json`

Technical log (see [Technical log](../aircraft/technical-log.md)): the pilot-in-command
accepts the aircraft after the flight is dispatched. A separate step from
[Dispatch Flight](#dispatch-flight). The server stores a snapshot of what was accepted
(open defects and MEL/CDL items, CRS validity, aircraft hours) and a SHA-256 hash of the
flight id, signer, time and snapshot, and records a `FlightChange` row with action
`preflight`. Online, the client never sends the snapshot.

**Offline replay.** NEO stores a signature given without signal and sends it later with
`offline: 1`, `signed` (the device's unix signing time) and `device_snapshot` (the cached
[Technical log status](aircraft.md#technical-log-status) the pilot saw). The signature's
`created` is then the device time and the row is marked `offline`; the snapshot gains an
`offline` block (`signed`, `received`, `device`, `hard_block_on_receipt`). An offline replay
is not refused for an expired MEL item or a grounded aircraft (that is recorded in
`hard_block_on_receipt` instead), and it is accepted on a flight that is `LANDED` or
`CANCELED` by then. `signed` must be no more than 5 minutes ahead of the server and no
older than 7 days. A company with `require_flight_password` never accepts offline
signatures.

When the technical log is on, [View Flight](#view-flight) returns `flight.PreflightSignature`
(`user_id`, `created`, `hash`, `offline`, `name`, `surname`), or `null` while unsigned. Confirming the
flight is the post-flight signature. With `CompanySetting.techlog_require_preflight` on,
[Confirm Flight](#confirm-flight) refuses a flight that has no preflight signature
(`result.code: "PREFLIGHT_SIGNATURE_REQUIRED"`).

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Flight UUID |

#### Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| pass | string | conditional | The signer's password, when the company has **Require password to confirm flights** (`require_flight_password`) on |
| offline | bool | no | `1` for a signature given offline and sent now |
| paper | bool | no | `1` for a late entry of a preflight signed on the paper technical log. Accepted on a `DISPATCHED` or `LANDED` flight |
| signed | int | with `offline` or `paper` | Unix time the signature was given (on the device, or on paper) |
| device_snapshot | object | no | What the device showed the pilot (offline only) |

#### Access

- The company has `CompanySetting.techlog` on, otherwise `400`.
- Only the flight's PIC (`pic_id`). Any user group, so a student who is PIC of a solo flight signs it.
- Flight company-scoped and live, otherwise `404`.

#### Errors (`400`)

| Condition | Message |
|-----------|---------|
| Already signed | "This flight already has its preflight signature." |
| Flight not `DISPATCHED` (offline: not `DISPATCHED`, `LANDED` or `CANCELED`) | "Only a dispatched flight can be signed. Dispatch it first." |
| Offline: `signed` missing, in the future or older than 7 days | "The signing time recorded on the device is not valid." |
| Paper: `signed` missing, in the future or older than 7 days | "The time the paper technical log was signed must be within the last 7 days and not in the future." |
| Offline and the company requires the password | "Your company requires a password, so the preflight signature must be given online." |
| Caller is not the PIC | "Only the pilot-in-command can give the preflight signature." |
| Password missing or wrong | "Password is required" / "The entered password was not correct" |
| Expired MEL/CDL item | "ATA 32 blocks the preflight signature — MEL Category C expired." |
| Grounded aircraft | "TF-ABC is grounded (…) and cannot be signed for until maintenance releases it back to service." |

#### Response

```json
{
  "result": true,
  "signature": {
    "user_id": 618,
    "created": 1794295859,
    "hash": "12971d89e3631a2c5a2e43b1c96e38b171f187ad1c097428b7cde37d0488eb3e",
    "snapshot": {
      "aircraft_hours": 3330.62,
      "crs": { "job_id": "be6ace9a-…", "name": "50 Hour check", "until_hours": 3335, "until_date": null },
      "defects": []
    }
  }
}
```

---

## Flight Audit

<mark style="color:green;">`POST`</mark> `/manager/flights/audit.json`

Every confirmed flight of the company in a period, with crew, aircraft, legs and the edits made after confirmation. Not paginated. Roles 1–135, 150, 170, 180, 250 and 300. `GET` returns `400`.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| dateFilter | string | Yes | Which date `start` / `end` apply to: `offblocks_time`, `created` or `modified`. With `modified`, only flights created before `start` (edited later) are returned |
| start, end | integer | No | Unix seconds, inclusive |
| aircraft | string | No | Aircraft id |
| base | string | No | Base id |
| flight_type | string | No | Flight type id |
| crosscountry | string | No | `true` for cross-country flights only |
| pilot | string | No | User id |
| userFilter | string | No | How `pilot` is matched: `pic_id` (PIC, SIC or supervisor, the default), `supervisor_id` or `created` (the user who logged the flight) |

#### Response

```json
{
  "totals": { "flights": 412, "block_time": 1488600, "flight_time": 1321200 },
  "flights": [
    {
      "Flight": { "id": "7d23…", "date": "2026-10-02", "callsign": "EC-ABC", "offblocks_time": 1790935200, "block_time": 3600, "hobbs_start": null, "tach_start": 1200.5, "crosscountry": false, "created": 1790940000, "…": "…" },
      "User": { "id": 618, "UserDetail": { "name": "…", "surname": "…" } },
      "Pic": { "…": "…" }, "Sic": null, "Supervisor": null,
      "FlightType": { "id": 5, "name": "Dual", "color": "#d72e87", "pic_flight_time": "fi", "sic_flight_time": "dual", "supervisor_flight_time": "none" },
      "FlightLeg": [],
      "Base": { "id": "…", "name": "…" },
      "Aircraft": { "id": 48, "registration": "EC-KMH", "tach": true, "hobbs": false, "simulator": false, "fuel_tracking": "l", "fuel_type": "AVGAS100LL", "AircraftModel": { "…": "…" } }
    }
  ],
  "peakm": 18874368,
  "edits": {}
}
```

Durations in `totals` are seconds. An invalid `dateFilter` or `userFilter` returns `400`.

#### Edits after confirmation

The audit response carries `edits`: for every returned flight that was edited after confirmation, its edits, oldest first.

```json
{
  "edits": {
    "7d2326f8-2074-46bf-98b3-a7f39d7ff4df": [
      { "id": 831880, "created": 1792183239, "user_id": 18196,
        "comments": "Landing time was wrong, corrected from the tech log",
        "reason": "TIMES", "confidence": 1 }
    ]
  }
}
```

| Field | Description |
|-------|-------------|
| comments | The reason typed by the editor, unchanged |
| reason | What the edit was about: `TIMES`, `CREW`, `AIRCRAFT`, `ROUTE`, `TRAINING`, `TYPE`, `BILLING` or `NOTES`. `null` when it has not been read yet (an hourly job reads new edits) or the reading is unsure (below 0.6) |
| confidence | The stored reading's confidence (0–1), or `null` |

`edits` is `{}` when no returned flight was edited. The reading is stored apart from the logged edit, which is never modified.

---

## Monthly Totals

<mark style="color:blue;">`GET`</mark> `/manager/flights/months/{type}/{year}/{month}[/{baseId}].json`

Block time per day of one month, per aircraft or per pilot. Confirmed flights only. Roles 1–150, 170, 180 and 250.

| Parameter | Description |
|-----------|-------------|
| type | `aircraft` (every aircraft of the company) or `pilots` (pilots, and anyone who flew as PIC or SIC or logged a flight that month; students excluded) |
| year, month | Numbers. Missing → `404` |
| baseId | Optional: only aircraft / users of that base. `null` = all |

For `pilots`, users with `user_group_id > 150` get only their own row.

```json
{
  "type": "aircraft",
  "month": { "days": "31", "start": 1790812800, "end": 1793404800 },
  "records": [
    { "Aircraft": { "id": 48, "registration": "EC-KMH" }, "AircraftModel": { "name": "C172" },
      "totals": { "1": 0, "2": 5400, "3": 0 }, "total": 5400 }
  ]
}
```

`totals` is keyed by day of the month; values and `total` are seconds. `pilots` rows carry `User`, `UserDetail` and `UserGroup` instead of `Aircraft`.

---

## Annual Totals

<mark style="color:green;">`POST`</mark> `/manager/flights/annuals/{type}.json`

Block time per month of one year. Confirmed flights only. Roles 1–135, 150, 170, 180, 250 and 300.

| Parameter | Description |
|-----------|-------------|
| type (URL) | `aircraft`, `pilots` (everyone except Student Pilots) or `students` |
| year | Defaults to the current year |
| base | Optional base id |
| field | `pilots` / `students` only: what counts as the user's flight. Default PIC or SIC; `creator` = flights they logged; `all` = either |

Users with `user_group_id > 150` get only their own row (and, for `aircraft`, only their own flights on each aircraft).

```json
{
  "startYear": "2026",
  "type": "aircraft",
  "aircraft": [
    { "Aircraft": { "id": 48, "registration": "EC-KMH" }, "AircraftModel": { "name": "C172" },
      "totals": { "1": { "monthname": "January", "time": 36000 }, "2": { "monthname": "February", "time": 0 } },
      "total": 36000 }
  ]
}
```

The list key is `aircraft`, `pilots` or `students`, matching `type`. Times are seconds.

`pilots` and `students` rows carry `UserGroup` (`id`, `name`). NEO splits `pilots` by `UserGroup.id` into Managers & Instructors (below 180) and Pilots & Captains (180 and above); the API returns one list.

---

## Delete Flight

<mark style="color:green;">`POST`</mark> `/flights/delete/{id}.json`

Deletes a flight. Needs the **Flight.edit** company permission (`400 You are not authorized to delete a flight` otherwise).

* An unconfirmed flight (draft, scheduled, dispatched) is removed, and any training mission authorization it used is given back.
* A confirmed flight moves to `DELETED`: it leaves the aircraft log, its bills are removed and the client's balance recalculated, the crew's duty records are recalculated, a `delete` change is logged, and its booking (if any) is cancelled with the text "Flight deleted".
* A flight awaiting authorization cannot be deleted (`400`).

```json
{ "result": true, "message": "Flight Deleted", "change": { "…": "the change log row" } }
```

`message` is `Draft Deleted` for an unconfirmed flight. A flight already cancelled or deleted answers `result: false` with "This flight has already been deleted."; an unknown id answers `result: false` with "Could not delete the flight.".

---

## Flight Authorizations

With the company setting **Block flights outside the schedule** (`flight_outside_schedule_authorization`) on, and on plans that include the schedule (Club and above), a flight confirmed without a matching booking is not logged straight away: it waits as `PENDING_AUTHORIZATION` until a **signer** decides it. See [Flights flown outside the schedule](../company-management/company-settings/flights.md#flights-flown-outside-the-schedule) for the rules.

* **Signer:** an active user with the pilot flag on and `user_group_id ≤ 150`. Nobody can decide a request for a flight they are PIC, SIC or supervisor of, or that they sent (`403`).
* **Kinds:** `CONFIRM` (the crew confirmed a flight outside the schedule; approving it confirms the flight in the requester's name, rejecting puts it back to its previous status) and `EDIT` (a confirmed flight was edited outside the schedule; deciding only records the decision).
* **`reason`:** `NO_BOOKING`, `CANCELED_BOOKING` or `SIC_CHANGED`. `detail` says what was booked and what was flown, in plain words.
* **`status`:** `PENDING`, `APPROVED`, `REJECTED` or `WITHDRAWN`.

Requests left pending after the setting is switched off can still be decided.

### List pending requests

<mark style="color:blue;">`GET`</mark> `/manager/flight_authorizations/index.json`

The company's `PENDING` requests, oldest first, at most 200. Signers only (`403` otherwise).

```json
{
  "authorizations": [
    {
      "id": "3f0e…",
      "reason": "SIC_CHANGED",
      "detail": "Booked: Anna Lee. Flown: Tom Hart.",
      "status": "PENDING",
      "kind": "CONFIRM",
      "requested_at": 1796161200,
      "can_decide": true,
      "Requester": { "id": 618, "name": "Sam Chase" },
      "Flight": { "id": "d834…", "date": "2026-12-01", "status": "PENDING_AUTHORIZATION", "offblocks_time": 1796158500, "onblocks_time": 1796162520, "block_time": 4020, "callsign": "EC-KMH" },
      "Aircraft": { "id": 48, "registration": "EC-KMH" },
      "FlightType": { "name": "Dual" },
      "Crew": { "pic": { "id": 306, "name": "Andrew Flyers" }, "sic": { "id": 178, "name": "Tom Hart" }, "supervisor": null },
      "Booking": { "id": "a1b2…", "start": 1796158000, "end": 1796165200, "status": "DISPATCHED", "pic_name": "Andrew Flyers", "sic_name": "Anna Lee" }
    }
  ]
}
```

`can_decide` is `false` when the caller is on the flight's crew or sent it. A request whose flight was deleted shows `Flight.status: "DELETED"`. `Booking` is the nearest booking, or `null`.

### Decide a request

<mark style="color:green;">`POST`</mark> `/manager/flight_authorizations/decide/{id}.json`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| status | string | Yes | `APPROVED` or `REJECTED` |
| decision_reason | string | For `REJECTED` | Why. Shown to the crew |
| password | string | Yes | The signer's password; the decision is signed with it |

Fields may also be wrapped as `data[FlightAuthorization][…]`.

```json
{ "result": { "id": "3f0e…", "status": "APPROVED", "kind": "CONFIRM", "flight_status": "LANDED" } }
```

`flight_status` is `LANDED` when a `CONFIRM` request is approved, the flight's previous status when it is rejected, and `null` for an `EDIT` request. The crew is told, and the decision is added to the flight's change log.

Errors (`400` unless noted): `403` not a signer or on the flight; "This authorization has already been decided."; "A rejection must record a reason"; `Missing POST params` (no valid `status` or no `password`); "The entered password was not correct"; approving a `CONFIRM` request whose flight was deleted, is no longer waiting, or now overlaps another confirmed or waiting flight of the aircraft; "The flight could not be confirmed. …" when a confirmation check fails (the request stays pending). Unknown id: `404`.

### Withdraw a request

<mark style="color:green;">`POST`</mark> `/flight_authorizations/withdraw/{id}.json`

Takes back a pending `CONFIRM` request: the flight goes back to its previous status (draft, scheduled or dispatched) so it can be corrected. Allowed for whoever sent it, the flight's PIC, or anyone whose role holds **Flight.edit** (`403` otherwise). An `EDIT` request cannot be withdrawn (`400`).

```json
{ "result": { "id": "3f0e…", "status": "WITHDRAWN", "flight_status": "DISPATCHED" } }
```

### Check before confirming

<mark style="color:green;">`POST`</mark> `/flight_authorizations/check.json`

Read-only pre-check for a flight form: would confirming this flight (or saving this edit of a confirmed flight) need an authorization, and would it be refused because someone on its crew already has one waiting? Send `data[Flight][aircraft_id]`, `pic_id`, `sic_id`, `supervisor_id`, `offblocks_time`, `onblocks_time` and, for a stored flight, `id`.

```json
{ "result": { "needs_authorization": true, "reason": "NO_BOOKING", "locked": false, "message": null } }
```

`locked: true` means confirming would be refused (`message` says why). With the setting off, or without aircraft and both block times, the answer is `needs_authorization: false`. The check never blocks the form: if it cannot run, it answers `false`.

---

## Flight Links

Links on a flight: its FlySto or CloudAhoy analysis, a video, any web page. They are listed in [View Flight](#view-flight) under `flight.FlightLink`.

Who can add or remove: `user_group_id ≤ 170` on any flight of the company; anyone else only on a flight they flew (PIC, SIC, supervisor) or logged (`403` otherwise). Student Pilots and the groups after them can remove only links they added themselves. Deleted flights: `404`.

### Add a link

<mark style="color:green;">`POST`</mark> `/flights/link_add/{id}.json`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| data[FlightLink][url] | string | Yes | A full `http(s)://` address, up to 512 characters |
| data[FlightLink][label] | string | No | Up to 80 characters |

```json
{
  "result": true,
  "reason": "added",
  "link": { "id": 13, "provider": "link", "external_id": null, "url": "https://youtu.be/abc", "label": "Landing video", "source": "manual", "user_id": 618, "created": 1796161200, "can_remove": true },
  "message": null
}
```

A FlySto or CloudAhoy address is recognised and stored with that `provider`. When the link is refused, `result` is `false`, `link` is `null` and `reason` is `invalid_url`, `duplicate` (already on the flight), `linked_elsewhere` (that FlySto flight is linked to another flight) or `failed`, with a `message`.

### Remove a link

<mark style="color:green;">`POST`</mark> `/flights/link_delete/{id}/{linkId}.json`

Answers `{ "result": true }`. A removed FlySto link is not linked again by the automatic sync. Unknown link: `404`. Both actions are recorded in the flight's change log.

---

## Change Diff

<mark style="color:blue;">`GET`</mark> `/flights/change_diff/{changeId}.json`

What one entry of the flight's change history (`flight.FlightChange[].id`) changed, field by field. Any role; the change must belong to a flight of your company (`403` otherwise, `404` when unknown).

```json
{
  "diff": [
    { "label": "Landing Time", "type": "datetime", "before": 1796161200, "after": 1796161500 },
    { "label": "PIC", "type": "text", "before": "Anna Lee", "after": "Tom Hart" }
  ],
  "action": "edit",
  "comments": "Landing time was wrong",
  "created": 1796163600,
  "User": { "id": 618, "UserDetail": { "name": "Sam", "surname": "Chase" } }
}
```

`type` is `text`, `number` (durations in seconds), `datetime` (unix seconds) or `date`. `diff` is empty when the change kept no snapshot (for example the original creation).

---

## Dispatch Document

<mark style="color:blue;">`GET`</mark> `/flights/dispatch_document/{id}.json`

Everything the printable dispatch document needs: the flight, its dispatch data, the people on it and, for a training flight released under a mission authorization, who signed the student out.

```json
{
  "flight": {
    "Flight": { "id": "d834…", "date": "2026-12-01", "callsign": "EC-KMH", "status": "DISPATCHED", "scheduled_start": 1796158000, "scheduled_end": 1796165200, "…": "…" },
    "Aircraft": { "id": 48, "registration": "EC-KMH", "AircraftModel": { "id": 6, "name": "C172" } },
    "FlightType": { "id": 5, "name": "Dual" },
    "DepartureAirport": { "id": "LELL", "name": "Sabadell", "city": "Sabadell", "country": "ES" },
    "LandingAirport": { "id": "LELL", "name": "Sabadell", "city": "Sabadell", "country": "ES" }
  },
  "dispatch": { "departure_airport": "LELL", "landing_airport": "LELL", "alternate_airport": null, "pax": "0", "pob": 2, "endurance": 14400 },
  "crew": [
    { "role": "PIC", "user_id": 306, "name": "Andrew", "surname": "Flyers", "passport": "X1234567", "phone": "+34 600000000", "companyid": "FI-12" }
  ],
  "auth": { "mission_name": "Solo circuit", "granted_at": "…", "limitations": "Max crosswind 10 kt", "remarks": null, "signature": "…" }
}
```

`crew` lists the `PIC`, `SIC`, `SUPERVISOR` and, when a mission authorization applies, the `APPROVER` who granted it. `auth` is `null` when there is none. `scheduled_start` / `scheduled_end` come from the booking the flight was dispatched from, or are `null`. The risk assessment (FRAT) is not part of the document. Unknown id: `404`.

---

## Flight Track (KML)

<mark style="color:blue;">`GET`</mark> `/flights/kml/{id}`

The flight's recorded track as a KML file for Google Earth (`Content-Disposition: attachment`), with the departure and landing airports as placemarks and altitudes in metres. Confirmed flights only (`404` otherwise). Send the API key in the `Authorization` header.

---

## Export Flights (XLS)

The server-side `xls:1` export has been removed. The logbook Excel file is now generated client-side by the NEO web app: it pulls the flights from the **List Flights** endpoint above (using the `limit` parameter to fetch all matching rows) and builds the XLSX in the browser.

---

## Flight Types and Bases

The flight types a flight can use are listed by `GET /flight_types/index.json`, see [Flight Types](flight-types.md#list-flight-types). The company's bases are listed by `GET /bases/index.json`, see [Bases](bases.md).
