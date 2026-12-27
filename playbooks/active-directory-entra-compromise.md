# Active Directory and Entra ID Compromise

> Use this when an attacker holds domain admin, Global Administrator, a domain controller, or the trust plumbing between AD and Entra ID (Entra Connect, federation, service principals).

The phases loop. In a directory compromise every scope step finds a new credential, and every new credential restarts the loop. Do not announce your containment until you can do it all at once. Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0).

## Signs you have this

- Unexpected members in Domain Admins, Enterprise Admins, Schema Admins, or Entra privileged roles.
- Replication requests from a non-DC (DCSync). Look for event 4662 on the domain object with the `DS-Replication-Get-Changes` (`1131f6aa-9c07-11d1-f79f-00c04fc2dcd2`) and `DS-Replication-Get-Changes-All` (`1131f6ad-9c07-11d1-f79f-00c04fc2dcd2`) rights, from an account that is not a DC.
- Kerberos anomalies: bursts of 4769 service ticket requests with RC4 encryption (Kerberoasting), tickets with absurd lifetimes, or TGS use with no matching TGT (golden or silver ticket patterns).
- `ntds.dit` copies, shadow copy creation on a DC, `ntdsutil` or `vssadmin` on a DC outside of change windows.
- New or changed federation trust, new token-signing certificate, new domain added to the tenant, new credential on a high-privilege app registration or service principal.
- Security log cleared (event 1102) or audit policy changed on a DC.
- New GPOs that push scripts, scheduled tasks or disable security tools, often right before ransomware.
- Entra Connect server accessed by someone who is not the owner.

## First 60 minutes

1. Assume the attacker is watching. Use out-of-band comms (a separate chat or phone bridge) not tied to the compromised directory or mailboxes.
2. Name an incident commander and a single Windows/identity lead who will make changes. Freeze every other admin change.
3. Identify your Tier 0 assets: DCs, Entra Connect or cloud sync servers, ADFS, PKI/CA, PAM, backup servers, virtualization hosts for DCs, and your EDR console.
4. Take forensic images or memory captures of at least one DC and the Entra Connect server if you can. If your DCs are virtual, snapshot the VM including memory.
5. Preserve logs: export DC Security logs, centralize them, and check that no DC is about to overwrite its Security log.
6. Export current membership of privileged groups and Entra privileged roles. You need a before-picture.
7. Pull Entra audit and sign-in logs for privileged accounts. Retention is short (see Evidence). For a single hijacked admin account, start with [account takeover](account-takeover.md).
8. Inventory service principals, app registrations and their credentials. Note recent credential additions. See [Azure](azure.md) and [SaaS and OAuth abuse](saas-oauth-abuse.md).
9. Check emergency-access ("break glass") accounts. Confirm they are intact and still excluded correctly.
10. Decide with leadership: rebuild plan, outage window, outside forensics. Do not start rotating secrets until the plan exists.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| DC Security event logs | 4624/4625 logons, 4672 special privileges, 4768/4769 Kerberos, 4662 object access, 4720/4728/4732/4756 account and group changes, 1102 log cleared | `wevtutil epl Security C:\ir\dc01-security.evtx` on each DC, or SIEM | Rolls over fast on busy DCs. Export immediately. |
| `ntds.dit` and SYSTEM hive | Whether credentials were stolen, and offline proof | Image the DC. Do not copy off a live DC casually. | Attacker may have deleted copies. |
| DC memory | Running tools, Kerberos tickets, injected code | EDR memory acquisition or VM memory snapshot | Lost on reboot. |
| Entra audit and sign-in logs | Role grants, app credential adds, federation changes | Portal, Graph, Log Analytics (`AuditLogs`, `SigninLogs`) | 7 days Free, 30 days P1/P2. |
| Unified audit log | Exchange, SharePoint, admin actions | `Search-UnifiedAuditLog` | Default 180 days. |
| Entra Connect server | Sync accounts, config, attacker access | Disk and memory image, Event logs | Local retention only. |
| Federation config | Rogue trusts or token-signing certs | `Get-MgDomainFederationConfiguration -DomainId contoso.com` and the ADFS/IdP admin console | Current state only. |
| Directory snapshot | Before-and-after state | Group membership export, GPO backups, Entra role members (`Get-MgDirectoryRoleMember`) | Do it before you start fixing. |

## Scope

- Which accounts are known compromised? Which credentials could the attacker have taken from the machines they touched? Treat every account that logged on to a compromised machine as exposed.
- Did they reach a DC? If yes, assume every credential hash in the domain, including `krbtgt`, is stolen.
- Did they pivot to the cloud: Entra Connect, hybrid join, seamless SSO, federation, service principals with high privilege?
- What persistence exists: new accounts, SID history, AdminSDHolder changes, GPOs, scheduled tasks, certificate templates and issued certs (AD CS), skeleton keys, rogue DCs, app credentials?
- What was the dwell time? Before your logs begin, you are guessing.

Starting pivots (PowerShell on a DC or admin workstation, read-only):

```powershell
# Privileged group membership
Get-ADGroupMember "Domain Admins" -Recursive | Select-Object Name, SamAccountName, objectClass
Get-ADGroupMember "Enterprise Admins" -Recursive | Select-Object Name, SamAccountName

# Recently created or modified accounts
$since = (Get-Date).AddDays(-30)
Get-ADUser -Filter 'whenCreated -gt $since' -Properties whenCreated | Select-Object Name, whenCreated
```

```kusto
// New credentials added to apps or service principals
AuditLogs
| where TimeGenerated > ago(30d)
| where OperationName == "Add service principal credentials" or OperationName has "Certificates and secrets management"
| project TimeGenerated, OperationName, InitiatedBy, TargetResources
```

Operation names vary slightly by tenant and over time. Pull a sample first and adjust.

## Contain

- Isolate compromised hosts at the network layer through EDR or network ACLs, keeping them powered on so memory survives.
- Block attacker infrastructure at the perimeter.
- Disable and later reset known compromised accounts. Do it in one coordinated window.
- Restrict logon rights of Tier 0 systems: admins log on only from clean privileged-access workstations.
- For Entra: revoke sessions for compromised users (`Revoke-MgUserSignInSession -UserId user@contoso.com`), disable rogue service principals, and remove added credentials after export.
- Keep your own forensic and EDR tooling off the compromised domain's trust where you can.

> **Warning:** Rebooting DCs, clearing tickets, or running cleanup scripts destroys memory and artifacts. Capture first.

> **Warning:** Disabling accounts piecemeal tells the attacker you are on to them and invites faster persistence or destruction. In a domain compromise, stage everything, then execute together.

> **Warning:** Do not run AD "hardening" scripts mid-incident. They change the evidence and may break replication.

## Eradicate

- If DCs or `krbtgt` were compromised, reset the `krbtgt` password twice. Microsoft's guidance says wait 10 hours between the two resets (the default maximum ticket lifetime), so existing tickets can expire. Plan for authentication disruption and test in a lab if you can.
- Reset every privileged and service account password, plus any account that logged on to a compromised host. Service accounts used in Kerberoastable SPNs should get long random passwords or become gMSAs.
- Rotate Entra Connect or cloud sync accounts, app registration secrets and certificates, and federation token-signing certificates if ADFS or an IdP was involved.
- Remove persistence found in Scope: rogue admins, SID history, GPOs, AD CS templates and certs, extra DCs.
- If the DC was rooted or backdoored at kernel or firmware level, rebuild it. Cleaning a domain controller is a gamble. A full forest recovery is on the table when you cannot establish trust in AD at all.
- Rerun Scope against the cleaned directory. Expect to find something else.

## Recover

- Rebuild trust: new Tier 0 admin accounts, PAWs, tiered administration, no domain admin logon to member servers.
- Validate: privileged groups match your known-good export, no replication from unknown hosts, no Kerberoast or DCSync indicators for 14 days, EDR healthy on every DC, and backups restore.
- Monitor: alerts on privileged group changes, 4662 DCSync rights, new federation settings, new app credentials, AdminSDHolder changes, and log clearing. Increase monitoring on the previously compromised segment for 30 days.
- Reduce the blast radius for next time: protected users, LAPS, Entra Privileged Identity Management, Conditional Access for admins, phishing-resistant MFA.

## Notify

- Executive team, legal and the cyber insurer early. A directory compromise often becomes a [ransomware](ransomware.md) or [data breach](data-breach-exfiltration.md) event.
- Regulators, customers and partners depend on what data was reachable. Confirm obligations and deadlines with counsel before you promise anything.
- Law enforcement through your counsel or insurer.

## Common mistakes

- Resetting `krbtgt` once, or twice back to back.
- Resetting passwords while the attacker still has a DC. They simply steal the new ones.
- Using the compromised domain for incident comms.
- Cleaning the on-prem directory and forgetting the cloud app credentials and federation, so the attacker walks back in through Entra ([Azure](azure.md), [SaaS and OAuth abuse](saas-oauth-abuse.md)).
- Declaring victory before you have a week of quiet logs.

## References

- Microsoft, [Reset the krbtgt password](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password)
- Microsoft, [Event 4662](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4662) and [Event 4769](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769)
- Microsoft, [Compromised and malicious applications playbook](https://learn.microsoft.com/en-us/security/operations/incident-response-playbook-compromised-malicious-app)
- Microsoft Graph PowerShell, [Revoke-MgUserSignInSession](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users.actions/revoke-mgusersigninsession), [Get-MgDomainFederationConfiguration](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.identity.directorymanagement/get-mgdomainfederationconfiguration)
- Microsoft, [Entra data retention](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention)
- MITRE ATT&CK: [T1003.006 DCSync](https://attack.mitre.org/techniques/T1003/006/), [T1558 Steal or Forge Kerberos Tickets](https://attack.mitre.org/techniques/T1558/), [T1606.002 SAML Tokens](https://attack.mitre.org/techniques/T1606/002/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
