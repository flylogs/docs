---
audience: [developers]
plan: api
---

# Schedules

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

## My Bookings

<mark style="color:blue;">`GET`</mark> `/schedules.json`

The caller's own bookings (as PIC, SIC or supervisor), oldest first, plus the status definitions. Open to every user group. Same as `/schedules/index.json`.

Included: bookings ending in the last 48 hours or later that are `PENDING`, `SCHEDULED`, `DISPATCHED`, `DEPARTED` or `DELAYED`; `CANCELED` ones that ended in the last 24 hours; `LANDED` ones that ended in the last 12 hours.

#### Named Parameters

| Parameter | Description |
|-----------|-------------|
| limit | Maximum bookings returned (default `100`) |
| skip | A crew status (e.g. `REJECTED`): leaves out bookings where the PIC or SIC seat has it, and `DRAFT` bookings |

#### Response

```json
{
  "future": [
    {
      "Schedule": {
        "id": "8a1f3c2e-5b7d-4e9a-9c1f-2d3e4f5a6b7c",
        "status": "SCHEDULED",
        "title": "EC-ABC",
        "departure_airport": "LEMD",
        "landing_airport": "LEMD",
        "start": "1750000000",
        "end": "1750007200",
        "notes": "Circuit training",
        "aircraft_id": "45",
        "pic_id": "123",
        "sic_id": null,
        "supervisor_id": null,
        "flight_type_id": "1",
        "flight_id": null,
        "series_id": null,
        "pic_status": "ACCEPTED",
        "sic_status": "NONE",
        "notified": true,
        "user_status": "ACCEPTED"
      },
      "Pic": {
        "id": "123",
        "UserGroup": { "name": "Pilot" },
        "UserDetail": { "name": "John", "surname": "Doe" }
      },
      "Sic": { "id": null },
      "Supervisor": { "id": null },
      "Flight": { "status": null },
      "Aircraft": {
        "registration": "EC-ABC",
        "photo": "https://...",
        "AircraftModel": { "AircraftManufacturer": { "name": "Cessna" } }
      },
      "FlightType": { "name": "Training", "color": "#3498db" },
      "PicTrainingFlight": { "name": null, "tg": null, "crosscountry": null },
      "SicTrainingFlight": { "name": null, "tg": null, "crosscountry": null },
      "Upload": []
    }
  ],
  "canCreate": true,
  "status": {
    "SCHEDULED": { "color": "#1089e0", "class": "primary", "name": "Scheduled" },
    "CANCELED": { "color": "#f73c28", "class": "danger", "name": "Canceled" },
    "...": "..."
  },
  "crewstatus": {
    "ACCEPTED": { "color": "#30cf4d", "class": "text-success", "name": "Confirmed", "icon": "fa-check-circle" },
    "...": "..."
  }
}
```

`start` and `end` are unix timestamps. `title` is the booking's callsign (the aircraft registration when none was typed). `user_status` is the caller's own seat status (`NONE` when the caller is only the supervisor). `canCreate` says whether the caller may log flights. `status` and `crewstatus` are the same maps as [Status Legend](#status-legend).

Booking `status` values: `DRAFT` (not yet published to the crew), `PENDING` (student self-booking waiting for an instructor), `SCHEDULED`, `DISPATCHED`, `DEPARTED`, `DELAYED`, `LANDED`, `CANCELED`. Seat statuses (`pic_status`, `sic_status`): `NONE`, `PENDING`, `ACCEPTED`, `REJECTED`, `CANCELED`.

---

## Schedule Board Feed

<mark style="color:blue;">`GET`</mark> `/schedules/get.json?start={unix}&end={unix}[&base_id={uuid}]`

The bookings of the company that overlap `start`–`end`, shaped for the Schedule Manager calendar (one resource row per aircraft). `start` and `end` default to today; non-numeric values or `start >= end` return `400`. `base_id` (a base UUID) limits the board to that base's aircraft.

Who sees what:

* Callers who hold `Schedule.board.drafts` (a [company permission](company.md#company-permissions); to start with `user_group_id <= 135`, and 140, 145, 150 and 170 while **ALLOW FI SCHEDULE MANAGEMENT** is on) get every booking, `DRAFT` included, and all of it editable.
* Everyone else gets a read-only board without `DRAFT` bookings, except their own bookings and bookings on an aircraft they [manage](#aircraft-managers), which stay editable.
* When the company setting `schedule_allow_see_master` is off, callers above `user_group_id` 170 see only the self-bookable aircraft open to them and only the bookings they are crew on (plus every booking on an aircraft they manage).

#### Response

The body is an array of calendar events:

```json
[
  {
    "id": "8a1f3c2e-5b7d-4e9a-9c1f-2d3e4f5a6b7c",
    "title": "LMV210 · Traini<br />Jo.Doe<br /> - <br/>LEMD-LEMD",
    "callsign": "Traini",
    "description": "Training",
    "status": "SCHEDULED",
    "start": 1750000000000,
    "end": 1750007200000,
    "resourceId": "45",
    "user_id": "123",
    "flight_type_id": "1",
    "pic_id": "123",
    "sic_id": null,
    "supervisor_id": null,
    "pic_training_flight_id": null,
    "sic_training_flight_id": null,
    "departure_airport": "LEMD",
    "landing_airport": "LEMD",
    "series_id": null,
    "autopilot": false,
    "icon": "",
    "crosscountry": false,
    "className": ["event", "primary"],
    "borderColor": "#1089e0",
    "backgroundColor": "#1089e0"
  }
]
```

* `start` and `end` are in **milliseconds**.
* `title` is HTML for the bar: the booking's callsign when one was typed (not the registration), then the flight type cut to 6 characters, then crew initials with their seat status icons (for viewers up to `user_group_id` 170) and the route.
* `editable`, `resourceEditable`, `startEditable` and `durationEditable` are present and `false` on read-only bookings.
* `overlap: true` marks `CANCELED` and `DRAFT` bookings, which no longer hold the slot.
* `backgroundColor` follows the company setting `schedule_edit_colors` (`pilot`, `flighttype`, or by status).

---

## View Schedule

<mark style="color:blue;">`GET`</mark> `/schedules/view/{id}.json`

Retrieve full details for a single schedule record, including history.

Users with `user_group_id > 170` (Captain and below) may only view schedules they are involved in (creator, PIC, SIC, supervisor, or a [manager of the aircraft](#aircraft-managers)). Otherwise returns `403 Forbidden`. A booking of another company returns `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Schedule ID |

#### Response

The body is the booking itself (no wrapper key):

```json
{
  "Schedule": {
    "id": "8a1f3c2e-5b7d-4e9a-9c1f-2d3e4f5a6b7c",
    "status": "SCHEDULED",
    "title": "EC-ABC",
    "start": "1750000000",
    "end": "1750007200",
    "aircraft_id": "45",
    "pic_id": "123",
    "pic_status": "ACCEPTED",
    "series_id": null,
    "...": "..."
  },
  "ScheduleHistory": [
    {
      "id": "100",
      "schedule_id": "8a1f3c2e-5b7d-4e9a-9c1f-2d3e4f5a6b7c",
      "action": "CREATED",
      "text": null,
      "created": "1749900000",
      "User": { "id": "2960", "UserDetail": { "name": "Maria", "surname": "Garcia" } }
    }
  ],
  "Aircraft": { "id": "45", "company_id": "5eb8…", "registration": "EC-ABC", "photo": null, "AircraftModel": { "name": "C172" } },
  "FlightType": { "name": "Training", "color": "#3498db" },
  "Flight": { "id": null, "...": "..." },
  "Pic": { "id": "123", "email": "john@example.com", "UserDetail": { "name": "John", "surname": "Doe" } },
  "Sic": { "id": null },
  "Supervisor": { "id": null },
  "PicTrainingFlight": { "name": null, "tg": null, "crosscountry": null },
  "SicTrainingFlight": { "name": null, "tg": null, "crosscountry": null },
  "SeriesSiblings": []
}
```

Each history row also carries a `reason` (returned by [Booking History](#booking-history-managers)). Alongside the manual reasons (weather, maintenance, pilot, etc.), `NOT_FLOWN` marks a booking that the system auto-cancelled because it was scheduled but never dispatched or logged past the company's not-flown grace window. Its `user_id` is the PIC (attribution), so it counts against the PIC in the cancellation analytics.

`action` is one of `CREATED`, `ACCEPTED`, `REJECTED`, `CHANGE`, `NOTIFIED`, `PUBLISHED`, `CANCELED`, `DISPATCHED`, `LANDED` or `DELAYED`. `DELAYED` (since December 2026) marks a booking out of `DRAFT` whose start moved later with the same aircraft, PIC and SIC; see [Delay Schedule](#delay-schedule). The `status` map of `GET /manager/schedules/history/{id}.json` labels it: `"DELAYED": { "color": "#f59e0b", "class": "text-warning", "name": "Delayed" }`.

---

## Status Legend

<mark style="color:blue;">`GET`</mark> `/schedules/legend.json`

The colour, CSS class and label of every booking status and crew seat status. Open to every user group.

```json
{
  "statusList": {
    "DRAFT": { "color": "#ccc", "class": "default", "name": "Draft" },
    "PENDING": { "color": "#a855f7", "class": "warning", "name": "Pending" },
    "SCHEDULED": { "color": "#1089e0", "class": "primary", "name": "Scheduled" },
    "CONFIRMED": { "color": "#4CAF50", "class": "success", "name": "Confirmed" },
    "DELAYED": { "color": "#faa92f", "class": "warning", "name": "Delay" },
    "DEPARTED": { "color": "#9b32a8", "class": "success", "name": "Departed" },
    "LANDED": { "color": "#4CeF50", "class": "success", "name": "Landed" },
    "CANCELED": { "color": "#f73c28", "class": "danger", "name": "Canceled" },
    "DISPATCHED": { "color": "#5bdec2ff", "class": "info", "name": "Dispatched" }
  },
  "crewStatusList": {
    "NONE": { "color": "#333", "class": "text-default", "name": "", "icon": "" },
    "PENDING": { "color": "#faa92f", "class": "text-warning", "name": "Awaiting confirmation", "icon": "fa-question-circle" },
    "ACCEPTED": { "color": "#30cf4d", "class": "text-success", "name": "Confirmed", "icon": "fa-check-circle" },
    "REJECTED": { "color": "#f71d28", "class": "text-danger", "name": "Rejected", "icon": "fa-times-circle" },
    "CANCELED": { "color": "#f74c28", "class": "text-danger", "name": "Canceled", "icon": "fa-times" }
  }
}
```

`CONFIRMED` is a display state only (a `SCHEDULED` booking whose crew have all accepted); it is never stored.

---

## Accept or Reject a Booking

<mark style="color:green;">`POST`</mark> `/schedules/acknowledge.json`

The crew member's answer to a booking: accept or reject their seat.

#### Body Parameters (form-encoded)

| Parameter | Type | Description |
|-----------|------|-------------|
| schedule_id | string | Required. Booking id |
| action | string | Required. `1` / `true` to accept; `0` / `false` to reject |
| reason | string | Optional, on a rejection: `AIRCRAFT`, `MET`, `MAINT`, `ATC` or `OTHERS`. Without it the history row's reason is the seat (`PIC` / `SIC`); `ME` is treated as no reason |
| text | string | Optional free text, stored in the schedule history |

#### Who and what changes

* **Caller**: the booking's PIC or SIC, or a user in group 1, 100, 105 or 140. Anyone else, and other companies' bookings, get `404`.
* **Accept**: the caller's seat becomes `ACCEPTED` and an `ACCEPTED` history row is written.
* **Reject** (`action` `0`): the booking becomes `CANCELED`. When the caller is the PIC or SIC, their seat becomes `REJECTED`, a `REJECTED` history row is written and the other crew members get a message. A future booking's unconfirmed flight is cancelled with it. The crew are notified.

#### Response

```json
{ "result": { "Schedule": { "id": "8a1f…", "...": "..." } }, "id": "8a1f…", "action": "1" }
```

`result` is the saved booking, or `false` when the save failed. `action` echoes the posted value (`false` on a rejection).

---

## Accept All My Bookings

<mark style="color:green;">`POST`</mark> `/schedules/acceptall.json`

Accepts every future `SCHEDULED` booking where the caller's PIC or SIC seat is still `PENDING`, writing an `ACCEPTED` history row for each. Open to every user group; `GET` works too.

```json
{ "result": true, "message": "3 flights confirmed!" }
```

`message` is `No flights to confirm`, `Flight confirmed!` or `<n> flights confirmed!`.

---

## Dispatch Schedule

<mark style="color:blue;">`GET`</mark> `/schedules/flight/{scheduleId}.json`

Create a flight record from a schedule (dispatch function). Converts the schedule entry into an actual flight.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| scheduleId | string | Schedule ID to dispatch |

#### Passengers

Operators that are not a school or a club must send `pax`, the number of passengers (`0` is accepted). Without it the dispatch is refused:

```json
{ "result": false, "message": "Number of passengers (PAX) is required to dispatch this flight." }
```

#### Flight Risk Assessment (FRAT)

When the schedule's flight type has `require_frat` enabled (see [Flight types](flight-types.md); this replaced the company setting `schedule_dispatch_frat`) **and** the authenticated user is a crew member of the schedule (PIC, SIC or Supervisor), a completed FRAT is **mandatory**. In that case call this endpoint with <mark style="color:green;">`POST`</mark> and include the FRAT fields below; the dispatch is rejected (`result: false`) if they are missing. When the flight type does not require it, the schedule has no flight type, or the dispatcher is not crew, the `GET` form is sufficient.

Pass `manager_dispatch=1` when dispatching on behalf of the operation (this is what the manager schedule review page, `/manager/schedules/review`, sends). For users with `user_group_id` ≤ 150 (Chief Pilot, Flight Dispatcher and above, see [User groups](users.md#user-groups)) it skips the FRAT requirement even when the user is also crew on the schedule; for any other user the flag is ignored.

The FRAT result is stored per flight and per user (one row per crew member).

| Field | Type | Description |
|-------|------|-------------|
| frat_score | integer | Total weighted risk score |
| frat_band | string | Risk band: `LOW`, `MEDIUM` or `HIGH` |
| frat_data | string | JSON map of question id → chosen answer value |

> A `HIGH` band may only be dispatched by a Supervisor. Plans: Club, Premium, Unlimited.

#### MEL/CDL hard block

An **expired** MEL or CDL item on the schedule's aircraft is a hard block on dispatch —
unlike editing/creating a schedule (see [MEL and CDL warnings on save](#mel-and-cdl-warnings-on-save)
below), which only warns. The dispatch call returns `result: false` with a message naming
the ATA chapter and category:

```json
{
  "result": false,
  "message": "ATA 32 blocks dispatch — MEL Category C expired."
}
```

This is evaluated fresh on every dispatch attempt (open MEL/CDL items + current flight
count vs. the item's baseline), so a schedule that carried a warning yesterday can still
dispatch cleanly today if the item was rectified or extended in the meantime — and
conversely, a schedule that was fine at booking time can be blocked at dispatch time if an
item expired in between.

#### Grounded aircraft hard block

An aircraft with an open report marked **Grounded** (see
[Grounded aircraft](aircraft-reports.md#grounded-aircraft)) cannot be dispatched by anybody,
managers included, until maintenance releases it:

```json
{
  "result": false,
  "message": "TF-ABC is grounded (ATA 32 — Left brake soft) and cannot be dispatched until maintenance releases it back to service."
}
```

`GET /schedules/dispatch_check/{scheduleId}.json` returns the same sentence in
`grounded.message`, with the grounding reports in `grounded.reports`, before the dispatch
form is filled in (`grounded: null` when the aircraft is flyable).

#### Type rating hard block

When the aircraft requires a type rating (`Aircraft.require_type_rating`) and a crew seat is not covered at the moment of the flight (see [Type rating requirement](#type-rating-requirement)), dispatch is refused:

```json
{
  "result": false,
  "code": "TYPE_RATING_REQUIRED",
  "message": "This aircraft requires a class or type rating. No valid class or type rating for CESSNA 172 Skyhawk: Andrew Flyers (PIC). Enter an override reason to proceed anyway.",
  "type_rating": { "required": true, "ok": false, "uncovered": ["pic"], "can_override": true, "...": "..." }
}
```

A manager (`user_group_id <= 110`) dispatches anyway by posting `type_rating_override_reason` (text, up to 500 characters). An override already given on the booking for the same aircraft and crew also lets the dispatch through. Validity is judged at the later of now and the booking start, so a rating that lapsed after the booking was made blocks the dispatch.

`GET /schedules/dispatch_check/{scheduleId}.json` reports the same answer in `type_rating` before the dispatch form is filled in: `null` when nothing is required or the crew is covered, otherwise the payload above plus `message` when it would be refused.

---

## Create or Edit a Booking

<mark style="color:green;">`POST`</mark> `/schedules/edit.json`

Creates a booking, or edits one when `data[Schedule][id]` is sent. The same call serves manager bookings, self-bookings, repeats, copy-week and Auto Pilot. Who may edit which booking is described in [Schedule management scope](#schedule-management-scope-scheduleseditjson-schedulesdeletejson) and [Self-booking role behaviour](#self-booking-role-behaviour-scheduleseditjson).

#### Body Parameters (form-encoded)

| Parameter | Type | Description |
|-----------|------|-------------|
| data[Schedule][id] | string | Booking id, to edit. Omit to create |
| data[Schedule][start] | integer \| string | Required. Unix seconds (UTC), or a date-time string |
| data[Schedule][end] | integer \| string | Required. Unix seconds (UTC), or a date-time string |
| data[Schedule][day] | string | Optional `YYYY-MM-DD`. When sent, a non-numeric `start` / `end` is read as a time of that day |
| data[Schedule][aircraft_id] | integer | Required on create |
| data[Schedule][pic_id], [sic_id], [supervisor_id] | integer | Crew. Empty for none |
| data[Schedule][flight_type_id] | integer | Flight type |
| data[Schedule][title] | string | Callsign, up to 80 characters. Saved as the aircraft registration when empty |
| data[Schedule][departure_airport], [landing_airport] | string | ICAO codes |
| data[Schedule][notes] | string | Free text |
| data[Schedule][status] | string | `DRAFT` keeps the booking hidden from the crew until it is published; `SCHEDULED` publishes it; `CANCELED` cancels it. Self-bookings are always stored as `SCHEDULED` (or `PENDING` for a student without an instructor) |
| data[Schedule][pic_training_flight_id], [sic_training_flight_id] | string | Training mission of each seat. `training_flight_id` is accepted for a student self-booking |
| data[Schedule][self_schedule] | `1` | The caller is booking for themselves (see [Self-booking role behaviour](#self-booking-role-behaviour-scheduleseditjson)) |
| data[Schedule][send_notifications] | `1` | Emails the crew after the save (`SCHEDULED` bookings only) |
| data[Schedule][series_id] | uuid | See [Repeating series](#repeating-series-series_id) |
| data[Schedule][autopilot] | 1 | See [Auto Pilot bookings](#auto-pilot-bookings-autopilot) |
| data[Schedule][type_rating_override_reason] | string | See [Type rating requirement](#type-rating-requirement) |
| data[Schedule][docs_override_reason] | string | See *PIC documents override* below |
| data[Schedule][delay_reason], [delay_text] | string | See [Delay Schedule](#delay-schedule) |
| form_token | string | Token of the booking forms filled in the booking dialog (see *Booking forms* below) |

`user_id` (the creator) and `company_id` are always taken from the session; on an edit the creator is kept.

#### Refusals worth knowing

| Status | When |
|--------|------|
| `400` | `start` / `end` missing or unreadable, no aircraft, or self-booking limits: `Exceeding limit of maximum [n] slot reservations per day.`, `Minimum slot duration is [n] hours.`, `Maximum slot duration is [n] hours.` (company settings `schedule_self_max_slots_day`, `schedule_self_min_slot_time`, `schedule_self_max_slot_time`; cancelled and draft bookings do not count towards the daily limit) |
| `400` | The booking is `DISPATCHED`, its flight is awaiting authorization, and the crew or aircraft changes: `This flight is awaiting authorization. Withdraw the request first to change it.` |
| `403` | The time frame is taken: another booking, a `PENDING` booking awaiting an instructor (add it to the [watchlist](#watch-a-slot) instead), a maintenance job, an expired CRS, a [grounded aircraft](#grounded-aircraft-on-save), an uncovered [type rating](#type-rating-requirement), unconfirmed crew availability (with `schedule_require_availability`), or a PIC who fails [currency](currency-items.md#blocking) when the company blocks it |
| `403` | A student's mission is not bookable under the company's training booking rules (*Settings > Trainings > Booking*): `You can only book the next mission of your training.` or `Complete these lessons before booking <mission>: <lessons>` |

#### Booking forms

When the company has mandatory custom forms for bookings, a **new** booking that the caller makes for themselves (self-booking, or the caller in a crew seat) must have those forms filled first, against the `form_token` of the booking dialog. Otherwise nothing is saved and the answer is:

```json
{ "result": false, "code": "FORM_REQUIRED", "message": "Complete the form \"Pre-booking briefing\" before booking this flight.", "forms": [ { "id": "…", "name": "Pre-booking briefing", "...": "..." } ] }
```

Bookings made by staff for other people, Auto Pilot and copy-week are not asked.

#### PIC documents override

With the company settings `require_pic_docs` and `block_pic_without_docs`, NEO's schedule editor refuses a PIC whose required certificates for the flight type are not valid on the flight date. A manager (`user_group_id <= 110`) may save the booking anyway by posting `data[Schedule][docs_override_reason]` (up to 500 characters). The reason, the author and the PIC are stored with the booking and returned as `docs_override` by `GET /flight_types/compliance/{id}.json`. Dispatch and flight logging still refuse the PIC on the day. A reason from any other user, or without a PIC and aircraft, is ignored.

#### Response

```json
{
  "result": true,
  "edit": { "Schedule": { "id": "8a1f…", "status": "SCHEDULED", "...": "..." } },
  "messages": null,
  "timezone": null,
  "event": false,
  "notify": 2,
  "melWarnings": [],
  "groundedWarnings": []
}
```

`edit` is the saved booking; `event` the booking before the save (`false` on create). `notify` is the number of emails sent (`null` without `send_notifications`). `messages` holds validation errors when `result` is `false`. See [MEL and CDL warnings on save](#mel-and-cdl-warnings-on-save) and [Grounded aircraft on save](#grounded-aircraft-on-save).

---

## Delete a Booking

<mark style="color:green;">`POST`</mark> `/schedules/delete.json`

Deletes a booking. `POST` only.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Required. Booking id |
| notify | `1` | Optional. Tells the crew the booking was cancelled (not for `DRAFT` bookings) |

* Schedule managers (see [Schedule management scope](#schedule-management-scope-scheduleseditjson-schedulesdeletejson)) may delete any booking of the company. Everyone else only bookings they created, not within 12 hours of the start (`403`), and not once another PIC has accepted it (`403`). Unknown ids return `404`.
* Pilots watching the slot are told it is free when the booking was `SCHEDULED`, `PENDING` or `DISPATCHED`.

```json
{ "result": true, "message": "The booking has been deleted.", "event": { "Schedule": { "...": "..." } }, "delete": true }
```

`event` is the deleted booking; `delete` repeats `result` for older clients.

---

## Cancel Schedule

<mark style="color:green;">`POST`</mark> `/schedules/cancel.json`

Crew-facing cancellation. A booking never has to be dispatched to be cancelled.

#### Body Parameters (form-encoded)

| Parameter | Type | Description |
|-----------|------|-------------|
| schedule_id | string | Booking to cancel (`id` is accepted too) |
| reason | string | `AIRCRAFT`, `MET`, `MAINT`, `ATC`, `ME` (stored as `OTHERS`) or `OTHERS` |
| text | string | Optional free text, stored in the schedule history |

#### Who and when

* **Caller**: the booking's creator (`user_id`), PIC, SIC or supervisor. Anyone else gets `403 You are not authorized to cancel this booking`. Cross-company or unknown ids return `404`.
* **Status**: `SCHEDULED`, `PENDING` and `DISPATCHED` bookings are accepted. Any other status returns `404 Event not found`.
* **Notice window** (`schedule_flight_cancellation_min_time`, hours): inside the window, `ME` / `OTHERS` / an empty reason return `403`. `AIRCRAFT`, `MET`, `MAINT` and `ATC` are accepted at any time, including after `start`. The value `999` (*Disabled*) refuses every reason with `403`.
* **Dispatched booking**: its flight is cancelled with it (`Flight.status = CANCELED`), mission authorizations are restored, and a `FlightChange` row with `action = cancel` records the reason. If the flight has already been logged (`LANDED`), the call returns `400 This flight has already been logged; cancel it from the flight instead.` and nothing changes.

On success the booking becomes `CANCELED`, a `ScheduleHistory` row is written, the crew are notified and watchlisted pilots are told the slot is free.

#### Response

```json
{ "result": true, "notification": 2 }
```

`/manager/schedules/cancel/{id}.json` follows the same status and dispatched-flight rules, without the notice window. It is for callers who hold `Schedule.review.manage` (a [company permission](company.md#company-permissions); to start with `user_group_id <= 140`; Flight Dispatchers and Chief Pilots, 145 and 150, are always admitted). Anyone else gets `403` before the booking is read.

---

## Edit Cancellation Reason

<mark style="color:green;">`POST`</mark> `/manager/schedules/cancellation_reason/{id}.json`

Gives or corrects the reason and comment of a booking that is **already cancelled**. Nothing else about the booking changes.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Booking id. Must be `CANCELED`; the call edits its latest `CANCELED` history row |

#### Body Parameters (form-encoded)

| Parameter | Type | Description |
|-----------|------|-------------|
| reason | string | Required. `AIRCRAFT`, `MET`, `MAINT`, `ATC`, `ME` (stored as `OTHERS`) or `OTHERS`. Anything else (`NOT_FLOWN`, `PIC`, `DUPLICATE`, empty) returns `400` |
| text | string | Optional comment, trimmed, up to 2,000 characters. Replaces the previous comment (send it again to keep it) |
| history_id | integer | Optional. Edit this `CANCELED` history row instead of the latest one (the row ids of `listOfCancellations` in `/manager/schedules/cancellations.json`). When given, the `{id}` in the path is ignored and the booking need not still be `CANCELED` |

#### Who and what changes

* **Caller**: the same as `/manager/schedules/cancel`: callers who hold `Schedule.review.manage` (to start with `user_group_id <= 140`; 145 and 150 are always admitted). Anyone else gets `403`, checked before the method and the body. Flight Instructors, Theory Knowledge Instructors, pilots and students are always denied (`403`). Other companies' bookings and history rows return `404`.
* **Method**: `POST` only (`405` otherwise).
* The history row keeps its `user_id` and `created`, so the cancellation statistics still count it in the same month and against the same person. Its `inferred_reason` / `inferred_confidence` are cleared; `OTHERS` rows are read again by the hourly job.
* The booking itself is not modified and nobody is notified.
* A new `CHANGE` history row by the caller records the edit, e.g. `Cancellation reason updated: Meteorology (was: Not flown)`, followed by the previous comment when it changed.
* A cancelled booking with no `CANCELED` history row (older records) gets one, credited to the caller and dated with the booking's last modification time.
* Sending the same reason and comment again is a no-op that still returns `result: true`.

#### Response

```json
{ "result": true }
```

---

## Delay Schedule

<mark style="color:green;">`POST`</mark> `/schedules/edit.json`

There is no separate delay endpoint. A delay is an edit of the booking's `start` and `end`, the same call the Schedule Manager makes when a block is dragged. NEO's Schedule Review page sends it from **Delay flight**.

#### Body Parameters (form-encoded)

| Parameter | Type | Description |
|-----------|------|-------------|
| data[Schedule][id] | string | Booking id |
| data[Schedule][start] | integer | New start, unix seconds (UTC) |
| data[Schedule][end] | integer | New end, unix seconds (UTC) |
| data[Schedule][delay_reason] | string | Optional. `AIRCRAFT`, `MET`, `PIC`, `SIC`, `MAINT`, `ATC` or `OTHERS`, stored as the history row's `reason`. Any other value is ignored |
| data[Schedule][delay_text] | string | Optional note, at most 500 characters, appended to the history row's `text` |
| data[Schedule][send_notifications] | `1` | Optional. Emails the crew; only for a `SCHEDULED` booking |

#### What is logged

The history row is written after the save, comparing the stored booking with the saved one:

* **`DELAYED`**: the booking was not `DRAFT` before or after the save, `start` moved later, and `aircraft_id`, `pic_id` and `sic_id` did not change. `text` reads `FLIGHT DELAYED by 45m from 2026-12-01 07:00-2026-12-01 08:30 to 2026-12-01 07:45-2026-12-01 09:15`, in the company timezone, followed by ` - <delay_text>` when a note was sent.
* **`CHANGE`**: any other change of `start` or `end` (an earlier start, an end-only resize, or a move together with an aircraft or crew change), with `text` `DATE-TIME CHANGED from … to …`. `delay_reason` and `delay_text` are ignored.

The booking keeps its status: a `DISPATCHED` booking stays `DISPATCHED` and linked to its flight when only the times change. Who may edit the booking and the overlap checks are the same as for any edit; see [Schedule management scope](#schedule-management-scope-scheduleseditjson-schedulesdeletejson).

#### Response

The usual `/schedules/edit.json` response: `result`, `edit` (the saved booking), `messages`, `timezone`, `event` (the booking before the save), `notify`, `melWarnings` and `groundedWarnings`.

---

## FRAT Prefill

<mark style="color:blue;">`GET`</mark> `/schedules/frat_prefill/{scheduleId}.json`

Returns objective signals computed from the **authenticated user's** own flight history, used to pre-answer the data-backed FRAT questions. Scoped to the caller and their company.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| scheduleId | string | Schedule ID the assessment is for |

#### Response

| Field | Type | Description |
|-------|------|-------------|
| hours_90 | number | Block hours flown (as PIC or SIC) in the last 90 days |
| model_hours | number | Block hours on this schedule's aircraft model in the last 12 months |
| model_known | boolean | Whether the schedule's aircraft has a known model |
| night_hours | number | Night flight hours in the last 12 months |
| departure_flown | boolean \| null | Whether the user has flown to/from the departure airport before (`null` if unknown) |
| landing_flown | boolean \| null | Whether the user has flown to/from the destination airport before (`null` if unknown) |

---

## Availability

Each person keeps their own availability: `AVAILABLE`, `UNAVAILABLE` and `MAYBE` periods, or one `ALWAYS` record ("always available", valid for one year from when it is set). Open to every user group for their own records.

| Type | Description |
|------|-------------|
| `AVAILABLE` | Available for scheduling |
| `UNAVAILABLE` | Not available |
| `MAYBE` | May be available. Never used to auto-assign an instructor |
| `ALWAYS` | Always available, from now until one year later |

### Availability Notes

<mark style="color:blue;">`GET`</mark> <mark style="color:green;">`POST`</mark> `/schedules/availability.json`

Reads the caller's free-text scheduling notes and whether an `ALWAYS` record is active. `POST` `schedule_notes` to replace the notes first.

```json
{ "user": { "UserDetail": { "id": "123", "schedule_notes": "No flights on Tuesday mornings" } }, "always": false }
```

### Get Availability

<mark style="color:blue;">`GET`</mark> `/schedules/get_availability[/{userId}].json?start={date}&end={date}`

Availability records of a person overlapping the range (widened by one day each side), plus any `ALWAYS` record. Without `{userId}`, the caller's own. Another user of your company may be read by `user_group_id <= 170` and Auditors (`250`); others get `403`, and a user outside your company `404`.

#### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start | string \| integer | Yes | `YYYY-MM-DD` (or any date string) or unix seconds |
| end | string \| integer | Yes | Same format. Missing or unreadable values return `400` |

#### Response

The body is an array:

```json
[
  {
    "id": "500",
    "title": "Available",
    "color": "#b3f542",
    "type": "AVAILABLE",
    "start": 1710489600000,
    "end": 1710518400000
  }
]
```

`start` and `end` are in **milliseconds**. The `ALWAYS` record has `id` `always`. `color` is grey for past records, red for `UNAVAILABLE`, orange for `MAYBE`, green otherwise.

### Add Availability

<mark style="color:green;">`POST`</mark> `/schedules/add_availability.json`

Adds a record for the caller.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| start | integer | Yes | Unix seconds |
| end | integer | Yes | Unix seconds |
| type | string | No | `AVAILABLE` (default), `UNAVAILABLE`, `MAYBE` or `ALWAYS` |

* `ALWAYS` replaces every current and future record of the caller and runs from now to one year later, whatever `start` / `end` say.
* Overlapping records of the same type are merged; overlapping records of another type are cut back or removed.
* A record entirely in the past returns `400`.
* When an instructor adds `AVAILABLE` or `ALWAYS`, matching `PENDING` student bookings are assigned to them; `assignedPending` counts them.

```json
{ "result": true, "errors": [], "assignedPending": 0 }
```

### Edit Availability

<mark style="color:green;">`POST`</mark> `/schedules/edit_availability.json`

Changes one of the caller's records. Same fields as Add, plus `id` (required). An unknown `type` keeps the record's type. Past records cannot be edited (`400`). The response adds `oldOverlapping`, the records that were cut back or removed.

### Delete Availability

<mark style="color:blue;">`GET`</mark> `/schedules/delete_availability/{id}.json`

Deletes one of the caller's current records (`400` when it is not found or already over).

### Delete All Availability

<mark style="color:blue;">`GET`</mark> `/schedules/delete_availability/all.json`

Deletes all the caller's current and future records.

### Delete "Always Available"

<mark style="color:blue;">`GET`</mark> `/schedules/delete_availability/always.json`

Removes the caller's `ALWAYS` record.

All three answer `{ "result": true }`.

### Available Pilots

<mark style="color:green;">`POST`</mark> `/schedules/available_pilots.json`

Sorts the company's active pilots by availability for a time frame, for the crew pickers of the booking form. Callers above `user_group_id` 170 only get pilots of group 170 and below.

| Parameter | Type | Description |
|-----------|------|-------------|
| start, end | integer \| string | Required. Unix seconds or date strings |
| excluded | string \| string[] | Booking id(s) to ignore when looking for conflicts (the booking being edited) |
| groups | integer[] | Only these `user_group_id` values |
| details | any | When present, users come back as `id → "Name Surname"` instead of `id → id` |
| aircraft_id | integer | Adds `noTypeRating` (see [Type rating requirement](#type-rating-requirement)) and `wrongCategory` (see [Aircraft category requirement](#aircraft-category-requirement)) |
| unrecorded | `1` | See [Confirmed-availability gate](#confirmed-availability-gate-on-crew-assignment) |

```json
{
  "availableUsers": { "123": "John Doe" },
  "maybeUsers": {},
  "unavailableUsers": { "130": "130" },
  "busyUsers": { "124": "124" },
  "invalidUsers": { "140": { "name": "Ann Lee", "reason": "invalid certificates: medical" } },
  "scheduledTeachers": [],
  "excluded": [],
  "noTypeRating": [],
  "wrongCategory": [],
  "unrecordedUsers": []
}
```

* `availableUsers`: an `AVAILABLE` or `ALWAYS` record covers the whole slot, or the base roster has them on `DUTY` / `STANDBY`. `maybeUsers`: a `MAYBE` record covers it.
* `busyUsers`: already on another booking (any status but `CANCELED` / `LANDED`, seat not rejected) or `UNAVAILABLE`; they are removed from the other lists. `unavailableUsers` lists the `UNAVAILABLE` ones.
* `invalidUsers`: removed because their certificates are not valid at `start` (only when the company setting `require_pic_docs` is on). Without `details` the value is the reason text.
* `scheduledTeachers`: instructors teaching a ground class at that time.

### Crew Availabilities (managers)

<mark style="color:green;">`POST`</mark> `/manager/schedules/availabilities.json`

Every active pilot with their availability records in a range, their scheduling notes and their last flight. For callers who hold `Schedule.review.view` (a [company permission](company.md#company-permissions); to start with `user_group_id <= 150`). Anyone else gets `403`.

| Parameter | Type | Description |
|-----------|------|-------------|
| start, end | integer | Unix seconds. Without them, `users` is the pilot picker: `{ "<group name>": { "<id>": "Name Surname" } }` |
| pilot | integer | Optional: one pilot |

```json
{
  "users": [
    {
      "User": { "id": "123" },
      "ScheduleAvailability": [ { "id": "500", "type": "AVAILABLE", "start": "1750000000", "end": "1750028800", "...": "..." } ],
      "UserDetail": { "name": "John", "surname": "Doe", "schedule_notes": null },
      "MyFlight": [ { "date": "2026-11-28", "aircraft_id": "45", "FlightType": { "name": "Training", "color": "#3498db" }, "Aircraft": { "registration": "EC-ABC" } } ]
    }
  ],
  "params": { "start": "1750000000", "end": "1750604800" }
}
```

### Availability Report (PDF)

<mark style="color:blue;">`GET`</mark> `/manager/schedules/download_availability/{userId}/{from}/{to}`

A PDF of one active pilot's `AVAILABLE` and `ALWAYS` records between two unix timestamps. Not JSON. Open to `user_group_id <= 150` and Mechanics (`300`).

---

## Calendar Events

<mark style="color:blue;">`GET`</mark> `/events/calendar.json`

Retrieve calendar events (schedules, classes, exams) within a date range.

#### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start | string | Yes | Start date |
| end | string | Yes | End date |
| timeZone | string | Yes | IANA timezone name |

#### Response

```json
[
  {
    "id": "789",
    "title": "Training Flight - EC-ABC",
    "details": "Circuit training with John Doe",
    "start": 1710489600,
    "end": 1710496800,
    "eventType": "schedule",
    "color": "#3498db",
    "resourceId": "45",
    "location": "LEMD",
    "url": "/schedules/view/789",
    "status": "confirmed",
    "modified": 1710460800
  }
]
```

---

## Events Index

<mark style="color:blue;">`GET`</mark> `/events/index.json`

Retrieve events for the dashboard view.

#### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start | string | Yes | Start date |
| end | string | Yes | End date |

---

## Event Reason Totals

<mark style="color:blue;">`GET`</mark> `/schedules/reports_event_reasons/{action}/{year}/{month}.json`

Aggregate counts of `ScheduleHistory.reason` for a given action within a month, scoped to the authenticated user's company.

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| action | string | Yes | History action, e.g. `CANCELED`, `REJECTED`, `ACCEPTED` |
| year | int | Yes | Year |
| month | int | Yes | Month (1-12) |

#### Response

```json
{
  "totals": [
    { "name": "weather", "color": "#1f77b4", "total": "12" },
    { "name": "maintenance", "color": "#d62728", "total": "3" }
  ]
}
```

Rows with `null` reason are omitted. `totals` is always a zero-indexed JSON array.

**`?inferred=1`** — splits `OTHERS` ("Other reasons") by what each row's free text says. An hourly job reads that text and stores `ScheduleHistory.inferred_reason` / `inferred_confidence`; the reason the person chose is never changed. Rows read with confidence ≥ 0.6 come back as extra entries with `"inferred": true` and a `name` from `MET`, `MAINT`, `AIRCRAFT`, `ATC`, `PERSONAL`, `INSTRUCTOR`, `ADMIN` (the last three exist only as inferences), and the `OTHERS` total is reduced by the same amount. Without the parameter the totals are exactly as before. `inferred_reason` and `inferred_confidence` also appear on each row of `/manager/schedules/cancellations.json`. For `action = CANCELED`, the `NOT_FLOWN` ("Not flown") reason appears for bookings the system auto-cancelled as no-shows, attributed to the PIC.

---

## Find Slots

<mark style="color:green;">`POST`</mark> `/schedules/find_slot.json`

Finds bookable slots for a date and aircraft. The `pic` parameter is optional — when omitted (student self-bookings) pilot availability is not checked and only the aircraft, maintenance, CRS expiry and the requesting user's own schedule are considered.

Each result carries an `available` marker:

* `available: true` — the slot is fully free and can be booked directly.
* `available: false` — the slot is blocked **only** by a `PENDING` booking (a student booking still waiting for a Flight Instructor). The PENDING record may be auto-canceled later, so the slot is still returned: the frontend shows it in yellow and offers to add it to the watchlist. Slots blocked by a confirmed booking, maintenance, an expired CRS or the user's own schedule are not returned at all.

Any booking on the aircraft blocks the slot, `DRAFT` included: a draft is not published to the crew yet, but the slot is planned, so self-booking treats it as booked. Only cancelled records (`status = CANCELED`, whether cancelled manually or auto-cancelled as `NOT_FLOWN`) are excluded from the search, so their time frame is offered again for new bookings. The same rule applies when a self-booking is saved through `/schedules/edit.json` (a draft overlapping it returns `403` "This aircraft is already scheduled on that time frame.") and in `/schedules/watchlist_add.json`. Bookings made by schedule managers can still overlap a `DRAFT`.

Slots are generated inside the operating-hours windows configured for the **aircraft's base** on that date (see [company operating hours](company.md#operating-hours)). A day may hold several windows, and slots are generated per window, so no slot ever spans the closed stretch between two of them. When the base keeps no hours on the requested date the response carries `closed: true` with an empty `results` array — that is "the field is shut that day", which is a different answer from an open day whose slots are all taken.

#### Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| date | string | Yes | Day to search (`YYYY-MM-DD`) |
| aircraft | int | Yes | Aircraft id |
| pic | int | No | Pilot id — when omitted, availability is not checked |

#### Response

```json
{
  "results": [
    { "start": 1750000000, "end": 1750003600, "available": true },
    { "start": 1750003600, "end": 1750007200, "available": false }
  ],
  "futureAvailabilities": null,
  "closed": false,
  "melBlocked": false
}
```

`closed` is `true` when the aircraft's base has no operating hours on the requested date; `results` is then always empty.

`melBlocked` is `true` when the aircraft has an **expired** MEL/CDL item. It never removes
or filters `results` — an expired item does not block *scheduling*, only *dispatch* (see
[Dispatch Schedule](#dispatch-schedule)) — it is only a flag the frontend can use to warn the
person booking the slot ahead of time.

`grounded` is `null` unless the aircraft is [grounded](aircraft-reports.md#grounded-aircraft),
in which case it is `{ "blocked": bool, "reports": [ ... ] }`. For `user_group_id` 1, 100,
105, 110, 150, 300 and the aircraft's managers `blocked` is `false` and the slots are
returned as usual, so the booking can be planned for after the repair. For everybody else
`blocked` is `true` and `results` is empty — the same people `/schedules/edit.json` refuses.

`typeRatingBlocked` is `true`, with an empty `results`, when `pic` is sent, the aircraft requires a type rating and that pilot is not covered on the requested date (see [Type rating requirement](#type-rating-requirement)). Optional body parameters `sic` and `supervisor` let a TRI or TRE on board cover a student. Without `pic` nothing is checked here.

`categoryBlocked` holds the refusal text, with an empty `results`, when the PIC's licences and ratings are all for another aircraft category than the aircraft and nobody sent as `sic` / `supervisor` covers them (see [Aircraft category requirement](#aircraft-category-requirement)). Without `pic` the requester is taken as PIC, unless they are a student (`user_group_id > 190`), who flies with an auto-assigned FI.

---

## Available Flight Instructor (student self-booking)

<mark style="color:green;">`POST`</mark> `/schedules/available_fi.json`

Returns the Flight Instructor the system would auto-assign as PIC for a student self-booking, or `null` when none is available (the booking would then be stored with the `PENDING` status).

Selection rules: the FI must have `user_group_id <= 170` (Flight Instructor and above), `pilot = true`, `active = true`; an availability record of type `AVAILABLE` or `ALWAYS` (never `MAYBE`/`UNAVAILABLE`) covering the full time frame; no conflicting schedule or onsite class; the aircraft within their aircraft attributions (empty list = all aircraft); and the flight type within their flight type attributions (empty list = all flight types). The student's assigned FI (training supervisor) has priority over other available FIs.

#### Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start | int | Yes | Slot start (unix timestamp) |
| end | int | Yes | Slot end (unix timestamp) |
| aircraft | int | Yes | Aircraft id |
| flight_type | string | No | Flight type id |

#### Response

```json
{ "fi": { "id": "456", "name": "Jane Smith" } }
```

`fi` is `null` when no instructor is available.

---

## Auto Pilot criteria

<mark style="color:blue;">`GET`</mark> <mark style="color:green;">`POST`</mark> `/manager/schedules/autopilot_settings.json`

Reads or replaces the company's [Auto Pilot](../schedules/auto-pilot.md) criteria. Only callers who hold `Schedule.publish` (a [company permission](company.md#company-permissions); to start with `user_group_id <= 140`) may call it (`403` `Not authorized` otherwise).

#### Body Parameters (POST)

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| settings | string | Yes | JSON document `{"types": {"<flight_type_id>": rule}, "general": general, "excludedCrew": [user_id], "courses": {"<training_id>": {"weekTarget": n}}}`. Replaces the stored document. |

Each `rule` may contain any of:

| Key | Type | Description |
|-----|------|-------------|
| include | bool | Auto Pilot may book this flight type. Default: `false` for exam and ground types, `true` otherwise. |
| picDay, picWeek, sicDay, sicWeek | int 0–99 or null | Most flights of this type one person may sit in that seat per day / ISO week. `null` = no limit (default). |
| supervise | bool | Solo flights of this type are booked with a supervising instructor. Default `false`. |
| superviseMax | int 1–99 | Overlapping solo flights one supervisor may cover. Default `3`. |
| anyFi | bool | Everyone in the Flight Instructor group may teach the flight type, not only those with 3 lessons of it in the last 12 months. Default `false`. |

`general` (optional) holds the run-wide rules:

| Key | Type | Description |
|-----|------|-------------|
| studentDay, studentWeek | int 0–99 or null | Most lessons per student per day / ISO week across all types. Defaults `1` / `3`. |
| instructorDay, instructorWeek | int 0–99 or null | Most lessons per instructor per day / ISO week. Defaults `4` / no limit. |
| bookChecks, bookExams | bool | Auto Pilot may book progress checks / exams itself. Default `false`. |
| onlyPublished | bool | Book crew only inside the availability they published (or base-roster DUTY / STANDBY), even with the company's `schedule_require_availability` off. Absent = `true` (NEO's default). |
| turnaroundMin | int 0–240 | Minutes kept free on an aircraft between two flights. Default `15`. |
| nightUntil | int 0–1440 or null | Minutes after midnight that night lessons may run to past closing time. `null` (default) keeps them in the opening hours. |
| soloEndorsement | string ≤ 60 or null | Text a student's valid solo-endorsement certificate name contains; a solo needs one. `null` (default) = not checked. |

`courses` (optional) sets, per course (`trainings.id` of an active course with flight lessons of the company), `weekTarget` 1–14: lessons per student a week. It replaces `studentWeek` for that course's students. Other course ids are dropped.

`excludedCrew` (optional) lists the user ids Auto Pilot must never book as instructor or supervisor (see [Auto Pilot crew](#auto-pilot-crew)).

Rules for flight types of another company, ids of users of another company, unknown keys and out-of-range values are dropped. A body that is not a settings document answers `400`. Before the `schedule_autopilot` column exists, `GET` answers empty settings and `POST` answers `409`.

#### Response

```json
{ "result": true, "settings": { "types": { "368": { "picDay": 3 }, "552": { "include": false } } } }
```

`GET` answers `{ "settings": { "types": { … } }, "courses": [{ "id", "name" }] }`: `courses` lists the company's active courses with flight lessons, for the `courses` targets. A stored `needs` key (aircraft equipment, removed) is dropped on save.

---

## Auto Pilot crew

<mark style="color:blue;">`GET`</mark> `/manager/schedules/autopilot_crew.json`

Who [Auto Pilot](../schedules/auto-pilot.md#instructors-and-supervisors) may put in an instructor or supervisor seat, learned from the company's bookings of the last 12 months. Only bookings with status `PENDING`, `SCHEDULED`, `DISPATCHED`, `DEPARTED`, `DELAYED` or `LANDED` that started before now count; drafts, cancellations and future bookings do not. Only callers who hold `Schedule.publish` (to start with `user_group_id <= 140`) may call it (`403` `Not authorized` otherwise). Every list covers the caller's company only, and only active pilots.

A flight type's seats decide what a booking counts as. A seat that logs `exa` makes the booking an exam given by whoever sits there. Otherwise the seat that logs instruction given (`fi`, `cri`, `iri`, `fifi`, `sfi`, `tri`), or the seat beside one that logs `dual`, is the instructor's.

Only users with `user_group_id <= 170` (managers and the Flight Instructor group) are ever listed as instructors, fallback or supervisors. A student, pilot, captain or Theory Knowledge Instructor who sat in an instructor seat is counted in `people` with role `other`.

#### Response

| Field | Description |
|-------|-------------|
| crew.instructors | `flight_type_id → [user_id]`: who taught at least 3 lessons of that flight type. |
| crew.aircraft | `user_id → [aircraft_id]`: the aircraft each of those instructors taught on. |
| crew.fallback | Instructors plus the Flight Instructor group (170): who may teach a flight type nobody has taught yet. |
| crew.supervisors | Who may supervise a solo: the fallback list plus anyone who supervised at least 3 solos. |
| crew.examiners | Who gave more exams than lessons. Never in any other list. |
| crew.excluded | The `excludedCrew` of the [Auto Pilot criteria](#auto-pilot-criteria). Never in any other list. |
| crew.people | `user_id → {name, group, lessons, exams, supervised, role}`. `role` is `instructor`, `fi`, `examiner`, `excluded` or `other`. |
| since, until | The window counted, Unix seconds. |

```json
{
  "crew": {
    "instructors": { "368": ["245", "261"], "524": ["245"] },
    "aircraft": { "245": ["8", "47"], "261": ["8"] },
    "fallback": ["245", "261", "700"],
    "supervisors": ["245", "261", "700"],
    "examiners": ["1033"],
    "excluded": [],
    "people": {
      "245": { "name": "Ana Ruiz", "group": 105, "lessons": 270, "exams": 45, "supervised": 2, "role": "instructor" },
      "1033": { "name": "Luis Prieto", "group": 170, "lessons": 2, "exams": 21, "supervised": 0, "role": "examiner" }
    }
  },
  "since": 1733184000,
  "until": 1764720000
}
```

---

## Auto Pilot mission kinds

<mark style="color:green;">`POST`</mark> `/manager/schedules/autopilot_mission_kinds.json`

What each syllabus mission is, as Auto Pilot reads it: `LESSON`, `CHECK` (progress / stage / pre-solo check), `EXAM` (skill test, check ride) or `GROUND` (not flown). Only callers who hold `Schedule.publish` (to start with `user_group_id <= 140`) may call it (`403` `Not authorized` otherwise).

A mission is classified once, by Flylogs AI from its name, course and flight type, with a keyword rule when the AI is unsure. The result is stored on the mission and cleared when the mission is renamed. If the AI cannot be reached, the keyword answer is returned but not stored.

#### Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| ids[] | string[] | Yes | `training_flights` ids, at most 400 per call. Ids of another company's courses are ignored. |

#### Response

```json
{ "kinds": { "3f0c…": "LESSON", "9a12…": "CHECK" } }
```

---

## Auto Pilot availability snapshot

<mark style="color:green;">`POST`</mark> `/manager/schedules/autopilot_snapshot.json`

Everything Auto Pilot needs to decide crew availability over a whole planning range, in one request. It returns the facts [Available Pilots](#available-pilots) reads, so a client can apply the same rules to any time window inside the range without one request per window. Only callers who hold `Schedule.publish` (to start with `user_group_id <= 140`) may call it (`403` `Not authorized` otherwise). Every list covers the caller's company only.

#### Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start | int | Yes | Range start, Unix seconds. |
| end | int | Yes | Range end, Unix seconds. At most 70 days after `start`, else `400`. |

#### Response

| Field | Description |
|-------|-------------|
| pilots | Active pilots of the company, `user_id → name`. |
| availability | `[user_id, type, start, end]` availability rows (`ALWAYS`, `AVAILABLE`, `MAYBE`, `UNAVAILABLE`) that overlap the range. |
| base | `[pilot_id, type, start, end]` base-schedule rows (`DUTY`, `STANDBY`, `OFF`, `REST`) that overlap the range. |
| crew | `[start, end, pic_id, sic_id, supervisor_id]` bookings that make their crew busy: status `DRAFT`, `PENDING`, `SCHEDULED`, `DISPATCHED`, `DEPARTED` or `DELAYED`, not rejected by the crew. |
| classes | `[start, end, teacher_id, [student ids]]` class sittings that are not cancelled. The students are the session roster (group invitations expanded), without students who are excused or announced their absence. A sitting with no length of its own lasts as long as its lesson or exam, else 2 hours, and never less than 1 hour. |
| invalid | `user_id → [[from, to], …]`: when the pilot's certificates are not valid. Only filled when the company requires pilot documents. |
| instructorInvalid | `user_id → [[from, to], …]`: when someone in a group that may teach (`user_group_id <= 170`) holds instructor certificates (`fi_rating`, `cri`, `iri`, `tri`, `sfi`, `mcci`, `sti`) but none is valid. Auto Pilot does not book them as instructor or supervisor then. Someone who holds none is not listed. Filled whatever `requireDocs` says. |
| typeRating | `aircraft_id → aircraft_model_id` for aircraft that require a type rating. |
| unrated | `aircraft_model_id → user_id → [[from, to], …]`: when the pilot holds no valid type rating for that model. |
| enrolments | `user_id → Unix time` of the pilot's oldest `ACTIVE` course enrolment. |
| requireAvailability | Company setting `schedule_require_availability`. |
| requireDocs | Company setting `require_pic_docs`. |
| courses | `user_id → [{enrolment, training, created, finishBefore, instructor}]`: the pilot's `ACTIVE` enrolments with the target date (`finish_before`, Unix seconds or `null`) and the instructor assigned on the course (`supervisor_id` or `null`). |
| gate | `user_id → mission_id → state`: missions the pilot may not fly yet. `BLOCKED_STAGE` (an earlier stage check not passed) and `NEEDS_AUTHORIZATION` (no signed mission authorization) on courses with stage checks; `LESSONS_REQUIRED` (ground lessons the mission requires not completed). |
| grantAircraft | `user_id → mission_id → aircraft_id`: an open mission authorization signed for one aircraft only. |
| soloUnendorsed | `user_id → [[from, to], …]`: when a student holds no valid certificate whose name contains the criteria's `soloEndorsement`. Empty when that is not set. |
| rates | `aircraft_id → price`: the hourly price of each active aircraft's default rate. |

Intervals are half-open (`from` included, `to` excluded) and clipped to the range. A pilot is invalid or unrated for a flight when the flight's start falls inside one of their intervals, which is how [Available Pilots](#available-pilots) judges it.

```json
{
  "start": 1796601600, "end": 1797811200,
  "pilots": { "4857": "Ana Ruiz" },
  "availability": [["4857", "UNAVAILABLE", 1796640000, 1796670000]],
  "base": [],
  "crew": [[1796630400, 1796637600, "4857", "5139", ""]],
  "classes": [[1796662800, 1796670000, "855", ["4857"]]],
  "invalid": { "9721": [[1797200000, 1797811200]] },
  "typeRating": { "312": "77" },
  "unrated": { "77": { "4857": [[1796601600, 1797811200]] } },
  "enrolments": { "4857": 1704905640 },
  "requireAvailability": false,
  "requireDocs": true
}
```

---

## Flight Instructor Availabilities

<mark style="color:blue;">`GET`</mark> `/schedules/fi_availabilities.json?start={unix}&end={unix}`

Weekly availability of all Flight Instructors (`user_group_id <= 170` — Flight Instructor and above and `pilot = true`) of the company.

**Access control:** callers who hold `Schedule.bookings.manage` (a [company permission](company.md#company-permissions)); above `user_group_id` 150 only with `pilot = true`, and never above 170. Managers (`user_group_id <= 150` — Chief Pilot and above) are admitted while they hold it, and Flight Dispatchers and Chief Pilots always are. Flight Instructors (170) hold it while the **ALLOW FI SCHEDULE MANAGEMENT** company setting (`schedule_allow_fi_management`) is on, or when the company switched them on. All other users receive `403 Forbidden`.

#### Response

```json
{
  "instructors": [
    {
      "User": { "id": "456", "user_group_id": "170" },
      "UserDetail": { "name": "Jane", "surname": "Smith", "photo": null },
      "ScheduleAvailability": [
        { "id": "a1", "type": "AVAILABLE", "start": 1750000000, "end": 1750028800 }
      ]
    }
  ],
  "start": 1749945600,
  "end": 1750550400
}
```

---

## My Slot Watchlist

<mark style="color:blue;">`GET`</mark> `/schedules/watchlist.json`

Lists the authenticated user's future slot watchlist entries. When a booking overlapping a watched slot is canceled or deleted, the watcher is notified (push notification + message) so they can grab the freed slot. Past entries are removed by the night cron.

#### Response

```json
{
  "watchlists": [
    {
      "ScheduleWatchlist": { "id": "w1", "aircraft_id": "45", "start": 1750000000, "end": 1750014400, "available": false, "created": 1749900000 },
      "Aircraft": { "id": "45", "registration": "EC-ABC" }
    }
  ]
}
```

`available` is set to `true` when an overlapping booking was canceled or deleted after the watch was created — the slot is now free and the entry is highlighted in green in the Schedules page widget.

---

## Watch a Slot

<mark style="color:green;">`POST`</mark> `/schedules/watchlist_add.json`

Adds an aircraft + time frame to the authenticated user's watchlist. Only active pilots (`pilot = true`, `active = true`) can watch slots; other users receive `403 Forbidden`. Overlapping entries for the same aircraft are merged.

If no booking other than a `CANCELED` one overlaps the requested time frame (a `DRAFT` counts as booked, as in [Find Slots](#find-slots)), the slot is already free: **no record is created** and the response carries `slotAvailable: true` so the client can tell the user to book right away.

#### Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| aircraft_id | int | Yes | Aircraft id (must be active and belong to the company) |
| start | int | Yes | Watch start (unix timestamp) |
| end | int | Yes | Watch end (unix timestamp, must be in the future) |

#### Response

```json
{ "result": true, "slotAvailable": false }
```

---

## Remove a Watchlist Entry

<mark style="color:green;">`POST`</mark> `/schedules/watchlist_delete/{id}.json`

Removes one of the authenticated user's watchlist entries. Users can only delete their own entries.

#### Response

```json
{ "result": true }
```

---

## Schedule Review (managers)

<mark style="color:green;">`POST`</mark> `/manager/schedules/review.json`

The company's bookings as a filterable list (at most 600, oldest first), for NEO's Schedule Review page. For callers who hold `Schedule.review.view` (a [company permission](company.md#company-permissions); to start with `user_group_id <= 150`); anyone else gets `403` before the request is read. Every caller admitted gets the company's bookings, whatever **ALLOW FI SCHEDULE MANAGEMENT** says.

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | One booking status |
| from, to | string | `YYYY-MM-DD`: bookings starting on or after `from` and ending on or before `to` |
| aircraft | integer | Aircraft id |
| flight_type | integer | Flight type id |
| pilot | integer | PIC or SIC |
| pilot_group | string | Comma list of pilot group ids: bookings with a member as PIC or SIC |

```json
{
  "events": [
    {
      "Schedule": { "id": "8a1f…", "status": "DRAFT", "start": "1750000000", "end": "1750007200", "...": "..." },
      "Aircraft": { "id": "45", "registration": "EC-ABC", "AircraftModel": { "name": "C172", "AircraftManufacturer": { "name": "Cessna" } } },
      "Flight": { "id": null, "status": null },
      "FlightType": { "name": "Training", "color": "#3498db" },
      "Pic": { "id": "123", "UserDetail": { "name": "John", "surname": "Doe" } },
      "Sic": { "id": null },
      "Upload": []
    }
  ],
  "canCreate": true,
  "status": { "DRAFT": { "color": "#ccc", "class": "default", "name": "Draft" }, "...": "..." }
}
```

---

## Booking History (managers)

<mark style="color:blue;">`GET`</mark> `/manager/schedules/history/{id}.json`

One booking with its aircraft, PIC, SIC and every `ScheduleHistory` row (with the user who made it). For callers who hold `Schedule.review.view` (a [company permission](company.md#company-permissions); to start with `user_group_id <= 150`). Anyone else gets `403`.

```json
{
  "event": {
    "Schedule": { "id": "8a1f…", "...": "..." },
    "Aircraft": { "registration": "EC-ABC", "photo": null, "AircraftModel": { "icao": "C172", "AircraftManufacturer": { "name": "Cessna" } } },
    "Pic": { "id": "123", "UserDetail": { "name": "John", "surname": "Doe" } },
    "Sic": { "id": null },
    "ScheduleHistory": [
      { "id": "100", "action": "CREATED", "reason": null, "text": null, "user_id": "2960", "created": "1749900000",
        "User": { "id": "2960", "UserDetail": { "name": "Maria", "surname": "Garcia" } } }
    ]
  },
  "status": { "CREATED": { "color": "#2e6da4", "class": "text-info", "name": "Schedule created" }, "...": "..." }
}
```

`status` labels every history `action` (see [View Schedule](#view-schedule)).

---

## Publish a Draft Booking

<mark style="color:green;">`POST`</mark> `/manager/schedules/publish/{id}.json`

Turns a `DRAFT` booking into `SCHEDULED`, emails the crew and writes a `PUBLISHED` history row. Body: `action` (required, any value). Open to callers who hold `Schedule.publish` (a [company permission](company.md#company-permissions); to start with `user_group_id` 100–140, Company Administrator to Crew Scheduling); others get `400` `Not authorized` or `403`. A booking that is not a `DRAFT` of your company returns `404`.

```json
{ "result": { "Schedule": { "id": "8a1f…", "status": "SCHEDULED" } }, "id": "8a1f…", "notification": 2 }
```

`notification` is the number of emails sent.

---

## Notify the Crew

<mark style="color:blue;">`GET`</mark> `/schedules/notify/{id}.json`

Emails the crew of a booking. A `DRAFT` booking is published first (`PUBLISHED` history row); any other gets a `NOTIFIED` history row. Callers who do not hold `Schedule.review.manage` (a [company permission](company.md#company-permissions); to start with `user_group_id` above 150, as Flight Dispatchers and Chief Pilots are always admitted) may notify only bookings they created (`400` otherwise). Not open to Cabin Crew, Specialists or Auditors.

```json
{ "id": "8a1f…", "result": true, "recipients": 2, "who": null }
```

`result` is `false` when the booking was not found.

---

## Publish Drafts and Send Reminders (managers)

<mark style="color:green;">`POST`</mark> `/manager/schedules/reminders.json`

Publishes every `DRAFT` booking in a period (`SCHEDULED`, `PUBLISHED` history row) and emails each crew member their schedule for that period. Open to callers who hold `Schedule.publish` (a [company permission](company.md#company-permissions); to start with `user_group_id <= 140`) and to Chief Pilots (`150`), whatever that permission says. Flight Dispatchers (`145`) get `403`; anyone else `404`.

| Parameter | Type | Description |
|-----------|------|-------------|
| from, to | string | `YYYY-MM-DD`, company timezone. Without them: from now to one month later |
| recipients | any | When sent, only the crew of the bookings being published are emailed. Without it, the crew of every `SCHEDULED` booking in the period are emailed too |

```json
{ "start": 1750000000, "end": 1752592000, "recipients": 14 }
```

`start` and `end` echo the period used (`null` when none was sent); `recipients` is the number of emails sent.

---

## Cancellation Statistics (managers)

<mark style="color:blue;">`GET`</mark> `/manager/schedules/cancellations/month:{m}/year:{y}.json`

Who cancelled and rejected most in a month (company timezone, default the current month), and every cancellation of that month. For callers who hold `Schedule.review.view` (a [company permission](company.md#company-permissions); to start with `user_group_id <= 150`). Anyone else gets `403`.

```json
{
  "topCancellingPilots": [ { "0": { "total": "4" }, "User": { "id": "123", "user_group_id": "190", "UserGroup": { "name": "Pilot" }, "UserDetail": { "name": "John", "surname": "Doe" } } } ],
  "topRejectingPilots": [],
  "selectedDate": 1764543600,
  "startYear": "2019",
  "listOfCancellations": [
    { "ScheduleHistory": { "id": "900", "action": "CANCELED", "reason": "MET", "text": "", "inferred_reason": null, "inferred_confidence": null, "created": "1765000000", "...": "..." },
      "User": { "...": "..." }, "Schedule": { "id": "8a1f…", "title": "EC-ABC", "aircraft_id": "45", "start": "1765010000", "end": "1765017200" } }
  ]
}
```

The top lists hold at most 50 people each. To correct a reason, see [Edit Cancellation Reason](#edit-cancellation-reason).

### One person's cancellations

<mark style="color:blue;">`GET`</mark> `/manager/schedules/user_stat/{userId}/{status}/{month}.json`

The `CANCELED` or `REJECTED` history rows of one person (`status`, required; anything else returns `400`), at most 20, plus cancelled bookings they had accepted and left as PIC or SIC. `month` is optional: `YYYY-MM`, `YYYY-MM-DD` or a unix time inside the month. Open to `user_group_id <= 150`, Flight Instructors (`170`) and Mechanics (`300`).

```json
{ "history": [ { "ScheduleHistory": { "action": "CANCELED", "reason": "PIC", "text": "", "created": "1765000000", "...": "..." }, "Schedule": { "flight_id": null, "title": "EC-ABC", "start": "1765010000", "end": "1765017200" } } ] }
```

---

## Booking Totals by Month

<mark style="color:blue;">`GET`</mark> `/schedules/reports_by_month/{months}.json`

How many bookings had history activity in each of the last `months` months (default 6) plus the current one, oldest first, and how many bookings were created in each month by hand and by Auto Pilot. Open to `user_group_id <= 150`, Flight Instructors (`170`) and Mechanics (`300`).

```json
[
  { "timestamp": "2026 Nov", "all": 120, "accepted": 101, "rejected": 7, "canceled": 12,
    "created": 95, "autopilot": 0, "autopilot_draft": 0, "autopilot_published": 0, "autopilot_flown": 0, "autopilot_canceled": 0 },
  { "timestamp": "2026 Dec", "all": 18, "accepted": 16, "rejected": 0, "canceled": 2,
    "created": 48, "autopilot": 36, "autopilot_draft": 34, "autopilot_published": 2, "autopilot_flown": 0, "autopilot_canceled": 0 }
]
```

`accepted` is `all` minus `rejected` minus `canceled`. A month runs from its 1st, 00:00, to the 1st of the next month, on the company clock.

| Field | Meaning |
|---|---|
| `created` | bookings created that month that still exist (deleted bookings are not counted) |
| `autopilot` | of those, the ones Auto Pilot created (counted from 9 December 2026) |
| `autopilot_draft` | Auto Pilot bookings still in `DRAFT` |
| `autopilot_published` | Auto Pilot bookings published and not yet flown (`PENDING`, `SCHEDULED`, `DISPATCHED`, `DEPARTED`, `DELAYED`) |
| `autopilot_flown` | Auto Pilot bookings `LANDED` |
| `autopilot_canceled` | Auto Pilot bookings `CANCELED` |

---

## FTL Forecast

<mark style="color:blue;">`GET`</mark> `/manager/schedules/ftl_forecast.json?year={yyyy}&month={m}`

The Flight Duty Periods the month's bookings will produce for each crew member, checked against the company's active FTL profile. **Premium and Unlimited** only (`400` otherwise). Open to `user_group_id <= 150`, Flight Instructors (`170`), Theory Knowledge Instructors (`175`) and Mechanics (`300`). `year` and `month` default to the current month.

```json
{
  "ftl_enabled": true,
  "profile_name": "EASA ORO.FTL",
  "pilots": [
    {
      "id": 123,
      "name": "John",
      "surname": "Doe",
      "days": {
        "2026-12-03": { "type": "flight", "sectors": 4, "fdp_start": "06:15", "fdp_end": "18:40", "fdp_sec": 44700, "fdp_limit_sec": 43200, "violation": true, "wocl": false },
        "2026-12-04": { "type": "STANDBY", "sectors": 0, "fdp_start": null, "fdp_end": null, "fdp_sec": 0, "fdp_limit_sec": 0, "violation": false, "wocl": false }
      }
    }
  ],
  "year": 2026,
  "month": 12
}
```

* Each day groups the person's bookings as PIC or SIC that are not `CANCELED` or `DRAFT`: the FDP runs from the first start, minus the company's before-duty commute time, to the last end. `fdp_limit_sec` is the profile's maximum FDP for that report time and number of sectors (`0` = no limit); `violation` is `true` when the FDP exceeds it.
* Days with only a base-roster `DUTY` or `STANDBY` entry appear with that `type` and no FDP.
* Without FTL compliance enabled the answer is `{ "ftl_enabled": false, "pilots": [], "year": …, "month": … }`; without an active profile `profile_name` is `null` and `pilots` empty.
* For each person's day-by-day legality against every limit, see [Duty and FTL limits](pilots.md#duty-and-ftl-limits).

---

## Schedule management scope (`/schedules/edit.json`, `/schedules/delete.json`)

Who may edit or delete a booking **created by somebody else** is decided by the company permission `Schedule.bookings.manage` (see [Schedule permissions](#schedule-permissions)). A caller who holds it is a *schedule manager*.

| User group | `schedule_allow_fi_management = 0` | `schedule_allow_fi_management = 1` |
|-----------|-----------|-----------|
| `user_group_id <= 140` (Crew Scheduling and above) | Full edit and delete on any booking of the company while the company has them switched on (the start); 100 and 105 always | Same |
| Flight Dispatcher, Chief Pilot (145, 150) | Full edit and delete on any booking of the company, whatever the company set | Same |
| Flight Instructor (170) | Own bookings only (own = `Schedule.user_id`), unless the company switched 170 on | Full edit and delete on any booking of the company, including bookings created by other instructors |
| Captain / Pilot / Student (`user_group_id > 170` — Captain and below) | Own bookings only | Own bookings only |

Schedule managers are not subject to any of the crew-level restrictions:

* the record lookup is not narrowed to `Schedule.user_id = <me>`, so a booking created by another user resolves instead of returning `404 Not Found`;
* the "you must be an aircraft manager or PIC/SIC/supervisor" check is skipped (`403 You cannot edit this booking.`);
* the SIC anticipation window (`schedule_flight_cancellation_min_time`) is not enforced on edit;
* on delete, neither the 12-hour anticipation rule nor the "PIC already confirmed" rule applies.

Company scoping still applies to everyone: a booking belonging to another company is always `404 Not Found`.

`GET /schedules/get.json` marks other people's bookings editable, and returns `DRAFT` bookings, for callers who hold `Schedule.board.drafts` (see [Schedule Board Feed](#schedule-board-feed)). Clients that let a caller manage other people's bookings should expect that caller to hold both keys; a company sets them one by one.

**ALLOW FI SCHEDULE MANAGEMENT** only adds roles to `Schedule.bookings.manage` (145, 150, 170) and `Schedule.board.drafts` (140, 145, 150, 170) while it is on. It does **not** grant the review, cancellation, availability or publishing endpoints: `POST /manager/schedules/review.json`, `/manager/schedules/cancel`, `/manager/schedules/history`, `/manager/schedules/availabilities`, `/manager/schedules/cancellations` and `/manager/schedules/reminders` return `403 Forbidden` for group 170 whatever the setting says. `GET /schedules/notify/{id}.json` stays limited to the booking's creator for group 170.

{% hint style="info" %}
`/schedules/cancel.json` is the crew-facing cancel endpoint and is **not** affected: it always requires the caller to be the booking's creator, PIC, SIC or supervisor (see [Cancel Schedule](#cancel-schedule)). Managers cancel through `/manager/schedules/cancel.json`, which needs `Schedule.review.manage` and is not open to group 170.
{% endhint %}

## Schedule permissions

Six [company permissions](company.md#company-permissions) decide who may call the schedule's manager endpoints. A company sets them per role in **Settings → Permissions** (`POST /manager/companies/settings.json`, see [Saving permissions](company.md#saving-permissions)). `user_group_id` up to 105 always holds every key. Until a company changes a value, every endpoint below answers exactly as before the keys existed, for every role, with **ALLOW FI SCHEDULE MANAGEMENT** on or off.

| Key | Endpoints | Refused caller |
|-----|-----------|----------------|
| `Schedule.bookings.manage` | `POST /schedules/edit.json` and `POST /schedules/delete.json` on somebody else's booking, `series_id` and `autopilot` on create, `SeriesSiblings` in `GET /schedules/view/{id}.json`, `GET /schedules/fi_availabilities.json` | Treated as crew: own bookings only (`404` / `403` as described above); `series_id` and `autopilot` ignored; no `SeriesSiblings`; `fi_availabilities` answers `403` |
| `Schedule.board.drafts` | The full board of `GET /schedules/get.json` | Read-only board without `DRAFT` bookings |
| `Schedule.publish` | `POST /manager/schedules/publish/{id}.json`; the four Auto Pilot endpoints (`autopilot_settings`, `autopilot_mission_kinds`, `autopilot_snapshot`, `autopilot_crew`); `POST /manager/schedules/reminders.json`, which Chief Pilots (150) may also call | `publish`: `400` `Not authorized`; Auto Pilot: `403` `Not authorized`; `reminders`: `404` |
| `Schedule.review.manage` | `/manager/schedules/cancel/{id}.json`, `POST /manager/schedules/cancellation_reason/{id}.json`, `GET /schedules/notify/{id}.json` on a booking created by somebody else | `cancel`, `cancellation_reason`: `403` `Not authorized`; `notify`: `400` |
| `Schedule.review.view` | `POST /manager/schedules/review.json`, `GET /manager/schedules/history/{id}.json`, `GET /manager/schedules/cancellations/…`, `POST /manager/schedules/availabilities.json` | `403` `Not authorized` |
| `Schedule.roster.manage` | The base roster: `POST /bases/add_schedule.json`, `POST /bases/edit_schedule.json`, `GET /bases/delete_schedule/{id}.json`, `POST /bases/notify_roster.json` (see [Bases](bases.md#roster-permission)) | `403` `Not authorized` |

* **Starting values** (while the company has not set a role): `Schedule.bookings.manage`, `Schedule.publish`, `Schedule.review.manage` and `Schedule.roster.manage` for 110 to 140; `Schedule.board.drafts` for 110 to 135; `Schedule.review.view` for 110 to 150. The roles each key can be set for are in `CompanyPermissionCatalog` of [Company Settings](company.md#manager-company-settings).
* **ALLOW FI SCHEDULE MANAGEMENT.** While `schedule_allow_fi_management` is on, 145, 150 and 170 hold `Schedule.bookings.manage`, and 140, 145, 150 and 170 hold `Schedule.board.drafts`, whatever the company set for them (the catalog's `overlay`).
* **Flight Dispatchers and Chief Pilots** (145, 150) are always admitted on `Schedule.bookings.manage` and `Schedule.review.manage` by the server, whatever the company set; `GET /companies/permissions.json` answers their own value, so NEO shows them the controls only when the company switches them on.
* **The ACL still applies first.** Roles the ACL does not admit to an action get its `403` before any of these checks; the six review and cancellation endpoints (`cancel`, `cancellation_reason`, `review`, `history`, `cancellations`, `availabilities`) are open in the ACL to `user_group_id <= 150` only.
* **New refusals.** `cancel`, `cancellation_reason`, `review`, `history`, `cancellations` and `availabilities` had no check of their own; they now answer `403` `Not authorized`, before reading the request or the database, to a caller whose role the company switched off. So do `add_schedule`, `edit_schedule` and `delete_schedule` of [Bases](bases.md#roster-permission), to a caller whose role the company switched off under `Schedule.roster.manage`. The other endpoints keep the status and message they had for a refused caller. `review` no longer narrows a caller to their own bookings: every caller it admits gets the company's bookings.
* **One role per check.** The keys are checked by the caller's `user_group_id`. A user whose ACL node is another group than their `user_group_id` is admitted by the ACL as that group but checked by their own role here.

### Aircraft managers

Independently of the setting above, a [manager of an aircraft](aircraft.md#aircraft-manager) may
edit any booking made **on that aircraft**, whatever their user group — the "you must be an aircraft
manager or PIC/SIC/supervisor" check passes for them. An aircraft can have several managers and each
of them gets this. Deleting somebody
else's booking is **not** included: `/schedules/delete.json` still narrows to the booking's own
creator for anyone who does not hold `Schedule.bookings.manage`.

`GET /schedules/get.json` — the feed the Schedule Manager board draws from — returns every booking
made on an aircraft they manage, not only the ones they are crewed on, and leaves those bookings
`editable`. Without this an aircraft manager without `Schedule.bookings.manage` would be handed a board with nothing on
it, because `schedule_allow_see_master` narrows the feed to bookings where the caller is PIC, SIC or
supervisor. Bookings on the rest of the fleet are unaffected: they appear only where the caller is
crew, and stay read-only.

`Schedules::manager_index` (the legacy fmc master board, HTML only — it has no JSON view) applies
the same rule at the door: a caller above `user_group_id` 170, and not 300, is admitted when they
manage at least one aircraft, and its fleet list is narrowed to exactly those aircraft. A caller who
manages none still gets `404 Not Found`. Flight Instructors without **ALLOW FI SCHEDULE MANAGEMENT**
keep their existing read-only board narrowed the same way.

## Self-booking role behaviour (`/schedules/edit.json`)

The schedule create/edit endpoint applies these role rules to self-bookings (`self_schedule = 1`):

| User group | Behaviour |
|-----------|-----------|
| Students (`user_group_id > 190` — Student Pilot and below) | Can never be PIC. Stored as SIC (`sic_status ACCEPTED`). The system auto-assigns an available FI as PIC (`pic_status PENDING`, status `SCHEDULED`). When no FI is available, the booking is saved with status **`PENDING`** and an empty PIC. Students are exempt from the certificate gate below. |
| Pilots (`user_group_id` 171–190) | Unchanged: the user making the reservation is the PIC. |
| FIs / staff (`user_group_id <= 170` — Flight Instructor and above, `pilot = true`) | Fly as PIC. May pass another pilot in `pic_id`: it is stored as SIC with the instructor as PIC, saved directly as `SCHEDULED`. |

`PENDING` bookings are auto-assigned when a matching FI publishes `AVAILABLE`/`ALWAYS` availability (`/schedules/add_availability.json`, `/schedules/edit_availability.json` — response field `assignedPending`), and auto-canceled by the cron when `start - schedule_flight_cancellation_min_time` (hours) is reached.

### Aircraft gate on self-bookings

Self-booking is enabled **per aircraft**, not by any company setting. `/schedules/edit.json`
refuses a self-booking (`self_schedule = 1`, or any caller who does not hold `Schedule.bookings.manage`, such as Captains and below) whose
target aircraft is not published for it. The check runs when the booking lands on the aircraft
— on create, and on an edit that posts a different `aircraft_id`; an edit that leaves the
aircraft alone is not re-checked, so withdrawing an aircraft from self-booking stops new
bookings without freezing the ones pilots already hold.

Two columns decide it, both returned by `GET /aircraft/view/{id}.json`:

| Column | Meaning |
|--------|---------|
| `self_schedule` | `0` = the aircraft is not open to self-booking at all. |
| `self_schedule_access` | Who may book it: `all` (everyone, students included), `certified` (students, `user_group_id` 200, excluded), `instructors` (`user_group_id <= 170` — Flight Instructor and above only), `pilots` (only the users named on the aircraft). Groups above 200 — external auditors (250) and mechanics (300) — never self-book under any mode. |

The `pilots` mode is decided by a named list held on the aircraft, not by the user group: `GET /aircraft/view/{id}.json` returns it as `SelfSchedulePilotIds` (the user ids currently named, managers only) alongside `SelfSchedulePilotOptions` (the active pilots it can be built from) and a `SelfSchedulePilots.pilots` count. An **empty list means nobody** — the opposite of the pilot-side attributions, where empty means the whole fleet — and the list overrides those attributions for that aircraft. Post it back to `POST /aircraft/edit/{id}.json` as `data[SelfSchedulePilot][SelfSchedulePilot][]` (repeat the field per user id; post it once with an empty value to clear the list). Omitting the key leaves the list untouched, so a client that knows nothing about it cannot wipe it. Ids that are not active pilots of the caller's company are dropped.

Refusals:

```
HTTP 403 Forbidden
{ "message": "Self scheduling is not enabled on EC-GV1. Please contact your administrator." }

HTTP 403 Forbidden
{ "message": "You are not allowed to self schedule EC-GV1. Please contact your administrator." }

HTTP 404 Not Found
{ "message": "Aircraft not found" }          // not a live aircraft of the caller's company
```

`GET /aircraft/pilot.json` already filters the aircraft list by the same rule, so a client that
builds its booking form from that list never hits these errors. They exist because the columns
used to be a listing filter only.

{% hint style="info" %}
`schedule_allow_see_master` does **not** gate self-booking — it only decides whether pilots may
read the master schedule. A company with it off still has self-booking on every aircraft whose
`self_schedule` is `1`.
{% endhint %}

### Certificate gate on self-bookings

A self-booking (`self_schedule = 1`) is rejected on the pilot's own certificates only when **both** company settings line up:

```
require_pic_docs = 1  AND  schedule_self_allow_nodocs = 0
```

`schedule_self_allow_nodocs` is the self-booking override: when it is `1`, a pilot whose licence, rating or medical is missing or expired can still create the booking. Both settings are returned by `GET /companies/settings.json` under `CompanySetting`.

The gate applies to pilots with `pilot = true` and `149 < user_group_id <= 190` (Chief Pilots, Flight Instructors, Captains and Pilots). Managers (`user_group_id <= 149` — Flight Dispatcher and above), students (`> 190` — Student Pilot and below) and non-pilots are never gated. Validity is evaluated at the booking's start, not today, with the same rule as `checkValidLicence` (a certificate is valid when `issue` is on or before that moment and `expiration` is empty or after it).

When the gate rejects the booking:

```
HTTP 400 Bad Request
{ "message": "Self scheduled is blocked because your pilot certificates are not valid on the date of this flight. Please contact your administrator." }
```

{% hint style="info" %}
`block_pic_without_docs` does **not** apply here — it gates manager schedule edits and flight dispatch, not self-bookings.
{% endhint %}

Clients should mirror this rule rather than blocking on certificate state alone: warn the pilot whenever documents are invalid, but keep the booking action available unless `require_pic_docs = 1` and `schedule_self_allow_nodocs = 0`. The same applies to the per-seat flight-type requirements returned by `GET /flight_types/compliance/{id}.json` — a non-compliant seat is a warning, and only that setting combination makes it a hard stop.

### Confirmed-availability gate on crew assignment

Company setting `schedule_require_availability` (boolean, default `0`, under *Company settings > Schedule*, returned by `GET /companies/settings.json`).

* **Off (default):** historic behaviour. Only a crew member with an overlapping `UNAVAILABLE` availability row is flagged by `available_pilots`; nothing is enforced on save.
* **On:** `POST /schedules/edit.json` returns `403 Forbidden` when `pic_id`, `sic_id` or `supervisor_id` is not confirmed available for `[start, end]`. Confirmed means an `AVAILABLE` or `ALWAYS` availability row covering the whole slot, or a base-roster `DUTY` / `STANDBY` entry. `MAYBE`, `UNAVAILABLE` (without a roster `DUTY`/`STANDBY` entry) and no record at all are refused.
* **Scope:** managers and schedule editors assigning crew. Self-bookings (`self_schedule = 1`, and every caller who does not hold `Schedule.bookings.manage`, such as students and, to start with, group 170 without `schedule_allow_fi_management`) are exempt. On edit, only seats whose pilot changed, or all seats when `start` / `end` moved, are checked.

Clients should treat any pilot not in `availableUsers` and not in `busyUsers` from `POST /schedules/available_pilots.json` as non-selectable when the setting is on.

**`unrecorded=1` on `POST /schedules/available_pilots.json`.** When the setting is **off**, this optional body parameter adds every active pilot with no availability row for the slot to `availableUsers`. Pilots who are busy, `UNAVAILABLE` or `MAYBE` are not added. The added pilots then go through the same certificate check (`invalidUsers`) and type-rating check (`noTypeRating`) as everyone else. The ids that were added and passed those checks are returned in `unrecordedUsers`. When the setting is **on**, the parameter is ignored, because only confirmed pilots may be assigned. Auto Pilot always sends it.

### MEL and CDL warnings on save

Saving a schedule (create or edit, via `/schedules/edit.json`) never fails because of a MEL
or CDL item — an expired item on the schedule's aircraft only adds an entry to a
`melWarnings` array in the response. The save itself still succeeds (`result: true`).

```json
{
  "result": true,
  "edit": { "Schedule": { "id": "789", "..." : "..." } },
  "melWarnings": [
    {
      "aircraft_registration": "EC-ABC",
      "report_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "ata_chapter": "32",
      "category": "C",
      "expires": 1717200000,
      "expired": true
    }
  ]
}
```

`melWarnings` is only ever populated with items that are currently **EXPIRED** — an item
that is merely expiring soon does not appear here. `melWarnings` is empty (`[]`) whenever
the schedule's aircraft has no expired MEL/CDL item, including when the request has no
`aircraft_id` at all. Note that this is purely advisory: the same expired item is a **hard
block** the moment someone actually tries to dispatch this schedule into a flight — see the
MEL/CDL hard block note under [Dispatch Schedule](#dispatch-schedule) above.

### Grounded aircraft on save

Unlike an expired MEL item, a **grounded** aircraft (open report with `aircraft_status` or
`dispatch_condition` = `GROUNDED`, see [Grounded aircraft](aircraft-reports.md#grounded-aircraft))
does stop new bookings. The check runs when the booking lands on the aircraft — a create,
or an edit that changes `aircraft_id` — so the bookings already on it stay editable and
cancellable.

| Who | Result |
|-----|--------|
| `user_group_id` 1, 100, 105, 110, 150, 300, or a manager of the aircraft | Saved. `groundedWarnings[]` lists the grounding reports |
| Everybody else | `403 Forbidden`: *"TF-ABC is grounded (ATA 32 — Left brake soft) and cannot be booked until maintenance releases it back to service."* |

```json
"groundedWarnings": [
  { "aircraft_registration": "TF-ABC", "report_id": "c3d4...", "title": "Left brake soft", "ata_chapter": "32" }
]
```

`groundedWarnings` is `[]` when the aircraft is not grounded. Whoever books it, the flight
still cannot be dispatched until the aircraft is released.

---

## Type rating requirement

An aircraft can require a class or type rating (`Aircraft.require_type_rating`, set by staff on [Edit Aircraft](aircraft.md)). Off by default. When it is on, a crew member is **covered** when they hold a certificate of type `type_rating`, `set_rating`, `tri` or `tre` that:

* is linked to the aircraft's model (see [Aircraft models](pilots.md#aircraft-models)),
* is not revoked,
* is valid at the booking or flight start (issue date before it, expiration after it).

Seats checked: the **PIC** always, the **SIC** only on a multi-pilot aircraft (`Aircraft.multipilot`), the supervisor never. A student without the rating is covered when someone else on board (PIC, SIC or supervisor) holds a valid **TRI or TRE** for the model.

`set_rating` is the single-engine turbine class rating. It counts here because each single-engine turboprop has its own (PC12 SET, TBM SET). The field names, `noTypeRating`, `typeRatingBlocked` and the code `TYPE_RATING_REQUIRED` keep their names; the `message` text says "class or type rating".

Where it applies:

| Path | Behaviour |
|------|-----------|
| `POST /schedules/edit.json` (manager bookings, self-booking, repeats, copy-week, Auto Pilot) | `403` with a message naming the crew and the model. Checked on create, and on an edit only when the aircraft, a crew seat or the day changes. Cancelling (`status = CANCELED`) is never refused. |
| `/schedules/flight.json`, `/flights/dispatch/{id}.json` | `result: false`, `code: TYPE_RATING_REQUIRED` (see [Type rating hard block](#type-rating-hard-block)). |
| `POST /flights/create.json` | Never refused. The saved flight carries `type_rating_warning` (see [Flights](flights.md)). |
| `POST /schedules/find_slot.json` | `typeRatingBlocked` (see [Find Slots](#find-slots)). |
| `POST /schedules/available_pilots.json` | With `aircraft_id`, `noTypeRating` lists the ids of available / maybe users who are not covered. They are flagged, not removed. |
| `GET /aircraft/pilot.json` (self-booking aircraft list) | Each aircraft carries `require_type_rating` and `type_rating_ok` (`null` for students). |
| Student self-booking, auto-assigned Flight Instructor | Only an FI covered for the model is assigned. |
| `GET /flight_types/compliance.json?aircraft_id=` | Read API: see [Certificate Compliance](flight-types.md#type-rating). |

**Manager override.** Users with `user_group_id <= 110` (Company Administrator, Operations Manager, Compliance & Safety Manager) may proceed by posting `data[Schedule][type_rating_override_reason]` (booking) or `type_rating_override_reason` (dispatch), up to 500 characters. The reason, the user and the uncovered seats are stored for that booking and that exact aircraft and crew; once the aircraft or any crew seat changes the override no longer applies. Everyone else gets the refusal. Plans: all.

---

## Aircraft category requirement

Licences and ratings say which category of aircraft they are for (`UserCertificate.aircraft_category`, `airplane` by default; see [Add or Edit Certificate](pilots.md)). An aircraft's category is `Aircraft.category` when staff set it on the aircraft ([Edit Aircraft](aircraft.md)); otherwise it comes from the first letter of its model's ICAO aircraft description (`AircraftModel.type`): `H` helicopter, `G` gyroplane, `T` powered-lift; anything else is an aeroplane. Gliders, balloons, airships and microlights are set on the aircraft.

A crew member is **excluded** from an aircraft when they hold licences or ratings (not revoked) and none is for its category. Someone with no licence or rating at all, such as an ab-initio student, is never excluded. The PIC and the SIC must not be excluded, unless the other pilot in the cockpit holds a licence or rating for the category and is in an instructor-capable group (`user_group_id <= 170`): an aeroplane pilot converting to helicopters flies with a helicopter instructor. A supervisor stays on the ground and covers nobody, and a student never covers an instructor. There is no override: when the category is wrong, correct it on the pilot's certificate.

**Microlights.** When the company's country (`CompanyDetail.country_id`) is Austria, Bulgaria, Canada, Croatia, Denmark, Finland, Latvia, Norway, Spain or the United Kingdom, an `airplane` licence or rating also covers `microlight` aircraft. It does not work the other way round, and it covers flying, not teaching: to cover another pilot, to be assigned as the instructor (`available_fi`) or to be seated by Auto Pilot (groups up to 170), an instructor needs a `microlight` licence or rating. The response format does not change: these pilots are simply not listed as excluded.

| Path | Behaviour |
|------|-----------|
| `POST /schedules/edit.json` (manager bookings, self-booking, repeats, copy-week, Auto Pilot) | `403` with a message naming the crew and the aircraft. Same rule as the type rating for when it is checked; cancelling is never refused. |
| `POST /schedules/find_slot.json` | `categoryBlocked` (see [Find Slots](#find-slots)). |
| `POST /schedules/available_pilots.json` | With `aircraft_id`, `wrongCategory` lists the ids of available / maybe users who are excluded. They are flagged, not removed. |
| `POST /schedules/available_fi.json` (student self-booking) | Only an FI who is not excluded is assigned. |
| `POST /manager/schedules/autopilot_snapshot.json` | `category` (aircraft id → category; aeroplanes are not listed) and `wrongCategory` (category → excluded user ids). Empty when the fleet is all aeroplanes. |
| `POST /schedules/flight/{scheduleId}.json`, `POST /flights/dispatch/{id}.json` | `result: false`, `code: WRONG_AIRCRAFT_CATEGORY` and the same message: a booking saved before the rule, or whose crew changed since, is not dispatched. |
| `GET /schedules/dispatch_check/{scheduleId}.json` | `category`: `null` when the crew is covered, otherwise `{message, uncovered}` (seat → user id), so the dispatcher learns it before filling in the dispatch form. |

---

## Pilot Schedule Summary

<mark style="color:green;">`POST`</mark> `/manager/schedules/pilot_schedule.json`

Returns a pilot's duty/flight-time totals for the requested day and month, used by the
Schedule Manager to warn before a booking is saved. Open to `user_group_id <= 150` and Flight Instructors (`170`). When the company has FTL enabled, the
response also carries an `ftl` block with the limits for that pilot's day.

#### Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| user_id | int | Yes | Pilot the summary is for (must belong to the caller's company) |
| date | string/int | No | Day to evaluate (datetime string or unix timestamp); defaults to now |
| excluded | int | No | A schedule id to exclude from the totals (e.g. the booking currently being edited) |
| end | int | No | Unix timestamp end of the booking being proposed. When posted together with FTL being enabled, the response includes `ftl.fdp`: the projected Flight Duty Period for the day, as if this booking were added. Older clients that don't post it simply don't get `ftl.fdp`. |
| aircraft_id | int | No | Aircraft of the proposed booking. When posted, the response includes `proposed_is_sim` (`true` if this aircraft is a simulator). |
| sectors | int | No | Number of legs of the proposed booking (multi-leg series), minimum 1, default 1. Each leg counts as one sector in `ftl.fdp.sectors` and therefore in `ftl.fdp.max_fdp`. |

#### Response

```json
{
  "data": {
    "today_total": 14400,
    "month_total": 54000,
    "proposed_is_sim": false,
    "ftl": {
      "enabled": true,
      "profile_name": "EASA FTL",
      "fdp": {
        "fdp_start": 1759640400,
        "fdp_end": 1759692600,
        "fdp_sec": 52200,
        "sectors": 4,
        "max_fdp": 46800,
        "wocl": false,
        "exceeded": true
      }
    }
  },
  "excluded": ""
}
```

`ftl.fdp` is `null` when the day (including the proposed booking) has no operated — i.e.
non-simulator — session. It is omitted entirely when FTL is not enabled for the company, or
when the request did not post `end`.

`ftl.fdp` counts the pilot's bookings that **depart** on the requested day (a leg past midnight
belongs to the day it departs), excluding `DRAFT` and `CANCELED` ones. Bookings where the pilot
is the Supervisor open the FDP when they come before a flight the pilot operates, but are never a
sector and never the FDP end.

{% hint style="info" %}
The older top-level estimates `ftl.sectors_today`, `ftl.max_fdp`, `ftl.wocl` and `ftl.fdp_start` are no longer returned. They counted simulator sessions as sectors and always used the EASA ORO WOCL window. Use `ftl.fdp` instead.
{% endhint %}

## Auto Pilot bookings (`autopilot`)

Bookings created by [Auto Pilot](../schedules/auto-pilot.md) carry `autopilot: true`. There is no Auto Pilot endpoint for creating them: Auto Pilot posts each draft to `POST /schedules/edit.json` like any booking.

* `POST /schedules/edit.json` — on **create**, a schedule manager (a caller who holds `Schedule.bookings.manage`, see [Schedule management scope](#schedule-management-scope-scheduleseditjson-schedulesdeletejson)) may post `data[Schedule][autopilot]=1`. Any other value, or the field from anyone else, is ignored. On **edit** the field is ignored: the flag cannot be set or cleared after the booking exists.
* The booking's `CREATED` history row reads `SCHEDULE DRAFT CREATED by Auto Pilot` (`GET /manager/schedules/history/{id}.json`).
* `GET /schedules/get.json` returns `autopilot` on every booking; `GET /schedules/view/{id}.json` and `POST /manager/schedules/review.json` return `Schedule.autopilot`. Bookings created before 9 December 2026 read `false`.
* `GET /schedules/reports_by_month/{months}.json` counts them per month (see [Booking Totals by Month](#booking-totals-by-month)).

## Repeating series (`series_id`)

Bookings created by a repeat share a `series_id` (UUID). There is no series endpoint: the id is a plain field on the booking.

* `POST /schedules/edit.json` — on **create**, a schedule manager may post `data[Schedule][series_id]` (UUID, client-generated, one per leg of a multi-leg repeat). Any other value, or the field from a non-manager, is ignored. On **edit** the field cannot join a series: posting it **empty** detaches the booking ("this booking only"); any other value is ignored.
* `GET /schedules/get.json` returns `series_id` on every booking (null when unlinked).
* `GET /schedules/view/{id}.json` returns `Schedule.series_id` and, for schedule managers, `SeriesSiblings`: every booking of the same series in the caller's company (`id`, `start`, `end`, `status`, `flight_id`), oldest first. "This and following" is done by the client: it edits or deletes the later siblings one by one with the normal `edit.json` / `delete.json` calls, so every row is checked and notified exactly like a single booking.
