---
audience: [managers]
plan: club
---

# Crew roster

The **Roster** page (**Schedule → Roster**) plans who is on duty, on standby, off or resting at each base, day by day. From the same page you print the roster as a PDF, for a whole base or for one crew member, and e-mail each crew member their own roster.

<figure><img src="../.gitbook/assets/crewRosterPage.png" alt=""><figcaption><p>Roster page, week view, filtered to one base</p></figcaption></figure>

### Who can use it

* **View the roster and download the PDFs:** Company Administrators, the management roles, Crew Scheduling, Flight Dispatchers, Chief Pilots and Flight Instructors.
* **Add or change assignments and notify crews:** the user types switched on under **Who can edit the duty roster** in [Settings → Permissions](../company-management/company-settings/permissions.md#schedule-permissions). To start with, these are Company Administrators and the management roles up to Crew Scheduling. Company Administrators and Operations Managers always can. The same permission covers adding and changing assignments in the **Work Schedule** of a base's page.
* Without that permission, the roster is read-only: there is no **Add assignment** or **Notify Crews**, and clicking an assignment does not open it. The roster and its PDFs stay available.
* The page needs a plan that includes the schedule.

### Reading the roster

* Pick a **base** (or **All bases**) and, if you like, one **crew member**.
* Switch between **Week** and **Month**, and move with the arrows. The button between the arrows brings you back to the current week or month.
* Each assignment is a coloured box: **Duty**, **Standby**, **Off** or **Rest**. Click one to edit it, or use **Add assignment** on a base to create one.

{% hint style="info" %}
Times are shown in your **company time zone**, in your company's 12 or 24 hour format.
{% endhint %}

### Base roster PDF

* **Export PDF** in the top bar saves **one PDF with every base shown**. Each base starts on a new page. Bases with nobody rostered in the period are left out, and if nobody is rostered at all, the PDF says so.
* **Export PDF** on a base heading saves that base only.

The base roster is a crew × day table, one week per block (a month prints as several weeks). Each cell shows the duty code and its start and end times. The last column adds up each crew member's **duty time** for the week.

<figure><img src="../.gitbook/assets/crewRosterBasePdf.png" alt=""><figcaption><p>Base roster PDF</p></figcaption></figure>

### Personal roster PDF

The PDF icon next to a crew member's name saves their personal roster for the period shown:

* One line per day of the period, with the duty code, activity, base, start, end and duration. A day with nothing rostered stays empty, and a day covered by a longer assignment (several days off, for example) is marked as continued.
* **Their flights:** every flight booked for the crew member in the period, as PIC or SIC, is listed on the day it departs, marked **FLT**, in time order with that day's duty. Each flight line shows the seat (PIC or SIC), the aircraft, the route, the flight type, and the booked start, end and duration. Draft and cancelled bookings, and bookings where the crew member's own seat was cancelled, are left out.
* **Period totals:** duty days, duty time, standby days, days off and rest days, plus the number of **flights** and their booked **flight time**. Flights are never added to the duty time.
* A **crew member acknowledgement** box to sign and date.

<figure><img src="../.gitbook/assets/crewRosterPersonalPdfFlights.png" alt=""><figcaption><p>Personal roster PDF with the crew member's flights</p></figcaption></figure>

**Notify Crews** sends the same personal roster, flights included, to each selected crew member by e-mail, as a PDF attachment.

Flight lines appear when the roster is downloaded by someone whose user type is switched on under **Who can open Review** in [Settings → Permissions](../company-management/company-settings/permissions.md#schedule-permissions): to start with, a Company Administrator, a management role, Crew Scheduling, a Flight Dispatcher or a Chief Pilot. A personal roster downloaded by a Flight Instructor shows the duty only.

{% hint style="info" %}
The flights come from the schedule as it stands when you download or send the roster. If you change a booking afterwards, download or send the roster again.
{% endhint %}

### What every roster PDF shows

* Your **company logo**, the document title, and a document control block: the period, when it was issued, the time zone of the times, and the page number.
* The legend of duty codes: **DTY** duty, **SBY** standby, **OFF** day off, **RST** rest. The personal roster adds **FLT** for flights.
* A footer reminding readers that a printed copy is uncontrolled: the roster published in Flylogs is the current one.
