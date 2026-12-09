---
description: Receive directly into Flylogs your pilots availability
audience: [pilots, instructors, managers]
plan: club
---

# Pilot availability records

My availability tool allows your pilots to store their flight availability records on Flylogs so you can schedule flights according to this information.

The tool is available for any pilot or company user with pilot functions enabled and can be accessed from the pilot dashboard using any desktop computer or smartphone browser.

Managers read everyone's availability on the **Pilot availabilities** page (**Schedule → Availabilities**). It is for the user types switched on under **Who can open Review** in [Settings → Permissions](../company-management/company-settings/permissions.md#schedule-permissions): to start with, Company Administrators, Operations Managers and the management roles down to Chief Pilot. Availability is part of the schedule, on the Club Essentials, Premium and Unlimited plans.

***

### Access to the tool

You will find a **My Availability** button both in your pilot dashboard (home page) and in the Schedules section.

![](../.gitbook/assets/martha-availability.png)

Every pilot has 2 main options in their availability management page:

* An option to enable the ALWAYS AVAILABLE option.
* A big text box to input any comments for the roster manager
* A big calendar, that will be enabled if the ALWAYS AVAILABLE is not checked. This is the calendar that just by click and dragging, the pilot can mark the availability for any future dates.<br>

Availability slots can be more than 24 hours long, so the pilot can easily mark 1 hours, or full days as available.



#### Example

You can click on Monday 10am, and drag the mouse to Thursday 5pm, creating a single slot of availability — marked Available, Not Available, or Maybe.

![](../.gitbook/assets/martha-availability-grid.png)

> The system allows to mark my self as I am always available or choose the desired time frames with 30 minute accuracy.\
> Additionally, just underneath the I am always available option, the pilot can enter some comments for the Roster Manager.

***

### How to enter custom time frames

To be able to select customized time frames, first disable the **I am always available** option. You will notice how all the green chunks disappear and you can click on the calendar.

{% embed url="https://youtu.be/9TzFRb1zU7I" %}

{% hint style="info" %}
If you are using a touch device (tablet or a smartphone), note that you need to tap and hold on the desired time, then drag to the desired finish time and release.
{% endhint %}

***

### Missing or expired documents

Availability only tells your scheduler when you are free, so your documents never stop you from publishing it. If your company has **Require pilot documentation** switched on and your licence, rating or medical is missing or expired, the page shows a reminder at the top, but the calendar and the **I am always available** switch keep working and the availability you already published stays in place.

<figure><img src="../.gitbook/assets/availability-missing-documents.png" alt="My Availability page with a yellow Certificates missing or expired reminder above an editable weekly calendar"><figcaption><p>Missing documents show a reminder; the calendar stays editable.</p></figcaption></figure>

Your documents are checked where they matter, on the date of each flight:

* when you book a flight yourself, see [Self-scheduling](self-scheduling.md);
* when a manager assigns you to a booking, or [AutoPilot](auto-pilot.md) proposes crew;
* when the flight is dispatched, see [Flight dispatch](flight-dispatch-function.md);
* against the certificates each [flight type](../flights/flight-types.md) requires for every seat.

Keep your certificates up to date on your profile so those checks pass. See [Documents & Certificates](../crew-management/document-and-certificates.md).

***

### Require confirmed availability

By default, when a manager assigns crew to a booking, Flylogs only blocks a pilot who has marked that time as **Not available**. A pilot who has not entered anything can still be selected.

If your pilots have changing rosters and should only be scheduled when they have said they are free, turn on **Require confirmed availability** under **Company settings > Schedule**. The option is off by default, so nothing changes until you enable it.

![](../.gitbook/assets/require-availability-setting.png)

When it is on, a pilot or instructor can only be assigned to a booking if at least one of these is true for the whole time frame:

* They marked the time as **Available**, or they have **I am always available** switched on.
* They are on **Duty** or **Standby** in the base roster.

Pilots who marked **Maybe**, **Not available**, or who submitted nothing appear greyed out in the crew selector and cannot be chosen. The restriction is also enforced when the booking is saved, so it cannot be bypassed.

![](../.gitbook/assets/require-availability-crew-selector.png)

> Pilots with a red dot have not confirmed their availability for the selected time frame and cannot be chosen. The green dot marks a pilot who is available.

{% hint style="info" %}
Pilots booking themselves (self-booking) are not affected. When editing an existing booking, only crew who are newly added, or whose time frame changed, are checked.
{% endhint %}

{% hint style="info" %}
The availability of the next 7 days is kept on your device, so the Pilot availabilities page can still be read without a connection. See [Schedules and classes offline](offline-schedules-and-classes.md).
{% endhint %}
