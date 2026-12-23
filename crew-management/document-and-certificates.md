---
description: Document library and alerting system
audience: [managers, pilots, students]
---

# Document & Certificates

Flylogs offers a feature called "My Certificates" which is a system to track and remind users about their important documents and certificates. This system is part of the [**Pilot Documentation Control System (PDCS)**](document-and-certificate-requirements.md) and it is available on each user's personal details edit page.&#x20;

Using "My Certificates", users can create various types of documents, attach files, and set deadlines for expiration.

"My Certificates" is on the home dashboard of **every user**, whatever their role and whether they fly or not: managers, the safety, HR, finance, training and crew-scheduling managers, dispatchers, instructors, pilots, cabin crew and mechanics. Staff who don't fly keep their own trainings and ratings there too. The "pilot documents required" warning is shown only to users who fly.

Managers can also keep these certificates up to date for other people. For flight crew, open the profile under **Flight Crew** and go to the **Qualifications** tab. For dispatchers, mechanics and other staff, open the profile under **Home > Staff** (available to the Company Administrator, Operations, Compliance & Safety and HR managers): its **Certificates** section lets them view, add, edit and delete that person's certificates and attach the document. Who can edit and who can delete someone else's certificates is set in [Settings → Permissions](../company-management/company-settings/permissions.md#certificates-permissions): to start with, the management roles up to Chief Pilot. Everyone else manages only their own. See [Who can edit whose documents](#who-can-edit-whose-documents).

### User Document Folder

Some staff papers have no expiry date to track: an employment contract, a copy of a passport, a course certificate. Keep them in the **User Document Folder** on the staff member's profile, the staff equivalent of the Flight Crew Document Folder on a pilot's **Qualifications** tab.

1. Go to **Home > Staff** and open the staff member.
2. Under **Certificates**, find the **User Document Folder** box.
3. Click **Upload**, or drag the files onto the box.

You can rename each file, give it an expiry date if it has one, and delete it.

<figure><img src="../.gitbook/assets/userDocumentFolder.png" alt="User Document Folder box on a staff profile with three files"><figcaption><p>The User Document Folder on a staff profile.</p></figcaption></figure>

Only the users who open **Home > Staff** see the folder: the Company Administrator, Operations, Compliance &amp; Safety and HR managers. The staff member the folder belongs to and other users don't see it. It is on every plan.

The **Comments** box on a certificate is for staff notes. Only management roles up to Chief Pilot see it and can write in it. Other users, including the certificate's owner, don't see the comments, and saving their own certificate leaves the comments as they are.

### Certificate types

Besides licences, class and type ratings, medicals, language proficiency, IDs and passports, you can file:

| Type | What it is | Expiry |
|---|---|---|
| MCC Certificate | Multi-crew cooperation course (FCL.735) | None |
| AUPRT Certificate | Advanced upset prevention and recovery training (FCL.745.A) | None |
| TRI Certificate | Type rating instructor | Filled in 3 years after the issue date; change it if your certificate says otherwise |
| CRI Certificate | Class rating instructor | Filled in 3 years after the issue date; change it if your certificate says otherwise |
| IRI Certificate | Instrument rating instructor | Filled in 3 years after the issue date; change it if your certificate says otherwise |
| SFI Certificate | Synthetic flight instructor | Filled in 3 years after the issue date; change it if your certificate says otherwise |
| MCCI Certificate | Multi-crew cooperation instructor | Filled in 3 years after the issue date; change it if your certificate says otherwise |
| STI Certificate | Synthetic training instructor: instruction on training devices for single-pilot aircraft | Filled in 3 years after the issue date; change it if your certificate says otherwise |
| TRE Certificate | Type rating examiner | The date printed on the certificate |
| FE Certificate | Flight examiner | The date printed on the certificate |
| CRE Certificate | Class rating examiner | The date printed on the certificate |
| IRE Certificate | Instrument rating examiner | The date printed on the certificate |
| SFE Certificate | Synthetic flight examiner | The date printed on the certificate |

Instructor and examiner certificates don't count as the pilot's class or type rating in the licence, rating and medical check. A flight type or a course can require any of them like any other certificate.

> Flylogs will send automatic expiration warnings, both to the user and the company managers.

### The expiration date Flylogs proposes

When you enter the issue date, Flylogs fills in the expiration date. It is a proposal: check it against the document, and type over it if the document says otherwise. The date you type is the one that is saved.

If your company works under **EASA** rules, medicals are proposed by the holder's age on the issue date (MED.A.045):

| Medical | Proposed validity |
| --- | --- |
| Class 1 | 12 months. From age 60, 6 months |
| Class 2 | Before 40, 60 months, and never past the 42nd birthday. From 40 to 49, 24 months, and never past the 51st birthday. From 50, 12 months |
| LAPL | Before 40, 60 months, and never past the 42nd birthday. From 40, 24 months |

A Class 1 is also limited to 6 months from age 40 for single-pilot commercial flights carrying passengers. Flylogs cannot know that, so type the date in that case.

The age comes from the **date of birth** in the person's profile. Without it, Flylogs proposes no date for these medicals and you type the one printed on the document.

Also under EASA rules, ratings (SEP, MEP, SET, type rating, IR, FI) and instructor certificates are proposed to the **last day of the month**: an SEP rating issued on 10 March 2026 is proposed until 31 March 2028.

In some countries microlight ratings do not expire: the pilot only needs recent experience. If your company's country is **Belgium, Canada, Croatia, Denmark, Estonia, France, Germany, Hungary, Latvia, Slovenia or Spain**, the expiration date is optional on ratings with **Aircraft category** **Microlight / ultralight**, and Flylogs proposes none. Enter a date only if the licence shows one: the rating is valid until then. Flylogs does not check the recent experience.

This does not include the microlight **instructor** rating, which expires in most of these countries. Enter the date printed on it.

In every other country, enter the expiration date of the microlight rating as usual.

{% embed url="https://youtu.be/Puba9spPksE" %}

<figure><img src="../.gitbook/assets/Screenshot 2023-04-18 at 19.50.45.png" alt=""><figcaption><p>Quick view of My certificates available to any Flylogs user.</p></figcaption></figure>

### Reading the document for you

{% embed url="https://youtu.be/yil5qknKvIU" %}

When you attach a PDF or a photo of the certificate (JPEG, PNG or WebP, up to 10 MB), press **Read the document**. Flylogs reads it and shows what it found: the certificate type, a short description, the issue date and the expiration date. Press **Apply to the form** to copy them into the form, check them against the document, and save as usual.

<figure><img src="../.gitbook/assets/ai-certificate-reading.png" alt=""><figcaption><p>A Class 2 medical read from its PDF, ready to apply.</p></figcaption></figure>

* **Nothing is saved until you press Save.** The reading only fills in the form, and you can change every field before saving.
* If you already picked a certificate type, Flylogs reads the matching entry. This helps with licences, which list several ratings, each with its own dates.
* A pilot licence usually has no expiry date of its own. The validity dates printed next to its ratings belong to the ratings, so add each rating as its own certificate.
* Flylogs warns you when the document is marked as a **specimen** or not valid, and when the name on it does not match the person whose profile you are filing it on.
* The button appears only while you are online, and anyone who can add the certificate can use it.

{% hint style="warning" %}
To be read, the document is sent to our AI processor, and Flylogs asks the processor not to store it. Medical certificates contain health data: if you would rather not send them, type the dates by hand as before. The file is only sent when you press **Read the document**.
{% endhint %}

### Type ratings: aircraft covered

{% embed url="https://youtu.be/js2au78NTM4" %}

A type rating applies to specific aircraft types, and so do the TRI and TRE certificates built on it. When you add or edit a **Type Rating**, **SET Rating**, **TRI Certificate** or **TRE Certificate**, the **Aircraft covered** section lets you choose the aircraft models it covers. One rating can cover several models: an A320 family rating covers the A319, A320 and A321.

* The models your company flies are listed under **Your fleet**. Click one to add it.
* For any other model, choose the manufacturer, then the model. You can add models from several manufacturers.
* Remove a model with its ×.

<figure><img src="../.gitbook/assets/type-rating-aircraft-form.png" alt=""><figcaption><p>An A320 family type rating covering the A319, A320 and A321.</p></figcaption></figure>

The models appear under the certificate in the certificate list:

<figure><img src="../.gitbook/assets/type-rating-aircraft-list.png" alt=""><figcaption><p>The aircraft covered, listed under the type rating.</p></figcaption></figure>

#### SET class ratings

The single-engine turbine (SET) rating is a class rating, but each aircraft has its own: PC12 SET, TBM SET, PA46 SET, Cessna SET. A pilot holds one per aircraft and revalidates each on its own. So file each one as its own **SET Rating**, write the rating in **Certificate Description** as it is printed on the licence, and choose the aircraft it covers.

<figure><img src="../.gitbook/assets/set-rating-aircraft-form.png" alt=""><figcaption><p>A PC12 SET class rating covering the Pilatus PC-12. The expiration date is filled in 2 years after the issue date.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/set-rating-aircraft-list.png" alt=""><figcaption><p>The SET rating in the certificate list, with the aircraft it covers.</p></figcaption></figure>

SET ratings already on file keep working as before. Open each one and add the aircraft it covers when you want Flylogs to check the crew of those aircraft. Each SET rating is reminded on its own: renewing the PC12 SET does not stop the reminders of a TBM SET that is about to expire.

The other class ratings (SEP, MEP) cover every aircraft of the class, so they carry no aircraft models.

Other certificate types don't carry aircraft models. If you change a type rating or an SET rating to another type, its models are removed when you save. Deleting the certificate deletes its models too.

**Who can change them:** the same people who can edit the certificate. Anyone who can see the certificate list also sees the models.

An aircraft can [require a class or type rating](../aircraft/type-rating-requirement.md). Its crew is then checked against these links when the aircraft is booked or dispatched, so keep them up to date.

When an instructor flies a training mission, Flylogs keeps a copy of their certificates on the student's mission record. For a TRI, TRE, type rating or SET rating, that copy includes the aircraft covered on the day.

### Licences and ratings: aircraft category

Every licence and rating also says which category of aircraft it is for: aeroplane, helicopter, gyroplane, powered-lift, glider, balloon, airship or microlight. Choose it in **Aircraft category** when you add or edit the certificate. Licences and ratings filed before this setting existed are aeroplane ones, so set your helicopter pilots' licences and ratings to **Helicopter**.

<figure><img src="../.gitbook/assets/aircraft-category-certificate-form.png" alt="Edit Certificate: a Licence with Aircraft category Helicopter"><figcaption><p>A helicopter licence.</p></figcaption></figure>

Flylogs uses it to keep pilots on aircraft of their category when they are booked, self-book, are planned by Auto Pilot or are dispatched. See [Aircraft category](../aircraft/aircraft-category.md).

### Medical limitations

{% embed url="https://youtu.be/XtV2CPYxAl0" %}

A medical certificate can carry one or more **limitations**: correction for vision, valid by day only, valid only without passengers, and so on. Flylogs records them with the medical, so whoever dispatches the pilot's flights can see them.

When you add or edit a medical, the **Limitations** section lists the ones on file. Add another with **Add a limitation…**, or remove one with its ×. Limitations whose wording matters (SSL, TML, OAL) get a field for the text written on the certificate.

If you use **Read the document**, Flylogs also reads the limitations printed on the medical, written as codes or in words, and lists them with the rest of what it read.

<figure><img src="../.gitbook/assets/medical-limitations-reading.png" alt=""><figcaption><p>What was read from the medical, including its three limitations.</p></figcaption></figure>

**Apply to the form** adds them to the form. As always, nothing is saved until you press **Save**.

<figure><img src="../.gitbook/assets/medical-limitations-read.png" alt=""><figcaption><p>After Apply: each limitation with its meaning, and SSL with the wording from the certificate.</p></figcaption></figure>

Saved limitations appear under the medical in the certificate list. Hover over a code to see its meaning.

<figure><img src="../.gitbook/assets/medical-limitations-list.png" alt=""><figcaption><p>The limitation codes under the medical in the certificate list.</p></figcaption></figure>

Whoever dispatches a flight the pilot crews sees the limitations too, with a warning when the flight goes against one:

<figure><img src="../.gitbook/assets/medical-limitations-dispatch.png" alt=""><figcaption><p>At dispatch: the PIC's medical is valid only without passengers, and the flight carries two.</p></figcaption></figure>

Limitations belong to the medical they are printed on. When the pilot files a renewed medical and the old one expires, the old limitations stop applying, and the new medical brings its own. Deleting a medical deletes its limitations.

The codes are the ones in EASA AMC2 MED.B.001:

| Code | Limitation |
|---|---|
| TML | Limited period of validity of the medical certificate |
| VDL | Valid only with correction for defective distant vision |
| VML | Valid only with correction for defective distant, intermediate and near vision |
| VNL | Valid only with correction for defective near vision |
| CCL | Correction by means of contact lenses |
| VCL | Valid by day only |
| RXO | Specialist ophthalmological examination(s) |
| SIC | Specific medical examination(s) |
| HAL | Valid only when hearing aids are worn |
| APL | Valid only with approved prosthesis |
| AHL | Valid only with approved hand controls |
| OML | Valid only as, or with, a qualified co-pilot |
| OCL | Valid only as a qualified co-pilot |
| OSL | Valid only with a safety pilot and in aircraft with dual controls |
| OPL | Valid only without passengers |
| ORL | Valid only with a safety pilot if passengers are carried |
| OAL | Restricted to demonstrated aircraft type |
| SSL | Special restriction(s) as specified |

**Who sees them:**

* **In the certificate list:** the pilot, Flight Instructors, and the user types that can edit other people's certificates (to start with, the Chief Pilot and the managers of the company; see [Settings → Permissions](../company-management/company-settings/permissions.md#certificates-permissions)). Colleagues who open the pilot's profile read-only see the certificates but not the limitations.
* **At dispatch:** the crew of that flight (PIC, SIC, supervisor) and staff who can dispatch any flight (user group 150 and below). RXO and SIC are follow-up examinations, so they are not shown at dispatch. See [Flight Dispatch Function](../schedules/flight-dispatch-function.md#crew-medical-limitations).

**Who can change them:** the same people who can edit the certificate.

### Licences: ratings and language proficiency

A pilot licence lists several ratings and endorsements, each with its own validity: class or type ratings, instrument, instructor and night ratings, and language proficiency. When you read a licence with **Read the document**, Flylogs lists them under **Ratings on this licence**:

* a rating you already have on file is **updated** with the new validity (useful after a revalidation, when the examiner has signed a new entry on the licence). Its previous validity is kept in the [certificate history](#renewals-and-certificate-history) as a renewal;
* a rating you don't have yet is added as a **new certificate**.

Untick any line you don't want, then press **Add or update certificates**. They are saved straight away, one certificate each. The licence itself is still filed with the form's **Save**.

<figure><img src="../.gitbook/assets/ai-licence-ratings.png" alt=""><figcaption><p>A licence read: profile details to update, and its five ratings, one already on file.</p></figcaption></figure>

**Language proficiency** is a certificate type of its own. Its name holds the language and level (for example *English — Level 4*) and its expiry is the one on the licence. Under EASA FCL.055, level 4 is valid for 4 years and level 5 for 6 years, and level 6 does not expire. It doesn't count towards the licence, rating and medical checks, but a flight type can require it like any other certificate.

### Passport, ID and licence details for the GenDec

When the document read is a passport, an ID card or a licence, Flylogs also offers to **update the profile** with what the [General Declaration (GenDec)](../flights/flight-records.md#gendec-export) prints for the crew: the passport or ID number, the licence number, the nationality (as the three-letter code passports use, such as ESP or GBR) and the date of birth. Only the fields that differ from the profile are listed, each with its current value. Untick what you don't want and press **Update profile**.

Who can update what is the same as in the profile forms:

* on **your own profile**: nationality, date of birth and licence number. The passport number only for user group 150 and below (managers and the Chief Pilot);
* on **someone else's profile**: user groups 150 and below.

### Renewals and certificate history

A certificate stays one entry, but Flylogs keeps what it was before every change. When the issue date, expiry date, type, description, status, comments, medical limitations or aircraft covered change, the previous values are kept as a **revision** of the same certificate, together with:

* what each field was and what it became;
* the files that were attached at that moment;
* who made the change and when.

Deleting a certificate keeps its last state, and its files, the same way. History starts with the first change made after November 2026: values overwritten before then cannot be recovered.

#### Renewal or correction

When you change the dates of a certificate already on file, the form asks what the change is:

* **A renewal or revalidation**: the previous period was genuine. It is kept and still counts as valid for the dates it covered (see [Certificates on a date](#certificates-on-a-date)).
* **A correction of a typing mistake**: the previous dates were wrong. They are kept on record but never count as valid.

Flylogs pre-selects the answer from the dates: a later expiry, or a later issue date without an earlier expiry, is a renewal; anything else is a correction. Change it if it is wrong. Ratings updated from a licence reading are saved as renewals when their expiry moves later.

<figure><img src="../.gitbook/assets/cert-renewal-question.png" alt=""><figcaption><p>A medical renewed: the dates changed, so the form asks whether it is a renewal or a correction. The file of the previous period is locked.</p></figcaption></figure>

#### Files and the period they belong to

Every file attached to a certificate is kept, not only the newest one. Every certificate with a file shows a files button (<i class="fa fa-paperclip"></i>) with their number, next to the history button, even when it has only one. It opens the files newest first, the current one marked, each labelled with what it evidences:

* **Current, to** the expiry: the file belongs to the certificate as it is now.
* **Previous, to** the expiry: the file belongs to an earlier validity period.
* **Uploaded** the date, **period not recorded**: the file was attached before certificate history began (November 2026), so Flylogs does not know which period it was filed against and does not claim one. Its upload date and time are shown instead.

Each file also says **when it was uploaded**, to the minute, and **who uploaded it**: the certificate holder, or the manager or instructor who filed it for them. Times are in your company's timezone and date format. If the person who uploaded the file no longer has a Flylogs account, only the date and time are shown.

<figure><img src="../.gitbook/assets/cert-files-list.png" alt="The certificate list: A320+IR with three files, Class 1 with one file, SE with two files and one earlier revision"><figcaption><p>The certificate list: the files button shows on every certificate with a file, Class 1 included with its single file.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/cert-files-modal.png" alt="Files of the A320+IR rating: the current file uploaded by Training Manager, and two older files uploaded by Flylogs Support whose period was not recorded"><figcaption><p>The files of an A320+IR rating, each with its upload date, time and who uploaded it.</p></figcaption></figure>

Files of a previous validity period are records, so they are locked (<i class="fa fa-lock"></i>) and **cannot be deleted** by anyone. A file attached during the current validity period can be deleted, for example when it was attached to the wrong certificate.

Files whose period was not recorded can be deleted unless your company keeps them: a manager turns on **Keep certificate files whose period was not recorded** in the company settings, [Flight Crew tab](../company-management/company-settings/pilots.md#documentation-compliance). With it on, they are locked like the files of a previous period.

##### Entering the period of an older file

If you know which period an older file covers (you hold the paper, for example), you can enter it. Open the certificate with the edit button, find the file marked **period not recorded** and press **Set period**. Enter the issue and expiry dates the file evidences and **Save** the certificate.

<figure><img src="../.gitbook/assets/cert-file-period-edit.png" alt=""><figcaption><p>Edit Certificate: three files with a period entered, one being entered, and one still not recorded.</p></figcaption></figure>

The file is then labelled **Current** when the dates you entered are the certificate's dates now, otherwise **Previous**, and shows who entered the period and when. To fix a mistake press **Change period**: the new entry replaces the label, and the earlier one stays on record. **Clear period** sets the file back to not recorded. Entering a period does not change whether the file can be deleted.

Only files attached before certificate history began can have their period entered. The period of a file attached since then is recorded automatically and cannot be changed. Anyone who can edit the certificate can enter periods: the certificate holder, when they can edit their own certificates, and the user types that can edit other people's certificates.

#### Viewing the history

A certificate with earlier revisions shows a history button (<i class="fa fa-clock-rotate-left"></i>) with the number of revisions. It opens them newest first: the validity each one had, whether it was replaced by a renewal, corrected, edited or deleted, the old and new value of each field, its files, who changed it and when.

<figure><img src="../.gitbook/assets/cert-history-modal.png" alt=""><figcaption><p>The previous period of a Class 1 medical: replaced by a renewal on 3 June 2026, with the file filed against it.</p></figcaption></figure>

**Who sees it:** everyone who can see the certificate. Medical limitations in the history follow the same rule as on the certificate: only the certificate holder, Flight Instructors and the user types that can edit other people's certificates. External auditors (group 250) see the history but cannot open the files.

### Automatic Alerting

Flylogs highlights documents in orange and starts emailing the user when the document's expiration date approaches. How early depends on the type of document:

* Medical certificates (any class, including LAPL): 45 days.
* Licences, ratings (class, type, IR, night, FI and the rest), language proficiency, instructor and examiner certificates, and training certificates: 90 days.
* IDs: 6 months.
* Passports: 1 year.

Once inside that window, a reminder email goes out **every two weeks** (on the 1st and the 16th of the month). If the document is not renewed in time, the reminders carry on for **one month after it expired**, now saying it has expired, and then stop.

<figure><img src="../.gitbook/assets/certificateExpiryEmails.png" alt=""><figcaption><p>The reminder before expiry (left) and after it (right).</p></figcaption></figure>

Reminders stop as soon as the user **renews the document**, whether by editing its expiration date or by uploading the new certificate as a new document: a newer medical of any class replaces the old one, a class rating, IR, FI or other single rating is replaced by a newer one of the same kind, and a type rating, SET rating, licence or training certificate by a newer one with the same name. Documents without an expiry date (logbook, MCC, AUPRT, other documents) and revoked documents are never reminded. The user must have a confirmed email address and alerts turned on in their notification preferences.

### Who can edit whose documents

Two permissions in [Settings → Permissions](../company-management/company-settings/permissions.md#certificates-permissions) decide who looks after other people's documents:

* **Who can edit other people's certificates**: add a certificate to someone else's profile, change it and its files. To start with, the managers of the company and the Chief Pilot. Your company can also switch it on for Flight Instructors, so they keep their students' documents up to date.
* **Who can delete other people's certificates**: delete a certificate from someone else's profile. It starts with the same user types and can also be switched on for Flight Instructors.

Company Administrators and Operations Managers always have both. Everyone else manages only their own documents: they can open a colleague's profile, but the documents are read-only there (external auditors are read-only everywhere).

Company administrators can also turn off **Allow crew to edit their certificates** in [Settings → Flight Crew](../company-management/company-settings/pilots.md#documentation-compliance), leaving document filing to the managers. While it is off, Flight Instructors, Theory Knowledge Instructors, Captains, pilots, students, cabin crew, specialists and mechanics cannot add, change or delete their own certificates or their files, on the web and in the Flylogs mobile apps. Company Administrators, Operations Managers and the user types from Compliance & Safety Manager down to Chief Pilot keep their own, and so do Flight Instructors when your company has switched them on under **Who can edit other people's certificates**.

> A document always stays on the profile it belongs to. Editing someone else's document never moves it to the editor's profile.

### Manager alert and audit tools

Company managers have an overall view of all documents and upcoming expirations. On top of that, company administrators can activate extra settings in the company settings to block users without the proper licence/rating/medical from flight schedules.

<figure><img src="../.gitbook/assets/Screenshot 2023-04-18 at 20.12.22.png" alt=""><figcaption><p>Manager home page</p></figcaption></figure>

### Pilot audit tool

All company managers have access to the pilot audit tool (**Flight Crew > Audit**) which allows a quick view of all pilot certificates and training courses: how many people have expired certificates or certificates expiring within 45 days, which types have expired, how recently each person flew, and per person the certificates with their expiry and the active training courses.

<figure><img src="../.gitbook/assets/pilots-audit-page.png" alt=""><figcaption><p>The pilot audit tool, here showing certificates as they stood on 22 December 2025.</p></figcaption></figure>

#### Certificates on a date

Pick a day in **Certificates on** to see each person's certificates as they stood on that day, for example to show an inspector what a student held on a past date. For each certificate Flylogs takes the current values when they covered that day, otherwise the kept revision that did. A revision replaced as a **correction** never counts. Expiry colours and remaining days are counted from the chosen day, and a certificate that had already expired by then is shown in red. A small history icon marks a value taken from a revision, and a certificate deleted since is struck through. Clear the date (<i class="fa fa-xmark"></i>) to go back to today.

The list of people is still today's (active users of the company), and the dates come from the certificates themselves, not from when they were entered: a medical filed today with last year's issue date counts for last year.

<figure><img src="../.gitbook/assets/pilots-audit-on-date-filter.png" alt=""><figcaption><p>Certificates on 22 December 2025.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/pilots-audit-on-date-row.png" alt=""><figcaption><p>On that day the Class 1 medical was the previous period, valid to 16 June 2026 (history icon).</p></figcaption></figure>

The same answer is available per person in the API: `GET /pilots/certificates/{userId}.json?on=YYYY-MM-DD` (see the [Pilots API](../API/pilots.md)).
