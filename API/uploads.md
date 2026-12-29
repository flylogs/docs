# Uploads

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

Manages file attachments within the app. Every file is tagged with a `model` (the kind of record it belongs to, for example `Aircraft`, `Flight` or `SafetyReport`) and a `foreign_key` (the id of that record). Files are stored under `files/{company_id}/{model}/{filename}`; photos also get a thumbnail prefixed with `thumb_`. The tag `TrainingCertificate` is reserved for the course completion certificates the platform makes: `sign`, `create` and `confirm` answer `403` for it.

There are two ways to upload a file:

| | Path | Size limit | Notes |
|---|------|-----------|-------|
| **Direct to storage** (preferred) | `Sign Upload` → `PUT` → `Complete Upload` | 2 GB | Bytes go straight to storage; no proxy limit |
| **Through the API** (legacy) | `Create Upload` (+ `Confirm Upload`) | 100 MB | Single request; still fully supported |

Dates: `created` is unix seconds with a decimal part (for example `"1788524764.5211"`); `expiration` is a `Y-m-d` date or `null`.

#### Access control

Any signed-in user may create an upload by either path. Uploads are scoped to the caller's company, which the server reads from the session — it is never taken from the request, so a client cannot write into another company's storage. `Complete Upload` and `Confirm Upload` additionally require the caller to be the user who started the upload. No plan gate applies to creating uploads in general (audit files need a premium or unlimited plan, see [Audits API, Files](audits.md#files)).

Role limits per endpoint:

| Endpoint | Who |
|----------|-----|
| List, View, Sign, Complete, Delete | every group |
| Download, Create, Confirm | every group except External Auditor (250) |
| Rename, Set Expiration | groups 1–170, 180 (Captain) and 300 (Mechanic). Above 170, only files they uploaded themselves (except the tags below) |
| Delete | above 170, only files they uploaded themselves (except the tags below) |
| Uploads Audit | Company Administrator (100) and Operations Manager (105) |

**External Auditors (`user_group_id` 250) are read-only on uploads**: `sign`, `complete` and `delete` answer `403 Auditors have read-only access.` (delete: `403 This file can not be deleted.`), except for the result files, finding evidence and checklist evidence of an audit they conduct (tags `Audit` / `AuditFinding` / `AuditCheckItem`, see [Audits API, Files](audits.md#files)). Their exception on listing is documented under `List Uploads`.

**Aircraft documents** (`model` `Aircraft`, `foreign_key` the aircraft id) and the aircraft certificate tags (`AircraftCertAirworthiness`, `AircraftCertRegistration`, `AircraftCertRadio`, `AircraftCertWeight`, `AircraftCertInsurance`, `AircraftCertAvionics`) are the exception on writes: `sign`, `create`, `confirm` (moving a file into the tag), `complete`, `rename`, `expiration` and `delete` require an aircraft editor — `user_group_id` 1, 100, 105, 110, 150 or 300, or one of that aircraft's own managers. Anyone else in the aircraft's company may list and download them but is refused on every write, including on a file they uploaded themselves. Upload denials answer `403 Uploads are not enabled for this session`; delete answers `403 This file can not be deleted.`; rename answers `404`, and expiration returns `[]`, the same as a missing file. The certificate tags accept only PDF files and photos (`400 Only PDF files or photos can be uploaded here.`), and a certificate file cannot be moved to another tag.

Other tags with their own rules:

| Tag | Rule |
|-----|------|
| `SessionClasswork`, `SessionJustification` | Students on a training session's roster see only their own files; the session's teachers and training managers see all. The student may delete their file until the deadline and until it is graded or decided; a reviewer always. These files cannot be moved to another tag. See [trainings.md](trainings.md) § Session Uploads. |
| `SessionStaff` | Only training managers and the session's or subject's teachers may list, add, rename or delete. |
| `ExamAttempt` | Only managers (`user_group_id` ≤ 135) and the Chief Pilot (150). |
| `FormResponse` | Follows the visibility of the custom form response; writable only while the response can still be edited. See [Custom Forms](custom-forms.md). |
| `UserCertificate` | A file kept as the record of a certificate's validity period cannot be deleted (`403 This file is kept as the record of a validity period and can not be deleted.`). Who may add, rename and delete files: see [Documents and certificates](#documents-and-certificates). |
| `Document` | See [Documents and certificates](#documents-and-certificates). |

#### Documents and certificates

Files of the company's documents (`model` `Document`, `foreign_key` the document id) and of personal certificates (`model` `UserCertificate`, `foreign_key` the certificate id) follow the company permissions of [Documents](documents.md#managing-the-library) and [Certificates](pilots.md#certificate-permissions), whoever uploaded the file:

| Tag | Add a file: `sign`, `complete`, `create`, `confirm` (moving a file into the tag) | `rename`, `expiration`, `delete` |
|-----|------------------------------------------------------------------------------------|----------------------------------|
| `Document` | `Document.manage`, on a document of the caller's company that is not deleted, or on the placeholder `new-document` used by [Upload Document](documents.md#upload-document) | `Document.manage` |
| `UserCertificate`, another user's certificate | `Certificate.edit`, on a certificate of a user of the caller's company | `Certificate.edit`, or the caller uploaded the file |
| `UserCertificate`, the caller's own certificate | Allowed, except while the company's `allow_pilot_edit_certificates` is off for a caller above `user_group_id` 150 whose role is not switched on under `Certificate.edit` | The same rule, and the caller uploaded the file or holds `Certificate.edit` |

* **Refusals when adding a file:** `403 You are not authorized to change this document` or `403 You are not authorized to change this certificate`. A document or certificate of another company is refused the same way, whatever the caller's role.
* **`complete` decides by the user who started the upload**, with that user's current role and company. A refused completion removes the file from storage.
* **Refusals on an existing file** answer as a missing file: `rename` `404`, `expiration` `[]`, `delete` `200` with `result: false` and `File not found`.
* The role limits in the table at the top of this page, the validity-period lock on certificate files and the External Auditor rule still apply.

---

## List Uploads

<mark style="color:blue;">`GET`</mark> `/uploads/index/{model}/{foreignKey}.json`

List the active uploads of one record, oldest first. Scoped to the caller's company. Paginated with named parameters: `/uploads/index/{model}/{foreignKey}/page:2/limit:50.json` (default 20 per page, maximum 100). A page past the end answers `404`.

{% hint style="info" %}
**Callers with `user_group_id` 250 (External Auditor)** requesting `model = UserCertificate` get every row's `url` and `thumb_url` omitted — they can see that a file exists but cannot open it. This exception is specific to `UserCertificate`; every other model is unaffected.
{% endhint %}

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| model | string | Tag of the record (e.g. `Aircraft`, `Flight`) |
| foreignKey | string | ID of the related record |

#### Pagination Headers

| Header | Description |
|--------|-------------|
| X-Total-Posts | Total number of uploads |
| X-Actual-Page | Current page |
| X-Paging-recs | Records on current page |
| X-Paging-limit | Page size |
| X-Paging-Prev-Page | `1` when a previous page exists, empty otherwise |
| X-Paging-Next-Page | `1` when a next page exists, empty otherwise |
| X-Number-Pages | Total number of pages |

#### Response

The body is a bare array:

```json
[
  {
    "Upload": {
      "id": "088c119d-e625-4e3f-824f-5dac4d168774",
      "user_id": 100,
      "filename": "preflight-photo.jpg",
      "display_name": "Preflight photo.jpg",
      "type": "photo",
      "mime": "image/jpeg",
      "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
      "model": "Aircraft",
      "size": 204800,
      "width": 1920,
      "height": 1080,
      "active": true,
      "expiration": null,
      "created": 1788524764.5211,
      "icon": "fa-image",
      "folder": "/files/5eb83b98-16a8-4e19-aa62-603bb22030ad/Aircraft/",
      "url": "https://.../files/5eb83b98-.../Aircraft/preflight-photo.jpg?Expires=...&Signature=...",
      "thumb_url": "https://.../files/5eb83b98-.../Aircraft/thumb_preflight-photo.jpg?Expires=...&Signature=...",
      "user_name": "Martha Smith"
    }
  }
]
```

| Field | Description |
|-------|-------------|
| `filename` | Stored file name (unique within the tag) |
| `display_name` | The name shown to people and used when the file is downloaded. Change it with `Rename Upload` |
| `type` | `photo`, `video`, `document`, `sound` or `other` |
| `url` / `thumb_url` | Signed, time-limited links to the file and its thumbnail |
| `user_name` | The uploader's full name, `null` when the user no longer resolves |

Rows tagged `SessionClasswork` or `SessionJustification` additionally carry `deadline` (unix, or `null`) and `late` (boolean) — see [trainings.md](trainings.md) § Session Uploads.

Rows tagged `SessionJustification` also carry `student_id` and `student_name` — the student the evidence is for: the student named on the justification that links the file (so a file a teacher filed on a student's behalf names the student, not the teacher), otherwise the uploader when they are on the session roster, otherwise `null` — and `can_delete` (boolean), whether `Delete Upload` would accept the caller's request.

Rows tagged `Audit`, `AuditFinding` or `AuditCheckItem` carry `can_delete` too. A record whose audit files the caller may not read answers `404`, as does a session that does not exist in the caller's company.

---

## View Upload

<mark style="color:blue;">`GET`</mark> `/uploads/view/{id}.json`

Full details of one upload, including the photo's EXIF data. Only the user who uploaded the file can view it this way (anyone else gets `404`); others use `List Uploads`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Upload UUID |

#### Response

```json
{
  "Upload": {
    "id": "088c119d-e625-4e3f-824f-5dac4d168774",
    "user_id": 100,
    "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "foreign_key": "35",
    "type": "photo",
    "model": "Aircraft",
    "mime": "image/jpeg",
    "size": 204800,
    "active": true,
    "filename": "preflight-photo.jpg",
    "display_name": "Preflight photo.jpg",
    "exif": { "Make": "Apple", "Model": "iPhone 15" },
    "expiration": null,
    "width": 1920,
    "height": 1080,
    "created": 1788524764.5211,
    "url": "https://...",
    "thumb_url": "https://..."
  }
}
```

---

## Download Upload

<mark style="color:blue;">`GET`</mark> `/uploads/download/{id}.json`

Answers `302` with a `Location` header pointing to a signed, time-limited link to the file. Scoped to the caller's company and to the same read rules as `List Uploads`; a file the caller may not read answers `404`.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Upload UUID |

---

## Sign Upload

<mark style="color:green;">`POST`</mark> `/uploads/sign.json`

Start a **direct-to-storage upload**. Returns a short-lived presigned URL that the client PUTs the file bytes to, without the file passing through the API server.

Prefer this over `Create Upload` for anything large: the bytes never traverse the API, so the 100 MB proxy limit that applies to `create.json` does not apply here. The maximum file size on this path is **2 GB**.

The flow is three steps:

1. `POST /uploads/sign.json` — returns `url`, `upload_id` and `content_disposition`.
2. `PUT` the raw file bytes to `url`. Send **no `Authorization` header**. When `content_disposition` is not empty, send it unchanged as the `Content-Disposition` header; send no other extra headers — the URL carries its own credentials, and any other header breaks the signature.
3. `POST /uploads/complete/{upload_id}.json` — verifies and activates the upload.

The presigned URL is valid for **15 minutes**. An upload that is signed but never completed is deleted automatically after 24 hours.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| filename | string | Yes | Original file name; used for the extension and as the `display_name` |
| mime | string | Yes | MIME type, validated against the supported types (see `Create Upload`) |
| size | integer | Yes | File size in bytes; must be ≤ 2 GB |
| model | string | Yes | Tag of the record (e.g. `Aircraft`) |
| foreign_key | string | Yes | ID of the related record |

#### Response

```json
{
  "result": true,
  "upload_id": "c27cad23-86f9-492a-815e-9b84dbfd6783",
  "url": "https://flylogscom.s3.eu-central-1.amazonaws.com/files/5eb83b98-.../Aircraft/1a2b_photo.jpg?X-Amz-Signature=...",
  "key": "files/5eb83b98-.../Aircraft/1a2b_photo.jpg",
  "expires": 1754745600,
  "content_disposition": "inline; filename=\"photo.jpg\"",
  "error": null
}
```

#### Errors

| Status | Condition |
|--------|-----------|
| 400 | Not a POST, missing parameters (`Missing POST params`), unsupported MIME type (`Unsuported file type`), invalid size, size above 2 GB (`File too large. Maximum upload size is 2 GB.`), or a non-PDF/non-photo file on an aircraft certificate tag |
| 403 | External Auditor outside their audits, a tag the caller may not add files to (`Uploads are not enabled for this session`), or a document or certificate the caller may not change (see [Documents and certificates](#documents-and-certificates)) |
| 404 | No signed-in user |

---

## Complete Upload

<mark style="color:green;">`POST`</mark> `/uploads/complete/{id}.json`

Verify and activate an upload that was signed with `Sign Upload` and PUT to storage. No request body.

The server confirms the object exists, takes its **real** size from storage (the size declared at sign time is only a hint), and inspects the file's leading bytes to check they are consistent with the declared MIME type. A file that fails verification is removed. The permission to add a file to the tag is checked again at this point.

For images, this call also extracts EXIF data and pixel dimensions and generates the thumbnail. A file attached to a safety report is recorded in the report's change history.

**Idempotent** — calling it again on an already-active upload returns the same record without reprocessing.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Upload UUID returned as `upload_id` by `Sign Upload` |

#### Response

```json
{
  "result": true,
  "file": {
    "id": "c27cad23-86f9-492a-815e-9b84dbfd6783",
    "filename": "1a2b_preflight-photo.jpg",
    "display_name": "preflight-photo.jpg",
    "type": "photo",
    "mime": "image/jpeg",
    "size": 204800,
    "active": true,
    "model": "Aircraft",
    "foreign_key": "35",
    "url": "https://...",
    "thumb_url": "https://..."
  },
  "error": null
}
```

#### Errors

| Status | Condition |
|--------|-----------|
| 400 | Object missing from storage, empty, above 2 GB, or its content does not match the declared type (or is not a PDF or photo on a certificate tag) |
| 403 | External Auditor outside their audits, or the caller may no longer add files to the tag or to that document or certificate |
| 404 | Upload not found, or it was started by another user |
| 405 | Not a POST request |

---

## Create Upload

<mark style="color:green;">`POST`</mark> `/uploads/create.json`

Upload a new file through the API server, as `multipart/form-data`. The file is saved with `active: false` and no tag until confirmed. When `active`, `model` and `id` are sent, the upload is confirmed in the same request.

This endpoint remains fully supported. Requests are subject to a **100 MB** limit imposed by the proxy in front of the API — use `Sign Upload` for larger files.

#### Supported MIME Types

| Type value | Accepted MIME types |
|------------|---------------------|
| `photo` | `image/png`, `image/jpeg`, `image/gif`, `image/bmp`, `image/tiff`, `image/heic`, `image/webp` |
| `video` | `video/mp4`, `video/quicktime`, `video/webm`, `video/mpeg`, `video/ogg`, `video/3gpp`, AVI, WMV, FLV, HLS |
| `document` | PDF, Word, Excel, PowerPoint (legacy and Open XML), `text/plain`, `text/csv`, `text/html`, `application/xml`, `application/octet-stream` |
| `sound` | `audio/mpeg`, `audio/mp4`, `audio/ogg`, `audio/wav`, `audio/webm`, AIFF, MIDI |
| `other` | ZIP and BZIP archives |

#### Request Body (multipart/form-data)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| file | file | Yes | File to upload |
| active | boolean | No | If `true`, confirm immediately (requires `model` and `id`) |
| model | string | No | Tag of the record (e.g. `Aircraft`) |
| id | string | No | Foreign key of the related record |
| acl | string | No | Storage ACL override, used with an immediate confirm |

#### Response

```json
{
  "result": true,
  "file": {
    "id": "c27cad23-86f9-492a-815e-9b84dbfd6783",
    "filename": "preflight-photo.jpg",
    "display_name": "preflight-photo.jpg",
    "type": "photo",
    "mime": "image/jpeg",
    "size": 204800,
    "active": false,
    "model": null,
    "foreign_key": null
  },
  "error": null
}
```

When the file is refused, `result` is `false` and `error` says why: `EMPTY` (no file), `Unsuported file type`, the upload error reported for the file, or `Unknown error`. A body that is missing or over the size limit answers `400` (`Missing POST params` / `File too large. Maximum upload size is …`). An immediate confirm on a tag the caller may not add files to answers `403 Uploads are not enabled for this session`.

---

## Confirm Upload

<mark style="color:green;">`POST`</mark> `/uploads/confirm/{id}.json`

Confirm a file uploaded with `Create Upload`: moves it to its final location under the given tag and sets `active: true`. Can also move an already-active file to another record. The upload must have been made by the caller.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Upload UUID to confirm |

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| model | string | Yes | Tag of the record (e.g. `Flight`) |
| foreign_key | string | Yes | ID of the related record |

#### Response

```json
{
  "result": true,
  "Upload": {
    "id": "c27cad23-86f9-492a-815e-9b84dbfd6783",
    "filename": "preflight-photo.jpg",
    "display_name": "preflight-photo.jpg",
    "active": true,
    "model": "Flight",
    "foreign_key": "8a1f3c2e-5b7d-4e9a-a1b2-c3d4e5f6a7b8"
  }
}
```

`result` is `false` when `model` or `foreign_key` is missing.

#### Errors

| Status | Condition |
|--------|-----------|
| 400 | Invalid `model`, or a non-PDF/non-photo file moved to an aircraft certificate tag |
| 403 | `This file can not be reassigned.` — the file is a session submission, a form response file, an aircraft certificate file, or an audit file the caller may not remove. `Uploads are not enabled for this session` — the caller may not add files to the target tag. `You are not authorized to change this document` / `this certificate` — see [Documents and certificates](#documents-and-certificates) |
| 404 | Upload not found, or it was made by another user |
| 405 | Not a POST request |

---

## Rename Upload

<mark style="color:green;">`POST`</mark> `/uploads/rename/{id}.json`

Change the name shown for a file (`display_name`). The stored file does not move and existing links keep working; later downloads save under the new name.

Groups 1–170, 180 and 300; above 170, only files the caller uploaded. The tag rules above apply (aircraft files, session staff files, form responses, audit files, [documents and certificates](#documents-and-certificates)).

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| display_name | string | Yes | New name. Cleaned of path and control characters |

#### Response

```json
{
  "result": true,
  "file": {
    "id": "c27cad23-86f9-492a-815e-9b84dbfd6783",
    "filename": "preflight-photo.jpg",
    "display_name": "Walkaround before departure.jpg",
    "model": "Aircraft",
    "foreign_key": "35",
    "active": true
  },
  "error": null
}
```

#### Errors

| Status | Condition |
|--------|-----------|
| 400 | `display_name` missing (`Missing POST params`) or empty after cleaning (`The name can not be empty.`) |
| 403 | External Auditor outside their audits |
| 404 | File not found in the company, not the caller's own (above 170), a tag the caller may not change, or a document or certificate file the caller may not change |
| 405 | Not a POST request |

---

## Set Upload Expiration

<mark style="color:green;">`POST`</mark> `/uploads/expiration/{id}.json`

Set or clear the expiration date of an upload. Groups 1–170, 180 and 300; groups up to 170 (Flight Instructor and above) can update any upload in the company, 180 and 300 only their own. Files of documents and certificates follow [Documents and certificates](#documents-and-certificates) instead.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Upload UUID |

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| expiration | string\|timestamp | Yes | Date string or Unix timestamp, stored as a date. Send empty to clear. |

#### Response

```json
{
  "Upload": {
    "filename": "insurance-2026.pdf",
    "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
    "model": "AircraftCertInsurance",
    "foreign_key": "35",
    "user_id": 100,
    "expiration": "2027-01-01"
  }
}
```

A file that does not exist, is not the caller's (above 170), has a tag the caller may not change, or is a document or certificate file the caller may not change returns `[]`. External Auditors outside their audits get `403`.

---

## Delete Upload

<mark style="color:red;">`GET`</mark> `/uploads/delete/{id}.json`

Delete an upload and remove the file from storage. Groups up to 170 (Flight Instructor and above) can delete any upload in the company; others only their own. Session submissions, session staff files, aircraft files and the files of [documents and certificates](#documents-and-certificates) follow the tag rules above whoever uploaded them. Deleting a file attached to a safety report is recorded in the report's change history; deleting the last evidence of a justified absence can turn the absence back to unjustified (`attendance_reverted`).

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Upload UUID |

#### Response

```json
{
  "result": true,
  "message": "File deleted",
  "id": "c27cad23-86f9-492a-815e-9b84dbfd6783",
  "filename": "preflight-photo.jpg",
  "attendance_reverted": false
}
```

A file that is not found (or not the caller's own) answers `200` with `result: false`, `message: "File not found"` and `filename: null`.

#### Errors

| Status | Condition |
|--------|-----------|
| 403 | `This file can not be deleted.` (External Auditor outside their audits, a tag the caller may not change, a session submission past its deadline or already graded), or `This file is kept as the record of a validity period and can not be deleted.` |

---

## Uploads Audit

<mark style="color:blue;">`GET`</mark> `/manager/uploads/audit.json`

Every file of the company, with the record each one belongs to, filters, a search and storage totals. Company Administrator (100) and Operations Manager (105) only; anyone else gets `403`.

#### Named Parameters

Sent as `/manager/uploads/audit/type:photo/page:2.json`.

| Parameter | Description |
|-----------|-------------|
| model | Only files of this tag |
| type | `photo`, `video`, `document`, `sound` or `other` |
| user_id | Only files uploaded by this user |
| active | `true`/`1` for active files, `false`/`0` for files never completed or confirmed |
| from / to | Upload time range: unix seconds, or a `Y-m-d` day (UTC). `to` is exclusive for unix values; a `Y-m-d` value includes that whole day |
| q | Search in the file name, the uploader's name and the label of the linked record |
| sort_by | `created` (default), `size` or `filename` |
| sort_dir | `desc` (default) or `asc` |
| limit | Per page, default 25, maximum 100 |
| page | Page number |

#### Response

```json
{
  "uploads": [
    {
      "Upload": {
        "id": "bd9cf1d4-1d14-412b-b59d-1d3ad868d231",
        "user_id": 3,
        "filename": "lesson-1-briefing.png",
        "display_name": "Lesson 1 briefing.png",
        "type": "photo",
        "mime": "image/png",
        "model": "TrainingSubjectLesson",
        "foreign_key": "0831d9ba-e491-4d51-878e-6088477c2d80",
        "size": 1329160,
        "active": true,
        "expiration": null,
        "created": 1791711384.3033,
        "company_id": "5eb83b98-16a8-4e19-aa62-603bb22030ad",
        "url": "https://...",
        "thumb_url": "https://...",
        "record_label": "Lesson: Lesson 1",
        "record_found": true
      },
      "User": { "id": 3, "UserDetail": { "id": 3, "name": "Martha", "surname": "Smith" } }
    }
  ],
  "paginate": { "page": 1, "current": 25, "count": 64, "prevPage": false, "nextPage": true, "pageCount": 3, "limit": 25 },
  "stats": {
    "total_count": 64,
    "total_size_bytes": 91466713,
    "by_type": {
      "photo": { "count": 64, "size_bytes": 91466713 },
      "video": { "count": 3, "size_bytes": 12623125 },
      "document": { "count": 128, "size_bytes": 263610496 },
      "sound": { "count": 0, "size_bytes": 0 },
      "other": { "count": 0, "size_bytes": 0 }
    },
    "orphaned_count": 0
  }
}
```

| Field | Description |
|-------|-------------|
| `record_label` | Readable name of the linked record (for example `Lesson: Lesson 1`), or a fallback built from the tag and id |
| `record_found` | `false` when the linked record no longer exists or the tag is not recognised — the client should not link to it |
| `stats.total_count` / `total_size_bytes` | Files matching every filter |
| `stats.by_type` | Count and size per type, with every filter except `type` |
| `stats.orphaned_count` | Files never completed or confirmed, with every filter except `active` |
