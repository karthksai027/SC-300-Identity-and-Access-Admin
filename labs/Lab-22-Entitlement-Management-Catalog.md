# Lab 22 - Create a catalog in entitlement management

**Time:** about 20 minutes · **Licence:** Entra ID P2 or ID Governance · **Role:** Identity Governance Administrator

## Scenario

Marketing wants to manage access to its own groups, apps and SharePoint sites. Create a **Marketing** catalog, add resources, and hand ownership to a marketing lead.

## Exercise 1 - Create the catalog

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **ID Governance > Catalogs** (or **ID Governance > Entitlement management > Catalogs**) and select **New catalog**.
3. **Name:** `Marketing`. **Description:** `For marketing department users`. Users see these in the My Access portal.
4. **Enabled:** **Yes**. **Enabled for external users:** **No**.
5. Select **Create**.

## Exercise 2 - Add resources

1. Open the **Marketing** catalog and select **Resources > Add resources**.
2. Add what your tenant has, for example:

   | Type | Example |
   |---|---|
   | Groups and Teams | `Retail` or `Northwest Sales` |
   | Applications | the gallery app from [Lab 20](Lab-20-Enterprise-App-Assignment.md) |
   | SharePoint sites | a marketing site |

3. Select **Add**.

A resource has to be in a catalog before it can go in an access package. To add a group you must own it or be an admin who can manage it.

## Exercise 3 - Add a catalog owner

1. In the catalog, select **Roles and administrators**.
2. Select **Add catalog owner**, pick **Adele Vance** and **Select**.

The other catalog roles are **Catalog reader**, **Access package manager** and **Access package assignment manager**. Adele can now manage this catalog without any Entra admin role.

## Exercise 4 - Edit the catalog

1. On the catalog's **Overview**, select **Edit**.
2. Change the description and keep **Enabled = Yes**. Select **Save**.

## Exercise 5 - Delete (and cancel)

1. On **Overview**, select **Delete**.
2. Read the warning (a catalog can be deleted only if it has no access packages), then select **No**. Keep the catalog for later labs.

## Exercise 6 (optional) - Access package

Inside the catalog, select **Access packages > New access package**, add the resources, and create a policy **For users in your directory** with approval by a manager. Users then request it at `https://myaccess.microsoft.com`.

## Check it worked

1. The **Marketing** catalog lists your resources under **Resources**.
2. **Roles and administrators** shows Adele as **Catalog owner**, and when she signs in to the admin center she can manage this catalog.

## Clean up

Keep the catalog. Remove Adele as owner if you don't need it.

## Gotchas

- To let non-admins create their own catalogs, add them to the entitlement management **Catalog creators** role.
- External users can only request packages from catalogs with **Enabled for external users = Yes**.
- Removing a resource from a catalog fails if an access package still uses it.

## Sources

- [Create and manage a catalog of resources](https://learn.microsoft.com/entra/id-governance/entitlement-management-catalog-create)
- [Delegation and roles in entitlement management](https://learn.microsoft.com/entra/id-governance/entitlement-management-delegate)
