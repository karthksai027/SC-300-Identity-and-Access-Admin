# Lab 31 - Advanced Conditional Access: templates, devices, authentication context, protected actions, CAE

**Time:** about 45 minutes · **Licence:** Entra ID P1 (Intune for compliant-device checks) · **Role:** Conditional Access Administrator (or Security Administrator, which also covers protected actions)

## Scenario

Your basic policies from [Lab 13](Lab-13-Conditional-Access.md) work. Now tighten things up: start from Microsoft's templates, require managed devices, ask for stronger sign-in only for sensitive actions, and understand how continuous access evaluation cuts off access fast.

## Why this lab exists

Not in the original course labs. The exam lists **device-enforced restrictions**, **continuous access evaluation**, **authentication context**, **protected actions** and **create a policy from a template**.

## Before you start

- Break-glass account excluded from everything.
- For device checks: at least one Windows PC enrolled in **Intune** (or Entra hybrid joined).

## Exercise 1 - A policy from a template

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) and go to **Entra ID > Conditional Access > Create new policy from templates**.
2. Browse the categories (**Secure foundation**, **Zero Trust**, **Remote work**, **Protect administrator**, **Emerging threats**, **AI Agents**); select **Show more** to see all.
3. Pick **Block legacy authentication**, select **Review + create**. Templates are created in **Report-only** and exclude **you** (the creator), but not your break-glass account: edit the policy afterwards to exclude it.
4. Also create **Require multifactor authentication for admins**. Check which roles it includes.

## Exercise 2 - Device-based conditions

### Require a compliant or hybrid joined device

1. **New policy** `Require managed device - Office 365`.
2. **Users:** a test group. **Target resources:** **Office 365**.
3. **Grant:** **Require device to be marked as compliant** and **Require Microsoft Entra hybrid joined device**, with **Require one of the selected controls**.
4. **Report-only**, then **Create**.

### Filter for devices

1. **New policy** `Block admin portals from non-PAW devices`.
2. **Users:** a test admin group. **Target resources:** **Microsoft Admin Portals**.
3. **Conditions > Filter for devices > Configure: Yes**. Choose **Exclude filtered devices from policy** and build a rule such as `device.extensionAttribute1 -eq "PAW"` (or `device.isCompliant -eq True`).
4. **Grant:** **Block access**. **Report-only**. **Create**.

Device attributes come from the device object in **Entra ID > Devices**, so you can tag privileged workstations with an extension attribute.

## Exercise 3 - Authentication context

Authentication context lets an app ask for stronger sign-in only when the user does something sensitive.

1. Go to **Entra ID > Conditional Access > Authentication context > New authentication context**.
2. **Name:** `Sensitive action`, **ID:** `c1`, tick **Publish to apps**. **Save**.
3. **New policy** `Step-up for c1`. **Users:** All users (exclude break-glass). **Target resources:** select **Authentication context** and choose `Sensitive action`. **Grant:** **Require authentication strength > Phishing-resistant MFA**. **On**.

Where it's used: SharePoint sites and sensitivity labels, **PIM role activation** (**Role settings > On activation, require: Microsoft Entra Conditional Access authentication context**, see [Lab 26](Lab-26-PIM-for-Entra-Roles.md)), and **protected actions** below.

## Exercise 4 - Protected actions

1. Make sure the `Step-up for c1` policy is **On** (not Report-only). Then go to **Entra ID > Roles & admins > Protected actions** and select **Add protected actions**.
2. Choose the authentication context `Sensitive action`.
3. Select **Select permissions** and add for example `microsoft.directory/conditionalAccessPolicies/delete` and `.../update`. **Add**, then **Save**.
4. Test: as an admin, open a Conditional Access policy. Editing is disabled with **Click here to reauthenticate**. Complete the stronger sign-in (for example a passkey) and editing unlocks.

Set up in this order: authentication context, then the Conditional Access policy, then protected actions. Otherwise users can get repeated re-authentication prompts.

## Exercise 5 - Continuous access evaluation (CAE)

CAE is on by default. Apps that support it (Exchange Online, SharePoint, Teams, Microsoft Graph) get near-real-time events instead of waiting up to an hour for the token to expire.

1. Look at a policy's **Session > Customize continuous access evaluation**. Options: leave the default, or **Disable** CAE. **Strictly enforce location policies** makes IP-based policies apply immediately inside sessions.
2. Test: have Grady sign in to Outlook on the web. As admin, **disable** his account or **Revoke sessions** ([Lab 30](Lab-30-Authentication-Methods.md)). Within minutes (not an hour), Outlook asks him to sign in again.

Events that trigger CAE include account disabled or deleted, password reset, MFA enabled, admin session revoke, high user risk, and network location change.

## Exercise 6 - Session controls

In a test policy look at the other **Session** controls:

| Control | Use |
|---|---|
| Sign-in frequency | Re-authenticate every N hours/days or **Every time** |
| Persistent browser session | Stop "Stay signed in?" on shared PCs |
| Use app enforced restrictions | Limited web-only access in SharePoint/Exchange ([Lab 41](Lab-41-Defender-for-Cloud-Apps-Advanced.md)) |
| Use Conditional Access App Control | Defender for Cloud Apps proxy ([Lab 18](Lab-18-Conditional-Access-App-Control.md)) |
| Use Global Secure Access security profile | Web filtering ([Lab 29](Lab-29-Global-Secure-Access.md)) |

## Check it worked

Use **What If** ([Lab 13](Lab-13-Conditional-Access.md)) with a device platform and check the **Report-only** tab in sign-in logs for the template and device policies.

## Clean up

Delete the test policies (or leave them in Report-only), remove the protected actions, and delete the authentication context.

## Gotchas

- Up to **99** authentication contexts (`c1`-`c99`); deleting one in use breaks the apps relying on it.
- **Require compliant device** blocks browsers on unmanaged devices, including the admin's own laptop. Test in Report-only.
- Protected actions apply to **anyone** using the permission, whatever role gave it.

## Sources

- [Conditional Access templates](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-policy-common)
- [Filter for devices](https://learn.microsoft.com/entra/identity/conditional-access/concept-condition-filters-for-devices)
- [Target resources and authentication context](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-cloud-apps)
- [Add, test, or remove protected actions](https://learn.microsoft.com/entra/identity/role-based-access-control/protected-actions-add)
- [Continuous access evaluation](https://learn.microsoft.com/entra/identity/conditional-access/concept-continuous-access-evaluation)
