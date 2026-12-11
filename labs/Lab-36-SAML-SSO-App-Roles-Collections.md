# Lab 36 - SAML single sign-on, app roles and My Apps collections

**Time:** about 40 minutes · **Licence:** Entra ID Free for SAML SSO and app roles; P1 for collections and group assignment · **Role:** Cloud Application Administrator

## Scenario

Set up real single sign-on to a SaaS app using SAML, give users different roles inside an app, and organise My Apps into tabs.

## Why this lab exists

[Lab 20](Lab-20-Enterprise-App-Assignment.md) adds a gallery app but never configures SSO. The exam lists **integration for SaaS apps**, **assign, classify, and manage users, groups, and app roles**, **create app roles**, and **create and manage application collections**.

## Exercise 1 - Add the SAML Toolkit app

Microsoft's **Microsoft Entra SAML Toolkit** is a free test app made for this.

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Enterprise apps > New application**, search for **Microsoft Entra SAML Toolkit**, and **Create**.
3. Select **Users and groups > Add user/group**, assign **Adele Vance** and yourself.

## Exercise 2 - Configure SAML SSO

1. Select **Single sign-on > SAML**.
2. In **Basic SAML Configuration**, select **Edit** and set:

   | Field | Value |
   |---|---|
   | Reply URL (Assertion Consumer Service URL) | `https://samltoolkit.azurewebsites.net/SAML/Consume` |
   | Sign on URL | `https://samltoolkit.azurewebsites.net/` |
   | Identifier (Entity ID) | from the toolkit later (step 8) |

3. **Save**.
4. In **SAML Certificates**, download **Certificate (Raw)**.
5. In **Set up Microsoft Entra SAML Toolkit**, copy **Login URL**, **Microsoft Entra Identifier** and **Logout URL**.
6. Go to `https://samltoolkit.azurewebsites.net`, **Register** an account, then select **SAML Configuration > Create**.
7. Paste the three values and upload the **Certificate (Raw)** file. **Create**.
8. The toolkit shows its own **Sign-on URL**, **Identifier** and **ACS URL**. Copy the **Identifier** (and check the others) into Entra's **Basic SAML Configuration**, then **Save**.

### Test it

Select **Test this application** (or open the tile in `https://myapps.microsoft.com` as Adele). You land in the toolkit signed in, and it shows the claims it received.

### Attributes & Claims

Select **Edit** on **Attributes & Claims**. The default is **NameID = user.userprincipalname** plus given name, surname, email and name. Add a claim if the app needs it, for example **department = user.department**.

## Exercise 3 - Create app roles

1. Go to **Entra ID > App registrations > All applications > Demo app** (from [Lab 19](Lab-19-Register-an-Application.md)).
2. Select **App roles > Create app role**:

   | Field | Value |
   |---|---|
   | Display name | `Approver` |
   | Allowed member types | **Users/Groups** |
   | Value | `Expense.Approve` |
   | Description | `Can approve expense claims` |
   | Enable this app role | ticked |

3. Create a second role `Viewer` with value `Expense.View`.
4. Go to **Entra ID > Enterprise apps > Demo app > Users and groups > Add user/group**. Pick **Adele**, under **Select a role** choose **Approver**, and **Assign**. Assign **Alex** as **Viewer**.

When Adele signs in, her token has a `roles` claim with `Expense.Approve`. The app's code decides what that allows. **Allowed member types = Applications** creates an **application permission** that other apps can request instead.

## Exercise 4 - Classify the app's permissions

1. In **Enterprise apps > Consent and permissions > Permission classifications**, add low-risk permissions such as **User.Read**, **openid**, **profile**, **email**.
2. In **User consent settings**, choose **Allow user consent for apps from verified publishers, for selected permissions (Recommended)**. Users can then consent only to the low-impact permissions you classified.

## Exercise 5 - My Apps collections

1. Go to **Entra ID > Enterprise apps > App launchers** (then **Collections** if shown) and select **New collection**.
2. **Name:** `Finance tools`, description. On **Applications**, add **Demo app** and the **SAML Toolkit**. On **Users and groups**, add a group containing Adele. **Create**.
3. As Adele, open `https://myapps.microsoft.com`. A **Finance tools** tab appears with only those apps.

A collection only **filters** apps the user already has access to; it doesn't grant access.

## Check it worked

1. **Test this application** on the SAML Toolkit signs Adele in and shows her claims.
2. Adele's token for **Demo app** contains `"roles": ["Expense.Approve"]` (decode it at `https://jwt.ms` if you have a test client), and Alex's contains `Expense.View`.
3. Adele sees the **Finance tools** tab in My Apps; Grady doesn't.

## Clean up

Delete the SAML Toolkit app (and your toolkit account), remove the app role assignments, and delete the collection.

## Gotchas

- The SAML signing certificate expires (3 years by default). Set **Notification email** and renew before it expires, or SSO breaks.
- A mismatched **Identifier** or **Reply URL** gives errors like `AADSTS700016` or `AADSTS50011`. The error page tells you which value was sent.
- App roles defined on the **app registration** appear on its enterprise app automatically; don't confuse them with Entra **admin** roles.

## Sources

- [Microsoft Entra SAML Toolkit tutorial](https://learn.microsoft.com/entra/identity/saas-apps/saml-toolkit-tutorial)
- [Add app roles and get them from a token](https://learn.microsoft.com/entra/identity-platform/howto-add-app-roles-in-apps)
- [Configure permission classifications](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-permission-classifications)
- [Create collections on the My Apps portal](https://learn.microsoft.com/entra/identity/enterprise-apps/access-panel-collections)
