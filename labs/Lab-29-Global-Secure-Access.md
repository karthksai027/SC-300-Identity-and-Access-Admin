# Lab 29 - Global Secure Access: Microsoft traffic, Private Access and Internet Access

**Time:** about 60 minutes · **Licence:** Entra ID P1 for the Microsoft traffic profile; **Microsoft Entra Private Access** and **Internet Access** (or **Entra Suite**) for the other two · **Role:** Global Secure Access Administrator; Application Administrator; Conditional Access Administrator

## Scenario

Replace the VPN and add a web filter, all tied to Entra identity. Route Microsoft 365 traffic through Global Secure Access, publish an internal file server with Private Access, and block a website category with Internet Access.

## Why this lab exists

Not in the original course labs. The SC-300 exam (skills as of 28 October 2026) has a whole section, **Implement Global Secure Access**: deploy clients, Private Access, Internet Access, and the Microsoft traffic profile.

## Before you start

- A **Windows 10/11** test PC (64-bit) that is **Entra joined** or hybrid joined, with local admin rights. Entra registered devices only get Private Access traffic.
- For Private Access: a **Windows Server 2016+** VM on your "internal" network with a file share or web app, plus a second server (or the same one) for the connector.
- Exclude your break-glass account from any Conditional Access policy.

## Exercise 1 - Turn on Global Secure Access and the Microsoft traffic profile

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) as Global Secure Access Administrator.
2. Go to **Global Secure Access**. If prompted, select **Activate** to onboard the tenant.
3. Go to **Global Secure Access > Connect > Traffic forwarding**.
4. Turn on the **Microsoft traffic profile**. Under **User and group assignments**, assign a test group (or all users for the lab).

The Microsoft traffic profile (Exchange Online, SharePoint/OneDrive, Teams, Entra ID) needs only Entra ID P1. It's evaluated first, then Private Access, then Internet Access.

## Exercise 2 - Install the client

1. Go to **Global Secure Access > Connect > Client download** and select **Download Client** (Windows).
2. On the test PC, run `GlobalSecureAccessClient.exe` as admin and accept the terms. It signs in silently with the Entra user (or asks).
3. The tray icon turns **green** and shows **Global Secure Access - Connected**.
4. Right-click the icon, open **Advanced Diagnostics > Forwarding profile**, and check that rules for **Microsoft 365** are listed.
5. Open Outlook on the web. In **Global Secure Access > Monitor > Traffic logs**, you see the session.

For many devices, deploy the client with Intune as a Win32 app (`/quiet` install).

## Exercise 3 - Private Access with Quick Access

### Task 1 - Install a private network connector

1. On the connector server, sign in to the admin center and go to **Global Secure Access > Connect > Connectors** (shown as **Connectors and sensors** in some tenants).
2. Select **Download connector service**, accept the terms, and run the installer. Sign in with an **Application Administrator** account when asked.
3. Back in the portal, the connector shows as **Active**. Select **New Connector Group**, name it `Lab-Connectors`, and move the connector into it.

### Task 2 - Configure Quick Access

1. Go to **Global Secure Access > Applications > Quick access**.
2. **Name:** `Quick Access`. **Connector group:** `Lab-Connectors`. Select **Save**.
3. Select **Add Quick Access application segment**:

   | Destination type | Value | Ports |
   |---|---|---|
   | Fully qualified domain name | `fileserver.corp.contoso.local` (your server) | `445` |
   | IP address range (CIDR) | your internal subnet, for example `10.0.0.0/24` | `3389` |

4. Select **Apply**, then **Save**.
5. On **Private DNS**, tick the box and add your internal DNS suffix (for example `corp.contoso.local`).
6. Select **Edit application settings > Users and groups** and assign your test user (direct assignment or a group; nested groups aren't supported).

### Task 3 - Turn on the Private Access profile

1. Go to **Global Secure Access > Connect > Traffic forwarding** and turn on the **Private access profile**. Assign the test user.
2. On the test PC (off the internal network), open `\\fileserver.corp.contoso.local\share`. It opens with no VPN.

Optional: target the **Quick Access** app in a Conditional Access policy that requires MFA, so reaching internal resources prompts for MFA.

## Exercise 4 - Internet Access web content filtering

1. Go to **Global Secure Access > Connect > Traffic forwarding** and turn on the **Internet access profile** for the test user.
2. Go to **Global Secure Access > Secure > Web content filtering policies > Create policy**. **Name:** `Block gambling`, **Action:** Block. Select **Add rule**: choose the **Gambling** category, and add an FQDN rule for a test site (domain only, for example `example.com`, no `https://`). Create the policy.
3. Go to **Global Secure Access > Secure > Security profiles > Create profile**. Name it `Lab profile`, select **Link a policy > Existing policy**, pick `Block gambling`, and create the profile.
4. In **Entra ID > Conditional Access > New policy**:
   - **Users:** the test user
   - **Target resources:** **All internet resources with Global Secure Access**
   - **Session:** **Use Global Secure Access security profile** > `Lab profile`
   - **Enable policy:** **On**

## Check it worked

1. On the test PC, browse to the blocked site. HTTPS sites show a connection reset; HTTP sites show a block page.
2. In **Global Secure Access > Monitor > Traffic logs**, the request shows as **Blocked** with the policy name.
3. Filtering changes apply in a few minutes, but a newly linked security profile can take **60-90 minutes**. To speed up testing, select **Revoke sessions** on the user's overview page.

## Clean up

Turn off the Internet and Private access profiles, delete the Conditional Access policy, uninstall the client, and remove the connector.

## Gotchas

- The **baseline profile** (priority 65000) applies to everyone without a Conditional Access policy, and is the only option for remote network (branch) traffic.
- **Microsoft traffic + Conditional Access:** with **compliant network** checks you can require that Microsoft 365 is reached only through Global Secure Access.
- The connector needs **outbound** 80/443 only; no inbound firewall rules.
- If users connect but nothing routes, check the profile is **assigned** to them, not just turned on.

## Sources

- [Install the Global Secure Access client for Windows](https://learn.microsoft.com/entra/global-secure-access/how-to-install-windows-client)
- [Traffic forwarding profiles](https://learn.microsoft.com/entra/global-secure-access/concept-traffic-forwarding)
- [Configure Quick Access](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-quick-access)
- [Configure private network connectors](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-connectors)
- [Configure web content filtering](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-web-content-filtering)
