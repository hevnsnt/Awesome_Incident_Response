# Account Takeover (including AiTM, token theft and MFA fatigue)

> Use this when someone other than the owner is using a user account: stolen password, stolen session token, adversary-in-the-middle (AiTM) phishing, or a victim who approved a flood of MFA prompts.

The phases loop. Scope, contain, eradicate, then go back to scope when the logs show something new. Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0).

## Signs you have this

- Sign-in from a new country, ASN, hosting provider or anonymizer, followed by normal-looking activity.
- A successful sign-in with MFA satisfied, but the user says they never approved anything. That is the classic AiTM or stolen-cookie pattern. The attacker replayed a session, so MFA never fired again.
- A burst of MFA prompts the user did not start, then one approval (MFA fatigue, MITRE [T1621](https://attack.mitre.org/techniques/T1621/)). In Entra sign-in logs, look for repeated MFA failures followed by a success. Relevant `ResultType` codes are 500121 (authentication failed during the strong authentication request) and 50074 (strong authentication required).
- New MFA method, new device registration, new inbox rule, new forwarding address, or new OAuth consent right after a sign-in you cannot explain.
- Identity provider alerts: Entra ID Protection "anomalous token", "token issuer anomaly", Defender XDR "stolen session cookie was used" or "possible AiTM phishing attempt".
- The user clicked a login page that looked right but sat on a lookalike domain (reverse proxy kit).

## First 60 minutes

Phases 2 and 3 run together here. Tokens are live while you read logs.

1. Open an incident ticket. Record who found it, the account, and the time you started.
2. Confirm it is not the user. Call them on a known number. Ask about travel, new phone, prompts they approved.
3. **Snapshot before you change anything.** Export the last 30 days of interactive and non-interactive sign-ins for the account, its audit events, and its mailbox rules (see Evidence).
4. Decide your tip-off risk. If you suspect an insider or a privileged account, loop in legal and HR before you act.
5. Revoke sessions and reset the password in that order of urgency: revoke refresh tokens, then reset credentials (see Contain). A password reset alone leaves a stolen session token alive.
6. Require re-registration of MFA with phishing-resistant methods. Remove any MFA method you did not see the user add.
7. Check the mailbox for rules, forwards and delegates. Remove malicious ones only after exporting them.
8. List OAuth grants and app registrations the account created or consented to. Malicious ones follow the [SaaS and OAuth abuse playbook](saas-oauth-abuse.md).
9. Hunt for the same source IPs and user agents across every other account.
10. Check what the account could reach: admin roles, finance apps, code repos, cloud consoles. If it touched any, open the matching playbook: [Entra compromise](active-directory-entra-compromise.md), [AWS](aws.md), [Azure](azure.md), [GCP](gcp.md), [leaked secrets and CI/CD](leaked-secrets-and-cicd.md).

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Entra sign-in logs (interactive and non-interactive) | IPs, user agent, device, CA result, token details | Portal export, Graph (`Get-MgAuditLogSignIn`), or Log Analytics `SigninLogs` and `AADNonInteractiveUserSignInLogs` | 7 days on Entra Free, 30 days on P1/P2. Stream to Log Analytics or a SIEM for more. |
| Entra audit logs | MFA method adds, device registrations, role and app changes | Portal, Graph, or `AuditLogs` | Same 7 or 30 days. |
| Microsoft Purview unified audit log | Mailbox, SharePoint, Teams activity | `Search-UnifiedAuditLog` in Exchange Online PowerShell, or the Purview portal | Default 180 days. |
| Mailbox config | Inbox rules, forwarding, delegates | `Get-InboxRule -Mailbox user@contoso.com`, `Get-Mailbox` (check `ForwardingSmtpAddress`) | Live config. Export before editing. |
| Defender XDR advanced hunting | Email, URL clicks, cloud app events | `EmailEvents`, `UrlClickEvents`, `CloudAppEvents` tables | Typically 30 days. Check your tenant. |
| Google Workspace | Login, token, admin audit | Admin console reports and Security investigation tool | Check your edition. |
| IdP and VPN logs (Okta, Duo, etc.) | MFA push history and denials | Vendor console or API | Vendor specific. |
| Endpoint of the victim | Phishing page in browser history, malware | EDR triage package | Volatile. Collect before reimage. |

### Microsoft 365 shortcut: Compass Respond

[Compass Respond](https://compass.trifident.com/respond) is the tool the author of this guide uses when responding to Microsoft 365 incidents. Bill develops and maintains Compass, and co-founded Trifident, the company that sells it, so weigh the recommendation accordingly.

It does much of this playbook for a Microsoft 365 tenant. It collects sign-ins, audit logs, inbox rules, forwarding and OAuth grants, builds one timeline, checks for AiTM and device-code phishing, and proposes containment such as revoking sessions or disabling a rule. A person must approve every action.

- **Cost:** investigation and evidence collection are free. Containment actions and the incident report are paid, per incident.
- **Availability:** early access as of December 2026, and not yet open to new organizations. Request access before you need it. No access today? Use the manual steps on this page. Trifident also offers a managed response.
- **Not for:** GCC, GCC High or DoD tenants, or providers managing other companies' tenants.
- **Before you connect it:** it needs an admin to consent to an app with read and write access. Log the time and app name so nobody mistakes it for the attacker's.

## Scope

Questions:
- When was the first malicious sign-in? Work backward from the first suspicious event until you find clean history.
- Which tokens and sessions are valid right now?
- What did the attacker read, send, delete, or consent to?
- Which other accounts shared the source IP, phishing URL, or user agent?
- How did they get in: phish, password spray, reused password, infostealer, helpdesk reset?

Pivots (templates, adjust names to your tenant):

```kusto
// Sign-ins from the attacker IP across all users
union SigninLogs, AADNonInteractiveUserSignInLogs
| where TimeGenerated > ago(30d)
| where IPAddress == "203.0.113.50"
| summarize count(), make_set(AppDisplayName) by UserPrincipalName

// MFA prompt storms: many strong-auth failures followed by a success
SigninLogs
| where TimeGenerated > ago(7d)
| where ResultType in ("0","50074","500121")
| summarize fails=countif(ResultType in ("50074","500121")), ok=countif(ResultType=="0") by UserPrincipalName, bin(TimeGenerated, 1h)
| where fails >= 5 and ok >= 1
```

```kusto
// Who clicked the phishing URL (Defender XDR)
UrlClickEvents
| where Timestamp > ago(7d) and Url has "evil-login.example"
| project Timestamp, AccountUpn, Url, ActionType
```

Also pull the registered-MFA-method audit events for every account that touched the attacker IP.

## Contain

- Revoke sessions: `Revoke-MgUserSignInSession -UserId user@contoso.com` (Microsoft Graph PowerShell). It invalidates refresh tokens and browser session cookies by resetting `signInSessionsValidFromDateTime`. Already issued access tokens can work until they expire unless the app supports Continuous Access Evaluation, so expect a short tail.
- Reset the password after revoking, then revoke again. Otherwise the attacker, still holding a token, can sit through your reset.
- Disable the account only if the business can stand it. Disabling also stops the user from helping you.
- Google Workspace: suspending a user resets sign-in cookies and OAuth tokens. `users.signOut` in the Directory API signs out all sessions.
- Block the attacker IPs and the phishing domain at proxy, DNS and email gateway.

> **Warning:** Revocation, password resets and removing mailbox rules tip off the attacker. If you do not yet know which other accounts are compromised, finish a first scoping pass and collect logs before you act. If they are actively moving money, act now and accept the tip-off.

> **Warning:** Do not delete the phishing message, the rules or the attacker-registered MFA method before you export them. They are your evidence.

## Eradicate

- Remove attacker-registered MFA methods, devices and app passwords.
- Delete malicious inbox rules, forwards, delegates, and OAuth consents. Revoke refresh tokens again after.
- Re-image or run an EDR scan on the victim device if an infostealer or remote tool is suspected.
- Rotate any secrets the account could read (shared mailbox passwords, API keys in chat or wikis).
- Repeat Scope. New accounts will show up.

## Recover

- Re-enable with a new password and phishing-resistant MFA (FIDO2 or passkeys). Push approvals with number matching are a floor, not a goal.
- Add Conditional Access that requires compliant devices, and consider Token Protection where supported.
- Validate: no sign-ins from attacker IPs or user agents for 7 days, no new rules or consents, and the user confirms the next MFA prompt is theirs.
- Monitor: alerts on new MFA method registration, impossible travel, anomalous token, rule creation, and high MFA denial counts. Keep tight watch on that account for 30 days.

## Notify

- Internal: security lead, the user's manager, IT help desk (they are a target), legal.
- Customers, regulators and cyber insurer depend on what data the attacker saw. Confirm deadlines and obligations with counsel.
- If funds moved or a mailbox was used to defraud someone, go to the [Business Email Compromise playbook](business-email-compromise.md) now.
- If the account was a voice or video impersonation target, see [deepfake and social engineering](deepfake-social-engineering.md).

## Common mistakes

- Resetting the password and calling it done. Session tokens survive a password reset.
- Not checking for a newly added MFA method. The attacker just keeps a door.
- Fixing the user and ignoring the [phishing](phishing.md) campaign that hit 40 others.
- Blaming the user. AiTM defeats push, SMS and TOTP. Fix the control.
- Letting the evidence expire. Sign-in logs are 30 days at best by default.

## References

- Microsoft, [Token theft playbook](https://learn.microsoft.com/en-us/security/zero-trust/security-operations-playbook-token-theft)
- Microsoft Graph, [user: revokeSignInSessions](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions)
- Microsoft, [Entra data retention](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention)
- Microsoft, [Protecting tokens in Entra ID](https://learn.microsoft.com/en-us/entra/identity/devices/protecting-tokens-microsoft-entra-id)
- Google, [Identify and secure compromised accounts](https://knowledge.workspace.google.com/admin/support/troubleshooting/identify-and-secure-compromised-accounts)
- MITRE ATT&CK: [T1621 MFA Request Generation](https://attack.mitre.org/techniques/T1621/), [T1539 Steal Web Session Cookie](https://attack.mitre.org/techniques/T1539/), [T1550.004 Web Session Cookie](https://attack.mitre.org/techniques/T1550/004/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
