# Lab 13 - Create and test Conditional Access policies

**Time:** about 20 minutes · **Licence:** Microsoft Entra ID P1 or higher · **Role:** Conditional Access Administrator or higher

## Scenario

You need to control who can use which apps. First block one user from one app to see Conditional Access working, then use the **What If** tool to predict a sign-in, and finally add a sign-in frequency rule in report-only mode.

## Before you start

- **Security defaults** and Conditional Access aren't meant to be used together. If security defaults are on in your lab tenant, turn them off (**Entra ID > Overview > Properties > Manage security defaults**).
- Demo users **Debra Berger (DebraB)** and **Grady Archie**.
- Exclude your emergency access account from every policy.

## Exercise 1 - Block Sway for DebraB

### Task 1 - Confirm Debra can open Sway

1. In an InPrivate window, go to `https://sway.cloud.microsoft` and sign in as `DebraB@<tenant>.onmicrosoft.com`.
2. Sway should open. Sign out and close the window.

### Task 2 - Create the policy

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Conditional Access** and select **New policy** (on the Overview or Policies page).
3. **Name:** `Block Sway for DebraB`.
4. Under **Users**, on **Include**, choose **Select users and groups > Users and groups**, pick **Debra Berger** and select **Select**.
5. Under **Target resources**, choose **Resources (formerly cloud apps)**, then **Select resources**, search for **Sway**, select it, and select **Select**.
6. Under **Grant**, select **Block access**, then **Select**.
7. Set **Enable policy** to **On** and select **Create**.

   For a real policy you'd start in **Report-only**. This one is set to **On** so you can see the block straight away.

### Task 3 - Test it

1. In a new InPrivate window, go to `https://sway.cloud.microsoft` and sign in as Debra.
2. You should see a message that access is blocked.
3. If Sway opens anyway, Debra is probably still signed in from earlier. Sign out, wait a minute and try again.
4. Back in the admin center, open the policy, set **Enable policy** to **Off**, and select **Save**.

## Exercise 2 - Predict a sign-in with What If

1. Go to **Entra ID > Conditional Access > Policies** and select **What If**.
2. Fill in **all** of these, because the tool now evaluates only what you give it:
   - **Identity:** user **Debra Berger**
   - **Target resource:** **Sway**
   - **Device platform:** **Windows**
   - **Client app:** **Browser**
3. Select **What If**.
4. Check both result lists: **Policies that will apply** (with the controls that would be enforced) and **Policies that will not apply** (with the first condition that didn't match).

Because you turned the Sway policy **Off**, it shows under "will not apply". What If only evaluates policies that are **On** or **Report-only**. Set it to Report-only and run What If again to see it apply.

## Exercise 3 - Sign-in frequency in report-only mode

1. Go to **Entra ID > Conditional Access** and select **New policy**.
2. **Name:** `Sign-in frequency 30 days - Grady`.
3. Under **Users**, include **Grady Archie**.
4. Under **Target resources**, choose **Select resources** and pick **Office 365**.
5. Under **Session**, select **Sign-in frequency**, enter **30** and choose **Days**, then **Select**.
6. Set **Enable policy** to **Report-only** and select **Create**.

Report-only policies are evaluated at sign-in but not enforced. To see what would have happened, open **Entra ID > Monitoring & health > Sign-in logs**, select one of Grady's sign-ins and open the **Report-only** tab.

## Check it worked

1. Debra was blocked from Sway in Exercise 1 while the policy was **On**.
2. **What If** listed the Sway policy under **Policies that will apply** once it was Report-only.
3. One of Grady's sign-ins shows the sign-in frequency policy on the **Report-only** tab.

## Clean up

Delete both policies, or leave them **Off**, so they don't affect the later labs.

## Gotchas

- **Block policies don't depend on licences being assigned to the user**, but Conditional Access itself needs P1 in the tenant.
- **What If doesn't check service dependencies.** For example, a Teams test ignores policies on Exchange Online, which Teams relies on.
- **Report-only results** in sign-in logs can take a few minutes to appear.

## Sources

- [Plan a Conditional Access deployment](https://learn.microsoft.com/entra/identity/conditional-access/plan-conditional-access)
- [Use the What If tool](https://learn.microsoft.com/entra/identity/conditional-access/what-if-tool)
- [Conditional Access overview](https://learn.microsoft.com/entra/identity/conditional-access/overview)
