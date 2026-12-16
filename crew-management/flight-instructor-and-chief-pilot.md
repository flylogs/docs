---
description: Elevated pilot accounts with crew oversight and flight management capabilities
audience: [managers, instructors]
---

# Flight Instructor & Chief Pilot Accounts

Flight Instructors and Chief Pilots are elevated pilot account types with broader visibility and additional operational capabilities compared to standard Pilot or Student accounts. They are still pilot-level accounts — they have no access to company management or billing — but they have a supervisory role over flights, crew and schedule.

***

## Chief Pilot

The Chief Pilot is the highest-level pilot account. It is designed for the person responsible for flight operations oversight within your organisation.

### What a Chief Pilot can do

* **View all pilot profiles** in the organisation, including personal details, documents, medical and licence expiry dates.
* **Edit pilots** — the **Edit** button on the profile of a Chief Pilot, instructor, captain, pilot or student opens their record: personal details, account and [attributions](pilot-attributions.md), such as the aircraft they fly.
* **View all flights** — every flight logged by any pilot in the company, not just their own.
* **Create and confirm flights** for themselves or any other pilot.
* **Edit confirmed flights** — Chief Pilot is the only pilot account type that can modify a flight after it has been confirmed, with no time restriction.
* **View and manage the full flight schedule** for all pilots across the organisation.
* **Send schedule notifications** to any assigned crew member.
* **View pilot duty times** across the entire crew.
* **Access the pilot audit page** for a consolidated view of crew activity.
* **Manage FI assignments** (training organisations and aeroclubs only) — view which Flight Instructors are supervising which students, and identify students with no supervisor assigned.
* **Access training student and session overviews** (Premium or Unlimited plan). With the starting settings a Chief Pilot sees the training records of every student, enrols students and manages their enrolments. Your company sets both in [Settings → Permissions](../company-management/company-settings/permissions.md#trainings-permissions).
* **Manage the company document library** — publish new documents, upload new versions, edit or delete existing ones, and create, rename, move and delete folders. Your company sets this in [Settings → Permissions](../company-management/company-settings/permissions.md#documents-permission); the Chief Pilot has it to start with.
* **Keep other people's certificates up to date** — add, edit and delete the certificates on a pilot's or student's profile. Your company sets this in [Settings → Permissions](../company-management/company-settings/permissions.md#certificates-permissions); the Chief Pilot has it to start with.
* **View the aircraft fleet** — aircraft details, status, and each aircraft's document folder, which they can also upload to and edit. Creating or editing the aircraft themselves, and signing maintenance, stays with administrators, operations managers and mechanics.
* **Log their own flights** in the same way any pilot would.

### Chief Pilot dashboard

The dashboard is oriented towards crew oversight:

* **All recent and upcoming flights** — not limited to their own; shows operations across the company.
* **All pilot schedules** — full visibility of the schedule calendar for every pilot.
* **Pilot currency overview** — upcoming medical, licence and rating expirations across all crew.
* **Pilot duty time totals** — aggregated duty records for the full crew.
* **Aircraft status** — upcoming maintenance events and any ADSB-tracked aircraft currently airborne.
* **FI assignment tree** (flight schools) — a visual overview of which instructors are managing which students, with warnings when an FI has too many assigned students.

### Limitations

* Cannot create or delete accounts, edit managers, or give anybody a user type above Chief Pilot.
* Cannot access billing, invoices or account balances.
* Cannot modify company settings, bases or user permissions.
* Cannot delete flights or safety reports.
* Cannot create or edit training programmes — only a Trainings Manager staff account can do that.

### Notifications

Chief Pilots receive the following automatic notifications:

* **Schedule notifications** — when a flight they are assigned to as PIC, SIC or supervisor is created, modified or cancelled.
* **Document / medical expiry warnings** — reminders when their own documents or licences are approaching expiry.
* **Flight confirmation** — confirmation when a flight they participated in is confirmed.

> A Chief Pilot can also manually trigger schedule notifications for any schedule event they have access to edit.

***

## Flight Instructor

The Flight Instructor (FI) account is designed for instructors who supervise student pilots. It combines the ability to log and manage their own flights with visibility into their assigned students.

### Supervisor assignment

Each Flight Instructor can be assigned as a **supervisor** to one or more students. A student can only have one supervisor at a time. The Chief Pilot and company managers can view and change these assignments from the FI Assignments page.

The supervised students are the instructor's **own students**: they are listed on the instructor's dashboard and in their FI assignment, and they are the students whose training records the instructor always sees (see [What an instructor sees of students](#what-an-instructor-sees-of-students)).

### What a Flight Instructor can do

* **View pilot profiles** — the Flight Crew list and the profile of each pilot and student: personal details, logbook, documents and licence status. The staff notes on a profile are for Chief Pilots and managers.
* **View their own flights and their students' flights** — not other pilots' flights.
* **Create and confirm flights** for themselves and their supervised students.
* **View their own schedule** and the schedules of their assigned students.
* **View their own FI assignment** — their list of supervised students.
* **Open the Trainings → Students overview** (Premium or Unlimited plan) — the list of enrolled students and their theory and flight progress, and each student's training record. With the starting settings an instructor sees every student of the company, not only the supervised ones. It is read-only for instructors: enrolling, editing, completing or resetting an enrolment is for the user types switched on under **Who can manage enrolments**, to start with the manager user types down to Trainings Manager and the Chief Pilot.
* **Submit safety reports** for incidents or hazards they observe.
* **Log their own flights** in the same way any pilot would.
* **Keep their students' certificates up to date**, when your company switches **Flight Instructor** on under **Who can edit other people's certificates** in [Settings → Permissions](../company-management/company-settings/permissions.md#certificates-permissions). To start with, instructors see other people's certificates read-only.

### What an instructor sees of students

Which students' **training records** a Flight Instructor sees is your company's choice, in [Settings → Permissions](../company-management/company-settings/permissions.md#trainings-permissions) (Premium or Unlimited plan). Training records are the **Trainings → Students** list, a student's training record and training report, and the class evaluations.

* **With the starting settings, an instructor sees every student.** Flight Instructor is switched on under **Who can see all students**.
* **To limit instructors to their own students**, a Company Administrator or an Operations Manager switches **Flight Instructor** off under **Who can see all students**. Each instructor then sees the students they supervise and the members of the [flight crew groups](flight-crew-groups.md#instructors-of-a-group) they are an instructor of. The line under the title of **Trainings → Students** reads *Your students (read only)*.
* **To add the students of the courses they teach**, also switch **Flight Instructor** on under **Who can see the students of their courses**. An instructor who teaches a subject or a class of a course then sees everyone enrolled in that course, as well as their own students.

<figure><img src="../.gitbook/assets/company-settings-permissions-trainings-instructor-off.png" alt="The Trainings section of Settings → Permissions with Flight Instructor switched off under Who can see all students"><figcaption>Flight Instructor switched off under Who can see all students</figcaption></figure>

An instructor who does not see every student does not choose their own students: they cannot name themself the tutor of an enrolment, an instructor of a flight crew group or the teacher of a subject, and they can name themself the teacher of a class only when they teach its subject. Someone who sees every student names them.

Whatever is switched on, an instructor keeps their own training record, records and signs the attendance of the classes they teach, and evaluates the students who attend them. The list of courses is not shortened, and neither are the Flight Crew list, the pilot profiles or the flights: this choice is about training records only. [Which students a person sees](../company-management/company-settings/permissions.md#which-students-a-person-sees) has the full rules.

### Schedule management

By default, Flight Instructors have **read-only** access to the schedule. They can see their own assigned flights and the flights of their supervised students, but cannot create or edit schedule records.

If your company administrator enables the **"Allow FI to manage schedules"** setting, Flight Instructors gain the ability to create and edit schedule records — the same level of schedule editing access as a Chief Pilot.

### Flight Instructor dashboard

The dashboard focuses on day-to-day instructional duties:

* **Own upcoming schedule** — assigned flights and availability for the coming days.
* **Supervised students** — list of assigned students with their current status.
* **Own flight time totals** — personal logbook summary and recent flights.
* **Own document expiry reminders** — warnings for licences and medical certificates approaching expiry.

### Limitations

* Sees the training records your company lets Flight Instructors see: every student with the starting settings, or only their own students and groups once your company narrows it (see [What an instructor sees of students](#what-an-instructor-sees-of-students)).
* Cannot enrol students or change an enrolment.
* **Cannot edit confirmed flights** — once a flight is confirmed, only a Chief Pilot or manager can modify it.
* Cannot create or modify schedule records unless the company setting "Allow FI to manage schedules" is enabled.
* Cannot send schedule notifications for schedules they did not create.
* Cannot access pilot audit, duty time overviews or the FI assignment management page (they can only view their own assignment).
* Cannot access billing, invoices or company financial data.
* Cannot modify company settings or manage other user accounts.
* Cannot create or edit training programmes.

### Notifications

Flight Instructors receive the following automatic notifications:

* **Schedule notifications** — when a flight or schedule event they are assigned to as PIC, SIC or supervisor is created, updated or cancelled.
* **Student schedule changes** — when a supervised student's assigned flight is modified.
* **Document / medical expiry warnings** — reminders for their own licences and documents nearing expiry.

> Flight Instructors can only trigger manual schedule notifications for schedule events they created themselves.

***

## Comparing the two roles

| Capability | Flight Instructor | Chief Pilot |
|---|:---:|:---:|
| View own flights | ✅ | ✅ |
| View all company flights | — | ✅ |
| View supervised students' flights | ✅ | ✅ |
| Create flights | ✅ | ✅ |
| Confirm flights | ✅ | ✅ |
| Edit confirmed flights | — | ✅ |
| View pilot profiles | ✅ | ✅ |
| Staff notes on a profile | — | ✅ |
| See every student's training record | Company setting | Company setting |
| Enrol students and manage enrolments | — | Company setting |
| View own schedule | ✅ | ✅ |
| View all pilots' schedules | — | ✅ |
| Edit / create schedule records | Company setting | ✅ |
| Send schedule notifications | Own only | ✅ All |
| View pilot duty times | Own | All pilots |
| Pilot audit page | — | ✅ |
| FI assignment management | Own only | ✅ All |
| Access billing | — | — |
| Manage user accounts | — | — |

***

## Assigning these account types

Both account types are set when a pilot account is created, or can be changed later by a Company Administrator, Operations Manager or Human Resources Manager.

To change an existing pilot's account type: go to **Pilots** → select the pilot → edit the **Account Type** field.

For more on creating pilot accounts, see [Create Pilots or Students](create-pilots-or-students.md).
For a full overview of all account types across the system, see [Account types](../company-management/account-types.md).
