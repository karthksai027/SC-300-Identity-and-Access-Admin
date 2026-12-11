# Lab 34 - PIM for Groups, and PIM audit history and reports

**Time:** about 30 minutes · **Licence:** Entra ID P2 or ID Governance for every eligible user · **Role:** Privileged Role Administrator (or group owner for non-role-assignable groups)

## Scenario

The finance app grants admin rights to members of a security group. Nobody should be in that group permanently. Use PIM for Groups so people activate membership just in time, then use PIM's audit history to show an auditor who had access and when.

## Why this lab exists

Not in the original course labs. The exam lists **Plan and configure PIM for Groups** and **Analyze PIM audit history and reports**.

## Before you start

- [Lab 26](Lab-26-PIM-for-Entra-Roles.md) done (you know how PIM works for roles).
- Test user **Miriam Graham** with a P2 licence and MFA registered.

## Exercise 1 - Create the group and bring it into PIM

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Groups > All groups > New group**: **Security**, name `Finance-App-Admins`, membership **Assigned**, no members. **Create**.

   To use the group for **Entra roles**, you'd set **Microsoft Entra roles can be assigned to the group = Yes** here (it can't be changed later). Not needed for this lab.
3. Go to **ID Governance > Privileged Identity Management > Groups**.
4. Select **Discover groups**, tick `Finance-App-Admins`, select **Manage groups**, then **OK**.

## Exercise 2 - Settings for membership

1. Open `Finance-App-Admins` in PIM and select **Settings**, then **Member**, then **Edit**.
2. Set **Activation maximum duration** to **2 hours**, tick **On activation, require: Azure MFA**, **Require justification on activation**, and **Require approval to activate** with yourself as approver. **Update**.

Membership and ownership have **separate** settings.

## Exercise 3 - Make Miriam eligible

1. In the group's PIM page, select **Assignments > Add assignments**.
2. **Select role:** **Member**. **Select member(s):** Miriam. **Next**.
3. **Assignment type:** **Eligible**, time-bound for a month. **Assign**.

Assignments can't be shorter than 5 minutes or removed within 5 minutes of being made.

## Exercise 4 - Activate and approve

1. As Miriam (InPrivate), go to **ID Governance > Privileged Identity Management > My roles > Groups**.
2. On **Eligible assignments**, select **Activate** for `Finance-App-Admins`, complete MFA, enter a reason, and **Activate**.
3. As admin, go to **Privileged Identity Management > Approve requests**, open the **Groups** section and approve it.
4. Check **Entra ID > Groups > Finance-App-Admins > Members**: Miriam is a member now. After 2 hours she's removed automatically.

Common patterns:

| Pattern | Result |
|---|---|
| Group gets an **Azure role** or **app role** as active; users are **eligible members** of the group | One activation unlocks everything the group grants |
| **Role-assignable** group gets an Entra role; users eligible for membership | Alternative to assigning the role to each person in PIM |

## Exercise 5 - Audit history and reports

1. Go to **Privileged Identity Management > Microsoft Entra roles > Resource audit** (also **Groups > (group) > Resource audit**). Filter by time and see activations, approvals and assignment changes, with who did it.
2. Select **My audit** to see only your own actions.
3. Go to **Privileged Identity Management > Microsoft Entra roles > Alerts**. Look at alerts like **Roles are being assigned outside of PIM**, **There are too many Global Administrators**, **Potential stale accounts in a privileged role**. Select one and use **Fix** or **Dismiss**.
4. Optional: in **Entra ID > Monitoring & health > Audit logs**, filter **Service = PIM** and **Download** as CSV for an auditor.

## Exercise 6 - Review PIM access

Access reviews can target PIM assignments directly: **ID Governance > Privileged Identity Management > Microsoft Entra roles > Access reviews > New** (or for Groups and Azure resources). Reviewers decide whether each eligible/active assignment should stay.

## Check it worked

Resource audit shows Miriam's activation, your approval, and her automatic removal when the activation expired.

## Clean up

Remove Miriam's eligible assignment and stop managing the group in PIM (or delete the group).

## Gotchas

- Every user **eligible** for group membership needs a P2 or ID Governance licence.
- Activating group membership can take a few minutes to reach apps that cache group claims; users may need to sign out and in again.
- Changing a group to role-assignable later isn't possible. Create a new group if you need it.

## Sources

- [PIM for Groups](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/concept-pim-for-groups)
- [Assign eligibility for a group in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/groups-assign-member-owner)
- [Activate group membership or ownership](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/groups-activate-roles)
- [View audit history for Microsoft Entra roles in PIM](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-how-to-use-audit-log)
