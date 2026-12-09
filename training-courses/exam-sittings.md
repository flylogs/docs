---
audience: [managers, instructors, students]
plan: premium
---

# Exam sittings

Exam sittings let your school put students forward for dated exams and keep track of how each attempt went. A sitting can be:

* **An authority exam.** The authority runs it: EASA, the FAA, or your national CAA. Flylogs doesn't examine anyone. It handles who registers for which subjects, and records the results you enter.
* **A school exam.** A dated exam your school runs itself.

Students register by choosing subjects. Flylogs counts every attempt and checks it against the rules of the authority you pick, so a student stays within that authority's limits.

> Exam sittings are part of Trainings, which is available on the **Premium** and **Unlimited** plans. On any other plan the pages are not shown.

> Exam fees are not handled in Flylogs. There is no price or payment step anywhere in exam sittings.

## Who can do what

| Action | Who |
| ------ | --- |
| See open sittings, register, cancel your own registration, see your own results | Every user in the company |
| Create, edit, publish and delete sittings, including their entry requirements and flight crew groups | **Chief Pilot and above** |
| Notify students that a sitting is open, and see who will receive it | **Chief Pilot and above** |
| Confirm, reject or mark registrations absent, and enter results | **Chief Pilot and above** |
| Register a student yourself | **Chief Pilot and above** |
| Reset a student's attempt history | **Chief Pilot and above** |
| Create and edit authority rules | **Chief Pilot and above**: company managers in **Settings → Trainings**, other staff on the exam sittings page |
| See the exam sittings audit for a period | **Chief Pilot and above** |
| Choose how no-shows count (**Settings → Trainings**) | **Company managers**, who can open [Company Settings](../company-management/company-settings/README.md) |

Managers find the page under **Trainings → Exam sittings**. Students open **Trainings** and use the **Exam sittings** button at the top of the page.

Staff work with the students they can see. The registrations, the candidates to register, a student's exam record, the results and the audit list those students. A student they cannot see cannot be registered, changed or reset, and the announcement of a sitting goes to the students they can see. With the starting settings, the user types from Compliance & Safety Manager down to Flight Instructor see every student. Your company sets it in [Settings → Permissions](../company-management/company-settings/permissions.md#trainings-permissions).

## Authority rules

An authority rule is the set of limits attempts are counted against: for example, how many times a subject may be attempted. Set rules up first, then choose one for each sitting.

Authority rules are company policy, so company managers keep them in [Company Settings → Trainings](../company-management/company-settings/trainings.md#exam-sittings-and-authority-rules); on the exam sittings page, **Authority rules** takes them there. Staff who can't open Company Settings, such as the Trainings Manager or the Chief Pilot, still edit the rules on the **Authority rules** tab of the exam sittings page.

{% hint style="warning" %}
**These numbers are yours to set.** Flylogs doesn't encode any regulation. Every limit is a value your school types in, so check each one against the authority's current rules before relying on it. If a number is wrong, you fix it by editing the rule.
{% endhint %}

Open the **Authority rules** tab and click **New rule**.

| Field | Meaning |
| ----- | ------- |
| **Authority** | The name of the rule, for example *EASA*. |
| **Max attempts per subject** | How many times a student may sit the same subject. |
| **Max sittings** | How many different sittings a student may use in total, across all subjects. |
| **Min days between attempts** | The number of calendar days a student must wait between two attempts at the same subject. |
| **Completion window (months)** | How long a student has to get through every subject. |
| **Window starts on** | When that window starts: at the student's **first attempt** at any subject, or at their **first pass**. |
| **Count from the end of that month** | Starts the window at the end of that calendar month instead of on the exact day. |

**An empty field means no limit.** A zero is refused: "0 attempts" would close the subject to everyone.

A sitting doesn't have to use a rule. With **No rules — count attempts only**, Flylogs still numbers each attempt but never blocks a registration.

A rule that sittings still use cannot be deleted. Change those sittings to another rule first.

### A starting point for EASA

EASA Part-FCL theory exams are often set up as **4** attempts per subject and **6** sittings, with an **18**-month window that starts at the first attempt and is counted from the end of that month. Treat these as a starting point only, and confirm them against the current regulation before you use them.

### How attempts are counted

* A result of **Pass** or **Fail** counts as an attempt. An **Absent** result counts as one too, scored like a fail (it never counts as a pass), unless your authority doesn't count no-shows. See [How no-shows count](#how-no-shows-count) below.
* A registration that was cancelled or rejected, or whose results are still pending, doesn't use an attempt or a sitting. A registration whose subjects are all still **Pending** doesn't use a sitting yet.
* A sitting is counted as used once at least one of its subjects has a result: **Pass**, **Fail**, or **Absent** while absences count as sittings.
* **Attempts and sittings are numbered in the order the sittings took place**, not the order you entered them. A sitting dated April is the student's attempt 1 even if you entered a November sitting first. When you add an earlier sitting, the later ones are renumbered by themselves.
* A sitting is judged only on what came **before** it. A back-dated sitting is never blocked by a sitting held after it (for example *Too soon after the last attempt*). If adding an earlier sitting takes a later result past a limit, the later result shows the warning; it is never changed or removed.
* Results in a **cancelled** sitting don't count.
* Attempts are counted **per subject**. Sittings and the completion window are counted **across all subjects** under the same rule.
* Each rule keeps its own count. A school that runs EASA and FAA sittings side by side keeps two separate histories.
* Days are calendar days in your company's timezone, so the time of day of an exam doesn't change the count.

### How no-shows count

Authorities differ on a candidate who was entered for a paper and didn't turn up. Some count it as a spent attempt; others print a blank row that is neither an attempt nor a sitting. Choose your authority's way in **Settings → Trainings**:

<figure><img src="../.gitbook/assets/settings-trainings-exams.png" alt="Settings, Trainings tab: exam defaults, the two no-show switches and the authority rules"><figcaption><p>Settings → Trainings: how a no-show is counted, and the authority rules.</p></figcaption></figure>

| Switch | On (default) | Off |
| ------ | ------------ | --- |
| **A no-show counts as an attempt** | An **Absent** result uses one of the student's attempts at that subject. | The absence stays on the record, marked **Not counted**, and uses no attempt. |
| **A sitting with no paper sat counts as a sitting** | A sitting where the student was absent from every subject uses one of their sittings. | Only sittings where the student sat at least one paper count. The registration reads **Not counted as a sitting**. |

Both switches are on until you change them, which is how Flylogs has always counted. They apply to every sitting and every authority rule in the company.

Changing either switch updates the attempt and sitting numbers of every result already recorded. Nothing has to be entered again.

## Creating a sitting

Open the **Sittings** tab and click **New sitting**.

* **Name**, **type** (authority or school exam) and **authority**. The authority is shown to students.
* **Attempt rules**: the authority rule this sitting counts against.
* **Date** and **time** of the sitting, in your company's timezone.
* **Location**.
* **Registration opens** and **Registration deadline**. The deadline is the last day a student can register **or cancel**. Leave it empty to accept registrations until the sitting starts.
* **Seats**. Leave it **empty** for unlimited seats.
* **Max subjects per student**. Leave it empty for no cap.
* **Instructions**: what students should know or bring.
* **Subjects**: tick the course subjects this sitting offers. **Select all** next to a course's name ticks every subject of that course at once; when they are all ticked it reads **Clear** and unticks them. You can give a subject its own seat limit; if you leave it empty, only the sitting's seat limit applies.
* **Flight crew groups**: keep the sitting to the students of some groups. See [Flight crew groups](#flight-crew-groups) below.
* **Entry requirements**: conditions Flylogs checks before a student can register. See [Entry requirements](#entry-requirements) below.

A new sitting is saved as a **Draft**, which students never see. Click **Publish** on its row to open it.

**Publish** asks whether to tell the students. **Message and email the N students who can register** is ticked whenever someone can register, and you can add a note for them, such as what to bring or how fees are paid. **Publish and notify** publishes the sitting and sends the message in one step. Untick the box to publish without telling anyone. **Reopen** on a closed sitting asks the same question. See [Telling students a sitting is open](#telling-students-a-sitting-is-open) for who receives it.

<figure><img src="../.gitbook/assets/exam-sittings-publish-notify.png" alt="The Publish sitting dialog with the Message and email the 2 students who can register box ticked and a note for the students"><figcaption><p>Publishing a sitting and notifying the students who can register.</p></figcaption></figure>

You can remove a subject from a sitting as long as nobody is registered for it. If students are registered, cancel their registrations first.

Once a sitting has results:

* **Changing its date** moves its results with it. The students' attempt and sitting numbers are put back in date order.
* **Its authority rule can't be changed**, because the results would silently move to another count. Set the results back to **Pending** first.

### Courses with several course revisions

When a course has more than one [course revision](edit-a-training.md#course-revisions-minor-and-major-changes), its revisions are shown together under the course name, one block per course revision (*Course revision 1 · previous*, *Course revision 2 · current*), joined by a line on the left so it is clear they are the same course. Each course revision keeps its own subjects and its own **Select all**: a newer revision may add, remove or rename subjects, so pick the subjects of each revision you want to offer. Draft course revisions are not listed.

The same grouping appears when you register a student and in the registrations list, and students see which course revision a subject belongs to.

### Flight crew groups

A sitting is for the students enrolled, active or completed, in a course whose subjects it offers. To keep it to some of them, for example one intake or the students of one base, pick their [flight crew groups](../crew-management/flight-crew-groups.md) under **Flight crew groups** in the sitting form. Click **Search and pick groups**, type part of a group's name and tick the groups you want. A student then has to be enrolled in one of the courses **and** be a member of at least one picked group. Leave it empty for the sitting to be open to all the enrolled students, as before.

<figure><img src="../.gitbook/assets/exam-sittings-pilot-groups-search.png" alt="The Flight crew groups picker open, searching for stud and listing Cadet students, IFR students and Students"><figcaption><p>Searching the groups by name.</p></figcaption></figure>

The groups you picked are listed under the box. Click **×** on one to remove it.

<figure><img src="../.gitbook/assets/exam-sittings-pilot-groups-form.png" alt="The Flight crew groups section of the sitting form: 2 groups picked, IFR students and Cadet students"><figcaption><p>A sitting kept to the IFR students and Cadet students groups.</p></figcaption></figure>

The groups decide:

* **who sees the sitting** on their **Exam sittings** page, and who can register for it. A student already registered keeps their registration and still sees it, even if they leave the group;
* **who you can pick** when you register a student yourself;
* **who is notified** when you publish the sitting or click **Notify students**.

The groups are listed under the sitting's name in the list. Students never see which groups a sitting is for.

### Entry requirements

A sitting can check the same conditions a course checks before a student joins it (see [Entry requirements](open-trainings.md#entry-requirements) for courses):

| Rule | What is checked |
| ---- | --------------- |
| **Holds a certificate** | The student has a valid certificate of that exact type. A Class 2 does not satisfy a Class 1 rule, and neither does a certificate filed under the generic **Medical** type. |
| **Minimum flight hours** | Total, PIC, SIC, dual, instructor, night, IFR, cross-country or multi-engine. |
| **Has completed another course** | An enrolment on that course with status *Completed*. |
| **Minimum age** | Their age on the day they register. |

Add them with **Add requirement** at the bottom of the sitting form. They are saved together with the sitting when you click **Save**. A sitting with no entry requirements checks nothing, and registers exactly as before.

Entry requirements are about the student, not about a subject. They work alongside the subject checks below; they don't replace them.

* **A student who doesn't meet them can't register.** The sitting still appears for them, with the checklist of what they need (a green tick per rule met, and for each one unmet what to do about it), and the **Register** button is replaced by an explanation.
* **When you register a student yourself, they don't stop you.** Flylogs registers the student and warns you how many requirements they don't meet. The decision is yours, for example when a medical is booked for next week.

### Sitting statuses

* **Draft**: not visible to students.
* **Published**: visible and taking registrations.
* **Full**: every seat is taken. Flylogs sets this by itself when the last seat goes, and returns the sitting to **Published** as soon as a seat frees up.
* **Closed**: registration is over. You can still enter results.
* **Held**: the sitting's date has passed. A published, full or closed sitting shows **Held** once it has taken place, since students can no longer register. When some registrations still have no results, the list shows how many are **awaiting results**.
* **Cancelled**: the sitting is called off.

Each sitting in the list has one button for what usually comes next: **Publish** for a draft, **Notify students** for a published sitting that is still open, **Reopen** for a closed one, and **Enter results** once it has been held. The rest is under **⋯**: **Edit sitting**, **Registrations**, **Close registration**, **Cancel sitting** and **Delete**. **Cancel sitting** asks you to confirm first. The sitting's registrations are kept, and you can put it back to draft later.

<figure><img src="../.gitbook/assets/exam-sittings-row-actions.png" alt="The exam sittings list with the more actions menu open on a published sitting: Edit sitting, Registrations, Close registration, Cancel sitting and Delete"><figcaption><p>The main action of each sitting, and the others under ⋯.</p></figcaption></figure>

**A sitting that has results can't be cancelled.** It took place. If it was entered by mistake, set its results back to **Pending** first, then cancel it. A cancelled sitting's results never count.

A sitting with registrations cannot be deleted. Cancel it instead, so the students are kept.

## What students see

The checks a student passes through when they register themselves, and what happens after the result:

```mermaid
flowchart TD
    S["Published sitting"] --> G{"Kept to flight crew groups?<br/>then a member of one of them"}
    G -->|"No"| H
    G -->|"Yes"| R{"Ready for a subject it offers?<br/>active course with that subject's exams passed,<br/>or course completed"}
    R -->|"No"| H["Sitting not shown<br/>to the student"]
    R -->|"Yes"| E{"Meets the sitting's<br/>entry requirements?"}
    E -->|"No"| X["Can't register<br/>checklist shows what is missing"]
    E -->|"Yes"| A{"Attempt rules allow<br/>this subject?"}
    A -->|"No"| B["Subject blocked<br/>e.g. no attempts left, too soon"]
    A -->|"Yes"| P["Registration Pending<br/>until the school confirms it"]
    P --> T{"Result entered"}
    T -->|"Pass"| OK["Subject passed"]
    T -->|"Fail or Absent"| U["Attempt used"]
    U -->|"Register again<br/>in a later sitting"| S
```

A published sitting appears for a student only when it offers **at least one subject they are ready for**, and it lists only those subjects. If the sitting has [entry requirements](#entry-requirements), the student also sees the checklist of what they need, above the subjects. A student is ready for a subject when:

* they have an **active** enrolment on the subject's course, and every mandatory exam of that subject is passed; or, if the subject has no mandatory exam, every mandatory lesson is complete;
* **or** they have **completed** the course.

A stopped, failed or expelled enrolment doesn't count.

For each subject the student sees which attempt this would be (for example *Attempt 2 of 4*) and, where it applies:

* **A warning they can still register past**: *Last attempt*, *Last sitting*, or *Already passed*.
* **A block that stops them registering for that subject**: *No attempts left*, *No sittings left*, *Too soon after the last attempt* (with the next date they can sit), or *This sitting falls after the completion window*.

The student ticks the subjects they want, up to the sitting's maximum, adds an optional message, and clicks **Register**. The registration starts as **Pending** until the school confirms it. The student can cancel it up to the registration deadline.

Under **My registrations**, students see every registration with its results, and a **Progress by subject** table: the attempts used, whether each subject is passed, the next date they can sit, and when their window ends.

The same information also appears in the **Exams** tab of the student's course page (**Trainings → the course**), under the course's own exams, as an **Exam sittings** section limited to that course's subjects. Managers see the same section in the **Exams** tab of the student's enrolment page (**Manager → Trainings → Students → the student**). Both read the same record, so they never disagree.

## Managing registrations

Click the registrations summary on a sitting's row to open its list. Each registration shows the student, their message, their subjects grouped by course, and the attempt status of each subject. Under the student's name, **Sitting N of M** tells you which sitting this is for them under the rule (and how many the rule allows); with no sitting limit it just reads **Sitting N**. Both numbers count only the sittings held **before** this one.

When your company doesn't count no-shows, an **Absent** subject shows **Not counted** instead of an attempt number, and a registration with absences only reads **Not counted as a sitting**.

<figure><img src="../.gitbook/assets/exam-sittings-noshow-registrations.png" alt="A sitting's registrations, with an absence marked Not counted and the Notify students tick box"><figcaption><p>A past sitting: the absence is not counted, and <strong>Notify students</strong> is unticked.</p></figcaption></figure>

Select rows and use:

* **Confirm**: puts the student forward.
* **Reject**: turns the registration down, with the reason you type. The student sees the reason.
* **Mark absent**: the student didn't turn up. Their seat stays used, and every subject still pending is recorded as **Absent**. That counts as a failed attempt, unless your company [doesn't count no-shows](#how-no-shows-count). If that was wrong, confirm the registration again (or cancel it) and the absences are taken back.
* **Cancel**: withdraws the registration and frees the seat.

Rows that can't make the change you asked for are skipped, and Flylogs tells you why. For example, a rejected registration can't be marked absent. Bringing a rejected or cancelled registration back takes a seat, so it is refused once the sitting is full.

### Registering a student yourself

Open a sitting's registrations and click **Register a student**. Only students enrolled on a course this sitting offers are listed. Anyone already registered is shown but can't be picked.

Choose the student, tick their subjects and click **Register**. For each subject you see which attempt it would be. You also see whether the student is ready for it, and if not, why: not enrolled, internal exams not passed, or lessons not complete.

A registration you make yourself:

* is **Confirmed** straight away. The student is notified while **Notify students** is ticked (see [Notifications](#notifications));
* can be made after the registration deadline, on a draft or closed sitting, or for a sitting that has already taken place, which is how you record exams sat before the school used Flylogs. You can enter the sittings in any order: attempts are numbered by the sitting's date;
* can include a subject the student isn't ready for yet. Flylogs shows a warning, and the decision is yours;
* can be made for a student who doesn't meet the sitting's entry requirements. Flylogs warns you how many they miss;
* **still follows the attempt rules**, the seat limits and the subject cap, counting only the sittings held before this one. A subject with no attempts left, or too soon after the last attempt, can't be registered. If a rule is wrong for your school, change the rule.

A cancelled sitting can't take new registrations.

### Resetting a student's attempt history

A student who used up their attempts and then **restarts their training** needs a fresh count. In the **Register a student** panel, choose the student and click **Reset attempt history**. Then type the reason, which is required, and confirm.

* The reset applies to the student under **that sitting's authority rule**. Other rules keep their own history.
* **Nothing is deleted.** Every earlier result stays on the student's record with its attempt number, and the reset itself is recorded with who made it, when, and why.
* From now on, results sat **before the reset stop counting**: attempts, sittings and the completion window all start again from the next sitting. A sitting held before the reset that you enter afterwards is numbered with the results before the reset.
* The student is notified, with the reason you gave.
* The panel shows the date of the student's last reset.

The option only appears for sittings that use an authority rule. Sittings with no rule never block a student, so there is nothing to reset.

### Entering results

For each subject, choose **Pass**, **Fail** or **Absent**, optionally type the score, and click **Save results**.

* Flylogs records the attempt number from the student's results in **earlier sittings** under the same rule, and renumbers their later sittings if this one comes before them. Saving the same result again doesn't add an attempt.
* An **Absent** result gets no attempt number when your company doesn't count no-shows.
* A pass or fail marks the registration as **Sat**. Absences alone mark it **Absent**.
* Setting a result back to **Pending** clears it. A registration with no results left goes back to **Confirmed**.

### Official result reports

Each registration has an **Official result report** link under the student's name. Click it to upload the authority's result report (PDF or image) for that student and that sitting, as evidence for audits. One report per student per sitting. Once a file is there it is listed under the student's subjects as a link that opens the file; the **Official result report** link (with a count) opens the upload box again to replace or delete it. The student sees the same link on their exam sittings page and in the **Exam sittings** section of their course's Exams tab. Only managers can upload or delete.

Official results are kept **separately from the course**. They don't change the student's lessons, internal exams or course progress.

## Notifications

The student gets a message in Flylogs, and an email if their notification settings allow it, when:

* the school **tells them a sitting is open** that they can register for (see [below](#telling-students-a-sitting-is-open));
* the school **registers them** for a sitting (with the list of subjects);
* their registration is **confirmed** (with the list of subjects);
* their registration is **rejected** or **cancelled** by the school (with the reason you typed);
* their **results** are entered, with each subject's result and score;
* their **attempt history is reset** (with the reason you typed).

Results are announced only when a result actually changes. Correcting a score, or saving the same result again, doesn't send another message. Marking a student absent doesn't send one either.

**Notify students**, at the top of a sitting's registrations, decides whether registering a student, saving results and confirming, rejecting or cancelling a registration send these messages. It is ticked for a sitting still to come and **unticked for a sitting that has already taken place**, so back-filling old sittings doesn't message students about exams they sat long ago. You can change it for each sitting. Resetting an attempt history always notifies the student. Telling students a sitting is open is separate: you choose it in its own dialog.

Each message links to the student's **Exam sittings** page.

### Telling students a sitting is open

Students only find a published sitting if they open their **Exam sittings** page. To make sure they see it, notify them when you publish (see [Creating a sitting](#creating-a-sitting)), or later with **Notify students** on a published sitting.

The message goes to every student who could register right now, or once registration opens:

* enrolled, active or completed, on a course whose subjects the sitting offers;
* a member of one of the sitting's [flight crew groups](#flight-crew-groups), if it is kept to some;
* ready for at least one of those subjects, with an attempt that the [authority rules](#authority-rules) still allow;
* meeting the sitting's [entry requirements](#entry-requirements), if it has any;
* not already registered.

Everyone else is left out, so nobody is told about a sitting they would only be refused. Each student's message names the sitting, its date and location, when registration opens (if it hasn't yet) and the deadline. It lists **only the subjects that student can register for**, then your note, then a link to register. It arrives as a message in Flylogs and a push notification. It is also emailed, unless the student has turned email alerts off or has not confirmed their email address.

Before you send it, the dialog tells you how many students will receive it and, when the sitting is kept to flight crew groups, which ones. Click **Show who gets it** to see each student by name, with the subjects their message will list. With a long list, search it by name or subject.

<figure><img src="../.gitbook/assets/exam-sittings-notify-recipients.png" alt="The Notify students dialog for a sitting kept to two flight crew groups: 2 students can register, and the list shows each student with the subjects they can register for"><figcaption><p>Checking who will be notified before sending.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/exam-sittings-notify-again.png" alt="The Notify students dialog: 2 students can register, an optional note, when the students were last notified, and Send notification"><figcaption><p>Notifying again, for example as a reminder before the deadline.</p></figcaption></figure>

You can notify the students again at any time while the sitting is published and still open, for example as a reminder a few days before the deadline. Students who registered in the meantime are not messaged again. The dialog shows when you last notified students and how many, and so does the sitting's status in the list:

<figure><img src="../.gitbook/assets/exam-sittings-notified-row.png" alt="A published sitting with Notify students and 2 notified under its status, and a held sitting below it"><figcaption><p>A published sitting shows its last notification. A sitting whose date has passed reads Held and can no longer be notified.</p></figcaption></figure>

There is nothing to send, and the dialog says why, when the sitting is **Full**, **Closed** or **Cancelled**, when it has already taken place, when its registration deadline has passed, or when no student can register for it.

### Exporting for the authority

**Export to Excel** downloads every registration of the sitting, with one row per student and subject: course, subject code and name, registration status, attempt number, result and score. Use it to send the candidate list to the authority.

## The audit for your authority

**Export to Excel** above covers one sitting. When your authority asks how many exams were sat over a period — a quarter, a half-year, a licensing year — use the audit instead.

Open **Trainings → Audit** and pick the **Exam sittings** tab, or use the **Exam sittings audit** link at the top right of the exam sittings page.

Choose the dates. The period is keyed on **when each sitting was held**, not on when you typed its results in, so a sitting held in June belongs to June's return even if you graded it in July. It defaults to the last twelve months. You can narrow it further to authority exams or school exams, and to one course.

### What the figures mean

* **One exam is one subject paper sat by one candidate.** A student who sits three subjects at one sitting counts as three exams. That is how an authority counts them.
* **A student who didn't turn up counts as a failure**, while no-shows count as attempts. They were entered for the paper and spent the attempt without passing. No-shows are inside the failed total, with their own **of which no-shows** figure underneath so you can still see the split.
* **When your company doesn't count no-shows** ([Settings → Trainings](#how-no-shows-count)), they are listed as **Absent (not counted)** only. They are not exams, not failures, and not in the pass rate.
* **Pass rate** is passes out of every paper that spent an attempt: passes, failures and (while they count) no-shows.
* **Resits** are papers with an attempt number above 1, numbered in the order the sittings took place under the same authority rule. The audit shows the first-attempt pass rate next to the resit pass rate, which is usually the pair an authority wants.
* **Online module exams are not in here.** The audit covers formal sittings only. The exams students take inside a course's modules stay on the **Audit** tab next to it, where they are reported per course.
* **Results pending** counts papers you haven't graded yet. They are in no other figure, so a period with results still to enter tells you so instead of quietly reporting a lower pass rate.
* Canceled sittings are left out, since they never took place. Tick **Include canceled sittings** if you need them listed.

Below the headline figures, the same counters are broken down **by subject**, **by sitting** and **by authority**.

### Exporting the audit

**Export to Excel** downloads the whole period as two sheets:

* **Summary** — the headline figures, then the breakdowns by subject, sitting, authority and course.
* **Detail** — one row per candidate and subject: date, sitting, authority, student, subject code and name, attempt number, result and score.

Send the summary to your authority and keep the detail as the evidence behind it.

> The audit reads the results you have entered. Sittings you have held but not yet graded appear with zero papers, so a missing figure always points at a sitting still waiting for its results.
