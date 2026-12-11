# Lab 03 - Groups and group-based licensing

**Time:** about 35 minutes · **Licence:** Entra ID P1 for dynamic groups and group licensing · **Role:** Groups Administrator + License Administrator

## Scenario

Stop assigning licences one user at a time. Create a security group, give the group an Office licence, then build a Microsoft 365 group and a dynamic group that keeps its own membership up to date.

## Before you start

- **Delia Dennis** should have no Office licence (check in the Microsoft 365 admin center under **Users > Active users**).
- Your tenant needs spare **Office 365 E3** or **Microsoft 365 E5** licences.

## Exercise 1 - Security group with a licence

### Task 1 - Confirm Delia has no Office

1. In an InPrivate window, go to `https://www.microsoft365.com` and sign in as Delia.
2. Office apps either aren't there or show a "no licence" message. Close the window.

### Task 2 - Create the group

1. In the **Microsoft Entra admin center**, go to **Entra ID > Groups > All groups** and select **New group**.
2. Set:

   | Setting | Value |
   |---|---|
   | Group type | Security |
   | Group name | `sg-SC300-O365` |
   | Membership type | Assigned |
   | Owners | your admin account |
   | Members | Delia Dennis |

3. Select **Create**.

### Task 3 - Give the group a licence

1. Open the **Microsoft 365 admin center** (`https://admin.microsoft.com`) > **Billing > Licenses**.
2. Select **Office 365 E3** (or your E5), then **Assign licenses**.
3. Search for **sg-SC300-O365**, select it and select **Assign**.
4. In Entra, open the group and select **Licenses**. The licence is listed (read-only). It may take a few minutes.

### Task 4 - Confirm Delia now has Office

Sign in as Delia again at `https://www.microsoft365.com`. The apps should be there. Allow a few minutes for the licence to apply.

## Exercise 2 - Microsoft 365 group

1. In Entra, select **New group** again.
2. Set **Group type** to **Microsoft 365**, name it `Northwest Sales`, membership **Assigned**, owner yourself, members **Alex Wilber** and **Bianca Pisani**.
3. Select **Create**.

A Microsoft 365 group also gets a shared mailbox, calendar, SharePoint site and Planner. A security group doesn't. Use security groups for access and licensing, Microsoft 365 groups for collaboration.

## Exercise 3 - Dynamic group

1. Select **New group**. **Group type:** Security, **Name:** `SC300-AllUsers-Dynamic`, **Membership type:** **Dynamic User**, owner yourself.
2. Under **Dynamic user members**, select **Add dynamic query**.
3. Select **Edit** above the **Rule syntax** box and enter:

   ```text
   user.objectId -ne null
   ```

4. Select **OK**, then **Save**, then **Create**.
5. Wait (processing can take from a few minutes to much longer in big tenants), then open the group and check **Members**. Everyone is there, guests included.

### Try other rules

Open the group, select **Dynamic membership rules**, and try:

```text
(user.objectId -ne null) and (user.userType -eq "Guest")
(user.objectId -ne null) and (user.userType -eq "Member")
(user.department -eq "Sales") and (user.accountEnabled -eq true)
```

Use **Validate Rules** to test a rule against a few users before saving.

## Exercise 4 - Report on licences

1. In the **Microsoft 365 admin center**, go to **Billing > Licenses**. Each product shows **Assigned** and **Available** licences. Open **Office 365 E3** to see who has it and whether it came from a **group** or **direct** assignment.
2. Go to **Reports > Usage** for active-user reports per product, to spot paid licences nobody uses.
3. In the Entra admin center, open **sg-SC300-O365 > Licenses**. Any member whose licence failed (no licences left, conflicting plans, no usage location) is listed with the error.
4. With PowerShell:

   ```powershell
   Connect-MgGraph -Scopes "Organization.Read.All","User.Read.All"
   Get-MgSubscribedSku | Select SkuPartNumber, ConsumedUnits, @{n='Enabled';e={$_.PrepaidUnits.Enabled}}
   Get-MgUser -Filter "assignedLicenses/`$count eq 0" -ConsistencyLevel eventual -CountVariable c -All | Select DisplayName, UserPrincipalName
   ```

   The first command shows used against bought per licence; the second lists unlicensed users.

## Check it worked

1. Delia can open the Office apps at `https://www.microsoft365.com`.
2. `Northwest Sales` shows **Group type = Microsoft 365** with Alex and Bianca as members.
3. `SC300-AllUsers-Dynamic` has every user as a member, and **Membership processing status** shows **Update complete**.

## Clean up

Remove the licence from **sg-SC300-O365** in the Microsoft 365 admin center before deleting the group, otherwise Delia keeps it until processing catches up. Delete the dynamic group.

## Gotchas

- **Usage location:** users without one get the tenant's location when they receive a licence through a group.
- A licence that fails to apply (not enough licences, or a conflicting service plan) shows as an **error state** on the group. Check the group's licence page in the Microsoft 365 admin center.
- You can't add members by hand to a dynamic group, and you can't put a dynamic group inside another group to get its membership.

## Sources

- [Assign or unassign licenses to a group in the Microsoft 365 admin center](https://learn.microsoft.com/microsoft-365/admin/manage/manage-group-licenses)
- [What is group-based licensing](https://learn.microsoft.com/microsoft-365/admin/manage/manage-group-licenses)
- [Create or update a dynamic membership group](https://learn.microsoft.com/entra/identity/users/groups-create-rule)
