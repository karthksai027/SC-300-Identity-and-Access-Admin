# Lab 40 - Sign-in, audit and provisioning logs, diagnostic settings and workbooks

**Time:** about 30 minutes · **Licence:** Entra ID Free for audit logs; P1/P2 for sign-in logs export and workbooks; an Azure subscription for Log Analytics/storage/Event Hubs · **Role:** Reports Reader to view; Security Administrator to configure diagnostic settings

## Scenario

The security team wants Entra logs kept for a year, streamed to their SIEM, and some ready-made dashboards. Learn to read the logs in the portal first, then send them out.

## Why this lab exists

[Lab 27](Lab-27-Sentinel-KQL-for-Entra-Logs.md) sends logs to Sentinel. The exam also asks you to review **sign-in, audit and provisioning logs in the admin center**, configure **diagnostic settings** with Log Analytics, **storage accounts and Event Hubs**, and use **workbooks**.

## Exercise 1 - Read the sign-in logs

1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) and go to **Entra ID > Monitoring & health > Sign-in logs**.
2. Look at the tabs: **User sign-ins (interactive)**, **User sign-ins (non-interactive)**, **Service principal sign-ins**, **Managed identity sign-ins**.
3. Add filters: **User**, **Status = Failure**, **Application**, **Conditional Access = Failure**. Use **Columns** to add **IP address** and **Client app**.
4. Open one sign-in and look at **Basic info** (error code), **Location**, **Device info**, **Authentication Details** (which method, MFA result), **Conditional Access** (which policies applied, and why) and **Report-only**.
5. **Download** as CSV or JSON for a quick export.

Retention in the portal is limited (about 7 days with Free, 30 days with P1/P2). Export for anything longer.

## Exercise 2 - Audit and provisioning logs

1. **Audit logs:** filter **Service = Core Directory**, **Category = RoleManagement**, and find the role assignments you made in earlier labs. Each entry shows **Initiated by**, **Target**, and **Modified properties** (old and new value).
2. **Provisioning logs:** after [Lab 38](Lab-38-Cross-Tenant-Sync-and-SAML-Federation.md) or an app with provisioning, filter by **Status = Failure** and read the **Steps** tab (import, match, action, export) for each user.
3. **Usage & insights** shows app sign-in activity and **authentication methods** registration and usage.

## Exercise 3 - Diagnostic settings

1. Create in Azure (same subscription): a **Log Analytics workspace** `law-entra`, a **storage account**, and an **Event Hubs namespace** with an event hub `entra-logs`.
2. In Entra go to **Entra ID > Monitoring & health > Diagnostic settings > Add diagnostic setting**.
3. **Name:** `entra-to-all`. Tick log categories: **AuditLogs**, **SignInLogs**, **NonInteractiveUserSignInLogs**, **ServicePrincipalSignInLogs**, **ManagedIdentitySignInLogs**, **ProvisioningLogs**, **RiskyUsers**, **UserRiskEvents** (more if you need them).
4. Destinations:

   | Destination | Use |
   |---|---|
   | **Send to Log Analytics workspace** `law-entra` | KQL queries, workbooks, alerts, Sentinel |
   | **Archive to a storage account** | Cheap long-term retention (compliance) |
   | **Stream to an event hub** `entra-logs` | Third-party SIEM (Splunk, QRadar etc.) |
   | **Send to partner solution** | Azure Native ISV services from the Marketplace |

5. **Save**. Data usually starts flowing within minutes, but can take **up to three days** to appear in a destination.

## Exercise 4 - Query with KQL in Log Analytics

Open the workspace > **Logs**:

```kusto
// Sign-ins blocked by Conditional Access in the last day
SigninLogs
| where TimeGenerated > ago(1d) and ConditionalAccessStatus == "failure"
| project TimeGenerated, UserPrincipalName, AppDisplayName, IPAddress, ResultType
```

```kusto
// Which MFA methods people actually use
SigninLogs
| where TimeGenerated > ago(7d)
| mv-expand d = todynamic(AuthenticationDetails)
| summarize count() by tostring(d.authenticationMethod)
```

```kusto
// Provisioning failures
AADProvisioningLogs
| where TimeGenerated > ago(7d) and ResultType == "Failure"
| project TimeGenerated, SourceIdentity, TargetIdentity, ResultDescription
```

Select **New alert rule** from a query to get an email when, for example, a break-glass account signs in.

## Exercise 5 - Workbooks

1. Go to **Entra ID > Monitoring & health > Workbooks**.
2. Open **Sign-ins using legacy authentication**, **Conditional Access insights and reporting**, **Authentication prompts analysis**, and **Sensitive operations report**. Pick `law-entra` as the workspace.
3. In **Conditional Access insights and reporting**, select a Report-only policy and see how many sign-ins it would have blocked.
4. Optional: **New** workbook, add a KQL query from Exercise 4 and a chart, and **Save**.

## Check it worked

1. `SigninLogs | take 10` in the `law-entra` workspace returns rows.
2. The storage account has an `insights-logs-signinlogs` container, and the event hub shows incoming messages.
3. The **Conditional Access insights and reporting** workbook shows data for your policies.

## Clean up

Delete the diagnostic setting and the Azure resources (or keep Log Analytics for Lab 27/32).

## Gotchas

- You can create several diagnostic settings to send logs to different places. Custom security attribute audit logs need a separate setting made by an **Attribute Log Administrator**.
- Sign-in log export needs **P1/P2**. Audit log export works on Free.
- Log Analytics and Event Hubs cost money by volume; non-interactive sign-ins are noisy.

## Sources

- [Sign-in logs](https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-ins)
- [Configure diagnostic settings](https://learn.microsoft.com/entra/identity/monitoring-health/howto-configure-diagnostic-settings)
- [Microsoft Entra workbooks](https://learn.microsoft.com/entra/identity/monitoring-health/overview-workbooks)
- [Provisioning logs](https://learn.microsoft.com/entra/identity/monitoring-health/concept-provisioning-logs)
