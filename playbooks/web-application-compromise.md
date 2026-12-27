# Web Application Compromise
> Use this when a website or web app shows signs of exploitation, a web shell, defacement, injected code or data theft through the application.

Phases loop: scope, contain, eradicate, and repeat whenever new evidence widens the picture (the [DAIR](https://dynamicincidentresponse.com) loop by Joshua Wright). Do not wait for a perfect scope before you contain. Do not declare eradication until a scoping pass finds nothing new. Related: [Linux server compromise](linux-server-compromise.md), [data breach and exfiltration](data-breach-exfiltration.md).

## Signs you have this
- Unknown files in web roots (especially `.php`, `.aspx`, `.jsp` files with odd names or recent modification times).
- Web server process spawning shells: `w3wp.exe` launching `cmd.exe` or `powershell.exe`; `apache2`, `nginx` or `php-fpm` spawning `sh`, `bash` or `curl`.
- Requests with SQL syntax, path traversal or encoded payloads followed by a 200 response.
- POSTs to a rarely used file, repeated from a few IPs (typical web shell, ATT&CK [T1505.003](https://attack.mitre.org/techniques/T1505/003/)).
- Defacement, injected scripts or skimmers in pages.
- Unexpected database errors, big result sets, or outbound connections from the web server.
- Notification from a researcher, customer or the card brand about a skimmer.

## First 60 minutes
1. Name a lead and start the log. Preserve before you change anything.
2. Snapshot the server (VM snapshot or disk image) and copy the web logs first.
3. In cloud or containers, snapshot the volume and save the container image and orchestrator logs. Do not just kill the pod.
4. List files changed in the web root in the suspected window.
5. Capture live state: processes, network connections, logged-on users.
6. Identify the vulnerable component: framework, plugin, CMS, third-party library, or exposed admin panel.
7. Check the database account the app uses. Assume everything it can read was read.
8. Decide: take the site down, serve a maintenance page, or put the WAF in block mode. Weigh business impact against the evidence each option preserves.
9. Check for pivot paths: can the web server reach internal systems, secrets, cloud metadata, or databases?
10. Loop in legal if customer or payment data may be involved.

## Evidence to collect
| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Web server access and error logs | Exploit requests, web shell use | Linux: `/var/log/nginx/`, `/var/log/apache2/` (or `httpd/`); IIS: `C:\inetpub\logs\LogFiles` | Log rotation may delete in days |
| Application logs | Auth events, errors, queries | App log path or log platform | Verbosity may be low |
| Disk image / VM snapshot | Web shells, dropped tools, timestamps | Hypervisor snapshot, or an imaging tool such as `dd` against a write-blocked source | Overwritten on rebuild |
| Web root file listing | New or modified files | `find /var/www -type f -newermt "YYYY-MM-DD" -ls` | Timestamps can be forged by the attacker |
| WAF / CDN logs | Blocked and allowed exploit attempts | Vendor console export | Short retention on some plans |
| Database logs | Queries, bulk reads | DB audit logs | Often disabled |
| Process and network state | Child shells, outbound C2 | `ps auxf`, `ss -tupn` | Live only |

## Scope
- First malicious request: search logs for the vulnerability's request pattern, then identify the earliest hit and the source IP.
- Which web shells exist? Search for files that appear in no deployment manifest, or compare against a known-good build or git checkout.
- Starting point: `grep -iE "(\.\./|union.+select|cmd=|eval\()" access.log`. Expect false positives, and misses on URL-encoded payloads (search `%2e%2e` too).
- Which accounts did the attacker create or steal (app users, admins, DB, cloud keys)?
- What did the app account touch: tables, secrets, files, other hosts?
- Same code on other servers or tenants? Treat them all as suspects.
- Pivot example: every request from the attacker IP across all web servers and the WAF.

## Contain
- Block attacker IPs but expect them to rotate; fix the vulnerability for real containment.
- Put the app behind a WAF virtual patch for the specific flaw, or take it offline.
- Restrict outbound traffic from the web tier to what the app needs.
- Rotate secrets the app can read (DB passwords, API keys, signing keys) once you have the evidence copy.
> **Warning:** Deleting web shells or redeploying over the server before imaging erases the timeline and file metadata. Removing one shell while others exist sends the attacker to a backup shell.

## Eradicate
- Rebuild from a known-good source (clean image plus code from version control), not by deleting what you found.
- Patch the vulnerable component, remove unused plugins and admin panels.
- Rotate all credentials, session secrets and signing keys, and invalidate active sessions.
- Review code and config for backdoors, modified dependencies and injected scripts.
- Rescan for web shells after the rebuild. The NSA and ASD guidance in References lists detection methods.

## Recover
- Redeploy from clean build in a hardened configuration; least privilege for the DB and service account.
- Validation: vulnerability scan and a retest of the original exploit fail, file integrity baseline in place, no unexpected outbound traffic, WAF in block mode.
- Monitor: file integrity changes in web roots, web server spawning shells, anomalous POSTs, DB bulk reads, for at least 30 days.

## Notify
Confirm with counsel.
- If customer or payment data was exposed, regulatory and card brand duties may apply. Your acquirer or payment processor often requires prompt notice.
- GDPR 72 hours; HIPAA no later than 60 days; SEC 8-K Item 1.05 four business days after a materiality decision. See the [data breach playbook](data-breach-exfiltration.md) for sources.
- Report to [ic3.gov](https://www.ic3.gov/). If the vulnerable software is a vendor product, tell the vendor.

## Common mistakes
- Removing the web shell but not the vulnerability.
- Trusting file timestamps.
- Not checking other servers running the same code.
- Forgetting the database and cloud credentials in config files.
- Restoring from a backup that already contained the flaw.
- Leaving the admin interface exposed to the internet.

## References
- NSA and ASD, [Mitigating Web Shells](https://github.com/nsacyber/Mitigating-Web-Shells)
- MITRE ATT&CK, [T1505.003 Web Shell](https://attack.mitre.org/techniques/T1505/003/)
- [OWASP Top 10](https://owasp.org/Top10/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
