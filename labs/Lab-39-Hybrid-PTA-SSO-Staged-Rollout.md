# Lab 39 (optional) - Pass-through authentication, seamless SSO, staged rollout and Connect Health

**Time:** about 60 minutes · **Licence:** Entra ID Free (P1 for Connect Health) · **Role:** Hybrid Identity Administrator; Domain Admin on-premises

## Scenario

You run Entra Connect Sync with AD FS today. Management wants to drop AD FS. Learn the alternatives (password hash sync, pass-through authentication), give domain-joined PCs silent sign-in, move users off AD FS in stages, and watch health.

## Why this lab exists

[Lab 07](Lab-07-Hybrid-Identity-Cloud-Sync.md) covers Cloud Sync. The exam also lists **Entra Connect Sync**, **pass-through authentication**, **seamless SSO**, **migrate from AD FS**, and **Entra Connect Health**.

## Before you start

- The domain controller from Lab 07 (don't run Cloud Sync and Connect Sync for the same users at the same time; disable the Cloud Sync configuration first).
- A second domain-joined Windows Server (2016+) for the Connect Sync install and one more for a spare PTA agent (or reuse the DC for a lab only).

## Choose a sign-in method

| Method | Password checked | Needs on-prem when signing in? | Notes |
|---|---|---|---|
| **Password hash sync (PHS)** | In the cloud, against a hash of the hash | No | Simplest; enables leaked-credential detection. Microsoft's recommended default. |
| **Pass-through authentication (PTA)** | On-premises AD via agents | Yes, agents must be reachable | Use when passwords mustn't leave AD or for on-prem account policies at sign-in |
| **Federation (AD FS)** | AD FS servers | Yes | Most infrastructure; what you're migrating away from |

## Exercise 1 - Install Entra Connect Sync with PTA and seamless SSO

1. On the sync server, sign in to the **Microsoft Entra admin center** and download Connect Sync from **Entra ID > Entra Connect > Connect Sync** (download link on the page).
2. Run the wizard, choose **Customize**.
3. On **User sign-in**, select **Pass-through authentication** and tick **Enable single sign-on**.
4. Connect your Entra tenant (Hybrid Identity Administrator) and your AD forest (enterprise admin), filter to the `Sync` OU, and finish. Optionally tick **Password hash synchronization** in **Optional features** as a backup.
5. When asked for SSO, enter **domain admin** credentials. This creates the `AZUREADSSOACC` computer account in AD.

### Add a second PTA agent

1. Go to **Entra ID > Entra Connect > Connect Sync > Pass-through authentication**.
2. Download the **authentication agent** and install it on another server. Agents show as **Active** on that page. Use at least three in production.

## Exercise 2 - Make seamless SSO work on PCs

1. On the DC, create a GPO linked to the computers' OU: **User Configuration > Policies > Administrative Templates > Windows Components > Internet Explorer > Internet Control Panel > Security Page > Site to Zone Assignment List**, add `https://autologon.microsoftazuread-sso.com` with value **1** (Intranet).
2. In the same area enable **Allow updates to status bar via script** (Intranet zone).
3. On a domain-joined PC inside the network, browse to `https://myapps.microsoft.com` and enter only the user name. You're signed in without typing a password.

For Entra joined and hybrid joined Windows devices, the **Primary Refresh Token** already gives SSO; seamless SSO matters mainly for **domain-joined only** PCs.

## Exercise 3 - Staged rollout away from AD FS

If your domain is **federated**, test cloud authentication for a pilot group before converting the whole domain.

1. Go to **Entra ID > Entra Connect > Connect Sync** and, under **Staged rollout of cloud authentication**, select **Enable staged rollout for managed user sign-in**.
2. Turn on **Password Hash Sync** (or **Pass-through authentication**) and **Seamless single sign-on**.
3. For each, select **Manage groups** and add a **cloud security group** with the pilot users (up to 10 groups per feature, 200 users per group when first added, no nested or dynamic groups).
4. As a pilot user, open `https://myapps.microsoft.com` in a private window: you get the **Entra** sign-in page, not the AD FS page.
5. When everyone is tested, convert the domain to managed (`Update-MgDomain` / the Connect wizard **Change user sign-in**) and retire AD FS.

PHS and PTA can't both be enabled for staged rollout together.

## Exercise 4 - Entra Connect Health

1. The **Connect Health agent for sync** installs with Connect Sync. Agents for **AD FS** and **AD DS** are installed separately on those servers.
2. Open **Microsoft Entra Connect Health** (Azure portal search, or from **Entra ID > Entra Connect**).
3. Look at **Sync services**: last sync times, **Alerts** (for example export errors, password hash sync not running), and **Sync errors** (duplicate attributes, data mismatches).
4. Set up email notifications for alerts.

## Check it worked

- **Sign-in logs** for a pilot user show **Authentication requirement / Details** with **Pass-through authentication** or **Password hash sync**.
- The **Hybrid Auth** workbook (**Entra ID > Monitoring & health > Workbooks**) shows sign-ins by method.

## Clean up

Remove staged rollout groups, uninstall Connect Sync and agents, and delete the `AZUREADSSOACC` computer account if you remove seamless SSO.

## Gotchas

- **Roll over** the seamless SSO Kerberos key (`AZUREADSSOACC`) at least every 30 days (`Update-AzureADSSOForest`).
- If all PTA agents are down, users can't sign in. Keep PHS enabled as a fallback option.
- Smart lockout ([Lab 12](Lab-12-Smart-Lockout.md)) protects PTA users too; set the AD lockout threshold higher than Entra's.

## Sources

- [Migrate to cloud authentication using staged rollout](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-staged-rollout)
- [Pass-through authentication quickstart](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-pta-quick-start)
- [Seamless single sign-on quickstart](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-sso-quick-start)
- [Microsoft Entra Connect Health](https://learn.microsoft.com/entra/identity/hybrid/connect/whatis-azure-ad-connect)
