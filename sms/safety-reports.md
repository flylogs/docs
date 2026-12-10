---
description: Receive reports directly from any crew member
cover: >-
  https://images.unsplash.com/photo-1478272798175-3e553cc43e67?crop=entropy&cs=tinysrgb&fm=jpg&ixid=MnwxOTcwMjR8MHwxfHNlYXJjaHwxfHxmYXN0ZW4lMjBzZWF0YmVsdHN8ZW58MHx8fHwxNjc0Nzc0NjQ3&ixlib=rb-4.0.3&q=80
coverY: 0
audience: [everyone]
plan: premium
---

# Safety Reports

Flylogs SMS, is an integrated Safety Management System based on the [ICAO recommendations](https://www.unitingaviation.com/publications/safetymanagementimplementation/content/#/) that supports the safety management processes of [ICAO Annex 19 / Doc 9859](https://www.icao.int/safety/safetymanagement/pages/guidancematerial.aspx). It allows to receive safety events directly in your Flylogs account linked with all the relevant information like flight crew, aircraft, maintenance, flight crew, trainings, duty times, etc.

**Any member** of your organization **has the ability to** access the Safety Reporting System and **create a new report.**

These reports can be specifically related to a flight, or not, allowing any of your users to inform about more other types of risks.<br>

The people who read every safety report see the whole list of events and the statistics. Unless you change it, these are your manager user types down to Chief Pilot; auditors always read every report. You choose them in [Settings → Permissions](../company-management/company-settings/permissions.md#safety-and-compliance-permissions).\
They can also request third parties to complete a report on an existing event, giving you more information of the a single event.

Related events will appear grouped together and will share some common details like date, location, type of event, etc.

![](../.gitbook/assets/safety-reports-list.png)

***

### Flight safety reports

Each report can be associated to a flight. If it is, the flight's callsign, date, route, rules and crew are shown on the report.

The report page is laid out in two columns:

* **Header:** the report number, status, severity and classification badges, the title, and the date and time, location, phase of flight and category of the event, each with its label.
* **Left column:** the report in reading order: **Events**, **Root cause**, **Result**, **Corrective Measures** and **Weather** (METAR and TAF lines are shown in a fixed-width font so they line up). Below them come the risk matrix, the linked hazards, compliance findings, safety actions and the change history.
* **Right column:** the short facts. **Details** (reporter, reviewer, reviewer outcome, department, flight type, airspace and immediate consequences), **Damages**, **Associated Flight**, **Aircraft**, **Involved Individuals** and **Attachments**.

On a phone the right column comes first, so the key facts appear before the long text.

#### METAR added to the weather

When the **Weather** box of a filed report has no METAR (for example only "Crosswind"), Flylogs adds the METAR observed nearest the time of the event when the report is opened. It looks at the report location, if it is an ICAO code, and at the departure and landing airports of the associated flight. When the report time does not match the flight, the flight's takeoff or landing time is used, depending on the phase of flight. The METAR goes under the reporter's text, followed by the line "METAR info appended automatically from Iowa Environmental Mesonet (mesonet.agron.iastate.edu), the observation nearest the event time." It is saved with the report, so it also appears in the PDF, and the change history records it. Drafts are not changed, and nothing is added when no METAR is available for that airport and time.

Only the people who manage safety can edit or delete any report: see [Who can edit a report](#who-can-edit-a-report).

The colours on a report only ever describe the report itself. The header is blue, and its badges show the status (Open, Reviewed, Closed, Published) and the severity (Information, Incident, Accident, Hazard). The header turns red only for an **accident that is still open or under review**. Section icons are neutral; the **Damages** icon is the one exception and takes its colour from the recorded values: amber for light injuries, red for important damage, an aircraft destroyed, serious injuries or loss of life, and neutral for none or minimal damage. Red elsewhere on the page is kept for the high-risk band of the [risk matrix](icao-8951-risk-matrix.md).

<figure><img src="../.gitbook/assets/safety-report-flight-view.png" alt="A closed incident report linked to a flight: blue header with status and severity badges, the report text and risk matrix on the left, details, damages, flight, aircraft and people on the right"><figcaption><p>A closed incident linked to a flight: the report text on the left, the key facts on the right.</p></figcaption></figure>

Additionally, the person writing the report or any manager can comment on the report and upload files as needed that will be attached to the existing report.



### Notifying the authority

The people who manage safety and the assigned reviewer can export a submitted report as an ECCAIRS **.e5x** file and email it to the authority (for example AESA within 72 hours). See [Send a report to the authority (ECCAIRS / E5X)](eccairs-e5x-export.md).

### Report classification (Occurrence vs Information)

When creating a report, the reporter first chooses its **classification**, following the ICAO Annex 19 distinction between safety occurrences and safety information:

* **Safety Occurrence** — *"Something happened."* A specific event or condition that has happened (or could happen) and affects aviation safety. These are the events reported, investigated and analysed under an SMS/SSP — accidents, serious incidents, incidents, and hazards that materialised. Examples: aircraft damage, runway incursion, bird strike, fuel contamination, incorrect maintenance, fatigue-related error, ATC communication error, near mid-air collision.
* **Safety Information** — *"Everything that helps us understand safety."* Data or knowledge used to improve aviation safety, broader than a single event. It may or may not describe a specific occurrence. Examples: Flight Data Monitoring (FDM/FOQA), LOSA observations, safety audits and inspections, safety surveys, risk assessments, safety performance indicators, manufacturer bulletins, airworthiness directives, regulatory findings.

The selector shows this guidance inline so the reporter chooses the right classification. It defaults to **Safety Occurrence**, and the chosen classification is shown as a badge on the report.

The classification determines the report's **severity**:

* **Safety Occurrence** → the severity is **Incident** or **Accident**, derived automatically from the damages and injuries recorded (an occurrence is at least an incident; important/catastrophic damage or serious injuries make it an accident).
* **Safety Information** → the reporter chooses between **General Information** and **Hazard**. Pick *Hazard* for a condition with the potential to cause harm that has not yet resulted in an event.

This is why the old "Information" and "Hazard" severities now live under **Safety Information**, while "Incident" and "Accident" live under **Safety Occurrence** — the severity list a manager sees when editing a report is filtered to match its classification.

### Report status

The usual life of a report:

```mermaid
stateDiagram-v2
    state "Draft<br/>only the author sees it" as Draft
    state "Open<br/>submitted, safety team notified" as Open
    state "Reviewed<br/>investigation, risk and actions" as Reviewed
    state "Closed<br/>no further action expected" as Closed
    state "Published<br/>visible to all members" as Published
    [*] --> Draft: Save as draft
    [*] --> Open: Submit
    Draft --> Open: Submit
    Open --> Reviewed: Review
    Reviewed --> Closed: Close
    Closed --> Published: Publish
    Published --> [*]
```

A report can be in the following status.

* **Draft.** A private working copy, visible only to the person who created it. It has no report number, is not counted in analytics, and does not notify anyone. When the author submits it, it becomes **Open** and the safety team is notified. See [Create a Safety Report](create-a-safety-report.md#save-as-draft-or-submit) and [Offline safety reports](offline-safety-reports.md).
* **Open.** Default status when the report is submitted.
* **Reviewed.** Initial review performed, waiting for more details or further processing.
* **Closed.** Report is closed and no further actions are expected.
* **Published.** The report is closed and published to all members in the organization.

A user who manages safety (see [Settings → Permissions](../company-management/company-settings/permissions.md#safety-and-compliance-permissions)) can also **delete** a report, for example one created as a test. Deleting is not a status: a deleted report disappears from the report list and the analytics. Auditors have read-only access and cannot delete reports.

#### Published Reports

Published SMS reports are public to all members of your organization. This enables that every body learns from the findings of a report, which is the final goal of the Safety System.

All members can see all published reports, and a summary of them are also available on the aircraft page. Each aicraft, has a summary of SMS reports in which it has been involved.

***

### Departments

Reports can be assigned to a **department** within your organisation (e.g. Flight Operations, Maintenance, Cabin Crew). This allows safety managers to filter and group events by area of responsibility.

Departments are configured at company level. Once configured, a department selector appears at the top of the report creation and editing forms, and the selected department is shown in the report list, the report detail view, and the printed PDF.

The **Analytics** page includes a dedicated **Reports by Department** chart and a department filter so you can focus the statistics on a specific area.

### Filtering reports

The report list supports filters to help you find specific events quickly. Available filters depend on your role.

**All users**

* **Date range** — from / to

**People who read every safety report** — the user types switched on under **Who can read every safety report** in [Settings → Permissions](../company-management/company-settings/permissions.md#safety-and-compliance-permissions), the people who manage safety and auditors. Unless you change it, these are the manager user types from Company Administrator down to Chief Pilot.

* **Status** — Open, Reviewed, Closed, Published
* **Category** — event classification category
* **Severity** — Information, Incident, Accident, Hazard
* **Department** — filter by organisational department

Filters can be combined freely. The date range is the only filter available to everyone else, who already see only their own reports, the ones they review, those of their flights and the published ones.

### Pagination

The report list shows **25 reports per page** by default. You can change the page size to **50 or 100** with the selector in the filter bar, and move between pages with the pagination controls below the list. The header shows the total number of reports matching the active filters.

The Excel export always includes **all** reports matching the current filters, not just the visible page.

***

### Who can open a report

Whether you see every report of the company or only yours is set under **Who can read every safety report** in [Settings → Permissions](../company-management/company-settings/permissions.md#who-can-open-a-safety-report).

* **People who read every safety report** open every submitted report. Unless you change it, these are the manager user types down to Chief Pilot. Auditors, and the people who manage safety, always read every report.
* **Everyone else** opens their own reports, the ones they are the assigned reviewer of, the reports of flights they were crew of, the reports that name them as an involved person, the reports they own a [safety action](safety-actions.md) on, and the published ones. A related report (a statement added to an existing report) opens for whoever can open the report it belongs to.

A report you cannot open is shown as not found, also when you follow a link to it. A draft is always private to its author.

***

### Who can edit a report

Three roles, and no others:

* **The person who filed it.** Anonymous reports have no reporter, so nobody but a manager can edit them.
* **The assigned reviewer**, through the Investigation and Management boxes.
* **The people who manage safety**: Company Administrators, Operations Managers and the user types switched on under **Who can manage safety** in [Settings → Permissions](../company-management/company-settings/permissions.md#safety-and-compliance-permissions). Unless you change it, that is the Compliance & Safety Manager. The rest of this page calls them managers.

Being crew of the flight a report is about is **not** enough. Crew see the report — a pilot sees reports filed against flights they flew — but they cannot change it. A report about a flight is very often a report about the people who flew it, so its subjects do not get to edit it.

A deleted report cannot be edited by anyone, managers included.

The **Manage → Edit report** button only appears for the people above; if you can open a report but see no Edit option, you are on it as crew or as a reader.

***

### Attachments

The report view page lists a report's attachments but does not change them: there is no upload or delete button there. Files are added, renamed and removed from the report's **edit** page, by anyone who may edit the report.

One place to change a report's evidence means one place those changes are recorded from — every file added or removed appears in the change history below.

***

### Compliance findings

On the **Premium** and **Unlimited** plans, a submitted report shows a **Compliance findings** box to the people who manage audits (see [Settings → Permissions](../company-management/company-settings/permissions.md#safety-and-compliance-permissions)) and to auditors: the [audit findings](audit-findings.md) linked to the report, with their number, classification and status. The people who manage audits and also read every safety report raise a new one with **Raise finding**, here or in the **Manage** menu: the finding is recorded with the report as its source and linked to it. An audit manager who does not read every safety report sees the box without the button. See [Raising a finding from a safety report](audit-findings.md#raising-a-finding-from-a-safety-report).

![Compliance findings on a safety report](../.gitbook/assets/safety-report-compliance-findings.png)

***

### Change history

Every report keeps a record of what was changed on it, by whom, and when. Open a
report and scroll to **Change history** at the bottom of the page.

**Who can see it:** the people who manage safety only (see
[Who can edit a report](#who-can-edit-a-report)). Nobody else sees the section at all, not the
person who filed the report and not the reviewer assigned to it.

Each entry names the action and the person behind it, with the date and time in
your company's timezone and format. Entries that changed report fields expand
into a before/after table:

| Entry | Meaning |
|-------|---------|
| **Created** | The report was filed, or saved as a draft |
| **Submitted** | A draft was submitted and received its report number |
| **Modified** | Report fields were changed — from the edit page, the investigation box or the management box |
| **Deleted** | The report was deleted |
| **File attached / File removed** | An attachment was added or removed, with the file name |
| **Comment added / Comment removed** | A comment was posted or deleted |

A save that changes nothing does not create an entry.

The long text boxes — description of events, root cause, result, corrective
measures and weather — are recorded as *changed*, with the length before and
after, rather than storing a second copy of the text in the log.

> **Reports filed before this feature was released have no history.** There was
> no record to rebuild one from, so their history starts empty and fills up from
> the next change onwards.

#### The reporter never changes

The person who filed a report is fixed at the moment it is created. Editing a
report — by anyone, manager included — cannot move it, and the anonymity choice
is likewise made once, when the report is filed. On the edit page the reporter is
shown as read-only text for exactly this reason.
