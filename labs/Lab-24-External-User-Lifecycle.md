# Lab 24 - Manage the lifecycle of external users

**Time:** about 10 minutes · **Licence:** Entra ID P2 or ID Governance · **Role:** Identity Governance Administrator

## Scenario

Partners get into your tenant through access packages. When their last access package ends, their guest account should be blocked and then deleted automatically, not left behind.

## Exercise 1 - Configure the lifecycle

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **ID Governance > Entitlement management > Control configurations**.
3. On the **Lifecycle of external users** card, select **View settings**, and check:

   | Setting | Value | Effect |
   |---|---|---|
   | Block external user from signing in to this directory | **Yes** | Blocked as soon as their last access package assignment ends |
   | Remove external user | **Yes** | Their guest account is deleted after the delay |
   | Number of days before removing external user from this directory | **30** | Time to restore them if it was a mistake |

4. Select **Save**.

Set the days to **0** to remove immediately. Changing these settings only affects users who lose their last assignment **after** the change.

## Exercise 2 - Guests not brought in by entitlement management

These settings only apply to guests **invited through an access package**. For everyone else:

1. Create an access review as in [Lab 25](Lab-25-Access-Reviews.md), scoped to **Guest users only** across Microsoft 365 groups, or set it up for **inactive** guests.
2. In **Settings**, set **Action to apply on denied guest users** to **Block user from signing-in for 30 days, then remove user from the tenant**.

## Check it worked

With a test guest who got access through an access package: remove their assignment (or let it expire). Their account shows **Account enabled = No** soon after, and is deleted after the number of days you set.

## Clean up

Leave the settings on. They're Microsoft's recommended practice.

## Gotchas

- A blocked external user **can't request** new access packages, because they can't sign in. Don't turn blocking on if partners regularly move between packages.
- A guest invited through an access package is removed even if someone later gave them other access (a SharePoint site, a Team). Check before relying on this in production.
- Only accounts that entitlement management invited (or that were converted to **governed**) are affected. A guest who was already in the directory before their first request isn't deleted.
- Removal happens **without notification** to the guest.

## Sources

- [Govern access for external users in entitlement management](https://learn.microsoft.com/entra/id-governance/entitlement-management-external-users)
- [Use access reviews to remove external users](https://learn.microsoft.com/entra/id-governance/access-reviews-external-users)
