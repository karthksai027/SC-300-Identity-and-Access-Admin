# Lab 28 - Improve your Identity Secure Score

**Time:** about 15 minutes · **Licence:** Entra ID Free (some recommendations need P1/P2) · **Role:** Global Reader to view; Security Administrator / Conditional Access Administrator to act

## Scenario

Find out how your tenant scores against Microsoft's identity security recommendations, then fix one.

## Exercise 1 - Review the score

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Overview** and open the **Recommendations** tab (or **Entra ID > Identity Secure Score** if your tenant still shows it).
3. Note the **Identity Secure Score** percentage and its history.
4. Filter to **Security** recommendations and sort by **Priority**. Each one shows its **Status**, **Impacted resources**, and **Score impact**.

## Exercise 2 - Act on one recommendation

1. Open **Protect all users with a user risk policy**.
2. Read the **Description**, **Value** and **Action plan**. **Impacted resources** lists users who aren't covered.
3. Follow the action plan by creating the policy from [Lab 14](Lab-14-Risk-Based-Conditional-Access.md) Exercise 1 (**User risk = High**, **Require risk remediation**, in **Report-only**). If you've already done Lab 14, it's there.
4. Switch the policy to **On** when you're ready. A policy that only reports isn't protecting anyone yet, so don't expect the recommendation to complete while it's in Report-only.

## Exercise 3 - Other quick wins to look at

| Recommendation | Where to fix |
|---|---|
| Require MFA for administrative roles | Conditional Access template **Require multifactor authentication for admins** |
| Block legacy authentication | Conditional Access template **Block legacy authentication** |
| Designate more than one Global Administrator | Entra ID > Roles & admins (but fewer than five) |
| Enable self-service password reset | [Lab 09](Lab-09-Self-Service-Password-Reset.md) |
| Use least-privileged admin roles | [Lab 01](Lab-01-Manage-Users-and-Roles.md), [Lab 26](Lab-26-PIM-for-Entra-Roles.md) |

## Check it worked

The score is recalculated every 24 hours. Come back tomorrow: the recommendation should show **Completed** and the score goes up.

## Clean up

Nothing to undo. Leave the policies in place if the tenant is for practice only.

## Gotchas

- You can change a recommendation's status. **Resolved through third party** or **alternate mitigation** gives full points; **Risk accepted** gives none and hides it; **Ignore** removes it from the calculation. Be honest with these, or the score stops meaning anything.
- The score in the **Microsoft Defender portal (Microsoft Secure Score > Identity)** uses the same data but can show a slightly different number.
- Some recommendations need P1/P2 to view details or act.

## Sources

- [What is Identity Secure Score?](https://learn.microsoft.com/entra/identity/monitoring-health/concept-identity-secure-score)
- [How to use Microsoft Entra recommendations](https://learn.microsoft.com/entra/identity/monitoring-health/howto-use-recommendations)
