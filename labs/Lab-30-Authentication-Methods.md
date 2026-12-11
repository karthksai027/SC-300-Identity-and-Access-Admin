# Lab 30 - Authentication methods: TAP, passkeys, CBA, registration campaign, revoking sessions

**Time:** about 45 minutes · **Licence:** Entra ID Free for methods; P1 for Conditional Access and authentication strengths · **Role:** Authentication Policy Administrator; Authentication Administrator; Privileged Authentication Administrator for CBA certificate authorities

## Scenario

Move people towards passwordless. Onboard a new starter with a Temporary Access Pass, let them register a passkey, push Microsoft Authenticator with a registration campaign, look at certificate-based authentication, and practise locking out a compromised account.

## Why this lab exists

Not in the original course labs. The exam's "user authentication" section names certificate-based authentication, Temporary Access Pass, Microsoft Authenticator, passkeys (FIDO2), and **disabling accounts and revoking user sessions**.

## Before you start

- Test user **Alex Wilber** and a phone with Microsoft Authenticator (iOS 17+ or Android 14+ for passkeys in Authenticator), or a FIDO2 security key.
- All of these are under **Entra ID > Authentication methods > Policies**.

## Exercise 1 - Temporary Access Pass (TAP)

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Authentication methods > Policies > Temporary Access Pass**.
3. Turn on **Enable**, and target a group containing Alex (or **All users** for the lab).
4. Select **Configure** and look at the defaults:

   | Setting | Default | Range |
   |---|---|---|
   | Minimum lifetime | 1 hour | 10 minutes to 30 days |
   | Maximum lifetime | 8 hours | 10 minutes to 30 days |
   | Default lifetime | 1 hour | within min/max |
   | One-time use | No | Yes makes every TAP in the tenant one-time |
   | Length | 8 | 8-48 characters |

5. Select **Save**.
6. Go to **Entra ID > Users > Alex Wilber > Authentication methods > Add authentication method**, choose **Temporary Access Pass**, keep the default lifetime, and select **Add**. Copy the pass; you can't see it again after **OK**.

Creating a TAP for a normal user needs **Authentication Administrator**; for an admin it needs **Privileged Authentication Administrator**. You can't create one for yourself.

## Exercise 2 - Passkeys (FIDO2)

1. Go to **Authentication methods > Policies > Passkey (FIDO2)**.
2. On **Enable and target**, turn on **Enable** and target the same group.
3. If a banner offers **passkey profiles**, opt in (you can't opt out later). On **Configure**, check the **Default passkey profile**: **Allow self-service set up = Yes**. Choose which passkey types to allow (**Device-bound**, and **Synced** if you want iCloud/Google synced passkeys).
4. **Save**.

### Register as Alex using the TAP

1. In an InPrivate window, go to `https://mysignins.microsoft.com/security-info` and sign in as Alex. Enter the **TAP** when asked instead of a password.
2. Select **Add sign-in method > Passkey** and follow the prompts (security key, or **Microsoft Authenticator** on the phone).
3. Sign out, then sign in again choosing **Sign-in options > Face, fingerprint, PIN or security key**. No password needed.

A **one-time** TAP used to register a passkey must be finished within **10 minutes** of signing in.

## Exercise 3 - Registration campaign for Authenticator

1. Go to **Entra ID > Authentication methods > Registration campaign** and select **Edit**.
2. **State:** **Enabled** (the other options are **Microsoft managed** and **Disabled**). **Authentication method:** **Microsoft Authenticator** (or **Passkey**; one method per campaign). **Days allowed to snooze:** 1 (0-14). **Limited number of snoozes:** On, so registration becomes required after 3 snoozes. **Include:** a test group.
3. **Save**.

Users in scope who don't have Authenticator push yet get a prompt after their next **interactive** sign-in with MFA (silent single sign-on doesn't show the prompt). The campaign encourages a specific method; the **MFA registration policy** in [Lab 15](Lab-15-MFA-Registration-Policy.md) forces users to register at least one method.

## Exercise 4 - Certificate-based authentication (walk-through)

You need your own certificate authority (CA) to finish this; otherwise just look at each screen.

1. Add your CA as **Privileged Authentication Administrator**: search for **Public key infrastructure** in the admin center, select **Create PKI**, then **Add certificate authority**, upload the root CA certificate (mark **Root = Yes**) and enter its CRL URL.
2. Go to **Authentication methods > Policies > Certificate-based authentication**. **Enable**, tick **I Acknowledge**, and target a **test group** (not all users).
3. On **Configure**:
   - **Authentication binding:** protection level **Single-factor** (default) or **Multifactor authentication**. Add **rules** by certificate issuer or policy OID to make some certificates count as MFA.
   - **Username binding:** map a certificate field (for example **PrincipalName** or **RFC822Name**) to a user attribute (**userPrincipalName**, **onPremisesUserPrincipalName** or **certificateUserIds**).
4. **Save**. Users then pick **Use a certificate or smart card** at sign-in.

## Exercise 5 - Authentication strength

1. Go to **Entra ID > Authentication methods > Authentication strengths** and look at the built-in ones: **Multifactor authentication**, **Passwordless MFA**, **Phishing-resistant MFA**.
2. Create a Conditional Access policy for a test admin group: **Grant > Require authentication strength > Phishing-resistant MFA**, in **Report-only**.

## Exercise 6 - Disable an account and revoke sessions

Pretend Alex's account is compromised.

1. Go to **Entra ID > Users > Alex Wilber**. Under **Account status** select **Edit**, clear **Account enabled**, and **Save**.
2. On Alex's **Overview**, select **Revoke sessions**. This invalidates refresh tokens so apps must sign in again.
3. On **Authentication methods**, delete any method you don't trust, and select **Require re-register multifactor authentication** if needed. Reset the password.

The same with PowerShell:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All","User.RevokeSessions.All"
$u = Get-MgUser -UserId "AlexW@<tenant>.onmicrosoft.com"
Update-MgUser -UserId $u.Id -AccountEnabled:$false
Revoke-MgUserSignInSession -UserId $u.Id
```

Existing **access tokens** can stay valid for up to an hour unless the app supports continuous access evaluation ([Lab 31](Lab-31-Advanced-Conditional-Access.md)).

## Check it worked

1. Alex signs in with his passkey and no password. **Sign-in logs > Authentication details** shows **Passkey (FIDO2)** (or **Passkey (Microsoft Authenticator)**).
2. After Exercise 6, Alex's sign-ins fail with **user account is disabled**, and the audit log shows **Revoke sessions**.

## Clean up

Re-enable Alex, delete the TAP, turn the registration campaign off, and set the CBA policy back to disabled.

## Gotchas

- A TAP doesn't end existing sessions when it expires. Use sign-in frequency if you need that.
- TAP can't be issued to **external** guests.
- Passkeys and other methods are managed **only** in the Authentication methods policy now; the old per-user MFA "verification options" no longer control them.

## Sources

- [Configure Temporary Access Pass](https://learn.microsoft.com/entra/identity/authentication/howto-authentication-temporary-access-pass)
- [Enable passkeys (FIDO2)](https://learn.microsoft.com/entra/identity/authentication/how-to-authentication-passkeys-fido2)
- [Configure certificate-based authentication](https://learn.microsoft.com/entra/identity/authentication/how-to-certificate-based-authentication)
- [Registration campaign](https://learn.microsoft.com/entra/identity/authentication/how-to-mfa-registration-campaign)
- [Revoke user access](https://learn.microsoft.com/entra/identity/users/users-revoke-access)
