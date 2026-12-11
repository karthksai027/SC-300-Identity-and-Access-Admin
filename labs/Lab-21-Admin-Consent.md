# Lab 21 - Grant tenant-wide admin consent

**Time:** about 15 minutes · **Licence:** Entra ID Free · **Role:** see the table below

## Scenario

**Demo app** from [Lab 19](Lab-19-Register-an-Application.md) needs to read user profiles for the whole organisation. Add the permission and grant admin consent once, so users aren't each asked.

## Exercise 1 - Add a permission

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > App registrations > All applications > Demo app**.
3. Select **API permissions > Add a permission > Microsoft Graph > Application permissions**.
4. Search for and tick **User.Read.All**, then **Add permissions**.
5. The **Status** column says **Not granted for <tenant>**.

## Exercise 2 - Grant consent from App registrations

1. Still on **API permissions**, select **Grant admin consent for <tenant>**.
2. Review the list and select **Yes**.
3. **Status** changes to **Granted for <tenant>** with a green tick.

Granting here **replaces** previously granted permissions for this app with exactly what's listed. If someone granted more earlier and it isn't listed here, it's removed.

## Exercise 3 - Grant consent from Enterprise apps

1. Go to **Entra ID > Enterprise apps > All applications** and open **Demo app** (the service principal created when you registered it).
2. Select **Security > Permissions**.
3. On **Admin consent**, you see the granted permissions with the date and who granted them.
4. Select **Grant admin consent for <tenant>**. A sign-in window opens showing the permissions requested. Select **Accept**.

Use this route for apps from **other** publishers, where you have no App registration to edit.

## Check it worked

1. On **Enterprise apps > Demo app > Permissions**, the **Admin consent** tab lists **User.Read.All** (Application).
2. Optional: with the app's client ID and the secret from Lab 19, get a token with the client credentials flow and call `https://graph.microsoft.com/v1.0/users`. It returns all users.

## Clean up

On **API permissions**, open the **...** menu next to **User.Read.All**, choose **Revoke admin consent**, then **Remove permission**.

## Gotchas

- Granting tenant-wide consent lets the app's publisher access your data. Check what each permission does before approving.
- Users can only consent to low-risk permissions from verified publishers if **Consent and permissions > User consent settings** allows it. Turn on the **admin consent workflow** so users can request approval instead of being stuck.
- Application permissions work **without** a signed-in user, so treat them as more sensitive than delegated ones.

## Sources

- [Grant tenant-wide admin consent to an application](https://learn.microsoft.com/entra/identity/enterprise-apps/grant-admin-consent)
- [Manage app consent policies](https://learn.microsoft.com/entra/identity/enterprise-apps/manage-app-consent-policies)
