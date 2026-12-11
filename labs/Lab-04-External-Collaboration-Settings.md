# Lab 04 - Configure external collaboration settings

**Time:** about 10 minutes · **Licence:** Entra ID Free · **Role:** Global Administrator (or External Identity Provider Administrator for the identity provider part)

## Scenario

Your organisation wants to work with approved partners as guests, but with tight limits on who can invite them and what they can see.

## Exercise 1 - Check identity providers

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > External Identities > All identity providers**.
3. On the **Built-in** tab, select **Email one-time passcode**. Make sure it's enabled (in the UI this is usually **Yes** or the default setting). **Save** if you changed it.

Email one-time passcode lets a guest without a Microsoft or Google account sign in with a code sent to their email.

## Exercise 2 - External collaboration settings

1. Go to **Entra ID > External Identities > External collaboration settings**.
2. **Guest user access:** select **Guest user access is restricted to properties and memberships of their own directory objects (most restrictive)**.

   | Option | What guests can see |
   |---|---|
   | Same access as members (most inclusive) | Same as employees |
   | Limited access (default) | Can't list users and groups, but can see some details if they know what to look for |
   | Restricted to their own objects (most restrictive) | Only their own profile, no other users or group memberships |

3. **Guest invite settings:** select **Member users and users assigned to specific admin roles can invite guest users including guests with member permissions**. The other options go from "Anyone in the organization..." (most open) to "No one in the organization..." (most closed).
4. **Enable guest self-service sign up via user flows:** set to **Yes**. This allows apps you build to let partners sign themselves up. It doesn't affect Microsoft apps like Teams or SharePoint.
5. **External user leave settings:** leave **Allow external users to remove themselves from your organization** set to **Yes** (Microsoft's recommendation).
6. **Collaboration restrictions:** leave **Allow invitations to be sent to any domain** for the lab. Note the two other options: an **allow list** or a **deny list** of domains. You can use one, not both.
7. Select **Save**.

## Exercise 3 - Look at cross-tenant access settings

1. Go to **Entra ID > External Identities > Cross-tenant access settings**.
2. Open **Default settings** and look at **Inbound access** and **Outbound access**. These decide whether B2B collaboration and B2B direct connect are allowed with other Entra tenants by default.
3. Note the **Trust settings** under inbound: you can trust MFA and device compliance claims from a partner tenant so their users aren't asked to do MFA twice.

Don't change anything here for the lab.

## Check it worked

Sign in as a normal user (for example Adele) and try **Entra ID > Users > New user > Invite external user**. With the setting above, members can invite. Change the invite setting to **Only users assigned to specific admin roles** and try again to see the difference.

## Clean up

If you changed **Guest invite settings** while testing, set it back. Leave **Guest user access** on the most restrictive option unless a later lab needs guests to see other users.

## Gotchas

- The domain allow/deny list only affects **new invitations**. Guests who already accepted aren't removed.
- These settings don't override **SharePoint/OneDrive** sharing settings, and SharePoint can be more restrictive than Entra.
- Changing **Guest user access** can take up to 60 minutes to apply.

## Sources

- [Configure external collaboration settings](https://learn.microsoft.com/entra/external-id/external-collaboration-settings-configure)
- [Add self-service sign-up user flows for B2B](https://learn.microsoft.com/entra/external-id/self-service-sign-up-user-flow)
- [Cross-tenant access overview](https://learn.microsoft.com/entra/external-id/cross-tenant-access-overview)
