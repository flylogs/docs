# Mass & Balance

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

Aircraft Mass & Balance profiles and per-flight loadsheets. All endpoints are JSON and company-scoped: the aircraft or flight must belong to the authenticated user's `company_id`, otherwise `404` (`Invalid aircraft` / `Invalid flight`). A missing id returns `400 Missing Id`. Times (`modified`, `created`, `signed.at`) are unix seconds.

The server always recalculates a loadsheet itself; results sent by a client are never trusted.

## Units and conventions

* A profile uses one unit system: `mass_unit` (`kg` | `lb`) and `arm_unit` (`m` | `mm` | `cm` | `in`). Values are never converted.
* Fuel is given as a **volume** in the station's `fuel_unit` (`l` | `usgal` | `impgal`) and converted to mass with `fuel_density` (profile mass unit per volume unit).
* Envelope limits are `[mass, arm]` points. The limit is linear between points and constant below the first / above the last point.

## Access control

Two checks apply in turn: the role permission (a role without it gets `403 ACL_DENIED`), then the per-flight or per-aircraft rule.

| Endpoint | Roles with the permission | Then allowed when |
|----------|---------------------------|-------------------|
| `aircraft` (GET) | `user_group_id` 1, 100, 105, 110, 120, 130, 135, 150, 250 (Auditor) and 300 | Any of these roles can read any aircraft of the company |
| `aircraft_save`, `aircraft_delete` | Same as `aircraft`, except 250 (Auditor) | The caller is a manager of the aircraft (`Aircraft.ManagerIds`) or has `user_group_id` 1, 100, 105, 110, 150 or 300 → otherwise `403` |
| `loadsheet` (GET) | Every role except 240 (Cabin Crew) and 245 (Specialist) | Same rule as `GET /flights/view`: `user_group_id` 171–249 (Captains, Pilots, Student Pilots) only when creator, PIC, SIC, supervisor or a manager of the aircraft → otherwise `403`. An Auditor (250) reads the loadsheet of any flight |
| `loadsheet_save`, `loadsheet_delete` | Same as `loadsheet`, except 250 (Auditor) | Creator, PIC, SIC, supervisor, a manager of the aircraft, or `user_group_id` 1, 100, 105, 110, 145, 150 or 170. Never on `CANCELED` / `DELETED` flights → `403` |
| `loadsheet_sign` | Same as `loadsheet`, except 250 (Auditor) | PIC or supervisor (the creator when the flight has no PIC). Never on `CANCELED` / `DELETED` flights. Requires the user's password |

The loadsheet response's `can_edit_profile` tells a client whether to offer profile editing; a caller whose role lacks the `aircraft_save` permission still gets `403 ACL_DENIED` from it.

Auditors (250) are read-only: `can_edit`, `can_sign` and `can_edit_profile` are always `false` for them, and every write endpoint answers `403 ACL_DENIED`.

## Get aircraft profile

<mark style="color:blue;">`GET`</mark> `/mass_balance/aircraft/{aircraftId}.json`

```json
{
  "result": true,
  "can_edit": true,
  "aircraft": { "id": "136", "registration": "FL-YME", "aircraft_model_id": "6367", "aircraft_model": "Seneca", "icao": "PA34", "weight_exp": null },
  "profile": {
    "id": "0f6c…",
    "aircraft_id": 136,
    "template_key": "PA34-220T-V",
    "mass_unit": "kg",
    "arm_unit": "m",
    "basic_empty_mass": 1590,
    "basic_empty_arm": 2.19,
    "weighed_on": "2026-03-02",
    "weighing_reference": "WR-2026-01",
    "max_ramp_mass": 2165,
    "max_takeoff_mass": 2155,
    "max_landing_mass": 2047,
    "max_zero_fuel_mass": 2031,
    "stations": [
      { "key": "front", "name": "Front seats", "type": "seat", "arm": 2.16, "max_mass": null, "fuel_unit": null, "fuel_density": null, "fuel_capacity": null },
      { "key": "fuel", "name": "Fuel", "type": "fuel", "arm": 2.39, "max_mass": null, "fuel_unit": "l", "fuel_density": 0.72, "fuel_capacity": 462 }
    ],
    "envelope": { "forward": [[1542, 2.083], [1928, 2.202], [2155, 2.301]], "aft": [[2155, 2.403]] },
    "landing_envelope": null,
    "notes": null,
    "edited_by": { "id": 3, "name": "Flylogs Support" },
    "modified": 1789588600
  }
}
```

`profile` is `null` when the aircraft has none.

## Save aircraft profile

<mark style="color:green;">`POST`</mark> `/mass_balance/aircraft_save/{aircraftId}.json`

Form-encoded. Creates or fully replaces the profile. Each field can be sent flat (`profile=…`) or wrapped (`data[MassBalance][profile]=…`); the same applies to the loadsheet endpoints below.

| Parameter | Type | Description |
|-----------|------|-------------|
| profile | string (JSON) | **Required.** `mass_unit`, `arm_unit`, `basic_empty_mass`, `basic_empty_arm`, `max_takeoff_mass`, optional `max_landing_mass`, `max_zero_fuel_mass`, `max_ramp_mass`, `stations[]`, `envelope`, optional `landing_envelope` |
| weighed_on | string | `YYYY-MM-DD` or empty |
| weighing_reference | string | Max 100 characters |
| notes | string | |
| template_key | string | Informational |

Station fields: `key` (`[A-Za-z0-9_-]`, unique), `name`, `type` (`seat` | `baggage` | `fuel` | `other`), `arm`, `max_mass`; fuel stations also `fuel_unit`, `fuel_density` (required, > 0), `fuel_capacity`. Maximum 40 stations and 20 points per envelope limit. `key` is cut to 40 characters and `name` to 60 (characters, not bytes, so accented names are kept whole).

Validation failure returns `result: false` with field errors:

```json
{
  "result": false,
  "message": "Please correct the highlighted fields.",
  "errors": [
    { "field": "basic_empty_mass", "code": "REQUIRED_POSITIVE" },
    { "field": "stations.3.fuel_density", "code": "REQUIRED_POSITIVE" },
    { "field": "envelope", "code": "INVALID" }
  ]
}
```

Codes: `REQUIRED`, `REQUIRED_POSITIVE`, `POSITIVE`, `NOT_BELOW_MAX_TAKEOFF`, `TOO_MANY`, `DUPLICATE`, `INVALID` (for an envelope: a forward limit at or behind the aft limit at some point).

On success: `{ "result": true, "message": "Mass & Balance profile saved.", "profile": { … }, "errors": [] }`, with `profile` in the shape shown above. A missing or non-JSON `profile` returns `400 Missing profile`.

## Delete aircraft profile

<mark style="color:green;">`POST`</mark> `/mass_balance/aircraft_delete/{aircraftId}.json`

Loadsheets already saved keep their own profile copy. Returns `{ result, message }`; deleting an aircraft that has no profile also returns `result: true`.

## Get flight loadsheet

<mark style="color:blue;">`GET`</mark> `/mass_balance/loadsheet/{flightId}.json`

```json
{
  "result": true,
  "flight": { "id": "e733…", "date": "2026-08-27", "status": "LANDED", "callsign": "FL-BLY", "departure_airport": "CYYG", "landing_airport": "CYSU", "aircraft_id": "136", "registration": "FL-YME", "aircraft_model": "Seneca" },
  "crew": [{ "role": "PIC", "user_id": 490, "name": "Martha Smith" }],
  "passengers": [],
  "profile": { "…": "current aircraft profile, as above, or null" },
  "loadsheet": {
    "id": "7b1d…",
    "aircraft_id": 136,
    "profile": { "…": "copy of the profile used" },
    "inputs": { "loads": { "front": 160, "middle": 170 }, "fuel": { "fuel": { "takeoff": 200, "taxi": 5, "burn": 100 } }, "labels": {} },
    "results": {
      "zero_fuel": { "mass": 1920, "moment": 4341.1, "arm": 2.261 },
      "ramp":      { "mass": 2067.6, "moment": 4693.9, "arm": 2.2702 },
      "takeoff":   { "mass": 2064, "moment": 4685.3, "arm": 2.27 },
      "landing":   { "mass": 1992, "moment": 4513.2, "arm": 2.2657 },
      "issues": [],
      "within_limits": true
    },
    "within_limits": true,
    "calculated_by": { "id": 490, "name": "Martha Smith" },
    "signed": { "user": { "id": 490, "name": "Martha Smith" }, "at": 1789588652, "valid": true },
    "stale": false,
    "created": 1789588500,
    "modified": 1789588652
  },
  "can_edit": true,
  "can_sign": true,
  "can_edit_profile": false
}
```

* `crew`: the flight's `PIC`, `SIC` and `SUPERVISOR`, each `{ role, user_id, name }`. `passengers`: the flight's passengers in boarding order, each `{ name, seat }`.
* `loadsheet` is `null` until one is saved; `signed` is `null` until it is signed.
* `stale`: the flight's aircraft or its profile changed after the loadsheet was calculated.
* `signed.valid`: the stored signature still matches the stored numbers.

### Issue codes

`STATION_OVER_MAX`, `FUEL_OVER_CAPACITY`, `BURN_EXCEEDS_FUEL`, `NEGATIVE_INPUT`, `UNKNOWN_STATION`, `ZERO_FUEL_OVER_MAX`, `RAMP_OVER_MAX`, `TAKEOFF_OVER_MAX`, `LANDING_OVER_MAX`, `CG_FORWARD`, `CG_AFT`, `PROFILE_INCOMPLETE`. Issues carry `station`, `condition` (`zero_fuel` | `takeoff` | `landing`), `value` and `limit` where relevant. The `landing` CG limits are the landing envelope clipped to the normal envelope (the most restrictive of the two at that mass).

## Save flight loadsheet

<mark style="color:green;">`POST`</mark> `/mass_balance/loadsheet_save/{flightId}.json`

| Parameter | Type | Description |
|-----------|------|-------------|
| inputs | string (JSON) | `{ "loads": { stationKey: mass }, "fuel": { stationKey: { "takeoff": vol, "taxi": vol, "burn": vol } }, "labels": { stationKey: text }, "occupants": { seatStationKey: [{ "name": text, "mass": mass }] } }` |

Calculated with the aircraft's **current** profile (`400` if the flight has no aircraft or the aircraft has no profile). Unknown station keys are dropped, and so are loads on a station the profile no longer has. A mass or volume may be a number or a numeric string with a decimal point or comma (`"82,5"`); anything else counts as empty. Labels are cut to 100 characters. Saving different numbers clears any signature; saving identical numbers keeps it. Returns `{ result, message, loadsheet }`.

`occupants` (optional) lists the people on a **seat** station, each with their own name and mass. `name` is free text (up to 100 characters; the person does not need a Flylogs account) and `mass` may be `null` when not known yet. For a seat station listed in `occupants` the server ignores any `loads`/`labels` sent for it and derives them: the load is the sum of the entered masses (a negative mass is kept on its own so it is reported as `NEGATIVE_INPUT`) and the label is the names joined with ` / `. Rows with neither a name nor a mass are dropped; at most 20 people per station. Without `occupants`, `loads` and `labels` work as before. A saved loadsheet returns `occupants` in `inputs` only when it has any.

## Sign flight loadsheet

<mark style="color:green;">`POST`</mark> `/mass_balance/loadsheet_sign/{flightId}.json`

| Parameter | Type | Description |
|-----------|------|-------------|
| pass | string | **Required.** The signing user's password |

Refused with `400` when there is no saved loadsheet, the aircraft or profile changed since it was saved, the loadsheet is outside limits, or the password is wrong. Returns `{ result, message, loadsheet }`.

## Delete flight loadsheet

<mark style="color:green;">`POST`</mark> `/mass_balance/loadsheet_delete/{flightId}.json`

Removes the flight's loadsheet and its signature. Returns `{ result, message }`; a flight without a loadsheet also returns `result: true`.
