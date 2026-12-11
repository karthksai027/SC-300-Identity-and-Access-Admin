# Lab 07 (optional) - Hybrid identity with Microsoft Entra Cloud Sync

**Time:** about 60 minutes (most of it waiting for VMs) · **Licence:** Entra ID Free (P1 for writeback) · **Role:** Hybrid Identity Administrator; Domain Admin on-premises

## Scenario

Your users live in on-premises Active Directory. Sync them to Microsoft Entra ID so they use one identity for both.

## Before you start

- A Windows Server 2016 or later VM, promoted to a domain controller for a test domain (for example `corp.contoso.local`), with at least 4 GB RAM, .NET Framework 4.7.1+ and **TLS 1.2** enabled.
- Outbound internet access from the server on 443 (and 80 for certificate revocation checks).
- A **Hybrid Identity Administrator** account in Entra.
- A few test users in an OU called `Sync`.

## Exercise 1 - Get AD ready

1. On the DC, open **Active Directory Domains and Trusts**, right-click the top node, select **Properties**, and add an **alternative UPN suffix** that matches a verified domain in your tenant (see [Lab 02](Lab-02-Tenant-Properties.md)). If you don't have one, skip this; users sync as `<user>@<tenant>.onmicrosoft.com`.
2. In **Active Directory Users and Computers**, create the OU `Sync` and a few users in it. Set their UPN suffix to the one from step 1.

## Exercise 2 - Install the provisioning agent

1. On the server, sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) as Hybrid Identity Administrator.
2. Go to **Entra ID > Entra Connect > Cloud sync**.
3. Select **Agents** (or **Agent**) on the left, then **Download on-premises agent**, then **Accept terms & download**.
4. Run `AADConnectProvisioningAgentSetup.exe`, accept the licence and select **Install**.
5. In the wizard, sign in with the Hybrid Identity Administrator account.
6. Choose **Create gMSA** (recommended), enter domain admin credentials when asked, and add your domain.
7. Select **Confirm** and finish.
8. Back in the admin center, **Cloud sync > Agents** should list the agent as **Active**.

## Exercise 3 - Configure sync

1. In **Cloud sync**, select **New configuration > AD to Microsoft Entra ID sync**.
2. Pick your domain, tick **Enable password hash sync**, and select **Create**.
3. On the **Get started** page, open **Scoping filters**, choose **Selected organizational units**, and add the `Sync` OU's distinguished name (for example `OU=Sync,DC=corp,DC=contoso,DC=local`). Save.
4. Leave attribute mappings as they are.
5. Use **Provision on demand**: enter one test user's DN and select **Provision**. Check the result for each step.
6. When that works, open **Properties** and select **Enable** to start the regular sync (every 2 minutes).

## Connect Sync instead

Use **Entra Connect Sync** (download from **Entra ID > Entra Connect > Connect Sync**) if you need things Cloud Sync doesn't do, such as device writeback, pass-through authentication, or syncing very large directories with complex custom rules. Check Microsoft's comparison table before choosing.

## Check it worked

1. Go to **Entra ID > Users > All users**. The synced users show **On-premises sync enabled = Yes**.
2. Sign in as one of them at `https://myapps.microsoft.com` with their AD password.
3. Change a user's **Job title** in AD, wait a few minutes, and check it updated in Entra.

## Clean up

Disable the configuration, then delete it. Uninstall the agent from the server and delete the VM when done.

## Gotchas

- Users sync with the `.onmicrosoft.com` suffix if their UPN suffix isn't a **verified** domain in Entra.
- Synced users must be changed **in AD**, not in Entra. Most fields are read-only in the cloud.
- Don't run Cloud Sync and Connect Sync over the **same** objects unless you're following Microsoft's pilot/migration guide.

## Sources

- [Install the Microsoft Entra provisioning agent](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-install)
- [Cloud Sync configuration](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-configure)
- [Install your synchronization tool](https://learn.microsoft.com/entra/identity/hybrid/install)
