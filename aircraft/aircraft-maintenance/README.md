---
description: Track and store all aircraft maintenance details
audience: [managers, mechanics]
plan: club
---

# Aircraft maintenance

[Flylogs](https://www.flylogs.com/) provides you with a straightforward tool to store information on any past or future maintenance jobs that affect your aircraft. This tool enables better communication throughout your company and improves situational awareness for your crew, flight scheduling, and aircraft mechanics.&#x20;

Future maintenance windows will automatically block the scheduling agenda of the plane, and after the maintenance is performed and the **CRS** maintenance record is signed, the information will remain stored in the aircraft maintenance logs for ever.

{% embed url="https://youtu.be/6Hc34iPcDZ0" %}

Each maintenance job, can have as many work orders as neccesary. You can link files, comments and Inventory items to each of the work orders. The list below, shows all maintenance jobs along with location information, CRS status, pending Work Orders, timeframes and job expiration dates.

A job can also gather **several [aircraft reports](aircraft-reports.md)** — so the defects reported over a run of flights are all cleared in one visit. Signing the CRS closes every report attached to the job.

<figure><img src="../../.gitbook/assets/maintenanceJobs.png" alt=""><figcaption><p>List of all company maintenance jobs.</p></figcaption></figure>

### Maintenance edit form

If we had this maintenance previously planned, we will not need to create a new one.

Open the maintenance, or create a new one, and enter the data of the job.

**Make sure you specify correctly this 4 key elements:**

* Start and Finish date time of the job (past or future)
* Maintenance descriptive job name
* Airframe hours at the time of the job is done
* Validity flight hours
* If you have a CRS file or any inportant file to attach to the maintenance, you can upload it!<br>

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption><p>Form to create new maintenance jobs or windows</p></figcaption></figure>

#### **For already performed maintenance jobs:**

Once the work is done, sign the **CRS** (Certificate of Release to Service). Signing the CRS activates the remaining flight time counter and the associated warnings to pilots. See [Signing the CRS](#signing-the-crs) below for the full process.

#### **Future maintenance windows:**

You can schedule future maintenance jobs. Select a future date for start/finish and Flylogs will automatically block this aircraft schedule for the selected date range.

In this case, there is no need to specify a validity period, you can do this once the maintenance has been performed and the **CRS** has been signed.

Read more about [scheduled maintenance windows](schedule-maintenance-windows.md).

<figure><img src="../../.gitbook/assets/Screenshot 2023-04-23 at 11.53.10.png" alt=""><figcaption><p>Future maintenance windows block the aircraft schedule.</p></figcaption></figure>

### Signing the CRS

The **CRS** (Certificate of Release to Service) records that the maintenance work has been completed and that the aircraft is released back to service. Signing the CRS is now a deliberate, password-protected action that captures **who** signed and **when**, replacing the old "CRS signed" checkbox.

{% hint style="info" %}
**Who can sign:** only users with the maintenance management role (typically your TMA / maintenance staff) can sign the CRS, edit it, or sign an inspection. Pilots and other staff can view the CRS status but cannot sign.
{% endhint %}

To sign the CRS:

1. Open the maintenance job and choose **Sign CRS** from the actions menu. The job must have a **start date set, and that start date must be in the past** — you cannot release a job to service before its work has started.
2. Record the **airframe hours** and **landings** at the time the job was completed.
3. Set the **validity period** for the next maintenance window. You can combine any of:
   * **Flight hours** — hours of flight after which the next check is due.
   * **Landings** — number of landings after which the next check is due.
   * **Fixed date** — a calendar date/time on which the CRS expires. After this date the aircraft cannot be scheduled until a new CRS is signed (or this job's fixed date is edited). Use it only for a real calendar expiry (an ARC, an annual inspection…). For hour- or landing-based checks leave it unset and rely on **Flight hours** / **Landings**: a fixed date set to the _estimated_ next-check day silently grounds the aircraft in the schedule from that day on. The schedule shows the responsible job and links back here when it refuses a booking.
4. Attach any supporting **documents** (the CRS file itself, work reports, etc.).
   * With the [technical log](../technical-log.md) on, the window also asks for the **Release reference**: who released the aircraft, such as the Part-145 approval number of an external organisation or the licence number of the certifying staff. It is printed on the technical log. It is optional, and required when your company is a **CAMO / Part-M operator** (Settings → Aircraft).
5. Confirm with your **password** and tick the certification statement:\
   _"I confirm the information above is accurate and certify that the work described has been completed in accordance with the applicable regulations."_

Once signed, the job displays the **CRS Signed By** name and date, the remaining flight-time counter becomes active, and the maintenance record is stored permanently in the aircraft logs.

To correct a signed CRS, use **Edit CRS** from the same menu and re-confirm with your password. Note that re-signing the CRS invalidates any previous inspection signature (see below).

### Signing an inspection

After the CRS is signed, a separate **Sign Inspection** signature can be recorded as an independent verification that the maintenance job has been inspected. This is optional and distinct from the CRS signature.

To sign an inspection:

1. Open a job whose **CRS is already signed** and choose **Sign Inspection** from the actions menu.
2. Confirm with your **password** and tick the certification statement.

The job then displays **Inspected by** with the inspector's name and date. Both the CRS signer and the inspector appear on the printable job card.

{% hint style="warning" %}
Re-signing or editing the CRS clears any existing inspection signature, because the inspection refers to the state of the job at the moment it was signed. Sign the inspection again after editing the CRS if it is still required.
{% endhint %}

### Maintenance validity tracker

Once a maintenance is performed and you or your mechanic [signs the **CRS**](#signing-the-crs), Flylogs will keep track of the aircraft flight time available for the next maintenance window.



As example taken from the first screenshot on this page, the aircraft airframe was at **84:39** and the validity of the maintenance is **50 hours**.\
**Flylogs will SUM the airframe hours of the last CRS with the entered validity flight hours.**

So the aircraft will have potential to fly until **134:39 hours**. **Remember to sign the CRS so the validity period takes effect.**<br>

Flylogs displays this information in your aircraft page and also in your manager home page:

![](../../.gitbook/assets/aircraftMaintenacneDetail.png)

### Which job each reminder comes from

A maintenance job counts down its interval only while it is the **latest** of its kind. When a newer job of the same check is signed, the older one becomes history. Flylogs decides what "the same check" means like this:

* **Jobs linked to an item of your [maintenance plan](maintenance-plans.md)** belong to that item. Only the item's latest signed job counts, with the item's own interval when the job carries none. A job named exactly like a plan item (case and spaces aside) belongs to it too.
* **Jobs not linked to any plan item** are tracked together, as **one** recurring check. The most recently signed of them drives the reminder for all of them, whatever their names.

On the aircraft's **Maintenance** tab, the second group is shown as **Not linked to a maintenance plan**. The job that drives its reminder carries the countdown bar and says so: *Newest job not linked to a plan item: it drives the reminder for all of them.*

<figure><img src="../../.gitbook/assets/mx-jobs-not-linked.png" alt="Maintenance tab: a suggestion to link three older 100 hr jobs to the plan item 100-Hour Inspection, and the group of jobs not linked to a maintenance plan, whose newest job shows 22.4 h remaining with Stop tracking and Link to plan buttons"><figcaption><p>Older jobs not linked to the plan, the suggestion to link them, and the job that drives their reminder.</p></figcaption></figure>

This matters when the plan was set up after some jobs were already recorded. Old jobs typed by hand ("50 Hour", "50 hr", "Annual"…) are not linked to the plan, so they keep reporting a reminder of their own next to the plan's valid checks. Deleting the job that shows the reminder does not help: the previous one simply takes its place. Use one of the options below instead.

#### Link older jobs to the plan item

* When older jobs have a name that looks like a plan item ("100 hr" and "100-Hour Inspection", "50 Hour" and "50h Check"), the Maintenance tab suggests it: **Older jobs that look like "…"**, with the list of jobs and a **Link them to the plan** button. After linking, only the plan item's latest job counts.
* To link a single job, open it with the pencil (or **Link to plan** under its countdown) and choose the item in **Counts as**. Choose **Not part of the maintenance plan** to unlink it.

Linking only changes which check the job belongs to: its dates, readings, CRS and work orders stay as they are.

<figure><img src="../../.gitbook/assets/mx-edit-tracking.png" alt="Tracking section of the job form: Counts as, set to Not part of the maintenance plan, and the Stop tracking this job's interval checkbox"><figcaption><p>The <strong>Tracking</strong> section of the job form.</p></figcaption></figure>

#### Stop tracking a job's interval

**Stop tracking** keeps a job in the aircraft's maintenance history but its hours, landings and expiry no longer raise any reminder. Use it for a check that no longer applies, instead of deleting a signed record. As the newest job of its group it still replaces the older ones, so stopping it silences the whole group.

* On the Maintenance tab, the **Stop tracking** button appears under the countdown of a job not linked to a plan item when it is due soon or overdue.
* In the job form, tick **Stop tracking this job's interval** (untick it to track it again). On the job page, a stopped job shows **Not tracked**, with a **Track again** button.
* Stopping the latest job of a **plan item** stops that whole item until a new job of it is signed. It is only offered in the job form, so it is never done by accident.

Deleting a signed job now warns that it removes the job from the aircraft's maintenance history, and offers **Stop tracking instead**.

<figure><img src="../../.gitbook/assets/mx-delete-signed-job.png" alt="Delete this maintenance job? dialog with a warning that the job is signed off and a Stop tracking instead button"><figcaption><p>Deleting a signed job offers to stop tracking it instead.</p></figcaption></figure>

#### Plan items with no signed job yet

Flylogs counts a plan item's interval from its last signed job. An item assigned to the aircraft that has never been signed off is not tracked at all. The **Maintenance Plans** card on the aircraft marks it **Not tracked yet: no signed job**, with **Record when it was last done**, which opens a new job for that item. Sign its CRS with the readings of the last time the work was done, and the item is tracked from then on.

<figure><img src="../../.gitbook/assets/mx-plan-not-started.png" alt="Maintenance Plans card with the 200h Check marked Not tracked yet: no signed job, and a Record when it was last done link"><figcaption><p>A plan item that has never been signed off.</p></figcaption></figure>

#### Annual inspections are calendar items

An annual inspection is usually valid for 12 months, not for a number of flight hours. When you sign or edit the CRS of a job whose name reads like an annual inspection or an airworthiness review, the **Validity Period** suggests it: **Set 12 months** fills **CRS valid until** 12 months after the job. Untick **Flight Hours** if the inspection has no hours limit.

<figure><img src="../../.gitbook/assets/mx-crs-annual-hint.png" alt="Edit CRS window: Validity Period with the suggestion An annual inspection is usually valid for 12 months from its sign-off and a Set 12 months link"><figcaption><p>The 12-month suggestion for an annual inspection.</p></figcaption></figure>

#### The overdue counter

The **Overdue** counter at the top of the Maintenance tab counts the open jobs past their date, the signed jobs whose interval the aircraft has already flown past, and the item the [next maintenance forecast](next-maintenance-forecast.md) reports as overdue. A job whose tracking you stopped is not counted.

{% hint style="info" %}
**Who can do this:** linking jobs to the plan, stopping and restarting tracking, and recording a plan item's last job are available to the roles that edit maintenance jobs (**Company Administrators, Operations Managers, Compliance & Safety Managers and Mechanics**) and to the aircraft's manager. Everyone who can see the aircraft's maintenance sees which job each reminder comes from. Maintenance needs a **Club**, **Premium** or **Unlimited** subscription.
{% endhint %}

### Flight time maintenance due warning

Every time a new flight is created, Flylogs will check the aircraft maintenance period. If the remaining hours are less than the entered flight hours, an error will be triggered alerting the flight crew of the aircraft´s upcomming maintenance.

This message is an advisory, and the crew has the option to by-pass it.

<figure><img src="../../.gitbook/assets/maintenanceOverDueMessage.png" alt="Aircraft maintenance required advisory message"><figcaption></figcaption></figure>

### Installed parts

The aircraft page also lists the parts installed on the aircraft, with their release document, installation date, life left and expiration. See [Inventory](inventory.md#installed-parts-on-the-aircraft-page).

### Maintenance prediction

Flylogs will now predict based on previous maintenance records and aircraft utilization, when the next maintenance action will be required.

<figure><img src="../../.gitbook/assets/predictiveMaintenanceWindow.png" alt=""><figcaption></figcaption></figure>

The prediction will appear as a date below the NEW MAINTENANCE button. It is a logarithmic prediction based on the aircraft's trends and historical data. The prediction will be shown only if there is previous maintenance and the aircraft has logged more than 50 flight hours. Predictions more than 180 days away will not be displayed.
