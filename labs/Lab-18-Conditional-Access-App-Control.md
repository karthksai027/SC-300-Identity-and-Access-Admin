# Lab 18 - Conditional Access App Control with Defender for Cloud Apps

**Time:** about 35 minutes · **Licence:** Entra ID P1 + Defender for Cloud Apps (Microsoft 365 E5 has both) · **Role:** Conditional Access Administrator; Security Administrator in Defender

## Scenario

Pradeep can use Microsoft Forms, but you want to watch what he does there in real time. Route his Forms sessions through Defender for Cloud Apps with a Conditional Access session control, then add a policy that alerts on it.

## Before you start

- **Pradeep Gupta** with a licence for Microsoft Forms.
- Exclude your break-glass account from the policy.

## Exercise 1 - Check Pradeep's normal access

1. In an InPrivate window, go to `https://forms.microsoft.com` and sign in as Pradeep.
2. Forms opens with no banner. Close the window.

## Exercise 2 - Conditional Access policy

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) and go to **Entra ID > Conditional Access > New policy**.
2. **Name:** `Monitor Pradeep - Forms`.
3. **Users:** include **Pradeep Gupta**.
4. **Target resources:** **Select resources** > **Microsoft Forms**.
5. **Session:** tick **Use Conditional Access App Control** and choose **Monitor only**. Select **Select**.
6. **Enable policy:** **On**. Select **Create**.

## Exercise 3 - See the session being monitored

1. In a new InPrivate window, sign in to Forms as Pradeep.
2. A notice says the organisation is **monitoring** use of this app. Continue.
3. Look at the address bar: the URL now ends with something like `.mcas.ms`. That's the Defender for Cloud Apps reverse proxy.

The first time an app goes through App Control, it can take a few minutes before it appears in Defender. Sign in once to "teach" it.

## Exercise 4 - Add a Defender policy

1. Sign in to the **Microsoft Defender portal** (`https://security.microsoft.com`).
2. Go to **Cloud apps > Policies > Policy management** and open the **Conditional access** tab.
3. Select **Create policy > Session policy**.
4. **Policy name:** `Audit Forms activity`. **Session control type:** **Block activities**. (**Monitor only** records just the sign-in. To record other actions you pick a control type and use the **Audit** action.)
5. Under **Activities matching all of the following**, add **App** = **Microsoft Forms** (under **Automated Azure AD onboarding**), **User** = Pradeep, and **Activity type** = for example **Print** or **Copy**.
6. Under **Actions**, choose **Audit** (records but doesn't block).
7. Under **Alerts**, tick **Create an alert for each matching event with the policy's severity** and optionally **Send alert as email**.
8. Select **Create**.

Then go back to Entra and, in the Forms policy, change **Monitor only** to **Use custom policy** so the Defender policy is the one applied.

## Exercise 5 - Access policy: block unmanaged devices

An **access policy** decides whether the sign-in to the app is allowed at all, rather than watching the session.

1. In the Defender portal, go to **Cloud apps > Policies > Policy management > Conditional access** tab, then **Create policy > Access policy**.
2. **Name:** `Block Forms from unmanaged devices`.
3. Under **Activities matching all of the following**: **App** = **Microsoft Forms**, **Device** tag **does not equal** **Intune compliant** (and **Microsoft Entra hybrid joined** if you use it).
4. **Actions:** **Block**, and customise the message users see. Tick **Create an alert**.
5. **Create**.
6. In Entra, the Forms Conditional Access policy must still route the session to App Control with **Use custom policy**.
7. Sign in to Forms as Pradeep from a personal (unmanaged) device. He's blocked with your message; from an Intune-compliant device he gets in.

## Check it worked

1. Sign in to Forms as Pradeep again and open or create a form.
2. In the Defender portal, go to **Cloud apps > Activity log** and filter **App** = **Microsoft Forms**. Pradeep's activities appear, and any alerts show under **Incidents & alerts**.

## Clean up

Set the Conditional Access policy to **Off** and disable the Defender session and access policies.

## Gotchas

- Session control works in **browsers** only. Desktop and mobile apps aren't routed through the proxy.
- If you get an error on first sign-in, wait a few minutes and try again. The app is still being onboarded to App Control.
- Don't block the **Microsoft Defender for Cloud Apps - Session Controls** enterprise app in other Conditional Access policies, or App Control stops working.
- If two session policies conflict, the **more restrictive** one wins.
- **Access policies** allow or block the whole sign-in. **Session policies** allow it and monitor or control actions inside (downloads, uploads, copy/paste).

## Sources

- [Create Microsoft Defender for Cloud Apps session policies](https://learn.microsoft.com/defender-cloud-apps/session-policy-aad)
- [Onboard apps to Conditional Access app control using Microsoft Entra ID](https://learn.microsoft.com/defender-cloud-apps/apps-manual-onboarding-with-microsoft-entra-id)
- [Troubleshoot access and session controls](https://learn.microsoft.com/defender-cloud-apps/troubleshooting-proxy)
