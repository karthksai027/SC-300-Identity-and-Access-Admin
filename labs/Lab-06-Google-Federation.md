# Lab 06 - Add Google as an identity provider for guests

**Time:** about 30 minutes · **Licence:** Entra ID Free · **Role:** External Identity Provider Administrator

## Scenario

Some vendors only have Gmail accounts. Let them sign in as guests with their Google account instead of creating a new Microsoft account or using one-time passcodes.

## Before you start

- A **new** Gmail account for testing. An account with passkeys or advanced protection can make the lab confusing.
- Your **tenant ID** and `.onmicrosoft.com` name ([Lab 02](Lab-02-Tenant-Properties.md)).

## Exercise 1 - Set up the Google project

1. Go to `https://console.cloud.google.com` and sign in with the test Gmail account.
2. Create a project called `EntraB2B` and switch to it.
3. Open **Google Auth Platform** (search for it, or **APIs & Services > OAuth consent screen**) and select **Get started**.
4. Fill in **App name** `Microsoft Entra B2B`, a support email, **Audience: External**, a contact email, accept the policy, then **Create**.
5. Under **Branding > Authorized domains**, add `microsoftonline.com` and **Save**.
6. Under **Audience > Test users**, add the Gmail account you'll invite. While the app is in **Testing**, only test users can sign in.
7. Under **Clients**, select **Create client**, choose **Web application** and name it `Microsoft Entra B2B`.
8. Leave **Authorized JavaScript origins** empty. Microsoft's steps don't use it (the original lab added one, but it isn't needed).
9. Under **Authorized redirect URIs**, add all three, replacing the placeholders:

   ```text
   https://login.microsoftonline.com
   https://login.microsoftonline.com/te/<tenant ID>/oauth2/authresp
   https://login.microsoftonline.com/te/<tenant name>.onmicrosoft.com/oauth2/authresp
   ```

10. Select **Create** and copy the **Client ID** and **Client secret**.

## Exercise 2 - Add Google in Entra

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > External Identities > All identity providers**.
3. On the **Built-in** tab, select **Configure** next to **Google**.
4. Paste the **Client ID** and **Client secret** and select **Save**.

## Exercise 3 - Invite and sign in

1. Go to **Entra ID > Users > All users > New user > Invite external user** and invite the Gmail address (see [Lab 05](Lab-05-Invite-Guest-Users.md)).
2. In an InPrivate window, open the invitation email in Gmail and select **Accept invitation**.
3. You're sent to **Google** to sign in. Consent to the permissions page.
4. You land in **My Apps** for your tenant.

### Sign in again later

Guests should use a link that includes your tenant, for example `https://myapps.microsoft.com/?tenantid=<tenant ID>`, or `https://login.microsoftonline.com` > **Sign-in options** > **Sign in to an organization** > enter your domain. A plain `login.microsoftonline.com` sign-in with a Gmail address doesn't know which tenant to use.

## Check it worked

In **All users**, open the guest. Under **Identities**, the **Issuer** shows `google.com`.

## Clean up

Delete the guest, remove Google from **All identity providers** if you don't need it, and delete the Google Cloud project.

## Gotchas

- `redirect_uri_mismatch` from Google means a redirect URI is missing or mistyped. Compare it character by character with the list above.
- This is for **Gmail** accounts. For a partner on **Google Workspace** with its own domain, use SAML/WS-Fed federation instead.
- Google blocks sign-in inside **embedded web views** (some mobile and desktop apps). Browser sign-in works.
- Guests who redeemed **before** Google was added keep their old method. Use **Reset redemption status** on the guest to switch them.

## Sources

- [Add Google as an identity provider for B2B guest users](https://learn.microsoft.com/entra/external-id/google-federation)
- [Invitation redemption order](https://learn.microsoft.com/entra/external-id/redemption-experience)
