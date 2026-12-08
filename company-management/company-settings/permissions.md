---
description: Choose what each user type in your company is allowed to do
audience: [managers]
---

# Permissions

**Settings → Permissions** is where you choose what each user type in your company is allowed to do. The tab holds one section, **Flights**, with the three flight permissions: who can create, confirm and edit flights.

**Company Administrators** and **Operations Managers** can open Company Settings and change these permissions. The tab is available on every plan.

<figure><img src="../../.gitbook/assets/company-settings-permissions-tab.png" alt="Settings → Permissions: the Flights section with the three flight permissions, the user types that are always allowed and a switch per user type"><figcaption>Settings → Permissions</figcaption></figure>

### Change a permission

1. Open **Settings → Permissions**. The tab is in the **Operations** group, below **Flights**.
2. Find the permission you want to change, for example **Who can create flights**. The line under its name says what it allows, and **Always allowed** names the user types that have it whatever you set.
3. Click a user type to switch it on or off. A user type that is switched on is shown in green.

There is no Save button: the change is stored a moment after you make it, and a confirmation appears at the bottom-right corner of the screen. It applies to every user of that type on their next page load.

<figure><img src="../../.gitbook/assets/company-settings-permission-user-type-off.png" alt="The Flights section with Pilot switched off under Who can create flights and still switched on under Who can edit flights"><figcaption>Pilot switched off under Who can create flights. Each permission is set on its own, so Pilot stays on under Who can edit flights</figcaption></figure>

### Which user types are listed

Each permission lists the user types of your company that you can switch on or off, from Human Resources Manager down to Mechanic.

* **Human Resources Manager** is in every list, so you can see and change its permissions like those of every other user type.
* **Compliance & Safety Managers** always have the three flight permissions. They are not listed: the **Always allowed** line under each permission names them.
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
