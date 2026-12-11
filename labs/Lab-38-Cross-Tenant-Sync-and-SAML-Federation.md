# Lab 38 - Cross-tenant synchronization and SAML/WS-Fed federation with partners

**Time:** about 45 minutes · **Licence:** Entra ID P1 in both tenants (ID Governance or Entra Suite in the source tenant to sync groups) · **Role:** Security Administrator (cross-tenant access settings); Hybrid Identity Administrator (sync configuration); External Identity Provider Administrator (federation)

## Scenario

Contoso has bought Fabrikam. Fabrikam users need to appear in Contoso's tenant automatically as **members**, without invitation emails. Separately, a supplier uses its own SAML identity provider, and their staff should sign in with it.

## Why this lab exists

Not in the original course labs. The exam lists **implement cross-tenant access settings**, **implement and manage cross-tenant synchronization**, and **configure external identity providers, including protocols such as SAML and WS-Fed**.

## Before you start

- **Two** tenants you control: **source** (Fabrikam, where users live) and **target** (Contoso, where they should appear). A second trial tenant works.
- Note both **tenant IDs** (Entra ID > Overview).

## Exercise 1 - Target tenant: allow sync in

Do this in **Contoso** (target).

1. Go to **Entra ID > External Identities > Cross-tenant access settings > Organization settings > Add organization**, enter Fabrikam's tenant ID, **Add**.
2. On Fabrikam's row, open **Inbound access** (shows **Inherited from default**).
3. On the **Cross-tenant sync** tab, tick **Allow user synchronization into this tenant**. **Save**. If asked **Enable cross-tenant sync and auto-redemption**, select **Yes**.
4. On the **Trust settings** tab, tick **Automatically redeem invitations with the tenant Fabrikam**. **Save**.

## Exercise 2 - Source tenant: configure sync

Do this in **Fabrikam** (source).

1. **External Identities > Cross-tenant access settings > Organization settings > Add organization**, enter Contoso's tenant ID.
2. Open **Outbound access** > **Trust settings**, tick **Automatically redeem invitations with the tenant Contoso**. **Save**.
3. Go to **Entra ID > Cross-tenant synchronization > Configurations > New configuration**, name it `To-Contoso`, **Create** (wait a few seconds).
4. Open it. Under **Admin credentials**, enter Contoso's **Tenant Id**, select **Test connection**, then **Create**.
5. **Provisioning > Properties > Basics** (pencil): **Scope** = **Sync only assigned users**. **Apply**.
6. **Users and groups > Add user/group**: assign two test users.
7. **Provisioning > Mappings > Provision Microsoft Entra ID Users**: look at **userType** (constant **Member** by default; set **Guest** if you prefer). Don't change the matching attribute **AltSecIdFromNetId**.
8. Optional: **Properties**, set a **Notification email** and keep **Prevent accidental deletion** on.
9. **Provision on demand**: pick one test user and **Provision**. Read each step's result.
10. **Overview > Start provisioning**. After that it runs about every 40 minutes.

## Exercise 3 - Trust MFA from the partner (optional)

In **Contoso**, Fabrikam's **Inbound access > Trust settings**: tick **Trust multifactor authentication from Microsoft Entra tenants** (and compliant devices if you like). Fabrikam users who did MFA at home aren't asked again by Contoso's Conditional Access.

## Exercise 4 - SAML/WS-Fed identity provider federation

For partners **not** on Entra ID (for example using AD FS, Okta or PingFederate) whose users you invite as guests.

1. In your tenant go to **Entra ID > External Identities > All identity providers**, open the **Custom** tab and select **Add new > SAML/WS-Fed**.
2. Fill in:

   | Field | Value |
   |---|---|
   | Display name | `Supplier IdP` |
   | Identity provider protocol | **SAML** (or WS-Fed) |
   | Domainless | leave cleared (domain-based federation) |
   | Domain name of federating IdP | `supplier.com` (their users' email domain) |
   | Metadata | **Parse metadata file**, or input manually: **Issuer URI**, **Passive authentication endpoint** (HTTPS), signing **Certificate**, and the **Metadata URL** (recommended, so the certificate renews automatically) |

3. **Save**. Allow 5-10 minutes before inviting anyone from that domain.
4. Give the partner the values for their side (SAML):

   | Partner IdP setting | Value |
   |---|---|
   | Assertion consumer service (reply URL) | `https://login.microsoftonline.com/login.srf` |
   | Audience | `https://login.microsoftonline.com/<tenant ID>/` |
   | NameID format | `urn:oasis:names:tc:SAML:2.0:nameid-format:persistent` |
   | Email claim | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` |
5. Invite `someone@supplier.com` as a guest ([Lab 05](Lab-05-Invite-Guest-Users.md)). On redemption they're redirected to their own IdP.

If you don't have a partner IdP, use the screens to understand the fields, or point it at a test Okta/AD FS instance.

## Check it worked

In **Contoso > Entra ID > Users**, the Fabrikam users appear with **User type = Member** and **Creation type = Invitation**, no emails sent. They can open Contoso apps they're assigned to. Changes are logged in **Provisioning logs** (source) and **Audit logs** (target, actor **Microsoft.Azure.SyncFabric**).

For federation: the guest from `supplier.com` is sent to the partner's sign-in page, and in **Users** their **Identities** show the partner's issuer.

## Clean up

Stop provisioning and delete the configuration (source); remove the organization entries (both); delete the SAML/WS-Fed provider.

## Gotchas

- Cross-tenant sync creates **B2B users** in the target. Removing a user from scope in the source can **delete** them in the target, so keep accidental-deletion protection on.
- If the partner's sign-in endpoint is on a **different domain** than their email domain, they must add a `DirectFedAuthUrl` **TXT** record to their DNS.
- To make federation win over other methods for a domain, move **SAML/WS-Fed identity providers** to the top of the **Redemption order** in cross-tenant access settings (inbound).
- Deleting the federation can stop existing federated guests signing in; use **Reset redemption status** to move them to another method.

## Sources

- [Configure cross-tenant synchronization](https://learn.microsoft.com/entra/identity/multi-tenant-organizations/cross-tenant-synchronization-configure)
- [Cross-tenant access settings](https://learn.microsoft.com/entra/external-id/cross-tenant-access-settings-b2b-collaboration)
- [Federation with SAML/WS-Fed identity providers for guest users](https://learn.microsoft.com/entra/external-id/direct-federation)
