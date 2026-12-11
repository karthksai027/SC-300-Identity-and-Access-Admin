# Lab 32 - Investigate and remediate risky users, sign-ins and workload identities

**Time:** about 30 minutes · **Licence:** Entra ID P2 (full reports); Workload Identities Premium for risky workload identities · **Role:** Security Operator (to dismiss/confirm) or Security Administrator; Security Reader to view only

## Scenario

ID Protection has flagged some sign-ins. Generate a risky sign-in, investigate it, and practise every remediation action an admin has: confirm compromised, dismiss, reset password, block. Then look at the same for apps and service principals.

## Why this lab exists

[Lab 14](Lab-14-Risk-Based-Conditional-Access.md) creates the risk policies. The exam also asks you to **monitor, investigate and remediate risky users and risky sign-ins**, and **risky workload identities**.

## Before you start

- Test user **Grady Archie** with MFA registered, **not** covered by the risk policies yet (or keep them in Report-only), so you can see the risk without being blocked.
- A **Tor Browser** (or anonymous VPN) on a test machine.

## Exercise 1 - Generate a risky sign-in

1. Open Tor Browser and go to `https://myapps.microsoft.com`.
2. Sign in as Grady and complete MFA.
3. Wait 10-20 minutes. Offline detections can take longer.

This usually raises an **Anonymous IP address** detection. Signing in from two far-apart locations in a short time can raise **Atypical travel**.

## Exercise 2 - Investigate risky sign-ins

1. In the **Microsoft Entra admin center** (`https://entra.microsoft.com`), go to **ID Protection > Risky sign-ins**.
2. Filter to the last day and select Grady's sign-in. Look at:
   - **Risk level (aggregate)** and **Risk state** (at risk, confirmed, remediated, dismissed)
   - **Detection type**, for example **Anonymous IP address**
   - **Basic info**, **Device info**, **Location**, and whether MFA was completed
3. Open **ID Protection > Risk detections** to see every detection, including offline ones, with timing (**real-time** or **offline**).
4. Back on the risky sign-in, the actions are **Confirm sign-in safe** and **Confirm sign-in compromised**. Choose **Confirm sign-in safe** (it was you).

Confirming feeds back into Microsoft's machine learning, so be accurate.

## Exercise 3 - Investigate risky users

1. Go to **ID Protection > Risky users** and select Grady (if he shows up; one low-risk sign-in may not raise user risk).
2. Look at **Risk history**, **Risky sign-ins** and **Risk detections** tabs for the user.
3. Look at the actions:

   | Action | Effect |
   |---|---|
   | **Reset password** | Admin resets; user risk is remediated |
   | **Confirm user compromised** | Sets user risk to **High**, so risk policies kick in |
   | **Confirm user safe** | Marks a false positive; removes the risk and detections |
   | **Dismiss user risk** | Clears the risk; use only after investigating |
   | **Block user** | Disables sign-in |
   | **Investigate with Microsoft Defender XDR** | Opens the user in the Defender portal (if licensed) |

4. Select **Dismiss user risk** for the lab.

With the risk policies from Lab 14 **On**, users fix risk themselves: completing MFA on a risky sign-in moves it from **At risk** to **Remediated**, and high user risk requires risk remediation (a secure password change, or passwordless re-authentication with **Require risk remediation**). That's why users must register MFA first. For hybrid users, enable **Allow on-premises password change to reset user risk** (needs password hash sync).

## Exercise 4 - Use the dashboard and workbooks

1. Go to **ID Protection > Dashboard**. Look at the attack graphics, **Recommendations**, and counts of users at risk.
2. Optional: **Entra ID > Monitoring & health > Workbooks** has **Identity protection risk analysis** and **Impact analysis of risk-based access policies** workbooks (need diagnostic settings to Log Analytics, see [Lab 40](Lab-40-Monitoring-Logs-and-Workbooks.md)).

## Exercise 5 - Risky workload identities

Service principals and app registrations can be compromised too (leaked secrets, suspicious sign-ins).

1. Go to **ID Protection > Risky workload identities** (needs **Workload Identities Premium**; without it you see a limited view).
2. Look at detections such as **Leaked credentials**, **Suspicious sign-ins** and **Admin confirmed account compromised**.
3. Actions on a risky workload identity: **Confirm compromised** and **Dismiss risk**.
4. Remediation is manual: remove or rotate secrets/certificates on the app registration, check the app's permissions and sign-in logs (**Service principal sign-ins** tab), and disable the service principal if needed.
5. Optional: a Conditional Access policy for **workload identities** (**Users or workload identities > What does this policy apply to? Workload identities**) can **block** a service principal when its risk is high or when it signs in from outside trusted locations.

## Check it worked

The risky sign-in shows **Risk state: Confirmed safe** (or Remediated), and Grady disappears from **Risky users** or shows **Dismissed**.

## Clean up

Nothing to undo. Close Tor Browser.

## Gotchas

- **Dismiss** doesn't change the user's password. If you aren't sure, reset the password instead.
- Users with P1 only see a limited **Risky users** report (no details or detections), and risk-based policies need P2.
- **Token theft** detections (for example Anomalous token, Attacker in the Middle) aren't auto-remediated by MFA: the user needs a secure password change and fresh MFA.
- Send risk logs to Log Analytics ([Lab 40](Lab-40-Monitoring-Logs-and-Workbooks.md)) to keep them longer than the portal does.

## Sources

- [Investigate risk with ID Protection](https://learn.microsoft.com/entra/id-protection/howto-identity-protection-investigate-risk)
- [Remediate risks and unblock users](https://learn.microsoft.com/entra/id-protection/howto-identity-protection-remediate-unblock)
- [Simulate risk detections](https://learn.microsoft.com/entra/id-protection/howto-identity-protection-simulate-risk)
- [Securing workload identities](https://learn.microsoft.com/entra/id-protection/concept-workload-identity-risk)
