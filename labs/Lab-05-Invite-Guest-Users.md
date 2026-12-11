# Lab 05 - Invite guest users

**Time:** about 20 minutes · **Licence:** Entra ID Free · **Role:** Guest Inviter (or User Administrator)

## Scenario

You work with vendors who need access to a few resources. Invite one guest from the admin center, a batch from a CSV file, and one with PowerShell.

## Before you start

Use a real email address you can open (a personal Outlook.com or Gmail account works). Made-up addresses get an invitation but nobody can redeem it.

## Exercise 1 - Invite one guest

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Users > All users** and select **New user > Invite external user**.
3. On **Basics**, enter the guest's **Email** and a **Display name**. Leave **Send invite message** ticked and add a short **Message** if you like.
4. On **Properties**, check that **User type** is **Guest**. Add **Company name** (for example `Fabrikam`); it's handy for dynamic groups later.
5. Select **Review + invite**, then **Invite**.
6. In **All users**, the guest appears with **User type** = **Guest** and **Creation type** = **Invitation**.

### Redeem the invitation

1. Open the invitation email in the guest's mailbox and select **Accept invitation**.
2. Sign in with that account (Microsoft account, Google, or a one-time passcode), review the permissions page and select **Accept**.
3. The guest lands in **My Apps**. In Entra, their **Invitation state** changes to **Accepted**.

## Exercise 2 - Bulk invite

1. In **All users**, select **Bulk operations > Bulk invite**.
2. Select **Download** to get the CSV template. Keep the first two header rows.
3. Add a row per guest. Required: **Email address to invite** and **Redirection url** (for example `https://myapps.microsoft.com`). Set **Send invitation message (true or false)** to `true`.
4. Upload the file, wait for validation, and select **Submit**.
5. Track progress in **Bulk operation results**. Fix and resubmit any failed rows.

## Exercise 3 - Invite with Microsoft Graph PowerShell

```powershell
Install-Module Microsoft.Graph.Identity.SignIns -Scope CurrentUser
Connect-MgGraph -Scopes "User.Invite.All"

$params = @{
    invitedUserEmailAddress = "partner@example.com"
    invitedUserDisplayName  = "Partner Test"
    inviteRedirectUrl       = "https://myapps.microsoft.com"
    sendInvitationMessage   = $true
}
$inv = New-MgInvitation -BodyParameter $params
$inv.InviteRedeemUrl   # the link you can share manually if needed
```

## Check it worked

```powershell
Get-MgUser -Filter "userType eq 'Guest'" -Property DisplayName,Mail,ExternalUserState |
  Select DisplayName, Mail, ExternalUserState
```

`ExternalUserState` is `PendingAcceptance` until the guest redeems, then `Accepted`.

## Clean up

Delete the test guests (**All users**, tick them, **Delete**). Or keep one for Lab 06 and Lab 22.

## Gotchas

- **Group email addresses** (distribution lists) can't be invited. Invite people one by one.
- If a guest can't redeem, select them and use **Reset redemption status**. They redeem again without losing their access.
- Invitations follow the domain allow/deny list from [Lab 04](Lab-04-External-Collaboration-Settings.md).

## Sources

- [Add B2B collaboration users in the Microsoft Entra admin center](https://learn.microsoft.com/entra/external-id/add-users-administrator)
- [Bulk invite B2B collaboration users](https://learn.microsoft.com/entra/external-id/tutorial-bulk-invite)
- [Invitation redemption](https://learn.microsoft.com/entra/external-id/redemption-experience)
