---
audience: [developers]
plan: api
---

# Aircraft

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

## Aircraft manager

`Aircraft.ManagerIds` names the aircraft's **managers**: the people responsible for that tail. An
aircraft may name **any number of them**, including none, and they are peers — there is no primary
manager and no ordering. The rule is per aircraft and **independent of `user_group_id`** — a Captain
(180), a Pilot (190) or a Student Pilot (200) named on a tail gets the same authority over it as a
Company Administrator, and none at all over any other aircraft.

> **Changed September 2026.** This used to be a single `Aircraft.user_id` column. That field is
> **gone** from every aircraft payload; read `Aircraft.ManagerIds` (ids) or `Manager` (ids with
> names) instead, and never assume there is exactly one.

Two shared checks decide it (`AircraftManagerPolicy` server-side):

| Check | Allowed for | Used by |
|-------|-------------|---------|
| `canEditAircraft` | `user_group_id` in **1, 100, 105, 110, 150, 300**, or any manager of the aircraft | `aircraft/edit`, `aircraft/photo`, `aircraft/removePhoto`, [Mass & Balance](mass-balance.md) aircraft profile |
| `canManageAircraft` | `user_group_id` in **1, 100, 105, 110, 300**, or any manager of the aircraft | [Maintenance Jobs](maintenance-jobs.md) create / edit / sign / duplicate / delete / link, [Aircraft Reports](aircraft-reports.md) MEL/CDL create, edit, extend and delete |

A maintenance or report call aimed at an aircraft the caller neither manages nor covers by group
answers **`404`**, not `403` — the record is treated as not existing for that caller. `aircraft/edit`,
`aircraft/photo` and `aircraft/removePhoto` answer `400 You are not authorized` instead.

Two further endpoints follow the same rule:

* [`GET /aircraft/my_aircraft.json`](#my-aircraft) — the aircraft this user manages. Clients use it
  to decide which per-aircraft actions to offer.
* [`GET /schedules/manager_index.json`](schedules.md) — a caller above `user_group_id` 170 (and not
  300) is admitted only when they manage at least one aircraft, and the board returned holds only
  those aircraft.

Changing the manager list is staff-only: `aircraft/edit` silently drops the whole `Manager` key, plus
`Aircraft.company_id`, `Aircraft.active` and `Aircraft.deleted`, from a request made by someone who
is only there because they manage the tail. Otherwise a manager could drop the other managers of
their own aeroplane, or add themselves to one they do not manage.

#### Reading and writing the list

| | |
|-|-|
| Read (ids) | `Aircraft.ManagerIds` — e.g. `["17","204"]`. Sent in full to `user_group_id < 171` and to 300. Anyone else who manages the tail gets just their own id (`["<own id>"]`), so a client can tell it may offer the manager actions; everyone else gets the key omitted. |
| Read (with names) | `Manager` — an array of `{ id, UserDetail: { name, surname } }`. |
| Write | `data[Manager][Manager][]=<user id>`, repeated once per manager. Staff only. |
| Clear | post one empty value: `data[Manager][Manager][]=`. The aircraft then has no manager. |
| Leave unchanged | omit the `Manager` key entirely. A client that knows nothing about managers cannot wipe the list. |

Posted ids are intersected with the **active users of the caller's own company**, so an id from
another company or a deactivated account is dropped silently rather than rejecting the save.
Deliberately not restricted by `user_group_id`: the person running a tail may be of any rank,
including a third-party owner who does not fly for the school.

## List Aircraft

<mark style="color:blue;">`GET`</mark> `/aircraft/index.json`

Retrieve the fleet list, in the fleet order set with [Reorder Fleet](#reorder-fleet), then by registration. Callers with `user_group_id` from 171 to 299 (Captain, Pilot, Student Pilot, Auditor) see only active aircraft. Everyone else, Mechanics (300) included, sees all non-deleted aircraft.

**Who can call it:** every group except Cabin Crew (240) and Specialist (245).

#### Named Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| active | `active:true` | Filter by active status (`true` or `false`). Ignored for pilot-level users. |
| search | `search:C172` | Filter by registration or model name (partial match) |
| base_id | `base_id:{uuid}` | Filter aircraft assigned to a specific base |

#### Response

```json
[
  {
    "Aircraft": {
      "id": "45",
      "registration": "EC-ABC",
      "active": true,
      "multiengine": false,
      "multipilot": false,
      "simulator": false,
      "require_type_rating": false,
      "serial": "172-12345",
      "registration_exp": "2026-09-30",
      "insurance_exp": "2025-12-31",
      "airworthiness_exp": "2026-06-15",
      "radio_exp": "2026-03-01",
      "weight_exp": null,
      "billing": false,
      "photo": "EC_ABC.1682241511.jpg",
      "flight_count": "450",
      "order": "a0",
      "created": "2020-01-15 10:00:00",
      "hours": "4966.00000",
      "landings": "8239",
      "log_reference": "1795472580",
      "require_type_rating": false
    },
    "AircraftLogReference": {
      "total_time": "0.00000",
      "landings": "0"
    },
    "AircraftModel": {
      "name": "C172",
      "icao": "C172",
      "aircraft_manufacturer_id": "292",
      "id": "2018",
      "AircraftManufacturer": { "name": "CESSNA" }
    },
    "Base": { "id": "b1", "name": "Madrid Base" },
    "Manager": [
      { "id": "123", "UserDetail": { "name": "John", "surname": "Doe", "id": "122" } }
    ]
  }
]
```

> `Aircraft.require_type_rating` is `true` when crew need a type rating for the aircraft's model (see [Type rating requirement](schedules.md#type-rating-requirement)); it is also returned by [View Aircraft](#view-aircraft).

> `Aircraft.hours` and `Aircraft.landings` are the running totals from the aircraft logbook (decimal hours string and integer count). `Aircraft.log_reference` is the Unix timestamp of the latest logbook entry. `AircraftLogReference.total_time` / `landings` are the baseline reference values (`0.00000` when no reference has been set). `Aircraft.order` is the fleet position set with [Reorder Fleet](#reorder-fleet). `Manager` lists the [aircraft's managers](#aircraft-manager) (empty when none).

---

## My Aircraft

<mark style="color:blue;">`GET`</mark> `/aircraft/my_aircraft.json`

Retrieve the aircraft the authenticated user is a [manager](#aircraft-manager) of, within the current
company. Returns an empty list for a user who manages none. Retired (`active: false`) aircraft are
included — a manager keeps access to a parked aeroplane's history — deleted ones are not.

**Who can call it:** every group.

#### Response

```json
{
  "aircraft": [
    {
      "id": "45",
      "active": true,
      "title": "EC-ABC",
      "photo": "https://...",
      "manufacturer": "Cessna",
      "model": "C172"
    }
  ]
}
```

---

## Self-bookable Aircraft

<mark style="color:blue;">`GET`</mark> `/aircraft/pilot.json`

<mark style="color:blue;">`GET`</mark> `/aircraft/pilot/{pilotId}.json`

The aircraft a pilot may book for themselves (see [Aircraft gate on self-bookings](schedules.md#aircraft-gate-on-self-bookings)). Without `pilotId` the list is for the caller. Only active, non-deleted aircraft with self-scheduling switched on and no expired insurance, airworthiness, radio, weight & balance or avionics date are listed. The aircraft's `self_schedule_access` mode and the pilot's aircraft attributions (or, in the `pilots` mode, the aircraft's own named list) narrow it further, by the same rule the booking itself is checked with.

**Who can call it:** every group.

```json
{
  "aircraft": [
    {
      "id": "4549",
      "title": "EC-ABC",
      "photo": "",
      "base_id": "0b00e877-fc85-4d11-948a-ed95c8bf5cf4",
      "manufacturer": "CESSNA",
      "model": "152",
      "require_type_rating": false,
      "type_rating_ok": null
    }
  ]
}
```

`type_rating_ok` is set only on an aircraft that requires a type rating: `true` when the pilot holds a valid one for its model today. It is `null` for students (`user_group_id` above 190) asking about themselves, since they fly with an instructor; the booking is still checked.

---

## View Aircraft

<mark style="color:blue;">`GET`</mark> `/aircraft/view/{id}.json`

Retrieve full details for a single aircraft, including maintenance, rates, its latest logbook entry, certificate files and the flight types the aircraft is attributed to (`FlightType`, an array of `{id, name, color}` — empty is the normal case and means the aircraft flies every unrestricted flight type; see [Flight-type attributions](#flight-type-attributions-optional)).

**Who can call it:** every group except Cabin Crew (240) and Specialist (245). Company-scoped: another company's aircraft answers `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Aircraft ID |

#### Response

```json
{
  "Aircraft": {
    "id": "45",
    "active": true,
    "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "base_id": "a7981ae1-d377-4343-a2ec-2b6f0b74fd27",
    "billing": true,
    "billing_timer": "htime",
    "auto_bill": true,
    "serial": "172-12345",
    "default_rate": "1024",
    "airworthiness_exp": null,
    "insurance_exp": "2027-03-31",
    "radio_exp": null,
    "weight_exp": null,
    "avionics_exp": "2028-08-15",
    "registration_exp": "2029-05-30",
    "multiengine": false,
    "self_schedule": true,
    "self_schedule_access": "certified",
    "hobbs": true,
    "tach": true,
    "adsb": null,
    "multipilot": false,
    "maintenance": "ttime",
    "photo": "EC_ABC.1682241511.jpg",
    "registration": "EC-ABC",
    "simulator": false,
    "fuel_tracking": "usgal",
    "fuel_type": "AVGAS100LL",
    "oil_tracking": "usgal-quarter",
    "flight_count": "148",
    "modified": "2026-11-24 19:31:18",
    "created": "2026-11-24 19:07:53",
    "hours": "4966.00000",
    "landings": "8239",
    "log_reference": "1795472580",
    "require_type_rating": false
  },
  "AircraftModel": {
    "name": "172 Skyhawk",
    "icao": "C172",
    "aircraft_manufacturer_id": "292",
    "id": "2009",
    "AircraftManufacturer": { "name": "CESSNA" }
  },
  "Base": { "name": "Madrid Base", "id": "a7981ae1-d377-4343-a2ec-2b6f0b74fd27", "airport_id": "LEMD" },
  "DefaultRate": { "name": "C172 wet", "hourly_price": "179.00", "id": "1024" },
  "AircraftLog": [
    {
      "id": "343475",
      "user_id": "618",
      "aircraft_id": "45",
      "time": "0.80000",
      "meter": null,
      "total_time": "4966.00000",
      "landings": "1",
      "total_landings": "8239",
      "type": "Flight",
      "mode": "ttime",
      "foreign_key": "92cdc037-c235-4760-9a9b-f3e6cc968336",
      "created": "1795472580",
      "modified": "1795548031",
      "Flight": { "hobbs_end": "4999.30", "tach_end": "4280.00", "onblocks_time": "1795472580" }
    }
  ],
  "Manager": [
    { "id": "123", "UserDetail": { "name": "John", "surname": "Doe", "id": "122" } }
  ],
  "Rate": [
    {
      "id": "1024",
      "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
      "deleted": false,
      "name": "C172 wet",
      "description": null,
      "hourly_price": "179.00",
      "pack": false,
      "hours": null,
      "created": "1795547264",
      "modified": "1795547264",
      "AircraftRate": { "id": "1", "rate_id": "1024", "aircraft_id": "45", "created": "1795547264" }
    }
  ],
  "FlightType": [],
  "ManagerIds": ["123"],
  "CertificateFiles": {
    "insurance_exp": {
      "latest": { "id": "88123", "filename": "policy-2027.pdf", "display_name": "Policy 2027", "mime": "application/pdf", "size": "182044", "expiration": "2027-03-31", "created": "1795547300" },
      "versions": 2
    }
  },
  "SelfSchedulePilots": { "all": 169, "certified": 94, "instructors": 14, "pilots": 0 },
  "SelfSchedulePilotIds": [],
  "SelfSchedulePilotOptions": [
    { "id": "3898", "name": "Jane Roe", "user_group_id": 200 }
  ],
  "AdsbHealth": {
    "flights": { "found": 18, "not_found": 2, "pending": 1 },
    "never_seen": false,
    "last_seen": 1791631740,
    "last_source": "fr24"
  },
  "Maintenance": {
    "completed": [
      {
        "Job": {
          "id": "325cc0ef-2d93-4b9a-b160-0448b3e3b772",
          "n_id": "14",
          "aircraft_id": "45",
          "maintenance_plan_id": "3a0b33da-79a4-4efb-93b6-5e96521d7057",
          "completed": true,
          "type": "Scheduled",
          "name": "100-Hour Inspection",
          "start": "1794805200",
          "finish": "1794805200",
          "hours_now": "4954.60",
          "hours_added": "50.00",
          "landings_now": "8155",
          "expiration": null,
          "release_reference": "A&P/IA 3528114"
        },
        "User": { "id": "618", "UserDetail": { "name": "John", "surname": "Doe", "id": "617" } },
        "Uploads": []
      }
    ],
    "overdue": [],
    "scheduled": [],
    "next": {
      "status": "due",
      "basis": "history",
      "date": 1797224400,
      "band": null,
      "trigger": "calendar",
      "job": { "ref": "15", "name": "Annual Inspection", "plan_id": "162795d5-ae75-430d-a4de-2c72837740a9" },
      "note": "Annual Inspection expires on this date.",
      "remaining_hours": null,
      "remaining_landings": null,
      "due_hours": null,
      "projected": { "hours": 4978.1, "landings": 8282 },
      "rate": { "short": 1.71, "long": 0.42, "hours_per_day": 1.06, "landings_per_day": 3.74, "short_hours": 153.6, "long_hours": 153.6 }
    }
  },
  "pending_readings": null
}
```

| Key | Description |
|-----|-------------|
| `Aircraft.hours`, `landings`, `log_reference` | Running totals from the aircraft logbook (decimal hours, landings) and the Unix time of the latest logbook entry. |
| `AircraftLog` | The latest logbook entry (one row), with the end meter readings and on-blocks time of its flight. `time` and `total_time` are decimal hours; `created` is Unix time. |
| `Manager`, `ManagerIds` | The [aircraft's managers](#aircraft-manager). `Manager` is sent to `user_group_id` below 171 and to 300; `ManagerIds` as described there. |
| `CertificateFiles` | Per expiry field (`airworthiness_exp`, `registration_exp`, `radio_exp`, `weight_exp`, `insurance_exp`, `avionics_exp`), the newest file filed for that certificate (`latest`) and how many versions exist (`versions`). A certificate with no file is absent; an aircraft with none returns `{}`. Older versions are listed with [`GET /uploads/index/{tag}/{aircraftId}.json`](uploads.md). |
| `SelfSchedulePilots` | How many pilots could self-book the aircraft under each `self_schedule_access` mode, so a form can switch modes without another call. |
| `SelfSchedulePilotIds`, `SelfSchedulePilotOptions` | The named list of the `pilots` mode and the active pilots it can be built from. Sent to `user_group_id` below 171 only. See [Aircraft gate on self-bookings](schedules.md#aircraft-gate-on-self-bookings). |
| `Maintenance` | Club, premium and unlimited plans only. Up to 10 jobs each: `completed`, `overdue` (not completed, start in the past) and `scheduled` (not completed, start in the future), newest start first, plus `next` (below). |
| `pending_readings` | `{onblocks_time, hobbs_end, tach_end}` of the latest flight of this aircraft that is awaiting authorization (status `PENDING_AUTHORIZATION`) and ended after the latest logbook entry, else `null`. Such a flight is not in the aircraft logbook yet, so a flight form starts the next flight's Hobbs and tach from these readings. |

#### `AdsbHealth`

Paid plans, not simulators. Outcome of the ADS-B track lookups of the aircraft's last 30 confirmed flights (see [Flight ADS-B Track](flights.md#flight-ads-b-track)), and when any position of it was last stored. `never_seen` is `true` when its last 5 or more resolved lookups found nothing and none found a track: the aircraft probably does not transmit ADS-B positions, and its flights get a single lookup instead of three.

#### `Maintenance.next`

Estimated next maintenance for this aircraft — the same object documented under [Maintenance Jobs → Next maintenance forecast](maintenance-jobs.md#next-maintenance-forecast), minus the `planned` wrapper (booked work is already in `Maintenance.scheduled`).

An aircraft with no maintenance history at all answers with `basis: "first_maintenance"` — a nominal first check, not a tracked interval. `null` only when the aircraft cannot be resolved at all. Deployments that predate the forecast answer with a **bare unix timestamp** instead of the object; clients should accept both, and must treat the value as advisory — it never limits a booking or a flight.

Returned only on a **club**, **premium** or **unlimited** plan.

#### Expiration Date Fields

All `*_exp` fields use `YYYY-MM-DD` format. `null` means no expiration set.

| Field | Description |
|-------|-------------|
| airworthiness_exp | Airworthiness certificate expiration |
| insurance_exp | Insurance expiration |
| radio_exp | Radio station license expiration |
| weight_exp | Weight & balance check expiration |
| avionics_exp | Avionics check expiration |
| registration_exp | Aircraft registration expiration |

---

## Read Aircraft Document

<mark style="color:green;">`POST`</mark> `/aircraft/read_document.json` (multipart)

```
data[file]=@/path/to/insurance.pdf
data[aircraft_id]=2576
```

Reads an aircraft document and suggests the [expiry field](#expiration-date-fields) it belongs in, and for a weighing report the basic empty mass and arm. **Nothing is saved:** the aircraft form and the mass & balance profile apply and save as usual.

```json
{
  "reading": {
    "kind": "insurance",
    "field": "insurance_exp",
    "registration": "EC-SKA",
    "registration_matches": true,
    "serial": null,
    "issue": "2026-10-01",
    "expiration": "2027-09-30",
    "weighing": null,
    "confidence": 0.93
  },
  "reason": null
}
```

| `kind` | `field` |
|---|---|
| `registration` | `registration_exp` |
| `arc`, `airworthiness` | `airworthiness_exp` |
| `insurance` | `insurance_exp` |
| `radio` | `radio_exp` |
| `weighing` | `weight_exp` |
| `avionics` | `avionics_exp` |
| `other` | `null` |

- `registration_matches` is `false` when the registration printed is not this aircraft's (hyphens and case ignored), and `null` when either is unknown.
- `weighing` is filled for a weighing report only: `{mass, mass_unit (kg|lb), arm, arm_unit (m|cm|mm|in), weighed_on, reference}`. A value without a known unit is `null`. The profile's units are never changed; NEO converts.
- `reason` takes the same values as in Pilots → Read Certificate Document.
- **Access:** same as editing the aircraft (`user_group_id` in 1, 100, 105, 110, 150, 300, or one of the [aircraft's managers](#aircraft-manager); anyone else gets `403`), company-scoped (`404`). Captain (180), Cabin Crew (240), Specialist (245) and Auditor (250) cannot call it at all. One read every 3 seconds per session (`400` when sooner). `reason` is `disabled` when document reading is not available.

---

## Look Up a Registration

<mark style="color:blue;">`GET`</mark> `/aircraft/registry_lookup.json?registration=N172SP`

Looks the registration up in its national aircraft register and returns what the register says about the aircraft. **Nothing is saved:** NEO uses it to fill the empty serial number, ADS-B HEX and registration expiry of the aircraft form. The owner is never returned.

Registers covered: **FAA** (US, `N` registrations). Any other registration answers `reason: "unsupported"` without contacting a register.

```json
{
  "lookup": {
    "registry": "FAA",
    "registration": "N172SP",
    "status": "Valid",
    "manufacturer": "CESSNA",
    "model": "R172K",
    "serial": "R172-2842",
    "year": "1977",
    "aircraft_type": "Fixed Wing Single-Engine",
    "engine_type": "Reciprocating",
    "engine_manufacturer": "CONT MOTOR",
    "engine_model": "IO-360 SER",
    "airworthiness_class": "Standard",
    "airworthiness_category": "Utility, Normal",
    "mode_s_hex": "A12239",
    "expiration": "2028-08-31",
    "multiengine": false,
    "category": "airplane",
    "source_url": "https://registry.faa.gov/AircraftInquiry/Search/NNumberResult?nNumberTxt=N172SP"
  },
  "reason": null
}
```

| `reason` | Meaning |
|---|---|
| `null` | Found; `lookup` is filled |
| `unsupported` | No register is available for this registration |
| `not_found` | The register has no aircraft with this registration (reserved or deregistered numbers included) |
| `unavailable` | The register could not be reached; try again later |

- `expiration` is the registration certificate's expiry (`Y-m-d`), the value for `registration_exp`. `category` takes the `Aircraft.category` values (`airplane`, `helicopter`, `glider`, `balloon`, `airship`, `microlight`, `powered_lift`), or `null`. Fields the register leaves blank are `null`.
- Answers are cached for a day.
- **Access:** `user_group_id` in 1, 100, 105, 110, 150, 300, or a manager of at least one aircraft (`403` otherwise). One lookup every 2 seconds per session (`400` when sooner). `registration` is required, at most 12 characters (`400`).

---

## Aircraft Logbook

<mark style="color:blue;">`GET`</mark> `/aircraft/logbook/{aircraftId}/limit:{limit}/page:{page}.json`

Retrieve the aircraft logbook (one row per logbook entry, newest first by date), with pagination. JSON only.

**Who can call it:** every group except Student Pilot (200), Cabin Crew (240) and Specialist (245). Company-scoped (`404`).

For an aircraft that tracks fuel, each flight carries `fuel` (its own uplift), `fuel_start` / `fuel_end` (on board, gauge unit), and two server-computed values: `fuel_uplift` (its own uplift plus the uplifts after its legs) and `fuel_used` (start + uplifts between legs − end, see [Flight legs → Fuel](flight-legs.md#fuel); null when it cannot be worked out), both in the uplift unit. The top-level `fuel` gives the units (`gauge`, `uplift`); it is `null` when the aircraft tracks no fuel.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| aircraftId | string | Aircraft ID |
| limit | number | Records per page. Default and maximum: 10000 (the whole logbook in one page) |
| page | number | Page number |

#### Response

```json
{
  "logbook": [
    {
      "AircraftLog": {
        "id": "343475",
        "user_id": "618",
        "aircraft_id": "45",
        "time": "0.80000",
        "meter": null,
        "total_time": "4966.00000",
        "landings": "1",
        "total_landings": "8239",
        "type": "Flight",
        "mode": "ttime",
        "foreign_key": "92cdc037-c235-4760-9a9b-f3e6cc968336",
        "created": "1795472580",
        "modified": "1795548031"
      },
      "Flight": {
        "id": "92cdc037-c235-4760-9a9b-f3e6cc968336",
        "date": "2026-11-23",
        "callsign": "EC-ABC",
        "departure_airport": "LEMD",
        "landing_airport": "LEBL",
        "offblocks_time": "1795469100",
        "onblocks_time": "1795472580",
        "takeoff_time": "1795470000",
        "landing_time": "1795472100",
        "tach_start": "4279.20",
        "tach_end": "4280.00",
        "hobbs_start": "4998.30",
        "hobbs_end": "4999.30",
        "fuel": "40.00",
        "fuel_start": "150.00",
        "fuel_end": "110.00",
        "rules": "VFR",
        "landings": "1",
        "created": "1795547833",
        "modified": "1795548031",
        "pic_id": "18767",
        "Pic": {
          "id": "18767",
          "UserDetail": { "name": "John", "surname": "Doe", "id": "18680" }
        },
        "fuel_uplift": 40,
        "fuel_used": 80
      }
    }
  ],
  "paging": {
    "page": 1,
    "current": 1,
    "count": 149,
    "prevPage": false,
    "nextPage": true,
    "pageCount": 149,
    "limit": 1
  },
  "fuel": { "gauge": "usgal", "uplift": "usgal" }
}
```

`AircraftLog.type` is `Flight` (a flight's entry, `foreign_key` = flight id) or `Setup` (a logbook reference point set on the aircraft form: `total_time` and `landings` are the totals declared at that date, and every `Flight` field is `null`). `time` and `total_time` are decimal hours; `created` and every flight time are Unix timestamps. `AircraftLog.mode` is the clock the entry was counted on (`btime`, `ftime`, `ttime`, `htime`, see [Clocks](#clocks)).

`AircraftLog.meter` is the absolute meter reading of the flight on an aircraft counted on Hobbs time, and `null` otherwise. A reading below the running total is not used: the row adds `AircraftLog.time` instead, so `total_time` ends above `meter`. NEO shows a warning on such a row.

---

## Technical Log

The technical log (see [Technical log](../aircraft/technical-log.md)). Every call needs
`CompanySetting.techlog` on (`400` otherwise). Every group except Cabin Crew (240) and
Specialist (245); the aircraft is company-scoped (`404`). Dates and times are in the flight timezone
(`CompanySetting.flight_timezone_id`), like the flights endpoints.

### Technical log day

<mark style="color:green;">`POST`</mark> `/techlog/day/{aircraftId}/{date}.json`

Everything one page needs. `date` is `Y-m-d`, today at the latest (`400 Invalid date`).

Page numbers are one per aircraft-day, consecutive within the company, never reused and in
date order. An aircraft-day is numbered when it has a flight (any status except cancelled or
deleted), when a `DEFECT`, `MEL` or `CDL` report is created on the aircraft that day, or on
request with body `{"allocate": 1}` (an empty page; `400` unless the day is today, or
yesterday while today has no number yet). Every quarter hour
the server numbers each technical-log company's yesterday and today (flight timezone, else
company timezone), in that order, for every active non-simulator aircraft with a flight that
day, in fleet order. A day older than the newest numbered day is never numbered. This call is
POST because it also numbers today or yesterday when the cron has not run yet. A day without
a number returns `page: null`.

- `page`: `{page_no, created}` or `null`.
- `layout`: `log_rows`, `min_empty_rows` (the PDF is always one page; a busier day gets more,
  shorter log rows).
- `aircraft`: `registration`, `serial`, `manufacturer`, `model`, `fuel_unit` (the aircraft's
  fuel tracking unit, which `fuel_start` / `fuel_end` are in), `oil_unit` (the aircraft's oil
  tracking unit, which `oil` is in; `null` when it tracks no oil).
- `crs`: last signed CRS of the day (`date`, `reference`, `name`, `release_reference`) and
  the earliest limits it left running (`until_hours`, `until_date`), from the latest sign-off
  per maintenance plan.
- `maintenance_due`: the maintenance statement, up to 5 tasks due next, each `name`,
  `reference`, `due_hours`, `due_landings`, `due_date`, soonest first.
- `camo`: the company is a CAMO / Part-M operator (`CompanySetting.techlog_camo`).
- `company`: `name`, `phone`, `address`, `zip`, `city`, `state`, `country`, `logo`.
- `flights`: the day's flights (`DRAFT`, `SCHEDULED`, `DELAYED`, `DISPATCHED`,
  `PENDING_AUTHORIZATION`, `LANDED`, and `CANCELED` only when it was preflight-signed first), each with `departure_airport`,
  `landing_airport`, `flight_type` (name), `fuel_start`, `fuel_end`, `oil` (oil added), times (unix), `block_time`
  and `flight_time` (seconds), `crs_hours_left`, `crew` (`pic`, `sic`, `supervisor`),
  `preflight` (the preflight signature, with `offline`) and `postflight` (the confirmation:
  who and when). Every crew member and signature carries `id`/`user_id`, `name`, `surname`
  and `crew_code` (the 3-letter code a manager set on the account, `null` when none); the
  PDF prints `crew_code` and falls back to the initials of the name when it is `null`.
- `defects`: `DEFECT`, `MEL` and `CDL` reports open at some point of the day, with
  `mel_reference`, `mel_category`, `operational` (O), `maintenance` (M), `valid_until`,
  `released_by`, `work_order` (`id`, `number`, `completed`; the maintenance job the item is
  assigned to or was closed with, null when none), and `closed` / `closed_by` when closed
  during the day.

### Technical log days

<mark style="color:blue;">`GET`</mark> `/techlog/days/{aircraftId}.json?page=&date=`

Days with flights or with a page number, newest first, 10 per page, each with `flights`
(count) and `page_no` (null when never numbered). `paging`: `page`, `limit`, `count`, `pageCount`. With `date=Y-m-d`
returns only that day, flights or not.

### Technical log register

<mark style="color:blue;">`GET`</mark> `/techlog/index.json?aircraft_id=&from=&to=&page_no=&origin=&page=`

Every numbered page of the company, newest number first, 25 per page. `from` / `to` are
`Y-m-d` (inclusive), `origin` is `FLIGHTS`, `DEFECT` or `MANUAL`. Each row: `page_no`,
`date`, `origin`, `created`, `issued_by` (null when issued automatically), `aircraft`
(`id`, `registration`), `flights` and `signed` (flights of that aircraft-day with a preflight
signature). `paging`: `page`, `limit`, `count`, `pageCount`.

### Technical log status

<mark style="color:blue;">`GET`</mark> `/techlog/status/{aircraftId}.json`

What a [preflight signature](flights.md#preflight-signature) accepts right now:
`aircraft_hours`, `crs` (`name`, `until_hours`, `until_date`, `hours_left`,
`release_reference`), `maintenance_due` (as above, each with `hours_left`) and the open
`defects` (same fields as above). NEO keeps the last answer on the device so the preflight
signature can be given offline.

---

## Fuel & Oil Consumptions

<mark style="color:blue;">`GET`</mark> `/aircraft/consumptions/{id}.json`

Retrieve monthly fuel and oil consumption rates, per block hour of confirmed flights. Defaults to last 12 months. Fuel is in the uplift unit (`CompanySetting.fuel_uplift_unit`, else the aircraft's `fuel_tracking`), from two sources that are never added together:

* **Measured** — flights whose fuel used can be worked out from fuel on board (see [Flight legs → Fuel](flight-legs.md#fuel)). A month with any such flight gets its own `measured_fuel_per_block_hour`. A negative burn (mis-keyed reading) or an unconvertible one is left out.
* **Uplift** — every uplift of the flights (`Flight.fuel` plus the legs' `fuel`) over all block hours, pooled over a trailing 6 months (`trailing_fuel_per_block_hour`): an uplift refills fuel burned on earlier flights, so it is only meaningful averaged.

`fuel_per_block_hour` is the value to plot: the measured rate where the month has one, else the trailing uplift rate, with `fuel_source` naming which. `rolling_fuel_per_block_hour` (same on every row) is the measured rate over the window's measured hours when there are any, else total uplift / total hours, with `rolling_fuel_source`. Oil is always uplift-based.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Aircraft ID |

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| months | integer | Optional. Number of months to look back. Range: 1–120. Default: 12 |

#### Response

```json
[
  [
    {
      "month_unix": "1709251200",
      "month": "2025 Mar",
      "trailing_fuel_per_block_hour": "34.1",
      "trailing_oil_per_block_hour": "0.2",
      "measured_fuel_per_block_hour": "31.8",
      "measured_hours": "42.5",
      "fuel_per_block_hour": "31.8",
      "fuel_source": "measured",
      "rolling_fuel_per_block_hour": "32.2",
      "rolling_fuel_source": "measured",
      "rolling_measured_hours": "310.4",
      "rolling_oil_per_block_hour": "0.21"
    }
  ]
]
```

`fuel_source` is `"measured"`, `"uplift"`, or `null` when there is nothing to show.

**Who can call it:** `user_group_id` 150 or below, Mechanics (300), and Flight Instructors (170) or Captains (180) for an aircraft in their own aircraft attributions. Anyone else, or an aircraft of another company, gets `404`. `months` outside 1–120 answers `400`.

---

## Fleet ADSB Positions

<mark style="color:blue;">`GET`</mark> `/aircraft/adsb.json`

Retrieve recent ADS-B positions for every active aircraft of the fleet with an ADS-B code configured: the positions of the last 2 hours since the aircraft was last on the ground. An aircraft with none gets `lastKnownPosition` instead, its latest position of the last 7 days (empty when none).

**Who can call it:** every group.

#### Response

```json
[
  {
    "Aircraft": {
      "id": "45",
      "adsb": "ABC123",
      "registration": "EC-ABC",
      "hours": "12500",
      "landings": "8900"
    },
    "AircraftModel": {
      "name": "C172",
      "icao": "C172",
      "manufacturer": "Cessna"
    },
    "AircraftPosition": [
      {
        "id": "9999",
        "aircraft_id": "45",
        "lat": "40.4719",
        "lon": "-3.5626",
        "speed": "120",
        "alt": "5500",
        "ground": false,
        "track": "090",
        "created": "2025-03-10 12:00:00"
      }
    ],
    "lastKnownPosition": [
      {
        "AircraftPosition": {
          "id": "9999",
          "lat": "40.4719",
          "lon": "-3.5626",
          "speed": "120",
          "alt": "5500",
          "ground": false,
          "track": "090",
          "created": "2025-03-10 12:00:00"
        }
      }
    ]
  }
]
```

---

## Aircraft ADSB History

<mark style="color:blue;">`GET`</mark> `/aircraft/adsb/{aircraftId}/{start}/{end}.json`

Retrieve ADS-B position history for a specific aircraft within a date range (up to 30,000 positions, newest first). Same response shape as [Fleet ADSB Positions](#fleet-adsb-positions), with one aircraft. Without `start` and `end` it returns the last 2 hours. Company-scoped: another company's aircraft returns an empty list.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| aircraftId | string | Aircraft ID |
| start | int | Window start, Unix seconds |
| end | int | Window end, Unix seconds |

For a flight, prefer [Flight ADS-B Track](flights.md#flight-ads-b-track), which also returns the lookup status and the matched legs.

---

## Manufacturers

<mark style="color:blue;">`GET`</mark> `/aircraft/manufacturers.json`

List all aircraft manufacturers, by name, as an `id → name` object. Every group.

```json
{
  "1": "(ANY MANUFACTURER)",
  "292": "CESSNA",
  "1711": "PIPER"
}
```

---

## Models by Manufacturer

<mark style="color:blue;">`GET`</mark> `/aircraft/model/{manufacturerId}.json`

<mark style="color:blue;">`GET`</mark> `/aircraft/model.json?q={search}`

List the aircraft models of a manufacturer, or, without a manufacturer, the models whose name starts with `q` (any manufacturer). Answers an `id → name` object. With neither, `400 Missing manufacturer`. Every group.

```json
{
  "2005": "152",
  "2007": "172",
  "2009": "172 Skyhawk"
}
```

---

## Aircraft Model

<mark style="color:blue;">`GET`</mark> `/aircraft/aircraftmodel/{modelId}.json`

One aircraft model with its manufacturer. `404` for an unknown id. Every group.

```json
{
  "AircraftModel": {
    "id": "2009",
    "aircraft_manufacturer_id": "292",
    "icao": "C172",
    "name": "172 Skyhawk",
    "type": "L1P",
    "wtc": "L"
  },
  "AircraftManufacturer": {
    "id": "292",
    "country_id": "226",
    "name": "CESSNA",
    "description": "Cessna Aircraft Company (United States)",
    "created": "0",
    "modified": "1793527807"
  }
}
```

`type` is the ICAO aircraft description (class, engine count, engine type: `L1P` = landplane, single piston) and `wtc` the wake turbulence category.

---

## Pilot Aircraft Prices

<mark style="color:blue;">`GET`</mark> `/manager/aircraft/pilot_prices/{pilotId}.json`

<mark style="color:green;">`POST`</mark> `/manager/aircraft/pilot_prices/{pilotId}.json`

Custom hourly price a pilot is billed for each aircraft. When one exists it replaces the aircraft's default rate and any rate chosen on the flight when a flight is billed to that pilot. Needs the [company permission](company.md#company-permissions) `Billing.manage` (to start with, `user_group_id` up to 130); any other caller gets `404`. The pilot must belong to the caller's company and have billing enabled, otherwise `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| pilotId | string | Pilot user ID |

#### GET response

```json
{
  "aircraft": [
    {
      "Aircraft": { "id": "12", "registration": "EC-KHZ" },
      "AircraftModel": { "name": "C172", "AircraftManufacturer": { "name": "Cessna" } },
      "DefaultRate": { "hourly_price": "275.00" },
      "PilotAircraftPrice": [{ "id": "2558", "hourly_price": "225.00" }]
    }
  ],
  "history": [
    {
      "id": "41",
      "registration": "EC-KHZ",
      "old_price": "215.00",
      "new_price": "225.00",
      "changed_by": "Amparo Moreno",
      "created": "1792055597"
    }
  ]
}
```

`history` lists the latest 100 changes to this pilot's custom prices, newest first. `old_price` is `null` when a custom price was added and `new_price` is `null` when it was removed. `changed_by` is the manager's name, or `null` if the user no longer exists. `created` is a Unix timestamp. Changes made before October 2026 were not recorded, so the history starts empty.

#### POST request body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| prices[{aircraftId}] | number \| string | Yes | Custom hourly price for that aircraft. An empty string leaves the aircraft without custom price |

The submitted list **replaces** all of the pilot's custom prices: aircraft not sent, or sent empty, lose their custom price. Each added, changed or removed price is recorded in the history with the caller as author; resubmitting identical values records nothing.

#### POST response

```json
{
  "result": true,
  "prices": [{ "PilotAircraftPrice": { "id": "2559", "aircraft_id": "12", "user_id": "8226", "hourly_price": "225.00" } }]
}
```

---

## Create Aircraft

<mark style="color:green;">`POST`</mark> `/aircraft/add.json`

Add a new aircraft to the fleet.

**Who can call it:** `user_group_id` 1, 100, 105 or 300; anyone else gets `403`. The number of active aircraft is capped by the plan (free 3, club 5, premium 30, unlimited 200): at the cap the call answers `400` and asks to upgrade or to reactivate an archived aircraft.

#### Request body (form-encoded)

| Field | Required | Description |
|-------|----------|-------------|
| `data[Aircraft][registration]` | Yes | Letters, digits and `-` only. |
| `data[Aircraft][aircraft_model_id]` | Yes | From [Models by Manufacturer](#models-by-manufacturer). Missing or unknown: `result: false` with `errors.aircraft_model_id`. |
| `data[Aircraft][...]` | No | Any field accepted by [Edit Aircraft](#edit-aircraft): `serial`, `base_id`, `simulator`, `multiengine`, `multipilot`, `hobbs`, `tach`, `maintenance`, `billing`, `billing_timer`, `default_rate`, `fuel_tracking`, `fuel_type`, `oil_tracking`, the `*_exp` dates, `self_schedule`, `self_schedule_access`, `require_type_rating`. |
| `data[Manager][Manager][]` | No | Managers of the new aircraft (see [Aircraft manager](#aircraft-manager)). |
| `data[Rate][Rate][]` | No | Billing rate ids of the company to link to the aircraft. Ids of another company are dropped. |
| `data[Rate][hourly_price]` | No | Creates a new company rate named "Default rent price" at this hourly price and links it. |
| `data[AircraftLog][total]` | No | Airframe hours at the reference date (decimal hours). Default `0`. |
| `data[AircraftLog][landings]` | No | Landings at the reference date. Default `0`. |
| `data[AircraftLog][created]` | No | Reference date, `YYYY-MM-DD`. Default today. |

A non-simulator gets a photo looked up from its registration when one is found.

#### Response

```json
{
  "result": true,
  "id": "4610",
  "message": "The aircraft has been saved.",
  "errors": [],
  "type_rating_uncovered": null
}
```

A registration that belongs to a deleted aircraft of the company is refused with `result: false` and `errors.registration`: the old aircraft keeps its logbook and history, and support can restore it. When `Aircraft.require_type_rating` is `1` the response carries `type_rating_uncovered` (see [Requires a type rating](#requires-a-type-rating)); otherwise it is `null`.

---

## Edit Aircraft

<mark style="color:green;">`POST`</mark> `/aircraft/edit.json`

<mark style="color:green;">`POST`</mark> `/aircraft/edit/{id}.json`

Update aircraft details. The id comes from the path or from `data[Aircraft][id]`. Only the keys sent are changed.

**Who can call it:** `user_group_id` in 1, 100, 105, 110, 150, 300, or one of the
[aircraft's managers](#aircraft-manager) of any group except Cabin Crew (240), Specialist (245) and
Auditor (250). Anyone else gets `400 You are not authorized`; another company's aircraft gets `404`.
A manager's request has the `Manager` key and `Aircraft.company_id`, `Aircraft.active`,
`Aircraft.deleted` and `Aircraft.require_type_rating` stripped before the save, so the manager list
and those columns can only be changed by staff.

#### Response

```json
{
  "result": true,
  "message": "The changes were saved!",
  "aircraft": { "Aircraft": { "id": "45", "registration": "EC-ABC" } },
  "errors": [],
  "type_rating_uncovered": null
}
```

`aircraft` is the record as it was **before** the save. On a validation failure `result` is `false` and `errors` holds the field errors, keyed by field (`errors.registration`, `errors.maintenance`...).

#### Billing rates

| Field | Description |
|-------|-------------|
| `data[Aircraft][default_rate]` | Rate id billed by default. A rate of another company is ignored. |
| `data[Rate][Rate][]` | Rate ids offered for the aircraft. When the key is present it **replaces** the set (post one empty value to clear it); when absent the links are left alone. Ids of another company are dropped. |

#### Logbook reference point

| Field | Description |
|-------|-------------|
| `data[AircraftLog][total_time]` | Airframe hours at the reference date (decimal hours). Sending it sets a new reference point. |
| `data[AircraftLog][landings]` | Landings at that date. Default: the landings of the latest logbook entry. |
| `data[AircraftLog][created]` | Reference date, `YYYY-MM-DD` or Unix time. Required with `total_time` (`400` without it). |

The totals of every logbook entry after the reference date are worked out again from it. Each change is kept in the [Aircraft History](#aircraft-history).

#### Self-scheduling

`self_schedule`, `self_schedule_access` and the named pilot list (`data[SelfSchedulePilot][SelfSchedulePilot][]`) are described in [Aircraft gate on self-bookings](schedules.md#aircraft-gate-on-self-bookings).

#### Requires a type rating

| Field | Type | Description |
|-------|------|-------------|
| Aircraft.require_type_rating | 0 / 1 | Crew can only be booked or dispatched on this aircraft with a valid Type Rating, SET Rating, TRI or TRE linked to its model. Off by default. Staff only. See [Type rating requirement](schedules.md#type-rating-requirement). |
| Aircraft.category | string | Aircraft category: `airplane`, `helicopter`, `gyroplane`, `powered_lift`, `glider`, `balloon`, `airship` or `microlight`. Empty = taken from the model (see [Aircraft category requirement](schedules.md#aircraft-category-requirement)); an unknown value is ignored. Set it for gliders, balloons, airships and microlights. Returned by [View Aircraft](#view-aircraft) as `Aircraft.category` (`null` = from the model). |

When a save switches it **on**, the response carries `type_rating_uncovered`: the active flying users of the company who hold no valid linked rating for the model today, so nobody is locked out unknowingly. `null` on every other save.

```json
{
  "result": true,
  "message": "The changes were saved!",
  "type_rating_uncovered": {
    "count": 3,
    "total": 12,
    "pilots": [ { "id": 178, "name": "Antonio Oreilly" } ]
  }
}
```

`pilots` holds the first 20 by name; `count` is the full number.

#### Fuel units

The **uplift** unit (the unit fuel is bought in) is a company setting, `CompanySetting.fuel_uplift_unit` (see [Company](company.md)), not a field of the aircraft. Uplifts (`Flight.fuel`, `FlightLeg.fuel`, refuellings) and fuel used are in that unit, or in the aircraft's `fuel_tracking` unit when the company has none set. `Aircraft.fuel_uplift_unit` (November 2026) no longer exists; a posted value is ignored.

| Field | Type | Description |
|-------|------|-------------|
| Aircraft.fuel_tracking | string \| null | **Gauge** unit: `l`, `usgal`, `impgal`, `kgs`, `lbs`; `null` = fuel not tracked. Fuel on board (`Flight.fuel_start` / `fuel_end`, `FlightLeg.fuel_start` / `fuel_end`) is in this unit. |
| Aircraft.fuel_type | string \| null | `AVGAS100LL`, `JETA1`, `JETA`, `MOGAS`, `SAF`, `OTHER`. **Required** when the gauge unit and the company's uplift unit are a weight (`kgs`, `lbs`) and a volume: the save is refused (`result: false`) with a field error under `errors.fuel_type` unless the type has a known density (any but `OTHER`). |

#### Clocks

Two fields choose which clock drives a computation. Both accept the same vocabulary and are validated: an unknown value is refused with `result: false` and a field error under `errors.<field>`, e.g. `{"maintenance": ["Must be one of btime, ftime, ttime, htime"]}`.

| Value | Meaning |
|-------|---------|
| `btime` | Block time (off-blocks → on-blocks) |
| `ftime` | Flight time (take-off → landing) |
| `ttime` | Tach: `abs(tach_end − tach_start)` from the readings entered on the flight |
| `htime` | Hobbs: `abs(hobbs_end − hobbs_start)` from the readings entered on the flight |

| Field | Type | Description |
|-------|------|-------------|
| Aircraft.maintenance | string | Clock that advances the airframe hours. `htime` treats the Hobbs end reading as the airframe's absolute value (see [Maintenance Jobs](maintenance-jobs.md)). |
| Aircraft.billing_timer | string | Clock a flight is billed on when billing is enabled for the aircraft. For `ttime` and `htime` a flight missing either reading, or whose readings differ by more than 24 h, is **not** auto-billed. Only read when `Aircraft.billing` is `1`. |

`Aircraft.maintenance` set to `ttime` or `htime` needs the matching `Aircraft.tach` / `Aircraft.hobbs` reading switched on: otherwise the save is refused with a field error under `errors.maintenance` (or under `tach` / `hobbs` when the request switches the reading off). The NEO client switches the Hobbs reading on for you when either clock is set to `htime`.

Changing `Aircraft.maintenance` on an aircraft that already has logbook entries freezes the airframe total at that moment: earlier entries keep the hours measured on the old clock, and the new clock counts on from the same total. The anchor appears in the logbook as a `Setup` entry and in the [Aircraft History](#aircraft-history).

#### Flight-type attributions (optional)

The aircraft end of the fleet restriction that flight types own (see [Flight Types → Aircraft restriction](flight-types.md#aircraft-restriction-optional)). The rows are the same rows; only the direction of editing differs, so an empty set is read the flight type's way:

| Links | Meaning |
|-------|---------|
| **none** | The aircraft flies every flight type that itself names **no** aircraft. It is not grounded. |
| **one or more** | Those flight types are restricted to this aircraft (plus whatever other aircraft they name). |

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| FlightType.FlightType[] | array | No | Flight type ids this aircraft is attributed to. When the key is present it **replaces** the whole set; an empty value detaches the aircraft from every flight type. When the key is **absent**, existing links are left untouched — so an older client posting an aircraft edit cannot wipe restrictions it knows nothing about. |

Ids outside the authenticated company are dropped silently. Detaching the last aircraft from a flight type makes that flight type unrestricted again, which reopens it to the whole fleet — that is the empty-set rule, not a special case.

`POST /aircraft/add.json` does **not** accept these: it saves the `Aircraft` fields alone and would drop the links silently. Attribute the aircraft in a follow-up edit.

Example (form-encoded):

```
data[Aircraft][id]=45
data[FlightType][FlightType][]=524
data[FlightType][FlightType][]=368
```

Detach from everything:

```
data[Aircraft][id]=45
data[FlightType][FlightType][]=
```

---

## Upload Aircraft Photo

<mark style="color:green;">`POST`</mark> `/aircraft/photo/{id}.json`

Upload or replace the aircraft's photo. Same callers as [Edit Aircraft](#edit-aircraft) (`400 You are not authorized` otherwise). The image is resized to at most 1280 × 720; crop it to 16:9 before uploading.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Aircraft ID |

#### Request Body

Multipart form data, field `logo`: image file (JPG, PNG or GIF, max 8MB).

#### Response

```json
{
  "result": true,
  "file": "9XRSP.1731000000.jpg",
  "error": null
}
```

---

## Remove Aircraft Photo

<mark style="color:green;">`POST`</mark> `/aircraft/removePhoto/{id}.json`

Clear the aircraft's photo. Same callers as [Edit Aircraft](#edit-aircraft), except Compliance & Safety Manager (110), who cannot call it (`403`).

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Aircraft ID |

#### Response

```json
{
  "result": true,
  "error": null
}
```

---

## Delete Aircraft

<mark style="color:blue;">`GET`</mark> `/aircraft/delete/{id}.json`

Remove an aircraft from the fleet. The aircraft is archived, not erased: its flights, logbook and maintenance stay, and its registration cannot be used for a new aircraft (see [Create Aircraft](#create-aircraft)).

**Who can call it:** `user_group_id` 1, 100 or 105. Another company's aircraft answers `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Aircraft ID |

#### Response

```json
{
  "result": true,
  "message": "The aircraft has been deleted."
}
```

---

## Activate or Retire Aircraft

<mark style="color:blue;">`GET`</mark> `/aircraft/enable/{id}/{status}.json`

Switch an aircraft between active (`status` = `1`) and retired (`status` = `0`). Retired aircraft are hidden from pilots' aircraft lists and from self-booking; their history stays.

**Who can call it:** `user_group_id` 1, 100, 105, 110, 150 or 300. Another company's aircraft answers `404`.

```json
{
  "result": true,
  "message": "Aircraft status updated."
}
```

---

## Reorder Fleet

<mark style="color:green;">`POST`</mark> `/manager/aircraft/reorder.json`

Set the order aircraft are listed in ([List Aircraft](#list-aircraft), the schedule board, [Self-bookable Aircraft](#self-bookable-aircraft)).

**Who can call it:** `user_group_id` 1, 100 or 105. A request without `items` gets `400`.

```json
{ "items": ["4525", "4528", "4549"] }
```

`items` is the aircraft ids in the new order (up to 130 positions). Ids that are not aircraft of the company are skipped but keep their position. `result` is `true` when every aircraft of the company in the list was saved.

```json
{ "result": true }
```

---

## Aircraft History

<mark style="color:blue;">`GET`</mark> `/aircraft/history/{id}/limit:{limit}/page:{page}.json`

The audit trail of the aircraft's hours: logbook entries added, changed or removed by flights, reference points, clock changes, recalculations and aircraft settings changes, newest first.

**Who can call it:** `user_group_id` 135 or below, and Mechanics (300). Anyone else gets `403`; another company's aircraft `404`. `limit` defaults to 10, maximum 200.

```json
{
  "history": [
    {
      "AircraftHistory": {
        "id": "57023",
        "aircraft_id": "45",
        "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
        "target": "AircraftLog",
        "event": "flight_create",
        "trigger_type": "Flight",
        "trigger_key": "92cdc037-c235-4760-9a9b-f3e6cc968336",
        "user_id": "618",
        "source": "api",
        "created": "1795548031",
        "rows_touched": "84",
        "total_before": "4965.20000",
        "total_after": "4966.00000",
        "payload": "[{\"log_id\":\"342039\",\"time\":1.2,\"old_total\":4882.1,\"new_total\":4882.1,\"old_landings\":null,\"new_landings\":7914}]",
        "note": null
      },
      "User": { "id": "618", "UserDetail": { "name": "John", "surname": "Doe", "id": "617" } }
    }
  ],
  "paging": { "page": 1, "current": 1, "count": 148, "prevPage": false, "nextPage": true, "pageCount": 148, "limit": 1 }
}
```

| Field | Values |
|-------|--------|
| `target` | `Aircraft`, `AircraftLog` |
| `event` | `recalc`, `flight_create`, `flight_update`, `flight_delete`, `aircraft_change`, `aircraft_update`, `aircraft_delete`, `setup_create`, `setup_delete`, `clock_change` |
| `trigger_type` | `Flight`, `AircraftLog`, `Aircraft`, `System` |
| `source` | `web`, `api`, `cron`, `import`, `cli`, `system` |

`payload` is a JSON string: for a recalculation, one object per logbook entry whose totals moved (`log_id`, `time`, `old_total`, `new_total`, `old_landings`, `new_landings`). `created` is Unix time; `User` is the person whose action caused the change (`null` for automatic ones).

---

## Aircraft Rates

<mark style="color:blue;">`GET`</mark> `/aircraft/rates/{id}.json`

The billing rates linked to the aircraft (not deleted). Every group.

```json
{
  "rates": [
    {
      "Rate": {
        "id": "1024",
        "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
        "deleted": false,
        "name": "C172 wet",
        "description": null,
        "hourly_price": "179.00",
        "pack": false,
        "hours": null,
        "created": "1795547264",
        "modified": "1795547264"
      }
    }
  ]
}
```

<mark style="color:green;">`POST`</mark> `/manager/aircraft/rates.json`

Link one more rate to an aircraft. Body: `aircraft_id`, `rate_id` (both required, `400` otherwise; both must belong to the company, `404` otherwise). Answers `{"save": {...}}` with the saved link, or `false`. Every group except Captain (180), Cabin Crew (240), Specialist (245) and Auditor (250). To replace the whole set, use `data[Rate][Rate][]` on [Edit Aircraft](#billing-rates).

---

## Recent Maintenance

<mark style="color:blue;">`GET`</mark> `/aircraft/maintenances/{id}/{offset}.json`

The aircraft's maintenance jobs, 5 at a time from `offset` (default 0), most recently created first, each with its `Uploads`. `aircraft` carries `id`, `registration` and the logbook totals. Every group except Captain (180), Cabin Crew (240) and Specialist (245). For the full list use [Maintenance Jobs](maintenance-jobs.md).

```json
{
  "aircraft": { "Aircraft": { "id": "45", "registration": "EC-ABC", "hours": "4966.00000", "landings": "8239", "log_reference": "1795472580" } },
  "maintenances": [
    { "Job": { "id": "325cc0ef-2d93-4b9a-b160-0448b3e3b772", "name": "100-Hour Inspection", "completed": true }, "Uploads": [] }
  ]
}
```
