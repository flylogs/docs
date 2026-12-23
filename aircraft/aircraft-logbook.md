---
description: How aircraft logs work and what each log entry means
audience: [managers, mechanics, pilots]
---

# Aircraft Logbook

Every aircraft in Flylogs keeps an automatic, read-only audit trail of its cumulative flight hours and landings. This is the **Aircraft Logbook**, made up of individual **aircraft log** entries.

You can find it on the aircraft detail page, under the **Logbook** tab.

### What is an aircraft log entry?

Each aircraft log entry is a snapshot of the aircraft's total flight time and landings at a point in time. Entries are never edited or deleted — they form a permanent history of how the aircraft's total time has progressed.

There are three types of aircraft log entries:

| Type | Created | What it means |
|---|---|---|
| **Setup / Logbook reference** | Manually, when the aircraft is created (or via **Correct airframe hours**), and automatically when the maintenance criteria changes | Establishes the aircraft's baseline hours and landings, e.g. "this aircraft has 1234.5 hours and 567 landings as of today" |
| **Flight** | Automatically, every time a pilot saves a completed flight | Records the flight's block time and landings, and the aircraft's new cumulative totals after that flight |
| **Maintenance** | Automatically, when a maintenance job affects aircraft totals (e.g. an overhaul or component replacement) | Adjusts the aircraft's hours/landings to reflect the maintenance event |

You never create Flight or Maintenance entries by hand — they appear automatically as flights are flown and maintenance is recorded.

### What you see in the Logbook tab

For each row in the logbook table:

* **Date** — when the log entry was created, shown in your company's timezone and date/time format.
* **Flight reference** — for Flight-type entries, a link to the flight (callsign and route, e.g. `ABC123 KJFK → KLAX`). For Setup entries, a "Logbook reference" badge is shown instead.
* **Time** — the time this flight added, measured on the aircraft's [hours clock](#which-clock-counts-the-hours) (only for Flight-type entries).
* **Total time** — the aircraft's cumulative flight hours after this entry. This column is always filled in.

Landings and cumulative landings are tracked the same way, alongside hours.

Hovering a row shows extra detail: flight rules (IFR/VFR) and PIC for flights, or the logbook reference timestamp for Setup entries.

### Which clock counts the hours

**Hours counted from**, next to **Total Hours** at the top of the aircraft page, shows what the aircraft's hours follow: flight time, block time, tach time, tach meter or Hobbs time. Everyone who can open the aircraft sees it. To change it, edit the aircraft and choose another option under **Maintenance criteria**, in **Hours & meters**. The same value is also listed in the **Details** card.

<figure><img src="../.gitbook/assets/hoursCountedFrom.png" alt="Aircraft summary bar showing Total Hours 1005:00 and Hours counted from Hobbs Time"><figcaption><p>Hours counted from sits next to the aircraft's total.</p></figcaption></figure>

Each option on the edit form comes with an explanation of what it does: click the one you want. They work in two ways:

| Maintenance criteria | What each flight does to the aircraft's hours |
|---|---|
| **Flight time**, **Block time** | Adds the flight's duration. |
| **Tach time** | Adds the difference between the flight's tach start and tach end. |
| **Tach meter** | Sets the hours to the flight's tach end reading. |
| **Hobbs time** | Sets the hours to the flight's Hobbs end reading. |

With **Tach time**, the hours add up the tach of the flights logged in Flylogs. They stay equal to the tach on the aircraft only while every flight starts exactly where the previous one ended. Tach run between two logged flights (a ground run, a flight logged elsewhere) is not counted, and a start reading typed below the previous end is counted twice. With **Tach meter** or **Hobbs time**, the next flight's reading takes the hours to the meter, so these gaps are absorbed. Tach meter and Hobbs time need the matching **Tach timer** or **Hobbs timer** switched on, so crews enter the reading on every flight.

Company managers and the aircraft's managers can change the maintenance criteria, on every plan.

An aircraft can record a Hobbs or tach meter on every flight without counting its hours on that meter. If **Hours counted from** shows **Block Time**, for example, the Hobbs readings are stored on the flights, but the hours add up block time and will drift away from the Hobbs on the aircraft.

### Make the hours follow the tach or Hobbs

Do both of these in one save on the aircraft edit page:

1. Under **Hours & meters**, choose **Tach meter** (or **Hobbs time**) under **Maintenance criteria**.
2. Under **Advanced**, press **Edit** next to **Correct airframe hours**. Enter the latest meter reading as **Flight hours**, the current landings, and a date and time after the last flight landed.

<figure><img src="../.gitbook/assets/tachMeterCriteria.png" alt="Hours and meters section with Maintenance criteria set to Tach meter, each option with its explanation"><figcaption><p>Tach meter: the hours follow the tach reading entered on each flight.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/tachMeterCorrectHours.png" alt="Correct airframe hours with flight hours 4280.00, 8239 landings and a date"><figcaption><p>Set the hours to the tach as it reads now.</p></figcaption></figure>

Do both, because changing the criteria alone keeps the hours where they are, and a reading lower than those hours is not used (see below). Earlier flights keep the hours they were counted with.

From then on, each confirmed flight sets the hours to its end reading. In the example below, the tach ran 0.6 h between the two flights of 22 December. The second flight added 0.8 h of its own, and the hours still went to its end reading, 4282.50.

<figure><img src="../.gitbook/assets/tachMeterLogbook.png" alt="Aircraft page showing Total Hours 4282.50, Hours counted from Tach meter, and a logbook with two flights after a logbook reference at 4280.00"><figcaption><p>The total follows the last tach reading.</p></figcaption></figure>

### When a meter reading is not used

On an aircraft counted on **Tach meter** or **Hobbs time**, the end reading of each flight becomes the aircraft's hours. As a safeguard, a reading **lower than the recorded hours** is not used, so a mistyped value cannot wind the hours back. The flight adds its own time instead: the difference between its start and end readings.

Flylogs shows when this has happened, to everyone who can see the logbook or the flight:

* **In the logbook**, a warning triangle appears on that flight's **Time** column. Hover over it to read the explanation.
* **On the flight page**, the same explanation appears under the reading.

<figure><img src="../.gitbook/assets/logbookIgnoredReading.png" alt="Aircraft logbook with a warning triangle on the flight of 5 November"><figcaption><p>The flight of 5 November has a warning: its Hobbs reading was not used.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/flightIgnoredReading.png" alt="Flight page with Hobbs 962.50 to 963.70 and a warning that the reading is below the aircraft's recorded hours"><figcaption><p>The flight page gives the reading, what the flight added, and the aircraft's hours after it.</p></figcaption></figure>

To clear the warning, do one of these:

* **The reading is wrong:** correct it on the flight. The logbook is recalculated when you save.
* **The recorded hours are wrong:** use **Correct airframe hours** under **Advanced** on the aircraft edit page.

### When the tach or Hobbs is replaced

A new tach or Hobbs starts again from zero, but the aircraft keeps its hours. Count the hours on **Tach time** (or **Block time** or **Flight time**) from then on. Each flight then adds its own time to the aircraft's total, so the total carries on from where it was. There is no need to correct the airframe hours.

Do not use **Tach meter** or **Hobbs time** on an aircraft whose meter has been replaced. They set the hours to the meter reading, and a new meter no longer shows the aircraft's total hours.

On the first flight with the new meter, enter the start reading as it reads, usually **0.00**. Flylogs accepts a start of 0.00 when the end reading matches the flight: it can be at most the flight's block time × 1.2 plus 30 minutes. A start of 0.00 with a higher end reading is still treated as a reading that was not entered.

### Downloading the logbook

Use the **Download** button on the Logbook tab to export the full logbook as an Excel file, with the same columns as the on-screen table.

The export also carries each flight's meter readings, but only for the meters the aircraft is set up to record (**Hobbs** and/or **Tach** on the aircraft edit page):

* **Tach start / Tach end / Tach time** — for aircraft that record a tachometer.
* **Hobbs start / Hobbs end / Hobbs time** — for aircraft that record a Hobbs meter.

Readings are exported exactly as they are entered on the flight (two decimals) and the **time** column is the difference between the two readings, in decimal hours. It is left blank when either reading is missing. An aircraft with no meters configured exports the same columns as before.

For aircraft that track fuel, four fuel columns follow the meters, with the units in the header:

* **Fuel start / Fuel end** — fuel on board at engine start and shutdown, in the aircraft's gauge unit.
* **Fuel uplift** — the flight's own uplift plus every uplift recorded after its [legs](../flights/flight-legs.md#fuel), in the uplift unit.
* **Fuel used** — start + uplifts between legs − end, in the uplift unit. Blank when the start or end reading is missing, or when the units cannot be converted because the aircraft has no fuel type.

<figure><img src="../.gitbook/assets/aircraft-logbook-xlsx-fuel.png" alt="Logbook export with FUEL START, FUEL END, FUEL UPLIFT and FUEL USED columns in litres"><figcaption><p>The fuel columns in the logbook export, between FLIGHT and TOTAL TIME.</p></figcaption></figure>

### Setting up initial hours

When you [create a new aircraft](create-your-aircraft.md), you enter its current flight time and landings — this becomes the first Setup log entry.

If the aircraft's totals ever need correcting later (for example after a data entry mistake), staff/admin users can use the **Reset aircraft hours** button on the aircraft edit page. This creates a new log entry (a logbook reference) with the corrected totals at the date you choose, and recalculates every entry after that date from it. Earlier entries, earlier logbook references and the entries Flylogs adds when the aircraft's hour-counting method changes are kept; a logbook reference dated on or after the new one is replaced by it.

### Entering an old (backdated) flight

Flight log entries are placed in the logbook by the flight's date, not by the order in which you save them. If you save a flight dated earlier than flights you've already logged for that aircraft, Flylogs automatically recalculates the cumulative totals for that flight and every later entry, so the **Total time** and **Total landings** columns stay correct and in chronological order.

What this means in practice:

* **Final totals stay accurate.** Even if you log flights out of order, the logbook ends up consistent — nothing is silently left wrong.
* **It can be slow.** On an aircraft with a long flight history, saving one backdated flight forces a recalculation of every log entry after it. The save may take noticeably longer than logging a normal, current-dated flight.
* **No warning is shown.** Flylogs does not currently warn you that a flight is out of chronological order, or tell you how many later entries will be recalculated — it just happens silently on save.
* **The logbook block window can be bypassed by admins.** Companies can set how many days back a flight can be dated (`flights_block_days`). Regular pilots are blocked from entering flights older than this window, but Company Administrators, Operations Managers and Compliance & Safety Managers are exempt and can enter flights from any date in the past.

**Recommendation:** only enter backdated flights when necessary (e.g. importing historical data or correcting a missed entry), and avoid doing so on aircraft with very large flight histories during busy operational periods, since the recalculation runs synchronously when you save.

### Aircraft log vs. maintenance jobs

The aircraft logbook is not the same as the **Maintenance** tab:

* The **Maintenance** tab tracks actual maintenance work orders/jobs (open, completed, history).
* The **Logbook** tab tracks the resulting changes to the aircraft's cumulative hours and landings.

A completed maintenance job that adds hours (e.g. an engine overhaul) will produce a Maintenance-type entry in the logbook reflecting the aircraft's new totals — but the job itself lives in the Maintenance tab.

### Who can see and create log entries

* **Viewing** the logbook is available to anyone with access to the aircraft.
* **Creating** Setup or Maintenance entries manually (via aircraft creation or "Reset aircraft hours") is restricted to staff/admin roles.
* Flight entries are created automatically for any pilot saving a flight — no special permission needed.
