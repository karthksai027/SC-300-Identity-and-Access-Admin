# Lab 00 - Set up a lab tenant

**Time:** about 20 minutes · **Licence:** trials (see below) · **Role:** Global Administrator of a tenant you own

## Scenario

Before any other lab you need a tenant you can break safely, with the premium licences the labs use, and an Azure subscription for the few labs that create VMs.

## Before you start

You need one of these:

| Option | Good for | Notes |
|---|---|---|
| Microsoft 365 E5 trial | Everything except the Azure labs | Includes Entra ID P2, Defender, Purview. Usually 1 month. |
| Free Entra tenant + Entra ID P2 trial | Identity-only labs | No Exchange/Teams/Office apps, so the licence labs are limited. |
| Microsoft 365 E5 developer sandbox | Everything | Only if you qualify for the Developer Program sandbox. |

For **Labs 10, 11, 16 and 27** you also need an **Azure subscription** (a free account or pay-as-you-go) linked to the same tenant.

## Exercise 1 - Get the licences

1. Sign in to the **Microsoft 365 admin center** (`https://admin.microsoft.com`) as a Global Administrator.
2. Go to **Billing > Purchase services** (in some tenants, **Marketplace**).
3. Search for **Microsoft 365 E5** (or **Microsoft Entra ID P2**) and select **Start free trial** (the button may say **Details** first).
4. Confirm. It can take a few minutes for the licences to show under **Billing > Licenses**.
5. If you plan to try Lab 22-25 in full, also look for a **Microsoft Entra ID Governance** trial. Some access review features need it.

## Exercise 2 - Check the tenant

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Overview**. The licence shown should now include **Microsoft Entra ID P2**. Sign out and back in if it doesn't.
3. Note the **Tenant ID** and **Primary domain** (`<something>.onmicrosoft.com`). You'll use both later.

## Exercise 3 - Create an emergency access account

1. Go to **Entra ID > Users > All users > New user > Create new user**.
2. Use something like `breakglass01@<tenant>.onmicrosoft.com`, display name `Emergency Access 01`, and a long random password stored somewhere safe.
3. Open the user, select **Assigned roles > Add assignments**, choose **Global Administrator**, set it as **Active**/**Permanent** and assign.
4. Register a phishing-resistant method (a FIDO2 key or passkey) for it if you have one. Since late 2024, admin portals require MFA for all accounts, break-glass included.

From now on, **exclude this account from every Conditional Access policy** you create.

## Exercise 4 - Demo users

The labs use the usual Microsoft demo names (Adele Vance, Alex Wilber, Allan Deyoung, Bianca Pisani, Chris Green, Debra Berger, Delia Dennis, Grady Archie, Miriam Graham, Pradeep Gupta, Raul Razo). A sandbox tenant already has them. In a plain trial tenant, create the ones each lab needs as you go (Lab 01 shows bulk creation).

## Check it worked

1. **Entra ID > Overview** shows **Microsoft Entra ID P2** (or the E5 trial).
2. **Entra ID > Roles & admins > Global Administrator > Assignments** lists your break-glass account.
3. Sign in once with the break-glass account in an InPrivate window to prove it works, then sign out.

## Clean up

Nothing to undo. Keep the tenant and the break-glass account for every other lab.

## Gotchas

- **Don't use a production tenant.** Several labs target "All users".
- Trials expire. Note the end date so a half-finished lab doesn't stop working mid-way.
- Some premium screens show an upgrade banner for a few minutes after a trial is activated. Wait, then sign out and in again.

## Sources

- [Microsoft Entra licensing](https://learn.microsoft.com/entra/fundamentals/licensing)
- [Manage emergency access accounts](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access)
