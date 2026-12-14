---
description: Manage your flight crew in 2 easy steps
audience: [managers]
---

# Create Pilots or Students

In your Manager account, navigate to the pilots management area and click the blue **Add Pilot** button.

{% hint style="info" %}
Only **Company Administrators**, **Operations Managers**, **Compliance & Safety Managers** and **Human Resources Managers** can create users. Other roles, including **Chief Pilot**, do not see the **Add Pilot** and **Import** buttons. If a Chief Pilot needs to add users, ask your Company Administrator to change their User Group to Operations Manager.
{% endhint %}

The create form is organized into three tabs — **Personal**, **Account**, and **Attributions**.

### Personal tab

Only **First Name** and **Family Name** are mandatory. Everything else — contact details, address, emergency contact, and previous flight time experience for crosschecking against an existing logbook — is optional.

#### Previous flight time from a logbook page

Under *Previous flight time experience*, **Read a logbook page** reads the running total at the bottom of a logbook page: the total time including previous pages, plus PIC, night and IFR when they are printed. **Use … as previous flight time** fills in the field. Upload the **last** page of the paper logbook, because its total includes all the earlier pages. Check the figure against the logbook before saving.

<figure><img src="../.gitbook/assets/ai-logbook-previous-hours.png" alt=""><figcaption><p>The total read from the last page of a paper logbook.</p></figcaption></figure>

Previous flight time can only be changed by managers: on the pilot form by user groups below 150, and on their own profile by user groups 150 and below. Only they see this button.

If you do not have the email address of the pilot this is not a limitation, you can still create the pilot account so you and other pilots will be able to log flights for this new pilot.

**If the pilot does not have an email address, he or she will not have the ability to login to Flylogs to check flights, schedules or attend training courses.**

![](../.gitbook/assets/pilot-add-personal.png)

#### 3-letter code (3LC)

Many operators give each crew member a short code, such as **PKL**. Enter it in the **3-letter code (3LC)** field of the **Personal** tab: 2 or 3 letters or digits, saved in capitals.

The [technical log](../aircraft/technical-log.md#crew-codes) prints this code in the crew and signature columns. Leave it empty and the technical log uses the person's initials instead.

<figure><img src="../.gitbook/assets/pilot-crew-code-field.png" alt="The 3-letter code field on the Personal tab of the pilot form"><figcaption><p>The 3-letter code field, next to Company ID.</p></figcaption></figure>

Only management accounts can set it: on the pilot form, and on the edit form of staff users (**Manager → Users**). Pilots and students do not see the field on their own profile and cannot change their code. Every change is recorded in the account history.

#### Positions

Record the positions a person holds in your organisation, such as **Head of training** or **Safety manager**, in the **Positions** field of the **Personal** tab. A person can hold several.

The list shows the positions that apply to your company: they depend on the company type and the regulation set under **Company Information**, and on the person's user type. If you change the user type later, the positions already chosen stay.

<figure><img src="../.gitbook/assets/crew-positions-dropdown.png" alt="The Positions list on the Personal tab with Assistant chief instructor and Check instructor ticked"><figcaption><p>The positions offered to a Flight Instructor in an FAA school.</p></figcaption></figure>

Positions are for information. They do not change what the person can do in Flylogs: that depends on the [user type](../company-management/account-types.md) and on [Settings → Permissions](../company-management/company-settings/permissions.md).

Only management accounts can set them: on the pilot form, and on the edit form of staff users (**Manager → Users**). They are shown on the person's profile, and each person sees their own under **Edit My Details**. Every change is recorded in the account history.

### Account tab

This is where the account's basic settings live: the **User Group** (Pilot Type, which defines the permissions given to the user — see [Pilot Account Types and options](pilot-accounts.md)), Base, Supervisor, and the **Active account** / **Flight privileges** toggles.

Additionally, if the account is Active, you can set an account expiration date at which this user will be automatically deactivated by the system.

![](../.gitbook/assets/pilot-add-account.png)

Note that Inactive pilots can still access to their Flylogs account with READ ONLY permissions with the aim to have access to their own logbook.

If an email address was entered on the Personal tab, this account is created with the option to send login instructions to the pilot. They will receive an email notification asking to complete the sign up process by clicking on the link to create the account password.

### Attributions tab

The Attributions tab lets you assign the pilot to **Pilot groups** (for filters, trainings, and reporting), and optionally restrict which **Flight types** they can fly and which **aircraft** are attributed to them — by default a pilot can operate any flight type on any company aircraft.

![](../.gitbook/assets/pilot-add-attributions.png)

### Import multiple pilots

Probably you will need to create multiple accounts at once. For this purpose, click **Import** from the pilots list.

This function is an optimized form in which you set the shared settings once — account type, base, language, and whether to activate, grant flying privileges, and send the welcome/login email — then add a row per pilot (name, email, ID, date of birth, phone), or skip the manual rows entirely and **import from a spreadsheet** (a downloadable template is provided).

The system applies the common options you selected to every profile in the batch and sends the invites instantly to all the new pilot accounts.

![](../.gitbook/assets/pilot-import.png)
