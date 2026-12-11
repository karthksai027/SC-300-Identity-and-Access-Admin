# Lab 37 - Publish an on-premises web app with Application Proxy

**Time:** about 40 minutes · **Licence:** Entra ID P1 · **Role:** Application Administrator

## Scenario

An old intranet site runs on a server inside the network. Staff working from home need it without a VPN, protected by Entra sign-in and Conditional Access.

## Why this lab exists

Not in the original course labs. The exam lists **design and implement integration for on-premises apps by using Microsoft Entra Application Proxy**.

## Before you start

- A **Windows Server 2016+** VM with IIS and a test site at `http://intranet.corp.contoso.local/` (or `http://<servername>/`).
- A second Windows Server (or the same one for the lab) for the **private network connector**. It needs outbound 80/443 only.
- On Windows Server 2019 and later, **HTTP/2 must be disabled** on the connector server for Application Proxy web apps.

## Exercise 1 - Install the private network connector

Application Proxy and Global Secure Access Private Access share the same connector.

1. On the connector server, sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Global Secure Access > Connect > Connectors** (also reachable from **Entra ID > Enterprise apps > Application proxy**).
3. Select **Download connector service**, accept the terms, and run the installer. Sign in as Application Administrator when asked.
4. Back in the portal, the connector shows **Active** in the **Default** group. Optionally create a group `Intranet-Connectors` and move it there.

## Exercise 2 - Publish the app

1. Go to **Entra ID > Enterprise apps > New application** and select **Add an on-premises application**.
2. Fill in:

   | Field | Value |
   |---|---|
   | Name | `Intranet` |
   | Internal URL | `http://intranet.corp.contoso.local/` |
   | External URL | `https://intranet-<tenant>.msappproxy.net/` (default) |
   | Pre Authentication | **Microsoft Entra ID** |
   | Connector Group | `Intranet-Connectors` (or Default) |

3. Leave **Additional settings** at the defaults. Select **Add**.
4. On the new app, open **Permissions** and select **Grant admin consent for <tenant>**, then **Accept** (required for new Application Proxy apps). **User.Read** (Delegated) should show as granted.
5. Select **Users and groups** and assign **Adele Vance**.

## Exercise 3 - Protect it

1. Create a Conditional Access policy: **Users:** Adele (or a group), **Target resources:** **Intranet**, **Grant:** **Require multifactor authentication**. **On**.
2. Optional: under the app's **Single sign-on**, choose **Integrated Windows Authentication** with Kerberos constrained delegation so users don't sign in twice (needs the connector server to be domain joined and delegation set in AD).

## Check it worked

1. From a PC **outside** the network, browse to the External URL as Adele.
2. You sign in with Entra (and MFA), then the intranet page opens.
3. In the app, select **Application proxy > Test Application** to run Microsoft's diagnostic and download a report if something fails.

## Clean up

Delete the `Intranet` app and the policy. Uninstall the connector if you don't need it for [Lab 29](Lab-29-Global-Secure-Access.md).

## Gotchas

- URLs must end with `/` and use names, not IP addresses.
- **Passthrough** pre-authentication sends anyone straight to the app. Use **Microsoft Entra ID** unless the app has its own strong sign-in.
- Install at least **two connectors** per group in production for availability.
- Links inside the app that point to internal names break unless you turn on **Translate URLs** or use a custom domain with the same name inside and out.

## Sources

- [Add an on-premises application for remote access through Application Proxy](https://learn.microsoft.com/entra/identity/app-proxy/application-proxy-add-on-premises-application)
- [Configure private network connectors](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-connectors)
