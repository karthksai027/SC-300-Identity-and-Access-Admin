# Lab 23 - Terms of use with Conditional Access

**Time:** about 25 minutes · **Licence:** Entra ID P1 · **Role:** Conditional Access Administrator (Security Administrator also works)

## Scenario

Legal wants users to accept the acceptable-use policy before they get into company apps. Upload a terms of use (ToU) PDF, enforce it with Conditional Access for one user, and check who has accepted.

## Before you start

- A PDF of your terms (one page is fine).
- Test user **Adele Vance** with MFA registered.

## Exercise 1 - Create the terms of use

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Conditional Access > Terms of use** and select **New terms**.
3. Fill in:

   | Setting | Value |
   |---|---|
   | Name | `Testing terms of use` (internal) |
   | Terms of use document | upload your PDF, language **English** |
   | Display name | `Contoso Terms of Use` (what users see) |
   | Require users to expand the terms of use | **On** |
   | Require users to consent on every device | **Off** (On requires every device to be registered in Entra) |
   | Expire consents | **Off** for the lab |
   | Duration before re-acceptance required (days) | leave empty |
   | Conditional Access | **Custom policy** |

4. Select **Create**. You're taken to a new Conditional Access policy.

The Conditional Access options are: **Access to cloud apps for all guests**, **Access to cloud apps for all users**, **Custom policy**, or **Create Conditional Access policy later**.

## Exercise 2 - The Conditional Access policy

1. **Name:** `Require ToU - Adele`.
2. **Users:** include **Adele Vance**. Exclude your break-glass account.
3. **Target resources:** **All resources (formerly 'All cloud apps')**.
4. **Grant:** **Grant access**, tick **Testing terms of use**, then **Select**.
5. **Enable policy:** **On**. Select **Create**.

## Exercise 3 - Accept as Adele

1. In an InPrivate window, go to `https://myapps.microsoft.com` and sign in as Adele.
2. The **Contoso Terms of Use** page appears. Expand it, then select **Accept**.
3. Sign out and sign in again: no prompt this time. If you choose **Decline**, Adele is blocked and asked again next time.

## Exercise 4 - See who accepted

1. Back in **Entra ID > Conditional Access > Terms of use**, look at the **Accepted** and **Declined** columns.
2. Select the number under **Accepted** to see users and dates. Select **Download** for a CSV.
3. Select the terms row (not the name link) and choose **View audit logs** to see every accept and decline.

## Exercise 5 - How users review it

Adele can see what she accepted at `https://myaccount.microsoft.com` > **Settings & Privacy** > **Privacy** > **Organization's notice**.

## Exercise 6 - Update the document

1. Select the terms and choose **Edit terms**.
2. You can change **Name**, **Display name**, **Require users to expand**, and add languages.
3. To replace the PDF, select **Update** next to the language, upload the new version, and decide on **Require reaccept**. Select **Add**.

Settings like "consent on every device" and expiry **can't** be changed after creation. Create new terms instead.

## Check it worked

1. Adele saw the terms on her first sign-in and wasn't asked again after accepting.
2. The **Accepted** count on **Terms of use** is 1, and the audit log shows her acceptance.

## Clean up

Set the policy to **Off** or delete it. Delete the terms of use (they can't be deleted while a policy uses them).

## Gotchas

- Terms of use don't work for **service accounts** or apps without interactive sign-in. Exclude them.
- Targeting **All resources** with ToU for admins can lock you out of the portal if the ToU page fails. Always exclude break-glass.
- Keep the PDF small. Creating terms with large files (around 2 MB or more in total) can fail; add extra languages afterwards instead.

## Sources

- [Microsoft Entra terms of use](https://learn.microsoft.com/entra/identity/conditional-access/terms-of-use)
- [Require terms of use for admin portals](https://learn.microsoft.com/entra/identity/conditional-access/policy-all-users-require-terms-of-use)
