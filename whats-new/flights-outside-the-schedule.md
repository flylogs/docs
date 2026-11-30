---
audience: [managers, pilots]
plan: club
---

# New: Block flights flown outside the schedule until a chief pilot authorizes them

**November 2026** · Flights

<!-- Video 46 "Flights flown outside the schedule": embed the YouTube link here once it is uploaded. -->

A new company setting makes sure the schedule you plan is the schedule you fly. When it is switched on, a flight confirmed without a matching booking — or with a different student or second pilot from the one booked — is not logged straight away. It goes to a pilot at Chief Pilot level or above, and reaches the logbooks only once they authorize it.

***

### Why we built it

The schedule is where a school allocates aircraft, instructors and students. Until now nothing told a chief pilot when a flight was flown outside it: an instructor could dispatch a lesson booked with one student, fly it with another, and confirm it, and the logbook looked exactly like a planned flight. Schools asked for a way to keep every flight tied to a booking, with nothing reaching a logbook before someone responsible has looked at it.

***

### How it works

* **One switch, off by default.** Under **Company Settings → Flights → Pre-dispatch gates**, **Block flights outside the schedule** is off for every company, so nothing changes until you switch it on.

<figure><img src="../.gitbook/assets/company-settings-pre-dispatch-gates.png" alt="Pre-dispatch gates with the Block flights outside the schedule switch"><figcaption><p>The switch in Company Settings → Flights. Off by default.</p></figcaption></figure>

* **Which flights wait.** With the switch on, a flight waits for a signature when it is confirmed with **no booking**, when its only booking was **canceled**, or when its **SIC differs** from the booked one — including a SIC changed in the draft after the booking was dispatched. Simulator sessions count too. Swapping seats between the booked crew, or a different PIC with the booked student, does not.
* **The crew is warned early.** The flight form checks the flight against the schedule while it is being filled in, and says so before anyone presses confirm.

<figure><img src="../.gitbook/assets/flight-outside-schedule-form-warning.png" alt="Flight form times with a notice that the flight is not in the schedule"><figcaption><p>The SIC was changed from the booked student: the form warns that the flight will go to a chief pilot.</p></figcaption></figure>

* **Sent for authorization, not logged.** When the crew confirms, Flylogs keeps everything they entered and marks the flight **Awaiting authorization**. Until a signer authorizes it, it is in no logbook, aircraft log or bill, and it cannot be edited, canceled or deleted. The crew can withdraw the request to correct it.

<figure><img src="../.gitbook/assets/flight-outside-schedule-awaiting.png" alt="Flight page with the Awaiting authorization notice and Withdraw request"><figcaption><p>A flight waiting for authorization, with what was booked and what was flown.</p></figcaption></figure>

* **One open case at a time.** While a flight is waiting, its PIC (students included), its supervisor and whoever confirmed it cannot confirm another flight outside the schedule. Flights that match their booking still confirm normally. The form shows the lock before they try.

<figure><img src="../.gitbook/assets/flight-outside-schedule-form-locked.png" alt="Flight form with both the not-in-schedule notice and the waiting-for-authorization lock"><figcaption><p>The next flight outside the schedule is held until the first one is decided.</p></figcaption></figure>

* **Signers cannot miss it.** Every signer gets an urgent message, the flight appears at the top of their home page, and **Trainings** and **Approvals** in the menu show a count.

<figure><img src="../.gitbook/assets/flight-authorizations-home-widget.png" alt="Home page banner: 1 flight awaiting your authorization"><figcaption><p>The home page banner, with what was booked and what was flown.</p></figcaption></figure>

* **Decided on the Approvals page.** Each confirm request shows the flight, the crew, the nearest booking and who sent it. **Authorize** it and the flight is confirmed and logged in the crew's name; **Reject** it with a reason and it goes back to the crew unconfirmed. Either way you sign with your password.

<figure><img src="../.gitbook/assets/approvals-flights-outside-schedule.png" alt="Approvals page: a confirm request"><figcaption><p>Booked with one student, flown with another.</p></figcaption></figure>

Signers are active pilots at **Chief Pilot level or above** (group level 150 or lower, with the pilot flag on). A flight that a signer flew as PIC or supervisor, or confirmed, needs no authorization; nobody can decide a flight they were on or sent. Available on plans that include the schedule (Club and above).

[Manual →](../company-management/company-settings/flights.md#flights-flown-outside-the-schedule)
