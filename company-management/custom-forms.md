---
description: Build your own forms, decide who fills them in, and keep every filled copy as a signed record
audience: [managers]
plan: premium
---

# Custom forms

{% embed url="https://youtu.be/ri90Ge6el0c" %}

Custom forms let you rebuild the forms you keep on paper or in Word — a course application form, a checklist, a declaration — inside Flylogs. You build a form once; every copy filled in from it is kept as a signed record, attached to the person (and course) it is about.

{% hint style="info" %}
Custom forms are available on the **Premium** and **Unlimited** plans. If your company moves to a plan without forms, nothing is deleted: filled copies stay readable, and forms simply stop being required anywhere.
{% endhint %}

## Who can do what

| Action | Who |
| --- | --- |
| Build, publish, archive and delete forms; see every response; send forms to people; reopen a signed copy; delete any draft copy; waive a mandatory form | **Form managers**: Company Administrators, Operations Managers and the user types switched on under **Who can manage custom forms** in [Settings → Permissions](company-settings/permissions.md#custom-forms-permission). Unless you change it, that is the Compliance & Safety Manager |
| Fill in and sign a form | Whoever the form says fills it in (see below) |
| Fill in and sign a section signed separately | Only the user groups, the people and/or the person the form is about named on that section. Managers cannot sign it for them |
| See a filled copy | Managers, the person it is about, whoever filled or signed it, the groups and people a section names as its signers, and the user groups you add as viewers. When the form is filled by *selected user groups*, the person it is about sees it only once every part is signed, or once a section they sign is waiting for them |

On this page, *managers* means the form managers of the first row. Managers find **Forms** under **Home** in the main menu. Every user finds the forms they have to fill under **My forms**, in the menu that opens from their name at the top right.

## Starting from a template

The **Start from a template** panel, on the right of **Home → Forms**, holds ready-made forms. Click one and the builder opens with its fields, who fills it and what it is attached to already set up. Change anything you like: nothing is saved until you press **Save**, so you can open a template just to look at it and leave.

<figure><img src="../.gitbook/assets/custom-forms-templates.png" alt="Forms page with the list of forms and the Start from a template panel on the right"><figcaption><p>Home → Forms: your forms on the left, the templates on the right.</p></figcaption></figure>

| Template | What it holds | Set up as |
| --- | --- | --- |
| Daily inspection | Walk-around checks, a fuel slip photo shown only when the aircraft was refuelled, and a defect description shown only when a defect was found | First flight of the day, before the flight, mandatory, filled by the PIC |
| Fitness to fly (IMSAFE) | The pilot's personal declaration: illness, medication, stress, alcohol, fatigue, eating | Preflight, before the flight, mandatory, filled by the PIC |
| Post-flight report | Fuel uplifted, technical issues and occurrences to report to safety | Post-flight, skippable, filled by the PIC |
| Solo flight briefing | Weather and NOTAMs, aircraft, authorised exercise and limits, student fit to fly | Before a solo flight, before dispatch, mandatory, filled by the instructor / supervisor |
| Course application | Personal details, licence held, total flight time, medical certificate and a declaration | Course enrolment, skippable, filled by the student or on their behalf |
| Disciplinary action record | The person concerned (a person field that sets who the record is about), what happened, the action taken (verbal, written or final warning, suspension), corrective action, review date and the person's statement | Not attached to anything; filled by managers and signed with their password |

The template's text appears in your language. Once saved, the form is yours like any other: the template is not linked to it, and later changes to the templates never touch your forms.

<figure><img src="../.gitbook/assets/custom-forms-template-builder.png" alt="Form builder opened from the Disciplinary action record template, with its sections and fields"><figcaption><p>The Disciplinary action record template opened in the builder, ready to review and save.</p></figcaption></figure>

{% hint style="warning" %}
A template attached to flights as **mandatory** blocks dispatch (or, for *before the flight* forms, the flight page) from the moment you publish it. Check the **Attached to** tab before you press **Publish**, and switch it to **Skippable** or narrow it to some aircraft if you want to try it out first.
{% endhint %}

## Building a form

Open **Home → Forms → New form** (or start from a template), give it a name, then add sections and fields on the **Fields** tab.

### Field types

| Type | Answer |
| --- | --- |
| Text block | No answer — a paragraph of instructions or regulation text |
| Tick box | Ticked or not |
| Yes / No | Yes or No |
| Single choice | One of the options you list |
| Short text / Long text | Free text |
| Number | A number, optionally with a unit (e.g. *hours*) and entered as *hh:mm* |
| Date | A date, in your company's date format |
| Date and time | A date and time, in your company's time zone and format |
| Photo | One or more photos (the phone camera opens on mobile) |
| PDF | One or more PDF files |
| Person | Someone from your company, chosen from a list (see below) |

Each field can be **required** or optional. A field's label can be a whole paragraph, so regulation wording can be quoted word for word.

Tick **Allow evidence files** on a field to let people attach a photo or PDF next to their answer — for example a licence scan next to "Holds a PPL(A)? Yes". The evidence belongs to that row, not to the whole form.

There are no calculated fields: a figure such as the minimum training hours after credits is typed by the person responsible, and Flylogs keeps exactly what they typed.

### Person fields and who the form is about

A **Person** field is a dropdown of your company's active users. Under **Who appears in the list**, pick the user groups it offers (for example only students, or only instructors); leave it empty to list everyone.

Tick **This is who the form is about** on a person field when the form is a record about someone, such as a disciplinary record or an assessment. The person chosen there becomes the person the copy is about: they appear in the **Person** column of the responses, and they can read the copy under **My forms** once it is signed. That field is always required and always shown, and a form can have only one. Only managers and the groups that fill the form in can choose someone other than themselves.

<figure><img src="../.gitbook/assets/custom-forms-person-field.png" alt="Person concerned field in the builder, with the user groups listed and This is who the form is about ticked"><figcaption><p>A person field set as the person the form is about.</p></figcaption></figure>

Whoever fills the form picks the person from the list, typing part of the name to find them:

<figure><img src="../.gitbook/assets/custom-forms-person-fill.png" alt="Person concerned dropdown filtered to one pilot while filling in a disciplinary record"><figcaption><p>Choosing the person while filling in the form.</p></figcaption></figure>

Other person fields (a witness, the other crew member) just record who was chosen.

### Showing a field only when needed

Every field and every section has a **Show** setting. By default it is always shown. You can choose to show it only when an **earlier** tick box, Yes / No or single-choice field has a given answer.

Example: *Refuel performed?* (Yes / No) → *Fuel slip photo*, shown only if the answer is **Yes**. A hidden field is never required, and whatever was entered in it is discarded when the answer above changes.

<figure><img src="../.gitbook/assets/custom-forms-builder-fields.png" alt=""><figcaption><p>A daily inspection on the Fields tab: the fuel slip photo is shown only if the refuel answer is Yes.</p></figcaption></figure>

### Sections signed by someone else

A section can be **signed separately** instead of being part of the main signature. In the section's **Signed separately by** settings you can name any mix of:

* **User groups** — anyone in them can sign it. For example, an English-proficiency row assessed by any CTKI.
* **Specific people** — one or more named users, whatever their user group. Use this for post-holders who are nominated by name, such as the Head of Training, the Chief Flight Instructor or the Compliance Monitoring Manager: no one else in their user group can sign it.
* **The person the form is about** — for example a student's acknowledgement at the end of a disciplinary record. They can open the copy and sign this section only once every part above it is signed. Until then, a copy filled in by staff stays hidden from them. Other students never see it.

Only the groups and people named on the section can fill and sign it. Nobody else can sign it for them, not even a manager. The form is complete only when every section shown has been signed.

When everything above a section is signed, the **specific people** and **the person the form is about** named on it get a notification with a link to the copy. If nothing comes before the section, the notification goes out when the copy is started. The copy also appears under their **My forms → To fill in**. User groups are not notified, so that a whole group is not messaged for one signature: their members find the copy under **My forms → To fill in**.

<figure><img src="../.gitbook/assets/custom-forms-section-signers.png" alt="Signed separately by settings of a section, with a specific person picked and The person the form is about ticked"><figcaption><p>A section signed by one named person and, below it, an acknowledgement signed by the person the form is about.</p></figcaption></figure>

A section signed by the person the form is about must come after the field that says who the form is about (see [Person fields](#person-fields-and-who-the-form-is-about)). The person is then fixed by the time they are asked to sign.

{% hint style="info" %}
A named person who later leaves the company or is deactivated cannot sign. When you next edit the form, the builder asks you to replace them. Copies already started keep the revision they were started on, so they still wait for that person. A manager can reopen or waive such a copy.
{% endhint %}

## Who fills it in, who sees it

On the **Who fills & sees** tab:

* **Who fills it in**
  * *The person the form is about* — each person fills and signs their own copy.
  * *Selected user groups, on someone's behalf* — e.g. the Head of Training fills in a candidate's enrolment form.
  * *Either*.

  Managers can always fill in the main part of a form on someone's behalf, so a missing person never blocks a process.
* **Who can see filled copies** — add user groups beyond managers, signers and the person concerned. Use this to keep personal data (dates of birth, licence numbers) to the people who need it.
* **Who can open it at any time** — these groups find the form under *My forms → Available* and can start one whenever they need.

## Revisions

Editing a form never changes copies already filled in. Your edits are kept as a draft until you press **Publish**: the draft then becomes the next numbered revision (the first is revision 0). Every filled copy names the revision it was filled on, with its fingerprint.

On the **Revisions** tab you can add your own labels — *Issue*, *Revision*, *Effective date* — so the form carries the same references as your manual or syllabus. Older revisions can be viewed at any time.

## Signing

Filling in is saved as you type. When a section is complete, press **Sign**. If **Sign with password** is on (Settings tab), the signer re-enters their password, as for course approvals. Either way, each signature records who signed, when, and a fingerprint of the answers signed. Signed answers can no longer be changed.

<figure><img src="../.gitbook/assets/custom-forms-signed-copy.png" alt="A submitted Disciplinary action record about a pilot, with its answers, revision and signature"><figcaption><p>A signed copy: the answers, the revision it was filled on, the person it is about and the signature.</p></figcaption></figure>

A manager can **reopen** a signed copy with a reason: its signatures are voided, the answers it held are kept in the history, and it must be signed again.

A **draft** (a copy started but not every part signed yet) can be deleted with its answers and files: by the person who started it, as long as nobody has signed any part of it yet, and by managers at any time — from the copy itself or from the **Delete** button on its row in **Forms → Responses**. Requested, submitted, skipped and waived copies cannot be deleted.


### Downloading a copy as a PDF

A filled copy is a record you may have to keep for years and hand to an authority. Press **Download PDF** at the top of any copy to save it as a document you can file and send.

<figure><img src="../.gitbook/assets/custom-forms-copy-download-pdf.png" alt="A submitted ATO entry assessment with the Download PDF button next to Open profile and Reopen"><figcaption><p>The <strong>Download PDF</strong> button at the top of a copy.</p></figcaption></figure>

The PDF holds the copy as it is shown on screen, laid out as a document, without the app's menus or buttons:

* the form name and the revision the copy was filled on (number, issue, revision, effective date) with the revision fingerprint;
* who the copy is about, its status, when it was started, submitted (and by whom) and its due date, and the copy reference;
* every question shown on the copy, with its full wording and help text, and its answer;
* the files attached to each question, by file name, under that question. The files themselves stay in Flylogs: open the copy to download them;
* under each signed part: who signed, their role, the date and time, the revision it was signed on and the **answers fingerprint** recorded at signing, with two checks: whether the answers in the copy still match that fingerprint, and whether the signature seal (signer, time and device) still verifies. A part not signed yet says who still has to sign it;
* for managers, the copy's history (signed, submitted, reopened…), as shown on screen.

<figure><img src="../.gitbook/assets/custom-forms-copy-pdf.png" alt="First page of the PDF of an ATO entry assessment: the copy's details, the questions and answers, the attached files by name and the signature with its fingerprint"><figcaption><p>The first page of the PDF of a copy.</p></figcaption></figure>

A copy that is not submitted yet can be downloaded too: the PDF then says at the top that it is not complete and is not a signed record yet. Every page carries the copy reference, the time it was exported and the page number. Dates and times are in your company's time zone and date format.

The same PDF can be downloaded without opening the copy, from the PDF icon on its row in **Forms → Responses** and in the **Forms** box of a person's **Manager Area** tab (see [Forms on a person's page](#forms-on-a-persons-page)). Anyone who can open a copy can download its PDF; nobody else can.

## Sending a form to people

From **Forms → Responses → Request**, choose people and/or pilot groups, an optional due date and a note. Each person gets their own copy and a notification; anyone who already has an open copy of that form is not asked again. Overdue copies are shown in red to them and to you.

## Filling in a form for someone

Some forms are about a person but are filled in by you, not by them — a disciplinary record, an assessment, an interview note. There are two ways to start one:

* open the form from **My forms → Available** and choose the person in its *who the form is about* field (see [Person fields](#person-fields-and-who-the-form-is-about)), or
* from **Forms → Responses**, press **Fill in for someone**, choose the person and press **Start**. The copy opens for you to fill in and sign, with its *who the form is about* field already set to that person.

<figure><img src="../.gitbook/assets/custom-forms-fill-for.png" alt="Fill in for someone window with a person picker"><figcaption><p>Start a copy about one person and fill it in yourself.</p></figcaption></figure>

Unlike **Request**, the person is not asked to fill anything and gets no notification. The exception is a section signed by [the person the form is about](#sections-signed-by-someone-else): they are notified, and can open the copy, once everything above that section is signed. As the person the form is about, they can still read it: once it is signed, the copy appears under their **My forms**, like any form about them. If they already have an open copy of that form, it is opened instead of a second one.

Who can: managers and the groups the form names under *Who fills it in*. The form must be published.

## Course pre-entry forms

On the **Attached to** tab, attach the form to **course enrolment**, for all courses or only the ones you pick, as:

* **Mandatory** — the student cannot be enrolled until the form is complete and signed, or a manager **waives** it with a reason. When a student applies to such a course, the application always waits for the person who approves enrolments, even if the course normally accepts applications automatically.
* **Skippable** — the form is offered at enrolment and can be skipped. Skips are recorded.

When you enrol a single student, the course's pre-entry forms appear in the enrol window: fill them in there, and **Enrol** becomes available once the mandatory ones are signed. When you enrol several students at once, those without their forms are not enrolled and are listed with the forms they are missing. In the **Approvals** queue, the form icon on an application opens its pre-entry forms.

The student's enrolment page shows their pre-entry forms and their signed copies.

## Flight forms

On the **Attached to** tab you can also attach a form to flights:

| Attached to | Asked | Can be limited to |
| --- | --- | --- |
| **Preflight** | before every flight, at the moment chosen in **When** (see below), and again in the confirm window if still missing | flight types, aircraft |
| **First flight of the day** | the same, once per aircraft per day: whoever fills it, it covers that aircraft for the rest of the day | aircraft |
| **Before a solo flight** | the same, for flights on a training mission that needs a mission authorisation | courses |
| **Post-flight** | in the confirm window | flight types, aircraft |
| **Booking creation** | when someone books a flight for themselves | flight types, aircraft |

<figure><img src="../.gitbook/assets/custom-forms-attached-first-flight.png" alt="Attached to tab with a mandatory First flight of the day trigger, When set to Before the flight, for all aircraft"><figcaption><p>A form attached to the first flight of the day, as mandatory, filled before the flight.</p></figcaption></figure>

### Before dispatch or before the flight

*Preflight*, *first flight of the day* and *before a solo flight* forms have a **When** setting:

| When | Asked | Who fills it |
| --- | --- | --- |
| **Before dispatch** (default) | in the dispatch window of a booking or flight — from the schedule, the manager's schedule review or the flight page — and when a new flight is entered online. **Dispatch** stays off until the mandatory ones are signed or waived | whoever dispatches, if allowed to fill it (the crew member in the form's seat, the form's filling groups, managers) |
| **Before the flight** | not at dispatch. Once the flight exists, the flight page shows the form at the top. Until the mandatory ones are signed or waived, the crew sees only **Export**, **Cancel Flight** and, for a flight not dispatched yet, **Dispatch Flight**: no **Edit**, **Confirm**, preflight signature or delete | the crew member in the form's seat (or the form's filling groups and managers on their behalf) |

Use **Before the flight** for forms the crew fills at the aircraft — a daily inspection, a fitness-to-fly declaration — so that a dispatcher who is not on the flight, for example someone dispatching from the schedule review, is not held up by a form only the pilot can fill. Use **Before dispatch** for forms the person releasing the flight must see signed, such as a solo briefing.

<figure><img src="../.gitbook/assets/custom-forms-flight-page-gate.png" alt="Flight page of a draft flight with the Forms to complete before the flight banner, a mandatory Daily inspection not started with Fill in and Waive, and only Dispatch Flight, Export and Cancel Flight in the top bar"><figcaption><p>A <em>before the flight</em> form still to sign: the crew can only dispatch, export or cancel the flight until it is filled in, or a manager waives it.</p></figcaption></figure>

The flight page only holds back the flight's own crew (PIC, SIC, instructor / supervisor). Staff who are not on the flight keep their buttons and see the form at the top, which managers can fill or waive. **Confirm** asks for both kinds again, so a flight cannot be confirmed with either missing.

Existing forms keep **Before dispatch**. The *Daily inspection* and *Fitness to fly* templates start as **Before the flight**, the *Solo flight briefing* as **Before dispatch**.

**Who fills it**: on *Who fills & sees*, choose the crew member — PIC (default), SIC, instructor / supervisor, or any crew member. Managers and the form's filling groups can always fill it on the crew's behalf.

<figure><img src="../.gitbook/assets/custom-forms-who-fills-flight.png" alt=""><figcaption><p>Who fills &amp; sees for a flight form: the PIC fills it in.</p></figcaption></figure>

**Mandatory** flight forms block the step until they are signed or a manager waives them with a reason: the **Dispatch** button and saving a new flight (*before dispatch* forms), the flight page (*before the flight* forms), or **Confirm**. **Skippable** ones are offered and can be skipped.

**Confirm** checks the preflight forms again, not only the post-flight ones. A flight cannot be confirmed (signed) while a mandatory *preflight*, *first flight of the day* or *before a solo flight* form that applies to it is still missing. This catches flights that got past dispatch without the form: a flight saved offline, a flight whose aircraft, flight type or training mission was changed after it was saved, or a flight dispatched before the form was attached. The confirm window lists the missing preflight forms above the post-flight ones, so the pilot can fill them in and sign them there, or a manager can waive them.

<figure><img src="../.gitbook/assets/custom-forms-confirm-preflight.png" alt="Post-flight signature window with the Before the flight section listing a mandatory preflight form not started, and Sign and confirm disabled"><figcaption><p>A flight that never had its preflight form signed: <strong>Sign and confirm</strong> stays off until the form is filled in and signed, or waived.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/custom-forms-dispatch-fill.png" alt="Before the flight section of the dispatch window with the daily inspection being filled in"><figcaption><p>A <em>before dispatch</em> form filled in and signed in the dispatch window. Dispatch stays off until every mandatory one is signed.</p></figcaption></figure>

What is never blocked:

* flights saved **offline** — the forms are offered on the device (see below) but saving is never held up. The flight still cannot be confirmed until its mandatory preflight forms are signed;
* flights already confirmed, imported flights and flights recorded from ADS-B;
* bookings made by staff for someone else, bookings created by Auto Pilot and copied weeks.

A form filled before the flight exists (for a new flight or a booking) is attached to the flight once it is saved or dispatched. The flight page lists its before-dispatch, before-the-flight and post-flight forms. The same form can be both preflight and post-flight: each is a separate copy.

### Booking forms

A form attached to **booking creation** is asked when a pilot or student books a flight for themselves — from self-booking, or from the schedule when they are on the booking's crew. A **mandatory** booking form must be signed before the booking is made; a **skippable** one can be skipped.

One copy covers everything booked in the same go: a booking repeated over several dates or a trip with several legs asks for the form once. The signed copy is attached to the booking and, once dispatched, to its flight.

### Filling flight forms offline

The app keeps a copy of your company's flight forms on the device, so preflight and post-flight forms can be filled in without signal:

* entering a **new flight offline**, the preflight forms that apply are offered before it is saved. You can fill them now or save the flight and fill them later;
* **confirming offline**, the post-flight forms are shown in the confirm window, and so are any preflight forms not yet signed on this device.

Answers, photos and PDFs stay on the device and are signed there. When the device is back online the flight is sent first, then its forms, then its confirmation, so the confirmation finds its forms already signed. The history of each copy notes that it was signed offline and when.

A form that is signed **with a password** can be filled offline but is signed once you are back online. Forms *before a solo flight* are only offered online.

If a mandatory preflight or post-flight form is still missing when an offline confirmation syncs, the confirmation is refused with the form named. The flight stays a draft; fill the form and confirm again online.

Forms for exams, first login, document downloads and certificates will be added in later releases.

## Responses

**Forms → Responses** lists every copy of a form: who it is about, its status, when it was started, submitted and due, and which required answers are still missing. The **Related to** column links to the record each copy belongs to: the flight, the booking, the student's enrolment (or the course, for a pre-entry form filled before enrolment) or the person. The same link is at the top of each filled copy.

Who gets the link: flights and bookings link for everyone who can see the copy, and the flight or booking page still applies its own access. Enrolment, course and person pages link for Compliance & Safety Managers and above (`user_group_id` ≤ 110); a student also gets a link to their own enrolment. Filter by status or name, open any copy, download a copy as a PDF from the PDF icon on its row, or export the list to Excel.

The Excel export has one row per copy and covers every copy matching the current filter, not only the page on screen. It has one column per question, with the question's full wording. When two questions share the same wording, the column header starts with the section title (for example *Credit PPL › Min. t. DL*). Uploaded files are listed by file name, and each part of the form that is signed has a *Signed by* and a *Signed at* column.

<figure><img src="../.gitbook/assets/custom-forms-responses-pdf.png" alt="Responses of the ATO entry assessment form with one submitted copy and the PDF icon at the end of its row"><figcaption><p>Responses of a form: status, dates, the record each copy belongs to and the PDF of each copy.</p></figcaption></figure>

| Status | Meaning |
| --- | --- |
| Requested | Sent to someone, not started yet |
| Draft | Started, not every part signed yet |
| Submitted | Every part signed |
| Skipped | A skippable pre-entry form was skipped |
| Waived | A manager waived a mandatory form, with a reason |

## Forms on a person's page

In **Flight Crew**, open a person and go to the **Manager Area** tab. The **Forms** box has two lists:

* **Filled in by this person**: copies they signed a part of, or started themselves. A form only sent to them appears here once they sign it.
* **Forms naming this person**: copies where a *Person* field names them, for example a disciplinary record about them or a report that lists them as a witness. Under each copy you see which field names them.

<figure><img src="../.gitbook/assets/custom-forms-pilot-profile.png" alt="Forms box in the Manager Area tab of a pilot, with a disciplinary record naming them as the person concerned"><figcaption><p>A disciplinary record that names this pilot as the person concerned.</p></figcaption></figure>

Click a copy to open it, or the PDF icon at the end of its row to download it as a PDF.

<figure><img src="../.gitbook/assets/custom-forms-person-box-pdf.png" alt="Forms box of a pilot with a PDF icon on each copy"><figcaption><p>Each copy in the Forms box can be downloaded as a PDF.</p></figcaption></figure>

The box lists only the copies you are allowed to see: form managers see them all, and other groups with access to the Manager Area see the copies their own access lets them open. The box appears only on plans that include custom forms.

## Forms on the dashboard

Every dashboard has a **Forms** widget with the five copies changed most recently. Click one to open it.

* Form managers see the latest copies from the whole company. **View more** opens **Home → Forms**.
* Everyone else sees the copies they filled in, signed or are about, plus copies of forms their group fills in or can view. A copy that still has a part for them to fill in is marked **To fill in**. **View more** opens **My forms**.

<figure><img src="../.gitbook/assets/custom-forms-dashboard-widget.png" alt="Forms widget on a manager's dashboard listing the latest submitted copies"><figcaption><p>The Forms widget on a manager's dashboard.</p></figcaption></figure>

The widget is hidden when there is nothing to show, and on plans that do not include custom forms.

## Retention

You can set how many months filled copies should be kept (Settings tab). The period is stored and shown with the form; automatic deletion is not active yet.

## Archiving and deleting

**Archive** a form you no longer use: it can no longer be started or requested, and it stops being required for enrolment. Filled copies stay. A form can only be **deleted** while nobody has filled it in or been asked to.
