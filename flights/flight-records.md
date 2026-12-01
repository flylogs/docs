---
audience: [pilots, managers]
---

# Flight records

> Flying several sorties in one record (skydiving lifts, tows, survey runs)? Record each one as a [flight leg](flight-legs.md).

### Data safety

By entrusting your flight data to Flylogs, you can rest assured that our robust and dependable audit and reporting tools will provide you with peace of mind and ensure compliance with all regulatory requirements.

Flylogs uses a system like a computerized notebook called a blockchain to save your flight information. Once a flight is confirmed, it cannot be changed. Instead, every change you make creates a new record that replaces the old one. This guarantees that you will always have a full record of any changes made to any of your flights, along with the user name that made those changes and a brief required description.



### **Flight data lifecycle**

Flylogs flight data storage has been developed to be easy to understand, fast to manage and specially secure.

A flight can be in any of the following status:

* Draft
* Confirmed
* Deleted

> A **draft** flight can be cancelled by its crew at any time, regardless of the flight date. See [Cancelling a flight](#cancelling-a-flight) below.

<figure><img src="../.gitbook/assets/Flights - visual selection.png" alt=""><figcaption></figcaption></figure>

### DRAFT

As the name indicates, this is just a draft that can be easily edited.

Drafts are usually only visible by the crew selected on the flight and do not appear on regular flight listings. A draft can be edited and deleted by the crew but this depends on your company settings.

To edit a draft you will need to have at least CREATE FLIGHT permissions within your company. A draft will always be indicated by a **Draft** badge next to the flight number, and a banner reminding you it does not count as a finalized logbook entry until confirmed.

Drafts are automatically cleaned from the system after 60 days if they are not confirmed into flights.

![](../.gitbook/assets/flight-view-confirm-button.png)

***

### CONFIRMED flights

If we have the permission to do so, after filling in the date, and flight time information in a draft, we will see a GREEN confirmation button on the flight view page top right corner.

The **Confirm** button only appears when:

* The draft has the four block/takeoff/landing times filled in and the landing time is in the past.
* Your user type has the **Confirm flights** permission enabled (Company Administrators, Operations Managers, and Compliance & Safety Managers always see it).
* The flight has a block time greater than zero, an aircraft, and a PIC.

_To learn more about company permissions, read the_ [_Flight permissions section in Company Settings_](../company-management/company-settings/flights.md#flight-permissions)_._<br>

![](../.gitbook/assets/flight-view-confirm-button.png)

When pressed a confirmation dialog will ask to please check the data before proceeding.

Also, depending on the company settings, you may be required to enter your password to sign the action.<br>

You can confirm a flight **without a connection**, or before a flight you logged offline has synced: the confirmation is queued and sent automatically afterwards. The exception is companies that require the password to confirm — the password is never stored on the device, so those flights are confirmed online, once synced. See [Confirming a flight offline](offline-flight-data.md#confirming-a-flight-offline).

![](../.gitbook/assets/flight-confirm-dialog.png)

**Forgot to dispatch?** If the confirmed flight was created directly instead of dispatched from a schedule, Flylogs automatically looks for the schedule it belongs to (same PIC, aircraft, and an overlapping time window) and links it for you. See [Automatic schedule matching on confirm](audit-trails.md#automatic-schedule-matching-on-confirm) for details. Available on the Club, Premium, and Unlimited plans.

***

###

### DELETED flights

Flights can be completely deleted when they are a DRAFT. Once a flight has been confirmed, it can be deleted but the system will NOT actually delete the flight. The flight will be marked as deleted, the flight times will be removed from the logbooks and any associated bills will be erased, but the flight it self, remains in your Flylogs records as a deleted record.

Only the user profiles that you set up in your company settings are allowed to delete flights. Company Administrators, Operations Managers, and Compliance & Safety Managers can always edit and delete any flight regardless of these settings. For all other roles, the **Edit & delete flights** permission controls both the edit and the delete buttons. Even without this permission:

* If the flight is still a **Draft**, the assigned PIC or the user who created the flight can edit it, as long as their role has the **Create flights** permission.
* If the flight has been **Confirmed**, the assigned PIC or the user who created the flight can still edit it for **12 hours** after its off-block time.

The **Edit** button is only shown to users who are allowed to save the changes.

_To learn more about company permissions, read the_ [_Flight permissions section in Company Settings_](../company-management/company-settings/flights.md#flight-permissions)_._<br>

Flight modification history will be preserved but flight attachments like PDF documents will be erased after 24 hours.

### Flight documents

The **Flight Documents** section of a flight holds its attachments: weight and balance, performance calculations, fuel receipts, flight plans. Each file shows **who uploaded it** and **when**, date and time in your company's timezone, so you can tell what the crew filed and what was added later by the office.

Until the flight is confirmed, anyone who can edit it can upload and delete its documents. Once it is confirmed, only company managers above Chief Pilot level can.

<figure><img src="../.gitbook/assets/flight-documents-uploader.png" alt="Flight Documents with four files, two uploaded by Flylogs Support and two by Andrew Flyers, each with its upload date and time"><figcaption><p>A flight's documents, each with who uploaded it and when.</p></figcaption></figure>

***

### Cancelling a flight

Cancelling applies to **draft** flights (a flight that has not been confirmed yet, typically a planned or dispatched flight that is not going to happen). The **Cancel Flight** button appears on the flight view page for any draft, and a cancellation reason is required.

**Date is not a restriction.** A draft can be cancelled at any time, including drafts dated in the past — for example a flight instructor cancelling yesterday's flight. There is no minimum-anticipation or "future only" rule on flight cancellation.

**Who can cancel.** Any of the following can cancel a draft:

* A crew member of the flight — the **PIC**, the **SIC**, or the **Supervisor** (also shown as Examiner or Specialist depending on company type).
* The user who **created** the flight.
* Any user whose role has the **Create flights**, **Edit & delete flights**, or **Confirm flights** permission.
* Company Administrators, Operations Managers, and Compliance & Safety Managers always can (they bypass the permission gates).

If you open a draft you are **not** allowed to cancel, the **Cancel Flight** button is still shown, but disabled. Hovering it explains why — only the flight crew (PIC, SIC or supervisor), the flight's creator, or staff with flight permissions can cancel the flight.

When a flight is cancelled, the crew (other than the user cancelling) are notified, and the cancellation is recorded in the flight change history with the reason. Cancelling requires a live connection; while offline the cancellation is queued and applied when you reconnect.

_To learn more about company permissions, read the_ [_Flight permissions section in Company Settings_](../company-management/company-settings/flights.md#flight-permissions)_._<br>

***

## GenDec export

Flights can also be exported as a **GenDec** (General Declaration, ICAO Annex 9 — Appendix 1) — a standardized customs/immigration document. It's generated client-side, in the same style as the flight PDF, and pre-fills what the system already tracks: operator, aircraft registration, flight number, date, route, crew (name, duty, nationality, passport number, licence number and date of birth — fetched from each crew member's profile; when no licence number is on file, the name of their licence certificate is printed instead), passenger count, and cargo notes. A crew member's passport and date-of-birth rows always appear even when their profile has no value on file (shown blank). These profile fields can be filled by reading the crew member's passport, ID or licence: see [Documents & certificates](../crew-management/document-and-certificates.md#passport-id-and-licence-details-for-the-gendec). Fields the system doesn't track (embarking/transit passenger split, Declaration of Health, signature) are printed as blank boxes for manual completion. The GenDec's content is always in English, regardless of the user's NEO language, since it's an internationally standardized document.

Available from:
- The flight view page, in the **Export** dropdown (alongside the flight PDF).
- The schedule detail modal, next to **View Flight**, once a schedule has produced a flight (`flight_id` set).

**Access control:** only shown for company types other than `school` (`Company.type !== "school"`) — a GenDec is an operational document that doesn't apply to training-school flights.
