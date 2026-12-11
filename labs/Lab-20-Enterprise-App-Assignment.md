# Lab 20 - Add a gallery app and control who can use it

**Time:** about 10 minutes · **Licence:** Entra ID Free (P1 to assign groups) · **Role:** Cloud Application Administrator

## Scenario

Only some people should see a SaaS app. Add it from the Entra gallery, require assignment, and assign it to specific users.

## Exercise 1 - Add the app

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Enterprise apps** and select **New application**.
3. Search for **GitHub Enterprise Cloud - Enterprise Account** (any gallery app works).
4. Select it and select **Create**. After a moment its **Overview** page opens.

## Exercise 2 - Require assignment

1. Select **Properties**.
2. Set **Assignment required?** to **Yes**. Leave **Visible to users?** at **Yes**.
3. Select **Save**.

## Exercise 3 - Assign users

1. Select **Users and groups**, then **Add user/group**.
2. Under **Users and groups**, select **None Selected**, pick **Adele Vance** and your admin account, then **Select**.
3. If the app has roles, pick one under **Select a role**. Select **Assign**.

## Check it worked

1. Sign in to `https://myapps.microsoft.com` as Adele (InPrivate). The app tile is there.
2. Sign in as someone not assigned, for example Grady Archie. No tile, and opening the app directly gives an error that the user isn't assigned to it (AADSTS50105).

## Clean up

Delete the app (**Properties > Delete**) if you don't need it.

## Gotchas

- Assigning a user here doesn't create their account **in the SaaS app**. That needs provisioning (the app's **Provisioning** page) or the app creating accounts on first sign-in.
- **Nested groups** aren't supported for app assignment. Only direct members of the assigned group get access.
- Hiding an app (**Visible to users? = No**) doesn't block it. It just removes the tile.

## Sources

- [Add an enterprise application](https://learn.microsoft.com/entra/identity/enterprise-apps/add-application-portal)
- [Assign users and groups to an application](https://learn.microsoft.com/entra/identity/enterprise-apps/assign-user-or-group-access-portal)
- [Tutorial: Manage application access and security](https://learn.microsoft.com/entra/identity/enterprise-apps/tutorial-manage-access-security)
