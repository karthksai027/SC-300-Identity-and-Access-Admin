# Lab 25 - Create an access review for a group

**Time:** about 20 minutes · **Licence:** Microsoft Entra ID Governance or Entra Suite (Entra ID P2 gives only part of the feature) · **Role:** Identity Governance Administrator or higher

## Scenario

People collect group memberships and keep them long after they need them. Set up a recurring review where a named reviewer confirms who should stay in the **Sales and Marketing** group.

## Before you start

- A group with a few members. The demo tenant's **Sales and Marketing** group works.
- A reviewer who isn't you, for example **Alex Wilber**.

## Exercise 1 - Create the review

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) as at least an Identity Governance Administrator.
2. Go to **ID Governance > Access Reviews** and select **New access review**.
3. On the template screen, select **Review access to a resource type**.
4. In **Select what to review**, choose **Teams + Groups**, then **Select Teams + groups**, and add **Sales and Marketing**.
5. Under **Scope**, choose **Everyone**.

   Optional: tick **Inactive users (on tenant level)** and set **Days inactive** to review only people who haven't signed in. This needs ID Governance.
6. Select **Next: Reviews**.
7. Under **Select reviewers**, choose **Selected user(s) or groups(s)** and add **Alex Wilber**.

   The other options are **Group owner(s)**, **Users review their own access** and **Managers of users**. With owners or managers you can add a fallback reviewer.
8. Under **Specify recurrence of review**, leave **Duration (in days)** and **Start date** as they are, set the recurrence to **Quarterly** (or Annually), and set **End date** to **Never**.
9. Select **Next: Settings**.

## Exercise 2 - Settings that matter

Look at these before accepting the defaults:

- **Auto apply results to resource**: when the review ends, people who were denied are removed automatically. Leave it off for the lab, so you can see the results before anything changes.
- **If reviewers don't respond**: **No change**, **Remove access**, **Approve access** or **Take recommendations**. With auto apply on, **Remove access** can empty the group if the reviewer ignores the email.
- **Enable review decision helpers**: **No sign-in within 30 days** suggests approving active users and denying inactive ones.
- **Justification required**, **Email notifications** and **Reminders** under advanced settings.

Then:

1. Select **Next: Review + Create**.
2. Name it `Sales and Marketing - quarterly review` and add a short description; the reviewer sees both.
3. Select **Create**.

## Exercise 3 - Monitor and respond to the review

1. First, as Alex, open `https://myaccess.microsoft.com` > **Access reviews** and approve or deny each member with a reason. Then, as admin, open **ID Governance > Access Reviews** and select the review. The **Overview** shows progress for the current instance: how many users are reviewed, approved, denied and not reviewed.
2. Select **Results** to see each decision, who made it and their reason. Select **Download** for a CSV.
3. To finish early, select **Stop**. Reviewers can't respond after that and a stopped instance can't be restarted. (To end the whole recurring series, edit it and set an **End** date instead.)
4. Because **Auto apply results to resource** was off, nothing has changed yet. Go to **Review history**, select the instance, then **Apply**, and **Apply** again. Status moves from **Completed** to **Applying** to **Result applied**, and denied users are removed from the group within minutes.

## Check it worked

- The review appears in **ID Governance > Access Reviews**. Its status changes from **Initializing** to **Active**.
- Alex gets an email. In an InPrivate window, sign in as Alex at `https://myaccess.microsoft.com` and approve or deny each member with a reason.
- Back as admin, open the review to see the decisions.

## Clean up

Open the review and select **Stop**, or **Delete** it, so it doesn't keep recurring in the lab tenant.

## Gotchas

- Picking several groups creates **one review per group**.
- The start time can drift by a few hours, so don't expect it to start the moment you select Create.
- To review **admin roles** (like Global Administrator) rather than groups, create the review from **PIM** instead.
- Group owners can't create reviews unless an admin turns that on: **ID Governance > Access Reviews > Settings**, **Group owners can create and manage access reviews for groups they own** set to **Yes**.

## Sources

- [Create an access review of groups and applications](https://learn.microsoft.com/entra/id-governance/create-access-review)
- [Access reviews overview](https://learn.microsoft.com/entra/id-governance/access-reviews-overview)
