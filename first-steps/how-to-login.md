---
description: Learn how to access your Flylogs account
cover: >-
  https://images.unsplash.com/photo-1571406172996-99dcf29b2f7a?crop=entropy&cs=tinysrgb&fm=jpg&ixid=MnwxOTcwMjR8MHwxfHNlYXJjaHw1fHxoYW5nYXJ8ZW58MHx8fHwxNjc1MTA1NDEz&ixlib=rb-4.0.3&q=80
coverY: 0
audience: [everyone]
---

# User Login

### Login

Login to Flylogs occurs like in any other website. In order to do so, you need an account that only company Managers can create. If you already have a Flylogs account, go to [https://www.flylogs.com/login](https://www.flylogs.com/login) and user your account details to login.

<figure><img src="../.gitbook/assets/login-page-passkey-signin.png" alt="Sign In page with email/password fields and a Sign in with Passkey button" width="375"><figcaption><p>The login page offers email/password or "Sign in with Passkey"</p></figcaption></figure>

If you have registered a passkey, you can skip your password entirely by clicking **Sign in with Passkey** and confirming with your device's fingerprint or Face ID. See [Account security](account-security.md) for details on 2FA and passkeys.

{% hint style="warning" %}
You can not create your own **pilot** account. Your company needs to create it for you. When this happens, you will receive an invitation in your email inbox.
{% endhint %}

For each login, your IP address, location and time will be saved to your account history. This information is not reviewed by Flylogs or your company, it is stored for your own information and usage.

### Welcome Email

Your company manager will create your pilot account for you with your email address. When this happens, you will receive an email from atc@flylogs.com with instructions to login.

{% hint style="success" %}
On your first login, you will be asked to create your account password. It needs at least 6 characters, including a number.
{% endhint %}

The link in the welcome email is valid for **6 hours**. If it has expired, use **Forgot password?** on the login page to get a new one.

If you did not receive the confirmation email, check your spam folder for emails from atc@flylogs.com. Otherwise, contact your company manager or CTKI; or follow the Password Recovery procedure described below.

***

### Forgotten password recovery procedure

If you forget your password, go to the login page and on the lower part of the white box, click the link: [Recover my password](https://neo.flylogs.com/password_recover/)

Enter your email address. If it belongs to a Flylogs account, you will receive a password recovery email. The page shows the same answer for any address, so nobody can use it to find out who has an account. The link in the email is valid for 1 hour and works once.

In case you do not receive the email, check that you entered the correct email address. Take a look at your SPAM folder and as a last option, contact your company manager or CTKI for help and guidance.

***

### One-time password renewal after the security upgrade

In September 2026 Flylogs moved every password to a stronger storage format. Passwords are upgraded automatically the next time their owner signs in. If you have not signed in since then, your old password can no longer be upgraded and Flylogs answers **Incorrect email or password**.

Use **Forgot password?** on the login page once to choose a new password. You only need to do this once, and nothing else about your account changes.

### Login attempt limit

To protect your account from password-guessing, Flylogs limits how many times a wrong password can be tried.

After **10 failed login attempts**, further attempts are temporarily blocked for **15 minutes**. While blocked, the login page shows a message such as _"Too many failed login attempts. Try again in 15 minutes"_ — and the block applies **even if you then type the correct password**. Just wait for the period to pass and try again.

The limit is applied two ways at once:

* **Per account, per network** — repeated wrong passwords for your email address *from the same internet connection* block that combination.
* **Per network** — many failed attempts from the same device or internet connection are also blocked, even across different accounts.

Both are tied to where the attempts came from, so **someone else guessing at your email address from somewhere else cannot lock you out**. Your own sign-in from your own connection is unaffected by their attempts.

A **successful login immediately clears the limit** for your account on the connection you signed in from. If you are locked out and cannot wait, you have two options that are **not** affected by the limit:

* Reset your password with the [Forgotten password recovery procedure](#forgotten-password-recovery-procedure) above.
* Sign in with a [passkey](account-security.md#passkeys), if you have one registered.

{% hint style="info" %}
This limit only applies to the **password** login. **Passkey** sign-in, entering your **2FA** code, and **switching between companies** once you are already signed in are never counted against it. 2FA codes have their own separate limit, described below.
{% endhint %}

### Verification code (2FA) attempt limit

Wrong two-factor codes are limited too, so a correct password on its own is never enough to get in.

* **Authenticator app (TOTP)** — after **10 wrong codes**, verification is blocked for **15 minutes** for that account, and the login page shows _"Too many failed verification attempts. Try again in 15 minutes"_. A correct code clears the counter immediately.
* **Emailed code** — each emailed code is destroyed after **5 wrong tries**. Request a new code (start the login again) to get a fresh one. After **10 wrong codes** in total within 15 minutes, verification is blocked for **15 minutes** for that account. You can request up to **5 codes** every 15 minutes; after that, wait 15 minutes to request another.

This limit is per account, and it is separate from the password limit above: being blocked on codes does not lock your password, and vice versa.

### Password confirmation limit

Actions that ask for your current password again (changing your password or email, lowering your 2FA method, signing records with your password) are limited too. After **10 wrong passwords within 15 minutes**, they are blocked for **15 minutes**. See [Account security](account-security.md#password-confirmation-limit).

### Multiple company accounts

If the same email address (user) exists in more than one Flylogs company, **the user will have the option to choose which company to operate on every login and logout.**

Data from one company is not copied to the other, so the pilot will have to update personal details and create licenses and certificates on all the company accounts separately.

The feature is designed to avoid the need to have different email addresses for each company a pilot could be involved in.

Once logged in to a company, **the user can switch beetwen companies** by clicking on the company name on the navigation bar.

![Choose which company you want to login to](<../.gitbook/assets/Screenshot 2023-05-12 at 11.39.01.png>) ![](<../.gitbook/assets/Screenshot 2023-05-12 at 11.53.33.png>)

### Email validation

Company management accounts need to have an email address. FI, pilot or mechanic accounts do not have this requirement.

When a new email is entered for a new or an existing user, the system requires the email address to be confirmed. The confirmation is process is the same used in the sign up process. Just click on the received email with a confirmation link.

**Only confirmed email addresses will be able to login and receive email alerts from Flylogs.**

Confirmation links are valid for **6 hours**. After that, use **Forgot password?** on the login page to get a new link.

### Changing your own email address

Every user can change their own address from **Edit My Details → Security → Change Email**. Enter the new address twice and your current password.

Nothing changes yet: Flylogs sends a link to the **new** address, and you keep signing in with your current email until you click it.

<figure><img src="../.gitbook/assets/email-change-check-mailbox.png" alt="Change Email dialog with a message asking to check the new mailbox and click the link to confirm the change" width="440"><figcaption><p>The change waits for the new address to confirm it</p></figcaption></figure>

Open the email at the new address and click **Confirm new email** within **6 hours**. The link works on any device, even one where you are not signed in.

<figure><img src="../.gitbook/assets/email-change-confirmed.png" alt="Email confirmation page saying the email is now the new address and to sign in with it from now on" width="440"><figcaption><p>The change is done once the new address confirms it</p></figcaption></figure>

Once confirmed:

* You sign in with the new address, with the same password and 2FA method as before.
* The change applies to every Flylogs company you belong to with that email address.
* Flylogs emails your **old** address to tell you about the change. If you did not make it, contact Flylogs support straight away.

If the new address already belongs to another Flylogs account, nothing changes. The page answers the same way, and the owner of that address receives an email saying nothing was changed.



### Flylogs Authentication process

<figure><img src="../.gitbook/assets/Screenshot 2025-12-18 at 12.36.00.png" alt="Authentication process possible outcomes" width="563"><figcaption><p>Authentication process possible outcomes</p></figcaption></figure>

### Email bounces and complaints

If an email address bounces an email, the associated user account will be automatically set back to **NOT CONFIRMED**. If an account is marked as NOT CONFIRMED, the user must confirm the email address again the next time the user tries to log in. In the meantime, Flylogs will stop to send email notifications and alerts to that email address.

If the bounces persist, the email address will be completely removed from FLYLOGS, leaving the account without email address, and as a result, without option to log in.

If we receive a complaint for a given email address, Flylogs will automatically remove all notification options for that user account to avoid sending any non-essential emails to that email address. Login option for that email address will remain enabled.
