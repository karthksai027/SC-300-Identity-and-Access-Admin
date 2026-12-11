# Lab 42 - Device join and registration, Windows Hello for Business and Entra Kerberos

**Time:** about 45 minutes · **Licence:** Entra ID Free for join/registration; P1 for some device settings; Intune for policy deployment · **Role:** Cloud Device Administrator; Intune Administrator; Hybrid Identity Administrator for Kerberos

## Scenario

New laptops should be Entra joined, personal phones only registered, and everyone should sign in to Windows with Windows Hello for Business. Users on hybrid devices also need single sign-on to file servers.

## Why this lab exists

Not in the original course labs. The exam lists **device settings**, **manage device join and device registration**, **implement and manage Windows Hello for Business**, and **enable Microsoft Entra Kerberos authentication for hybrid identities**.

## Device identity types

| Type | Device belongs to | Typical use | Sign in with |
|---|---|---|---|
| **Microsoft Entra registered** | User (BYOD) | Personal phone/laptop | Local or personal account, plus work account added |
| **Microsoft Entra joined** | Organisation, cloud only | New corporate Windows devices | Entra account |
| **Microsoft Entra hybrid joined** | Organisation, AD + Entra | Existing domain-joined PCs | AD account (synced) |

## Exercise 1 - Device settings

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) and go to **Entra ID > Devices > Device settings**.
2. Look at and set:

   | Setting | Lab value |
   |---|---|
   | Users may join devices to Microsoft Entra ID | **Selected**: a group of IT staff (default is All) |
   | Users may register their devices with Microsoft Entra ID | **All** (forced to All when Intune enrolment is configured) |
   | Require multifactor authentication to register or join devices | **No**, and use a Conditional Access policy for the **Register or join devices** user action instead (it must be No if you use that policy) |
   | Maximum number of devices | 20 (default 50, maximum 100, or Unlimited) |
   | Registering user is added as local administrator on the device during Microsoft Entra join | your choice; or manage with **Manage Additional local administrators** |
   | Enable Microsoft Entra Local Administrator Password Solution (LAPS) | **Yes** |
   | Restrict non-admin users from recovering the BitLocker key(s) for their owned devices | Yes (needs Privileged Role Administrator to change) |

3. **Save**.

## Exercise 2 - Join and register

### Entra join a Windows 11 PC

1. On a clean Windows 11 PC (or VM), go to **Settings > Accounts > Access work or school > Connect > Join this device to Microsoft Entra ID**.
2. Sign in as an allowed user, confirm the organisation, and restart.
3. Sign in to Windows with the Entra account. Run `dsregcmd /status`: **AzureAdJoined : YES**.

### Register a device

On another PC or a phone, **Access work or school > Connect** and sign in **without** choosing join (on a phone, add the work account in Authenticator or the Company Portal). The device shows as **Microsoft Entra registered**.

### Manage devices

1. Go to **Entra ID > Devices > All devices**. Check **Join type**, **Owner**, **MDM**, **Compliant** and **Activity**.
2. Select a device: **Disable** (blocks Entra sign-in with it, including its Windows Hello for Business credentials, and revokes its tokens), **Delete** (permanent, removes BitLocker keys too), **Show Recovery Key** (BitLocker; audited), and **Local administrator password recovery** (LAPS).
3. Clean up stale devices regularly: filter by **Activity** older than 90 days, disable, then delete later. Wipe or retire Intune-managed devices in Intune **before** deleting them here.

## Exercise 3 - Windows Hello for Business

On Entra joined devices WHfB is on by default for many tenants (if the device enrols in Intune), but set it explicitly:

1. In the **Intune admin center** (`https://intune.microsoft.com`), go to **Devices > Enrollment > Windows > Windows Hello for Business** (tenant-wide default), or create a configuration profile **Settings catalog > Windows Hello for Business** for a group.
2. Set **Use Windows Hello for Business = Enabled**, **Minimum PIN length = 6**, **Allow biometric authentication = Yes**, and **Use security keys for sign-in = Enabled**.
3. On the joined PC, sign out and in again. Windows prompts to set up a PIN (and face/fingerprint if available).

WHfB credentials are **phishing resistant** and count for the **Phishing-resistant MFA** authentication strength.

## Exercise 4 - Cloud Kerberos trust (Microsoft Entra Kerberos) for hybrid

Lets WHfB and FIDO2 users get Kerberos tickets for on-premises resources without a PKI.

1. On a domain-joined server with access to a DC, install the module and create the Entra Kerberos server object:

   ```powershell
   Install-Module -Name AzureADHybridAuthenticationManagement -AllowClobber
   $domain = $env:USERDNSDOMAIN
   $userPrincipalName = "admin@<tenant>.onmicrosoft.com"   # Hybrid Identity Administrator
   $domainCred = Get-Credential -Message "Domain Admin"
   Set-AzureADKerberosServer -Domain $domain -UserPrincipalName $userPrincipalName -DomainCredential $domainCred
   Get-AzureADKerberosServer -Domain $domain -UserPrincipalName $userPrincipalName -DomainCredential $domainCred
   ```

2. Deploy the WHfB policy with **Use cloud trust for on-premises authentication = Enabled** (Intune settings catalog or the Group Policy **Windows Hello for Business** template) to hybrid joined devices.
3. A user who signs in with WHfB can now open `\\fileserver\share` with single sign-on.

The same Entra Kerberos server object enables **passwordless security key sign-in to on-premises resources**. The **Trusted Domain Object** (`-SetupCloudTrust`) is a different, newer scenario and isn't needed for WHfB cloud Kerberos trust.

## Check it worked

- `dsregcmd /status` shows **AzureAdPrt : YES** and, for cloud Kerberos trust, **CloudTgt : YES** (on hybrid devices).
- Sign-in logs for the user show **Windows Hello for Business** under **Authentication details**.

## Clean up

Disconnect the test PC (**Access work or school > Disconnect**), delete the device object, and remove the Kerberos server object with `Remove-AzureADKerberosServer` if you don't need it.

## Gotchas

- **Rotate** the Entra Kerberos key regularly (`Set-AzureADKerberosServer -RotateServerKey`).
- Hybrid join needs Entra Connect (Sync) **device options** or Cloud Sync with the right SCP configured; it doesn't happen on its own.
- Disabling a device in Entra blocks its sign-in but doesn't wipe it. Use Intune for that.

## Sources

- [What is a device identity?](https://learn.microsoft.com/entra/identity/devices/overview)
- [Manage device identities](https://learn.microsoft.com/entra/identity/devices/manage-device-identities)
- [Windows Hello for Business cloud Kerberos trust deployment](https://learn.microsoft.com/windows/security/identity-protection/hello-for-business/deploy/hybrid-cloud-kerberos-trust)
- [Passwordless security key sign-in to on-premises resources](https://learn.microsoft.com/entra/identity/authentication/howto-authentication-passwordless-security-key-on-premises)
