# Lab 19 - Register an application and delegate app management

**Time:** about 30 minutes · **Licence:** Entra ID Free (P1 for custom roles) · **Role:** Application Developer / Cloud Application Administrator; Privileged Role Administrator for the custom role

## Scenario

A developer team is building an internal API. Register it, set a redirect URI, add a client secret, publish two permission scopes, and create a custom role so someone can manage the app's credentials without being an app admin for the whole tenant.

## Exercise 1 - Register the app

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > App registrations** and select **New registration**.
3. **Name:** `Demo app`. **Supported account types:** **Single tenant**. Leave **Redirect URI** empty for now. Select **Register**.
4. On **Overview**, copy the **Application (client) ID** and **Directory (tenant) ID**.

## Exercise 2 - Add a redirect URI

1. Select **Authentication** (or **Authentication (Preview)**).
2. Select **Add a platform** (or **Add Redirect URI**) and choose **Web**.
3. Enter `https://localhost` and select **Configure**.

| Platform | When to use |
|---|---|
| Web | Server-side web apps that can keep a secret |
| Single-page application | Browser JavaScript apps (uses PKCE, no secret) |
| Mobile and desktop | Native apps |

## Exercise 3 - Add a client secret

1. Select **Certificates & secrets > Client secrets > New client secret**.
2. **Description:** `SC300 lab secret`, **Expires:** **90 days**. Select **Add**.
3. Copy the **Value** now. It's shown only once.

## Exercise 4 - Expose two scopes

1. Select **Expose an API**. Next to **Application ID URI**, select **Add** and accept the default `api://<client ID>` (or set `api://DemoAppAPI`), then **Save**.
2. Select **Add a scope** and enter:

   | Field | Value |
   |---|---|
   | Scope name | `Employees.Read.All` |
   | Who can consent | **Admins and users** |
   | Admin consent display name | `Read employee records` |
   | Admin consent description | `Allows the app to read all employee data.` |
   | User consent display name | `Read your employee records` |
   | User consent description | `Allows the app to read employee data.` |
   | State | Enabled |

3. Select **Add scope**, then add a second one, `Employees.Write.All`, with **Who can consent** = **Admins only**.

The full scope a client asks for is the Application ID URI plus the name, for example `api://DemoAppAPI/Employees.Read.All`.

## Exercise 5 - Custom role for credential management

1. Go to **Entra ID > Roles & admins** and select **New custom role**.
2. **Name:** `App credential manager`. Select **Next**.
3. Search for `credentials` and tick **microsoft.directory/applications/credentials/update**. Select **Next**, then **Create**.
4. Open **Entra ID > App registrations > Demo app > Roles and administrators**.
5. Select **App credential manager**, then **Add assignments**, and add **Chris Green**.

Chris can now add and remove secrets and certificates on **Demo app only**, not on any other app.

## Check it worked

Sign in as Chris (InPrivate) and open **App registrations > All applications > Demo app > Certificates & secrets**. He can add a secret. On any other app, the button is greyed out.

## Clean up

Keep **Demo app**; [Lab 21](Lab-21-Admin-Consent.md) uses it. Remove Chris's custom role assignment when done.

## Gotchas

- By default **every user** can register apps (**Entra ID > Users > User settings > Users can register applications**). Many organisations turn this off and use the **Application Developer** role instead.
- Custom roles can only use permissions marked as available for custom roles (apps, enterprise apps, consent, devices, users, groups).
- Expiring secrets show up in **Entra ID > Overview > Recommendations**.

## Sources

- [Register an application](https://learn.microsoft.com/entra/identity-platform/quickstart-register-app)
- [Configure an application to expose a web API](https://learn.microsoft.com/entra/identity-platform/quickstart-configure-app-expose-web-apis)
- [Create a custom role in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/role-based-access-control/custom-create)
