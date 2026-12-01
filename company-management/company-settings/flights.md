---
description: Logbook protection, flight form options, pre-dispatch gates and flight permissions
audience: [managers]
---

# Flights

The Flights tab controls how flight records are created, confirmed, edited and protected across your company logbooks.

### Flight timezone

By default every date and time in Flylogs — including flights — is shown in your **company timezone** (set in [Company Information](../../company-management/company-settings/general.md)). Some operators fly in a region that differs from where the company is registered and prefer their flight times logged in the local operating timezone. The **Flight timezone** setting lets you do exactly that, **without** affecting anything else.

<figure><img src="../../.gitbook/assets/flight_timezone_select.png" alt="Selecting the flight timezone in Company Settings → Flights"><figcaption>Company Settings → Flights → Flight timezone</figcaption></figure>

* Pick any timezone from the searchable list, or leave it on **Company default** to keep using the company timezone.
* The flight timezone applies **only** to the **flights list, flight view and flight log form** — off-blocks, take-off, landing and on-blocks times, and the flight date, are entered and displayed in this zone.
* **Schedules and trainings are not affected** — they always stay in the company timezone.
* When you first create a company the flight timezone is set to the same value as your company timezone, so nothing changes until you deliberately pick a different one.

{% hint style="info" %}
Changing the flight timezone does not move existing flights in time — the stored moment of each flight is unchanged. Only the wall-clock hours you see and type on the flight pages are re-interpreted in the new zone. Users already signed in pick up the change on their next full page reload.
{% endhint %}

### Logbook settings

* **Block logbook after** — locks the logbook against changes in the past. Once set, Flylogs **rejects any flight dated earlier than today minus the selected number of days** — both new entries and edits of existing flights. Choose from 1 day up to 1 year, or *Disabled* to allow changes at any date.

  This is your main data-integrity protection: after the window closes, the logbook becomes an immutable historical record for everybody, including managers.

* **Auto delete flight files** — a retention policy for files attached to flights (photos, scans, PDFs). A nightly background job permanently deletes flight attachments older than the selected age (1 month up to 10 years). *Never* keeps everything. Only the attached files are removed — the flight data itself is never touched.

{% hint style="warning" %}
Files removed by the retention policy are deleted permanently and cannot be recovered. Make sure the selected period matches your legal record-keeping requirements before enabling it.
{% endhint %}

### Flight options

* **Pax & cargo fields** — shows or hides the passenger and cargo weight fields on the flight log form and on the schedule review pages. It is enabled automatically for companies that sign up as a commercial air transport (AOC) or non-commercial (NCC / NCO) operator, and optional for everyone else.
* **Require password to confirm flights** — adds a second validation step: the user must retype their own account password to confirm a flight into the logbook. Recommended for shared office or dispatch computers, where a logged-in session might be used by someone else.

Aircraft settings (technical log, aircraft defects and the fuel uplift unit) are on the [Aircraft](aircraft.md) tab.

### Pre-dispatch gates

These switches control what has to happen around the [flight dispatch function](../../schedules/flight-dispatch-function.md) and the schedule.

<figure><img src="../../.gitbook/assets/company-settings-pre-dispatch-gates.png" alt="Pre-dispatch gates: the checklist switch and a note linking to Flight types for the FRAT"><figcaption>Pre-dispatch gates, with both switches off (their default)</figcaption></figure>

* **Require pre-dispatch checklist** — the crew must tick every item on an acknowledgement checklist (weather, NOTAMs, aircraft status, crew documents, SOPs) before the Dispatch button becomes active. The checklist is an acknowledgement only; the ticks are not stored. Off by default.
* **Block flights outside the schedule** — off by default. Switch it on so that a flight that does not match its booking is only logged once a chief pilot authorizes it. See [Flights flown outside the schedule](#flights-flown-outside-the-schedule) below.

The **Flight Risk Assessment (FRAT)** is no longer a company setting: it is switched on per flight type, under **Flight types → edit → Pre-dispatch → Require Flight Risk Assessment (FRAT)** (see [Flight Types](../../flights/flight-types.md#require-flight-risk-assessment-frat)). Companies that had the FRAT switched on here have it on for all their flight types.

* **What the FRAT does** — a crew member dispatching their own flight of such a type must first complete a FAA-style PAVE questionnaire. The answers produce a risk score and a band (Low / Medium / High). **High-risk flights can only be dispatched by a supervisor.** Results are stored per flight and per crew member for audit. Several questions are pre-answered from the dispatcher's own flight history (recent hours, type familiarity, airports flown, night experience) and live route weather. The requirement only applies when the person dispatching is assigned to the flight. See [Flight Risk Assessment (FRAT)](../../schedules/flight-risk-assessment-frat.md).

### Flights flown outside the schedule

{% embed url="https://youtu.be/bNIQnnQ7YdU" %}

With **Block flights outside the schedule** switched on, a flight that does not match the schedule is not logged when the crew confirms it. It is sent to a pilot at Chief Pilot level or above, and it reaches the logbooks only once they authorize it. Available on plans that include the schedule (Club and above).

**A flight needs authorization when it is confirmed:**

* with **no booking** for its aircraft and crew at that time (also when it was logged from scratch);
* against a booking that was **canceled**;
* with a **different SIC** from the booked one. The SIC recorded when the booking was dispatched counts, so a student changed in the draft afterwards is caught.

Seat swaps between the booked crew, and a different PIC with the booked student, do not need authorization. Simulator sessions follow the same rules as aircraft.

**What the crew sees.** The flight form compares the flight with the schedule while it is being filled in, and warns before confirmation that the flight will go to a chief pilot.

<figure><img src="../../.gitbook/assets/flight-outside-schedule-form-warning.png" alt="Flight form notice: this flight isn't in the schedule and goes to a chief pilot when confirmed"><figcaption>The early warning on the flight form</figcaption></figure>

**Sent for authorization, not logged.** When the crew confirms, every check of a normal confirmation runs (times, meter readings, forms, signatures). The flight is then marked **Awaiting authorization**, with what was booked and what was flown. Until it is authorized it is in no pilot logbook, aircraft log, bill or duty record, and nobody can edit, cancel or delete it. Whoever sent it, its PIC, or anyone allowed to edit flights can **Withdraw request**: the flight goes back to unconfirmed so it can be corrected.

<figure><img src="../../.gitbook/assets/flight-outside-schedule-awaiting.png" alt="Flight page: Awaiting authorization, with Withdraw request"><figcaption>A flight waiting for authorization</figcaption></figure>

<figure><img src="../../.gitbook/assets/flight-outside-schedule-list.png" alt="Flights list row marked Awaiting authorization"><figcaption>The flight in the crew's flight list</figcaption></figure>

The aircraft still flew, so the next flight on the same aircraft starts its Hobbs and tach from the waiting flight's readings, and it can be confirmed normally in the meantime.

**One open case at a time.** While a flight waits, its PIC (students included), its supervisor and whoever confirmed it cannot confirm another flight outside the schedule. Flights that match their booking still confirm normally. The booking of a waiting flight cannot be canceled or re-crewed until the flight is decided.

<figure><img src="../../.gitbook/assets/flight-outside-schedule-form-locked.png" alt="Flight form: the lock while another flight waits for authorization"><figcaption>The form shows the lock before confirmation</figcaption></figure>

**Who signs.** Active pilots at **Chief Pilot level or above** (group level 150 or lower, with the pilot flag on). When the PIC, the supervisor or the person confirming is a signer, the flight needs no authorization. Nobody can decide a flight they flew on or sent; those requests show to them without the Authorize and Reject buttons.

**How signers find it.** Each signer receives an urgent message when a flight is sent for authorization, the flight appears at the top of their home page, and **Trainings → Approvals** shows a count in the menu.

<figure><img src="../../.gitbook/assets/flight-authorizations-home-widget.png" alt="Home page banner listing the flight awaiting authorization"><figcaption>The signer's home page</figcaption></figure>

**Deciding.** On **Trainings → Approvals**, each **Confirm request** shows the aircraft, times, crew, the nearest booking and who sent it. Sign your decision with your password; your name, the time and the device are recorded.

* **Authorize** — the flight is confirmed and logged in the name of the crew member who sent it, exactly as a normal confirmation, with its own date and times. The crew is told it was authorized and logged.
* **Reject** — needs a reason. The flight is not logged: it goes back to the crew unconfirmed, with your reason on the flight page, to correct and confirm again, or delete.

<figure><img src="../../.gitbook/assets/approvals-flights-outside-schedule.png" alt="Approvals page with a confirm request"><figcaption>A confirm request on the Approvals page</figcaption></figure>

<figure><img src="../../.gitbook/assets/approvals-authorize-flight-dialog.png" alt="Authorize dialog asking for your password"><figcaption>Authorizing signs with your password</figcaption></figure>

<figure><img src="../../.gitbook/assets/flight-outside-schedule-authorized.png" alt="Flight page: Landed, Authorized by Sam Chase"><figcaption>The authorized flight, now confirmed</figcaption></figure>

**Edits of confirmed flights.** Editing the crew, aircraft or times of a flight that is already confirmed so that it no longer matches its booking keeps the flight confirmed and opens an **Edited after confirmation** request for a signer to review.

Switching the setting off stops new requests. Flights already waiting stay on the Approvals page until a signer decides them or the crew withdraws them.

### Flight permissions

Flylogs splits flight handling into three independent permissions. For each one, you tick which user types in your company are allowed to perform the action:

* **Who can create flights** — draft a new flight from the Flights page, dispatch a scheduled flight into a draft, or edit a draft.
* **Who can confirm flights** — turn a completed draft into a confirmed entry in the logbooks.
* **Who can edit flights** — change values on a confirmed flight or mark it as deleted.

Each permission is granted per user type (Pilot, Captain, Flight Instructor, Chief Pilot, Flight Dispatcher, Student, etc.). A user only sees the matching button when their user type is enabled in the corresponding list.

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

* **Company Administrators, Operations Managers, and Compliance & Safety Managers** can create, confirm, edit, delete and cancel any flight regardless of how the permissions are configured. These staff roles are never restricted by flight permission settings, so they do not appear in the permission lists.
* **Creator and PIC self-edit window** — the user who created the flight, or the pilot listed as PIC, can edit a confirmed flight for **12 hours** after its off-block time, even if their user type is not in the edit list.
* **Editing drafts needs "create"** — changing a draft flight counts as drafting it, so it needs the **Who can create flights** permission, also for the draft's own PIC or creator. Users without it (for example students, if you have not ticked them) do not see the Edit button on drafts.
* **Active pilots only** — to create a flight you must be marked as a pilot in your profile and your account must be active. A staff-only user (no pilot flag) above the Crew Scheduling level cannot create flights even if their user type is allowed.
* **Historical and deleted flights** are locked for everybody — no edits, no deletes, no confirmations.

Permission changes take effect immediately for every user, on their next page load.
