---
audience: [developers]
plan: api
---

# Documents

> Role names and `user_group_id` values are listed in [User groups](users.md#user-groups).

The Document Library holds the company's manuals, procedures and notices, filed in folders, each with one or more file versions. Every role can open the library. What a user sees depends on their group:

* **`user_group_id` ≤ 105** (Company Administrator, Operations Manager) see every document of the company.
* **Above 105** a user sees the documents addressed to their user group (pilots only when the document is `flying_only`), the documents that name them as a recipient, and the documents they uploaded themselves. A document whose publish date (`created`) is still in the future is hidden from them until that day.

Dates on documents and folders (`created`, `modified`, `expiration`) are unix timestamps returned as strings. `read_by` is a company calendar day, `YYYY-MM-DD`.

### Managing the library

Managing the library follows the [company permission](company.md#company-permissions) `Document.manage`, which a company sets per role in **Settings → Permissions**: adding, editing and deleting documents, publishing and deleting versions (here and through [Uploads](uploads.md#documents-and-certificates)), creating, editing and deleting folders, sending reminders, and the `DocumentDownload`, `remainingusers` and `DocumentReceiptFrom` blocks of [View Document](#view-document).

* **Holders.** `user_group_id` 1, 100 and 105 always. While the company has not set it: 110, 120, 130, 135 and 150. It can be set for those five. Crew Scheduling (140) and Flight Dispatcher (145) do not hold it.
* **View Document** leaves out `DocumentDownload`, `remainingusers` and `DocumentReceiptFrom` for a caller without it.
* **Statistics are a fixed rule.** [Document Statistics](#document-statistics) and [User Document Breakdown](#user-document-breakdown) are for `user_group_id` 1 to 135, whatever `Document.manage` says.
* **One role per check.** The key is checked by the caller's `user_group_id`.

A caller without `Document.manage` gets `403`:

| Endpoint | Message |
|----------|---------|
| `/documents/add.json` and `/documents/edit/{id}.json` (the `GET` form options too), `/documents/upload.json`, `/documents/delete/{id}.json`, `/documents/deletefile/{uploadId}.json`, `/documents/delete_folder/{id}.json` | `Not authorized`, before the request is read |
| `POST /documents/folder.json` | `You are not authorized to manage document folders` (reading a folder stays open) |
| `POST /documents/remind/{id}.json` | `You are not authorized to send document reminders` |

The ACL is checked first: roles it does not admit to an action get its `403` before this check.

## List Documents

<mark style="color:blue;">`GET`</mark> `/documents.json`

Documents in the Main Folder (the root, outside any folder).

<mark style="color:blue;">`GET`</mark> `/documents/index/folder:{folderId}.json`

Documents in one folder. An unknown folder, or a folder of another company, falls back to the Main Folder.

#### Named Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| folder | string | Folder ID to browse |
| search | string | Match on the document name, across **all** folders (the `folder` filter is dropped) |
| page | int | Page number. Up to 100 documents per page, ordered by name |

The folder tree itself is not part of this response: read it from [List Folders](#list-folders).

#### Response

```json
{
  "documents": [
    {
      "Document": {
        "id": "a1b2c3d4-…",
        "company_id": "5eb83b98-…",
        "document_folder_id": "",
        "user_id": "100",
        "name": "Safety Policy",
        "description": "<p>Company safety policy</p>",
        "deleted": false,
        "download": true,
        "flying_only": false,
        "requires_receipt": true,
        "read_by": "2026-12-15",
        "expiration": null,
        "created": "1717200000",
        "modified": "1736500000",
        "receipt_from_me": true
      },
      "Upload": [
        {
          "id": "e5f6…",
          "company_id": "5eb83b98-…",
          "active": true,
          "type": "document",
          "user_id": "100",
          "filename": "20260601_1200_safety-policy.pdf",
          "display_name": "safety-policy.pdf",
          "model": "Document",
          "foreign_key": "a1b2c3d4-…",
          "size": "2456789",
          "mime": "application/pdf",
          "expiration": null,
          "exif": false,
          "caption": "Revision 3.2",
          "width": null,
          "height": null,
          "created": "1717200000",
          "modified": "1717200000",
          "icon": "fa-file-pdf",
          "folder": "/files/5eb83b98-…/Document/",
          "url": "https://…",
          "User": {
            "id": "100",
            "UserDetail": { "name": "Ada", "surname": "Lovelace", "id": "100" }
          },
          "DocumentDownload": [
            { "id": "300", "created": "1717300000" }
          ]
        }
      ]
    }
  ],
  "folder": {
    "DocumentFolder": {
      "id": "",
      "name": "Main Folder",
      "description": ""
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `Upload` | The latest active version only (one entry, or empty when the document has no file). |
| `Upload[].DocumentDownload` | The caller's own read of that version: one entry when they have opened it, empty when not. |
| `Document.receipt_from_me` | `true` when the caller owes a read receipt for this document (see [Who owes a read receipt](#who-owes-a-read-receipt)). |
| `folder` | The folder being listed. In a folder, the full folder row (`id`, `company_id`, `document_folder_id`, `name`, `description`, `created`, `modified`). |

---

## List Folders

<mark style="color:blue;">`GET`</mark> `/documents/folders.json`

Every document folder of the company, as a flat array ordered by name. Build the tree from `document_folder_id` (empty = a root folder). Open to every role.

#### Response

```json
[
  {
    "DocumentFolder": {
      "id": "7e1f…",
      "company_id": "5eb83b98-…",
      "document_folder_id": "",
      "name": "Operations Manual",
      "description": "OM Parts A-D",
      "created": "1725374366",
      "modified": "1775297809"
    }
  }
]
```

---

## View Document

<mark style="color:blue;">`GET`</mark> `/documents/view/{id}.json`

Retrieve a single document with its folder and every active file version, newest first.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Document ID |

A user above group 150 can open the document only when it is addressed to them: their user group (pilots only on a `flying_only` document, unless they are in group 170 or below) or them by name. Whether they also owe a read receipt is a separate question, answered by `Document.receipt_from_me` (see [Who owes a read receipt](#who-owes-a-read-receipt)).

Opening the document does not record a read: the client calls [Mark as Read](#mark-as-read) when the user opens a version's file.

#### Response

```json
{
  "document": {
    "Document": {
      "id": "a1b…",
      "name": "Safety Notice 12-26",
      "flying_only": true,
      "requires_receipt": true,
      "read_by": "2026-12-01",
      "read_by_passed": false,
      "receipt_from_me": false,
      ...
    },
    "DocumentFolder": { "id": "7e1f…", "name": "Operations Manual", ... },
    "DocumentRecipient": [
      { "id": "120910", "document_id": "a1b…", "user_group_id": "190", "user_id": null, "created": "1795120272", "UserGroup": { "id": "190", "name": "Pilot" }, "User": [] },
      { "id": "120911", "document_id": "a1b…", "user_group_id": null, "user_id": "805", "created": "1795120272", "UserGroup": [], "User": { "id": "805", "UserDetail": { "name": "Ada", "surname": "Lovelace" } } }
    ],
    "DocumentReceiptFrom": { "user_group_id": [150, 170], "user_id": [] },
    "Upload": [
      { "id": "e5f6…", "caption": "Revision 14", "mime": "application/pdf", "url": "https://…", "User": { ... }, "DocumentDownload": [ { "created": "1795200000" } ], ... }
    ],
    "DocumentDownload": [
      {
        "DocumentDownload": { "id": "1652", "document_id": "a1b…", "upload_id": "e5f6…", "user_id": "805", "created": "1795200000" },
        "User": { "id": "805", "user_group_id": "190", "UserGroup": { "id": "190", "name": "Pilot" }, "UserDetail": { "name": "Ada", "surname": "Lovelace" } }
      }
    ]
  },
  "remainingusers": [
    {
      "User": { "id": 805, "reminded_at": 1795110734 },
      "UserDetail": { "name": "Ada", "surname": "Lovelace" },
      "UserGroup": { "name": "Flight Dispatcher" }
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `Document.requires_receipt` | `false` = the document is distributed but requests no read receipt (reference material). |
| `Document.read_by` | Company calendar day (`YYYY-MM-DD`) by which the latest version must be read, or `null`. |
| `Document.read_by_passed` | `true` once `read_by` is before today on the company calendar: every pending receipt is overdue. |
| `Document.receipt_from_me` | `true` when the caller owes a read receipt for this document: they are a recipient, they are in the receipt pool, and the document requests a receipt. Also returned per document by `GET /documents.json`. |
| `DocumentRecipient[]` | One row per recipient: a user group (`user_group_id`) **or** a named person (`user_id`). Above group 150 only the caller's own rows are returned. |
| `DocumentReceiptFrom` | Callers holding `Document.manage` only: who the read receipt is requested from, as `user_group_id` and `user_id` lists. Both empty = every recipient. See [Who owes a read receipt](#who-owes-a-read-receipt). |
| `DocumentFolder` | The folder the document is filed in; every field `null` for the Main Folder. |
| `Upload[]` | Every active version, newest first. `Upload[].DocumentDownload` holds the caller's first read of that version, or is empty. |
| `DocumentDownload[]` | Callers holding `Document.manage` only: everyone who has opened the latest version, with their group and name. |
| `remainingusers` | Callers holding `Document.manage` only: who in the receipt pool has not opened the latest version. Same pool as [Document Statistics](#document-statistics). Empty when `requires_receipt` is `false`. `User.reminded_at` is the unix time of the last reminder about this document, or `null`. |

#### Errors

| Status | When |
|--------|------|
| `404` | Unknown document, a document of another company, a document not addressed to the caller ("You are not authorized to view this document"), or a deleted document ("The document (…) has been deleted"). |

#### Who owes a read receipt

Two lists on a document answer two different questions:

* **Recipients** (`DocumentRecipient`) decide who may **open** the document.
* **Receipt from** (`DocumentReceiptFrom`) decides who **owes a read receipt** for it, as a subset of the recipients. It holds the same two kinds of row: user groups and named people.

A user owes a receipt when the document has `requires_receipt` = `true`, the user is a recipient, and either `DocumentReceiptFrom` is empty (every recipient owes one) or the user belongs to one of its groups or is named in it. A row that does not match any recipient brings nobody in: a user outside the recipients can never owe a receipt. Membership of a receipt group ignores `flying_only`, which has already narrowed the recipients.

This one pool drives `remainingusers`, [Remind Pending Readers](#remind-pending-readers), the 1st/16th reminder, [Document Statistics](#document-statistics), [User Document Breakdown](#user-document-breakdown) and `receipt_from_me`. The new-version notification still goes to every recipient; only the people in the pool are told the read-by date.

Example: a procedure every student pilot must be able to open, acknowledged by the instructors and post holders only. Recipients: groups 150, 170 and 200. Receipt from: groups 150 and 170.

---

## Mark as Read

<mark style="color:blue;">`GET`</mark> `/documents/read/{uploadId}.json`

Record that the caller has opened one version (upload) of a document. This read is what the read receipts count. Call it when the user opens the file. Open to every role.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| uploadId | string | ID of the version (`Upload.id`) that was opened |

#### Response

```json
{ "result": true }
```

`result` is `true` when the read was recorded now, and `false` when the caller had already read this version (nothing changes). `404` when the upload is not a document file of the caller's company, or when the document has been deleted.

---

## Most Read Documents

<mark style="color:blue;">`GET`</mark> `/documents/top_downloads.json`

The 5 documents opened by the most people over the last 90 days. Each person counts once per version, so the figure is readers, not downloads. Only documents the caller may see are ranked (same rule as [List Documents](#list-documents)). Open to every role.

#### Response

```json
{
  "topDownloads": [
    { "id": "a1b…", "name": "Operations Manual", "downloads": 42 },
    { "id": "c4d…", "name": "Safety Notice 11-26", "downloads": 17 }
  ]
}
```

---

## Upload Document

<mark style="color:green;">`POST`</mark> `/documents/add.json`

Create a new document with its first file version.

> **Access:** `Document.manage` (see [Managing the library](#managing-the-library)). The same permission applies to editing, new versions, deleting documents and folder management; other callers get `403 Not authorized`.

The file reaches the API in one of two ways:

* **Direct upload (recommended, up to 2 GB).** Send the file through [Sign Upload](uploads.md#sign-upload) with `model` = `Document` and `foreign_key` = `new-document`, PUT it, call [Complete Upload](uploads.md#complete-upload), then post `data[Document][upload_id]` here. The upload must be your own, finished, and signed for `new-document`.
* **Multipart.** Post the file itself as `data[Document][file]` (`multipart/form-data`). This path is limited by the server's request size.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `data[Document][name]` | string | Yes | Document name |
| `data[Document][description]` | string | No | Rich text (HTML), cleaned on save |
| `data[Document][upload_id]` | string | One of these two | ID of a finished direct upload |
| `data[Document][file]` | file | One of these two | The file (multipart) |
| `data[Document][caption]` | string | No | Version label. Defaults to the file name |
| `data[Document][document_folder_id]` | string | No | Folder ID; empty = Main Folder. Must be a folder of your company (`404` otherwise) |
| `data[Document][created]` | date | No | Publish date (any date `strtotime` reads). Users above group 105 see the document from this date. Default: now |
| `data[Document][expiration]` | date | No | Expiry date of the document |
| `data[Document][flying_only]` | `1` / `0` | No | Group recipients see it only when they are pilots. Default `0` |
| `data[Document][download]` | `1` / `0` | No | The apps offer a download button only when `1`. Default `1`. The file URL is returned either way |
| `data[Document][notify]` | `1` / `0` | No | Send the recipients an in-app, push and e-mail message about the new document (the uploader is left out) |

Plus the read-receipt and recipient fields below.

#### Response

```json
{
  "result": true,
  "message": "The new document was created.",
  "document": { "Document": { "id": "a1b…", "name": "Safety Policy", "created": "1795200000", ... } }
}
```

#### Errors

Failures answer with an error status and `{"result": false, "message": "…"}`:

| Status | Message |
|--------|---------|
| `400` | `The file is too large to be uploaded. Please try again with a smaller file.` (the request body was over the server limit) |
| `400` | `No file uploaded or there was an upload error. Please, try again.` |
| `400` | `File upload not found.` / `The file upload has not finished. Please, try again.` / `This file can not be attached to this document.` (direct upload) |
| `400` | `The document could not be created. Please, try again.` (for example an empty name) |
| `500` | `The new document could not be created.` (the file could not be attached; the document is not kept) |

#### Form options

<mark style="color:blue;">`GET`</mark> `/documents/add.json`

```json
{
  "usergroups": { "100": "Company Administrator", "190": "Pilot", ... },
  "folders": { "7e1f…": " - Operations Manual" },
  "users": [ { "id": 805, "name": "Ada", "surname": "Lovelace", "user_group_id": 190, "group_name": "Pilot", "pilot": true } ]
}
```

#### Read-receipt and recipient fields

These fields are accepted by `POST /documents/add.json` (multipart) and `POST /documents/edit/{id}.json`:

| Field | Type | Description |
|-------|------|-------------|
| `data[Document][requires_receipt]` | `1` / `0` | Request a read receipt from every recipient. Default `1`. |
| `data[Document][read_by]` | `YYYY-MM-DD` | Read-by date; empty clears it. Anything that is not a real calendar date is stored as no date. |
| `data[DocumentRecipient][user_group_id][]` | int | Recipient user groups. |
| `data[DocumentRecipient][user_id][]` | int | Named recipients. Only users of your company are kept; others are ignored. |
| `data[DocumentReceiptFrom][user_group_id][]` | int | Request the read receipt only from the recipients in these groups. |
| `data[DocumentReceiptFrom][user_id][]` | int | Request the read receipt only from these recipients. Only users of your company are kept. |

At least one group or one named person is expected as recipient. Both `DocumentReceiptFrom` lists empty (or never sent) = the receipt is requested from every recipient, which is how every document published before this setting behaves. On edit, each of the four lists replaces its stored rows **only when it is sent**: posting recipient groups without `user_id` keeps the named people, posting the recipients without `DocumentReceiptFrom` keeps who the receipt is requested from, and so on. To go back to every recipient, send both `DocumentReceiptFrom` lists empty (`data[DocumentReceiptFrom][user_group_id]=` and `data[DocumentReceiptFrom][user_id]=`, or `[]` in a JSON body). A field of `Document` that is not sent keeps its stored value.

`POST /documents/upload.json` (new version) also accepts `data[Upload][read_by]`, which replaces the document's read-by date when present.

`GET /documents/add.json` and `GET /documents/edit/{id}.json` return, besides `usergroups` and `folders`, a `users` list of the people that can be named (`id`, `name`, `surname`, `user_group_id`, `group_name`, `pilot`). The edit response gives the stored named people as `document.RecipientUser` (user ids); `document.DocumentRecipient` stays the list of group ids; `document.DocumentReceiptFrom` gives who the receipt is requested from in the shape it is posted (`{"user_group_id": [150, 170], "user_id": []}`).

---

## Edit Document

<mark style="color:blue;">`GET`</mark> `/documents/edit/{id}.json`

The document as stored, for an edit form, plus `usergroups`, `folders` and `users` (see [Form options](#form-options)). Here `Document.created` and `Document.expiration` come back as `YYYY-MM-DD`, `DocumentRecipient` is a flat list of group ids and `RecipientUser` a list of named user ids.

```json
{
  "document": {
    "Document": { "id": "a1b…", "name": "Safety Policy", "created": "2026-06-01", "expiration": null, "flying_only": false, "requires_receipt": true, "read_by": "2026-12-15", ... },
    "DocumentRecipient": ["150", "170"],
    "RecipientUser": [805],
    "DocumentReceiptFrom": { "user_group_id": [], "user_id": [] },
    "Upload": [ ... ]
  },
  "usergroups": { ... },
  "folders": { ... },
  "users": [ ... ]
}
```

<mark style="color:green;">`POST`</mark> `/documents/edit/{id}.json`

Change the document's details and recipients. Accepts the `data[Document]` fields of [Upload Document](#upload-document) except the file, plus the read-receipt and recipient fields above. A `created` that is missing or unreadable keeps the stored date; `expiration` is cleared only when it is sent empty. The document's company, uploader and deleted flag cannot be changed here.

```json
{ "result": true, "message": "The document has been edited.", "document": { ... } }
```

On a validation failure: `{"result": false, "message": "The document could not be updated. Please, try again."}`. `404` for an unknown, deleted or other-company document, or a folder of another company.

---

## Upload a New Version

<mark style="color:green;">`POST`</mark> `/documents/upload.json`

Add a new file version to an existing document. It becomes the latest version, so every reader goes back to unread.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `data[Upload][document_id]` | string | Yes | Document ID |
| `data[Upload][upload_id]` | string | One of these two | ID of a finished direct upload, signed with `model` = `Document` and `foreign_key` = the document ID |
| `data[Upload][file]` | file | One of these two | The file (multipart) |
| `data[Upload][caption]` | string | No | Version label. Defaults to the file name |
| `data[Upload][read_by]` | `YYYY-MM-DD` | No | New read-by date for the document; empty clears it. Not sent = unchanged |
| `data[Upload][notify]` | `1` / `0` | No | Tell the recipients a new version is available. People in the receipt pool are also told the read-by date |

```json
{ "result": true, "message": null }
```

`400` without a body or with any of the file errors listed under [Upload Document](#upload-document); `404` when the document is not found in your company; `500` when the version could not be saved.

---

## Delete Document

<mark style="color:blue;">`GET`</mark> `/documents/delete/{id}.json`

Delete a document and take it out of the library. The notification messages that point at it are removed too.

```json
{ "result": true, "message": "The Document has been deleted.", "document": { "Document": { ... } } }
```

`404` when the document is not found in your company.

### Delete One Version

<mark style="color:blue;">`GET`</mark> `/documents/deletefile/{uploadId}.json`

Delete one file version of a document. The document stays; the previous version becomes the latest.

```json
{ "result": true, "upload": { "Upload": { "id": "e5f6…", "filename": "20260601_1200_safety-policy.pdf", "foreign_key": "a1b…" } } }
```

`result` is `false` (and `upload` empty) when the version is not a document file of your company.

---

## Remind Pending Readers

<mark style="color:green;">`POST`</mark> `/documents/remind/{id}.json`

Send a reminder message (in-app, push and e-mail) to the users who have not opened the document's latest version.

> **Access:** `Document.manage`, the callers who receive `remainingusers` from View Document. Others get `403 You are not authorized to send document reminders`. `POST` only.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_id` | int[] | No | Remind only these users (ignored unless they are pending). Omit to remind everybody pending. Pending = in the [receipt pool](#who-owes-a-read-receipt) and not yet read the latest version. |

Users reminded about the same document in the **last 12 hours** are skipped. A document with `requires_receipt` = `false`, or without a file, has nobody to remind (`result: false`).

#### Response

```json
{ "result": true, "message": "Reminder sent to 2 people.", "sent": 2, "skipped": 1 }
```

When everyone selected was reminded in the last 12 hours, or nobody is pending, the answer is `result: true` with `sent: 0` and a message saying so. The reply comes back as soon as the reminders are recorded; the push notifications and e-mails go out right after it. `404` when the document is not found in your company.

The automatic reminder on the 1st and 16th of each month is the company setting `CompanySetting.document_receipt_reminders` (off by default, saved with the other company settings). It sends each user one message listing every document that requests a read receipt and that they have not read.

---

## Document Statistics

<mark style="color:blue;">`GET`</mark> `/documents/stats.json`

Company-wide read-receipt compliance across all documents.

> **Access:** groups 1 and 100–135 (Trainings Manager and above), a fixed rule that does not follow `Document.manage`. Crew Scheduling (140), Flight Dispatcher (145) and every higher group get `403 You are not authorized to view document statistics`.

A read receipt is **requested** once per document for each active user in one of the document's recipient groups (`flying_only` documents only count pilots) and for each active user named on it, narrowed to the document's `DocumentReceiptFrom` when it has one (see [Who owes a read receipt](#who-owes-a-read-receipt)). Documents with `requires_receipt` = `false` request none and are left out. A receipt is counted as **read** when that user has opened the document's **latest active upload**. Publishing a new version therefore resets everyone to unread. Deactivated and deleted users are excluded from the requested pool. An unread receipt is **overdue** once the document's `read_by` date has passed on the company calendar.

#### Response

| Field | Type | Description |
|-------|------|-------------|
| totals | object | `{ requested, read, overdue }` across the whole company |
| groups | array | Per user group (the user's own group): `user_group_id`, `name`, `requested`, `read`, `overdue` |
| users | array | Per user: `id`, `name`, `surname`, `user_group_id`, `group_name`, `requested`, `read`, `overdue` |
| documents | array | Per document: `id`, `name`, `created`, `expiration`, `flying_only`, `read_by`, `requested`, `read`, `overdue` |

```json
{
  "totals": { "requested": 320, "read": 268, "overdue": 7 },
  "groups": [
    { "user_group_id": 190, "name": "Pilot", "requested": 210, "read": 180, "overdue": 5 }
  ],
  "users": [
    { "id": 805, "name": "Ada", "surname": "Lovelace", "user_group_id": 190, "group_name": "Pilot", "requested": 14, "read": 12, "overdue": 1 }
  ],
  "documents": [
    { "id": "a1b…", "name": "Operations Manual", "created": "1717000000", "expiration": null, "flying_only": true, "read_by": "2026-12-01", "requested": 42, "read": 39, "overdue": 0 }
  ]
}
```

---

## Documents To Read

<mark style="color:blue;">`GET`</mark> `/documents/to_read.json`

The documents the **caller** still has to read: every document that requests a read receipt from them (they are a recipient by group or by name, respecting `flying_only` for groups, and they are in the document's [receipt pool](#who-owes-a-read-receipt)) whose latest active version they have not opened. Same rule as `receipt_from_me` on the list, [Document Statistics](#document-statistics) and the reminders on the 1st and 16th. Documents not yet published (`created` in the future), and documents without an active version, are left out.

> **Access:** every user who can open the Document Library; always about the caller, it takes no user id. A deactivated account gets an empty list.

Ordered overdue first (oldest read-by date first), then by read-by date (soonest first), then documents without a read-by date, each group by name.

#### Response

| Field | Type | Description |
|-------|------|-------------|
| totals | object | `{ pending, overdue }` — documents to read, and how many of them are past their read-by date |
| documents | array | Per document: `id`, `name`, `folder_id` and `folder_name` (both `null` for the Main Folder), `read_by` (`YYYY-MM-DD` company calendar day, or `null`), `overdue` (bool) |

```json
{
  "totals": { "pending": 2, "overdue": 1 },
  "documents": [
    { "id": "c4d…", "name": "OM Part A — Revision 14", "folder_id": "7e1…", "folder_name": "Operations Manual", "read_by": "2026-11-14", "overdue": true },
    { "id": "a1b…", "name": "Safety Notice 11-26", "folder_id": null, "folder_name": null, "read_by": "2026-11-28", "overdue": false }
  ]
}
```

The count alone is also returned as `documents_to_read` by `GET /users/badges.json` (the menu badges of the signed-in user).

---

## User Document Breakdown

<mark style="color:blue;">`GET`</mark> `/documents/user_stats/{userId}.json`

Per-user drilldown: every document that requests a read receipt of that user (their group is a recipient, respecting `flying_only`, or they are named on it, and they are in the document's [receipt pool](#who-owes-a-read-receipt)) and whether they have read the latest active version.

> **Access:** groups 1 and 100–135 (Trainings Manager and above), as for [Document Statistics](#document-statistics). Other groups get `403 Forbidden`; `404` if the user is not in the caller's company.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| userId | string | Target user ID (must belong to the caller's company) |

#### Response

| Field | Type | Description |
|-------|------|-------------|
| user | object | `id`, `name`, `surname`, `user_group_id`, `group_name` |
| totals | object | `{ requested, read, pending, overdue }` for this user |
| documents | array | Per document: `id`, `name`, `created`, `expiration`, `flying_only`, `read_by`, `read` (bool), `read_at` (timestamp or `null`), `overdue` (bool) |

```json
{
  "user": { "id": "9f3…", "name": "Ada", "surname": "Lovelace", "user_group_id": "120", "group_name": "Pilots" },
  "totals": { "requested": 14, "read": 12, "pending": 2, "overdue": 1 },
  "documents": [
    { "id": "a1b…", "name": "Operations Manual", "created": "1717000000", "expiration": null, "flying_only": true, "read_by": null, "read": true, "read_at": "1717500000", "overdue": false },
    { "id": "c4d…", "name": "Safety Bulletin 2026-03", "created": "1718000000", "expiration": null, "flying_only": false, "read_by": "2026-11-10", "read": false, "read_at": null, "overdue": true }
  ]
}
```

---

## Manage Folders

### Create / Edit Folder

<mark style="color:green;">`POST`</mark> `/documents/folder.json`

Create or update a document folder.

> **Access:** creating and editing need `Document.manage` (see [Managing the library](#managing-the-library)). Other callers get `403 Forbidden` ("You are not authorized to manage document folders").

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | string | No | Folder ID (omit to create new) |
| name | string | Yes | Folder name |
| description | string | No | Folder description |
| document_folder_id | string | No | Parent folder ID. Empty / `0` / omitted = root folder. Must be a folder of your company |

The fields can also be sent nested as `DocumentFolder: {…}`.

#### Response

```json
{ "save": { "DocumentFolder": { "id": "7e1f…", "company_id": "5eb83b98-…", "name": "Operations Manual", "description": "OM Parts A-D", "document_folder_id": "" } } }
```

`save` is `false` when the folder could not be saved. `404` ("Not your company folder to modify") when `id` is not a folder of your company.

### View Folder

<mark style="color:blue;">`GET`</mark> `/documents/folder/{id}.json`

One folder of your company. Open to every role. `404` ("Not your company folder") otherwise.

```json
{ "folder": { "DocumentFolder": { "id": "7e1f…", "company_id": "5eb83b98-…", "document_folder_id": "", "name": "Operations Manual", "description": "OM Parts A-D", "created": "1725374366", "modified": "1775297809" } } }
```

#### Plan limit

Creating a **root folder** is subject to the company plan's folder limit:

| Plan | Root folders |
|------|--------------|
| Free | 3 |
| Club Essentials | Unlimited |
| Premium | Unlimited |
| Unlimited | Unlimited |

Subfolders (non-empty `document_folder_id`) never count against this limit. The check applies whenever a folder becomes root-level: on create, and on edit when an existing subfolder is moved to root (`document_folder_id` cleared). Renaming a folder, moving it between two non-root parents, or editing an existing root folder without changing its parent is never blocked by this limit. When the limit is reached the endpoint responds:

```
HTTP 400 Bad Request
You have reached the limit of folders for your subscription plan. Please upgrade your plan to add more folders.
```

#### Nesting limits

Folders can nest up to **4 levels** deep. `document_folder_id` is validated on every create/edit:

| Violation | Response |
|-----------|----------|
| New parent is the folder itself, or one of its own descendants (would create a cycle) | `400 Bad Request` — "Cannot move a folder into its own subfolder." |
| Resulting depth would exceed 4 levels | `400 Bad Request` — "Folders can be nested at most 4 levels deep." |

### Delete Folder

<mark style="color:blue;">`GET`</mark> `/documents/delete_folder/{id}.json`

Delete a folder, cascading to every subfolder nested inside it at any depth. The trailing `/true` some clients send (`/documents/delete_folder/{id}/true.json`) is ignored.

> **Access:** `Document.manage`. Other callers get `403 Not authorized`; `404` ("Not your company folder to modify") when the folder is not in your company.

Documents are never deleted by this call. Any document found anywhere in the deleted branch — in the folder itself or in any of its subfolders — is moved to the root folder (`document_folder_id` cleared) before the folder rows are removed.

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Folder ID |

#### Response

```json
{ "delete": true, "folder": { "DocumentFolder": { "id": "7e1f…", "name": "Operations Manual", ... } } }
```

`delete` is `false` when one of the folders could not be removed.
