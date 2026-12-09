---
audience: [managers, instructors]
plan: club
---

# New: you choose who manages, publishes and reviews the schedule

**December 2026** · Schedules

**Settings → Permissions** has a new section, **Schedule**. You now choose, per user type, who manages other people's bookings, who sees drafts on the schedule board, who publishes the schedule, who manages bookings from Review, who opens Review and who edits the duty roster.

***

### What changed

* **Six new permissions.** **Who can manage other people's bookings**, **Who sees drafts on the schedule board**, **Who can publish the schedule**, **Who can manage bookings from Review**, **Who can open Review** and **Who can edit the duty roster**. Each one says what it allows and lists the user types you can switch on or off.
* **Nothing changes until you change a switch.** To start with, every user type keeps what it does in the schedule today. The manager user types down to Crew Scheduling manage other people's bookings, publish, manage bookings from Review and edit the duty roster; the manager user types down to Trainings Manager see the drafts on the board; and the manager user types down to Chief Pilot open Review. Company Administrators and Operations Managers always have the six permissions.
* **FI Schedule Management stays where it is.** The switch in **Settings → Schedule** keeps working as before. While it is on, the user types it covers show ticked and locked in the new section, with a note naming the switch. To choose for them one by one, turn the switch off.

<figure><img src="../.gitbook/assets/company-settings-permissions-schedule.png" alt="The Schedule section of Settings → Permissions with its six permissions, each with a switch per user type"><figcaption><p>The Schedule section of Settings → Permissions, with FI Schedule Management off.</p></figcaption></figure>

### Let instructors book for their students

A school that wants its Flight Instructors to build the schedule, without the Flight Dispatchers and Chief Pilots that **FI Schedule Management** also covers, leaves the switch off and switches **Flight Instructor** on under **Who can manage other people's bookings** and **Who sees drafts on the schedule board**. Instructors then find **Edit** in the Schedule menu, book any student and see the drafts on the board. Publishing stays with Crew Scheduling and the managers: instructors do not get the **Publish** button, **Copy week**, **Auto Pilot** or **Clear week**. A new booking starts as a draft, and the drafts are published when the schedule is ready.

The instructors' availability calendar on the Schedules page is shown only while **FI Schedule Management** is on.

### Keep publishing with Crew Scheduling

An operator where only the schedulers publish switches off the other manager user types under **Who can publish the schedule** and leaves **Crew Scheduling** on. Those managers keep building bookings, but no longer see the publish buttons, **Copy week**, **Auto Pilot** or **Clear week**.

<figure><img src="../.gitbook/assets/company-settings-permissions-schedule-fi-on.png" alt="The Schedule section with FI Schedule Management on: Flight Dispatcher, Chief Pilot and Flight Instructor ticked with a lock under Who can manage other people's bookings, and Crew Scheduling, Flight Dispatcher, Chief Pilot and Flight Instructor ticked with a lock under Who sees drafts on the schedule board"><figcaption><p>With FI Schedule Management on, the user types it covers are ticked and locked.</p></figcaption></figure>

### Good to know

* **Give the two board permissions together.** Someone who manages other people's bookings without seeing drafts on the board sees only the published bookings there, and moves only their own.
* **A read-only Schedule Manager has no Actions menu.** For a user type switched off under **Who can manage other people's bookings**, the Schedule Manager is read-only, so **Kiosk mode** and **Print PDF** are not offered either, as on any read-only board.
* **Review follows its two permissions.** A user type switched off under **Who can open Review** no longer opens Review, Availabilities or Cancellations. One that opens Review without managing bookings from it sees the list read-only.
* **The duty roster has its own permission.** **Who can edit the duty roster** covers adding, changing and deleting assignments on the [Crew roster](../schedules/crew-roster.md) and in the **Work Schedule** of a base's page, and **Notify Crews**. A user type switched off there still sees the roster and downloads its PDFs.

Company Administrators and Operations Managers can open Company Settings and change permissions. The **Schedule** section is shown on the Club Essentials, Premium and Unlimited plans, which include the schedule.

***

See [Settings → Permissions](../company-management/company-settings/permissions.md#schedule-permissions) for each permission and the rules that always apply, and the [Schedule Manager](../schedules/schedule-edit-page.md#who-can-edit-the-schedule) and [Schedule Review](../schedules/schedule-review-page.md#access-levels) pages for what each user type sees. Integrations will find the new keys in the [Company API](../API/company.md#company-permissions) and the [Schedules API](../API/schedules.md#schedule-permissions).
