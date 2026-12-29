---
description: Training organisation, certificates, course defaults, exams, attendance, notifications and booking rules for the whole school
audience: [managers]
plan: premium
---

# Trainings

The Trainings tab holds your school's training policy: the training organisation printed on certificates, how certificates are issued, the defaults every course follows, exams, attendance, the messages students and managers get, and what a student may book.

{% hint style="info" %}
This tab requires a **Premium** or **Unlimited** plan, like the trainings module itself. On Free and Club plans the settings are hidden.

Like every tab on this page, it is open to **Company Administrators and Operations Managers**. Changes save automatically.
{% endhint %}

### Training organisation

These fields are printed on the **course completion certificate**, so the document reads as issued by your organisation rather than by Flylogs. They are company-wide: one legal entity per Flylogs account. Leave a field empty and that line is left off the certificate.

* **Legal name** is the entity name printed in the certificate header. If you leave it empty, the company name is used.
* **Approval type** and **Approval reference**, for example `ATO` and `ES.ATO.123`, or your DTO reference. They are printed together under the legal name and address.
* **Regulatory basis (default)**, for example `Regulation (EU) No 1178/2011, Part-FCL`. Each course can set its own (see [Edit a training](../../training-courses/edit-a-training.md#certificate-signer-and-regulatory-basis)).

The address printed on the certificate is the company address from the **Company information** page, with the city and country.

#### Certificate numbering

Every certificate gets a **unique number** when it is issued, and keeps that number and its date of issue forever. Downloading it again never changes them. The number follows your own scheme:

* **Prefix** is free text that replaces `{prefix}`, for example `EGM-`.
* **Number pattern** is built from these tokens: `{prefix}`, `{year}` (year of issue), `{seq}` (running counter) and `{seq:4}` (counter padded to 4 digits; any width works). The pattern must contain a `{seq}` token, or the page refuses to save it. The default is `{prefix}{year}-{seq:4}`, which gives `EGM-2026-0001`. If the prefix is empty, the token and the separator after it are dropped, so `{prefix}-{year}-{seq:4}` still gives `2026-0042`.
* **Next number** is the counter value the next certificate will receive. Set it once when you move from a paper register; after that it advances by itself. The line next to the fields shows exactly what the next number will look like.

<figure><img src="../../.gitbook/assets/settings-trainings-organisation.png" alt="Training organisation and certificate numbering on the Trainings tab"><figcaption><p>Training organisation and certificate numbering.</p></figcaption></figure>

Every manager and instructor (`Flight Instructor` and above) can see the issued certificates under **Trainings → Certificates**.

### Certificates

* **Issue the certificate automatically on completion** is **on** by default. When a student completes a course that shows certificates, the certificate is issued and numbered at that moment. A course with a [certificate field](../../training-courses/edit-a-training.md#certificate-fields-and-hours-lines) that is required and has no default is the exception: its certificates wait for a manager to [issue them](../../training-courses/student-management.md#issuing-the-certificate), so the field is never printed empty. Switch this off to issue every certificate by hand from the students list.
* **Certificate signer.** By default each certificate is signed by the course's **training manager**. Choose one person here, usually your Head of Training, to sign every certificate the school issues from now on. Certificates already issued keep their signer.
* **Signer position** is printed under the signature. The default is *Head of Training*. Courses follow it unless they set their own position.
* **Print the company logo** puts your logo at the top left of every certificate. It is on by default.
* **Print the signature image** prints the signer's stored signature above their name. It is on by default. When it is off, the name and position print under an empty line, so the certificate can be signed by hand.

The PDF of a certificate is made when the certificate is issued. Changing your logo or these settings afterwards does not alter it, unless you [correct that certificate](../../training-courses/student-management.md#correcting-an-issued-certificate).

<figure><img src="../../.gitbook/assets/settings-trainings-certificates.png" alt="Certificate settings: automatic issue, signer, signer position, logo and signature"><figcaption><p>How certificates are issued and printed.</p></figcaption></figure>

### Course defaults

Every course follows these settings unless it changes one on its own **Settings** page. On that page, each of these settings has a **Company default** tick under it. While it is ticked, the course uses the value set here and the field can't be edited. Untick it to give that course its own value.

**Changing a default here updates every course that follows it**, straight away. Courses with their own value are left alone.

* **Show certificate to students**: students can download their completion certificate once they finish.
* **Auto-finish training**: an enrolment is marked completed as soon as every activity is done.
* **Allow exam auto-restart**: a student who used up the attempts at an online exam can retake the lesson and try again.
* **Require student debriefing signature**: students sign the debriefing of each training flight.
* **Allow assigned subject tutor to edit lessons.**
* **Show all classes to enrolled students**: by default students only see the classes they are invited to.
* **Require students to sign assistance**: onsite courses only. Each student signs their attendance at every class. **Close signatures after (days)** sets how long they have; leave it empty for no limit. Turning it on only applies to classes from that moment.
* **Default class work deadline** and **Default justification deadline** (days after class): proposed when a class is scheduled. See [Missed classes and class work](../../training-courses/missed-classes-and-class-work.md).

New courses follow every default. When Flylogs introduced these settings, each default was set to the value most of your courses already used, and each course kept its own value wherever it differed. No course changed.

#### New courses

A course created from scratch starts with the **Evaluation method** and the **Enrolment** mode chosen here. A copied course keeps the values of the course it was copied from.

<figure><img src="../../.gitbook/assets/settings-trainings-course-defaults.png" alt="Course defaults and the settings for new courses"><figcaption><p>Course defaults.</p></figcaption></figure>

### Exams

The **pass mark**, the number of **attempts** and **Show the correct answers after the exam** are proposed for every new online exam. Each exam can change them.

#### Exam sittings and authority rules

How a no-show at an official exam sitting counts, and the authority rules attempts are counted against, are set here too. They are described in [Exam sittings](../../training-courses/exam-sittings.md#authority-rules):

* **A no-show counts as an attempt.** On: an **Absent** result uses one of the student's attempts at that subject, like a fail. Off: the absence stays on the student's record, marked **Not counted**, and uses no attempt.
* **A sitting with no paper sat counts as a sitting.** On: a sitting where the student was absent from every subject uses one of their sittings. Off: only sittings where the student sat at least one paper count towards **Max sittings**.

Both switches are **on** until you change them, which is how Flylogs has always counted. **Changing a switch updates the records you already have**: the attempts and sittings of every result already entered are renumbered.

Staff who manage exam sittings but can't open Company Settings, such as the Trainings Manager or the Chief Pilot, still edit the authority rules on the exam sittings page.

<figure><img src="../../.gitbook/assets/settings-trainings-exams.png" alt="Exam defaults, no-show switches and authority rules"><figcaption><p>Exams, no-shows and authority rules.</p></figcaption></figure>

### Attendance, notifications and monitoring

* **Justified absences lower the attendance rate** is **off** by default: a justified absence is left out of a student's attendance rate. When on, it counts like any other absence. Either way, a justified absence never completes a lesson.
* **Class reminder.** Invited students (including the members of an invited group) and the teacher get a message, by push notification and email, this long before an onsite class starts: from 1 to 72 hours. Each class is reminded once. A class scheduled inside the window is reminded within 15 minutes; a class that already started is not. Off by default.
* **Email students who missed a class** is on by default. The email is sent when the teacher signs the register; see [the missed-class email](../../training-courses/missed-classes-and-class-work.md#the-missed-class-email). Switch it off to send none.
* **Inactivity alert.** The training manager of a course hears about each active student who has done nothing on that course for this many days (7 to 90). Activity means completing or attending a lesson, an exam attempt or a training flight, and the enrolment starting or being reactivated. Credited and migrated records don't count. Each manager gets one message a day at most, listing all their students. A student is reported once per quiet spell, and again only after they have been active and gone quiet again. A course with no training manager reports to the Company Administrators and Trainings Managers. Off by default.
* **Weekly progress digest.** Every Monday morning, each course training manager gets one email with every active student of their courses. Each supervisor gets one with the students they supervise, set on the enrolment or on the student's profile. Per student: theory progress, attendance (onsite courses), flight missions, what they completed in the last 7 days and their last activity. Off by default.

### Booking training flights

These rules apply when a **student books a training mission for themselves**, whether by [self-booking](../../schedules/self-scheduling.md#training-missions-a-student-can-book) or on the schedule. Staff booking for a student are not limited. Both rules are off by default.

* **Students book only the next mission of the syllabus.** That is the first mandatory mission not yet completed, in syllabus order, plus any optional missions before it. Optional missions never hold up the syllabus.
* **Students book a mission only after its required lessons.** Each mission can list the lessons to complete first, in its [mission settings](../../training-courses/flight-training.md#lessons-to-complete-before-booking).

Missions a student can't book yet are shown greyed out in the mission list, with the reason. A booking that keeps the mission it already had is never refused, so switching a rule on doesn't lock bookings already made.

<figure><img src="../../.gitbook/assets/settings-trainings-notifications.png" alt="Attendance, notifications, monitoring and booking settings"><figcaption><p>Attendance, notifications, monitoring and booking.</p></figcaption></figure>
