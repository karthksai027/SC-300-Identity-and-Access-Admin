# SC-300 Identity and Access Administrator labs

My own lab guides for **SC-300: Microsoft Identity and Access Administrator**, rewritten for the Microsoft Entra admin center as it looks at the end of 2026.

I passed SC-300 using Microsoft's official labs ([MicrosoftLearning/SC-300-Identity-and-Access-Administrator](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator)). A lot of the click-paths in them no longer match the portal: menus have moved, some policies have moved into Conditional Access, and some features now need a different licence. Labs 00-28 follow the same numbers and scenarios as Microsoft's labs, with the steps rewritten and checked against the current Microsoft Learn docs. Labs 29-45 are extra labs covering exam skills (as of 28 October 2026) that the course labs don't.

Each lab has the same layout:

- A header line with the **time**, **licence** and least-privileged **role**
- **Scenario**: what you're trying to achieve
- **Why this lab exists** (Labs 29-45): which exam skills the lab covers that the course labs leave out
- **Before you start** (when there are prerequisites), then the **exercises**
- **Check it worked** and **Clean up**
- **Gotchas** worth knowing before you start
- **Sources**: the Microsoft Learn pages the steps were checked against

Menu names and settings are written exactly as they appear in the portal (US spelling); everything else uses UK spelling.

## Labs

The **Exam area** column uses the four sections of the SC-300 skills outline: user identities, authentication and access, workload identities, and identity governance.

| Lab | Exam area | Topic | Licence | Time |
|---|---|---|---|---|
| [00](labs/Lab-00-Lab-Tenant-Setup.md) | Setup | Lab tenant setup | Trials | 20 min |
| [01](labs/Lab-01-Manage-Users-and-Roles.md) | User identities | Users and admin roles | Free | 30 min |
| [02](labs/Lab-02-Tenant-Properties.md) | User identities | Tenant properties, domains, privacy info | Free | 15 min |
| [03](labs/Lab-03-Groups-and-Group-Licensing.md) | User identities | Groups, group-based licensing, licence reports | Entra ID P1 | 35 min |
| [04](labs/Lab-04-External-Collaboration-Settings.md) | User identities | External collaboration settings | Free | 10 min |
| [05](labs/Lab-05-Invite-Guest-Users.md) | User identities | Invite guest users | Free | 20 min |
| [06](labs/Lab-06-Google-Federation.md) | User identities | Google as an identity provider | Free | 30 min |
| [07](labs/Lab-07-Hybrid-Identity-Cloud-Sync.md) | User identities | Hybrid identity with Cloud Sync (optional) | Free | 60 min |
| [08](labs/Lab-08-Enable-MFA.md) | Authentication and access | Require MFA | Entra ID P1 | 15 min |
| [09](labs/Lab-09-Self-Service-Password-Reset.md) | Authentication and access | Self-service password reset | Entra ID P1 | 15 min |
| [10](labs/Lab-10-Entra-Sign-in-for-Azure-VMs.md) | Authentication and access | Entra sign-in for Azure VMs | Azure | 40 min |
| [11](labs/Lab-11-PIM-for-Azure-Resources.md) | Identity governance | PIM for Azure resource roles | Entra ID P2 + Azure | 15 min |
| [12](labs/Lab-12-Smart-Lockout.md) | Authentication and access | Smart lockout, banned passwords, on-premises password protection | Entra ID P1 | 10 min (+30 optional) |
| [13](labs/Lab-13-Conditional-Access.md) | Authentication and access | Conditional Access, What If, sign-in frequency | Entra ID P1 | 20 min |
| [14](labs/Lab-14-Risk-Based-Conditional-Access.md) | Authentication and access | User risk and sign-in risk policies | Entra ID P2 | 10 min |
| [15](labs/Lab-15-MFA-Registration-Policy.md) | Authentication and access | MFA registration policy | Entra ID P2 | 10 min |
| [16](labs/Lab-16-Managed-Identity-and-Key-Vault.md) | Workload identities | Managed identity and Key Vault | Azure | 30 min |
| [17](labs/Lab-17-Defender-for-Cloud-Apps-Discovery.md) | Workload identities | Defender for Cloud Apps discovery | Defender for Cloud Apps | 15 min |
| [18](labs/Lab-18-Conditional-Access-App-Control.md) | Workload identities | Conditional Access App Control, session and access policies | P1 + Defender for Cloud Apps | 35 min |
| [19](labs/Lab-19-Register-an-Application.md) | Workload identities | Register an app, custom role | Free (P1 for custom roles) | 30 min |
| [20](labs/Lab-20-Enterprise-App-Assignment.md) | Workload identities | Gallery app and user assignment | Free | 10 min |
| [21](labs/Lab-21-Admin-Consent.md) | Workload identities | Tenant-wide admin consent | Free | 15 min |
| [22](labs/Lab-22-Entitlement-Management-Catalog.md) | Identity governance | Entitlement management catalog | P2 / ID Governance | 20 min |
| [23](labs/Lab-23-Terms-of-Use.md) | Identity governance | Terms of use | Entra ID P1 | 25 min |
| [24](labs/Lab-24-External-User-Lifecycle.md) | Identity governance | External user lifecycle | P2 / ID Governance | 10 min |
| [25](labs/Lab-25-Access-Reviews.md) | Identity governance | Access reviews: create, monitor, apply results | ID Governance / Entra Suite | 20 min |
| [26](labs/Lab-26-PIM-for-Entra-Roles.md) | Identity governance | PIM for Microsoft Entra roles | Entra ID P2 | 30 min |
| [27](labs/Lab-27-Sentinel-KQL-for-Entra-Logs.md) | Identity governance | Sentinel KQL for Entra logs (optional) | Azure + P1 | 30 min |
| [28](labs/Lab-28-Identity-Secure-Score.md) | Identity governance | Identity Secure Score | Free | 15 min |
| [29](labs/Lab-29-Global-Secure-Access.md) | Authentication and access | Global Secure Access: Microsoft traffic, Private Access, Internet Access | P1 + Private/Internet Access or Entra Suite | 60 min |
| [30](labs/Lab-30-Authentication-Methods.md) | Authentication and access | Authentication methods: TAP, passkeys, CBA, registration campaign, revoke sessions | Free (P1 for CA) | 45 min |
| [31](labs/Lab-31-Advanced-Conditional-Access.md) | Authentication and access | Advanced Conditional Access: templates, devices, auth context, protected actions, CAE | Entra ID P1 | 45 min |
| [32](labs/Lab-32-Investigate-Identity-Risk.md) | Authentication and access | Investigate risky users, sign-ins and workload identities | Entra ID P2 | 30 min |
| [33](labs/Lab-33-Admin-Units-Attributes-Branding.md) | User identities | Administrative units, custom security attributes, branding, effective permissions | Entra ID P1 | 40 min |
| [34](labs/Lab-34-PIM-for-Groups-and-Audit.md) | Identity governance | PIM for Groups, PIM audit history and alerts | P2 / ID Governance | 30 min |
| [35](labs/Lab-35-Access-Packages-and-Connected-Orgs.md) | Identity governance | Access packages, requests, connected organizations | P2 / ID Governance | 40 min |
| [36](labs/Lab-36-SAML-SSO-App-Roles-Collections.md) | Workload identities | SAML SSO, app roles, permission classifications, My Apps collections | Free (P1 for collections) | 40 min |
| [37](labs/Lab-37-Application-Proxy.md) | Workload identities | Application Proxy | Entra ID P1 | 40 min |
| [38](labs/Lab-38-Cross-Tenant-Sync-and-SAML-Federation.md) | User identities | Cross-tenant sync and SAML/WS-Fed federation | P1 in both tenants | 45 min |
| [39](labs/Lab-39-Hybrid-PTA-SSO-Staged-Rollout.md) | User identities | PTA, seamless SSO, staged rollout from AD FS, Connect Health (optional) | Free (P1 for Connect Health) | 60 min |
| [40](labs/Lab-40-Monitoring-Logs-and-Workbooks.md) | Identity governance | Logs, diagnostic settings, KQL and workbooks | P1 + Azure | 30 min |
| [41](labs/Lab-41-Defender-for-Cloud-Apps-Advanced.md) | Workload identities | Defender for Cloud Apps: app connectors, OAuth app policies, app-enforced restrictions | Defender for Cloud Apps | 30 min |
| [42](labs/Lab-42-Devices-and-Windows-Hello-for-Business.md) | User identities | Devices, Windows Hello for Business, Entra Kerberos | Free + Intune | 45 min |
| [43](labs/Lab-43-User-and-Group-Settings.md) | User identities | User settings, group creation, expiration and naming policy | Free (P1 for group policies) | 25 min |
| [44](labs/Lab-44-Choosing-Workload-Identities.md) | Workload identities | Choosing workload identities: user-assigned MI, federation, certificates, gMSA | Azure | 40 min |
| [45](labs/Lab-45-SaaS-Provisioning-and-Admin-Consent-Workflow.md) | Workload identities | SaaS user provisioning and the admin consent workflow | Entra ID P1 | 35 min |

## How these were checked

Labs 00-28 have been run click by click in a lab tenant and passed (December 2026). For all labs, the following was also checked:

- Every menu path and setting name was compared with the current Microsoft Learn page listed under **Sources**.
- All Microsoft Learn links open (no 404s or redirects).
- PowerShell snippets parse in PowerShell 7, and every cmdlet and parameter used appears in its Microsoft Learn reference page.
- KQL queries parse with the Kusto language library, and every column used exists in the SigninLogs, AuditLogs and AADProvisioningLogs schemas.
- The YAML and bash snippets parse.

## Lab tenant

Start with [Lab 00](labs/Lab-00-Lab-Tenant-Setup.md). The labs assume a Microsoft 365 developer or trial tenant with the usual demo users (Alex Wilber, Allan Deyoung, Debra Berger, Miriam Graham and so on), plus an Entra ID P2 or Microsoft 365 E5 trial. Some labs need more than a trial tenant: an Azure subscription (10, 11, 16, 27, 40, 44), Windows servers or a domain controller (07, 12 optional part, 29, 37, 39, 42), a second tenant (38) or Intune (31, 42). **Don't run these in a production tenant.** Several steps target "All users".

- Keep an **emergency access (break-glass) account** and exclude it from every policy you create.
- Use an **InPrivate / Incognito** window for every test sign-in, so you're not testing with your admin session.
- Portal labels move around. If a menu item isn't where a step says, use the search box at the top of the admin center.

## Credit and licence

Labs 00-28 follow the numbering and scenarios of Microsoft's SC-300 course labs, which are published under the MIT licence (copyright Microsoft / Sidney Andrews). The text in this repo is my own and is also MIT licensed. Not affiliated with or endorsed by Microsoft.
