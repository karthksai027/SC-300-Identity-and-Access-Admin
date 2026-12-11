# Lab 43 - User settings and group settings

**Time:** about 25 minutes · **Licence:** Entra ID Free for user settings; P1 for group expiration, naming policy and join requests · **Role:** Groups Administrator; User Administrator (some user settings need Global Administrator)

## Scenario

People are creating groups with names like "Test" and "Payroll", nobody cleans up old Teams, and every user can register apps and browse the admin center. Lock the tenant-wide user and group settings down to sensible values.

## Why this lab exists

Not in the original course labs. The exam lists **configure tenant properties, user settings, group settings, and device settings**. Tenant properties are in [Lab 02](Lab-02-Tenant-Properties.md) and device settings in [Lab 42](Lab-42-Devices-and-Windows-Hello-for-Business.md); this lab covers the other two.

## Exercise 1 - User settings

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) and go to **Entra ID > Users > User settings**.
2. Look at each setting and choose a value:

   | Setting | Lab value | Why |
   |---|---|---|
   | Users can register applications | **No** | Give the **Application Developer** role to people who need it |
   | Restrict non-admin users from creating tenants | **Yes** | Stops shadow tenants |
   | Users can create security groups | **No** | Same setting as in Groups > General |
   | Guest user access restrictions | most restrictive | See [Lab 04](Lab-04-External-Collaboration-Settings.md) |
   | Restrict access to Microsoft Entra admin center | **Yes** | Non-admins can't browse the directory in the portal (it doesn't block PowerShell or Graph) |
   | Allow users to connect their work or school account with LinkedIn | your choice | |
   | Show keep user signed in | **Yes** | Fewer prompts on personal devices |

3. Select **Save**.

## Exercise 2 - Group creation and self-service

1. Go to **Entra ID > Groups > General**.
2. Set:

   | Setting | Lab value |
   |---|---|
   | Owners can manage group membership requests in My Groups (Access Panel) | **Yes** |
   | Restrict user ability to access groups features in My Groups (Access Panel) | **No** |
   | Users can create security groups in Azure portals, API or PowerShell | **No** |
   | Users can create Microsoft 365 groups in Azure portals, API or PowerShell | **Yes** |

3. **Save**. Changes can take up to 15 minutes.

These are all-or-nothing: **Yes** lets every user create that group type. To let only some people create groups, give them the **Groups Administrator** role instead.

## Exercise 3 - Expiration policy for Microsoft 365 groups

1. Go to **Entra ID > Groups > Expiration**.
2. **Group lifetime (in days):** **180**. **Email contact for groups with no owners:** your admin email. **Enable expiration for these Microsoft 365 groups:** **Selected**, and pick `Northwest Sales` from [Lab 03](Lab-03-Groups-and-Group-Licensing.md).
3. **Save**.

How it works: groups that are **used** (SharePoint files, Outlook group mail, Teams channels) renew automatically about 35 days before they expire. Unused groups get emails to their owners 30, 15 and 1 day before expiry. An expired group is deleted a day later and can be **restored for 30 days** (**Groups > Deleted groups**).

## Exercise 4 - Naming policy for Microsoft 365 groups

1. Go to **Entra ID > Groups > Naming policy**.
2. On **Group naming policy**, add a prefix `GRP_` and a suffix based on the attribute `[Department]`, so a group called `Sales` becomes `GRP_Sales_Marketing`. **Save**.
3. On **Blocked words**, select **Download**, add `Payroll`, `CEO`, `HR` to the file, upload it and **Save**.
4. Sign in as **Adele** and create a Microsoft 365 group in Outlook on the web called `Test`. The name gets the prefix and suffix. Try `Payroll` and it's refused.

Global Administrators and User Administrators are **exempt** from the naming policy, so test with a normal user.

## Check it worked

1. As Adele, **Entra ID > App registrations > New registration** is blocked, and the admin center shows that access is restricted.
2. `Northwest Sales` shows an **expiration date** on its **Overview**.
3. Adele's new group has the `GRP_..._<Department>` name in Outlook.

## Clean up

Set **Expiration** back to **None** and **Delete policy** on the naming policy if you don't want them. Leave the user settings; they're good defaults.

## Gotchas

- **Restrict access to Microsoft Entra admin center** isn't a security boundary. Users can still read the directory through Graph and PowerShell.
- The expiration policy and naming policy apply to **Microsoft 365 groups only**, not security groups.
- Existing groups keep their names until an owner edits them; the naming policy only applies on create or rename.

## Sources

- [Set up self-service group management](https://learn.microsoft.com/entra/identity/users/groups-self-service-management)
- [Configure the expiration policy for Microsoft 365 groups](https://learn.microsoft.com/entra/identity/users/groups-lifecycle)
- [Enforce a naming policy on Microsoft 365 groups](https://learn.microsoft.com/entra/identity/users/groups-naming-policy)
- [Default user permissions](https://learn.microsoft.com/entra/fundamentals/users-default-permissions)
