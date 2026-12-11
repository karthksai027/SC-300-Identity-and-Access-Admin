# Lab 02 - Tenant properties, domains and privacy info

**Time:** about 15 minutes · **Licence:** Entra ID Free · **Role:** Global Administrator for privacy settings; Domain Name Administrator for domains

## Scenario

Tidy up the tenant: add a custom domain, set the organisation name and technical contact, find the tenant ID, and publish a privacy contact and privacy statement so guests see them.

## Exercise 1 - Add a custom domain

Skip the DNS part if you don't own a domain. You'll still see the steps.

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`).
2. Go to **Entra ID > Domain names** and select **Add custom domain**.
3. Enter your domain (for example `lab.yourdomain.com`) and select **Add domain**.
4. Entra shows a **TXT** record (`MS=ms12345678`). Add it at your DNS provider.
5. Back in Entra, select **Verify**. DNS can take a while, so come back later if it fails.
6. Once verified, you can use it for user names (`alex@lab.yourdomain.com`) and set it as the primary domain.

## Exercise 2 - Name, contact and tenant ID

1. Go to **Entra ID > Overview > Properties**.
2. Change **Name** to `Contoso Marketing` and set **Technical contact** to your admin email. Select **Save**. The name changes straight away in the top-right corner.
3. Look at **Country or region**. It was set when the tenant was created and **can't be changed**. It decides the data location.
4. Copy the **Tenant ID** somewhere. You'll need it in Lab 06 (Google federation) and for PowerShell.

You can also get the tenant ID from **Entra ID > Overview** directly, or with `(Get-MgOrganization).Id` after `Connect-MgGraph`.

## Exercise 3 - Privacy information

1. Still on **Properties**, fill in:

   | Setting | Value |
   |---|---|
   | Global privacy contact | `AllanD@<tenant>.onmicrosoft.com` |
   | Privacy statement URL | Any page you control. The original lab's sample PDF works: `https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator/blob/master/Allfiles/Labs/Lab2/SC-300-Lab_ContosoPrivacySample.pdf` |

2. Select **Save**.

The global privacy contact is who Microsoft contacts about a data breach (it falls back to Global Administrators if empty). The URL is shown to guests on the consent screen. Without it, guests see a line saying the organisation hasn't provided its privacy statement.

## Check it worked

1. Go to `https://myaccount.microsoft.com` (signed in as any user).
2. Select **Settings & Privacy**, then the **Privacy** tab.
3. Under **Organization's notice**, the link to your privacy statement should appear.

## Clean up

Leave the name and privacy info. Remove the custom domain if you don't need it (**Domain names**, select it, **Delete**). It can't be deleted while users or groups still use it.

## Gotchas

- Changing the **Name** doesn't change the `.onmicrosoft.com` domain. That's permanent.
- A domain can be verified in only **one** tenant at a time.
- Setting a new primary domain doesn't rename existing users. Change their UPNs separately.

## Sources

- [Add your custom domain name](https://learn.microsoft.com/entra/fundamentals/add-custom-domain)
- [Add your organization's privacy info](https://learn.microsoft.com/entra/fundamentals/properties-area)
