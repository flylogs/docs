---
description: Choose what each user type in your company is allowed to do
audience: [managers]
---

# Permissions

**Settings → Permissions** is where you choose what each user type in your company is allowed to do. The tab has one section per area:

* **Flights**: who can create, confirm and edit flights.
* **Safety and compliance**: who can manage safety, who can manage audits and who can read every safety report.
* **Custom forms**: who can manage custom forms.
* **Trainings**: who sees which students, who manages enrolments, who manages attendance and who approves.
* **Schedule**: who manages other people's bookings, who sees drafts on the schedule board, who publishes the schedule, who manages bookings from Review, who opens Review and who edits the duty roster.
* **Documents**: who manages the company documents.
* **Certificates**: who edits and who deletes other people's certificates.
* **Billing**: who manages billing, who issues bills and who bills flights.

**Company Administrators** and **Operations Managers** can open Company Settings and change these permissions. The tab is available on every plan. The features a permission is about need their own plan: see [Safety Reports](../../sms/safety-reports.md), [Audits](../../sms/audits.md) and [Custom forms](../custom-forms.md). The **Trainings** section is shown on the **Premium** and **Unlimited** plans, which include [trainings](../../training-courses/training-basics.md). The **Schedule** section is shown on the **Club Essentials**, **Premium** and **Unlimited** plans, which include the [schedule](../../schedules/schedule-edit-page.md). The **Documents** and **Certificates** sections are shown on every plan. The **Billing** section is shown on the plans that include [billing](../../billing/introduction.md).

<figure><img src="../../.gitbook/assets/company-settings-permissions-tab.png" alt="Settings → Permissions: the Flights section with the three flight permissions, the user types that are always allowed and a switch per user type"><figcaption>Settings → Permissions</figcaption></figure>

### Change a permission

1. Open **Settings → Permissions**. The tab is in the **Operations** group, below **Flights**.
2. Find the permission you want to change, for example **Who can create flights**. The line under its name says what it allows, and **Always allowed** names the user types that have it whatever you set.
3. Click a user type to switch it on or off. A user type that is switched on is shown in green.

There is no Save button: the change is stored a moment after you make it, and a confirmation appears at the bottom-right corner of the screen. It applies to every user of that type on their next page load.

<figure><img src="../../.gitbook/assets/company-settings-permission-user-type-off.png" alt="The Flights section with Pilot switched off under Who can create flights and still switched on under Who can edit flights"><figcaption>Pilot switched off under Who can create flights. Each permission is set on its own, so Pilot stays on under Who can edit flights</figcaption></figure>

### Which user types are listed

Each permission lists the user types of your company that you can switch on or off for it.

* The **flight** permissions list every user type from Human Resources Manager down to Mechanic.
* The **safety**, **audit** and **custom forms** permissions list the manager user types, from Compliance & Safety Manager down to Chief Pilot.
* Each **trainings** permission has its own list, from Compliance & Safety Manager down to Flight Instructor or Theory Knowledge Instructor. The table under [Trainings permissions](#trainings-permissions) gives the list of each one.
* Each **schedule** permission has its own list, from Compliance & Safety Manager down to Chief Pilot or Flight Instructor. The table under [Schedule permissions](#schedule-permissions) gives the list of each one.
* The **documents** permission lists Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager and Chief Pilot.
* The two **certificates** permissions list every user type from Compliance & Safety Manager down to Flight Instructor.
* The three **billing** permissions list every user type from Compliance & Safety Manager down to Chief Pilot.
* **Human Resources Manager** is in every list, so you can see and change its permissions like those of every other user type.
* **Compliance & Safety Managers** always have the three flight permissions. They are not listed there: the **Always allowed** line under each flight permission names them. In the other sections they are listed like every other user type, switched on to start with.
* **Auditors** always see every student. They are not listed there: the **Always allowed** line under **Who can see all students** names them.
* **Company Administrators** and **Operations Managers** always have every permission. They are not listed, because there is nothing to switch.

See [Account types](../account-types.md) for what each user type is.

### Flight permissions

Flylogs splits flight handling into three independent permissions. For each one, you switch on the user types that are allowed to perform the action:

* **Who can create flights** — draft a new flight from the Flights page, dispatch a scheduled flight into a draft, or edit a draft.
* **Who can confirm flights** — turn a completed draft into a confirmed entry in the logbooks.
* **Who can edit flights** — change values on a confirmed flight or mark it as deleted.

A user only sees the matching button when their user type is switched on in the corresponding list.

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

* **Company Administrators and Operations Managers** can create, confirm, edit, delete and cancel any flight regardless of how the permissions are configured.
* **Compliance & Safety Managers** always have the three flight permissions: they can create, confirm and edit flights however the lists are set.
* **Creator and PIC self-edit window** — the user who created the flight, or the pilot listed as PIC, can edit a confirmed flight for **12 hours** after its off-block time, even if their user type is not in the edit list.
* **Editing drafts needs "create"** — changing a draft flight counts as drafting it, so it needs the **Who can create flights** permission, also for the draft's own PIC or creator. Users without it (for example students, if you have not switched them on) do not see the Edit button on drafts.
* **Active pilots only** — to create a flight you must be marked as a pilot in your profile and your account must be active. A staff-only user (no pilot flag) above the Crew Scheduling level cannot create flights even if their user type is allowed.
* **Historical and deleted flights** are locked for everybody — no edits, no deletes, no confirmations.

The other flight settings (logbook locking, flight form options and pre-dispatch gates) are on the [Flights](flights.md) tab.

### Safety and compliance permissions

The **Safety and compliance** section holds three permissions. Each one is set on its own.

<figure><img src="../../.gitbook/assets/company-settings-permissions-safety-forms.png" alt="The Safety and compliance section with Who can manage safety, Who can manage audits and Who can read every safety report, and the Custom forms section with Who can manage custom forms, each with a switch per user type"><figcaption>The Safety and compliance and Custom forms sections, as they are until you change them</figcaption></figure>

| Permission | What it allows | Switched on to start with |
| --- | --- | --- |
| **Who can manage safety** | Review, edit and delete any [safety report](../../sms/safety-reports.md) and assign its reviewer. Set the [risk matrix](../../sms/icao-8951-risk-matrix.md) and accept a risk. Export a report for the authority. Manage the [hazard log](../../sms/hazard-log.md), the [safety actions](../../sms/safety-actions.md) of reports and hazards, and the indicators of the [Safety Assurance dashboard](../../sms/safety-assurance.md) | Compliance & Safety Manager |
| **Who can manage audits** | Set up the audit areas and settings, plan and record [audits](../../sms/audits.md), keep the [question bank and checklists](../../sms/audit-checklists.md), manage [findings](../../sms/audit-findings.md), issue documents, and prepare the [management review](../../sms/management-review.md) | Compliance & Safety Manager |
| **Who can read every safety report** | See every submitted report of the company in the reports list, with the status, category, severity and department filters, open any of them, and see the statistics of [Safety report analytics](../../sms/safety-report-analytics.md) | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot |

Each of the three permissions can be switched on for Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot.

The side menu and the buttons follow these permissions: a user sees the pages and the actions their user type is switched on for.

#### Who can open a safety report

A user whose type is switched on under **Who can read every safety report** opens every submitted report. Everyone else opens:

* their own reports,
* the reports they are the assigned reviewer of,
* the reports of flights they were crew of,
* the reports that list them as an involved person,
* the reports they own a [safety action](../../sms/safety-actions.md) on,
* the **published** reports,
* a related report (a statement added to an existing report) when they can open the report it belongs to.

Their reports list shows their own reports, the ones they review, those of their flights and the published ones, with the date filter only. A person named as involved opens the report from the notification they receive. A draft is always private to its author.

After filing an **anonymous** report, a user who does not read every report goes back to the reports list: an anonymous report stores no author, so it is not one of their own reports.

#### Give safety and audits to different people

Managing safety and managing audits are two separate permissions, so a company where one person runs the safety reports and another runs compliance monitoring can give each of them their own part.

1. Open **Settings → Permissions** and go to the **Safety and compliance** section.
2. Under **Who can manage audits**, switch on the user type of the person who runs your audits, for example **Trainings Manager**.
3. Under the same permission, switch off **Compliance & Safety Manager** if that user type should no longer manage audits.
4. Leave **Who can manage safety** as it is, or change it in the same way.

<figure><img src="../../.gitbook/assets/company-settings-permissions-audits-other-user-type.png" alt="The Safety and compliance section with Trainings Manager switched on and Compliance & Safety Manager switched off under Who can manage audits, while Compliance & Safety Manager stays on under Who can manage safety"><figcaption>Audits given to the Trainings Manager, while the Compliance & Safety Manager keeps safety</figcaption></figure>

Where the two meet:

* The corrective actions of an audit finding and the actions of a management review can be verified, cancelled and reopened with either permission: by an audit manager on the finding or the review, and by a safety manager from [All safety actions](../../sms/safety-actions.md#all-safety-actions).
* Linking a safety report to an audit finding, raising a finding from a safety report, and attaching a safety report as evidence to an audit question need **Who can manage audits** and reading every safety report.
* Creating a hazard from a finding, or linking a finding to a hazard, needs **Who can manage audits**. An audit manager who does not manage safety searches the hazards by number and title to link one, and sees a linked hazard's number without a link to its page. Working on the hazard afterwards in the hazard log needs **Who can manage safety**.
* The **Audits and findings** numbers of the [Safety Assurance dashboard](../../sms/safety-assurance.md#audits-and-findings) are for the people who manage audits, auditors and the accountable manager. A safety manager who does not manage audits sees that section empty.

#### Rules that always apply

* **Company Administrators and Operations Managers** always manage safety, audits and custom forms, and read every safety report.
* **Auditors** always read every submitted safety report. They stay read-only: an auditor cannot be given a manage permission, and records their own work only on the audits they are assigned to (see [Audits](../../sms/audits.md#who-can-do-what)).
* **Managing safety includes reading every report.** A user type switched on under **Who can manage safety** reads every submitted report, also when it is switched off under **Who can read every safety report**.
* **Involved people and crews open their reports.** The people named in a report, its reviewer, the crew of its flight and the owner of a safety action on it open it whatever their user type.
* **People named for a task keep it.** The assigned reviewer of a report, the owner of a finding or of an action, and the accountable manager chosen in the audit settings keep what that task lets them do, whatever their user type.
* **Notifications follow the permissions.** A new or changed safety report is announced to Company Administrators, to the user types switched on under **Who can manage safety**, and to Chief Pilots while they read every safety report or manage safety. Operations Managers manage safety without being switched on, and are not sent this notification. The audit reminders go to Company Administrators, Operations Managers and the user types that manage audits.

### Custom forms permission

The **Custom forms** section holds one permission.

| Permission | What it allows | Switched on to start with |
| --- | --- | --- |
| **Who can manage custom forms** | Build, publish, archive and delete [custom forms](../custom-forms.md). See every response. Send a form to people, fill in the main part of a form on someone's behalf, reopen a signed copy, delete any draft copy and waive a mandatory form | Compliance & Safety Manager |

It can be switched on for Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot. Company Administrators and Operations Managers always have it.

A user type with this permission finds **Forms** under **Home** in the main menu. Who fills in, signs and sees each form is still set on the form itself: see [Who fills it in, who sees it](../custom-forms.md#who-fills-it-in-who-sees-it).

### Trainings permissions

The **Trainings** section holds five permissions. Each one is set on its own. Your company sees this section on the Premium and Unlimited plans.

<figure><img src="../../.gitbook/assets/company-settings-permissions-trainings.png" alt="The Trainings section with Who can see all students, Who can see the students of their courses, Who can manage enrolments, Who can manage attendance and Who can approve in trainings, each with a switch per user type"><figcaption>The Trainings section, as it is until you change it</figcaption></figure>

| Permission | What it allows | Switched on to start with | Can be switched on for |
| --- | --- | --- | --- |
| **Who can see all students** | See the training records of every student of the company | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher, Chief Pilot and Flight Instructor | The same eight user types |
| **Who can see the students of their courses** | See the training records of everyone enrolled in the courses they teach | Theory Knowledge Instructor | Flight Instructor and Theory Knowledge Instructor |
| **Who can manage enrolments** | Enrol students, edit an enrolment (tutor, dates and flight phase), mark it completed, stop or reopen it and reset its progress, for the students they can see. **Remove student** is for user types up to and including Trainings Manager. See [Student management](../../training-courses/student-management.md) | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager and Chief Pilot | The same five user types |
| **Who can manage attendance** | See the whole register of every class, record and sign the attendance of any class with no time limit, reopen a signed class, open the company's **Pending signatures** list, review absence justifications, and request and grade class work. See [Teacher tools](../../training-courses/teacher-tools.md) | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager and Crew Scheduling | Those five, plus Flight Dispatcher, Chief Pilot, Flight Instructor and Theory Knowledge Instructor |
| **Who can approve in trainings** | Approve or reject course revisions and graduations in **Trainings → Approvals**, and see the enrolment requests of every course there (the applications to an [open training](../../training-courses/open-trainings.md)). The staff who edit courses also need it to start, publish, discard and compare course revisions, to undo a change in the course change log and to define the stages of a course. See [Course Approvals](../../training-courses/course-approvals.md) | Compliance & Safety Manager, Human Resources Manager, Financial Manager and Trainings Manager | Those four, plus Crew Scheduling, Flight Dispatcher and Chief Pilot |

Removing a student from a course is offered to user types up to and including Trainings Manager, also where this switch is on.

The buttons and the lists follow these permissions: a user sees the students and the actions their user type is switched on for. A Flight Instructor or a Theory Knowledge Instructor who is switched on under **Who can manage attendance** finds **Sessions** and **Pending signatures** in the Trainings menu.

#### Which students a person sees

The first two permissions decide whose training records a person sees. There are three levels, from the widest to the narrowest:

1. **Every student**: the user type is switched on under **Who can see all students**.
2. **The students of the courses they teach**: the user type is switched on under **Who can see the students of their courses**. A person teaches a course when they are the teacher of one of its subjects, or of one of its classes that was not cancelled.
3. **Their own students**: the students they supervise and the members of the flight crew groups they are an instructor of. This level needs no permission. It applies to every user type from Company Administrator down to Theory Knowledge Instructor.

A person supervises a student when they are the **Supervisor** on the student's profile (see [FI assignments](../../crew-management/flight-instructor-and-chief-pilot.md#supervisor-assignment)) or the **Assigned tutor** of one of the student's enrolments. You name the instructors of a group on the group itself: see [Flight crew groups](../../crew-management/flight-crew-groups.md#instructors-of-a-group). A person sees their own students in every course those students are enrolled in.

Three examples:

* **An instructor who sees every student.** With the starting settings, Flight Instructor is switched on under **Who can see all students**. A Flight Instructor opens **Trainings → Students**, picks any course and sees every student enrolled in it.
* **An instructor who sees the students of their courses.** Theory Knowledge Instructor is switched on under **Who can see the students of their courses**. A Theory Knowledge Instructor who teaches Meteorology in one course sees every student enrolled in that course, and no student of the courses they do not teach. If they also supervise a student of another course, or are an instructor of a flight crew group, they see those students too.
* **An instructor who sees only their own students and groups.** Switch **Flight Instructor** off under **Who can see all students**. A Flight Instructor who supervises twelve students and is the instructor of one flight crew group then sees those twelve students and the members of that group, and nobody else.

<figure><img src="../../.gitbook/assets/company-settings-permissions-trainings-instructor-off.png" alt="The Trainings section with Flight Instructor switched off under Who can see all students"><figcaption>Flight Instructor switched off under Who can see all students: instructors see their own students and groups</figcaption></figure>

What a person sees applies to training records:

* the **Trainings → Students** list, where the line under the page title says which students are listed: *Students of the courses you teach* or *Your students*;
* a student's training record, training report and statistics;
* the course audit;
* the certificates register;
* a student's exam attempts, and the recovery exams listed in a student's record;
* the registrations, candidates and audit of [exam sittings](../../training-courses/exam-sittings.md);
* the list of mission authorisations and the printable authorisation;
* the class evaluations and class exam results;
* the attendance totals per student in the classes export of **Trainings → Sessions**.

It does not change the Flight Crew list, pilot profiles or flights. The list of courses is not shortened either: a Flight Instructor still sees the name of every course, and each course lists only the students they can see.

#### Rules that always apply

* **Company Administrators and Operations Managers** always have the five trainings permissions.
* **Auditors** always see every student, read-only. They cannot be given another trainings permission.
* **Everyone sees their own training record**, whatever is switched on.
* **Managing enrolments covers the students a person sees.** A user type switched on under **Who can manage enrolments** works only on the students it can see.
* **Teachers keep their classes.** The teacher of a class records and signs its attendance inside the usual time window. The teacher of a class or of its subject reads and saves the evaluation of the students who attend it, records their class exam results and sees their attendance totals, whatever the permissions say.
* **Nobody records their own result.** A person enrolled in a course does not save their own class evaluation or record their own class exam result, unless they teach that class or its subject.
* **Naming yourself.** If you do not see every student, you cannot add yourself as the tutor of an enrolment, as an instructor of a flight crew group, or as the teacher of a subject. Ask someone who sees every student to name you. You can name yourself as the teacher of a class only if you teach its subject. A Theory Knowledge Instructor can also do this for a course they teach. Naming a colleague is not restricted.
* **Only instructors and staff have students of their own.** A Captain, Pilot or Student Pilot who is named as somebody's supervisor sees their own training record only.
* **Recording a training flight does not change.** The flight form still offers the missions of the student who flies, to every instructor.
* **The other training tasks keep their own rules**: recording previous experience, moving a student to another course, issuing and correcting certificates, and exam sittings. Each page of [Training courses](../../training-courses/training-basics.md) says who can do them.

### Schedule permissions

The **Schedule** section holds six permissions. Each one is set on its own. Your company sees this section on the Club Essentials, Premium and Unlimited plans, which include the schedule.

<figure><img src="../../.gitbook/assets/company-settings-permissions-schedule.png" alt="The Schedule section with Who can manage other people's bookings, Who sees drafts on the schedule board, Who can publish the schedule, Who can manage bookings from Review, Who can open Review and Who can edit the duty roster, each with a switch per user type"><figcaption>The Schedule section, as it is until you change it, with FI Schedule Management off</figcaption></figure>

| Permission | What it allows | Switched on to start with | Can be switched on for |
| --- | --- | --- | --- |
| **Who can manage other people's bookings** | Create, change and delete any booking in the [Schedule Manager](../../schedules/schedule-edit-page.md), choose any aircraft and crew, and create [repeating bookings](../../schedules/flight-schedule-records.md#repeating-flights). Without it, the Schedule Manager opens read-only | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager and Crew Scheduling | Those five, plus Flight Dispatcher, Chief Pilot and Flight Instructor |
| **Who sees drafts on the schedule board** | See draft bookings in the Schedule Manager and move other people's bookings there. Without it, the board shows the published bookings, and a person moves only their own bookings | Compliance & Safety Manager, Human Resources Manager, Financial Manager and Trainings Manager | Those four, plus Crew Scheduling, Flight Dispatcher, Chief Pilot and Flight Instructor |
| **Who can publish the schedule** | Publish draft bookings, one at a time or all the drafts of a period with an email to the crew (see [Publishing multiple schedule records](../../schedules/publishing-multiple-schedule-records.md)), and use [Auto Pilot](../../schedules/auto-pilot.md). In the Schedule Manager, the **Publish** button, **Copy week**, **Auto Pilot** and **Clear week** also need **Who can manage other people's bookings** | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager and Crew Scheduling | The same five user types |
| **Who can manage bookings from Review** | On the [Schedule Review page](../../schedules/schedule-review-page.md): cancel a booking, correct a cancellation reason, notify the crew, delay a booking, dispatch a booking and edit its dispatch. On the **Cancellations** page: correct a cancellation reason (see [Schedule cancellations](../../schedules/schedule-cancellations.md)). On a pilot's profile: cancel one of their upcoming flights | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager and Crew Scheduling | Those five, plus Flight Dispatcher and Chief Pilot |
| **Who can open Review** | Open the Schedule Review, Cancellations and Availabilities pages, and the change history of any booking. Without **Who can manage bookings from Review**, the Review page is read-only | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot | The same seven user types |
| **Who can edit the duty roster** | Add, change and delete assignments on the [Crew roster](../../schedules/crew-roster.md) and in the **Work Schedule** of a base's page, and send each crew member their roster by e-mail with **Notify Crews**. Without it, the roster is read-only: it can still be viewed and downloaded as a PDF | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager and Crew Scheduling | The same five user types |

The menu and the buttons follow these permissions: a user sees the pages and the actions their user type is switched on for. A Chief Pilot or a Flight Instructor whose user type is switched on under **Who can manage other people's bookings** finds **Edit** in the Schedule menu. A user type switched off under **Who can open Review** no longer finds **Review**, **Availabilities** and **Cancellations** in the Schedule menu. A user type switched off under **Who can edit the duty roster** sees the roster without **Add assignment** and **Notify Crews**, and cannot open an assignment to change it.

#### Nothing changes until you change a switch

With the starting settings, every user type keeps what it does in the schedule today, whether **FI Schedule Management** is on or off. Things change only for the user types you switch on or off.

#### While FI Schedule Management is on

**FI Schedule Management** stays where it is, in [Settings → Schedule](schedule.md), and keeps working as before. While it is on:

* under **Who can manage other people's bookings**, Flight Dispatcher, Chief Pilot and Flight Instructor are ticked and locked;
* under **Who sees drafts on the schedule board**, Crew Scheduling, Flight Dispatcher, Chief Pilot and Flight Instructor are ticked and locked.

A lock marks each of these user types, and a note under the permission names the switch. They cannot be changed in this tab while the switch is on.

<figure><img src="../../.gitbook/assets/company-settings-permissions-schedule-fi-on.png" alt="The Schedule section with FI Schedule Management on: Flight Dispatcher, Chief Pilot and Flight Instructor ticked with a lock under Who can manage other people's bookings, Crew Scheduling, Flight Dispatcher, Chief Pilot and Flight Instructor ticked with a lock under Who sees drafts on the schedule board, and a note under each of the two permissions"><figcaption>FI Schedule Management on: the user types it covers are ticked and locked</figcaption></figure>

To choose for these user types one by one, turn **FI Schedule Management** off in **Settings → Schedule**. The locks go away, and each of these user types shows the value set for it in this tab. With the starting settings that is switched off, so switch on here the user types that should keep managing other people's bookings or seeing drafts.

#### Two examples

* **Instructors book for their students; Crew Scheduling publishes.** Leave **FI Schedule Management** off. Switch **Flight Instructor** on under **Who can manage other people's bookings** and under **Who sees drafts on the schedule board**. Flight Instructors then find **Edit** in the Schedule menu, create and change bookings for any student and see the drafts on the board. Flight Dispatchers and Chief Pilots keep a read-only Schedule Manager. **Who can publish the schedule** is not offered for Flight Instructors, so they do not get the **Publish** button, **Copy week**, **Auto Pilot** or **Clear week**: a new booking starts as a draft, and Crew Scheduling or a manager publishes the drafts when the schedule is ready.
* **Only Crew Scheduling publishes.** Under **Who can publish the schedule**, switch off Compliance & Safety Manager, Human Resources Manager, Financial Manager and Trainings Manager, and leave Crew Scheduling on. Those managers keep building and changing bookings, but no longer see the **Publish** buttons, **Publish schedule to pilots**, **Copy week**, **Auto Pilot** or **Clear week**. Company Administrators and Operations Managers always publish.

#### Rules that always apply

* **Company Administrators and Operations Managers** always have the six schedule permissions.
* **Everyone keeps their own bookings.** These permissions are about other people's bookings and the manager pages. Pilots, students and instructors still book, confirm, cancel and dispatch their own flights as described in [Schedules for pilots and flight instructors](../../schedules/schedules-for-pilots-and-flight-instructors.md) and [Self-scheduling](../../schedules/self-scheduling.md).
* **Give the two board permissions together.** **Who can manage other people's bookings** works best with **Who sees drafts on the schedule board**: without the second one, the board hides the drafts and keeps other people's bookings in place, even for someone who may change them in the booking form.
* **A read-only Schedule Manager has no Actions menu.** For a user type switched off under **Who can manage other people's bookings**, the Schedule Manager is read-only: no new bookings on the grid, no moving, no **Publish** button and no **Actions** menu, so **Kiosk mode** and **Print PDF** are not offered either, as on any read-only board.
* **The booking form's Status field** is part of managing bookings: a person who manages other people's bookings chooses **Draft**, **Scheduled** or **Canceled** when saving a booking, whatever **Who can publish the schedule** says.
* **Delaying a booking from Review** also needs **Who can manage other people's bookings**. **Dispatching from Review** also follows the rules of the [Flight Dispatch Function](../../schedules/flight-dispatch-function.md#who-can-dispatch-a-flight). **Cancelling a flight from a pilot's profile** is offered to user types up to Trainings Manager.
* **The instructors' availability calendar** on the Schedules page is shown to Chief Pilots and Flight Instructors only while **FI Schedule Management** is on. Switching Flight Instructor on under **Who can manage other people's bookings** does not add it.
* **Review is for the manager user types.** Its pages are not offered to Flight Instructors, Theory Knowledge Instructors, Captains, pilots or students.

### Documents permission

The **Documents** section holds one permission. Your company sees this section on every plan.

<figure><img src="../../.gitbook/assets/company-settings-permissions-documents.png" alt="The Documents section with Who can manage documents and a switch for Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager and Chief Pilot, all switched on"><figcaption>The Documents section, as it is until you change it</figcaption></figure>

| Permission | What it allows | Switched on to start with | Can be switched on for |
| --- | --- | --- | --- |
| **Who can manage documents** | In the [Document Library](../../documents/document-library.md): add, edit and delete company documents, publish a new version and delete an older one, and create, rename, move and delete folders. On a document's page: see who has read it and who still has to, who the read receipt is requested from, and send reminders (see [Manager tools](../../documents/manager-tools.md)) | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager and Chief Pilot | The same five user types |

The buttons follow this permission. A user type that is switched off opens the documents addressed to it, without **New Document**, **New Folder**, the edit and delete buttons, or the read receipts panel.

#### Rules that always apply

* **Company Administrators and Operations Managers** always manage documents.
* **Everyone reads the documents addressed to them.** This permission is about managing the library. Who opens each document is still set on the document itself: see [Group level access privileges](../../documents/document-library.md#group-level-access-privileges).
* **Crew Scheduling and Flight Dispatcher** open the documents addressed to them. They do not manage documents or folders, and do not see the read receipts panel.
* **Document Stats is for the managers.** The [Stats](../../documents/document-stats.md) page is for Company Administrators, Operations Managers and the user types from Compliance & Safety Manager down to Trainings Manager. It is not part of this permission.
* **Aircraft documents keep their own rules.** The documents filed on an aircraft are managed by the people who edit that aircraft: see [Aircraft management](../../aircraft/aircraft-basics.md).

### Certificates permissions

The **Certificates** section holds two permissions. Each one is set on its own. Your company sees this section on every plan. They are about other people's certificates: licences, ratings, medicals and the other documents on a person's profile (see [Documents & Certificates](../../crew-management/document-and-certificates.md)).

<figure><img src="../../.gitbook/assets/company-settings-permissions-certificates.png" alt="The Certificates section with Who can edit other people's certificates and Who can delete other people's certificates, each switched on for the user types from Compliance & Safety Manager down to Chief Pilot and switched off for Flight Instructor"><figcaption>The Certificates section, as it is until you change it</figcaption></figure>

| Permission | What it allows | Switched on to start with | Can be switched on for |
| --- | --- | --- | --- |
| **Who can edit other people's certificates** | Add a certificate to another person's profile and change it: its dates, the aircraft it covers, the limitations of a medical, and its files (attach, rename, enter the period of a file, delete). Use **Read the document** to fill in a certificate on another person's profile | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot | Those seven, plus Flight Instructor |
| **Who can delete other people's certificates** | Delete a certificate from another person's profile | Compliance & Safety Manager, Human Resources Manager, Financial Manager, Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot | Those seven, plus Flight Instructor |

The buttons follow these permissions. On another person's profile, a user type that is switched off sees the certificates read-only, without the buttons to add, edit or delete a certificate. Switch **Flight Instructor** on under **Who can edit other people's certificates** to let instructors keep their students' certificates up to date.

#### Your own certificates

These two permissions are about other people's certificates. Each person's own certificates follow **Allow crew to edit their certificates**, in [Settings → Flight Crew](pilots.md#documentation-compliance):

* **On** (the default): everyone adds, changes and deletes their own certificates and their files.
* **Off**: Company Administrators, Operations Managers and the user types from Compliance & Safety Manager down to Chief Pilot still keep their own certificates. Flight Instructors, Theory Knowledge Instructors, Captains, pilots, students, cabin crew, specialists and mechanics cannot add, change or delete their own certificates or their files. If you switch **Flight Instructor** on under **Who can edit other people's certificates**, Flight Instructors keep their own certificates too.

The switch applies everywhere a person can change a certificate: Flylogs on the web and in the Flylogs mobile apps.

#### Rules that always apply

* **Company Administrators and Operations Managers** always edit and delete other people's certificates.
* **Auditors** see certificates read-only. They cannot be given these permissions.
* **Viewing is not part of these permissions.** Who sees whose certificates is described in [Documents & Certificates](../../crew-management/document-and-certificates.md).
* **The Comments box** of a certificate is for the user types up to Chief Pilot, whatever these permissions say.
* **Files of a previous validity period are kept.** Nobody can delete them, whatever these permissions say: see [Files and the period they belong to](../../crew-management/document-and-certificates.md#files-and-the-period-they-belong-to).
* **Medical limitations** in a person's certificate list are shown to that person, to Flight Instructors and to the user types switched on under **Who can edit other people's certificates**.

### Billing permissions

The **Billing** section holds three permissions. Each one is set on its own, so you can let one person bill the flights and keep the packages, the statistics and the payments with another. Your company sees this section on the plans that include [billing](../../billing/introduction.md).

<figure><img src="../../.gitbook/assets/company-settings-permissions-billing.png" alt="The Billing section with Who can manage billing, Who can issue bills and Who can bill flights, each switched on for Compliance & Safety Manager, Human Resources Manager and Financial Manager, and off for Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot"><figcaption>The Billing section, as it is until you change it</figcaption></figure>

| Permission | What it allows | Switched on to start with | Can be switched on for |
| --- | --- | --- | --- |
| **Who can manage billing** | See every transaction and bill of the company, the statistics and the balances. Sell, change and delete [prepaid packages](../../billing/prepaid-packages.md), and change the bill of a package or a card payment. Open [Fuel & Excise](../../billing/fuel-and-excise.md) and set a pilot's own [aircraft prices](../../billing/billing-rates.md) | Compliance & Safety Manager, Human Resources Manager and Financial Manager | Those three, plus Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot |
| **Who can issue bills** | Add, change and delete [transactions](../../billing/billing-setup.md) typed by hand (charges and payments), and [recurring transactions](../../billing/billing-setup.md#recurring-transactions) | Compliance & Safety Manager, Human Resources Manager and Financial Manager | Those three, plus Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot |
| **Who can bill flights** | Open **Flight Billing**, bill a flight, change or delete its bill, and choose who pays a flight and at which rate on the flight form | Compliance & Safety Manager, Human Resources Manager and Financial Manager | Those three, plus Trainings Manager, Crew Scheduling, Flight Dispatcher and Chief Pilot |

The menu and the buttons follow these permissions:

* With only **Who can bill flights**, the **Billing** menu opens **Flight Billing**.
* With only **Who can issue bills**, the **Bills** page shows the recurring transactions and the **Add Transaction** button. The company's list of bills and the statistics need **Who can manage billing**.
* Anyone with one of the three permissions sees the **Billing** tab on a pilot's profile, with that pilot's balance, packages and transactions, and the buttons for what they can do there.

#### Which permission changes a bill

A bill is changed or deleted with the permission for its kind:

| The bill | Permission |
| --- | --- |
| A flight's bill | **Who can bill flights** |
| A transaction typed by hand, or posted by a recurring transaction | **Who can issue bills** |
| The purchase of a package, or a card payment made online | **Who can manage billing** |

#### Rules that always apply

* **Company Administrators and Operations Managers** always have the three billing permissions.
* **Pilots keep their own billing.** Everyone with billing enabled sees their own balance, packages and bills, and pays online when your company offers it, whatever these permissions say.
* **Rates and billing settings** stay in [Settings → Billing](billing.md), for the people who can open Company Settings.
* **A pilot's own aircraft prices** are set in the **Manager Area** of the pilot's profile, which Chief Pilots do not have.
* **Automatic billing does not change.** A flight is still billed when it is confirmed, whoever confirms it.
* **Who pays a flight** is chosen only with **Who can bill flights**. When somebody else edits the flight, the payer and the rate already chosen are kept.
