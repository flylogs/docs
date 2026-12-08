# Maintenance Jobs

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

Manage maintenance jobs for aircraft. Requires a **club**, **premium** or **unlimited** subscription plan; every action in this plugin answers `402` `PLAN_REQUIRED` on any other plan.

## Access control

| Action | Allowed |
|--------|---------|
| List / view / forecasts (`index`, `view`, `forecasts`, `forecast`) | Every group except Cabin Crew (240) and Specialist (245). The Flylogs NEO interface shows maintenance sections to `user_group_id <= 170` (Flight Instructor and above), to `>= 250`, and to anyone who manages at least one aircraft |
| Create / edit / sign CRS / duplicate / delete (`create`, `sign_crs`, `duplicate`, `delete`) | `user_group_id` in **1, 100, 105, 110, 300** (Company Administrators, Operations Managers, Compliance & Safety Managers and Mechanics), **or a manager of that job's aircraft** — see [Aircraft manager](aircraft.md#aircraft-manager). Any other aircraft answers `404`. Auditors (250), Cabin Crew (240) and Specialists (245) never can (`403`) |
| Attach / detach aircraft reports (`link_reports`, `unlink_report`) | Same as create |
| Inspect (`inspect`) | `user_group_id` in **1, 100, 105, 110, 250, 300**; the aircraft-manager exception does **not** apply |
| Change history (`history`) | Every group except 175, 180, 190, 200, 240 and 245 |

## Next maintenance forecast

Answers, per aircraft, where the next maintenance stands: the job the shop has **booked**, and — only useful when nothing is booked — an **estimate** of when the running intervals will come due.

Batched for the whole fleet in a handful of queries, so a calendar can ask once for every aircraft rather than once per aircraft.

<mark style="color:blue;">`GET`</mark> `/maintenance/jobs/forecasts.json`

#### Query parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| ids | string | Optional. Comma-separated aircraft ids, e.g. `?ids=8,10,14`. Ids outside the session company are dropped, not answered. Omit for the whole active fleet |

#### Response

Keyed by aircraft id. `planned` is the soonest open, dated job that has not finished yet; `forecast` is `null` when the aircraft has no running interval or no utilisation to project from.

```json
{
  "forecasts": {
    "8": {
      "planned": null,
      "forecast": {
        "status": "due",
        "basis": "history",
        "date": 1791100800,
        "band": { "early": 1789804800, "late": 1794124800 },
        "trigger": "hours",
        "job": { "ref": "585", "name": "Rev 100 h", "plan_id": null },
        "note": "Rev 100 h at the blended 90/365-day utilisation.",
        "remaining_hours": 42.5,
        "remaining_landings": null,
        "due_hours": 11767.1,
        "projected": { "hours": 11767.1, "landings": 10062 },
        "rate": {
          "hours_per_day": 1.575, "landings_per_day": 1.1,
          "short": 1.42, "long": 1.73, "short_hours": 127.8, "long_hours": 631.5
        }
      }
    },
    "48": {
      "planned": { "ref": "612", "name": "Rev 200 h", "start": 1789171200, "finish": 1789344000 },
      "forecast": { "status": "due", "date": 1789689600, "…": "…" }
    }
  }
}
```

| Field | Description |
|-------|-------------|
| planned | Booked work: `ref`, `name`, `start`, `finish` (unix seconds; `finish` may be `null`). `null` when nothing is booked. An open job with no `start` is a wish-list item, not a booking, and is not reported here |
| forecast.basis | `history` — projected from this aircraft's own signed-off intervals. `first_maintenance` — the aircraft has **no** maintenance history, so a nominal first check is offered instead: the sooner of the next 50 flight hours, the next 50 sectors, or 12 months out for an aircraft with no rate. `job.name` is `null` in that case, and clients MUST label it as a starting suggestion rather than a tracked interval |
| forecast.status | `due`, `overdue`, `beyond_horizon` (further out than 400 days), `no_interval` (the open jobs carry no hours/landings/calendar interval), `no_rate` (not flown recently enough to project), `no_jobs` |
| forecast.date | Unix seconds. `null` for `beyond_horizon`, `no_interval`, `no_rate` and `no_jobs`; for `overdue` it is the date the counter actually crossed the limit |
| forecast.band | Calibrated P10–P90 window in unix seconds, `null` when overdue. Measured coverage against real fleet history is ~84% |
| forecast.trigger | Which limit comes first: `hours`, `landings` or `calendar` |
| forecast.job | `ref` is the anchoring job's `n_id`; `name` is the plan action where a plan drove the forecast, otherwise the job's own name; `plan_id` is the `maintenance_plans.id` behind it, or `null`. A client raising a job from the forecast should use `name` and `plan_id` as-is — jobs are matched back to their plan by name, so renaming breaks the next forecast |
| forecast.remaining_hours | Negative when overdue |
| forecast.projected | Airframe reading expected **on `date`** — not the aircraft's reading today. For an `hours` trigger it is the due reading exactly; for `calendar` and `landings` triggers the counter is flown forward at the blended rate. An overdue aircraft projects its current reading, since the job would be raised now. `null` whenever `date` is `null` |

**Maintenance plans take precedence.** Where the aircraft is linked to a `maintenance_plan`, each plan action is anchored to the latest completed job belonging to it — matched on `maintenance_plan_id`, falling back to a case-insensitive name match, since only a handful of jobs carry the link — and the plan's `hours_interval`, `landings_interval` and `repeat` are counted forward from there. All three are offered and the soonest wins. A plan's calendar arm is never discarded for being stale: a monthly check nobody has done in a year is reported as overdue, not hidden. Jobs consumed by a plan no longer contribute an interval of their own, so an aircraft on an annual plan that also runs job-recorded 50 h checks keeps both.

Use `projected` — never the aircraft's current reading — when raising a job against a forecast. A job carries the reading it was created at and its next interval is measured from there, so today's counter would start the following cycle short by everything flown between now and the check.

**Consumers must treat `planned` as authoritative and the forecast as advisory.** A client that lets an estimate block a booking or fail a save is wrong: the estimate is a planning aid, not a limit.

Older deployments answer `Maintenance.next` on `/aircraft/view.json` with a bare unix timestamp instead of the object above; clients should accept both.

## Recurring jobs

Jobs carry a `repeat` field with one of: `NEVER`, `DAY`, `WEEK`, `MONTH`, `QUARTER`, `SEMESTER`, `YEAR`. When a job is marked complete (`completed = true`) and its `repeat` is not `NEVER`, the system automatically clones the job into the future:

- `start` is shifted by the repeat interval (e.g. `SEMESTER` adds 6 months).
- `finish` preserves the original duration.
- `expiration` preserves the original offset from `start` if it was set.
- `completed` is reset to `false`; `hours_now` and `landings_now` are reset to `0`.
- All linked `WorkOrder` rows are duplicated with `status = pending`.

Cloning is idempotent: a successor with the same `aircraft_id`, `name` and computed `start` will not be created twice.

A job created from a [maintenance plan](maintenance-plans.md) action (`maintenance_plan_id` set) does not use `repeat`: completing it creates the job of the **next action** of the aircraft's plan instead, starting at the signed job's `expiration` (or, without one, one plan period after its `finish`), with the plan's template work orders.

## Completion (CRS) and change history

A job is completed by [signing its CRS](#sign-crs) (or by saving it with `Job[completed]=1`). Completing a job:

- closes every aircraft report attached to it that is not closed yet;
- creates the next occurrence of a recurring or plan-linked job (above);
- records a `SIGN` event, with the user and time, in the job's [change history](#job-history).

Every other change is recorded too: `ADD` when the job is created, `EDIT` on later saves, `INSPECT` for an [inspection](#inspection-signature), and `ADD` / `EDIT` / `DELETE` for its work orders. The latest `SIGN` event is returned by [View Job](#view-job) as `JobChange`.

## Inspection signature

After the CRS has been signed, a job can additionally be **inspected**. The inspection is stored as a `JobChange` event with `action = INSPECT` (user + timestamp) and printed in the **Inspected By** signature box of the job card PDF. In the Flylogs NEO interface the inspector confirms with their account password and the same certification disclaimer as the CRS signature; re-signing the CRS invalidates the previous inspection (a new INSPECT event after the latest SIGN is required).

<mark style="color:green;">`POST`</mark> `/maintenance/jobs/inspect.json`

#### Request Body

| Parameter | Type | Description |
|-----------|------|-------------|
| data[Job][id] | string | **Required.** Job UUID. A job of another company answers `404`; a job whose CRS is not signed yet answers `400` |

#### Response

```json
{
  "result": true,
  "inspection": { "user_id": 3, "created": 1781141714 }
}
```

## Job card PDF signature boxes

The job card PDF prints three signature boxes, filled from the job's change history:

| Box | Source |
|-----|--------|
| Performed By | The user that **created** the maintenance job (oldest `ADD` event) |
| Inspected By | The latest `INSPECT` event recorded after the current CRS signature |
| Approved By | The user that **signed the CRS** (latest `SIGN` event) |

## List Jobs

<mark style="color:green;">`POST`</mark> `/maintenance/jobs/index.json`

Retrieve the maintenance jobs of the company fleet (deleted aircraft excluded), 50 per page, latest start first. Ask for the next page with `/maintenance/jobs/index/page:2.json`.

#### Request Body (optional filters)

| Parameter | Type | Description |
|-----------|------|-------------|
| aircraft | number | Filter by aircraft ID |
| from | string | Jobs starting on or after this date (any parseable date) |
| to | string | Jobs starting on or before this date |
| wc | string | Search in the job number (`n_id`) and name |

#### Response

```json
{
  "maintenances": [
    {
      "Job": {
        "id": "e042e1e7-1605-42aa-859a-06e25e59f911",
        "name": "Replace left landing light",
        "n_id": "136",
        "type": "Unscheduled",
        "aircraft_id": "45",
        "start": "1795669200",
        "finish": "1795669200",
        "completed": false,
        "expiration": null,
        "hours_added": null,
        "hours_now": "4966.00",
        "landings_added": null,
        "landings_now": null,
        "maintenance_plan_id": null,
        "created": "1795548421",
        "overdue": false
      },
      "Aircraft": {
        "id": "45",
        "registration": "EC-ABC",
        "base_id": "a7981ae1-d377-4343-a2ec-2b6f0b74fd27",
        "Base": { "name": "Madrid Base" },
        "hours": "4966.00000",
        "landings": "8239",
        "log_reference": "1795472580"
      },
      "WorkOrder": [
        { "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901", "name": "Oil change", "ata": "79", "status": "pending" }
      ],
      "CompletedWorkOrder": []
    }
  ],
  "paginate": {
    "page": 1,
    "current": 1,
    "count": 6,
    "prevPage": false,
    "nextPage": false,
    "pageCount": 1,
    "limit": 50
  }
}
```

`Job.overdue` is `true` for a completed job whose `expiration` has passed. `start`, `finish`, `expiration` and `created` are Unix timestamps. `type` is `Scheduled` or `Unscheduled`. `WorkOrder` lists every work order of the job, `CompletedWorkOrder` the completed ones.

---

## View Job

<mark style="color:blue;">`GET`</mark> `/maintenance/jobs/view/{id}.json`

Retrieve full details for a single maintenance job, including work orders, file uploads, the aircraft reports it clears and its latest CRS signature.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Job UUID |

#### Response

```json
{
  "Job": {
    "id": "2bcbbe23-3c06-498a-a3c0-1a427b9e05f3",
    "deleted": false,
    "n_id": "135",
    "user_id": "618",
    "aircraft_id": "45",
    "maintenance_plan_id": null,
    "completed": true,
    "oncondition": false,
    "type": "Unscheduled",
    "repeat": "NEVER",
    "name": "Replace #3 cylinder assembly",
    "ata": "85",
    "log": null,
    "leg": null,
    "start": "1795150800",
    "finish": "1795150800",
    "comments": "Cylinder replaced, compression 76/80.",
    "hours_now": "4954.60",
    "hours_added": "50.00",
    "landings_now": "8155",
    "landings_added": null,
    "expiration": null,
    "created": "1795548421",
    "modified": "1795550349",
    "release_reference": "EASA.145.0123"
  },
  "Aircraft": {
    "id": "45",
    "registration": "EC-ABC",
    "active": true,
    "maintenance": "ttime",
    "flight_count": "69",
    "aircraft_model_id": "2005",
    "AircraftModel": { "name": "152", "aircraft_manufacturer_id": "292", "AircraftManufacturer": { "name": "CESSNA" } },
    "hours": "4966.00000",
    "landings": "8239",
    "log_reference": "1795472580"
  },
  "Uploads": [],
  "JobChange": [
    {
      "id": "6507",
      "user_id": "123",
      "action": "SIGN",
      "model": "Job",
      "foreign_key": "2bcbbe23-3c06-498a-a3c0-1a427b9e05f3",
      "created": "1795550349",
      "User": { "id": "123", "UserDetail": { "name": "John", "surname": "Doe" } }
    }
  ],
  "WorkOrder": [
    { "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901", "status": "completed", "name": "Replace cylinder", "created": "1795548500" }
  ],
  "AircraftReport": [
    {
      "id": "d3ce45c6-d459-4864-a08e-d9bd46597c95",
      "title": "Low compression #3 cylinder",
      "type": "DEFECT",
      "severity": "CRITICAL",
      "status": "CLOSED",
      "aircraft_status": "GROUNDED",
      "ata_chapter": "85",
      "system": null,
      "dispatch_condition": "GROUNDED",
      "created": "1795547929",
      "maintenance_job_id": "2bcbbe23-3c06-498a-a3c0-1a427b9e05f3",
      "MelItem": []
    }
  ],
  "LogbookReading": { "hours": 4954.6, "landings": 8155 }
}
```

| Key | Description |
|-----|-------------|
| `JobChange` | The latest `SIGN` event (who signed the CRS and when), or `[]` when the CRS has not been signed |
| `AircraftReport` | **Every** report this job clears, oldest first. A MEL/CDL report carries its `MelItem` (with `MelItemLimitation`, `ReleasedByUser` and a live `status`, as in [Aircraft Reports](aircraft-reports.md)); `[]` otherwise. Use [link_reports](#attach-aircraft-reports) to add more and [unlink_report](#detach-an-aircraft-report) to remove one |
| `LogbookReading` | The airframe hours and landings in the aircraft logbook at the job's `start`, or `null` without a start or logbook. [Sign CRS](#sign-crs) uses it when no reading is posted |
| `Job.release_reference` | Organisation approval or licence number of whoever released the aircraft (companies with the technical log) |

An unknown id answers `404`.

---

## Create Job

<mark style="color:green;">`POST`</mark> `/maintenance/jobs/create.json`

Create a new maintenance job, or update one by sending its `Job[id]`. See [Access control](#access-control) for who may call it. An auto-incremented `n_id` is assigned to a new job.

#### Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Job[id] | string | no | Job UUID, to edit an existing job |
| Job[aircraft_id] | number | yes | Aircraft ID. Missing: `400`; not an aircraft of the company (or not one the caller may manage): `404` |
| Job[name] | string | yes | Job name / title |
| Job[start] | string | yes | Start date (any parseable date) |
| Job[finish] | string | no | Finish date (defaults to the start date) |
| Job[type] | string | no | `Scheduled` or `Unscheduled` |
| Job[repeat] | string | no | `NEVER`, `DAY`, `WEEK`, `MONTH`, `QUARTER`, `SEMESTER`, `YEAR` (see [Recurring jobs](#recurring-jobs)) |
| Job[ata] | string | no | ATA chapter |
| Job[comments] | string | no | Free text |
| Job[oncondition] | 0 / 1 | no | On-condition maintenance |
| Job[hours_now] | number | no | Airframe hours at the time of the job (decimal; a comma is accepted as decimal separator) |
| Job[landings_now] | number | no | Airframe landings at the time of the job |
| Job[hours_checkbox] | string | no | Non-zero: the job sets an hours interval, and `Job[hours_added]` is required. Otherwise `hours_added` is cleared |
| Job[hours_added] | number | no | Hours until the next one is due |
| Job[landings_added] | number | no | Landings until the next one is due |
| Job[expiration_checkbox] | string | no | Non-zero: the job expires, and `Job[expiration]` is required. Otherwise `expiration` is cleared |
| Job[expiration] | string | no | Expiration date (any parseable date) |
| Job[completed] | 0 / 1 | no | `1` completes the job (see [Completion](#completion-crs-and-change-history)). Prefer [Sign CRS](#sign-crs) |
| Job[maintenance_plan_id] | string | no | Plan action this job carries out. It must be a [maintenance plan](maintenance-plans.md) action of the company linked to this aircraft (`404` otherwise). Its template work orders are copied into the new job |
| Job[aircraft_report_id] | string | no | Aircraft report UUID to attach to the job (single, legacy form) |
| Job[aircraft_report_ids][] | string[] | no | Several aircraft report UUIDs to attach. Reports of another aircraft are silently skipped |
| Job[attachment] | file | no | File upload (image, video, or document) |

#### Response

```json
{
  "result": true,
  "job": {
    "aircraft_id": "45",
    "name": "100h Inspection",
    "start": 1795669200,
    "finish": 1795669200,
    "hours_now": "4966.0",
    "hours_added": "",
    "expiration": "",
    "user_id": "123",
    "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "n_id": 137,
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  },
  "attachment": null,
  "message": null
}
```

`job` is the saved data. `attachment` is the saved upload, `{"message": "..."}` when the file could not be stored, or `null` when none was sent.

On validation failure, `result` is `false`, `job` is `null` and `message` is a map of field → error messages, e.g.:

```json
{
  "result": false,
  "job": null,
  "attachment": null,
  "message": {
    "name": ["Maintenance name cannot be empty"],
    "hours_added": ["Required value"]
  }
}
```

If the save fails without producing field-level errors, `message` falls back to the string `"Unable to save the maintenance job"`.

---

## Sign CRS

<mark style="color:green;">`POST`</mark> `/maintenance/jobs/sign_crs.json`

Sign the Certificate of Release to Service of a job: completes it (see [Completion](#completion-crs-and-change-history)) and sets the interval until the next one. Also closes the MEL/CDL reports attached to the job. See [Access control](#access-control) for who may call it.

#### Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Job[id] | string | yes | Job UUID. Another company's job, or an aircraft the caller may not manage: `404` |
| Job[hours_checkbox] | string | no | Non-zero: `Job[hours_added]` is required (hours until the next one is due). Otherwise cleared |
| Job[hours_added] | number | no | Hours interval |
| Job[landings_checkbox] | string | no | Non-zero: `Job[landings_added]` is required. Otherwise cleared |
| Job[landings_added] | number | no | Landings interval |
| Job[expiration_checkbox] | string | no | Non-zero: `Job[expiration]` is required. Otherwise cleared |
| Job[expiration] | string | no | Date the release expires (any parseable date) |
| Job[hours_now] | number | no | Airframe hours the release is counted from. Default: the logbook reading at the job's start (`LogbookReading` in [View Job](#view-job)) |
| Job[landings_now] | number | no | Airframe landings the release is counted from. Same default |
| Job[release_reference] | string | no | Organisation approval or licence number of whoever released the aircraft. Only stored when the company has the technical log, and **required** there for a CAMO / Part-M operator |
| Job[close_work_orders] | 0 / 1 | no | `1` also marks every pending or open work order of the job as completed |

A job without a start date answers `400`.

#### Response

```json
{
  "result": true,
  "job": {
    "id": "2bcbbe23-3c06-498a-a3c0-1a427b9e05f3",
    "completed": 1,
    "hours_added": "50",
    "landings_added": "",
    "expiration": "",
    "hours_now": 4954.6,
    "landings_now": 8155
  },
  "message": null
}
```

On failure `result` is `false` and `message` holds the field errors (e.g. `{"release_reference": ["The release reference (organisation approval or licence number) is required."]}`).

---

## Duplicate Job

<mark style="color:green;">`POST`</mark> `/maintenance/jobs/duplicate.json`

Copy a job (`Job[id]` in the body) into a new, open job on the same aircraft: same name, dates and settings, without readings, intervals, expiration or signature. Its **pending** work orders are copied too. See [Access control](#access-control). Answers `{result, job, message}` like [Create](#create-job), with the new job's `id`.

---

## Job History

<mark style="color:blue;">`GET`</mark> `/maintenance/jobs/history/{id}.json`

Every recorded change of the job and of its work orders, newest first (up to 200). Another company's job answers `404`.

```json
[
  {
    "JobChange": {
      "id": "6507",
      "user_id": "123",
      "action": "SIGN",
      "model": "Job",
      "foreign_key": "325cc0ef-2d93-4b9a-b160-0448b3e3b772",
      "created": "1795550349",
      "user_name": "John Doe",
      "subject_name": null
    },
    "User": { "id": "123" }
  }
]
```

`action` is one of `ADD`, `EDIT`, `DELETE`, `START`, `FINISH`, `SIGN`, `INSPECT`; `model` is `Job` or `WorkOrder`. For a work order event `subject_name` is the work order's name. `created` is Unix time.

---

## Fleet Maintenance Status

<mark style="color:blue;">`GET`</mark> `/maintenance/jobs/forecast.json`

Every job of every non-deleted company aircraft, with where its interval stands today: overdue first, then by expiration, then by hours remaining. For the projected date of the next maintenance use [Next maintenance forecast](#next-maintenance-forecast).

```json
[
  {
    "id": "4487fc10-db4a-4428-ade4-7805895efe3b",
    "name": "50 hour maintenance",
    "n_id": "1",
    "aircraft_id": "45",
    "aircraft_reg": "EC-ABC",
    "completed": true,
    "start": 1638993600,
    "finish": 1639036800,
    "expiration": 1676456460,
    "hours_added": 50,
    "hours_now": 84.65,
    "landings_added": null,
    "landings_now": null,
    "current_hours": 101.78,
    "current_landings": 249,
    "due_hours": 134.65,
    "due_landings": null,
    "remaining_hours": 32.9,
    "remaining_landings": null,
    "overdue": true,
    "overdue_reasons": ["expiration"]
  }
]
```

Intervals are counted for completed jobs only: `due_hours` = `hours_now` + `hours_added` (likewise for landings), and `remaining_*` subtracts the aircraft's current logbook total. `overdue_reasons` lists `hours`, `landings` and/or `expiration`.

---

## Attach aircraft reports

<mark style="color:green;">`POST`</mark> `/maintenance/jobs/link_reports.json`

Attach one or more **existing** aircraft reports to an **existing** job, so a batch
of defects reported over several flights is cleared in a single intervention.

A report belongs to at most one job; attaching it to a second job moves it. Signing
the job's CRS closes every report attached to it, which is why the endpoint refuses
to touch a job that is already signed.

#### Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Job[id] | string | yes | Maintenance job UUID |
| Job[aircraft_report_ids][] | string[] | yes | Aircraft report UUIDs. `Job[aircraft_report_id]` (singular) and a comma separated string are also accepted |

Reports are accepted only when they belong to the **same aircraft** as the job.
Ones that do not are skipped rather than failing the whole call; the `linked` array
in the response says which were actually attached.

#### Response

```json
{
  "result": true,
  "linked": [
    "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "b2c3d4e5-f6a7-8901-bcde-f23456789012"
  ],
  "message": null
}
```

When no supplied report matches the job's aircraft, `result` is `false`, `linked` is
empty and `message` reads `"No matching aircraft report found for this aircraft"`.

#### Errors

| Status | Cause |
|--------|-------|
| 400 | `Job[id]` missing, no report ids supplied, or the job's CRS is already signed |
| 404 | Job not found in the company, or the user may not work on this aircraft |

---

## Detach an aircraft report

<mark style="color:green;">`POST`</mark> `/maintenance/jobs/unlink_report.json`

Detach a report from its maintenance job. The report keeps its own status and stays
open, so it can be grouped into a different job.

#### Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Job[aircraft_report_id] | string | yes | Aircraft report UUID |

#### Response

```json
{ "result": true }
```

#### Errors

| Status | Cause |
|--------|-------|
| 400 | Parameter missing, the report is not attached to any job, or the job's CRS is already signed |
| 404 | Report not found in the company, or the user may not work on this aircraft |

---

## Delete Job

<mark style="color:blue;">`GET`</mark> `/maintenance/jobs/delete/{id}.json`

Delete a maintenance job. The job is hidden from every list but kept on record. The aircraft reports it was clearing are released, so they can be attached to another job. See [Access control](#access-control). A job of another company, or of a retired aircraft, answers `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Job UUID |

#### Response

```json
{
  "result": {
    "Job": { "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890", "deleted": 1 }
  },
  "maintenance": {
    "Job": {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "name": "100h Inspection"
    },
    "Aircraft": {
      "id": "45",
      "registration": "EC-ABC"
    }
  }
}
```
