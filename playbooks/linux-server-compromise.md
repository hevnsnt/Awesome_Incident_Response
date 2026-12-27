# Linux Server Compromise
> Use this when a Linux server shows signs of unauthorized access, a rootkit, cryptominer, webshell host or suspicious persistence.

Phases loop: scope, contain, eradicate, and repeat whenever new evidence widens the picture (the [DAIR](https://dynamicincidentresponse.com) loop by Joshua Wright). Do not wait for a perfect scope before you contain. Do not declare eradication until a scoping pass finds nothing new.

Linux has no universal EDR story, and the attacker is often root. Trust nothing the compromised box tells you. Use known-good binaries from external media where you can.

## Signs you have this
- Logins from unfamiliar IPs, root logins, or logins at odd hours (`last`, `lastb`, auth log).
- Unknown listening ports or outbound connections to odd hosts.
- High CPU from an unfamiliar process (miners often masquerade as system names).
- New SSH keys in `authorized_keys`, new users, new sudoers entries.
- New cron jobs, systemd units or init scripts.
- An `/etc/ld.so.preload` entry or `LD_PRELOAD` setting you did not create (a userland rootkit technique).
- Binaries that fail package verification, cleared or truncated logs, shell history missing.
- Tools like `ps` or `ss` showing less than `/proc` does.

## First 60 minutes
1. Start the log. Decide whether production can tolerate isolating this host.
2. Snapshot the disk at the hypervisor or cloud layer now if you can. It is cheap and non-intrusive.
3. Capture memory before any shutdown, with a tool you can run from external media (for example Microsoft's [AVML](https://github.com/microsoft/avml); read its README for syntax). Capture on a compromised kernel can be unreliable, so the snapshot is your backstop.
4. Capture live state to an external location, not the local disk: `date -u; uptime; who -a; w; ps auxf; ss -tulpn; ss -tupn; lsof -nP -i; ip addr; ip route; mount; lsmod`.
5. Copy logs off: `/var/log/auth.log` or `/var/log/secure`, `/var/log/audit/`, `journalctl --no-pager > journal.txt`.
6. Look for persistence: `crontab -l -u <user>`, `/etc/cron*`, `systemctl list-unit-files --state=enabled`, `~/.ssh/authorized_keys`, `/etc/rc.local`, `cat /etc/ld.so.preload`.
7. Inspect suspicious processes: `ls -l /proc/<pid>/exe` (look for `(deleted)`) and `tr '\0' ' ' < /proc/<pid>/cmdline`.
8. Isolate at the network layer (security group, VLAN, switch port), not by shutting down.
9. List what lives on the box: credentials, keys, tokens, databases, trust relationships.
10. If you find pivoting, escalate to the [network intrusion playbook](network-intrusion.md). If it is a miner, see [cryptojacking](cryptojacking.md); if a webshell, [web application compromise](web-application-compromise.md).

## Evidence to collect
| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Disk snapshot or image | Full filesystem state, deleted files, timeline | Hypervisor or cloud snapshot; or image the disk offline | Changes if you keep operating |
| Memory image | Processes, hidden modules, keys | AVML or LiME from external media | Lost at reboot |
| Auth logs | SSH logins, sudo, su | `/var/log/auth.log` (Debian-family), `/var/log/secure` (RHEL-family), `journalctl -u ssh` or `-u sshd` | Rotated weekly by default; attacker may truncate |
| `wtmp`, `btmp`, `lastlog` | Login history | `last -f /var/log/wtmp`, `lastb -f /var/log/btmp` | Can be edited by root |
| auditd logs | Syscalls, command execution if configured | `/var/log/audit/audit.log`, `ausearch` | Only if rules were enabled |
| Package verification | Modified binaries | RPM: `rpm -Va`; Debian-family: `debsums -ca` (needs the `debsums` package; `-a` adds config files) | MD5-based and limited as a security tool. An attacker with root can alter the package DB |
| Shell history | Typed commands | `~/.bash_history` for each user | Easily cleared or disabled |
| Network logs | C2, scanning, exfil | Firewall, flow logs, cloud VPC flow logs | Varies |

## Scope
- First compromise time: earliest unfamiliar login, earliest file with attacker timestamps, earliest outbound connection.
- Entry point: SSH with stolen or weak creds, exposed service, web app, container escape, leaked key in a repo.
- Files changed recently: `find / -xdev -type f -newermt "YYYY-MM-DD" -ls 2>/dev/null` (set the date; attackers can alter timestamps).
- SSH keys and user accounts that exist on the host and what other servers they unlock. Check `known_hosts` and shell history for next hops.
- What credentials and tokens were readable: cloud metadata, `.env` files, kubeconfig, database creds.
- Same exposure elsewhere: any other server with the same image, key, password or vulnerable service.

## Contain
- Isolate the network first. Keep the host powered on until memory and snapshots are taken.
- Revoke access that the host held: cloud IAM role credentials, API tokens, SSH keys on other servers that trust this host.
- Block attacker IPs and C2 destinations upstream.
> **Warning:** Running tools from the compromised disk, rebooting, `kill -9` on the malicious process, and `apt upgrade` all change or erase evidence. Prefer external media and snapshots.

> **Warning:** Killing the miner or removing a key can alert a human who still has another way in.

## Eradicate
- Rebuild from a clean image or infrastructure-as-code. Do not trust a "cleaned" root-compromised Linux server.
- Patch the entry vector and harden SSH (keys only, no root login, restricted source networks).
- Rotate everything the host knew: SSH keys, service credentials, DB passwords, cloud keys, TLS keys.
- Review other hosts for the same keys, accounts, persistence and outbound indicators.
- Re-scope after rebuild.

## Recover
- Restore data only from backups that predate the compromise (or are verified), and treat restored executable content as suspect.
- Validation: new host passes package verification, only expected ports listen, auditd or EDR agent active, logs shipping to a remote collector.
- Monitor: new SSH keys, logins from new IPs, new cron and systemd units, outbound connections to new destinations, for at least 30 days.

## Notify
Confirm with counsel.
- If regulated or personal data was on the server, regulatory clocks may apply. See the [data breach playbook](data-breach-exfiltration.md) for GDPR, HIPAA, SEC and state deadlines.
- Cloud provider abuse team if your infrastructure attacked others. Report to [ic3.gov](https://www.ic3.gov/).

## Common mistakes
- Running `ps` and `netstat` from a rootkitted host and believing them.
- Rebooting "to clear the miner."
- Rebuilding without rotating keys, so the new server is compromised through the old key.
- Missing the other servers that trust this one.
- Forgetting cloud credentials in instance metadata or environment files.
- Not forwarding logs off-box before the incident.

## References
- Microsoft, [AVML](https://github.com/microsoft/avml)
- MITRE ATT&CK, [T1505.003 Web Shell](https://attack.mitre.org/techniques/T1505/003/)
- NIST, [SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Joshua Wright, [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
