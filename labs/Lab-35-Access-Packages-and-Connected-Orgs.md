# Lab 35 - Access packages, requests and connected organizations

**Time:** about 40 minutes · **Licence:** Entra ID P2 or ID Governance · **Role:** Identity Governance Administrator (or catalog owner)

## Scenario

Marketing staff and an agency partner need the same bundle of access: a Team, an app and a SharePoint site. Build one **access package** they can request, with manager approval for staff and sponsor approval for the partner, expiry after 90 days, and a quarterly review.

## Why this lab exists

[Lab 22](Lab-22-Entitlement-Management-Catalog.md) creates the catalog only. The exam also lists **plan entitlements**, **access packages**, **manage access requests** and **connected organizations**.

## Before you start

- The **Marketing** catalog from Lab 22 with at least one group in it.
- **Adele Vance** with a **Manager** set (Entra ID > Users > Adele > Properties > Job information > Manager).
- For the partner part: an email in another Entra tenant you can sign in to.

## Exercise 1 - Plan it

| Question | Answer for this lab |
|---|---|
| What resources? | Marketing group (+ app/site if you have them) |
| Who can request? | Internal users in Marketing; users from the partner's tenant |
| Who approves? | Requestor's manager; for partners, an internal sponsor |
| How long? | 90 days, extendable |
| Reviews? | Quarterly, by the manager |

## Exercise 2 - Add a connected organization

1. Go to **ID Governance > Entitlement management > Connected organizations > Add connected organization**.
2. **Name:** `Agency`. On **Directory + domain**, add the partner's tenant domain. **Sponsors:** add yourself as an internal sponsor. **State:** **Configured**. **Create**.

A **Configured** organization lets its users request packages that target connected organizations. **Proposed** ones are created automatically when someone from an unknown tenant is approved through an "all users" policy.

## Exercise 3 - Create the access package

1. Open **ID Governance > Catalogs > Marketing > Access packages > New access package** (or **ID Governance > Access packages > New access package** and pick the catalog).
2. **Basics:** **Name:** `Marketing starter`, description for users.
3. **Resource roles:** add the Marketing group with role **Member** (and the app/site if any).
4. **Requests** (first policy, for staff):
   - **Users who can request access:** **For users in your directory > Specific users and groups**, pick a Marketing group (or All members).
   - **Require approval:** Yes, **First approver:** **Manager**, fallback yourself. **Require requestor justification:** Yes.
   - **Enable new requests:** Yes.
5. **Requestor information:** optionally add a question such as "Which project?".
6. **Lifecycle:** **Access package assignments expire:** **Number of days** = 90. **Users can request specific timeline:** Yes. **Require access reviews:** Yes, **Quarterly**, reviewer **Manager**.
7. **Create**.

### Add a second policy for the partner

1. Open the package, select **Policies > Add policy**.
2. **For users not in your directory > Specific connected organizations > Agency**.
3. Approval by **Sponsors**. 90 days. **Create**.

The catalog must have **Enabled for external users = Yes** for partners to see it.

## Exercise 4 - Request and approve

1. As Adele (InPrivate), go to `https://myaccess.microsoft.com`, find **Marketing starter**, select **Request**, add a justification and **Submit**.
2. As her manager, open `https://myaccess.microsoft.com > Approvals`, review the request and **Approve** with a reason.
3. As Adele, **Request history** shows **Delivered**. She's now a member of the group.
4. As admin: **Access packages > Marketing starter > Requests** shows status; **Assignments** shows who has it and when it expires. You can also **New assignment** to give it directly, or **Remove** someone's access.

For the partner: send them the **My Access portal link** from the package **Overview**. When approved, they're invited as a guest automatically, and the lifecycle settings from [Lab 24](Lab-24-External-User-Lifecycle.md) apply when access ends.

## Check it worked

Adele's assignment shows **Delivered** with an end date 90 days out, and she appears in the group's members.

## Clean up

Remove Adele's assignment, delete the policies and the access package, and delete the connected organization.

## Gotchas

- An approver can't approve their **own** request. Set a fallback approver.
- Requests that nobody approves **expire** (default 14 days).
- An access package can be **Hidden**: users need the direct link to request it.
- Automatic assignment policies can give a package to everyone matching a rule (for example `department = Marketing`) without a request.

## Sources

- [Create an access package](https://learn.microsoft.com/entra/id-governance/entitlement-management-access-package-create)
- [Add a connected organization](https://learn.microsoft.com/entra/id-governance/entitlement-management-organization)
- [Request access to an access package](https://learn.microsoft.com/entra/id-governance/entitlement-management-request-access)
- [Approve or deny access requests](https://learn.microsoft.com/entra/id-governance/entitlement-management-request-approve)
