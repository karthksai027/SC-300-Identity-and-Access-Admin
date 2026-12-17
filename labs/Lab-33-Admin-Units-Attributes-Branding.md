# Lab 33 - Administrative units, custom security attributes, branding and effective permissions

**Time:** about 40 minutes · **Licence:** Entra ID P1 for each admin scoped to an administrative unit (members only need Free); branding needs P1/P2 or a Microsoft 365 licence · **Role:** Privileged Role Administrator; Attribute Definition/Assignment Administrator; Organizational Branding Administrator

## Scenario

The India office wants its own helpdesk that can reset passwords only for India users. HR wants to tag users with a cost centre that only HR admins can see. And the sign-in page should show the company logo.

## Why this lab exists

Not in the original course labs. The exam asks you to recommend and configure **administrative units**, **evaluate effective permissions**, configure **company branding**, and manage **custom security attributes**.

## Exercise 1 - Create an administrative unit

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) as Privileged Role Administrator.
2. Go to **Entra ID > Roles & admins > Admin units** and select **Add**.
3. **Name:** `AU-India`. **Description:** `Users based in India`. Leave **Restricted management administrative unit** = **No** for now. Select **Next: Assign roles**, skip, then **Create**.
4. Open `AU-India` > **Users > Add member** and add **Alex Wilber** and **Bianca Pisani**.

Optional: change **Membership type** to **Dynamic User** with a rule like `user.country -eq "India"` (P1 for each admin who manages it).

## Exercise 2 - Scope a role to the unit

1. In `AU-India`, select **Roles and administrators**, then **Helpdesk Administrator**, then **Add assignments**.
2. Add **Allan Deyoung** and assign (with P2 this goes through PIM; choose **Active**).
3. Sign in as Allan (InPrivate). He can reset **Alex's** password, but not **Grady's** (not in the unit).

| Good reasons for administrative units | Not what they're for |
|---|---|
| Regional or departmental helpdesks | Hiding users from each other (everyone can still read the directory) |
| Delegating group management for one business unit | Replacing Conditional Access |
| Protecting sensitive accounts with **restricted management** units | |

### Restricted management administrative unit

Create a second unit `AU-Executives` with **Restricted management administrative unit = Yes** and add one user. Now **tenant-wide** admins, including Global Administrators, Privileged Role Administrators and User Administrators, can't change that user's properties; only admins assigned a role **at the unit's scope** can. (A Global Administrator can still assign themselves a role on the unit, which is audited.) Use it for executives or other sensitive accounts.

- The restricted setting must be chosen **when the unit is created** and can't be changed later.
- It supports users, devices and **security groups** only.

## Exercise 3 - Evaluate effective permissions

1. Go to **Entra ID > Users > Allan Deyoung > Assigned roles**.
2. The list shows each role with its **scope** (directory or `AU-India`) and **membership type** (direct or through a group). Check **Eligible assignments** and **Active assignments** tabs too.
3. Go to **Entra ID > Roles & admins > Helpdesk Administrator > Assignments** to see who holds it and at which scope.
4. Select **Description** on the role to list its exact permissions (for example `microsoft.directory/users/password/update`).

Effective permissions = all roles from direct assignments, group-based assignments (role-assignable groups), and PIM activations, each at its own scope.

## Exercise 4 - Custom security attributes

Global Administrator **doesn't** get these roles automatically. Assign yourself **Attribute Definition Administrator** and **Attribute Assignment Administrator** first.

1. Go to **Entra ID > Custom security attributes** and select **Add attribute set**. **Name:** `HR` (no spaces, can't be renamed), **Maximum number of attributes:** 10. **Add**.
2. Open `HR` and select **Add attribute**:

   | Setting | Value |
   |---|---|
   | Attribute name | `CostCenter` |
   | Data type | String |
   | Allow multiple values | No |
   | Only allow predefined values | Yes, add `IN-100`, `IN-200`, `US-300` |

3. **Save**.
4. Open **Entra ID > Users > Alex Wilber > Custom security attributes > Add assignment**, pick `HR` / `CostCenter` = `IN-100`. **Save**.
5. Sign in as a normal admin without the attribute roles: the attribute isn't visible. Attributes are **only** visible to people with the attribute roles.

Uses: filter apps in Conditional Access (**Filter for applications**), Azure ABAC conditions, and dynamic data that ordinary admins shouldn't see.

## Exercise 5 - Company branding

1. Go to **Entra ID > Custom branding** (shown as **Company branding** in some tenants) and select **Default sign-in experience > Edit**.
2. **Basics:** upload a **Favicon** and a **Background image** (1920x1080 PNG/JPG, under 300 KB), and set a **Page background color**.
3. **Layout:** choose a template.
4. **Header/Footer:** add a privacy link.
5. **Sign-in form:** add a **Banner logo** (280x60) and **Sign-in page text** (for example `Authorized use only`). **Review + save**.
6. Optional: **Add browser language** to brand per language.
7. Sign in at `https://login.microsoftonline.com` as a user from your domain (after typing the user name, the branding appears).

## Check it worked

1. Allan can reset Alex's password but gets an access error for Grady.
2. Changing the `AU-Executives` member as a tenant-wide User Administrator fails.
3. `CostCenter` is visible on Alex only to accounts with the attribute roles.
4. The sign-in page shows your logo and text after the user name is entered.

## Clean up

Remove Allan's scoped role, delete both admin units, delete the attribute assignment (attribute definitions can only be **deactivated**, not deleted), and reset branding if you want.

## Gotchas

- Administrative unit members can be **users, groups and devices**. Adding a group doesn't add its members.
- Attribute sets **can't be renamed or deleted**, and attributes can only be **deactivated** (deactivating doesn't remove existing assignments). Limits: 500 active attributes per tenant, 100 predefined values per attribute.
- Company branding only shows after the user name is entered, unless you use a tenant-specific sign-in URL.

## Sources

- [Administrative units in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/role-based-access-control/administrative-units)
- [Restricted management administrative units](https://learn.microsoft.com/entra/identity/role-based-access-control/admin-units-restricted-management)
- [Add or deactivate custom security attributes](https://learn.microsoft.com/entra/fundamentals/custom-security-attributes-add)
- [Add company branding](https://learn.microsoft.com/entra/fundamentals/how-to-customize-branding)
