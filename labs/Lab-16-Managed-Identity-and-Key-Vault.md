# Lab 16 - Read a Key Vault secret with a VM's managed identity

**Time:** about 30 minutes · **Licence:** Azure subscription · **Role:** Owner on the resource group (to create resources and assign roles)

## Scenario

An app on a VM needs a password stored in Azure Key Vault. Instead of putting credentials on the VM, give the VM a **managed identity** and let it fetch a token by itself.

## Exercise 1 - Create the Key Vault

1. Sign in to the **Azure portal** (`https://portal.azure.com`) and select **Create a resource > Key Vault > Create**.
2. **Resource group:** `rg-sc300-keyvault` (new). **Key vault name:** something unique, for example `kv-sc300-<initials><digits>`.
3. On **Access configuration**, leave **Azure role-based access control (recommended)** selected.
4. Select **Review + create**, then **Create**.
5. Open the vault, select **Access control (IAM) > Add role assignment**, choose **Key Vault Secrets Officer**, add **yourself**, and assign. Without this you can't create secrets.

## Exercise 2 - Create a VM with a managed identity

1. Select **Create a resource > Virtual machine**, use the same resource group, name it `vmKeyVault`, and pick a Windows 11 or Windows Server image.
2. On **Management**, tick **Enable system assigned managed identity**.
3. Create the VM.

If the VM already exists, turn the identity on under the VM's **Security > Identity > System assigned > On**.

## Exercise 3 - Add a secret

1. In the Key Vault, select **Objects > Secrets > Generate/Import**.
2. **Name:** `sc300-demo`, **Secret value:** anything, for example `My Secret`. Select **Create**.

## Exercise 4 - Let the VM read secrets

1. In the Key Vault, select **Access control (IAM) > Add > Add role assignment**.
2. Choose **Key Vault Secrets User** and select **Next**.
3. **Assign access to:** **Managed identity**. Select **Select members**, choose **Virtual machine**, then **vmKeyVault**.
4. Select **Review + assign**.

**Key Vault Reader** isn't enough. It shows that secrets exist but not their values.

## Exercise 5 - Read the secret from the VM

RDP to `vmKeyVault` and run in PowerShell:

```powershell
# 1. Get a token for Key Vault from the VM's local metadata endpoint
$tokenResponse = Invoke-RestMethod -Headers @{ Metadata = "true" } -Method GET `
  -Uri "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fvault.azure.net"
$token = $tokenResponse.access_token

# 2. Use it to read the secret
$vault = "<your key vault name>"
Invoke-RestMethod -Method GET -Headers @{ Authorization = "Bearer $token" } `
  -Uri "https://$vault.vault.azure.net/secrets/sc300-demo?api-version=7.4"
```

The result includes `value` (`My Secret`), the secret's `id` and its `attributes`. No password or key was stored on the VM.

## Check it worked

Remove the **Key Vault Secrets User** assignment and run step 2 again. You get **403 Forbidden** (role changes can take a few minutes to take effect).

## Clean up

Delete the resource group `rg-sc300-keyvault`. Key Vault has **soft delete**, so the vault name stays reserved until it's purged (**Key vaults > Manage deleted vaults**).

## Gotchas

- `169.254.169.254` only answers **from inside** the VM. Running the script on your own PC won't work.
- A **user-assigned** managed identity works the same way, but add `&client_id=<identity client ID>` to the token URL when the VM has more than one identity.
- In real apps, use the Azure SDK (`DefaultAzureCredential`) instead of calling the endpoint by hand.

## Sources

- [Tutorial: Use a Windows VM to access Azure resources](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/tutorial-windows-managed-identities-vm-access)
- [How managed identities work with Azure VMs](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/how-managed-identities-work-vm)
- [Azure Key Vault RBAC guide](https://learn.microsoft.com/azure/key-vault/general/rbac-guide)
