---
description: Link a flight to its FlySto analysis, a CloudAhoy debrief or a video
audience: [pilots, instructors, managers]
---

# Flight analysis

The **Flight analysis** card on a flight holds links to where the flight is analysed or debriefed: its FlySto analysis, a CloudAhoy debrief, a cockpit video, or any other page. Each link opens in a new tab, so the instructor and the student can go from the flight record straight to the debrief.

<figure><img src="../.gitbook/assets/flight-analysis-card.png" alt="The Flight analysis card with a FlySto link found automatically, an Open in FlySto button, and a Cockpit video link with an Open button"><figcaption><p>A flight with its FlySto analysis and a video.</p></figcaption></figure>

The card sits on the flight page, below the training missions, where the flight is debriefed.

## FlySto links

When your company has connected FlySto (see [Integrations](../company-management/company-settings/integrations.md#flysto)), Flylogs finds the FlySto analysis of each flight by itself. The link shows **Found in FlySto automatically** and an **Open in FlySto** button. It usually appears within an hour of the avionics data being uploaded to FlySto.

FlySto pages need a login to your school's FlySto account. Student pilots see FlySto links only when your company has turned on **Show FlySto links to student pilots**; instructors and staff always see them.

## Adding a link by hand

Use this for a flight FlySto could not match, or for any other page about the flight.

1. Open the flight and find the **Flight analysis** card.
2. Click **Add link**.
3. Paste the full web address (it must start with `https://` or `http://`).
4. Optionally give it a name, such as *CloudAhoy debrief*. Without a name, the link shows the website's name.
5. Click **Add**.

<figure><img src="../.gitbook/assets/flight-analysis-add-link.png" alt="The Add link form with a CloudAhoy web address and the name CloudAhoy debrief"><figcaption><p>Adding a CloudAhoy debrief to a flight.</p></figcaption></figure>

If you paste the address of a FlySto flight (`https://www.flysto.net/logs/…`), Flylogs recognises it and shows it as a FlySto link. A FlySto flight can be linked to only one Flylogs flight: if it is already on another flight, remove it there first.

## Removing a link

Click the bin next to the link and confirm with **Remove**. A FlySto link you remove is not linked again by the hourly FlySto check, so you can remove a wrong match and add the right FlySto flight by hand.

The bin only shows on the links you are allowed to remove (see below).

## Who can add and remove links

| Who | Can add links | Can remove links |
| --- | --- | --- |
| Managers, operations and office staff, chief pilots and flight instructors | On any flight of the company | Any link, on any flight of the company |
| Theory instructors, captains and pilots | On flights they flew (as PIC, SIC or supervisor) or logged themselves | Any link on those flights |
| Student pilots, cabin crew, mechanics and other crew | On flights they flew or logged themselves | Only the links they added themselves |
| Everyone who can open the flight | — | — (sees the links; FlySto links: see above for student pilots) |

So a FlySto flight found automatically, or a link an instructor added, stays on a student's training flight: only an instructor or staff member can remove it.

## Change log

Every link added, found automatically or removed is recorded in the flight's change log as an **Analysis links** entry, with who did it, when, and the full web address of the link. Links found by the hourly FlySto check show **Auto Pilot** as the author. See [Audit trails](audit-trails.md).

<figure><img src="../.gitbook/assets/flight-analysis-change-log.png" alt="The flight change log with Analysis links entries: a FlySto flight found automatically by Auto Pilot, a cockpit video and a CloudAhoy debrief added, and the CloudAhoy debrief removed"><figcaption><p>Link changes in the flight's change log.</p></figcaption></figure>

Links by hand are available on every plan. Finding FlySto flights automatically needs the FlySto integration, which is part of the **Premium** and **Unlimited** plans.
