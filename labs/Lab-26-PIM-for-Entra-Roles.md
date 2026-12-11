# Lab 26 - Privileged Identity Management for Microsoft Entra roles

**Time:** about 30 minutes · **Licence:** Microsoft Entra ID P2 or ID Governance (for every user with an eligible assignment) · **Role:** Privileged Role Administrator or higher

## Scenario

Admins shouldn't hold powerful roles all day. Make **Miriam Graham** *eligible* for **Compliance Administrator**, so she has to activate it when she needs it, with MFA, a reason and an approval, and the role switches itself off afterwards.

## Before you start

- Demo user **Miriam Graham**, with a P2 or ID Governance licence assigned.
- Miriam must be able to do MFA (register her first if needed; see [Lab 15](Lab-15-MFA-Registration-Policy.md)).

## Exercise 1 - Role settings: require approval

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) as at least a Privileged Role Administrator.
2. Go to **ID Governance > Privileged Identity Management > Microsoft Entra roles > Roles**.
3. Search for and select **Compliance Administrator**.
4. Select **Role settings** to see the current settings, then **Edit**.
5. On the activation settings, look at:
   - **Activation maximum duration** (hours)
   - **On activation, require**: multifactor authentication, or a Conditional Access authentication context
   - **Require justification on activation**
   - **Require approval to activate**
6. Tick **Require approval to activate**, select **Select approvers**, add your admin account, and select **Select**.

   Microsoft recommends at least two approvers in real life. The first one to respond decides.
7. Select **Update**.

Settings are per role. Changing Compliance Administrator doesn't affect any other role.

## Exercise 2 - Make Miriam eligible

1. Still in **Microsoft Entra roles > Roles**, select **Add assignments**.
2. Under **Select role**, choose **Compliance Administrator**.
3. Under **Select member(s)**, pick **Miriam Graham** and select **Next**.
4. On the settings step, set **Assignment type** to **Eligible**.
   - **Eligible**: she has to activate it (MFA, reason, approval).
   - **Active**: she has it all the time, no action needed.
5. Choose **Time-bound** with an end date a month from now, or **Permanent** for the lab.
6. Select **Assign**.

## Exercise 3 - Miriam activates the role

1. Open an InPrivate window, go to `https://entra.microsoft.com`, and sign in as Miriam.
2. Go to **ID Governance > Privileged Identity Management > My roles** and select **Microsoft Entra roles**.
3. On the **Eligible assignments** tab, find **Compliance Administrator** and select **Activate**.
4. Select **Additional verification required** and complete MFA. Then select **Activate before proceeding**.
5. In **Reason**, enter something like `Investigating a DLP alert`. Change the duration if you want.
6. Select **Activate**. Because approval is required, you'll see that the request is pending.
7. To follow it, go to **Privileged Identity Management > My requests** and check the **Request Status** column.

## Exercise 4 - Approve the request

1. Back as your admin account, go to **ID Governance > Privileged Identity Management > Approve requests**.
2. Select Miriam's request, add a short justification, and approve it.
3. As Miriam, refresh **My roles**. Compliance Administrator now shows under **Active assignments**, with an end time.

## Exercise 5 - Change or remove the assignment

1. As admin, go to **Microsoft Entra roles > Roles** and select **Compliance Administrator**.
2. On the **Eligible** (or **Active**) tab, find Miriam's assignment.
3. Select **Update** to see the options, then close it.
4. Select **Remove** and confirm. This won't work within 5 minutes of making the assignment.

## Check it worked

1. Miriam's **My roles > Active assignments** showed Compliance Administrator with an end time after approval.
2. **Privileged Identity Management > Microsoft Entra roles > Resource audit** shows the activation request, your approval, and the removal.

## Clean up

Remove Miriam's assignment if you haven't, and set **Require approval to activate** back off for Compliance Administrator.

## Gotchas

- **Licences:** every user with an *eligible* assignment needs P2 or ID Governance, not just the admin setting it up.
- **The last Global Administrator** assignment (active or eligible) can't be removed. PIM blocks this so you can't lock yourself out.
- **Restricting scope** (for example to an administrative unit) is set up from **Entra ID > Roles & admins** or from the administrative unit itself, not in this basic flow.
- **Activation can take a minute or two** to show up in the portal. Sign out and back in as Miriam if the role doesn't seem to apply.

## Sources

- [Assign Microsoft Entra roles in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-how-to-add-role-to-user)
- [Configure Microsoft Entra role settings in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
- [Activate a Microsoft Entra role in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-how-to-activate-role)
