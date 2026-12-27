# SaaS and OAuth Abuse

> Use this when an attacker holds a malicious OAuth grant, a stolen API token, or a rogue app in a SaaS platform (Microsoft 365, Google Workspace, Slack, GitHub, Salesforce and friends), or when a third-party SaaS vendor itself was breached (also see [supply chain and third party](supply-chain-third-party.md)).

The phases loop. OAuth persistence survives password resets, so scope again after every revocation. Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0).

## Signs you have this

- A user consented to an unfamiliar app, often named like "Security Update" or "Document Viewer", requesting `Mail.Read`, `Files.Read.All`, `offline_access` or similar.
- Consent grants appearing right after a phish with a "sign in with Microsoft/Google" button (consent phishing, MITRE [T1528](https://attack.mitre.org/techniques/T1528/); see [phishing](phishing.md)).
- Mail access or file downloads from an app with no business owner.
- New credentials on an app registration, or admin consent granted to a multi-tenant app.
- Audit events for an app reading many mailboxes in a short time.
- A vendor tells you their environment was breached and your tenant's tokens or data were in scope.
- Slack, GitHub or Salesforce integrations making API calls from unfamiliar IPs, or personal access tokens used from outside your range.

## First 60 minutes

1. Identify the app: name, app ID, publisher, tenant, who consented, and when.
2. Do not delete the app yet. Record its permissions, redirect URIs, credentials and owners.
3. Pull audit and sign-in logs for the app's service principal (non-interactive sign-ins matter here).
4. List every user and tenant-wide grant for that app.
5. Decide urgency: is it reading mail or files now? If so, disable first, investigate second.
6. Check the consenting user's account for takeover ([account takeover playbook](account-takeover.md)).
7. Hunt for the same app ID, publisher or redirect URI across other tenants and users.
8. For a vendor breach: ask the vendor for IOCs and log windows, and rotate the tokens and keys you gave them.
9. Preserve evidence of what the app accessed (mail audit, file audit).
10. Brief the application owner, and plan a communication to users to avoid more consents.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Entra audit logs | Consent to application, app role assignments, credential adds | Portal, Graph, `AuditLogs` | 7 days Free, 30 days P1/P2. Stream out. |
| Entra non-interactive and service principal sign-in logs | App token use, IPs | Portal, `AADNonInteractiveUserSignInLogs` | Same. |
| Unified audit log (M365) | Mail and file access by the app | `Search-UnifiedAuditLog` or Purview | Default 180 days. |
| Defender `CloudAppEvents` | Actions by the app in M365 and connected apps | Advanced hunting | Typically 30 days. |
| Current grants | Delegated and application permissions | `Get-MgServicePrincipal`, `Get-MgOauth2PermissionGrant`, `Get-MgApplication` | Current state only. Export before change. |
| Google Workspace | OAuth token audit, admin audit, Gmail log events | Admin console, Reports API | Edition dependent. |
| Slack, GitHub, other SaaS | Audit logs of app installs and token use | Vendor audit log and API | GitHub org audit log shows the last 180 days. Plans differ elsewhere. |

**On Microsoft 365?** [Compass Respond](https://compass.trifident.com/respond) (early access) collects OAuth grants and service principal credentials, matches grants against a list of known-abused apps, and proposes removal for a person to approve. See [cost, access and limits](account-takeover.md#microsoft-365-shortcut-compass-respond). *Disclosure: this guide's author develops and maintains Compass, and uses Respond on Microsoft 365 incidents.*

## Scope

- Which users consented, and which permissions? Delegated permissions reach only what the user can. Application permissions reach the whole tenant.
- What did the app do between consent and now?
- Did it add its own credentials, or create other apps?
- Did the attacker use mail access to find secrets or run [BEC](business-email-compromise.md)?
- Which other tenants or integrations share the same publisher or keys?

```powershell
# Microsoft Graph PowerShell: look at the app and its grants
Connect-MgGraph -Scopes "Application.Read.All","DelegatedPermissionGrant.Read.All"
$sp = Get-MgServicePrincipal -Filter "appId eq '00000000-0000-0000-0000-000000000000'"
Get-MgOauth2PermissionGrant -Filter "clientId eq '$($sp.Id)'" | Format-List ClientId, ConsentType, PrincipalId, Scope
```

```kusto
// Entra audit: consent events in the last 30 days
AuditLogs
| where TimeGenerated > ago(30d)
| where OperationName has "Consent to application"
| project TimeGenerated, InitiatedBy, TargetResources, Result
```

Confirm `OperationName` strings and filter syntax against a sample in your tenant.

## Contain

- Disable the service principal first. This stops new token use and keeps config for investigation.
- Revoke the delegated grants and app role assignments. Microsoft documents revocation with Microsoft Graph and PowerShell in [Manage application permissions](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/manage-application-permissions).
- Revoke the affected users' sessions (`Revoke-MgUserSignInSession -UserId user@contoso.com`). Refresh tokens issued to the app are part of what this invalidates.
- Google Workspace: revoke the app's access in the admin console. Suspending a user also resets their OAuth tokens.
- Third-party tokens (GitHub PATs, Slack tokens, API keys): revoke at the platform, then reissue to legitimate systems. See [leaked secrets and CI/CD](leaked-secrets-and-cicd.md).
- Restrict future consent: require admin approval for new apps.

> **Warning:** Deleting the app erases its sign-in and config trail for your tenant. Disable and export first.

> **Warning:** Revoking a business-critical integration breaks workflows. Check ownership, but do not delay for a malicious app.

> **Warning:** Disabling the app tells the attacker you know. If they have other paths, expect them to use them.

## Eradicate

- Delete the malicious app and any apps or credentials it created, after export.
- Remove forwarding rules, extra OAuth grants and other persistence on affected users. If the attacker added credentials to Entra apps or service principals, see [Entra compromise](active-directory-entra-compromise.md) and [Azure](azure.md).
- Rotate secrets the app could read from mailboxes, files, wikis and chat.
- Block the app ID and publisher tenant where your platform allows it.
- For vendor breaches: rotate every credential, token and key shared with that vendor, not only the ones they list.

## Recover

- Turn on admin consent workflow and restrict user consent to verified publishers and low-risk permissions.
- Inventory every app with application permissions and assign owners. Remove unused apps.
- Validate: the app has zero grants, no sign-ins from the app for 14 days, affected users have no unexpected rules or MFA changes, and the app inventory is signed off by owners.
- Monitor: alerts on new consent grants with high-risk scopes, new credentials on apps, and apps reading many mailboxes.

## Notify

- Internal: security, IT, app owners, legal.
- The vendor or platform (Microsoft, Google, Slack, GitHub) to report a malicious app.
- Data owners whose mail or files the app reached. Breach obligations depend on what was read. Confirm deadlines with counsel.

## Common mistakes

- Resetting a password and thinking the consent died. It did not.
- Looking only at interactive sign-ins. Apps use non-interactive tokens.
- Deleting the app before capturing its permissions and audit trail.
- Ignoring delegated versus application permission scope.
- Treating a SaaS vendor breach as "their problem" and not rotating your secrets.

## References

- Microsoft, [Compromised and malicious applications playbook](https://learn.microsoft.com/en-us/security/operations/incident-response-playbook-compromised-malicious-app)
- Microsoft, [Manage application permissions](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/manage-application-permissions)
- Microsoft Graph PowerShell, [Get-MgServicePrincipal](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.applications/get-mgserviceprincipal), [Get-MgOauth2PermissionGrant](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.identity.signins/get-mgoauth2permissiongrant)
- Google, [Identify and secure compromised accounts](https://knowledge.workspace.google.com/admin/support/troubleshooting/identify-and-secure-compromised-accounts)
- GitHub, [Reviewing the audit log for your organization](https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization)
- MITRE ATT&CK, [T1528 Steal Application Access Token](https://attack.mitre.org/techniques/T1528/), [T1098.003 Additional Cloud Roles](https://attack.mitre.org/techniques/T1098/003/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
