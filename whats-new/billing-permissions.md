---
audience: [managers]
---

# New: you choose who manages billing, who issues bills and who bills flights

**December 2026** · Billing

**Settings → Permissions** has a new **Billing** section. You now choose, per user type, who manages the company's billing, who issues bills and who bills flights. Each permission is set on its own.

***

### What changed

* **Who can manage billing.** See every bill, balance and package and the statistics, sell and change packages, open Fuel & Excise, and set a pilot's own aircraft prices.
* **Who can issue bills.** Add, change and delete transactions typed by hand, and recurring transactions.
* **Who can bill flights.** Bill a flight, change or delete its bill, and choose who pays a flight and at which rate.
* To start with, the three are switched on for the Compliance & Safety Manager, Human Resources Manager and Financial Manager. **Company Administrators and Operations Managers** always have them. You can also switch them on for Trainings Managers, Crew Scheduling, Flight Dispatchers and Chief Pilots.

<figure><img src="../.gitbook/assets/company-settings-permissions-billing.png" alt="The Billing section of Settings → Permissions with Who can manage billing, Who can issue bills and Who can bill flights switched on for Compliance & Safety Manager, Human Resources Manager and Financial Manager, and off for the other user types"><figcaption><p>The Billing section, as it is until you change it.</p></figcaption></figure>

### Keep billing with one person

A school where only the Financial Manager works with money switches **Compliance & Safety Manager** and **Human Resources Manager** off under the three permissions. The **Billing** menu and the **Billing** tab on the pilots' profiles are then shown to the Financial Manager, the Company Administrators and the Operations Managers.

### Let somebody bill the flights, and nothing else

Switch **Flight Dispatcher** on under **Who can bill flights** and leave it off under the other two. The **Billing** menu then opens **Flight Billing**, and the packages, the statistics and the payments stay with the people who manage billing.

### Good to know

* **The permission follows the kind of bill.** A flight's bill is changed with **Who can bill flights**, a transaction typed by hand with **Who can issue bills**, and the purchase of a package or a card payment with **Who can manage billing**.
* **Who pays a flight** is chosen only with **Who can bill flights**. When somebody else edits the flight, the payer and the rate already chosen are kept.
* **Pilots keep their own billing.** Their balance, packages, bills and online payments do not change.
* **Automatic billing does not change.** Flights are still billed when they are confirmed.

Company Administrators and Operations Managers can open Company Settings and change permissions. The **Billing** section is shown on the plans that include billing.

***

See [Settings → Permissions](../company-management/company-settings/permissions.md#billing-permissions) for each permission and the rules that always apply. Integrations will find the new keys in the [Company API](../API/company.md#company-permissions) and what each endpoint needs in the [Bills API](../API/bills.md#billing-permissions).
