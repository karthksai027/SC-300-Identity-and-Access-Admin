# Lab 45 - Automatic user provisioning to a SaaS app, and the admin consent workflow

**Time:** about 35 minutes · **Licence:** Entra ID P1 for automatic provisioning; Free for the consent workflow · **Role:** Application Administrator; Global Administrator to turn on the consent workflow

## Scenario

When someone joins the Sales group they should get an account in the sales SaaS app automatically, and lose it when they leave. Separately, users keep getting stuck on "Need admin approval" screens with nowhere to ask for it.

## Why this lab exists

[Lab 36](Lab-36-SAML-SSO-App-Roles-Collections.md) sets up single sign-on, but the app still needs accounts created in it. The exam lists **design and implement integration for SaaS apps** and **configure and manage user and admin consent**; provisioning and the admin consent workflow were only mentioned before.

## Before you start

- A SaaS app that supports SCIM provisioning and has a free or trial tier (many gallery apps do, for example collaboration and HR tools), or your own SCIM 2.0 endpoint. You need its **Tenant URL** and **Secret Token** from the app's admin settings.
- Users **Adele Vance** and **Alex Wilber** in a group `Sales-App-Users`.

## Exercise 1 - Connect provisioning

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) and open **Entra ID > Enterprise apps > (your app) > Provisioning**.
2. Select **Get started** (or **Connect your application**). Set **Provisioning Mode** to **Automatic**.
3. Under **Admin Credentials**, paste the **Tenant URL** and **Secret Token** from the SaaS app. Select **Test Connection**, then **Save**.

## Exercise 2 - Scope and mappings

1. Open **Mappings > Provision Microsoft Entra ID Users**. Look at which Entra attributes map to which app attributes (for example `userPrincipalName` to `userName`, `mail` to `emails[type eq "work"].value`), and which one is used for **matching**.
2. Leave groups provisioning off unless the app supports it.
3. Under **Settings**, set **Scope** to **Sync only assigned users and groups**, and set a **Notification email** for failures. Keep **Prevent accidental deletion** on.
4. Go to **Users and groups** and assign `Sales-App-Users`.

## Exercise 3 - Test and start

1. Select **Provision on demand**, pick Adele, and **Provision**. Read each step: import, determine scope, match, action (create), and the attributes sent.
2. Check the SaaS app: Adele's account exists.
3. Back on **Provisioning**, set **Provisioning Status** to **On** and **Save**. The first cycle provisions everyone in scope (large groups take longer); after that, incremental cycles run automatically on a schedule.
4. Remove Alex from `Sales-App-Users`. On the next cycle his account in the app is **disabled** (or deleted, depending on the app).

## Exercise 4 - Admin consent workflow

1. Go to **Entra ID > Enterprise apps > Consent and permissions > Admin consent settings**.
2. Set **Users can request admin consent to apps they are unable to consent to** to **Yes**.
3. **Who can review admin consent requests:** yourself (or a group of app admins). Tick **email notifications** and **expiration reminders**. **Consent request expires after (days):** 30. **Save**.
4. In **Consent and permissions > User consent settings**, make sure user consent is limited (for example **Allow user consent for apps from verified publishers, for selected permissions**) so there's something to request.
5. As Adele (InPrivate), sign in to a third-party app that asks for more than she can consent to (for example open Graph Explorer at `https://developer.microsoft.com/graph/graph-explorer`, sign in, and consent to **User.Read.All**, a delegated permission that needs admin consent, under **Modify permissions**). Instead of a dead end, she gets **Approval required** with a box for a reason. She submits the request.
6. As the reviewer, open **Entra ID > Enterprise apps > Admin consent requests > My Pending**. Open the request, look at the permissions, and choose **Review permissions and consent**, **Deny**, or **Block** (blocks future requests for that app).

Reviewers need a role that can actually grant the permissions (Privileged Role Administrator for Microsoft Graph application permissions). Being a reviewer doesn't add rights.

## Check it worked

1. **Entra ID > Monitoring & health > Provisioning logs** (or the app's **Provisioning logs**) show a successful **Create** for Adele and a **Disable** for Alex.
2. Adele's request no longer shows under **Admin consent requests > My Pending**, and she got an email with the outcome. The decision is also in the **Audit logs** (category **ApplicationManagement**).

## Clean up

Set **Provisioning Status** to **Off**, delete the test accounts in the SaaS app, and turn the admin consent workflow off if you don't want to keep it (most organisations should keep it on).

## Gotchas

- Provisioning creates accounts; **single sign-on** ([Lab 36](Lab-36-SAML-SSO-App-Roles-Collections.md)) lets people sign in to them. You usually want both.
- If an app goes into **quarantine**, repeated failures (often a bad token) have paused it. Fix the credentials and restart provisioning.
- Users must exist in the app's scope **and** have the matching attribute populated, or the create step fails with a missing-attribute error.

## Sources

- [Plan an automatic user provisioning deployment](https://learn.microsoft.com/entra/identity/app-provisioning/plan-auto-user-provisioning)
- [On-demand provisioning](https://learn.microsoft.com/entra/identity/app-provisioning/provision-on-demand)
- [Configure the admin consent workflow](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-admin-consent-workflow)
- [Review admin consent requests](https://learn.microsoft.com/entra/identity/enterprise-apps/review-admin-consent-requests)
