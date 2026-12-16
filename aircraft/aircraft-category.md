---
description: >-
  Keep pilots on aircraft of a category their licences and ratings cover:
  aeroplane pilots out of helicopters, and the other way round.
audience: [managers, pilots]
---

# Aircraft category

Each licence and rating says which category of aircraft it is for, and each aircraft has a category. When a pilot's licences and ratings are all for another category than the aircraft, Flylogs does not book them on it: an aeroplane pilot is not put in a helicopter, and a helicopter pilot is not put in an aeroplane.

The categories are **Airplane**, **Helicopter**, **Gyroplane**, **Powered-lift (tiltrotor)**, **Glider / sailplane**, **Balloon**, **Airship** and **Microlight / ultralight**.

### The category of a licence or rating

When you add or edit a **Licence** or a rating (SEP, MEP, SET, type rating, night, IR, FI), choose its **Aircraft category**. Every licence and rating filed before this setting existed is an **Airplane** one: open the helicopter licences and ratings of your pilots and set them to **Helicopter**.

<figure><img src="../.gitbook/assets/aircraft-category-certificate-form.png" alt="Edit Certificate: a Licence with Aircraft category Helicopter, Commercial Pilot Certificate - Rotorcraft Helicopter"><figcaption><p>A helicopter licence.</p></figcaption></figure>

In the certificate list, a licence or rating that is not for aeroplanes shows its category after the type, as it is printed on a licence: **LIC(H)**, **FI(H)** for a helicopter, **(S)** for a glider, **(B)** for a balloon.

<figure><img src="../.gitbook/assets/aircraft-category-certificate-list.png" alt="The Pilot Certificates list of an instructor holding both aeroplane and helicopter certificates: LIC(H) Commercial Pilot Certificate - Rotorcraft Helicopter and FI(H) CFI - Rotorcraft Helicopter next to the aeroplane LIC, FI, SEPL and MEP"><figcaption><p>An instructor who flies both: the helicopter licence and instructor rating carry (H).</p></figcaption></figure>

A pilot who flies both categories keeps one licence or rating of each: here the aeroplane licence and ratings, and a helicopter licence and instructor rating. They can then be booked on both.

**Who can change it:** the same people who can edit the certificate (see [Document & Certificates](../crew-management/document-and-certificates.md)).

### The category of an aircraft

Flylogs takes the category from the aircraft model: helicopters, gyroplanes and tiltrotors are recognised from it, and everything else counts as an aeroplane. Gliders, balloons, airships and microlights cannot be told from the model, so set them on the aircraft: open the aircraft, press **Edit**, and choose **Aircraft category** under **General**. **From the model** shows the category the model gives.

<figure><img src="../.gitbook/assets/aircraft-category-aircraft-setting.png" alt="Edit Aircraft, General: a Robinson R-44 Raven with Aircraft category From the model: Helicopter"><figcaption><p>A Robinson R44: the model says helicopter.</p></figcaption></figure>

**Who can change it:** everyone who can edit the aircraft, its [aircraft managers](aircraft-manager.md) included.

### Who may fly it

A pilot is judged on their licences and ratings that have not been revoked:

* If one of them is for the aircraft's category, they may fly it.
* If they hold licences or ratings and none is for the aircraft's category, they may not, **unless an instructor of that category sits in the other seat** (PIC or SIC): an aeroplane pilot converting to helicopters flies with a helicopter instructor. The instructor must be a Flight Instructor or a management role above it and hold a licence or rating for the category. A supervisor on the ground does not count.
* A pilot with no licence or rating on file, such as a new student, is not judged here. What they fly is set by their course and the aircraft's flight types.

### Microlights

In some countries a pilot with an aeroplane licence (LAPL, PPL, CPL or ATPL) may fly a microlight without a microlight licence. If your company's country is one of these, an **Airplane** licence also covers **Microlight / ultralight** aircraft:

**Austria, Bulgaria, Canada, Croatia, Denmark, Finland, Latvia, Norway, Spain and the United Kingdom.**

In every other country, the pilot needs a licence or rating set to **Microlight / ultralight**. In the United States, leave light-sport aeroplanes as **Airplane**: they are flown on the aeroplane rating.

* It does not work the other way round: a pilot with only a microlight licence is not booked on an aeroplane unless an aeroplane instructor is in the other seat.
* It covers flying, not teaching. When Flylogs or Auto Pilot picks an instructor for a microlight, it only picks one with a microlight licence or rating.
* The law of each country adds its own conditions, such as differences training, an exam or a check flight, recent experience, a separate logbook, membership of an association or limits on passengers. Flylogs does not check these.
* In several of these countries an aeroplane licence only covers microlights that fly like an aeroplane. **Flylogs does not check trikes separately**: it has one microlight category, so it does not tell a three-axis microlight from a trike (weight-shift) or a paramotor. Before an aeroplane pilot flies one of those, check yourself that their licence covers it.

To set it up, set your microlights to **Microlight / ultralight** on the aircraft, and the microlight licences and ratings to the same category on your pilots. In the countries listed above, change the aircraft first: licences still set to **Airplane** cover it, so nobody is blocked while you change the rest. In other countries, change the aircraft and the licences of the pilots who fly it on the same day.

A microlight pilot training for the PPL who flies an aeroplane solo is blocked by this rule, because the supervisor on the ground does not count. Leave their microlight licence as **Airplane** until their PPL is on file.

In some countries microlight ratings have no expiration date: see [Document & Certificates](../crew-management/document-and-certificates.md#the-expiration-date-flylogs-proposes).

### Where it applies

| When | What happens |
|---|---|
| Booking on the schedule edit page | Pilots of another category show **other aircraft category** in the pilot list, and the seat shows why they cannot fly the aircraft. Saving is refused unless an instructor of the category is in the other seat. In a booking saved earlier, you can still change the time on the same day, the notes or the status: the check applies when the aircraft, the crew or the day changes. |
| Self-booking | A pilot whose licences and ratings are for another category gets no slots on the aircraft, and a message telling them to ask the school to update their certificates. When Flylogs picks the instructor for a student's booking, it only picks one of the aircraft's category. |
| Auto Pilot | Pilots and instructors are only placed on aircraft of their category. A course's lessons are planned in aircraft of the course's category. |
| Dispatching the flight | Checked again, so a booking made before the setting, or whose crew changed since, is not dispatched with the wrong crew. |
| Logging a flight | Never refused: the flight has already happened. |
| Repeats, copy week | Each booking is checked like a new one. Cancelling a booking is never refused. |

<figure><img src="../.gitbook/assets/aircraft-category-booking-notice.png" alt="Edit flight on N44FS, a Robinson R-44 Raven: the pilot in command holds licences and ratings only for another aircraft category, and 1 issue blocks saving"><figcaption><p>An aeroplane instructor as PIC of a helicopter: saving is blocked.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/aircraft-category-self-booking.png" alt="Book a Flight with aircraft N44FS: You cannot book this aircraft: your licences and ratings are for another aircraft category"><figcaption><p>Self-booking a helicopter with aeroplane licences only.</p></figcaption></figure>

Plans: all.
