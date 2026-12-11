# Lab 27 (optional) - Query Entra sign-in and audit logs in Microsoft Sentinel

**Time:** about 30 minutes · **Licence:** Azure subscription (Sentinel has a free trial); Entra ID P1/P2 for sign-in logs · **Role:** Owner on the resource group; Security Administrator in Entra

## Scenario

Send Microsoft Entra sign-in and audit logs to Microsoft Sentinel and hunt in them with KQL.

## Before you start

- Sign-in logs need **Entra ID P1 or P2**. Audit logs work with any licence.
- Sentinel ingestion is billed after the free trial. Delete the workspace when you're done.

## Exercise 1 - Create the workspace and add Sentinel

1. Sign in to the **Azure portal** (`https://portal.azure.com`) and search for **Microsoft Sentinel**.
2. Select **Create**, then **Create a new workspace**: resource group `rg-sc300-sentinel`, name `law-sc300`, a nearby region. **Review + Create**, then **Create**.
3. Back in **Microsoft Sentinel > Create**, select `law-sc300` and **Add**. Accept the free trial if offered.
4. Open the **Microsoft Defender portal** (`https://security.microsoft.com`). If the workspace isn't connected yet, follow the prompt to connect it (or **System > Settings > Microsoft Sentinel**).

## Exercise 2 - Connect Microsoft Entra ID

1. In the Defender portal, go to **Microsoft Sentinel > Content management > Content hub**.
2. Search for **Microsoft Entra ID**, select the solution and **Install**.
3. Go to **Microsoft Sentinel > Configuration > Data connectors**, select **Microsoft Entra ID**, then **Open connector page**.
4. Under **Configuration**, tick **Sign-In Logs** and **Audit Logs** (add **Non-Interactive User Sign-In Logs** if you like) and select **Apply Changes**.

This creates a diagnostic setting in Entra (**Entra ID > Monitoring & health > Diagnostic settings**) that streams the logs to your workspace. You need Security Administrator (or Global Administrator) in Entra for this step.

Sign in and out a few times with test users and wait 10-20 minutes for data.

## Exercise 3 - Hunt with KQL

In the Defender portal go to **Investigation & response > Hunting > Advanced hunting** (or open **Logs** on the workspace in Azure) and run:

```kusto
// Recent sign-ins with result and location
SigninLogs
| where TimeGenerated > ago(1d)
| project TimeGenerated, UserPrincipalName, AppDisplayName, ResultType, IPAddress, Location
| order by TimeGenerated desc
```

```kusto
// Failed sign-ins per user (password spray signal)
SigninLogs
| where TimeGenerated > ago(7d) and ResultType != "0"
| summarize Failures = count(), Apps = make_set(AppDisplayName) by UserPrincipalName
| order by Failures desc
```

```kusto
// Who changed directory roles
AuditLogs
| where TimeGenerated > ago(7d)
| where OperationName has "member to role"
| extend Actor = tostring(InitiatedBy.user.userPrincipalName),
         Target = tostring(TargetResources[0].userPrincipalName)
| project TimeGenerated, OperationName, Actor, Target
```

```kusto
// Sign-ins by your break-glass account (should be rare)
SigninLogs
| where UserPrincipalName startswith "breakglass"
| project TimeGenerated, IPAddress, ResultType, AppDisplayName
```

## Check it worked

The first query returns rows for the test sign-ins you did. If it returns nothing, check the connector shows **Connected** and that the diagnostic setting exists in Entra.

## Clean up

Delete the resource group `rg-sc300-sentinel`, and remove the diagnostic setting under **Entra ID > Monitoring & health > Diagnostic settings**.

## Gotchas

- `ResultType` `0` means success. Anything else is an error code you can look up (for example `50126` = wrong password, `50053` = locked).
- Data ingestion can take a while the first time. Don't troubleshoot until at least 20 minutes have passed.
- Risky-user and service-principal risk tables need extra licences (P2, Workload ID Premium).

## Sources

- [Send Microsoft Entra ID data to Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/connect-azure-active-directory)
- [Microsoft Sentinel in the Microsoft Defender portal](https://learn.microsoft.com/azure/sentinel/microsoft-sentinel-defender-portal)
