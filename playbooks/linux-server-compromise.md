# Linux Server Compromise
> Use this when a Linux server shows signs of unauthorized access, a rootkit, cryptominer, webshell host or suspicious persistence.

Phases loop. Scope, contain, eradicate, then repeat whenever new evidence expands the picture (the [DAIR](https://dynamicincidentresponse.com) loop by Joshua Wright). Do not wait for a perfect scope before you contain, and do not declare eradication until a scoping pass finds nothing new.

Linux has no universal EDR story and the attacker is often root. Trust nothing the compromised box tells you. Use known-good binaries from external media where you can.

## Signs you have this
- Logins from unfamiliar IPs, root logins, or logins at odd hours (`last`, `lastb`, auth log).
- Unknown listening ports or outbound connections to odd hosts.
- High CPU from an unfamiliar process (miners often masquerade as system names).
- New SSH keys in `authorized_keys`, new users, new sudoers entries.
- New cron jobs, systemd units or init scripts.
- Entries in `/etc/ld.so.preload` or an `LD_PRELOAD` setting you did not create (userland rootkit technique).
- Binaries that fail package verification, cleared or truncated logs, shell history missing.
- Tools like `ps` or `ss` showing less than `/proc` does.

## First 60 minutes
1. Start the log. Decide whether the host is a production system that can tolerate isolation. Cloud and VM hosts can usually be snapshotted first.
2. Take a hypervisor or cloud snapshot of the disk now if you can. It is cheap and non-intrusive.
3. Capture memory before shutdown, using a tool you can run from external media (for example Microsoft's [AVML](https://github.com/microsoft/avml); read its README for syntax). Memory capture on a compromised kernel can be unreliable, so snapshot is your backstop.
4. Capture live state to an external location (not the local disk): `date -u; uptime; who -a; w; ps auxf; ss -tulpn; ss -tupn; lsof -nP -i; ip addr; ip route; mount; lsmod`.
5. Copy logs off: `/var/log/auth.log` or `/var/log/secure`, `/var/log/audit/`, `journalctl --no-pager > journal.txt`.
6. Look for persistence: `crontab -l -u <user>`, `/etc/cron*`, `systemctl list-unit-files --state=enabled`, `~/.ssh/authorized_keys`, `/etc/rc.local`, `cat /etc/ld.so.preload`.
7. Check suspicious processes: `ls -l /proc/<pid>/exe` (look for `(deleted)`), `cat /proc/<pid>/cmdline | tr '\0' ' '`.
8. Isolate at the network layer (security group, VLAN, switch port) rather than shutting down.
9. Identify what lives on the box: credentials, keys, tokens, databases, other trust relationships.
10. Escalate to the [network intrusion playbook](network-intrusion.md) if you find pivoting.

## Evidence to collect
| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Disk snapshot or image | Full filesystem state, deleted files, timeline | Hypervisor or cloud snapshot; or image the disk offline | Changes if you keep operating |
| Memory image | Processes, hidden modules, keys | AVML or LiME from external media | Lost at reboot |
| Auth logs | SSH logins, sudo, su | `/var/log/auth.log` (Debian-family), `/var/log/secure` (RHEL-family), `journalctl -u ssh` or `-u sshd` | Rotated weekly by default; attacker may truncate |
| `wtmp`, `btmp`, `lastlog` | Login history | `last -f /var/log/wtmp`, `lastb -f /var/log/btmp` | Can be edited by root |
| auditd logs | Syscalls, command execution if configured | `/var/log/audit/audit.log`, `ausearch` | Only if rules were enabled |
| Package verification | Modified binaries | RPM: `rpm -Va`; Debian-family: `debsums -c` (needs the `debsums` package) | Attacker with root can alter the package DB |
| Shell history | Typed commands | `~/.bash_history` for each user | Easily cleared or disabled |
| Network logs | C2, scanning, exfil | Firewall, flow logs, cloud VPC flow logs | Varies |

## Scope
- First compromise time: earliest unfamiliar login, earliest file with attacker timestamps, earliest outbound connection.
- Entry point: SSH with stolen or weak creds, exposed service, web app, container escape, leaked key in a repo.
- Files changed recently: `find / -xdev -type f -newermt "YYYY-MM-DD" -ls 2>/dev/null` (adjust the date; the attacker can alter timestamps).
- SSH keys and user accounts that exist on the host and what other servers they unlock. Check `known_hosts` and shell history for next hops.
- What credentials and tokens were readable: cloud metadata, `.env` files, kubeconfig, database creds.
- Same exposure elsewhere: any other server with the same image, key, password or vulnerable service.

## Contain
- Network isolation first. Keep the host powered on until memory and snapshots are taken.
- Revoke access that the host held: cloud IAM role credentials, API tokens, SSH keys on other servers that trust this host.
- Block attacker IPs and C2 destinations upstream.
- **Warning: destroys evidence.** Running tools from the compromised system's own disk, rebooting, `kill -9` on the malicious process and `apt upgrade` all change or erase artifacts. Prefer external media and snapshots.
- **Warning: tips off the attacker.** Killing the miner or removing a key may alert a human who still has another path in.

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
- If regulated or personal data was on the server, regulatory clocks may apply. See the [ransomware playbook](ransomware.md) for GDPR, HIPAA and SEC sources.
- Cloud provider abuse team if your infrastructure was used to attack others. Report to [ic3.gov](https://www.ic3.gov/).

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
