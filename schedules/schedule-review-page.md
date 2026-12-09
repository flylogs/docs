---
audience: [managers]
plan: club
---

# Schedule Review page

The **Schedule Review** page is a list‑based companion to the [Schedule Manager calendar](schedule-edit-page.md). Instead of a grid, it shows your schedule records as a filterable, day‑grouped list with per‑flight actions — ideal for checking crew confirmations, publishing rosters, sending reminders, delaying, cancelling and dispatching flights.

<figure><img src="../.gitbook/assets/flightSchedulesReviewPage.png" alt=""><figcaption><p>Schedule records review page</p></figcaption></figure>

### Access levels

What you can do on this page depends on two permissions in [Settings → Permissions](../company-management/company-settings/permissions.md#schedule-permissions), set per user type:

* **Full management** — user types switched on under **Who can open Review** and **Who can manage bookings from Review**. To start with, these are Company Administrators, Operations Managers and the management roles up to Crew Scheduling (Compliance & Safety, Human Resources, Financial and Trainings managers). Full access shows every row action.
* **Read‑only** — user types switched on under **Who can open Review** only. To start with, these are Flight Dispatchers and Chief Pilots. They can browse and filter but see no action buttons, apart from **Publish** for a user type that can publish the schedule.
* **No access** — user types switched off under **Who can open Review**, and everyone else, including Flight Instructors, Theory Knowledge Instructors, Captains, pilots, students and mechanics.

Company Administrators and Operations Managers always have full management. The page is available on the Club Essentials, Premium and Unlimited plans.

**Flight Instructor schedule management** opens the [Schedule Manager calendar](schedule-edit-page.md) to instructors, not this page. **All pilots see schedule** lets pilots read the master schedule on the **Schedule** page, not this one.

Publishing follows a third permission, **Who can publish the schedule**, and delaying a flight also needs **Who can manage other people's bookings** (see each action below).

{% hint style="info" %}
Times are shown in your **company time zone**, noted in the page header.
{% endhint %}

### Filters

Open the **Filters** bar to narrow the list by:

* **From / To** date range (defaults to today onward).
* **Status** — Scheduled, Landed or Canceled.
* **Aircraft**, **Pilot**, **Pilot group** and **Flight type**.

The bar shows how many filters are active and the total flight count. Results reload automatically as you change filters.

### Summary cards

Above the list, summary cards total the filtered results:

* **Flights** — total count.
* **By status** — a breakdown per status.
* **Block time** — combined scheduled hours and minutes.
* **Crew members** — distinct pilots involved.
* **Confirmations** — how many crew slots are **Accepted**, **Pending** or **Rejected**.

### The flight list

Records are grouped under date headers. Each row shows the **status**, **time**, **route** (departure → arrival), **callsign and aircraft**, **flight type**, and the **PIC / SIC** with their individual acceptance status (a tick for confirmed, a question mark for pending, a cross for rejected). Crew names and the aircraft link through to their records.

### Row actions

Each row ends with two buttons:

* A labelled button with the **next step for that flight's status**:

  | Status | Button |
  |--------|--------|
  | Draft | **Publish** — publishes the record to crew. *(User types switched on under **Who can publish the schedule**.)* |
  | Scheduled / Confirmed, no flight yet | **Dispatch** — opens the dispatch form to create the flight draft. Requires flight‑creation permission. See [Flight Dispatch Function](flight-dispatch-function.md). |
  | Dispatched | **Edit dispatch** — changes the dispatch data of the flight. |
  | Landed | **View flight** — opens the flight record. |
  | Canceled | **Edit reason** — gives or corrects the cancellation reason and comment afterwards, for example for a flight cancelled automatically as *Not flown*. Only the reason and comment change. See [Completing a cancellation reason afterwards](schedule-cancellations.md#completing-a-cancellation-reason-afterwards). |
  | Anything else, or a role without that action | **Open** — opens the booking. |

* **⋯ (more actions)** — every other action the flight offers:
  * **Open booking** and **View flight** (once a flight exists).
  * **Notify crew** — sends an email reminder to the crew of a **Scheduled** flight.
  * **Attachments** — view and add files to the record; the count of files is shown next to it.
  * **Change history** — the audit trail of status changes, with who made each change, the reason/notes and the timestamp. When a published flight is moved to a later start time on the same aircraft with the same crew, the entry is marked **Delayed** and shows the old and new times, plus the reason and note if one was given. This applies to a flight delayed from this menu and to one dragged to a later time on the [Schedule Manager calendar](schedule-edit-page.md). Other time changes (an earlier start, a new end time only, or a move to another aircraft or crew) are marked **Change**. See [Delaying a flight](#delaying-a-flight).
  * **Export PDFs** — on dispatched and landed flights, the same documents as the flight's own Export menu. See [Exporting the flight's documents](flight-dispatch-function.md#5-exporting-the-flights-documents).
  * **Delay flight** — moves a **Scheduled** or **Dispatched** flight to a later time, on the same aircraft and with the same crew. See [Delaying a flight](#delaying-a-flight). Not shown while the flight is waiting for authorization.
  * **Cancel booking** — cancels a **Scheduled** flight. You must pick a **cancellation reason**; some reasons require a short explanation. Unlike a crew member cancelling their own booking, this action is not restricted by the company's *Dispatch cancel limit* — staff with scheduling rights can cancel any flight at any time up to departure. See [Schedule cancellations](schedule-cancellations.md).

A record with attachments also shows a green 📎 button with the file count before the other two, so you can see at a glance which flights carry files.

Users with view‑only access to the page see **Open** and the read‑only items of the menu; actions that change a record are not shown to them. Without a connection, the actions that need the server (notify, attachments, history, exports, delay, cancel, edit reason) are hidden.

<figure><img src="../.gitbook/assets/manager-review-row-menu.png" alt="Schedule Review rows with Dispatch and Edit dispatch buttons and the more actions menu open on a scheduled flight"><figcaption><p>The next step on each row, and the <strong>⋯</strong> menu of a scheduled flight.</p></figcaption></figure>

### Delaying a flight

Use **⋯ → Delay flight** when a flight leaves later than planned, for example because of weather or a late aircraft. It is available to users with full management access on this page whose user type is also switched on under **Who can manage other people's bookings**.

<figure><img src="../.gitbook/assets/review-delay-menu.png" alt="The more actions menu of a scheduled flight, with Delay flight above Cancel booking"><figcaption><p><strong>Delay flight</strong> in the <strong>⋯</strong> menu of a scheduled flight.</p></figcaption></figure>

1. Open **⋯** on a **Scheduled** or **Dispatched** flight and choose **Delay flight**.
2. Pick how much later the flight leaves: **+15m**, **+30m**, **+45m**, **+1h**, **+1h 30m** or **+2h**, or type the number of minutes. The dialog shows the current time and the new time. The whole slot moves, so the flight keeps its duration.
3. Optionally choose a **reason** (Aircraft late arrival, Weather, Maintenance, ATC or Others) and add a **note**.
4. For a **Scheduled** flight, keep **Notify crew** ticked to email the crew the new time.
5. Click **Delay**. The row shows the new time straight away.

<figure><img src="../.gitbook/assets/review-delay-dialog.png" alt="Delay flight dialog: 45 minutes selected, current time 07:00 to 08:30, new time 07:45 to 09:15, reason Weather and a note"><figcaption><p>The <strong>Delay flight</strong> dialog, with the current and the new time.</p></figcaption></figure>

The aircraft, the crew and the flight status do not change: a dispatched flight stays dispatched. The same checks apply as when you move the flight on the calendar, so a delay that would overlap another booking of the aircraft is refused.

The flight's **Change history** records the delay as **Delayed**, with who delayed it, the old and new times, the reason and the note.

<figure><img src="../.gitbook/assets/review-history-delayed.png" alt="Change history of a flight: a Published entry and a Delayed entry with the reason MET and the old and new times"><figcaption><p>A delay in the flight's change history.</p></figcaption></figure>

### Dispatch form

Dispatching turns a schedule record into a flight draft. The form pre‑fills departure/arrival airports, callsign and flight type from the booking, and lets you add a **route** and **remarks**. For **AOC operators**, **passenger** and **cargo** fields are also shown. On success the record is marked **Dispatched** and you can open the new flight directly.

### Publish to pilots (bulk)

Users whose user type is switched on under **Who can publish the schedule** see a **Publish to pilots** button in the header. It opens a modal where you select a date range and choose whether to notify **only newly added/pending** records or everyone in range, then sends the roster notifications in one step. See [Publishing multiple schedule records](publishing-multiple-schedule-records.md) and [Schedule notifications](schedule-notifications.md).

### Offline

The bookings of the next 7 days are kept on your device, so this page still lists them, read-only, without a connection. See [Schedules and classes offline](offline-schedules-and-classes.md).
