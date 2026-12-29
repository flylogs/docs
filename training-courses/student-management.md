---
description: Learn how to add and manage students
audience: [managers, instructors]
plan: premium
---

# Student management

Flylogs training allows any existing user in your company to be enrolled as a student. This means that any staff member, technical personnel, client, or student can be enrolled in a training program of your choice.

To get started, go to the "**Trainings**" menu tab and click on "**STUDENTS**." On this page, you'll see the students currently enrolled in the selected training. You can choose any of your trainings, and the list will update to display all existing students and their progress.

**Who can see this page:** company managers (Administrator, Operations, Compliance & Safety, HR, Financial and Trainings Manager), Chief Pilots, Flight Instructors, [Theory Knowledge Instructors](../company-management/account-types.md#theory-knowledge-instructors) and external auditors.

**Which students each of them sees** is your company's choice, in [Settings → Permissions](../company-management/company-settings/permissions.md#trainings-permissions):

* With the starting settings, the user types from Compliance & Safety Manager down to Flight Instructor see **every student**. Company Administrators, Operations Managers and external auditors always do.
* Theory Knowledge Instructors see **the students of the courses they teach**, and the students they supervise or instruct in a flight crew group. The line under the page title reads *Students of the courses you teach (read only)*, and their course list shows the courses they teach and the courses of their own students.
* A user type that your company switches off under **Who can see all students** sees **its own students**: the students each person supervises and the members of the [flight crew groups](../crew-management/flight-crew-groups.md#instructors-of-a-group) they are an instructor of. The line under the page title reads *Your students*. The course list stays complete, and each course lists only those students.

[Which students a person sees](../company-management/company-settings/permissions.md#which-students-a-person-sees) explains the three levels with examples.

**Who can enrol students and manage enrolments:** the user types switched on under **Who can manage enrolments** in Settings → Permissions. To start with these are the managers and the Chief Pilot. Everyone else, such as Flight Instructors and auditors, gets a **read-only** view: they open the record of the students they can see but cannot enroll, edit, complete or reset an enrollment.

#### Enrolling new students

First, you'll need to add your students to one of your courses. To do this, click on the blue button labeled "Enroll students" in the top right corner. A small pop-up window will appear. In this window, you can choose students individually, or you can enroll an entire pilot group at once. We recommend creating pilot groups for each academic year and adding them in batches. This will make management easier, especially when you have multiple classes to oversee in the future.

Select the training in which you want to enroll the user(s). Additionally, you have the option to choose a tutor for the newly enrolled users or set a finish-by date if desired. The tutor is the supervisor of that enrollment: the student becomes one of the tutor's own students, so the tutor sees the student's training record. You can choose yourself as tutor only when your user type sees every student. Otherwise choose another tutor, or ask someone who sees every student to name you. The same applies to the **Assigned tutor** field of a student's record.

If your user type does not see every student, you can enroll only the students you can see: the students you supervise and the members of the flight crew groups you instruct. A pilot group can be enrolled when you can see every one of its members.

Anyone who is already on the course is left alone: if a selected pilot group includes students who are training on that course right now, they keep the enrollment they have and the pop-up tells you how many were skipped. A student who appears in two selected groups is enrolled once, not twice. Students whose previous enrollment on the course is **closed** — completed, stopped, failed or expelled — are treated as re-takes and do get a new enrollment, with the old record kept alongside it, so take care when you re-add a group whose members have already finished the course.

<figure><img src="../.gitbook/assets/trainingsEnrollUsers.png" alt=""><figcaption><p>Enroll new students pop up window.</p></figcaption></figure>

#### Letting the students know

Every student you enroll in an **active** training gets a message in the app, with a button that opens the course, and a push notification on the Flylogs mobile app. The message is written in the student's own app language. No message is sent when the training is inactive.

To make sure nobody misses it, tick **Notify students immediately** at the bottom of the pop-up, next to the buttons, before you click **Enroll**. The message is then sent as **urgent**, so each student also receives it by email at their confirmed email address. Students who have turned off message or email alerts in their profile are still enrolled, but are not emailed. The box is greyed out while an inactive training is selected.

<figure><img src="../.gitbook/assets/trainingsEnrollNotifyUrgent.png" alt="The bottom of the Enroll students pop-up, with the Notify students immediately box ticked next to the Close and Enroll buttons"><figcaption><p><em>Notify students immediately</em> also emails the enrollment message.</p></figcaption></figure>

#### Choosing the course revision

When a course has more than one course revision, the pop-up shows a **Course revision** field under the training. It is set to the current course revision; pick an earlier one when a student must train on the previous syllabus — a warning reminds you that it is not the current one. Draft course revisions are never offered. See [Course revisions](edit-a-training.md#course-revisions-minor-and-major-changes).

#### Recording previous experience

{% embed url="https://youtu.be/Dr6D-ArjdsE" %}

Students often start a course with experience already: a PPL holder beginning ATPL training, or a student coming from the same course at another school. When you enroll **one individual student** (not a pilot group), tick "**Record previous experience**" and click "**Next**" to enter it:

* **Flight hours per flight type** — one field for each flight type the course's missions use, next to the hours the course plans for it.
* **Ground school** — per subject, the hours already done and/or "**completed**", which marks every lesson and exam of the subject as done.
* **Flight missions already done** — tick the missions the student does not need to fly again. A ticked mission counts as completed but adds no hours: enter the hours in the flight type fields, so they are never counted twice.
* **Reason** — required as soon as anything is credited, for example "PPL holder, 120 h logged; ground school completed at another ATO".

Times can be typed as `1:20` or `1.5` and are stored to the minute exactly as typed — `1:20` stays 1 hour 20 minutes.

If the course sets **credit limits**, the form shows the student's logged PIC time and the limits next to the hours, warns while you type, and the save is refused when a limit is broken. See [Limits on previous-experience credit](course-pathways.md#limits-on-previous-experience-credit).

The reason and a summary of what was credited are shown in a highlighted box at the top of the student's training progress page, so anyone opening the record sees it at first glance. Credited hours appear as their own band in the "Flight hours by type" chart and next to each ground subject; credited missions are marked "**Credited**". Credited items count towards progress and course completion like any other.

To add or correct it later, use "**Previous experience**" in the student management panel, or "**Edit**" on the highlighted box. Saving replaces what was recorded before; a lesson the student has worked on since is never removed.

**Who can do this:** staff up to and including Trainings Manager (`user_group_id <= 135`), while the enrollment is in progress.
#### Students report page

Once you've enrolled at least one student, the current page will show a report detailing the progress of students enrolled in the selected training. This report, similar to the one in the screenshot below, provides essential information for tracking student progress. It includes details such as progress in theory learning lessons, flight training mission progress, attendance records, and the date of the last flight, if applicable.

<figure><img src="../.gitbook/assets/trainingsUsersEnrolled.png" alt=""><figcaption><p>Students report page</p></figcaption></figure>

**Who can see this:** everyone who can open the Students page, for the students they can see (see **Who can see this page** above). A student's training record can also be opened from the pilot profile: open the student and click the course in the **Trainings** box. A viewer who cannot see the student's training records does not get the Trainings box on that profile. That record is the same progress page described below, read-only for everyone who does not manage enrollments.
#### Student training progress page

You'll find a comprehensive training progress report page for each of your students. This page, as shown in the screenshot below, details progress and attendance in ground school lessons, exams, and flight missions. Additionally, it offers basic analytics to help you understand the strengths and weaknesses of each student.

Clicking on any of your students will open the complete progress report for that student in the selected training. Keep in mind that if a student is enrolled in more than one training, they will have a separate training report page for each training they are enrolled in.

These training reports for the student can also be accessed from the pilot profile page in the Trainings box.

#### How progress is calculated

* **Ground school subject** — mandatory lessons completed plus mandatory exams passed, out of all mandatory lessons and exams of the subject.
* **Subject with no mandatory lessons or exams** — measured in hours instead: the hours logged plus the hours [credited as previous experience](#recording-previous-experience), out of the hours the course plans for the subject, up to 100%. The subject shows the hours, for example `04:00 / 08:00`, instead of a lesson count, and the Students list shows "**By hours**". A subject with no planned hours in the course has nothing to measure and is left out.
* **Completion rate** (the ring at the top of the page) — every mandatory lesson, every mandatory exam, every subject measured in hours and every flight mission counts as one item. A flight mission counts once it is completed, flown or credited.

<figure><img src="../.gitbook/assets/trainingsSubjectProgressByHours.png" alt="Ground school subjects measured in hours, with credited hours"><figcaption><p>Subjects without lessons are measured in hours, including credited hours</p></figcaption></figure>

<figure><img src="../.gitbook/assets/trainingsUserDetail.png" alt=""><figcaption></figcaption></figure>
<figure><img src="../.gitbook/assets/trainingsUserFlightsDetail.png" alt=""><figcaption></figcaption></figure>
#### Attendance breakdown

For onsite trainings, the attendance ring on the student's progress page breaks missed sessions down further, so a low attendance rate isn't a mystery:

* **Missed** — the sessions the student did not attend without a justification. Only these lower the attendance rate.
* **Justified** — sessions missed with an approved absence justification. They are left out of the attendance rate (attended ÷ attended + missed), so they don't lower it, but they never count as attended: the lesson stays uncompleted and the course progress doesn't move.
* **Not justified** — how many are still a plain, unresolved absence.
* **Credited after class** — how many were later marked **Attended (post-class)**, i.e. the student made up the class afterwards. When some of those were recovered by attending another sitting of the same lesson (see [Recovering a class in another sitting](missed-classes-and-class-work.md#recovering-a-class-in-another-sitting)), that number is shown alongside.

The same split carries through to the training report and its PDF. See [Missed classes and class work](missed-classes-and-class-work.md) for how a student gets from "Absent" to one of these outcomes.

<figure><img src="../.gitbook/assets/trainingsAttendanceBreakdown.png" alt=""><figcaption><p>Missed sessions split into justified, not justified and credited after class.</p></figcaption></figure>

#### Homework

For onsite trainings, the student's progress page gets a **Homework** tab as soon as a class has requested class work from them. It shows:

* **Requested**, **Submitted** and **Graded** counts, and the **average score** out of 10. The average only counts graded work with a score: ungraded work is not treated as a zero.
* One row per class: the date (click it to open the class), the lesson, the teacher's brief, the deadline, and whether the file came in **On time**, **Late** or **Not submitted**.
* The teacher's score and comment, with who graded it and when, or **Not graded yet**.

<figure><img src="../.gitbook/assets/trainingsHomeworkRecord.png" alt=""><figcaption><p>The Homework tab on the student's progress page.</p></figcaption></figure>

The same list is printed in the training report and its PDF, in a **Homework** section after Ground School.

<figure><img src="../.gitbook/assets/trainingsReportHomework.png" alt=""><figcaption><p>Homework in the training report.</p></figcaption></figure>

**Who can see this:** the same people who can open the student's training record and report (training managers, operations managers and above, auditors, and instructors read-only). See [Grading class work](missed-classes-and-class-work.md#grading-class-work) for how teachers grade it.

#### Students invited but not enrolled

Someone can be invited to an individual class without being enrolled in the training itself — useful for a one-off visitor or a student you haven't formally enrolled yet. They can open the class page, but no attendance or evaluation can ever be recorded for them: on the class register they show up read-only with a **Not enrolled** label, and they're left out of the attendance ratio, the missed-class email and the class work notification.

They also won't appear on this training's student report or progress pages, since there's no enrollment to report on. To record their attendance and results, enrol them in the training — from that point on they're treated like any other student.

<!-- SCREENSHOT TODO — add trainingsNotEnrolledInvitee.png to .gitbook/assets/, then uncomment:

<figure><img src="../.gitbook/assets/trainingsNotEnrolledInvitee.png" alt=""><figcaption><p>A "Not enrolled" invitee on a class register, shown read-only.</p></figcaption></figure>

-->
#### Marking a training as completed, and the completion date

A course can complete itself. Tick "**Auto-finish training**" on the training's **Settings** page, in the **Student evaluation** card, and as soon as the student's last lesson, exam and flight mission is done the enrollment is marked completed and the certificate becomes available. With the option off, enrollments stay in progress until someone marks them completed.

<figure><img src="../.gitbook/assets/training-settings-auto-finish.png" alt="Student evaluation card on the training Settings page with the Auto-finish training option ticked"><figcaption><p>The <strong>Auto-finish training</strong> option, in the Student evaluation card of the training's Settings page.</p></figcaption></figure>

Automatic completion only happens while the course is open: on or after its start date and on or before its end date, when the course has those dates set under [Training availability](edit-a-training.md#training-availability-and-validity). A student who finishes the last activity outside that window stays **In progress** until someone marks the enrollment completed.

When you need to close one by hand — the option is off, the student finished outside the course's availability dates, the course was finished on paper, or the student finished before you set the course up in Flylogs — open their training progress page, click "**Manage enrollment**" and choose "**Mark as completed**".

On a course with [stage checks](stage-checks.md) switched on, every stage check must be passed and the student's **graduation approved** before the course completes, whether automatically or with **Mark as completed**. Until then **Mark as completed** is refused, and trying it places the student in the approval queue. See [Course Approvals](course-approvals.md#graduating-a-student). Likewise, a course with **Block completion until these are met** ticked on its [experience requirements](course-pathways.md#1-set-the-courses-experience-requirements) cannot be completed while one of them is missing.

Flylogs then asks you for the **completion date**, prefilled with the date the records say the student actually finished: the latest of their last completed lesson, last passed exam and last completed flight mission. Change it if the real date was different.

That date matters, because it is the date printed on the certificate and the date its expiry is counted from. A student who finished on a Thursday but is only marked completed two weeks later still gets a certificate dated that Thursday, valid for the full period from then — not one dated the day you pressed the button.

The date cannot be in the future, and cannot be earlier than the day the student was enrolled. Where nothing has been recorded for the student yet, the field simply defaults to today.

The student record shows the same date in its header: **Training completed on …** is the completion date of the enrollment (or, once a certificate exists, the date the certificate prints), never the date the record was last edited.

**Who can do this:** the user types switched on under **Who can manage enrolments** in [Settings → Permissions](../company-management/company-settings/permissions.md#trainings-permissions), for the students they can see. To start with these are the managers and the Chief Pilot. Instructors, students and external auditors cannot mark an enrollment as completed or change its completion date.

#### The course completion certificate

Once an enrollment is completed, the certificate can be downloaded from the student's training progress page (managers), from the Students overview, and by the student themselves from their training page — unless **Show certificate to students** is switched off on the training, or the certificate has not been [issued](#issuing-the-certificate) yet or has been [withdrawn](#withdrawing-a-certificate). It is the training organisation's document, printed in the **company language**:

* **Organisation** — legal name, address, approval type and reference from **Company Settings → Trainings → Training organisation**.
* **Student** — full name, date of birth (from the pilot profile) and licence. The licence line is the **name of the student's valid licence document** under *My Certificates* (type "Licence", not expired) — record the licence number there, e.g. `PPL(A) SI.FCL.12345`. Students with no licence get no licence line. Passport number, address and phone are never printed.
* **Course** — name (a long one is printed smaller, and above about 140 characters it is shortened), regulatory basis, **theoretical training hours** (the theory this student received: each lesson attended or completed, once, at the length of the class as given) and **flight training hours** (the flight time credited to the student on the course's missions), the course's own [certificate fields](edit-a-training.md#certificate-fields-and-hours-lines) in the order set, the course start date (the enrolment date) and the completion date. Each course can rename either hours line or hide it.
* **Issue** — the certificate number, the date of issue and the signature, name and position of the training manager (see [Edit a training](edit-a-training.md#certificate-signer-and-regulatory-basis)).

* **Credited training (second page)** — when the student's record has credit (moved from another course, [credited from a completed course](course-pathways.md#2-credit-a-student-from-a-closed-course) or [previous experience](#recording-previous-experience)), the certificate has an extra page, **Credited training**. It lists the earlier courses (with revision, school, dates and how they were credited), the recorded reason and pre-entry assessment, the flight hours for flight instruction, dual, supervised solo, solo cross-country and FSTD split into *this course* and *credited*, the qualifying cross-country flight, the theory and exams credited, and the result of the course's [experience requirements](course-pathways.md#1-set-the-courses-experience-requirements) line by line. Certificates without credit have no second page. Like the rest of the certificate it is stored when the certificate is issued, so certificates issued earlier do not gain the page.

**Issued on completion.** Unless your company has switched off **Issue the certificate automatically on completion** in [Company Settings → Trainings](../company-management/company-settings/trainings.md#certificates), when a training with **Show certificate to students** switched on is completed, whether automatically or with **Mark as completed**, Flylogs issues its certificate straight away (number reserved, date stamped, fields stored) so the student can download it at once. The student's completion email then has a **Download your certificate (PDF)** link that opens their training page and starts the download. The course's [certificate fields](edit-a-training.md#certificate-fields-and-hours-lines) print their default values. A course with a required field that has no default is not issued automatically: its certificates wait for a manager to issue them, so the field is never printed empty. On trainings with the option off, a manager issues the certificate from the student record (see [Issuing the certificate](#issuing-the-certificate)). A certificate that already exists, including a withdrawn one, is left as it is: a withdrawn certificate is replaced by hand from the student record (see [Replacing a withdrawn certificate](#replacing-a-withdrawn-certificate)). Trainings completed before this change are not issued retroactively.

**Numbering.** A certificate is *issued* once. At that moment Flylogs takes the next number from the company counter, stamps the date of issue and stores a copy of every printed field. Every later download — by the student, a manager, or from the certificates list — gives that same certificate, as a PDF kept in Flylogs. Editing the company details or the course afterwards does not alter a certificate already issued. That is deliberate: a certificate records what was certified on the day.

#### Issuing the certificate

Because a certificate is frozen the moment it is issued, Flylogs never issues one on a single click. On a completed enrollment without a certificate, or whose certificate was withdrawn, the green button at the top of the student record reads **Issue certificate**.

<figure><img src="../.gitbook/assets/trainingsCertificateIssueButton.png" alt="The top of a completed student record with the green Issue certificate button and the Training completed on date"><figcaption><p>On a completed enrollment the green button opens the issue step. Once issued, it downloads the certificate.</p></figcaption></figure>

It opens one window with everything to check before the certificate counts:

* **Completed** — the completion date, prefilled with the enrollment's. Correct it here if it is wrong: the date is saved on the enrollment too, so the student record, the certificate and its expiry all state the same day.
* The course's **[certificate fields](edit-a-training.md#certificate-fields-and-hours-lines)**, prefilled with their defaults, for you to complete or change for this student. Required ones are marked with `*`.
* A **preview** of the exact document — signer and position, date of birth, licence, hours, fields, regulatory basis and the whole organisation block — updated a moment after you type. It is watermarked *PREVIEW — NOT ISSUED* and prints no date of issue. **The preview takes no number from your sequence**: it shows the shape of your number with X's in place of the digits, for example `EA-CC-2026-XXXX`. *Download preview* saves the watermarked PDF.

<figure><img src="../.gitbook/assets/trainingsCertificateIssueStep.png" alt="The Issue the certificate window with the completion date, three certificate fields and a watermarked preview of the certificate"><figcaption><p>Date, fields and the watermarked preview in one window. Nothing is issued until you press Issue certificate.</p></figcaption></figure>

Press "**Issue certificate**" when the document is right. It stays disabled, with the missing fields listed next to it, while a required field is empty. Issuing takes the next number from your sequence, stamps the date of issue, stores every printed field and downloads the certificate.

The same window opens from "**Manage enrollment**" → "**Fields, preview and issue**", and from the certificate icon on the **Students** list when the student has no certificate yet.

<figure><img src="../.gitbook/assets/trainingsCertificateManageIssue.png" alt="The Manage student enrollment window with Issue the certificate as its first action"><figcaption><p><em>Manage enrollment</em> leads to the same issue step.</p></figcaption></figure>

The student never sees the preview: nothing exists for them until the certificate is issued.

<figure><img src="../.gitbook/assets/trainingsCertificateFieldsPdf.png" alt="An issued certificate with the classroom instruction and flight training hours, three certificate fields and the completion date in the course block"><figcaption><p>The issued certificate: the renamed theory line, the flight line and the course's certificate fields, in the order set.</p></figcaption></figure>

> **Courses that issue on their own are unaffected.** With **Show certificate to students** on and automatic issue left on in Company Settings, the certificate is issued as soon as the course is completed (see *Issued on completion* above). On a distance course, a student who completes the whole syllabus without anyone in the office involved still downloads a normal certificate. In both cases the fields print their defaults.

**Who can do this:** company managers. Instructors and other staff see the green button only once the certificate has been issued, and then it simply downloads it.

#### The certificates register

**Trainings → Certificates** lists every certificate the organisation has: number, student, course, date of issue, who issued it and its **status**. Search by number or student, filter by course or by status.

<figure><img src="../.gitbook/assets/trainingsCertificatesRegister.png" alt="The certificates register showing four certificates with Modified, Preview, Revoked and Live statuses"><figcaption><p>The register, with each certificate's status and the date and account behind a change.</p></figcaption></figure>

| Status | What it means |
|--------|---------------|
| **Preview** | Only on certificates previewed before November 2026, when a preview reserved a number. Not issued: no date of issue, no student download. **Issue certificate** in the student record opens the issue step and keeps that number. |
| **Live** | Issued and untouched. |
| **Modified** | Issued, then a printed field was corrected. **It behaves exactly like Live** — students download it as they always did. The label is information for your staff, not a restriction. |
| **Revoked** | Withdrawn. The student loses the download; your staff keep it, printed as revoked. The record becomes read-only. |

Every row can be downloaded again or opened as a training report. A withdrawn certificate that has been replaced shows **Replaced by** and the new number under its own, and the replacement shows **Replaces** and the old one, so the register always links the two (see [Replacing a withdrawn certificate](#replacing-a-withdrawn-certificate)).

#### Correcting an issued certificate

A wrong signatory, a blank position, a date typed wrong: from the register, press the pencil on the row and correct the fields the document prints. Withdrawn certificates show an eye instead of a pencil — they can be read but not changed.

<figure><img src="../.gitbook/assets/trainingsCertificateEdit.png" alt="The certificate edit window with student, course, signer, organisation and language sections"><figcaption><p>Everything the certificate prints can be corrected — except what identifies it.</p></figcaption></figure>

You can change the student's name, date of birth and licence; the course name, regulatory basis, the theoretical and flight training hours (in your duration format), the label of each hours line and whether it is hidden, and the start, completion and validity dates; the values of the course's **certificate fields** printed on this certificate; the signer's name and position; the whole organisation block; and the **certificate language**. The labels of the certificate fields stay as they were when the certificate was issued.

<figure><img src="../.gitbook/assets/trainingsCertificateEditFields.png" alt="The course and certificate fields sections of the certificate edit window"><figcaption><p>Hours, line labels and the certificate fields can be corrected after issue; the certificate is then marked Modified.</p></figcaption></figure>

**The number, the sequence and the date of issue cannot be changed.** They identify the document, and a certificate already handed to a student, an authority or an employer has to keep them.

Saving marks the certificate **Modified** and records the date and the account that did it. Nothing changes for the student: they download the corrected certificate the same way, under the same number.

#### Withdrawing a certificate

When a certificate should never have been issued, press the pencil and choose "**Withdraw certificate**". Flylogs asks for a reason and records it with the date and your account.

Withdrawing **never deletes anything** — the record and the frozen copy of the document survive, because the register has to keep showing that the number existed and was withdrawn. What changes:

* The **student loses the download** entirely; the button disappears from their training page.
* **Your staff keep it**, printed with a large red REVOKED across the page, a line through the document and the withdrawal date at the foot. The filename says so too.
* The **verification page states it**, so the certificate no longer verifies as genuine.

<figure><img src="../.gitbook/assets/trainingsCertificateRevokedPdf.png" alt="A certificate printed with a red REVOKED watermark struck through the page"><figcaption><p>A withdrawn certificate as a manager downloads it. The student cannot download it at all.</p></figcaption></figure>

A **preview cannot be withdrawn** — it was never issued, so there is nothing to withdraw.

**A withdrawn certificate can no longer be edited.** Opening it from the register shows the record read-only, with the withdrawal date and the reason, so you can still read exactly what the document said. To certify the student again, issue a replacement from their enrollment, as described in the next section.

<figure><img src="../.gitbook/assets/trainingsCertificateRevokedReadOnly.png" alt="A withdrawn certificate opened from the register, read-only, with the withdrawal reason"><figcaption><p>A withdrawn certificate opens read-only — the record stays readable, but nothing in it can change.</p></figcaption></figure>

#### Replacing a withdrawn certificate

Once a certificate is withdrawn, the student record offers its replacement. There is no need to undo the completion: the enrollment stays completed.

1. Open the student record. On a completed enrollment whose certificate is withdrawn, the header shows the green **Issue certificate** button next to the red **Revoked certificate** download, and the header's **Training completed on** shows the enrollment's own completion date, no longer the withdrawn certificate's.

<figure><img src="../.gitbook/assets/trainingsCertificateReissueButton.png" alt="Student record header with the Issue certificate button next to the Revoked certificate download"><figcaption><p>A withdrawn certificate: Issue certificate is back in the header.</p></figcaption></figure>

The same step is also in **Manage enrollment**, as **Issue a replacement certificate**, with the number it replaces.

<figure><img src="../.gitbook/assets/trainingsCertificateReissueManage.png" alt="Manage student enrollment window with Issue a replacement certificate as the first action"><figcaption><p>Manage enrollment names the withdrawn certificate the replacement will supersede.</p></figcaption></figure>

2. Either button opens the same issue step as a first certificate (see [Issuing the certificate](#issuing-the-certificate)): the completion date, the course's certificate fields and a watermarked preview. A note at the top names the certificate being replaced and its withdrawal date. Correct whatever was wrong, check the preview, and press **Issue certificate**.

<figure><img src="../.gitbook/assets/trainingsCertificateReissueStep.png" alt="The Issue the certificate window with a note saying which withdrawn certificate it replaces, and the preview"><figcaption><p>The issue step for a replacement. The preview already prints the line naming the withdrawn certificate.</p></figcaption></figure>

The replacement:

* takes the **next number from your sequence**; the withdrawn number is never reused;
* prints **Replaces certificate No. …** above its own number;
* is what the student downloads from then on, like any live certificate.

<figure><img src="../.gitbook/assets/trainingsCertificateReplacementPdf.png" alt="Foot of a replacement certificate reading Replaces certificate No. 2026-0003 above Certificate No. 2026-0004"><figcaption><p>The replacement names the certificate it supersedes.</p></figcaption></figure>

The withdrawn certificate is not changed: it keeps its number, its content, the withdrawal date and reason. In **Trainings → Certificates** the two rows point at each other.

<figure><img src="../.gitbook/assets/trainingsCertificateReissueRegister.png" alt="The certificates register with a live certificate marked Replaces 2026-0003 and the revoked one marked Replaced by 2026-0004"><figcaption><p>The register links a replacement and the certificate it replaces, both ways.</p></figcaption></figure>

A certificate can only be replaced once it is withdrawn: an enrollment has at most one certificate in force. If a replacement turns out to be wrong too, correct it with the pencil, or withdraw it and replace it again.

**Who can do this:** issuing, correcting, withdrawing and replacing are restricted to **company managers**. The register itself stays readable by instructors (`Flight Instructor` and above), who can search it and download, but see no pencil and no *Issue* button.

#### The QR code, verification and privacy

The QR code on the certificate opens the student's training report page. Anyone scanning it **without logging in** sees only what is needed to check the document is genuine: the student's name with all but the first letter of each word masked (`O******** K********`), the course, the organisation, whether the course is completed and on which date, the certificate number — and the certificate's **status**, valid or withdrawn with the date it was withdrawn.

<figure><img src="../.gitbook/assets/trainingsCertificateVerifyRevoked.png" alt="The public verification page showing a withdrawn certificate in red"><figcaption><p>Scanning a withdrawn certificate says so, in plain words, without a login.</p></figcaption></figure>

A certificate that is still in a **Preview** state shows no number here at all: it has not been issued, so there is nothing to confirm.

The QR code identifies the enrollment, not one certificate, so a withdrawn paper copy still leads to this page after its replacement has been issued. The page then shows the replacement as the valid certificate and lists every withdrawn number for the course with its withdrawal date, so an old copy cannot pass for the current one.

<figure><img src="../.gitbook/assets/trainingsCertificateVerifyReplaced.png" alt="The public verification page showing the valid replacement and the withdrawn certificate number below it"><figcaption><p>After a replacement: the valid certificate, and the withdrawn number that is no longer valid.</p></figcaption></figure>

The full training report — attendance, exams, flights and the personal details — is shown only to the student, their supervisor, and managers or instructors of the same company, after logging in.

The full report opens with the same certificate block: the number, the date of issue, whether it is valid or withdrawn, and any withdrawn numbers it replaced.

<figure><img src="../.gitbook/assets/trainingsCertificateReportReplaced.png" alt="Certificate block at the top of the full training report: number, issue date, Valid, and the withdrawn certificate it replaced"><figcaption><p>Logged in as the school's staff, the student or their supervisor, the report shows the certificate status too.</p></figcaption></figure>

#### Enrollment status: stopping, failing or expelling a student

This is how an enrollment moves between its statuses, from the day the student is enrolled:

```mermaid
stateDiagram-v2
    direction LR
    state "In progress" as Active
    state "Completed" as Completed
    state "Stopped<br/>Not passed<br/>Expelled" as Closed
    state "Moved" as Moved
    [*] --> Active : Enrolled
    Active --> Completed : Last lesson exam and mission done<br/>or Mark as completed
    Active --> Closed : Stop training
    Active --> Moved : Move to another course
    Completed --> Active : Undo completed<br/>or Reopen enrollment
    Closed --> Active : Reopen enrollment
```

Not every enrollment ends with a pass. When a student quits, is removed from the course, or does not pass, you can **close the enrollment without deleting any of their work** — every lesson, exam attempt and flight mission stays on record.

Open the student's training progress page, click "**Manage enrollment**" and choose "**Stop training**". Pick what happened and optionally write a reason:

| Status | Use it when |
|--------|-------------|
| **Stopped** | The student quit or abandoned the course. |
| **Not passed** | The student did not pass the training. |
| **Expelled** | Your school removed the student from the training. |

<figure><img src="../.gitbook/assets/trainingsStopStudent.png" alt=""><figcaption><p>Choosing why an enrollment is being closed, with an optional reason for the student.</p></figcaption></figure>
The student is notified in the app **and by email**, with the reason you typed included in the message. The same applies when you mark a training as completed or reopen an enrollment. Students who have turned alerts off, or whose email address is not confirmed, only get the in-app message.

Once an enrollment is closed:

- The student can no longer complete lessons or start exams in that training — their record becomes read-only.
- They stop appearing in the default student list, in their own list of trainings in progress, and in the pending trainings on their pilot profile. Use the status filter at the top of the students list to see them again.
- The enrollment no longer auto-completes, and no certificate is issued.
- You can enroll the same student in that training again — a fresh enrollment is created and the old one is kept for the record.

To resume a stopped student, use "**Reopen enrollment**" — either the button in the header of their training progress page, or the first option inside "**Manage enrollment**" (while an enrollment is closed, "Mark as completed" and "Stop training" are hidden there, since neither applies). Reopening puts the enrollment back in progress, notifies the student, and leaves every lesson, exam and mission exactly as it was.

Stopping, failing, expelling and reopening all appear in the student's **Activity** timeline as separate entries — each with the date, the reason given and the name of whoever made the change — so the full history is on the record, not just the latest state. The same trail covers the enrollment being created (who enrolled the student), a training completed automatically by the system, and a progress reset that reopened a closed enrollment. Removing a student deletes their enrollment and its history along with it, which is why stopping is the option to use when the record must be kept. That timeline is now also visible to the student on their own training page.

In **Trainings → Audit → Analytics** you get a Stopped card, a pie chart splitting the stopped students by outcome (stopped / not passed / expelled), and a "Recently stopped" list — most recent first, showing each student, their outcome, the reason given and the date, and linking through to their progress page.

> Stopping is not the same as "**Remove student**". Removing (unrolling) deletes the enrollment together with all of the student's lessons, exams and flight missions, and cannot be undone. Stopping keeps everything.

**Who can do this:** the same people who can mark a training as completed or reset it: the user types switched on under **Who can manage enrolments** in [Settings → Permissions](../company-management/company-settings/permissions.md#trainings-permissions), for the students they can see. To start with these are the managers and the Chief Pilot. Instructors, students and external auditors cannot change an enrollment's status. **Remove student** is for user types up to and including Trainings Manager.

#### Moving a student to another course

A student in progress can move to another course or to a new course revision, keeping every piece of progress that also exists in the new course. Open the student's training progress page and click "**Move to another course**" in the student management panel. The current enrollment closes with the status **Moved** and is frozen, and a new enrollment opens in the new course.

A record that is already closed (completed, stopped or not passed) is not moved but **credited**: the panel shows **Credit into another course**, and the closed record stays exactly as it is.

[Course migrations](course-migrations.md) covers the whole wizard, moving a group to a new course revision, crediting a closed record, and what carries over.

**Who can do this:** staff up to and including Trainings Manager (`user_group_id <= 135`).
