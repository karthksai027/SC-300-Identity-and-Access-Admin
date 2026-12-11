# Lab 11 - PIM for Azure resource roles

**Time:** about 15 minutes · **Licence:** Entra ID P2 or ID Governance; an Azure subscription · **Role:** Owner or User Access Administrator on the subscription

## Scenario

Admins shouldn't be permanent Contributors or Owners on a subscription. Use Privileged Identity Management (PIM) to make a user **eligible** for an Azure role, so they activate it only when needed.

## Before you start

- You're **Owner** or **User Access Administrator** on the subscription. Entra roles like Privileged Role Administrator don't give you this by default.
- A test user, for example **Alex Wilber**.

## Exercise 1 - Bring the subscription into PIM

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **ID Governance > Privileged Identity Management > Azure resources**.
3. Use the **Subscriptions** dropdown to find your subscription. If it isn't there, select **Discover resources**, tick it and select **Manage resource**, then confirm.
4. Select the subscription to open its PIM page.

## Exercise 2 - Make Alex eligible for Reader

1. On the subscription's PIM page, select **Roles** (or **Assignments**) and then **Add assignments**.
2. **Select role:** **Reader**. **Select member(s):** **Alex Wilber**. Select **Next**.
3. **Assignment type:** **Eligible**. Set it **Time-bound**, ending in a week, and select **Assign**.

Eligible means Alex has to activate the role. Active means he has it straight away.

## Exercise 3 - Alex activates the role

1. In an InPrivate window, sign in to `https://entra.microsoft.com` as Alex.
2. Go to **ID Governance > Privileged Identity Management > My roles > Azure resources**.
3. On **Eligible assignments**, select **Activate** next to Reader.
4. Complete MFA if asked, enter a **Reason** and select **Activate**.
5. Open `https://portal.azure.com` as Alex. The subscription is now visible. It disappears again when the activation ends.

## Exercise 4 - Change or remove the assignment

1. As admin, open the subscription in PIM and select **Assignments**.
2. On **Eligible assignments**, find Alex's row and look at the **Action** column: **Update** (change dates) and **Remove**.
3. Select **Remove**, then **Yes**.

## Exercise 5 (optional) - Role settings

On the subscription's PIM page, select **Settings**, then **Reader**, then **Edit**. You can set activation duration, require MFA and justification, require approval, and limit how long eligible assignments can last, just like for Entra roles in [Lab 26](Lab-26-PIM-for-Entra-Roles.md).

## Check it worked

1. Alex saw the subscription in the Azure portal only while Reader was active.
2. **Azure resources > (subscription) > Resource audit** in PIM shows the assignment, the activation and the removal.

## Clean up

Remove Alex's assignment. You can leave the subscription managed in PIM.

## Gotchas

- Assignments at a **management group** or **subscription** are inherited by everything underneath (resource groups, resources).
- Every user with an **eligible** assignment needs a P2 or ID Governance licence.
- You can't remove or change an assignment within **5 minutes** of creating it.

## Sources

- [Assign Azure resource roles in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-resource-roles-assign-roles)
- [Discover Azure resources to manage in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-resource-roles-discover-resources)
- [Configure Azure resource role settings in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-resource-roles-configure-role-settings)
