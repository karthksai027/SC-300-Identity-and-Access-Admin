# Lab 08 - Require multifactor authentication

**Time:** about 15 minutes · **Licence:** Entra ID P1 for Conditional Access · **Role:** Conditional Access Administrator; Authentication Policy Administrator for per-user MFA

## Scenario

You've been asked to turn on MFA. Do it the recommended way (a Conditional Access policy) for one user, then look at the legacy per-user MFA switch so you know what it is and why it isn't the first choice.

## Before you start

- **Delia Dennis** with an Office licence ([Lab 03](Lab-03-Groups-and-Group-Licensing.md)).
- Security defaults **off**, because you're using Conditional Access instead.
- A phone with Microsoft Authenticator.

## Exercise 1 - Look at the method settings

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Authentication methods > Policies**. This is where you enable Microsoft Authenticator, passkeys (FIDO2), SMS, Temporary Access Pass and so on, and choose who can use each.
3. Open **Microsoft Authenticator** and look at the **Configure** tab (number matching, app name and location in notifications). Don't change anything.
4. Go to **Entra ID > Multifactor authentication > Getting started**, then **Additional cloud-based multifactor authentication settings**. Note what's still here: **app passwords**, **trusted IPs**, **remember multifactor authentication**. Close the tab.

## Exercise 2 - Conditional Access policy for Delia

1. Go to **Entra ID > Conditional Access** and select **New policy**.
2. **Name:** `Require MFA - Delia - Office 365`.
3. **Users:** **Include > Select users and groups > Users and groups**, pick **Delia Dennis**.
4. **Target resources:** **Resources (formerly cloud apps) > Select resources**, pick **Office 365**.
5. **Grant:** **Grant access**, tick **Require multifactor authentication** (or **Require authentication strength > Multifactor authentication**, the newer way), then **Select**.
6. **Enable policy:** **On**. Select **Create**.

## Exercise 3 - Test it

1. In an InPrivate window, go to `https://www.microsoft365.com` and sign in as Delia.
2. If she hasn't registered a method, she sees **More information required** and is walked through setting up Authenticator.
3. If she has, she gets an MFA prompt.

## Exercise 4 - Per-user MFA (legacy)

1. Go to **Entra ID > Users > All users** and select **Per-user MFA** (it may be under **...**).
2. Select **Adele Vance** and choose **Enable MFA**, then confirm.
3. Adele's status changes to **Enabled**. After she registers it becomes **Enforced**.
4. Select Adele again and choose **Disable MFA** to put her back.

Why it isn't the first choice: it applies MFA to **every** sign-in with no conditions, it can't be scoped to apps or locations, and it can clash with Conditional Access. Microsoft recommends Conditional Access (P1) or security defaults (Free) instead.

## Check it worked

1. In **Entra ID > Monitoring & health > Sign-in logs**, Delia's Office 365 sign-in shows **Conditional Access: Success** and, under **Authentication details**, an MFA method.
2. On the **Per-user MFA** page, Adele's status is back to **Disabled**.

## Clean up

Leave the Delia policy **On** if you want, or set it **Off**. Make sure Adele's per-user MFA is **Disabled**.

## Gotchas

- "Require multifactor authentication" and "Require authentication strength" can't both be selected in one policy. Pick one.
- Users sometimes don't get prompted because they already have a valid session. Always test in a fresh InPrivate window.
- Don't enable per-user MFA for your break-glass account by accident. It needs its own MFA method anyway.

## Sources

- [Enable per-user Microsoft Entra MFA](https://learn.microsoft.com/entra/identity/authentication/howto-mfa-userstates)
- [Configure Microsoft Entra MFA settings](https://learn.microsoft.com/entra/identity/authentication/howto-mfa-mfasettings)
- [Mandatory MFA for Azure and admin portals](https://learn.microsoft.com/entra/identity/authentication/how-to-mandatory-multifactor-authentication)
