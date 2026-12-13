---
description: Create packages to sell flight hour blocks and offer special prices
audience: [managers]
plan: club
---

# Prepaid packages

Once you have created your [billing rates](billing-rates.md) and packages, you can easily attach new package purchases to your pilots or customers.

In each pilot profile page, within the billing tab, you will find a Prepaid package box.

Here, you will be able to add new packages to the pilot, and view the existing ones.

To view the details of any package, just click on the name, and a new window will open with the package purchase details, as well as, the expenses billed with this package.

![](<../.gitbook/assets/Screenshot 2023-03-02 at 20.03.32.png>)![](<../.gitbook/assets/Screenshot 2023-03-02 at 20.03.58.png>)

Every time that a [flight is automatically billed](billing-setup.md), Flylogs will first check if the pilot has a valid package for that type of flight and aircraft. If so, the bill will be first deducted from valid packages, and if no enought credit available, the outstanding balance will be removed from the pilot´s balance.

### Package rates

A package pays for a flight only when the aircraft flown uses one of the package's rates. Choose the rates under **Applied rate(s)** when you create the package. You can change them later: open the package from the pilot's **Billing** tab or from **Billing > Billing packages**, tick or untick rates and press **Save**. You can do this even after the package has paid for flights. Its total cannot be changed then, and the flights it has already paid for keep their own rate and amount.

When you delete a rate, it is also removed from every aircraft. A package that only has deleted rates can therefore not pay for any flight, whatever its balance. The package window shows such a rate crossed out and marked **Deleted**, with a warning. Tick a current rate that is set on the aircraft the pilot flies and press **Save**. The next flights billed are then taken from the package. To charge a flight that was already billed to the package, edit its bill and bill it again with the package.

<figure><img src="../.gitbook/assets/package-deleted-rate.png" alt="The Edit Package window with a deleted rate crossed out and a warning that no flight can be charged to the package"><figcaption><p>A package whose only rate was deleted</p></figcaption></figure>

The user types with **Who can manage billing** in [Settings → Permissions](../company-management/company-settings/permissions.md#billing-permissions) can sell and change packages, on the plans that include billing.

### Manually billing using packages

If your customer has a valid Prepaid Package available, the billing window will display a checkbox to use it. If you decide to bill using packages, Flylogs will hide and disable the hourly rate input as well as any othe extra expese input.

This is because Flylogs automatizes the usage of packages in order to apply the correct billing rate.

<figure><img src="../.gitbook/assets/Screenshot 2023-04-27 at 19.16.36.png" alt=""><figcaption><p>Billing with packages</p></figcaption></figure>

### Edit or delete a bill

With packages, you can still edit or delete a bill like you would normally do. If your decide to edit and manually imput the amounts, no packages will be used and the bill amount will be deducted from your customer´s balance.&#x20;

If you click on an existing bill, Flylogs will show you the following warning message:

<figure><img src="../.gitbook/assets/Screenshot 2023-04-27 at 19.15.24.png" alt=""><figcaption><p>Warning message of existing bill</p></figcaption></figure>

### Automatic Invoice generation

When a new bill is created, an automatic invoice is generated.\
Flylogs generates an invoice that includes your company details and logo, as well as the customers information.

The receipt carries a bill number. Numbers are consecutive within your company and never restart: flight bills and manual transactions share the same sequence, and the sequence continues across years. See [Bill numbers and receipts](billing-setup.md#bill-numbers-and-receipts).

On the bottom part of the receipt, you will find the tax included if any, and the usage of the Prepaid packages.

![Invoice screenshot](<../.gitbook/assets/Screenshot 2023-04-27 at 19.07.11.png>)

### Customizing the paying customer

A flight can be paid by someone else other than the crew. Flylogs allows you to charge the flight expenses to third party, both using prepaid packages or due balance to a client's account.\
The only limitation, is that the bill and the payment using packages has to be the same client. So you can not have half a flight paid with a package by client A, and the owed balance paid by a second client B.
