# Hazard Suggestions

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

The Hazard Suggestions endpoints back the **Possible hazards** section of the **Remark Findings** page and the **Suggested hazard** in the **Linked hazards** card of a safety report. Once a night Flylogs proposes hazards from safety reports that are not yet linked to a hazard, and from safety-relevant flight remarks. Each proposal is either a **new** hazard or a **link** to a hazard already in the log. **Nothing is created or linked until a manager accepts a suggestion.** End-user description: [Flight remark findings](../sms/flight-remark-findings.md#possible-hazards), [Hazard log](../sms/hazard-log.md). Hazards themselves: [Safety Assurance](safety-assurance.md).

Suggestions are generated automatically from text patterns and AI. They can be wrong or incomplete, so show them to a person who reviews each one before acting. The endpoints below read and decide suggestions. Only [Analyse one report](#analyse-one-report) generates one, for a single report.

Generation is **off by default** per company: it sends the text of the company's safety reports and remark findings to an AI processor, so a manager must switch on `ai_hazard_suggestions` in the company settings first (**Company settings → General → Safety management**; `data[CompanySetting][ai_hazard_suggestions]=1` on `/manager/companies/settings.json`). The list returns the current value as `enabled`.

Every endpoint requires a **premium** or **unlimited** company plan. On any other plan the call fails with `400` and the message `Not a premium account`.

---

## Access Control

| Who | List, report suggestions | Analyse one report | Accept | Dismiss |
|-----|------|------|--------|---------|
| Manager: a role that holds the company permission `Safety.manage` (see [Safety Assurance](safety-assurance.md#access-control)) | yes | yes | yes | yes |
| Auditor: `user_group_id` = 250 | `403` (`Auditors have read-only access.`) | `403` | `403` | `403` |
| Everyone else | `403` | `403` | `403` | `403` |

* Auditors are rejected first, then the plan is checked, then the role.
* A suggestion of another company, or one that does not exist, is `404`.
* The list never includes who wrote a cited report. Reports are returned by number, name and status only.
* The AI is never sent reporter names or ids.

---

## List suggestions

<mark style="color:blue;">`GET`</mark> `/safety_hazard_suggestions/index.json`

#### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `status` | string | `pending` | `pending`, `accepted` or `dismissed`. Any other value means `pending`. |

#### Response

Newest first. An empty array when there is nothing to show (including before the first nightly run). `pending` returns every pending suggestion; `accepted` and `dismissed` return the 200 most recent.

```json
{
  "suggestions": [
    {
      "id": "6f1c0a52-3b7e-4c0e-9a4d-0a1b2c3d4e5f",
      "kind": "new",
      "hazard": null,
      "title": "Unmarked work vehicle on the apron at dusk",
      "description": "Two reports describe a vehicle without lights crossing the apron near the fuel point.",
      "department_id": 2,
      "reports": [
        { "id": "…", "idn": "2026/00014", "name": "Vehicle on apron", "status": "open" }
      ],
      "remark_refs": [
        { "ref": "R1", "digest_id": "…", "flight_id": "…", "quote": "vehicle crossed without lights", "flight_date": "2026-11-03", "aircraft": "EC-ABC" }
      ],
      "quote": "vehicle crossed without lights",
      "confidence": 0.82,
      "status": "pending",
      "decided_by_name": null,
      "decided_at": null,
      "created_hazard": null,
      "created": 1794268800
    }
  ],
  "enabled": true
}
```

| Field | Description |
|-------|-------------|
| `kind` | `new` (propose a hazard) or `link` (link the cited reports to an existing hazard). |
| `hazard` | For `kind=link`: `{ "id", "idn", "title", "status" }` of the target hazard, or `null` when it no longer exists. A `closed` or `null` target cannot be accepted (`hazard_unavailable`). Always `null` for `new`. |
| `department_id` | Suggested `safety_report_department_id`, or `null`. |
| `reports` | The cited reports that are still live (not drafts, not deleted): `id`, `idn`, `name`, `status`. |
| `remark_refs` | Cited flight remarks: `ref`, `digest_id`, `flight_id`, verbatim `quote`, and the flight's `flight_date` (`YYYY-MM-DD`) and `aircraft` registration (both `null` when the flight is no longer found in the company). |
| `quote` | A passage copied verbatim from the cited text. |
| `confidence` | 0.5 to 1. Suggestions below 0.5 are discarded and never stored. |
| `decided_by_name`, `decided_at` | Set once accepted or dismissed (`decided_at` is a Unix timestamp). |
| `created_hazard` | `{ "id", "idn" }` of the hazard an accepted suggestion produced or linked to, otherwise `null`. |
| `created` | Unix timestamp. |
| `enabled` | Top level: `true` when the company switched AI hazard suggestions on, `false` otherwise (default). No new suggestions are generated while `false`. |

---

## Suggestions of one report

<mark style="color:blue;">`GET`</mark> `/safety_hazard_suggestions/report/{reportId}.json`

The pending suggestions that cite this report (same fields as [List suggestions](#list-suggestions)), whether generation is switched on, and what the report page may do next.

```json
{ "suggestions": [], "enabled": true, "state": "ready" }
```

| `state` | Meaning |
|---------|---------|
| `ready` | The report can be analysed: call [Analyse one report](#analyse-one-report). |
| `linked` | A hazard is already linked to the report. |
| `known` | A pending or dismissed suggestion already cites the report. |
| `done` | The report was already analysed on its own. It is not analysed again. |
| `disabled` | AI hazard suggestions are off for the company. |
| `unavailable` | No AI processor is configured on the server. |

A report of another company, a draft, a deleted report or a follow-up statement answers `404`.

---

## Analyse one report

<mark style="color:green;">`POST`</mark> `/safety_hazard_suggestions/analyse/{reportId}.json`

Sends the text of this one report (never the reporter) and the company's open hazards to the AI processor. At most one suggestion is stored, as `pending`, citing this report. It is a `new` hazard or a `link` to an open hazard. It runs **once per report**, and only when `state` is `ready`. Otherwise nothing is sent and the call answers with the current `state`. The call can take up to about 45 seconds. The nightly run skips the report afterwards.

#### Response

The same body as [Suggestions of one report](#suggestions-of-one-report), plus:

| Field | Description |
|-------|-------------|
| `result` | `true` when the report was analysed (even when no hazard was found). |
| `status` | `ok`; a `state` value when nothing was sent; `busy` when another request is analysing the report at that moment; `error` when the AI processor failed (the report can be analysed again later); `unavailable` when no AI processor is configured. |

```json
{ "result": true, "status": "ok", "suggestions": [ { "id": "…", "kind": "new", "title": "Unclear runway crossing clearance and holding point guidance", "…": "…" } ], "enabled": true, "state": "known" }
```

`405` for a method other than POST.

---

## Accept a suggestion

<mark style="color:green;">`POST`</mark> `/safety_hazard_suggestions/accept/{id}.json`

* `kind=new`: creates a hazard prefilled from the suggestion and links every cited report that is still live. The hazard is recorded with source `report` when at least one report was linked, otherwise `manual`. When every report to be linked has the same classification, the hazard's `type` (`OCCURRENCE` / `INFORMATION`) is set to it. When there is no report to link (remark-only suggestion) and no `description` is sent, the description is the suggestion's text followed by each cited remark quote with its flight date, aircraft and flight id.
* `kind=link`: links the cited reports that are still live and not yet linked to the target hazard.

The whole decision runs in one transaction, so a double click decides once: the second call answers `already_decided`.

#### Body (all optional, used for `kind=new` only)

Send as form data or JSON. Any field overrides the suggestion's prefill.

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Up to 255 characters. Must not be empty after trimming. |
| `description` | string | Hazard description. |
| `safety_report_department_id` | integer | A department of the company. |
| `risk_probability` | string | Initial probability slug (see [Safety Assurance](safety-assurance.md#identifiers)). |
| `risk_severity` | string | Initial severity slug. |

For `kind=link` the body is ignored.

#### Response

```json
{ "result": true, "hazard": { "id": "…", "idn": "HZ-2026-007" }, "linked": 2 }
```

`linked` is the number of reports newly linked by this call.

---

## Dismiss a suggestion

<mark style="color:green;">`POST`</mark> `/safety_hazard_suggestions/dismiss/{id}.json`

| Field | Type | Description |
|-------|------|-------------|
| `reason` | string, optional | Up to 255 characters. An empty string is stored as no reason. |

Dismissed suggestions are not proposed again for the same reports.

#### Response

```json
{ "result": true }
```

---

## Errors

Decision conflicts answer `400` with a machine-readable `error` code next to the human `message`:

```json
{ "result": false, "message": "This suggestion has already been decided.", "error": "already_decided" }
```

| `error` | Endpoint | Meaning |
|---------|----------|---------|
| `already_decided` | accept, dismiss | The suggestion is no longer `pending` (decided by someone else or by an earlier click). |
| `nothing_to_link` | accept (`link`) | None of the cited reports can be linked any more: deleted, drafts, or already linked to that hazard. |
| `hazard_unavailable` | accept (`link`) | The target hazard was deleted or closed since the suggestion was made. |

Other failures use the usual statuses: `400` with a `message` for a bad value (empty title, reason longer than 255 characters, invalid field), `403` for role, `404` for an unknown suggestion or report, `405` for a method other than POST on accept, dismiss and analyse.
