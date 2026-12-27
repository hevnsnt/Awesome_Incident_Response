# Remote Management (RMM) Tool Abuse

> Use when an attacker controls a remote monitoring and management (RMM) platform or remote access tool: yours, your MSP's, or one they installed themselves.

RMM tools are signed, legitimate and often allow-listed, so your EDR may stay quiet. Your management plane can become the attacker's deployment system. Method adapted from Joshua Wright's [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0).

## Signs you have this

- A remote access product nobody approved (ScreenConnect, AnyDesk, TeamViewer, Atera, Splashtop and friends), including portable copies that never "installed".
- Scripts, packages or remote sessions from your RMM that no ticket explains.
- New RMM technician accounts, API keys, or MFA changes.
- A user says "support" called and asked them to install something (callback [phishing](phishing.md) or [deepfake](deepfake-social-engineering.md) voice fraud).
- Your MSP or RMM vendor announces a compromise or an actively exploited vulnerability ([supply chain and third party](supply-chain-third-party.md)).

## First 60 minutes

1. Move response communications off anything the RMM can see or control.
2. Name who has authority to disconnect the RMM or your MSP. Get that decision early.
3. Export RMM audit, session and script history **before** you disable or rebuild anything.
4. Pause scheduled jobs and automations.
5. Disable suspicious technician accounts, sessions and API keys. Use a clean admin workstation.
6. Block unapproved remote access tools and their domains.
7. Ask your MSP or vendor, out of band, what they see and what logs they can preserve.
8. Search EDR for the same tool names and file hashes on every endpoint, not only the ones the RMM manages.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| RMM audit and script history | Who ran what, where | Console export or vendor support | Varies by product and plan. Export now. |
| Identity provider sign-ins | How technician accounts were accessed | IdP sign-in and audit logs | Short on lower license tiers. |
| Endpoint process tree | Commands spawned by the RMM agent | EDR, or Sysmon Event ID 1 (process creation) if deployed | Rolls over. |
| Service installs | New remote access services | Windows System log Event ID 7045 (a service was installed) | Rolls over. |
| Network, DNS, proxy | Hosts talking to RMM infrastructure | SIEM, resolver logs | Depends on your retention. |

## Scope

- Which endpoints received commands from the suspect account or during the suspect window?
- Which other tenants or customers share the platform?
- Did the attacker add a second, different remote tool as a backup? Assume yes until disproved.

Quick look at one Windows host:

```powershell
Get-CimInstance Win32_Service |
  Where-Object { $_.Name -match 'screenconnect|anydesk|teamviewer|atera|splashtop' -or $_.PathName -match 'screenconnect|anydesk|teamviewer|atera|splashtop' } |
  Select-Object Name, State, StartMode, PathName
```

A clean result does not clear the host. Portable and renamed tools will not show up here.

## Contain

- Cut the management plane's access before you clean endpoints, or the attacker just redeploys.
- Isolate affected endpoints through EDR, not through the suspect RMM.

> **Warning:** Do not push containment scripts through the RMM you suspect. The attacker sees them and can use the same channel.

> **Warning:** Uninstalling agents destroys local evidence. Isolate and collect first.

## Eradicate

- Patch or rebuild self-hosted RMM servers. A patch does not remove accounts or persistence added before it.
- Rotate technician passwords, API keys, integration secrets, and any credential stored in or deployed by the platform.
- Remove unapproved remote access tools and the persistence they created.
- Check for what came next. RMM access often precedes data theft or [ransomware](ransomware.md).

## Recover

- Restore management in stages: console, then a pilot group of agents, then everyone.
- Validate: every account, script, scheduled task and integration has a named owner.
- Monitor for new remote access binaries and off-hours script runs for at least 30 days.

## Notify

- RMM or MSP vendor, cyber insurer, legal counsel, and affected customers (if you are the provider).
- Law enforcement: [IC3](https://www.ic3.gov/) in the US.
- If data was touched, follow the [data breach playbook](data-breach-exfiltration.md). Confirm deadlines with counsel.

## Common mistakes

- Treating a signed binary as a safe one.
- Cleaning endpoints while the console is still compromised.
- Keeping no inventory of machines that exist outside the RMM.
- Having no way to manage endpoints when the RMM is turned off.

## References

- [CISA AA23-025A: Protecting Against Malicious Use of RMM Software](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-025a)
- [MITRE ATT&CK T1219: Remote Access Tools](https://attack.mitre.org/techniques/T1219/)
- [RMM Incident Response Runbook](https://izikipizi.github.io/nizlo-msp-operations-resources/rmm-incident-response-runbook-template.html) (community contribution, maintained by an RMM vendor)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
