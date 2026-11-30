---
audience: [managers, pilots]
plan: club
---

# New: Flights flown outside the schedule need a chief pilot's authorization

**November 2026** · Flights

<!-- Video 46 "Flights flown outside the schedule": embed the YouTube link here once it is uploaded. -->

A new company setting makes sure the schedule you plan is the schedule you fly. When it is switched off, a flight confirmed without a matching booking — or with a different student or second pilot from the one booked — has to be authorized by a pilot at Chief Pilot level or above. The flight is still confirmed and logged in full; the decision goes to the Approvals page.

***

### Why we built it

The schedule is where a school allocates aircraft, instructors and students. Until now nothing told a chief pilot when a flight was flown outside it: an instructor could dispatch a lesson booked with one student, fly it with another, and confirm it, and the logbook looked exactly like a planned flight. Schools asked for a way to keep every flight tied to a booking without getting in the way of the crew.

***

### How it works

* **One switch, off by choice.** Under **Company Settings → Flights → Pre-dispatch gates**, **Allow flights flown outside the schedule** is on for every company, so nothing changes until you switch it off.

<figure><img src="../.gitbook/assets/company-settings-pre-dispatch-gates.png" alt="Pre-dispatch gates with the Allow flights flown outside the schedule switch"><figcaption><p>The switch in Company Settings → Flights. On by default.</p></figcaption></figure>

* **Which flights need authorization.** With the switch off, a flight needs a signature when it is confirmed with **no booking**, when its only booking was **canceled**, or when its **SIC differs** from the booked one — including a SIC changed in the draft after the booking was dispatched. Simulator sessions count too. Swapping seats between the booked crew, or a different PIC with the booked student, does not.
* **The crew is warned early.** The flight form checks the flight against the schedule while it is being filled in, and says so before anyone presses confirm.

<figure><img src="../.gitbook/assets/flight-outside-schedule-form-warning.png" alt="Flight form times with a notice that the flight is not in the schedule"><figcaption><p>The SIC was changed from the booked student: the form warns that confirming will need an authorization.</p></figcaption></figure>

* **The flight is confirmed, then countersigned.** Nothing is lost: the flight goes into the logbooks as usual, and its page shows **Awaiting authorization** until a signer decides.

<figure><img src="../.gitbook/assets/flight-outside-schedule-awaiting.png" alt="Flight page with the Awaiting authorization notice"><figcaption><p>A confirmed flight waiting for authorization.</p></figcaption></figure>

* **One open case at a time.** While a flight is waiting, the staff responsible for it (the PIC, the supervisor and whoever confirmed it; students are never held) cannot confirm another flight outside the schedule. Flights that match their booking still confirm normally. The form shows the lock before they try.

<figure><img src="../.gitbook/assets/flight-outside-schedule-form-locked.png" alt="Flight form with both the not-in-schedule notice and the waiting-for-authorization lock"><figcaption><p>The next flight outside the schedule is held until the first one is signed.</p></figcaption></figure>

* **Signers cannot miss it.** Every signer gets an urgent message, the flight appears at the top of their home page, and **Trainings** and **Approvals** in the menu show a count.

<figure><img src="../.gitbook/assets/flight-authorizations-home-widget.png" alt="Home page banner: 1 flight awaiting your authorization"><figcaption><p>The home page banner, with what was booked and what was flown.</p></figcaption></figure>

* **Decided on the Approvals page.** Each case shows the flight, the crew, the nearest booking and who confirmed it. **Authorize** or **Reject** it and sign with your password; a rejection needs a reason, which the crew sees on the flight.

<figure><img src="../.gitbook/assets/approvals-flights-outside-schedule.png" alt="Approvals page: Flights confirmed outside the schedule"><figcaption><p>Booked with one student, flown with another.</p></figcaption></figure>

Signers are active pilots at **Chief Pilot level or above** (group level 150 or lower, with the pilot flag on). A flight that a signer flew as PIC or supervisor, or confirmed, needs no authorization; nobody can decide a flight they were on or confirmed. Available on plans that include the schedule (Club and above).

[Manual →](../company-management/company-settings/flights.md#flights-flown-outside-the-schedule)
