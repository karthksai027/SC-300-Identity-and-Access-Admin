# Lab 10 - Sign in to Azure VMs with Microsoft Entra ID

**Time:** about 40 minutes · **Licence:** Azure subscription; Entra ID Free · **Role:** Owner, or Virtual Machine Data Access Administrator, on the resource group

## Scenario

Stop sharing local admin passwords for VMs. Let staff RDP into a Windows VM (and SSH into a Linux VM) with their own Entra account, controlled by Azure roles and Conditional Access.

## Before you start

- An Azure subscription in the lab tenant.
- A test user (for example **Alex Wilber**) who will sign in to the VM.
- A Windows 10/11 PC with an up-to-date Remote Desktop client.

## Exercise 1 - Create a Windows VM with Entra login

1. Sign in to the **Azure portal** (`https://portal.azure.com`) and select **Create a resource > Virtual machine**.
2. On **Basics**:

   | Setting | Value |
   |---|---|
   | Resource group | `rg-sc300-vmlogin` (new) |
   | Name | `vmEntraLogin` |
   | Image | Windows 11 Enterprise 24H2 or later, or Windows Server 2022/2025 Datacenter (Desktop Experience) |
   | Size | Any 2-vCPU size, for example Standard D2s_v5 |
   | Admin username / password | your own (keep it for break-glass access) |
   | Inbound ports | RDP (3389). Lab only; use Bastion or JIT in real life. |

3. On **Management**, tick **Login with Microsoft Entra ID**. **System assigned managed identity** turns on automatically.
4. Select **Review + create**, then **Create**.

## Exercise 2 - Give Alex access

1. Open the VM and select **Access control (IAM) > Add > Add role assignment**.
2. Choose **Virtual Machine Administrator Login** (admin rights) or **Virtual Machine User Login** (standard user). Use Administrator for the lab.
3. Under **Members**, select **Alex Wilber**, then **Review + assign**.

Owner or Contributor on the VM isn't enough on its own to sign in. One of these two login roles is required.

## Exercise 3 - Connect with RDP

1. On the VM's **Overview**, note its **Computer name** (`vmEntraLogin`) and **Public IP address**.
2. Entra authentication needs the **hostname**, not the IP. On your PC, add a line to `C:\Windows\System32\drivers\etc\hosts` (as admin):

   ```text
   <public IP>   vmEntraLogin
   ```

3. Open **Remote Desktop Connection** (`mstsc`), select **Show Options**.
4. On **General**, enter `vmEntraLogin` as the computer.
5. On **Advanced**, tick **Use a web account to sign in to the remote computer**.
6. Select **Connect**, and sign in as `AlexW@<tenant>.onmicrosoft.com` in the web prompt, with MFA if asked.
7. Allow the connection when asked. You land on Alex's desktop.

## Exercise 4 (optional) - Linux VM

1. Create an **Ubuntu Server** VM, and on **Management** tick **Login with Microsoft Entra ID**.
2. Give Alex **Virtual Machine Administrator Login** on it.
3. From Azure Cloud Shell (or a PC with Azure CLI and the `ssh` extension):

   ```bash
   az login
   az ssh vm --resource-group rg-sc300-vmlogin --name "<linux VM name>"
   ```

You're signed in as your Entra user without any SSH keys to manage.

## Check it worked

1. On the VM, open PowerShell and run `dsregcmd /status`. **AzureAdJoined** should be **YES**.
2. Sign out, and try the same with another user who doesn't have a login role. They're refused.
3. Linux (optional): `az ssh vm` opens a shell as your Entra user, and `whoami` shows your UPN.

## Clean up

Delete the resource group `rg-sc300-vmlogin` to remove everything, and remove the line you added to the hosts file.

## Gotchas

- **Using the IP address** with the web account method fails. Use the hostname, which must match the VM's computer name.
- For a VM-specific **Conditional Access** policy, target the app **Microsoft Azure Windows Virtual Machine Sign-in** (shown in some tenants as **Azure Windows VM Sign-in**). Policies on **Microsoft Remote Desktop** can also apply.
- **Supported VM images** are Windows 11 24H2 or later and Windows Server 2022/2025 with Desktop Experience. Older images fail to install the login extension.
- The **web account** method works from any Windows PC; your own PC doesn't need to be joined to anything. The older method (`AzureAD\user@domain`, which in the original lab needed NLA off) only works from a PC that's Entra registered, joined or hybrid joined to the **same** tenant.

## Sources

- [Sign in to a Windows VM in Azure by using Microsoft Entra ID](https://learn.microsoft.com/entra/identity/devices/howto-vm-sign-in-azure-ad-windows)
- [Sign in to a Linux VM in Azure by using Microsoft Entra ID and OpenSSH](https://learn.microsoft.com/entra/identity/devices/howto-vm-sign-in-azure-ad-linux)
