# Lab 14 - Configure user risk and sign-in risk policies

**Time:** about 10 minutes · **Licence:** Microsoft Entra ID P2 (or Entra Suite) · **Role:** Conditional Access Administrator or higher

## Scenario

ID Protection scores how likely it is that a sign-in, or an account, is compromised. Use those scores in two Conditional Access policies: one for risky users and one for risky sign-ins, so people can fix the problem themselves instead of waiting for IT.

## Before you start

- **Users must already be registered for MFA**, or they can't remediate a risky sign-in. Do [Lab 15](Lab-15-MFA-Registration-Policy.md) first.
- **Don't put user risk and sign-in risk in the same policy.** Make two separate policies.
- Exclude your emergency access account from both.

## Exercise 1 - User risk policy

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) as at least a Conditional Access Administrator.
2. Go to **Entra ID > Conditional Access** and select **New policy**.
3. **Name:** `Require risk remediation - high user risk`.
4. Under **Users**: **Include** > **All users**; **Exclude** > **Users and groups**, then pick your emergency access account. Select **Done**.
5. Under **Target resources**: **Include** > **All resources (formerly 'All cloud apps')**.
6. Under **Conditions > User risk**, set **Configure** to **Yes**, select **High**, and select **Done**.
7. Under **Grant**, select **Grant access**, then **Require risk remediation**. **Require authentication strength** is selected for you; pick the strength your organisation uses (the built-in **Multifactor authentication** is fine for the lab). Select **Select**.
8. Under **Session**, **Sign-in frequency - Every time** has been applied automatically. It can't be removed while risk remediation is selected.
9. Set **Enable policy** to **Report-only** and select **Create**.

## Exercise 2 - Sign-in risk policy

1. In **Entra ID > Conditional Access**, select **New policy**.
2. **Name:** `Require MFA - medium and high sign-in risk`.
3. Under **Users**: **Include** > **All users**; **Exclude** your emergency access account. Select **Done**.
4. Under **Target resources**: **Include** > **All resources (formerly 'All cloud apps')**.
5. Under **Conditions > Sign-in risk**, set **Configure** to **Yes**, select **High** and **Medium**, and select **Done**.
6. Under **Grant**, select **Grant access**, then **Require authentication strength**, choose **Multifactor authentication**, and select **Select**.
7. Under **Session**, select **Sign-in frequency**, make sure **Every time** is selected, and select **Select**.
8. Set **Enable policy** to **Report-only** and select **Create**.

## Check it worked

- Both policies show in **Entra ID > Conditional Access > Policies** with state **Report-only**.
- After a few sign-ins, open **Entra ID > Monitoring & health > Sign-in logs**, select a sign-in and look at the **Report-only** tab. You'll see whether each risk policy would have applied.
- To see a risky sign-in in a lab, sign in as a test user from a Tor browser or an anonymous VPN. ID Protection usually flags it as an anonymous IP address.
- When you're happy with the impact, switch both policies to **On**.

## Clean up

Delete both policies, or set them to **Off**, so they don't block test users in later labs.

## Gotchas

- **Choosing High only means fewer prompts, but Low and Medium risks go unanswered.** Agree that trade-off with the business before you choose.
- **Blocking** instead of remediating stops legitimate users too, and adds admin work to unblock them.
- If the tenant still had legacy risk policies turned on in **ID Protection > Dashboard**, set their **Enforce policy** to **Disabled** once the Conditional Access versions are on.

## Sources

- [Configure and enable risk policies](https://learn.microsoft.com/entra/id-protection/howto-identity-protection-configure-risk-policies)
- [Risk-based access policies](https://learn.microsoft.com/entra/id-protection/concept-identity-protection-policies)
