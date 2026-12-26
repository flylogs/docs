---
audience: [developers]
plan: api
---

# Reports

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

Statistics, flight aggregates and weather (METAR, TAF, NOTAM) endpoints. Every group can call them unless a section says otherwise. All flight figures count confirmed flights of the caller's company only. Times are in seconds.

---

## Pilot Airports

<mark style="color:blue;">`GET`</mark> `/reports/pilots_airports.json`

The routes (departure → landing) flown by the caller as PIC or SIC, with airport coordinates and the number of flights per route. Designed for plotting a pilot's route map. Simulator flights are left out.

<mark style="color:blue;">`GET`</mark> `/reports/pilots_airports/{userId}.json`

The routes of another user of the company. Callers with `user_group_id` above 170 (Theory Knowledge Instructor and below) always get their own routes, whatever `userId` they send.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| userId | string | User ID (optional) |

#### Response

The body is a bare array:

```json
[
  {
    "from": "LEMD",
    "to": "LEBL",
    "from_lat": 40.4936,
    "from_lon": -3.5668,
    "to_lat": 41.2971,
    "to_lon": 2.0785,
    "flights": 12
  }
]
```

| Field | Type | Description |
|-------|------|-------------|
| from | string | Departure ICAO code |
| to | string | Landing ICAO code |
| from_lat / from_lon | number | Departure airport coordinates (decimal degrees) |
| to_lat / to_lon | number | Landing airport coordinates (decimal degrees) |
| flights | number | Number of flights along this exact route |

Routes missing either airport's coordinates are left out. Results are ordered by `flights`, highest first.

#### Errors

- `404 Not Found` — user does not exist in the caller's company.

---

## Flight Type Statistics

User groups above 170 (pilots, students, cabin crew and others) only get their own figures: another `userId` is replaced by the caller's.

<mark style="color:blue;">`GET`</mark> `/reports/stats_flight_types.json`

Block time per flight type for the caller's company. Deleted flight types are left out.

<mark style="color:blue;">`GET`</mark> `/reports/stats_flight_types/{userId}.json`

The same, for the flights of one user (as PIC or SIC).

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| userId | string | User ID (optional) |

#### Response

```json
{
  "types": [
    {
      "id": 19,
      "name": "Dual",
      "color": "#d72e87",
      "total": 45000
    },
    {
      "id": 20,
      "name": "Solo",
      "color": "#3279cc",
      "total": 120000
    }
  ],
  "total": 165000
}
```

| Field | Type | Description |
|-------|------|-------------|
| types | array | One entry per flight type that has flights |
| types[].total | number | Block time in seconds for this type |
| total | number | Block time in seconds across all types |

---

## Flight Hours by Month

User groups above 170 (pilots, students, cabin crew and others) only get their own figures: another `userId` is replaced by the caller's.

<mark style="color:blue;">`GET`</mark> `/reports/flight_hours_by_month/{months}.json`

Monthly block time, flights, landings and engine starts for the caller's company.

<mark style="color:blue;">`GET`</mark> `/reports/flight_hours_by_month/{months}/{userId}.json`

The same, for the flights of one user (as PIC or SIC).

<mark style="color:blue;">`GET`</mark> `/reports/flight_hours_by_month/{months}/{userId}/{aircraftId}.json`

The same, for one user **and** one aircraft. Pass `null` as `userId` to filter by aircraft only.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| months | number | How many months back from the current month (negative values count as `0`) |
| userId | number \| `null` | User ID (optional; a non-numeric value means no user filter) |
| aircraftId | string | Aircraft ID (optional) |

#### Response

The body is a bare array with `months + 1` entries, oldest month first, ending with the current month. Months without flights are included with zeros.

```json
[
  {
    "timestamp": "2026 Nov",
    "seconds": 25200,
    "flights": 7,
    "landings": 18,
    "engine_starts": 7
  },
  {
    "timestamp": "2026 Dec",
    "seconds": 18000,
    "flights": 5,
    "landings": 12,
    "engine_starts": 5
  }
]
```

| Field | Type | Description |
|-------|------|-------------|
| timestamp | string | Month label (e.g. `"2026 Dec"`) |
| seconds | number | Total block time in seconds |
| flights | number | Number of flights |
| landings | number | Total landings |
| engine_starts | number | Total engine starts |

---

## METAR

<mark style="color:blue;">`GET`</mark> `/reports/metar/{airport}.json`

The current METAR for an airport.

<mark style="color:blue;">`GET`</mark> `/reports/metar/{airport}/{date}.json`

The historical METAR closest to `date` (within ±45 minutes).

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| airport | string | 4-character ICAO code (two letters, then two letters or digits) |
| date | number | Unix timestamp; a future value is ignored (current METAR) |

#### Response

The body is a bare array with one entry:

```json
["LEMD 271830Z 22008KT 9999 FEW040 18/05 Q1018 NOSIG"]
```

If no METAR is available, the entry is `"NIL"`:

```json
["NIL"]
```

#### Errors

- `404 Not Found` — `airport` empty or not an ICAO code.

#### Behavior

- Reports already fetched are served from Flylogs' own store.
- Current METARs come from aviationweather.gov; historical METARs from the Iowa Environmental Mesonet ASOS archive, picking the observation closest to `date`.

---

## TAF

<mark style="color:blue;">`GET`</mark> `/reports/taf/{airport}.json`

The current TAF for an airport.

<mark style="color:blue;">`GET`</mark> `/reports/taf/{airport}/{date}.json`

The TAF valid at `date`. Only available for the last 30 days.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| airport | string | 4-character ICAO code (two letters, then two letters or digits) |
| date | number | Unix timestamp; a future value is ignored (current TAF) |

#### Response

The body is a bare JSON string:

```json
"TAF LEMD 271700Z 2718/2824 23010KT 9999 SCT040 ..."
```

If no TAF is available, the string is empty (`""`).

#### Errors

- `404 Not Found` — `airport` empty or not an ICAO code.

#### Behavior

- Reports already fetched are served from Flylogs' own store.
- Current and historical TAFs come from aviationweather.gov.

---

## NOTAMs

<mark style="color:blue;">`GET`</mark> `/reports/notams/{airport}.json`

The active NOTAMs of an airport, from the FAA NOTAM service.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| airport | string | 4-character ICAO code |

#### Response

The body is a bare array (empty when the airport has no active NOTAMs):

```json
[
  {
    "id": "E6516/26",
    "icao": "CYUL",
    "text": "E6516/26 NOTAMN\nQ) CZUL/QOBCE/IV/M/AE/000/002/4527N07346W005\nA) CYUL B) 2610161000 C) 2612312200\nE) MAINT CREW AND EQPT ...",
    "start": "2026-10-16T10:00:00.000Z",
    "end": "2026-12-31T22:00:00.000Z"
  }
]
```

| Field | Description |
|-------|-------------|
| id | NOTAM number |
| icao | Location the NOTAM applies to |
| text | Full ICAO-formatted text (or the plain text when no formatted version exists) |
| start / end | Validity in ISO 8601 UTC. `end` can be `PERM`; either can be `null` |

A list is reused for 10 minutes. When the NOTAM service is unreachable, the last list fetched in the past 24 hours is returned.

#### Errors

- `404 Not Found` — `airport` empty or not an ICAO code.
- `502` — `NOTAM service unavailable`: the service could not be reached and no recent list exists. An empty array with `200` means the airport has no active NOTAMs.

---

## NOTAM relevance

<mark style="color:green;">`POST`</mark> `/reports/notam_relevance.json`

Ranks the NOTAMs of a briefing by relevance to one planned flight. The client sends the NOTAMs it already loaded; nothing company-specific is read and **nothing is stored**. The ranking only orders and labels — clients must still show every NOTAM.

#### Request Body

```json
{
  "context": { "rules": "VFR", "aircraft": "Cessna 172", "flight_type": "Dual", "departure": "LEVC", "arrival": "LEVC", "start": "2026-10-15 07:00Z", "end": "2026-10-15 09:15Z" },
  "notams": [ { "key": "LEVC:A1234/26", "icao": "LEVC", "text": "RWY 12/30 CLSD", "start": null, "end": null } ]
}
```

Every `context` field is optional. Up to 40 NOTAMs per request (more are ignored); each needs a `text`. `key` is echoed back: other characters than letters, digits and `_.:/-` are removed, and it is cut to 64 characters. A request that is not a POST answers `400`.

#### Response

```json
{ "relevance": { "LEVC:A1234/26": { "level": "critical", "confidence": 0.95, "fold": false } } }
```

`level` is `none`, `info`, `check` or `critical`. `fold` is `true` only when the model is ≥ 0.75 sure the NOTAM is not relevant. NOTAMs the model could not judge are missing from the map; with the feature disabled `relevance` is `{}`.

---

## FMC Version

<mark style="color:blue;">`GET`</mark> `/home/version.json`

The API server version. **No authentication required.**

#### Response

```json
{
  "vnum": "v1.4058",
  "build": "Base-1386-gbf744cf8",
  "server": "online"
}
```

| Field | Description |
|-------|-------------|
| vnum / build | Version and build of the deployed API |
| server | `online` when the API is working, `offline` otherwise |

The response can hold other fields. They are for Flylogs' own use and can change without notice.

---

## Flight Remark Findings

<mark style="color:blue;">`GET`</mark> `/reports/remark_digests.json`

Findings mined from free-text `flights.remarks`, one digest per company per day.

A background job reads each finished day's remarks and records anything that looks
like an unreported defect or a safety-relevant event. **It creates nothing** — no
aircraft report, no safety report, no maintenance job, no notification. This endpoint
is read-only over what that job stored.

{% hint style="warning" %}
**Managers only.** The caller's `user_group_id` must be **110 or below** (Compliance & Safety Manager and above); anyone else
gets `403`. These are crew-written remarks returned with an automated reading attached,
so they are not a pilot-facing resource. Digests are scoped to the caller's company.
{% endhint %}

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| limit | number | Digests to return, newest first. Default 12, clamped to 1–60. |

#### Response

| Field | Type | Description |
|-------|------|-------------|
| digests | array | `FlightRemarkDigest` rows, newest period first |
| flights | object | Flights cited by any finding, keyed by flight id, so the list needs no follow-up requests |

Each `FlightRemarkDigest`:

| Field | Type | Description |
|-------|------|-------------|
| period_start / period_end | date | The day covered. Equal for daily digests; older rows may span a range |
| remarks_total | number | Every non-empty remark on confirmed flights that day |
| remarks_read | number | How many were actually read. Routine entries (`5T`, `NIL`, a repeated label) are filtered out before anything is read, so this is usually lower — it is what stops a digest implying coverage it did not have |
| findings_count | number | Findings in this digest |
| findings | array | See below |
| tallies | object | `by_aircraft` and `by_type` counts, computed from the records, not generated |
| model | string | The model that produced it, for traceability |
| error | string | Set when the day was only partly read (for example the provider was unreachable mid-run) |

Each finding:

| Field | Type | Description |
|-------|------|-------------|
| flight_id | string | Always a flight that was actually read — findings citing anything else are discarded before storage |
| type | string | `defect`, `safety` or `other` |
| quote | string | **Verbatim** substring of the remark. A quote that is not literally present in the remark is discarded rather than returned, so it can be trusted as the pilot's own words |
| note | string | One line on why it stood out |
| confidence | number | 0.0–1.0 |

```json
{
  "digests": [
    {
      "FlightRemarkDigest": {
        "id": 7,
        "period_start": "2026-08-23",
        "period_end": "2026-08-23",
        "remarks_total": 3,
        "remarks_read": 3,
        "findings_count": 2,
        "findings": [
          {
            "flight_id": "38b51b9a-dc40-4ea0-90af-bb8b9e7b502b",
            "type": "defect",
            "quote": "Nosewheel shimmy on the landing roll, got worse above 40 kt.",
            "note": "Pilot reported a nosewheel shimmy that worsened during the landing roll.",
            "confidence": 0.95
          }
        ],
        "tallies": { "by_aircraft": { "FL-BLY": 2 }, "by_type": { "defect": 1, "safety": 1 } },
        "model": "deepseek-v4-pro",
        "error": null
      }
    }
  ],
  "flights": {
    "38b51b9a-dc40-4ea0-90af-bb8b9e7b502b": { "id": "38b51b9a-...", "date": "2026-08-23", "aircraft": "FL-BLY" }
  }
}
```

#### Errors

| Code | Meaning |
|------|---------|
| 403 | `user_group_id` above 110 (Human Resources Manager and below) |

An installation with no AI processor configured simply has no digests; the endpoint
still answers `200` with an empty list.
