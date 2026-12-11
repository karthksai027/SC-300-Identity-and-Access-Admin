# Lab 44 - Choosing and creating workload identities

**Time:** about 40 minutes · **Licence:** Azure subscription; Entra ID Free · **Role:** Owner or Contributor on a resource group; Application Administrator; Domain Admin for the gMSA part

## Scenario

Three teams need non-human identities: an Azure Function that reads storage, a GitHub Actions pipeline that deploys to Azure, and an on-premises Windows service. Pick the right identity type for each and set it up without storing passwords.

## Why this lab exists

[Lab 16](Lab-16-Managed-Identity-and-Key-Vault.md) uses a system-assigned managed identity. The exam also asks you to **select appropriate identities for applications and Azure workloads, including managed identities, service principals, user accounts, and managed service accounts**, and to **create managed identities**.

## Which identity to use

| Workload | Use | Why |
|---|---|---|
| Runs **in Azure** (VM, App Service, Function, AKS) | **Managed identity** | No secrets; Azure rotates the credentials |
| Several Azure resources sharing one identity, or identity must survive resource deletion | **User-assigned** managed identity | Created once, attached to many resources |
| One resource, identity tied to its lifecycle | **System-assigned** managed identity | Deleted with the resource |
| Runs **outside Azure** with an OIDC token (GitHub Actions, Kubernetes, another cloud) | **App registration or user-assigned MI + federated credential** (workload identity federation) | No secret to leak |
| Runs outside Azure with no federation option | **Service principal with a certificate** | Certificates beat client secrets |
| Windows service on-premises talking to AD | **Group managed service account (gMSA)** or **delegated MSA (dMSA, Windows Server 2025)** | AD rotates the password automatically |
| Anything a person signs in as | **User account** | Only for people, never for apps (no MFA, password expiry problems) |

## Exercise 1 - Create a user-assigned managed identity

1. In the **Azure portal** (`https://portal.azure.com`), search for **Managed Identities** and select **Create**.
2. **Resource group:** `rg-sc300-wid` (new), **Name:** `id-shared-reader`, a nearby region. **Review + create**, **Create**.
3. Open a storage account (create one if needed), select **Access control (IAM) > Add role assignment**, choose **Storage Blob Data Reader**, assign access to **Managed identity**, and pick `id-shared-reader`.
4. Open any VM or App Service, go to **Identity > User assigned > Add**, and attach `id-shared-reader`.

The same identity can now be attached to other resources, and keeps its role assignments if a VM is deleted.

## Exercise 2 - Federated credential for GitHub Actions

1. Open `id-shared-reader` and select **Settings > Federated credentials > Add credential**.
2. **Federated credential scenario:** **GitHub Actions deploying Azure resources**.
3. Fill in your **Organization** (GitHub user), **Repository**, **Entity type** = **Branch**, **Branch** = `main`, and a **Name**. Issuer, audience and subject fill in automatically. **Add**.
4. In the repository, add the client ID, tenant ID and subscription ID as GitHub secrets, and use them in a workflow:

   ```yaml
   permissions:
     id-token: write
     contents: read
   steps:
     - uses: azure/login@v2
       with:
         client-id: ${{ secrets.AZURE_CLIENT_ID }}
         tenant-id: ${{ secrets.AZURE_TENANT_ID }}
         subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
     - run: az storage account list -o table
   ```

The workflow signs in with GitHub's short-lived token. There's no client secret anywhere. The same option exists on an **app registration** under **Certificates & secrets > Federated credentials** (up to 20 per app or identity).

## Exercise 3 - Service principal with a certificate

1. Create a self-signed certificate for the lab:

   ```powershell
   $cert = New-SelfSignedCertificate -Subject "CN=sc300-sp" -CertStoreLocation Cert:\CurrentUser\My -KeySpec Signature -NotAfter (Get-Date).AddMonths(6)
   Export-Certificate -Cert $cert -FilePath .\sc300-sp.cer
   ```

2. In Entra, **App registrations > New registration** `sc300-automation`, then **Certificates & secrets > Certificates > Upload certificate** and upload `sc300-sp.cer`.
3. Give it what it needs (for example an Azure role on a resource group, or a Graph application permission with admin consent, see [Lab 21](Lab-21-Admin-Consent.md)).
4. Sign in as the service principal:

   ```powershell
   Connect-MgGraph -ClientId "<app id>" -TenantId "<tenant ID>" -CertificateThumbprint $cert.Thumbprint
   ```

## Exercise 4 (optional) - Group managed service account

On a domain controller (needs the AD PowerShell module):

```powershell
# Once per forest; in a lab, backdate so it's usable immediately
Add-KdsRootKey -EffectiveTime ((Get-Date).AddHours(-10))

New-ADServiceAccount -Name gmsa-app01 -DNSHostName gmsa-app01.corp.contoso.local `
  -PrincipalsAllowedToRetrieveManagedPassword "APP01$"

# On APP01
Install-ADServiceAccount gmsa-app01
Test-ADServiceAccount gmsa-app01
```

Set the Windows service to run as `CORP\gmsa-app01$` with a blank password. AD changes the password every 30 days by itself.

## Check it worked

1. `id-shared-reader` shows on the VM's **Identity > User assigned** tab and has **Storage Blob Data Reader** on the storage account.
2. The GitHub workflow run shows `az storage account list` output with no secrets in the repo.
3. **Entra ID > Monitoring & health > Sign-in logs > Service principal sign-ins** (and **Managed identity sign-ins**) show the sign-ins.

## Clean up

Delete `rg-sc300-wid`, the `sc300-automation` app registration, the certificate, and the gMSA (`Remove-ADServiceAccount`).

## Gotchas

- Managed identities only work for code running **on Azure resources** (or Azure Arc machines). They can't be used from your laptop.
- Client **secrets** expire and leak; many tenants block them with app management policies. Prefer federation or certificates.
- A federated credential's subject must match exactly (repo, branch or environment). A different branch gets `AADSTS70021`.

## Sources

- [Manage user-assigned managed identities](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/manage-user-assigned-managed-identities-azure-portal)
- [Configure a user-assigned managed identity to trust an external identity provider](https://learn.microsoft.com/entra/workload-id/workload-identity-federation-create-trust-user-assigned-managed-identity)
- [Workload identity federation](https://learn.microsoft.com/entra/workload-id/workload-identity-federation)
- [Group Managed Service Accounts overview](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/group-managed-service-accounts-overview)
