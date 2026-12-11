# Lab 15 - Configure the MFA registration policy

**Time:** about 10 minutes · **Licence:** Microsoft Entra ID P2 (or Entra Suite) · **Role:** Security Administrator or higher

## Scenario

Users can't answer an MFA prompt until they've registered a method like Microsoft Authenticator. The ID Protection MFA registration policy makes users register the next time they sign in, whatever app they're signing in to.

## Before you start

- The tenant needs **Entra ID P2** (or an E5 / P2 trial) for ID Protection. Without it, the ID Protection pages show an upgrade banner or are missing.
- Have one test user who hasn't registered any MFA method yet.

## Exercise 1 - Look at the policy

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) as at least a Security Administrator.
2. In the left menu, expand **ID Protection** and select **Dashboard**.
3. In the Dashboard's own menu, under **Protect**, select **Multifactor authentication registration policy**.
4. Under **Assignments > Users**, open **Include** and look at the two options: **All users**, or **Select individuals and groups** for a limited rollout.
5. Open **Exclude**. This is where your emergency access account goes.
6. Under **Controls**, **Require Microsoft Entra multifactor authentication registration** is already selected and can't be changed. This policy only does one thing.

## Exercise 2 - Turn it on for a test user

1. Under **Assignments > Users > Include**, choose **Select individuals and groups** and pick your test user.
2. Under **Exclude**, select **Users and groups** and add your emergency access account.
3. Set **Policy enforcement** to **Enabled**.
4. Select **Save**.

## Check it worked

1. Open an InPrivate window and go to `https://login.microsoftonline.com`.
2. Sign in as the test user.
3. You should get a **More information required** prompt to set up a method.

Users get **14 days** to register. During those 14 days they can skip the prompt (unless something else, like a Conditional Access policy, requires MFA). After 14 days they have to register before they can finish signing in.

## Clean up

Set **Policy enforcement** back to **Disabled** and select **Save**, or leave it scoped to the test user.

## Gotchas

- **Security defaults** already make everyone register for MFA. If they're on in your tenant, this policy won't show you much.
- The **user risk** and **sign-in risk** policies on the same ID Protection page are legacy. They now belong in Conditional Access (see [Lab 14](Lab-14-Risk-Based-Conditional-Access.md)). The MFA registration policy is still configured here.
- In a real tenant, Microsoft's recommendation is to require MFA through Conditional Access and use the **Registration campaign** (Entra ID > Authentication methods > Registration campaign) to nudge people onto Authenticator. This policy makes sure they've registered something before they need it.

## Sources

- [Configure the multifactor authentication registration policy](https://learn.microsoft.com/entra/id-protection/howto-identity-protection-configure-mfa-policy)
- [Registration campaign](https://learn.microsoft.com/entra/identity/authentication/how-to-mfa-registration-campaign)
