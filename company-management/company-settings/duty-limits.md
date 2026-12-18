---
description: Duty time and flight time limitations, rest requirements and duty records
audience: [managers]
---

# Duty Limits

The Duty Limits tab encodes your legal flight and duty time limitations. Flylogs uses these values in two ways:

1. **While scheduling** — the schedule editor warns the roster manager when a slot would push a pilot over any limit, and can refuse to save it (see *Block overtime scheduling* below).
2. **In the background** — our servers run daily checks on all logged flight and duty time and send warning messages when a configured limit is exceeded.

{% hint style="info" %}
This tab requires a **Premium** or **Unlimited** plan. On Free and Club plans the settings are hidden.
{% endhint %}

Leave any field empty to disable that particular limit.

### Duty time limits

* **Max duty per day / week / month** — maximum accumulated duty time in each period. Supervision and simulator sessions count as duty for commercial (AOC) and non-commercial (NCC / NCO) operators wherever they fall; for training organisations (ATO / DTO), aeroclubs and specialised operations (SPO) only when a flight the pilot operates follows them — otherwise they count as work time (see [Supervision and simulator sessions](../../schedules/ftl-compliance-forecast.md#supervision-and-simulator-sessions)). The daily figure is your own company limit — EASA ORO.FTL sets no single-day duty maximum.
* **Max single flight** — the longest single flight allowed.
* **Commute before / after duty** — a fixed commute time automatically added before the first flight and after the last flight of the day when Flylogs calculates a pilot's duty period.
* **Min rest between flights** — minimum rest required between two consecutive flights.
* **Min rest between duties** — minimum rest required between the end of one duty day and the start of the next.

### Flight time limits

Maximum accumulated **block time** per rolling period: per day, 7 days, 14 days, 28 days, 90 days and 365 days. These mirror the usual EASA/FAA flight time limitation tables — enter the figures from your own operations manual.

Sessions on aircraft marked as a **simulator** are not flight time and are left out of these totals. How they count towards duty depends on the company type — see [Supervision and simulator sessions](../../schedules/ftl-compliance-forecast.md#supervision-and-simulator-sessions).

### Duty records

* **Auto complete duty** — Flylogs automatically calculates each pilot's flight duty period (FDP) from their logged flights and activities, applying the commute times configured above. If the calculated duty time exceeds *Max duty per day*, the pilot automatically receives a warning message asking them to review and correct the record.
* **Block overtime scheduling** — turns scheduling warnings into hard stops: managers cannot publish schedule slots that would cause a pilot to exceed any duty or flight time limit. With FTL compliance enabled, this also covers the FDP limit from your FTL profile. With the switch off, the same situations only produce warnings.
* **Require duty records** — asks every crew member to enter their work start/end times each day. Pilots get a duty times widget on their dashboard where they fill in the records; see [Duty and Flight time storage](../../crew-management/duty-and-flight-time-storage.md).
  * **Days allowed to edit duty** — how far back (1 to 7 days) a pilot can still enter or correct their own duty records. Older records can only be changed by managers.

---

### FTL Compliance

{% hint style="info" %}
FTL Compliance requires a **Premium** or **Unlimited** subscription.
{% endhint %}

The **FTL Compliance** section (right column) enables automatic Flight Duty Period (FDP) calculation against a recognised regulatory scheme — EASA ORO.FTL, FAA 14 CFR Part 117, or a custom set of limits.

* **FTL enabled** — activates FDP calculation on every duty record. When a record is saved, the system calculates the FDP from the flights the pilot **operated** that day and compares it against the limit for that report time and number of sectors. Flights they only supervised count as duty but are not sectors — see [Duty is not FDP](../../schedules/ftl-compliance-forecast.md#duty-is-not-fdp). Violations are flagged in red across duty reports and the pilot view.
* **Notify crew** — sends the pilot an automatic message when a violation is detected.
* **Send managers a daily digest** — every morning, one message lists the crew members who exceeded a limit the day before: an FDP over its maximum, a daily or weekly rest that was too short, or cumulative duty over the 7, 14 or 28-day limit. It goes to the Company Administrators, Operations Managers and Crew Scheduling users of your company, and links to **Flight Crew → Duty times**. Nothing is sent on a day without violations. On by default.

**FTL Profiles** define which regulatory scheme applies and from when. Click **Add** to create a profile, choose the scheme (`ORO.FTL`, `14 CFR Part 117`, or `Custom`), and set an effective date. The profile active as of the duty record date is the one used for limit lookups. Multiple profiles can coexist to handle regulatory transitions.

<figure><img src="../../.gitbook/assets/ftl-compliance-settings.png" alt="FTL Compliance section with the Enable FTL compliance, Notify crew of violations and Send managers a daily digest switches, and the profile list"><figcaption>The FTL Compliance section in Settings → Duty Limits. Click a profile name to view its full FDP limit matrix.</figcaption></figure>

For a full description of how FDP is calculated, what violations look like across the system, and how to use the **FTL Forecast** planning page, see [FTL Compliance & Forecast](../../schedules/ftl-compliance-forecast.md).
