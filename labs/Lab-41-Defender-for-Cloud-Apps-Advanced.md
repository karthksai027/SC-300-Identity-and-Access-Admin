# Lab 41 - Defender for Cloud Apps: app connectors, OAuth app policies and app-enforced restrictions

**Time:** about 30 minutes · **Licence:** Defender for Cloud Apps (Microsoft 365 E5); Entra ID P1 for Conditional Access · **Role:** Security Administrator; SharePoint Administrator for Exercise 3

## Scenario

Get visibility into what happens **inside** Microsoft 365, catch risky third-party apps that users have consented to, and let people on personal devices read SharePoint files without downloading them.

## Why this lab exists

[Labs 17](Lab-17-Defender-for-Cloud-Apps-Discovery.md) and [18](Lab-18-Conditional-Access-App-Control.md) cover discovery and App Control. The exam also lists **configure connected apps**, **implement and manage policies for OAuth apps**, and **implement application-enforced restrictions**.

## Exercise 1 - Connect Microsoft 365 with an app connector

App connectors use the app's API, so Defender sees activities and files without a proxy.

1. Sign in to the **Microsoft Defender portal** (`https://security.microsoft.com`).
2. Go to **Settings > Cloud Apps > Connected apps > App Connectors**.
3. If **Microsoft 365** isn't connected, select **Connect an app > Microsoft 365**, tick all components (activities, files, Entra ID management events and sign-ins) and **Connect**.
4. Look at the list: other connectors exist for Google Workspace, Salesforce, AWS, GitHub and more. Each shows **Status** and **Last activity**.
5. After a while, **Cloud Apps > Activity log** fills with Microsoft 365 activities, and **Cloud Apps > Files** lists SharePoint/OneDrive files.

## Exercise 2 - OAuth apps and app governance

1. Go to **Cloud Apps > OAuth apps** (or **Cloud Apps > App governance**). You see third-party apps users have consented to, the permissions they hold, and how many users.
2. Open an app and check **Permission level** (high/medium/low), publisher verification and the user list.
3. Create a policy: **Cloud Apps > Policies > Policy management > Threat detection** tab, **Create policy > OAuth app policy**.
   - **Name:** `High-permission apps used by many`
   - Filters: **Permission level** equals **High**, **Community use** is **Uncommon**, **Authorized by** greater than 5 users
   - **Governance actions:** optionally **Revoke app** for Microsoft 365
   - Create.
4. Under **App governance > Policies**, look at the predefined policies and templates (for example new app with high-privilege permissions, overprivileged apps).

From the OAuth app page you can mark an app **Approved** or **Banned**. Banning disables the matching enterprise app so users can't sign in to it.

## Exercise 3 - App-enforced restrictions for SharePoint

1. As SharePoint Administrator, open the **SharePoint admin center > Policies > Access control > Unmanaged devices** and choose **Allow limited, web-only access**. **Save**. This creates/uses Conditional Access policies behind the scenes.
2. Or build it yourself in Entra: **Conditional Access > New policy**, **Users:** a test group, **Target resources:** **Office 365 SharePoint Online**, **Session:** **Use app enforced restrictions**. **On**.
3. On a personal (non-compliant, not joined) device, sign in to SharePoint as the test user. A banner says access is limited: files open in the browser, but **Download**, **Print** and **Sync** are blocked.

Exchange Online has the same control (`OwaMailboxPolicy` with conditional access settings) for Outlook on the web.

## Check it worked

- Activity log shows Microsoft 365 events with **Source = App connector**.
- The OAuth app policy appears in **Policy management** with matches (if any apps qualify).
- The test user on the personal device can't download from SharePoint.

## Clean up

Delete the OAuth policy, set SharePoint unmanaged device access back to **Allow full access**, and delete the Conditional Access policy.

## Gotchas

- App-enforced restrictions only work with apps that support them (SharePoint, OneDrive, Exchange Online). For other apps use Conditional Access App Control.
- Revoking an OAuth app removes consent but users can consent again unless user consent settings ([Lab 21](Lab-21-Admin-Consent.md), [Lab 36](Lab-36-SAML-SSO-App-Roles-Collections.md)) stop them.
- Connector data can take hours to appear the first time.

## Sources

- [Connect apps to get visibility and control](https://learn.microsoft.com/defender-cloud-apps/enable-instant-visibility-protection-and-governance-actions-for-your-apps)
- [Create policies to control OAuth apps](https://learn.microsoft.com/defender-cloud-apps/app-permission-policy)
- [App governance OAuth app policies](https://learn.microsoft.com/defender-cloud-apps/app-governance-app-policies-create)
- [Control access from unmanaged devices (SharePoint)](https://learn.microsoft.com/sharepoint/control-access-from-unmanaged-devices)
