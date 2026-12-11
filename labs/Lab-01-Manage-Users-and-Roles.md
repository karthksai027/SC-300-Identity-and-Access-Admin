# Lab 01 - Manage users and admin roles

**Time:** about 30 minutes · **Licence:** Entra ID Free (Exercise 2 differs with P2) · **Role:** User Administrator and Privileged Role Administrator

## Scenario

A new application administrator, Chris Green, is joining. Create his account, prove he has no admin rights, give him the **Application Administrator** role, then take it away again. Along the way, create users in bulk and restore a deleted user.

## Exercise 1 - Create Chris and check he has no rights

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Users > All users** and select **New user > Create new user**.
3. Fill in:

   | Setting | Value |
   |---|---|
   | User principal name | `ChrisG` |
   | Display name | `Chris Green` |
   | Password | **Auto-generate** (copy it) |

4. Select **Review + create**, then **Create**.
5. In an InPrivate window, sign in to `https://entra.microsoft.com` as Chris and change the password when asked.
6. Go to **Entra ID > Enterprise apps** and select **New application**. **Create your own application** is greyed out.
7. Sign out.

## Exercise 2 - Give Chris the Application Administrator role

1. As admin, go to **Entra ID > Users > All users** and select **Chris Green**.
2. Select **Assigned roles > Add assignments**.
3. Choose **Application Administrator** and select **Next** (with P2) or **Add** (without).
4. With P2 you now pick the **Assignment type**: choose **Active**, tick **Permanently assigned** (or set an end date), enter a justification and select **Assign**.
5. Refresh. The role appears on Chris's **Assigned roles** page.
6. Sign in as Chris again in an InPrivate window. Under **Enterprise apps > New application**, **Create your own application** is now available. Don't create anything; just close the pane and sign out.

Role changes can take a few minutes to apply. If the button is still greyed out, sign out, wait and try again.

## Exercise 3 - Remove the role from the role's side

1. Go to **Entra ID > Roles & admins** and select **Application Administrator**.
2. On **Assignments**, find Chris Green (check both the **Eligible** and **Active** tabs if you have P2).
3. Select **Remove** and confirm.

Same result as removing it from the user's page. This view is handier when you're auditing who holds a role.

## Exercise 4 - Bulk-create users

### Task 1 - From a CSV

1. Go to **Entra ID > Users > All users** and select **Bulk operations > Bulk create**.
2. Select **Download** to get the template. The first two rows are headers: keep them.
3. Add three test users. Only **Name**, **User name**, **Initial password** and **Block sign in (Yes/No)** are required.
4. Upload the file, wait for **File uploaded successfully**, and select **Submit**.
5. Check progress under **Bulk operation results**.

### Task 2 - With Microsoft Graph PowerShell

Run in PowerShell 7:

```powershell
Install-Module Microsoft.Graph.Users -Scope CurrentUser
Connect-MgGraph -Scopes "User.ReadWrite.All"

$pw = @{ Password = "<a long random password>"; ForceChangePasswordNextSignIn = $true }

New-MgUser -DisplayName "Lab Test User" -GivenName "Lab" -Surname "User" `
  -MailNickname "labtestuser" -UsageLocation "IN" `
  -UserPrincipalName "labtestuser@<tenant>.onmicrosoft.com" `
  -PasswordProfile $pw -AccountEnabled -Department "Research" -JobTitle "Tester"

Get-MgUser -Filter "startswith(displayName,'Lab Test')"
```

Set **UsageLocation**. Without it the user can't be given a licence later.

## Exercise 5 - Delete and restore a user

1. In **All users**, tick **Chris Green** and select **Delete**, then confirm.
2. Go to **Entra ID > Users > Deleted users**, select Chris and choose **Restore users**.
3. Back in **All users**, Chris is there with his group memberships and app assignments.

Deleted users stay restorable for **30 days**, then they're removed for good.

## Exercise 6 - Give Raul a Windows licence

1. Check **Raul Razo** has a **Usage location** (open his profile in Entra; edit **Properties** if it's empty).
2. Go to the **Microsoft 365 admin center** > **Billing > Licenses**, select **Windows 10/11 Enterprise E3** (or whatever Windows licence your tenant has), and select **Assign licenses**.
3. Add Raul and select **Assign**.
4. In Entra, open Raul's **Licenses** page. The licence shows there, read-only.

## Check it worked

1. **Entra ID > Roles & admins > Application Administrator > Assignments** no longer lists Chris.
2. **All users** shows the bulk-created users and the PowerShell user, and Chris is back after the restore.
3. Raul's **Licenses** page in Entra shows the Windows licence.

## Clean up

Delete the bulk-created test users if you don't need them. Keep Chris Green; later labs reuse demo users.

## Gotchas

- **Least privilege:** creating users needs **User Administrator**, assigning admin roles needs **Privileged Role Administrator**. Global Administrator isn't required.
- If Chris still can't create apps after a long wait, check **Entra ID > Users > User settings**: that only controls *users registering apps*, not admin roles, so it isn't the cause.
- `New-MgUser` fails with a password-complexity error if the password is too short. Use at least 12 characters.

## Sources

- [Add or delete users](https://learn.microsoft.com/entra/fundamentals/how-to-create-delete-users)
- [Assign Microsoft Entra roles](https://learn.microsoft.com/entra/identity/role-based-access-control/manage-roles-portal)
- [Bulk create users](https://learn.microsoft.com/entra/identity/users/users-bulk-add)
- [What is group-based licensing (licence change note)](https://learn.microsoft.com/microsoft-365/admin/manage/manage-group-licenses)
