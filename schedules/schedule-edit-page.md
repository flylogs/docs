---
audience: [managers]
plan: club
---

# Schedule Edit page (Schedule Manager)

The **Schedule Manager** is the main working view for building and editing your flight schedule. It shows a calendar of every aircraft and lets you create, move, edit and delete schedule records (bookings) directly on the grid.

This page is for the people who run the schedule: managers, Crew Scheduling and the [managers of an aircraft](../aircraft/aircraft-manager.md). Flight Dispatchers, Chief Pilots and Flight Instructors (and pilots, depending on your company settings) may see the calendar in a **Read‑only** mode, where flights are visible but cannot be created or edited. Members without any schedule access are blocked from the page. The page is available on the Club Essentials, Premium and Unlimited plans.

### Who can edit the schedule

Who works the calendar is set per user type in [Settings → Permissions](../company-management/company-settings/permissions.md#schedule-permissions), under **Who can manage other people's bookings**:

| User type | Access |
|------|--------|
| Company Administrator, Operations Manager | Full edit of every booking in the company, always |
| Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling | Full edit of every booking in the company, as long as they are switched on (they are to start with) |
| Flight Dispatcher, Chief Pilot, Flight Instructor | Full edit when switched on, or while **FI Schedule Management** is on — see below. Otherwise **Read‑only** |
| Captain, Pilot, Student Pilot | No access to this page (their bookings are made from the Schedules page) |

A user type that can edit also needs **Who sees drafts on the schedule board** to see the draft bookings and move other people's bookings on the calendar. Without it, the calendar shows the published bookings and they move only their own. Give the two permissions together.

**FI Schedule Management** lives in *Company settings > Schedule* (“Allow Flight instructors to manage the schedule and book flights for other pilots”).

* **On** — Flight Dispatchers, Chief Pilots and Flight Instructors work the calendar exactly like a manager. They can create bookings for other pilots and **edit, move, resize and delete any booking of the company, including bookings created by another instructor or by a manager**. The anticipation limits that apply to crew (the cancellation window, and the rule that stops a SIC removing a booking the PIC already accepted) do not apply to them while they are managing the schedule. In **Settings → Permissions**, their cells show ticked and locked.
* **Off** — they work the calendar as you set them in **Settings → Permissions**. To start with they are switched off, and they get the calendar in **Read‑only** mode: bookings are visible but cannot be created, moved or deleted.

On a read‑only calendar the **Publish** button and the **Actions** menu are not shown, so **Kiosk mode** and **Print PDF** are not offered either.

Bookings of other companies are never reachable, whatever the setting. A Chief Pilot or Flight Instructor who can edit finds **Edit** in the Schedule menu. Editing the calendar does not open Schedule review, Availabilities or Cancellations: those pages follow **Who can open Review**, which is for the manager user types.

{% hint style="info" %}
All times on this page are shown in your **company time zone**, displayed in the page header.
{% endhint %}

### The calendar grid

Aircraft are listed down the left side; time runs across the top. Each schedule record appears as a coloured block on its aircraft row.

* **Views** — Switch between **Day**, **Timeline**, **Week** and **Month** from the buttons in the top‑right of the calendar. **Day** shows one column per aircraft; **Timeline** shows the same day as a horizontal board, one row per aircraft, which reads like an operations board. From 15 aircraft on, the day view is always the timeline and the button is simply **Day**. Your browser remembers the last view you used.
* **Now indicator & navigation** — A line marks the current time. Use **today / prev / next** to move through dates, or click a day heading to jump to it.
* **Business hours shading** — Daylight hours for the base airport (sunrise to sunset) are highlighted so night operations are easy to spot.
* **Maintenance blocks** — Open maintenance jobs appear as striped 🔧 background bands on the affected aircraft, and the slot cannot be booked over them.
* **Airworthiness blocks** — A red ⛔ band covers an aircraft row from the moment its latest signed CRS stops being valid (the **Fixed date** set when the CRS was signed) or an aircraft document (insurance, airworthiness, registration…) expires. Selecting a slot inside the band is refused and a notice above the calendar names the aircraft, the instant and the maintenance job or document responsible, with a link to open the job. The same notice appears in the flight form, and Save is disabled, if you set a start inside the band by hand. To lift it, sign a new CRS, change that job's fixed date, or renew the document. Only the aircraft's **latest** signed CRS counts — an older job's fixed date no longer applies once a newer CRS is signed.
* **Colour legend** — A legend below the calendar maps the left‑border colour of each block to its status (Draft, Scheduled, Confirmed, Delay, Departed, Landed, Canceled, Dispatched). A 🛣️ road icon marks local / touch‑and‑go training missions.
* **Crew on the block** — Each block shows the booking's **callsign** and flight type (for example *LMV210 · Medeva*; a callsign left as the aircraft registration is not repeated), then the PIC, then the SIC, then the route. If the booking has a **supervisor**, they are shown on their own line behind a 🕵 icon (hover the icon to see "Supervisor"). When there is no SIC, the supervisor takes the SIC's line: the supervisor is then directly supervising the PIC, for example a student on a solo flight. Crew names are shown to staff, and to pilots on their own bookings.

{% embed url="https://youtu.be/sFOjrTSVSAc" %}

<figure><img src="../.gitbook/assets/schedule-calendar-supervisor.png" alt="Day view of the schedule calendar. Two SOLO flights on FL-172 and FL-INS each show the student and, behind a supervisor icon, the same supervising instructor, S.Chase. An SPIC flight on FL-DGG shows the PIC, the SIC and the supervisor F.Gonza. A Dual flight on FL-DHG shows PIC and SIC only."><figcaption><p>Solo flights show their supervisor in place of the SIC. One instructor (S.Chase) supervises two overlapping solos.</p></figcaption></figure>

### Creating a flight

Click and drag on an aircraft row to select a time slot. The **New Flight** form opens with the date, start and end times, aircraft and callsign pre‑filled from your selection. See [The schedule record edit form](#the-schedule-record-edit-form) below.

### Editing, moving and resizing

* **Click** a block to open the edit form.
* **Drag** a block to a new time or a different aircraft row.
* **Resize** the edges of a block to change its start or end time.

When you move, resize or edit a flight that is **not a Draft** (i.e. already published to crew), a confirmation prompt appears first. For moves and resizes you can tick **Notify crew** so the affected pilots are alerted to the change. Overlapping bookings on the same aircraft are not allowed.

Moving a published flight to a later start time, on the same aircraft and with the same crew, is recorded in its change history as **Delayed**, with the old and new times. Any other move or resize is recorded as **Change**. You can also delay a flight by a set number of minutes, with a reason, from the [Schedule Review page](schedule-review-page.md#delaying-a-flight).

### Base filter

If your company has more than one operational base, a **base selector** appears in the header. Choosing a base limits the calendar to that base's aircraft and loads that base's airport (sunrise/sunset and METAR for kiosk mode). Choose **All bases** to see the whole fleet.

### On‑duty pilots strip

Managers who can edit the calendar (user types up to Trainings Manager) also see an **on‑duty pilots** strip above the calendar, summarising which crew are on duty for the dates currently in view. It follows the base filter and the visible date range.

## The schedule record edit form

The edit form has the flight data on the left and dynamic, supplemental information on the right. For the full list of fields and the schedule record lifecycle, see [Flight Schedule Records](flight-schedule-records.md).

Only five fields are mandatory: **Aircraft**, **Callsign**, **Flight Type**, **Offblocks** (start) and **Onblocks** (end). The callsign defaults to the aircraft registration if left empty.

<figure><img src="../.gitbook/assets/schedule-edit-crew-availability.png" alt="New Flight form showing crew availability status, Docs OK indicator and a blocked save for an unavailable SIC"><figcaption><p>Crew availability in the schedule record edit form</p></figcaption></figure>

### Linked Offblocks / Onblocks times

The two time fields are linked: when you change **Offblocks**, **Onblocks** moves with it so the flight duration is preserved (e.g. a 10:00–12:00 flight moved to start at 23:00 becomes 23:00–01:00). Editing **Onblocks** on its own redefines the duration.

Flights may cross midnight — Offblocks 23:00 with Onblocks 03:00 is a valid 4‑hour flight ending the next day. A flight can never reach 24 hours, and Offblocks and Onblocks cannot be the same time.

### Crew panels (PIC / SIC)

Each crew slot has a searchable pilot selector grouped by user group. The selector shows an **availability dot** next to each pilot for the selected time window:

* 🟢 **Green** — the pilot has declared themselves available.
* 🟠 **Orange** — the pilot answered *maybe*.
* 🔴 **Red** — the pilot is **unavailable**; the entry is greyed out and cannot be selected.
* A muted red dot marks pilots already **busy** (booked on another flight, on an OFF/REST base‑schedule day, or teaching a scheduled class).

Use **CLEAR**, next to the field label, to deselect the pilot.

Once a pilot is selected, the side panel shows live context:

* The pilot's **availability status** for the current time window — AVAILABLE, MAYBE, UNAVAILABLE or BUSY — which updates automatically when you change the date or times.
* Pilot group, phone and **last flight** date.
* **Documents** — checked against the [required certificates](../flights/flight-types.md) the selected flight type sets for that seat, valid at the booking's date and time. A green **Docs OK** means the pilot meets every one of them (a higher medical class also counts, see [How medicals are checked](../flights/flight-types.md#how-medicals-are-checked)); otherwise only the missing or expired certificates are listed in red. If the flight type requires **no** certificates for the seat, the card shows a grey **No docs required** instead, because nothing was checked. Hover it for a reminder of how to add requirements under **Flights → Flight types**.

<figure><img src="../.gitbook/assets/schedule-crew-no-docs-required.png" alt="Edit flight booking with flight type Local flight: both crew cards show No docs required, and hovering it shows a tooltip explaining that the flight type has no required certificates and how to add them"><figcaption><p>A <em>Local flight</em> type with no required certificates. Each crew card says <em>No docs required</em> instead of <em>Docs OK</em>; hover it to see how to switch the check on.</p></figcaption></figure>

If the selected aircraft is **multi‑pilot**, an SIC is required. The same pilot cannot be assigned as both PIC and SIC. The **Supervisor** selector shows the same availability dots.

### Training missions

If a selected PIC or SIC is enrolled in a flight training with pending missions, a **Training Mission** selector appears and the next uncompleted mission is auto‑selected (skipping missions already scheduled elsewhere). When a mission is auto‑selected, the schedule's **Flight Type** is updated to the mission's flight type automatically. If you pick a different mission by hand and its flight type differs from the schedule's, you are prompted on save to either switch to the mission's flight type or keep the current one.

### Status, supervisor and notes

The right column carries:

* **Status** — Draft, Scheduled or Canceled. Leave as **Draft** to keep the record private to managers, or set **Scheduled** to publish it to crew on save. See [Publishing multiple schedule records](publishing-multiple-schedule-records.md).
* **Supervisor / Examiner / Specialist** — a third crew slot, labelled to match your company type. An instructor may supervise several solo flights that overlap: set them as supervisor on each one. The calendar shows the supervisor on each block.
* **Notes** — free text for the crew.
* **Notify crew** — for non‑Draft records, tick to email the assigned crew when you save.

### Validation and warnings

The form checks the booking as you fill it in and lists any problems above the **Save** button. **Red** messages block saving and say why; **yellow** ones are advisory and you can still save.

**Duty and flight-time limits.** Before saving, the form runs duty and safety checks and shows warnings for:

* Flight duration over the maximum.
* Daily / monthly flight‑time limits exceeded.
* Daily duty time exceeded and minimum rest (between days and between flights) not met.

If your company has **block overtime scheduling** enabled, these violations **block saving** until resolved; otherwise they are advisory.

<figure><img src="../.gitbook/assets/schedule-warning-duty.png" alt="A New Flight booking from 12:00 to 23:00 with a red message: Flight duration exceeds maximum (8:00 hrs), saving is blocked"><figcaption><p>An 11-hour booking against an 8-hour maximum, with block overtime scheduling on. The PIC's missing documents are flagged in the same list.</p></figcaption></figure>

**Pilot attributions.** A separate, always‑blocking check stops you assigning a pilot to an **aircraft or flight type they are not entitled to** fly.

<figure><img src="../.gitbook/assets/schedule-warning-attribution.png" alt="A New Flight booking on FL-172 with PIC Martha Smith and a red message: PIC is not entitled to fly aircraft FL-172, saving is blocked"><figcaption><p>Martha Smith is attributed to other aircraft, not FL-172, so the booking cannot be saved with her as PIC.</p></figcaption></figure>

**Required documents.** If a pilot is missing a required document, or one expires before the flight ends, it is listed under their name and as a message below. For the PIC this blocks saving when your company requires PIC documents and blocks pilots without them; for the SIC it is always advisory.

**Flight type restricted to other aircraft.** If the flight type is [restricted to specific aircraft](../flights/flight-types.md#aircraft) and the booked aircraft is not one of them, a yellow caution names the allowed aircraft — for example *"ME can only be flown with FL-YLS, FL-DHG, FL-INS, FL-YME."* It is advisory: you can still save. **Auto‑pilot** applies the same rule and never places a mission on an aircraft its flight type is not allowed on.

<figure><img src="../.gitbook/assets/schedule-flight-type-aircraft-warning.png" alt="A New Flight booking of ME on FL-172 with a yellow caution that ME can only be flown with FL-YLS, FL-DHG, FL-INS, FL-YME"><figcaption><p>A booking of <em>ME</em> on a single-engine aircraft. The caution does not block saving.</p></figcaption></figure>

**Crew availability.** Re‑checked whenever you change the date, the times or the crew:

* If an assigned PIC or SIC is **unavailable** for the new time window, a red message names the pilot and **saving is blocked** until you pick another pilot or time.
* If they are merely **busy** (another booking, base‑schedule OFF/REST, or a scheduled class), an amber warning is shown but you may still save.

<figure><img src="../.gitbook/assets/schedule-warning-crew-availability.png" alt="A New Flight booking where the SIC Jan Noval is marked UNAVAILABLE with a red blocking message and the PIC Ralph Klein is marked BUSY with a yellow warning"><figcaption><p>The times were moved to 14:00–16:00. Jan Noval is marked unavailable at that time (blocks saving); Ralph Klein already has another booking (warning only). The status also shows next to each pilot's name.</p></figcaption></figure>

## Actions menu

The green **Actions** menu (top‑right) gives bulk and utility tools. It is shown to everyone who can edit the calendar. **Copy week**, **Clear week** and **Auto‑pilot** also need **Who can publish the schedule** in [Settings → Permissions](../company-management/company-settings/permissions.md#schedule-permissions), and so does the green **Publish** button next to the menu:

* **Publish** — email/notify pilots for a range of records at once (see [Publishing multiple schedule records](publishing-multiple-schedule-records.md)).
* **Copy week** — duplicate a whole week's schedule to another week.
* **Clear week** — delete every record in a date range in one step. It opens on the current week, starting on the **Start of week** set in [Company Settings → General](../company-management/company-settings/general.md). Pick another week or range in the calendar the same way as in Auto Pilot.

<figure><img src="../.gitbook/assets/clear-week-range-picker.png" alt="The Clear Week window with its date range calendar open on November and December 2026, weeks starting on Monday and the week of 2 to 8 November selected"><figcaption><p>Clear Week uses the same date range calendar as Auto Pilot. The weeks follow the company's Start of week.</p></figcaption></figure>

* **Auto‑pilot** — draft a schedule for a date range from your recent bookings and the lessons students still owe. See [Auto Pilot](auto-pilot.md).

Available to anyone who can edit the calendar:

* **Kiosk mode** — a full‑screen, auto‑refreshing display of the calendar for ops‑room screens, showing the base name and live **METAR**. It refreshes every couple of minutes and re‑centres on the current time.
* **Print PDF** — export the current calendar view to a PDF named by date.

### Estimated maintenance markers

Aircraft with a maintenance job booked show it on the calendar as an amber block that blocks bookings for its duration, exactly as before.

Aircraft with **nothing booked** instead get a blue all-day marker on the date Flylogs estimates their next check will fall due. It is a suggestion only: it overlaps freely, raises no conflict, and does not stop you booking a flight on that day. See [Next maintenance forecast](../aircraft/aircraft-maintenance/next-maintenance-forecast.md).
