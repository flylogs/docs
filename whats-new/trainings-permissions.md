---
audience: [managers, instructors]
plan: premium
---

# New: you choose which students each instructor sees, and who manages trainings

**December 2026** · Training courses

**Settings → Permissions** has a new section, **Trainings**. You now choose, per user type, who sees every student, who sees the students of their courses, who manages enrolments, who manages attendance and who approves in trainings. A flight crew group can name its instructors.

***

### What changed

* **Five new permissions.** **Who can see all students**, **Who can see the students of their courses**, **Who can manage enrolments**, **Who can manage attendance** and **Who can approve in trainings**. Each one says what it allows and lists the user types you can switch on or off.
* **Three levels of what a person sees.** Every student; the students of the courses they teach; or their own students, that is the students they supervise and the members of the flight crew groups they instruct. The last level needs no permission.
* **Instructors of a flight crew group.** The group form has a new **Instructors** field. The instructors of a group see the training records of its members, and the group list shows their names.
* **Nothing changes until you change a switch.** To start with, every user type from Compliance & Safety Manager down to Flight Instructor sees every student, Theory Knowledge Instructors see the students of their courses, the manager user types down to Trainings Manager and the Chief Pilot manage enrolments, the manager user types down to Crew Scheduling manage attendance, and the manager user types down to Trainings Manager approve. Company Administrators and Operations Managers always have the five permissions, and Auditors always see every student.

<figure><img src="../.gitbook/assets/company-settings-permissions-trainings.png" alt="The Trainings section of Settings → Permissions with its five permissions, each with a switch per user type"><figcaption><p>The Trainings section of Settings → Permissions.</p></figcaption></figure>

### Limit instructors to their own students

A school that wants each instructor to see only their own students switches **Flight Instructor** off under **Who can see all students**. From then on a Flight Instructor sees:

* the students they supervise, as the supervisor on the student's profile or the tutor of an enrolment,
* the members of the flight crew groups they are an instructor of,
* and their own training record.

To also give them the students of the courses they teach, switch **Flight Instructor** on under **Who can see the students of their courses**.

<figure><img src="../.gitbook/assets/company-settings-permissions-trainings-instructor-off.png" alt="The Trainings section with Flight Instructor switched off under Who can see all students"><figcaption><p>Flight Instructor switched off under Who can see all students.</p></figcaption></figure>

To name the instructors of a group, open **Flight Crew → Flight Crew Groups**, open the group and tick them under **Instructors**. If you do not see every student, you cannot add yourself as the tutor of an enrolment, as an instructor of a flight crew group, or as the teacher of a subject. Ask someone who sees every student to name you. You can name yourself as the teacher of a class only if you teach its subject. A Theory Knowledge Instructor can also do this for a course they teach. Naming a colleague is unchanged.

<figure><img src="../.gitbook/assets/flight-crew-group-form-instructors.png" alt="The Edit Group window with four members ticked under Flight Crew In Group and one instructor ticked under Instructors"><figcaption><p>The Instructors field of a flight crew group.</p></figcaption></figure>

This choice is about training records: the **Trainings → Students** list, a student's training record and report, the course audit, the certificates register, exam attempts and exam sittings, the mission authorisations, the class evaluations and class exam results, and the attendance totals per student in the classes export. The Flight Crew list, pilot profiles, flights and the list of courses stay as they are. On a colleague's profile, the **Trainings** box is shown to the people who can see that person's training records.

### Training records follow the same rule everywhere

What a person sees of other students follows one rule on every page and in the API. With the starting settings:

* **Theory Knowledge Instructors** see the students they supervise and the members of the flight crew groups they instruct, in addition to the students of the courses they teach. Their course list shows the courses of those students too.
* **Auditors**, who always see every student, also open each student's full training report and progress summary, download issued certificates and open the certificates register. They stay read-only.
* **Staff down to Flight Instructor** keep the full list of courses, whatever they see of the students.
* **Other students' records are shown to the people who see those students.** The list of a colleague's trainings, the recovery exams of a student, the list of mission authorisations, the course audit, the subject and class reports and the statistics of a student list only the students a person can see. For Theory Knowledge Instructors, Captains, Pilots, Student Pilots and Mechanics that is their own students, or their own record.
* **The classes export lists the students you see.** The attendance totals per student in the export of **Trainings → Sessions** cover the students a person can see, plus the students of the classes they teach. Every class is still listed.
* **Exam attempts and exam sittings follow the same rule for staff.** A student's exam attempts, and the registrations, candidates, results and audit of exam sittings, cover the students a staff member can see. The teacher of a subject or of a class keeps the attempts of their own students.
* **The printable mission authorisation is for the people it concerns**: the student, the person who signed it, the crew of its flight, and the people who can see the student.
* **Only instructors and staff have students of their own.** A Captain, Pilot or Student Pilot who is named as a supervisor sees their own training record.
* **Teachers keep their classes.** The teacher of a class, or of its subject, reads and saves the evaluation of the students who attend that class and records their class exam results, whatever they see elsewhere.
* **Class evaluations and class exam results are recorded by the teacher or by someone who sees the student.** Recording, correcting or deleting a class exam result and saving a class evaluation are for the teacher of the class or of its subject, and for the people who can see the student. Nobody records their own, unless they teach the class. When a student's record is not available to you, the evaluation window says so, and the class report PDF lists that student under **Evaluations not included**.
* **Managing enrolments follows the permission everywhere.** Editing an enrolment and changing its status need **Who can manage enrolments**, also through the API. Accounts without these buttons in the app, such as Crew Scheduling, Flight Dispatcher and Flight Instructor, cannot do them through the API either.
* **Managing attendance follows the permission, and so does the Trainings menu.** Crew Scheduling, which manages attendance to start with, also reopens a signed class and opens **Trainings → Pending signatures**. A Flight Instructor or a Theory Knowledge Instructor whom you switch on under **Who can manage attendance** finds **Sessions** and **Pending signatures** in the Trainings menu.
* **Comparing course revisions follows Who can approve in trainings**, like starting, publishing and discarding a revision.

Company Administrators and Operations Managers can open Company Settings and change permissions. The **Trainings** section is shown on the Premium and Unlimited plans. Flight crew groups are available on every plan.

***

See [Settings → Permissions](../company-management/company-settings/permissions.md#trainings-permissions) for each permission and the rules that always apply, [Flight crew groups](../crew-management/flight-crew-groups.md#instructors-of-a-group) for the instructors of a group, and [Flight Instructor & Chief Pilot](../crew-management/flight-instructor-and-chief-pilot.md#what-an-instructor-sees-of-students) for what an instructor sees. Integrations will find the new answers in the [Trainings API](../API/trainings.md#company-permissions-and-student-scope) and the [Pilot Groups API](../API/pilot-groups.md#instructors-of-a-group).
