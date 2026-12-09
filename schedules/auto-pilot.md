---
audience: [managers]
plan: club
---

# Auto Pilot

Auto Pilot drafts a schedule for a date range you choose. It starts from the lessons each student still has to fly. For every lesson it chooses the mission and flight type, then an aircraft that flies it, then an instructor or supervisor, then the earliest free slot. Your [criteria](#criteria) set the limits at every step. Everything it creates is a **DRAFT**. Nobody is notified until you publish.

Open it from the **Schedule Manager** → **Actions** → **Auto Pilot**. It is available to the user types switched on under **Who can publish the schedule** and **Who can manage other people's bookings** in [Settings → Permissions](../company-management/company-settings/permissions.md#schedule-permissions): to start with, Company Administrators, Operations Managers and the management roles down to Crew Scheduling. Auto Pilot is part of the schedule, on the Club Essentials, Premium and Unlimited plans.

<figure><img src="../.gitbook/assets/autopilot-window.png" alt="The Auto Pilot window: a short description, the date range 13 to 19 December 2026 with Next week, Next 2 weeks and Next 4 weeks buttons, the Skip aircraft maintenance status checks switch, Plan maintenance on quiet days and Re-plan Auto Pilot drafts after this range ticked, and the Criteria, Cancel and Start Auto Pilot buttons"><figcaption><p>The Auto Pilot window opens on next week.</p></figcaption></figure>

**Date range.** Pick the first and last day in the calendar, or press **Next week**, **Next 2 weeks** or **Next 4 weeks** to plan a rolling horizon from next week on. Any span up to 62 days works: one day, a long weekend, a fortnight. The window opens on next week. Weeks start on the **Start of week** set in [Company Settings → General](../company-management/company-settings/general.md), both here and in the calendar.

<figure><img src="../.gitbook/assets/autopilot-range-picker.png" alt="The Auto Pilot date range calendar open on November and December 2026 with weeks starting on Monday and 9 to 15 November selected"><figcaption><p>Choosing the range. Weeks start on the company's first day of the week.</p></figcaption></figure>

## How Auto Pilot builds a schedule

<figure><img src="../.gitbook/assets/autopilot-process.png" alt="Flow chart. 1 Read the criteria and the operation. 2 Learn from the last three months of bookings. 3 List every student's due lessons. 4 For each day, in rounds, for each student least served first, for each due lesson: a mission and flight type, b aircraft, c earliest free slot, d instructor or supervisor, e book as draft. 5 Preview, then create drafts."><figcaption><p>The order Auto Pilot follows for every run.</p></figcaption></figure>

Auto Pilot runs these steps in order:

1. **Read the criteria and the operation.** It reads your flight types and the Auto Pilot [criteria](#criteria). For each aircraft it reads the maintenance jobs, the documents and the hours left before maintenance. It also reads the operating hours of each base, the bookings already in the range, and everyone's availability, classes and certificates for the whole range. Existing bookings are never moved. If the crew availability cannot be read, Auto Pilot stops and plans nothing.
2. **Learn from the last three months of bookings.** From your real bookings (drafts and cancellations are ignored) it learns:
   * which aircraft each flight type is flown on;
   * the training **tracks** that follow from that;
   * who instructs each flight type (this one looks back 12 months, see [Instructors and supervisors](#instructors-and-supervisors));
   * how long a slot of each flight type usually lasts.

   Past weeks are only learned from. They are not copied into the new range.
3. **List every student's due lessons.** The students are everyone who had a lesson booking in the last 13 weeks, and everyone enrolled on a course in the last 13 weeks who has no booking yet. For each student, Auto Pilot takes the next mission of every track they are in. Missions are skipped when they are already passed or already booked, when they are ground sessions, or when their flight type is not booked by the criteria. A student's track stops at a progress check or an exam (see [Checks and exams](#checks-and-exams)). A lesson is never placed before an earlier lesson of the same course that is booked later on the schedule: if lesson 11 is already booked for next week, lesson 13 waits until after it. With **Re-plan Auto Pilot drafts after this range** on (the default), Auto Pilot's own unpublished drafts after the range do not hold lessons back: the lesson is planned in this range instead, and its later draft is removed when you press **Create**. Published bookings and drafts made by hand are never moved.
4. **Book the lessons, day by day.** For each day of the range, Auto Pilot works in rounds. In every round, each student gets at most one lesson. Students who have been booked least in this run come first. Among them, these come first: students behind the target date of their course (the **Finish before** date of their enrolment), students with three missions or fewer left, students who have not flown for two weeks, and new students. Then those who flew longest ago. For each lesson the student is due, it tries:
   1. **Mission and flight type.** The lesson sets the flight type and who sits where: the instructor as PIC and the student as SIC, the student as PIC with the instructor beside them, or the student alone. The student's daily, weekly and per-type limits are checked here.
   2. **Aircraft.** An aircraft at the student's home base that flies that flight type, has the [equipment](#aircraft-equipment) the lesson needs, is airworthy, has no maintenance in the way and still has hours left. A maintenance already on the schedule resets the hours. The aircraft the flight type is usually flown on are tried first; when they are busy, another aircraft of the same class from the training fleet stands in. Aircraft with fewer hours booked in this run are tried first, so the work is spread across the fleet, and the aircraft are flown so their inspections fall due one after another (see [Maintenance](#maintenance)). A mission authorized for one aircraft only is booked on that aircraft. A home base that has no aircraft does not hold a student back.
   3. **Earliest free slot.** Inside the base's operating hours, on a 30-minute grid, never a slot that has already started. Night lessons and solos follow the [mission conditions](#mission-conditions). The aircraft keeps the **minutes between flights** set in the criteria free before and after every flight. The slot is as long as that flight type's bookings usually last, and never shorter than the flight time the syllabus plans for the mission. The aircraft and the student must both be free, and the student must be available (see [Who counts as available](#who-counts-as-available)).
   4. **Instructor or supervisor.** A dual lesson needs an instructor based at the aircraft's base who teaches that flight type, is free, holds a valid instructor rating, and is within their limits and the company's [flight time limitations](#flight-time-limitations). The instructor assigned to the student on the course comes first when free. Otherwise the instructor who has taught the fewest lessons in this run comes first, so the work is spread across the instructors; between two with the same number, the one who already flies that aircraft is chosen. A progress check goes to someone other than the instructors of the student's last three lessons whenever another instructor is free, and an exam goes to an examiner when one is free. A solo of a flight type set to **Supervisor** needs a supervisor (see [Supervision](#supervision)).
   5. **Book it as a draft.** The aircraft, crew and limits are marked as used, and Auto Pilot moves on to the next student.

   When nothing fits, Auto Pilot tries the next aircraft, the next slot, then the student's lesson on another track. If none of those works, the lesson waits for a later round or day. The [summary](#reviewing-the-result) under the plan counts, for each reason, the days a student owed a lesson and got none.
5. **Preview, then create.** You review the plan. **Create** saves every flight as a draft.

An operation where no student owes a lesson, such as a non-training operator, keeps the earlier behaviour. Auto Pilot copies the recurring pattern of the last four weeks and fills the free time on each aircraft.

### Who counts as available

Auto Pilot books people only inside the availability they published: **Available** or **Always** for the whole slot, or DUTY or STANDBY in the base roster. Someone who entered nothing for the slot is not booked. Nobody is booked who is marked **Unavailable** or **Maybe**, is already booked, is on an OFF or REST day in the base roster, or is in a class: teaching it, or invited to it as a student. A student who told the school they will miss the class, or whose absence is excused, counts as free.

To let Auto Pilot book people who entered nothing, untick **Only book crew who published availability** in the [criteria](#criteria). It then follows the **Require confirmed availability** setting in [Company Settings → Schedule](../company-management/company-settings/schedule.md): with that setting off, only people marked **Unavailable** or **Maybe** are left out. With it on, published availability is always needed.

In both cases nobody is booked with expired licences, medicals or ratings, or without a valid type rating for an aircraft that requires one. An instructor whose instructor ratings (FI, CRI, IRI, TRI, SFI, MCCI or STI) have all expired is not booked to teach or supervise. Someone with no instructor rating recorded at all is not held back by this check.

### Flight time limitations

Auto Pilot follows the [duty limits in Company Settings](../company-management/company-settings/duty-limits.md) for everyone it puts in a cockpit, students and instructors alike:

* **Minimum rest between flights.** Two flights of the same person are at least this far apart.
* **Maximum flight hours a day.** A person's flights on one day, those already on the schedule included, stay within the limit.
* **Maximum duty hours.** The time from a person's first take-off to their last landing of the day stays within the limit.

A limit left empty is not applied. These are the same limits the booking window warns about, and blocks on when **Block overtime scheduling** is on. Rest between days and FTL-profile limits (FDP, cumulative duty) are not checked by Auto Pilot: the booking window still warns about them when you review the drafts.

## Mission conditions

Auto Pilot reads each mission of the syllabus for what it needs from the sky and the aircraft:

* **Night.** A mission whose name or description says night (in any of the languages Flylogs is used in) starts after evening civil twilight at the aircraft's base. If the base closes before then, set **Night lessons until** in the criteria: night lessons may then run past closing time up to that hour, on days the base opens. Without it, a night lesson that does not fit is left for a manager and counted under "night lesson".
* **Solo.** A lesson with no instructor on board is booked between sunrise and sunset.
* **IFR.** A mission flown under IFR goes on an aircraft marked **IFR-certified**, once your fleet has equipment recorded.
* **Cross-country.** The slot is never shorter than the flight time the syllabus plans for the mission.

Sunrise, sunset and twilight are worked out for the airport of the aircraft's base.

### Endorsements, authorizations and stage checks

* **Stage checks.** On a course with stage checks, a mission after a stage check the student has not passed is not booked. The student is counted under "wait for a stage check to be passed".
* **Mission authorizations.** A mission that needs a signed authorization is booked only once an instructor has signed it. An authorization signed for one aircraft is booked on that aircraft.
* **Required ground lessons.** A mission that lists ground lessons it requires is booked only once the student has completed them.
* **Solo endorsement.** Write the name of your solo endorsement certificate in the criteria, for example "Solo Endorsement". A solo is then booked only while the student holds a valid certificate whose name contains it. Leave it empty if your school does not record one.

### Aircraft equipment

On each aircraft's page (**Aircraft** → edit → **Operation**), mark what it is equipped for: **Tailwheel**, **Complex**, **High performance**, **IFR-certified** and **Glass cockpit**. In the criteria, the **Needs** column says what each flight type's lessons need, for example IFR-certified for instrument lessons or Complex for a complex endorsement. Auto Pilot books those lessons only on aircraft that have it.

## What Auto Pilot books

**Lessons students still owe.** For each student, Auto Pilot reads their active training courses and picks the next lesson they have not completed and that is not already booked. A syllabus often runs several phases side by side, for example aircraft lessons, instrument lessons, simulator sessions and multi-engine lessons. Auto Pilot treats each of these as a separate **track**. A student can be given their next simulator session and their next aircraft lesson in the same week. Finishing a simulator session does not hold back their flying lessons.

* A track the student has not started yet only opens once everything listed before it in the course is done. A new student is not given the multi-engine phase on day one.
* A **solo** lesson is never booked while a dual lesson before it is still owed (for example the pre-solo check), even if that dual lesson is already booked.
* Lessons the student has moved past are not booked again. These are lessons listed earlier in the same track that were never logged, for example an opening ground session.
* A newly enrolled student is planned from their first lesson, even before any booking.
* A student enrolled more than 13 weeks ago who has not had a lesson booking for 13 weeks is not planned. Book their next lesson by hand once and Auto Pilot picks them up from then on.

### Checks and exams

Flight schools often give a progress check the same flight type as the lessons around it, so the flight type alone cannot say what is a check. Auto Pilot reads each mission's name and course and sorts it into one of these:

* **Lesson** — booked by Auto Pilot.
* **Progress check** — a stage check, phase test, evaluation or pre-solo check. Examples: "Prueba parcial", "EJ 14: Verificación previa al vuelo solo", "EX 9: Progress test".
* **Exam** — a skill test or check ride.
* **Ground** — never flown, so never booked.

The sorting is done by Flylogs AI from the mission name, in any language. When the AI is not sure, a fixed list of keywords decides. Each mission is sorted once and the result is stored, so later runs do not ask again. A mission that is renamed is sorted again.

By default Auto Pilot books neither progress checks nor exams, because they need a named checker or examiner. A manager books them. While a student still owes a check, the lessons after it in that track wait. Turn on **Book progress checks** or **Book exams** in the criteria to let Auto Pilot book them as ordinary lessons.

**Where each flight type is flown.** Auto Pilot learns from your last three months of bookings which aircraft each flight type is really flown on. For example, simulator sessions on the simulator, multi-engine lessons on the twins and instrument lessons on the IFR aircraft. It only places a lesson on those aircraft, or on another aircraft of the same model. This is in addition to any [aircraft restriction set on the flight type](../flights/flight-types.md#aircraft). Drafts and cancelled bookings are not learned from. The build log lists what was learned.

**Crew.** A dual lesson is booked with an instructor in the instructor seat. Auto Pilot picks someone who teaches that flight type, preferring an instructor who already flies that aircraft. Examiners and anyone you excluded are never picked (see [Instructors and supervisors](#instructors-and-supervisors)). If no instructor is free, the slot stays open.

## Criteria

Press **Criteria** in the Auto Pilot window.

**Every run** sets the limits that apply across all flight types:

| Setting | Default | What it does |
| --- | --- | --- |
| **Lessons per student / day** | 1 | The most lessons one student gets in a day. |
| **Lessons per student / week** | 3 | The most lessons one student gets in any 7 days in a row. A student who flew Friday, Saturday and Sunday gets nothing on Monday, even though a new week started. |
| **Lessons per instructor / day** | 4 | The most lessons one instructor teaches in a day. |
| **Lessons per instructor / week** | no limit | The same in any 7 days in a row. |
| **Book progress checks**, **Book exams** | off | Let Auto Pilot book them itself (see [Checks and exams](#checks-and-exams)). |
| **Only book crew who published availability** | on | Students and instructors are booked only inside the availability they published, or on duty in the base roster (see [Who counts as available](#who-counts-as-available)). |
| **Minutes between flights on an aircraft** | 15 | Kept free on an aircraft before and after every flight, for refuelling, briefing and turnaround. |
| **Night lessons until** | empty | How late night lessons may run past closing time. Empty: night lessons stay inside the opening hours. |
| **Solo endorsement certificate** | empty | The name, or part of the name, of the certificate a student needs to fly solo. Empty: not checked. |

<figure><img src="../.gitbook/assets/autopilot-criteria-general.png" alt="Every run: 1 lesson per student a day, 3 a week, 4 per instructor a day, 20 a week, Book progress checks and Book exams ticked, Only book crew who published availability ticked, 15 minutes between flights on an aircraft, night lessons until 10:00 PM, solo endorsement certificate Solo Endorsement"><figcaption><p>The settings that apply to every run.</p></figcaption></figure>

**Lessons per student a week, per course** sets the pace each course aims for, for example 3 for the private pilot course and 2 for the instrument rating. It replaces the weekly limit above for that course's students. Leave it empty to use the weekly limit.

<figure><img src="../.gitbook/assets/autopilot-criteria-courses.png" alt="Lessons per student a week, per course: Instrument Rating 2, Multi-Engine Add-On 2, Private Pilot Certificate 3, the ATPL and FI courses empty"><figcaption><p>A weekly pace per course.</p></figcaption></figure>

The defaults come from a real school's schedule. 95% of its student days had one lesson, and 98% of its student weeks had three or fewer.

Then, per flight type:

<figure><img src="../.gitbook/assets/autopilot-criteria.png" alt="The Auto Pilot criteria window. Every run: 1 lesson per student a day, 3 a week, 4 per instructor a day, progress checks and exams not booked. Per flight type: Dual limited to 3 a day as PIC; SOLO limited to 1 a day as PIC and booked with a supervisor covering up to 3 solos at once; SOLO-NIGHT not booked; SPIC, IFR and ME booked with no limits."><figcaption><p>Example criteria: an instructor flies at most 3 Dual lessons a day, a student 1 solo a day, solos get a supervisor who covers up to 3 at once, and night solos are left to the schedulers.</p></figcaption></figure>

Next to each flight type, the window shows how Auto Pilot reads it from the flight type's seats: **Dual** (one seat logs instruction given, such as FI, or instruction received, such as dual), **Solo** (no instructor on board), **Exam** (an examiner seat) or **Ground** (no seat logs flight time).

| Setting | What it does |
| --- | --- |
| **Book** | Whether Auto Pilot may book this flight type at all. Exams (a flight type with an examiner seat) and ground sessions (no seat logs flight time) are off by default. |
| **PIC / day**, **PIC / week** | How many flights of this type one person may be PIC of per day and in any 7 days in a row. Empty = no limit. For example, set DM to 3 per day for the PIC (the instructor). |
| **SIC / day**, **SIC / week** | The same for the SIC seat. |
| **Supervisor** | Only for solo flight types. Solo flights of this type are booked with an instructor in the **supervisor** seat. |
| **Max at once** | How many overlapping solo flights one supervisor may cover. |
| **Any FI** | Everyone in the Flight Instructor group may teach this flight type. |
| **Needs** | The [aircraft equipment](#aircraft-equipment) this flight type's lessons need: TW tailwheel, CPLX complex, HP high performance, IFR IFR-certified, GLASS glass cockpit. |

<figure><img src="../.gitbook/assets/autopilot-criteria-types.png" alt="The flight types table of the criteria with the Any FI and Needs columns. Dual has Any FI ticked; Instrument Dual needs IFR; Multi-Engine Dual needs CPLX."><figcaption><p>Instrument lessons need an IFR-certified aircraft, multi-engine lessons a complex one, and any FI may teach Dual.</p></figcaption></figure>

Limits also count the bookings already on the schedule on the same day and in the 7 days around it, not only the ones Auto Pilot creates.

### Instructors and supervisors

The criteria window lists the people Auto Pilot may put in an instructor or supervisor seat. Flylogs learns them from your bookings of the last 12 months. Drafts, cancelled bookings and bookings still in the future are not counted, so Auto Pilot never learns from its own proposals.

| Shown as | Who | What Auto Pilot does |
| --- | --- | --- |
| **Instructor** | Taught at least 3 lessons of a flight type in the last 12 months. | Books them as instructor for those flight types, and as solo supervisor. |
| **FI** | In the Flight Instructor user group, without 3 lessons of any one flight type yet. | Books them for a flight type nobody has taught yet, for flight types ticked **Any FI**, and as solo supervisor. |
| **Supervisor** | Supervised at least 3 solos, without teaching lessons. | Books them only as solo supervisor. |
| **Examiner · not used** | Gave more exams than lessons: sat more often in the examiner seat of an exam flight type than in the instructor seat of a lesson. | Never books them. Book their exams by hand. |
| **Never used** | You ticked **Never use** next to them. | Never books them as instructor or supervisor. |

Only people in the Flight Instructor user group or a manager group (user groups up to Flight Instructor) are ever used. A student, pilot, captain or Theory Knowledge Instructor who sat in an instructor seat, for example a student booked as PIC of a dual lesson by mistake, is never booked to teach or supervise.

Tick **Any FI** next to a flight type in the criteria to let everyone in the Flight Instructor group teach it. Without it, a new instructor never gets the 3 lessons that make them an instructor of the type. Leave it off for flight types that need a specific rating, such as instrument or multi-engine lessons.

Each row shows the lessons taught, exams given and solos supervised in the last 12 months. Tick **Never use** next to a person and press **Save** to keep Auto Pilot from booking them as instructor or supervisor, whatever their bookings say. Untick it to let Auto Pilot use them again. People you exclude can still be booked by hand, and they can still be booked as students.

<figure><img src="../.gitbook/assets/autopilot-crew.png" alt="The Instructors and supervisors section of the Auto Pilot criteria. Robert Kessler and Sergi Salvador are Instructors; Tyler Hughes is ticked and shown as Never used; Andrew Flyers, Brianna Coleman and Emily Rhodes are FI; Andre Jackson, with 1 lesson and 6 exams, is shown as Examiner, not used."><figcaption><p>Andre Jackson gave more exams than lessons, so Auto Pilot leaves him out. Tyler Hughes was excluded by hand.</p></figcaption></figure>

### Supervision

One instructor may supervise several solo flights that overlap, up to **Max at once**. While supervising, they are not booked to fly a lesson at the same time, and an instructor who is in a class is not given a solo to supervise. When you set a supervisor by hand on an existing solo booking, Auto Pilot sees it and can add more overlapping solos for that instructor, up to the limit. If no instructor is free to supervise, the solo is not booked.

The criteria are saved for the whole company, so every manager running Auto Pilot uses the same ones. **Reset to defaults** turns every setting back to its default. Every flight type is booked unless it is an exam or ground session, with no limits and no supervisor. The run-wide limits go back to the defaults in the table above.

## Maintenance

Auto Pilot never books an aircraft that is grounded, inside a maintenance window, or whose airworthiness, insurance, registration, radio licence, weight and balance or avionics document has expired.

**Hours left before maintenance.** Auto Pilot keeps each aircraft within the flight hours left before its next maintenance. Bookings already on the schedule that are still to fly, drafts included, count against those hours too. If that maintenance is already on the schedule, Auto Pilot assumes the hours start again from the job's finish and that a new CRS is signed at it. It keeps booking the aircraft after the maintenance, instead of dropping it for the rest of the range once the hours run out. The hours available after the job are the hours set on that job, or otherwise the same interval as the last completed one.

**Skip aircraft maintenance status checks** only relaxes the hours check. It never makes a grounded aircraft bookable.

**Inspections that fall due one after another.** Among aircraft of the same class, Auto Pilot flies a little more the ones with the most hours left before their inspection, and spares the ones close to it. Over the weeks, the fleet's inspections spread out instead of all falling due in the same week.

**Plan maintenance on quiet days** (on by default, in the Auto Pilot window). When an aircraft would run out of hours in the plan, or keep less than 10 hours, Auto Pilot books its inspection on the open day with the least flying before then, at most two aircraft a day, and plans the lessons around it. The aircraft flies again after the inspection with a fresh interval. The preview lists these inspections, and **Create** adds them to the aircraft's maintenance as scheduled jobs.

## Reviewing the result

The preview lists every planned flight with its flight type, crew and supervisor. **Download PDF** exports it.

Under the flights, a summary explains the plan:

* **Aircraft use.** The average share of the opening hours that is booked, over the aircraft Auto Pilot can book: the bookings already in the range plus this plan. Open **Aircraft** to see each aircraft's booked hours, and for an aircraft with no flight, why: closed every day of the range, not airworthy, no flight type Auto Pilot books flies on it, or no student owes a lesson of a type flown on it.
* **Students.** How many active students owed a lesson Auto Pilot may book, and how many got at least one. The others are counted by why they had nothing to book: every lesson completed, every remaining lesson already booked, waiting for a progress check or exam that a manager books, or only lessons of flight types Auto Pilot does not book.
* **Ways to book more.** Auto Pilot plans the same range again with one criterion relaxed at a time, and lists those that add lessons: letting it book progress checks and exams, ticking **Any FI** for the lesson types that ran out of instructors, one more lesson per student a week, one more lesson per instructor a day, and all of them together. **Apply and re-plan** saves that change to the criteria and builds the plan again.
* **Days a student owed a lesson and got none**, by reason: not available, documents not valid, lesson limit reached, no instructor or supervisor free, no free aircraft slot, no aircraft at the student's base or with the equipment the lesson needs, closed that day, no night time in the opening hours, no daylight left for a solo, solo endorsement missing, flight time limitations, or an earlier lesson of the course booked later.
* **Revenue.** What the planned flights are worth at each aircraft's default rate, in total and per week. Hours on an aircraft without a rate are counted apart.
* **Bases.** Per base: lessons planned, instructors flying, days lost because no instructor or no aircraft was there, and aircraft left idle. A base where students keep losing days for lack of an instructor needs more instructors, or their availability.
* **Course completion.** For each student, the missions left after this plan and the date they would finish at the pace of this plan. Students late for their target date come first, marked in red, with why Auto Pilot served them first: behind, near the checkride, idle or new.

<figure><img src="../.gitbook/assets/autopilot-summary.png" alt="The Auto Pilot summary for two weeks: 7.3% average aircraft use. Ways to book more: +1 lesson by allowing 4 lessons per student a week. 25 of 70 active students owed a lesson and 19 got one; 18 wait for a stage check to be passed. Days a student owed a lesson and got none: 102 student not available, 71 lesson limit reached, 49 closed that day, 19 no instructor free, 18 solo endorsement missing. Revenue 21,861 dollars for 129.75 hours, 10,931 a week. Bases: Orlando Executive 14 lessons, 3 instructors, 13 days with no instructor; Miami Executive 6 days with no instructor. Course completion for 44 students, 3 late for their target date."><figcaption><p>Here the students' availability and the instructors at Orlando and Miami limit the plan, not the aircraft.</p></figcaption></figure>

Press **Create** to save the drafts, then review and publish them from the Schedule Manager. **Stop**, or closing the window, halts the creation: the drafts already saved stay, and the summary shows how many were not sent.

## Telling Auto Pilot bookings apart

Every booking Auto Pilot creates keeps a robot marker, before and after you publish it. The marker cannot be added to or removed from a booking afterwards.

* **On the calendar**, the booking starts with the robot icon. Hovering over it adds **Created by Auto Pilot** to the details.
* **In the booking window**, an **Auto Pilot** tag sits next to the title.
* **On the Review page**, the robot icon follows the flight type.
* **In the booking's history**, the first entry reads **SCHEDULE DRAFT CREATED by Auto Pilot**.

<figure><img src="../.gitbook/assets/autopilot-board-marker.png" alt="The Schedule Manager day view on 21 December 2026. Dual and SOLO bookings created by Auto Pilot start with a robot icon; the Rental bookings made by hand have none"><figcaption><p>Auto Pilot bookings start with the robot icon.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/autopilot-booking-badge.png" alt="The header of the booking window: Edit flight, an Auto Pilot tag and the date 12-21-2026"><figcaption><p>The booking window shows an Auto Pilot tag.</p></figcaption></figure>

Bookings created before 9 December 2026 carry no marker, even if Auto Pilot made them.

## How much Auto Pilot books

**Schedule** → **Stats** shows the bookings created each month over the last 12 months, by hand and by Auto Pilot. Above the chart you see the totals for the period: bookings created, how many Auto Pilot made, its share, and how many of its bookings have been flown. Under the chart, Auto Pilot's bookings are counted by where they stand now: still a draft, published, flown or canceled. The **PDF** button adds the same figures to the statistics report.

<figure><img src="../.gitbook/assets/autopilot-stats.png" alt="The Bookings created by hand and by Auto Pilot card: 956 bookings created, 35 by Auto Pilot, a 3.7% share and 0 flown, a monthly bar chart from December 2025 to December 2026, and the line Auto Pilot bookings now: Draft 33, Published 2, Flown 0, Canceled 0"><figcaption><p>The Auto Pilot card on Schedule → Stats.</p></figcaption></figure>

Bookings count in the month they were created. Deleted bookings are not counted, so drafts you delete instead of publishing drop out of the figures. Auto Pilot bookings are counted from 9 December 2026. The Stats page is open to managers, schedulers, flight instructors and mechanics.
