# Lab 12 - Configure smart lockout and banned passwords

**Time:** about 10 minutes (plus 30 for the optional on-premises part) · **Licence:** Entra ID P1 to change the values · **Role:** Authentication Policy Administrator

## Scenario

Password-spray attacks are hitting your sign-in page. Check and tune smart lockout, and add your company's own words to the banned password list.

## Exercise 1 - Smart lockout

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Authentication methods > Password protection**.
3. Under **Custom smart lockout**:

   | Setting | Value | Why |
   |---|---|---|
   | Lockout threshold | `10` | Default. Lower means more lockouts for real users. |
   | Lockout duration in seconds | `120` | Longer than the 60-second default, to slow down attackers |

4. Select **Save**.

How it works: after the threshold, the account is locked for the duration, and each further failure locks it for longer. Repeating the **same** wrong password doesn't count again. Smart lockout also tells apart sign-ins from familiar and unfamiliar locations, so an attacker elsewhere doesn't lock out the real user.

## Exercise 2 - Custom banned passwords

1. On the same page, set **Enforce custom list** to **Yes**.
2. In **Custom banned password list**, add words like your company name, product names and local sports teams, one per line, for example:

   ```text
   contoso
   fabrikam
   seattle
   ```

3. Select **Save**.

Entra also blocks variations (`C0nt0so2026!`) and combines this list with Microsoft's global banned list.

## Exercise 3 (optional) - Password protection for on-premises AD

If you have the domain controller from [Lab 07](Lab-07-Hybrid-Identity-Cloud-Sync.md), apply the same banned password lists to AD password changes.

1. On a domain-joined **member server** (not a domain controller), download and run `AzureADPasswordProtectionProxySetup.exe` (the proxy service).
2. In an elevated PowerShell on that server:

   ```powershell
   Import-Module AzureADPasswordProtection
   Register-AzureADPasswordProtectionProxy -AccountUpn admin@<tenant>.onmicrosoft.com
   Register-AzureADPasswordProtectionForest -AccountUpn admin@<tenant>.onmicrosoft.com
   Test-AzureADPasswordProtectionProxyHealth -TestAll
   ```

   The first proxy registration needs a Global Administrator; registering the forest also needs Enterprise Admin rights in AD.
3. On each domain controller, install the DC agent and **reboot** (the password filter loads at startup):

   ```console
   msiexec.exe /i AzureADPasswordProtectionDCAgentSetup.msi /quiet /qn
   ```

4. Back in **Entra ID > Authentication methods > Password protection**, set **Enable password protection on Windows Server Active Directory** to **Yes** and **Mode** to **Audit**. **Save**.
5. Run in **Audit** for a while (weak passwords are allowed but logged on the DCs), then switch **Mode** to **Enforced** to block them.

This is where **Mode** belongs; it has no effect on cloud smart lockout.

## Check it worked

1. In an InPrivate window, go to `https://login.microsoftonline.com` and sign in as a test user with the wrong password repeatedly.
2. After the threshold you see a message that the account is temporarily locked. It unlocks by itself after the duration.
3. As that user, try to change your password to something containing `contoso`. It's refused.

## Clean up

Leave these settings in place. They're sensible defaults.

## Gotchas

- The number of failed attempts before a lockout can be slightly off from the threshold you set, so don't expect the test to lock on exactly the 10th try.
- If you have on-premises AD (pass-through authentication or hybrid), set the AD lockout threshold at least two to three times **higher** than the Entra one, and make the Entra duration **longer** than the AD one (Entra counts in seconds, AD in minutes). That way Entra locks attackers out before AD locks the real account.

## Sources

- [Protect user accounts with Microsoft Entra smart lockout](https://learn.microsoft.com/entra/identity/authentication/howto-password-smart-lockout)
- [Eliminate bad passwords with Microsoft Entra Password Protection](https://learn.microsoft.com/entra/identity/authentication/concept-password-ban-bad)
- [Zero Trust: protect identities and secrets](https://learn.microsoft.com/entra/fundamentals/zero-trust-protect-identities)
