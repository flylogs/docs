---
description: Document detail page and its features
audience: [everyone]
---

# View Document

The document view page is where you open a single document to read its details, download the latest file and interact with the document — check expiration and review the file history.

> Access to the page itself is restricted by the document's recipient list: its user groups (for `flying_only` documents, pilots only) and the people named on it. A named person can always open it, whatever the `flying_only` setting. Soft-deleted documents return a "document has been deleted" error.

### Document details

The view page shows:

* Folder location and document name
* Description and current version caption
* Expiration date (if any)
* **Read by** date (if any), in red once it has passed
* Latest file with size, type and uploader
* Authorized user groups (recipient list)

The latest file is always shown first, prominently, as the current version to read or download. Older versions are still listed underneath for any user with access to the document (download or view, matching the document's own download setting); only the people who manage documents get the option to delete a version (see [Manager tools](manager-tools.md)).

### Download

Click the file to download the current version. Each download is recorded against your user, the document and the specific upload version. Re-downloading the same version is recorded only the first time, so the registry reflects who has actually seen the file rather than how many times they clicked.

The view page also shows the date you personally last downloaded the current version, so you know whether you are up to date with the latest publication. On a document that requests a read receipt from you, an **Unread** badge shows until you open the current version. Reference documents that require no receipt never show it, and neither does a document whose receipt is requested from other recipients only: you can open it, but you are not asked to acknowledge it.

### Notifications

When a new version is published, the system can notify all recipients — the user groups and the named people — by message and email. Each notification links straight to the document view page so recipients can read and download the new file in one click, and gives the read-by date when there is one.

A manager can also send a **reminder** to the people who have not read the current version yet, and the company can turn on an automatic reminder on the 1st and 16th of each month. See [Manager tools → Reminders](manager-tools.md#reminders).
