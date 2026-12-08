---
description: Choose what each user type in your company is allowed to do
audience: [managers]
---

# Permissions

**Settings → Permissions** is where you choose what each user type in your company is allowed to do. The tab has one section per area:

* **Flights**: who can create, confirm and edit flights.
* **Safety and compliance**: who can manage safety, who can manage audits and who can read every safety report.
* **Custom forms**: who can manage custom forms.

**Company Administrators** and **Operations Managers** can open Company Settings and change these permissions. The tab is available on every plan. The features a permission is about need their own plan: see [Safety Reports](../../sms/safety-reports.md), [Audits](../../sms/audits.md) and [Custom forms](../custom-forms.md).

<figure><img src="../../.gitbook/assets/company-settings-permissions-tab.png" alt="Settings → Permissions: the Flights section with the three flight permissions, the user types that are always allowed and a switch per user type"><figcaption>Settings → Permissions</figcaption></figure>

### Change a permission

1. Open **Settings → Permissions**. The tab is in the **Operations** group, below **Flights**.
2. Find the permission you want to change, for example **Who can create flights**. The line under its name says what it allows, and **Always allowed** names the user types that have it whatever you set.
3. Click a user type to switch it on or off. A user type that is switched on is shown in green.

There is no Save button: the change is stored a moment after you make it, and a confirmation appears at the bottom-right corner of the screen. It applies to every user of that type on their next page load.

<figure><img src="../../.gitbook/assets/company-settings-permission-user-type-off.png" alt="The Flights section with Pilot switched off under Who can create flights and still switched on under Who can edit flights"><figcaption>Pilot switched off under Who can create flights. Each permission is set on its own, so Pilot stays on under Who can edit flights</figcaption></figure>

### Which user types are listed

Each permission lists the user types of your company that you can switch on or off for it.

* The **flight** permissions list every user type from Human Resources Manager down to Mechanic.
* The **safety**, **audit** and **custom forms** permissions list the manager user types, from Compliance & Safety Manager down to Chief Pilot.
* **Human Resources Manager** is in every list, so you can see and change its permissions like those of every other user type.
* **Compliance & Safety Managers** always have the three flight permissions. They are not listed there: the **Always allowed** line under each flight permission names them. In the other sections they are listed like every other user type, switched on to start with.
* **Company Administrators** and **Operations Managers** always have every permission. They are not listed, because there is nothing to switch.

See [Account types](../account-types.md) for what each user type is.

### Flight permissions

Flylogs splits flight handling into three independent permissions. For each one, you switch on the user types that are allowed to perform the action:

* **Who can create flights** — draft a new flight from the Flights page, dispatch a scheduled flight into a draft, or edit a draft.
* **Who can confirm flights** — turn a completed draft into a confirmed entry in the logbooks.
* **Who can edit flights** — change values on a confirmed flight or mark it as deleted.

A user only sees the matching button when their user type is switched on in the corresponding list.

#### What happens when a permission is missing

| Action | Where the button appears | If your user type is not allowed |
| --- | --- | --- |
| Create flight | Flights page, top-right "Log flight" | Button is hidden |
| Dispatch flight | Schedule modal, "Dispatch flight" | Action is hidden in the dropdown |
| Confirm flight | Flight view, green confirm button | Button is hidden |
| Edit flight | Flight view, edit button | Button is hidden |
| Delete flight | Flight view, delete button | Button is hidden |
| Cancel flight | Flight view, cancel button | Visible only to the crew of an upcoming draft |

#### Rules that always apply

* **Company Administrators and Operations Managers** can create, confirm, edit, delete and cancel any flight regardless of how the permissions are configured.
* **Compliance & Safety Managers** always have the three flight permissions: they can create, confirm and edit flights however the lists are set.
* **Creator and PIC self-edit window** — the user who created the flight, or the pilot listed as PIC, can edit a confirmed flight for **12 hours** after its off-block time, even if their user type is not in the edit list.
* **Editing drafts needs "create"** — changing a draft flight counts as drafting it, so it needs the **Who can create flights** permission, also for the draft's own PIC or creator. Users without it (for example students, if you have not switched them on) do not see the Edit button on drafts.
* **Active pilots only** — to create a flight you must be marked as a pilot in your profile and your account must be active. A staff-only user (no pilot flag) above the Crew Scheduling level cannot create flights even if their user type is allowed.
* **Historical and deleted flights** are locked for everybody — no edits, no deletes, no confirmations.

The other flight settings (logbook locking, flight form options and pre-dispatch gates) are on the [Flights](flights.md) tab.

### Safety and compliance permissions

The **Safety and compliance** section holds three permissions. Each one is set on its own.

<figure><img src="../../.gitbook/assets/company-settings-permissions-safety-forms.png" alt="The Safety and compliance section with Who can manage safety, Who can manage audits and Who can read every safety report, and the Custom forms section with Who can manage custom forms, each with a switch per user type"><figcaption>The Safety and compliance and Custom forms sections, as they are until you change them</figcaption></figure>

| Permission | What it allows | Switched on to start with |
| --- | --- | --- |
| **Who can manage safety** | Review, edit and delete any [safety report](../../sms/safety-reports.md) and assign its reviewer. Set the [risk matrix](../../sms/icao-8951-risk-matrix.md) and accept a risk. Export a report for the authority. Manage the [hazard log](../../sms/hazard-log.md), the [safety actions](../../sms/safety-actions.md) of reports and hazards, and the indicators of the [Safety Assurance dashboard](../../sms/safety-assurance.md) | Compliance & Safety Manager |
| **Who can manage audits** | Set up the audit areas and settings, plan and record [audits](../../sms/audits.md), keep the [question bank and checklists](../../sms/audit-checklists.md), manage [findings](../../sms/audit-findings.md), issue documents, and prepare the [management review](../../sms/management-review.md) | Compliance & Safety Manager |
| **Who can read every safety report** | See every submitted report of the company in the reports list, with the status, category, severity and department filters, open any of them, and see the statistics of [Safety report analytics](../../sms/safety-report-analytics.md) | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot |

Each of the three permissions can be switched on for Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot.

The side menu and the buttons follow these permissions: a user sees the pages and the actions their user type is switched on for.

#### Who can open a safety report

A user whose type is switched on under **Who can read every safety report** opens every submitted report. Everyone else opens:

* their own reports,
* the reports they are the assigned reviewer of,
* the reports of flights they were crew of,
* the reports that list them as an involved person,
* the reports they own a [safety action](../../sms/safety-actions.md) on,
* the **published** reports,
* a related report (a statement added to an existing report) when they can open the report it belongs to.

Their reports list shows their own reports, the ones they review, those of their flights and the published ones, with the date filter only. A person named as involved opens the report from the notification they receive. A draft is always private to its author.

After filing an **anonymous** report, a user who does not read every report goes back to the reports list: an anonymous report stores no author, so it is not one of their own reports.

#### Give safety and audits to different people

Managing safety and managing audits are two separate permissions, so a company where one person runs the safety reports and another runs compliance monitoring can give each of them their own part.

1. Open **Settings → Permissions** and go to the **Safety and compliance** section.
2. Under **Who can manage audits**, switch on the user type of the person who runs your audits, for example **Trainings Manager**.
3. Under the same permission, switch off **Compliance & Safety Manager** if that user type should no longer manage audits.
4. Leave **Who can manage safety** as it is, or change it in the same way.

<figure><img src="../../.gitbook/assets/company-settings-permissions-audits-other-user-type.png" alt="The Safety and compliance section with Trainings Manager switched on and Compliance & Safety Manager switched off under Who can manage audits, while Compliance & Safety Manager stays on under Who can manage safety"><figcaption>Audits given to the Trainings Manager, while the Compliance & Safety Manager keeps safety</figcaption></figure>

Where the two meet:

* The corrective actions of an audit finding and the actions of a management review can be verified, cancelled and reopened with either permission: by an audit manager on the finding or the review, and by a safety manager from [All safety actions](../../sms/safety-actions.md#all-safety-actions).
* Linking a safety report to an audit finding, raising a finding from a safety report, and attaching a safety report as evidence to an audit question need **Who can manage audits** and reading every safety report.
* Creating a hazard from a finding, or linking a finding to a hazard, needs **Who can manage audits**. An audit manager who does not manage safety searches the hazards by number and title to link one, and sees a linked hazard's number without a link to its page. Working on the hazard afterwards in the hazard log needs **Who can manage safety**.
* The **Audits and findings** numbers of the [Safety Assurance dashboard](../../sms/safety-assurance.md#audits-and-findings) are for the people who manage audits, auditors and the accountable manager. A safety manager who does not manage audits sees that section empty.

#### Rules that always apply

* **Company Administrators and Operations Managers** always manage safety, audits and custom forms, and read every safety report.
* **Auditors** always read every submitted safety report. They stay read-only: an auditor cannot be given a manage permission, and records their own work only on the audits they are assigned to (see [Audits](../../sms/audits.md#who-can-do-what)).
* **Managing safety includes reading every report.** A user type switched on under **Who can manage safety** reads every submitted report, also when it is switched off under **Who can read every safety report**.
* **Involved people and crews open their reports.** The people named in a report, its reviewer, the crew of its flight and the owner of a safety action on it open it whatever their user type.
* **People named for a task keep it.** The assigned reviewer of a report, the owner of a finding or of an action, and the accountable manager chosen in the audit settings keep what that task lets them do, whatever their user type.
* **Notifications follow the permissions.** A new or changed safety report is announced to Company Administrators, to the user types switched on under **Who can manage safety**, and to Chief Pilots while they read every safety report or manage safety. Operations Managers manage safety without being switched on, and are not sent this notification. The audit reminders go to Company Administrators, Operations Managers and the user types that manage audits.

### Custom forms permission

The **Custom forms** section holds one permission.

| Permission | What it allows | Switched on to start with |
| --- | --- | --- |
| **Who can manage custom forms** | Build, publish, archive and delete [custom forms](../custom-forms.md). See every response. Send a form to people, fill in the main part of a form on someone's behalf, reopen a signed copy, delete any draft copy and waive a mandatory form | Compliance & Safety Manager |

It can be switched on for Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot. Company Administrators and Operations Managers always have it.

A user type with this permission finds **Forms** under **Home** in the main menu. Who fills in, signs and sees each form is still set on the form itself: see [Who fills it in, who sees it](../custom-forms.md#who-fills-it-in-who-sees-it).
