# Cheat Sheets

Copy-paste triage for the first hour. These are **first-look** commands: fast, mostly read-only, and ordered to capture what disappears first. They do not replace a real forensic collection.

## Read this before you paste anything

- **Every command you run on a live system changes it.** Run the minimum, in a fixed order, and log each command with a timestamp.
- **Write output to external or network storage you control**, not the suspect disk. Examples use `E:\IR\` (Windows), `/mnt/ir/` (Linux) and `/Volumes/IR/` (macOS). Change them.
- **Use a dedicated, scoped incident-response account.** Never log in to a suspect host as a domain admin or your personal admin. A compromised host can harvest what you type.
- **Prefer your EDR's live response shell** over interactive logins.
- **Know what tips off the attacker.** Reading is quiet. Killing processes, disabling accounts and changing firewall rules are not.
- **Hash what you collect** and keep a chain-of-custody log. See [Evidence collection order](#evidence-collection-order).
- **Commands vary by OS version and tool version.** Test them on a clean lab box before the day you need them. The [Preparation chapter](../1%20-%20Preparation/preparation.md) covers this.

Table of contents:

1. [Evidence collection order](#evidence-collection-order)
2. [Windows live-response triage](#windows-live-response-triage)
3. [Linux live-response triage](#linux-live-response-triage)
4. [macOS live-response triage](#macos-live-response-triage)
5. [Cloud and SaaS first-look commands](#cloud-and-saas-first-look-commands) (AWS, Azure/Entra, GCP, M365)
6. [Incident timeline template](#incident-timeline-template)
7. [Communication templates](#communication-templates)

---

## Evidence collection order

**Collect the most volatile evidence first** ([RFC 3227](https://datatracker.ietf.org/doc/html/rfc3227)). This is the practical order for one suspect host, plus the off-host sources that expire on their own schedule.

| # | Collect | Why now | Notes |
|---|---|---|---|
| 0 | **Start the log.** Who, what, when (UTC), where, how | You cannot rebuild this later | Photograph or record screens when it helps |
| 1 | **Off-host logs that will age out** (cloud audit logs, SaaS logs, EDR, IdP, VPN, proxy) | Retention clocks keep running whether or not you are busy. Some sources keep only days | Export now, analyze later. See retention table below |
| 2 | **Memory** | Gone on reboot, shutdown or isolation that triggers a reboot. Holds processes, injected code, connections, keys | AVML (Linux), WinPmem or your EDR on Windows. macOS memory acquisition is limited by platform protections: rely on EDR and the volatile commands below |
| 3 | **Network state and sessions** (connections, listening ports, ARP, DNS cache, routes, logged-in users) | Isolation destroys it | Commands in each OS section |
| 4 | **Running processes, services, loaded modules** with full command lines and parent IDs | Shows what is executing now | Capture before you kill anything |
| 5 | **Volatile files and temp state** (temp directories, swap/pagefile, deleted-but-open files) | Cleared by normal operation | On Linux, check `/proc/<pid>/exe` for deleted binaries |
| 6 | **Persistence and configuration** (scheduled tasks, services, autoruns, cron, launch agents) | Small, quick, high value | Read-only queries |
| 7 | **Local logs** (Windows event logs, `/var/log`, journal, macOS unified log) | Can be cleared or rolled over | Copy, do not "view and close" |
| 8 | **Disk image** (full image preferred) or targeted triage package | Slowest, but most complete | Use a write blocker for physical media. For VMs and cloud, snapshot the disk |
| 9 | **Hash everything**, record in the chain-of-custody log, and store read-only | Integrity and admissibility | SHA-256 at minimum. Store a second copy elsewhere |

### Collection tools worth knowing

- **[Velociraptor](https://github.com/Velocidex/velociraptor):** endpoint visibility and collection using VQL queries. Strong for scale.
- **[UAC (Unix-like Artifacts Collector)](https://github.com/tclahr/uac):** live-response collection for Linux, macOS and other Unix-like systems.
- **[AVML](https://github.com/microsoft/avml):** Microsoft's Acquire Volatile Memory for Linux.
- **[WinPmem](https://github.com/Velocidex/WinPmem):** memory acquisition from the Velocidex project.
- **Sysinternals Autoruns** (`autorunsc`): [autostart locations on Windows](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns).

Put your tools on read-only media or a trusted share **before** the incident, and test them. A tool you have never run will fail at 3 AM.

### Retention: what ages out first

Retention depends on your licenses and configuration. Check yours. These documented defaults show how little time you may have:

| Source | Documented retention | Source link |
|---|---|---|
| AWS CloudTrail Event history | Past 90 days of management events, per Region | [AWS docs](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| Microsoft Entra sign-in and audit logs | 7 days (Free), 30 days (P1 and P2) | [Microsoft docs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention) |
| Microsoft Purview Audit (Standard) | 180 days default for most activities (90 days for logs generated before Oct 17, 2023) | [Microsoft docs](https://learn.microsoft.com/en-us/purview/audit-log-retention-policies) |
| GCP Cloud Logging | Varies by bucket. Check the `_Default` and `_Required` bucket settings in your project | [Google docs](https://cloud.google.com/logging/docs/store-log-entries) |

Anything longer needs configuration done **before** the incident: a CloudTrail trail to S3, a log sink, a SIEM or an audit license. That is a Preparation item.

---

## Windows live-response triage

**Use when:** a Windows host or server may be compromised. Run from an **elevated PowerShell** session under an incident-response account, saving to a trusted drive (`E:\IR\`). Volatile state first, then persistence, then logs.

```powershell
# 0. Setup and timestamp
$out = "E:\IR\$env:COMPUTERNAME"; New-Item -ItemType Directory -Force $out | Out-Null
Get-Date -Format o | Out-File "$out\00_time.txt"
[System.TimeZoneInfo]::Local.Id | Out-File -Append "$out\00_time.txt"
whoami /all | Out-File "$out\00_whoami.txt"
```

### Volatile state

```powershell
# 1. Network connections with owning process
Get-NetTCPConnection | Select-Object State,LocalAddress,LocalPort,RemoteAddress,RemotePort,OwningProcess,
  @{n='Process';e={(Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).Path}} |
  Export-Csv "$out\10_tcp.csv" -NoTypeInformation
netstat -ano | Out-File "$out\10_netstat.txt"

# 2. DNS cache, ARP/neighbors, routes
Get-DnsClientCache | Export-Csv "$out\11_dnscache.csv" -NoTypeInformation
Get-NetNeighbor | Export-Csv "$out\11_neighbors.csv" -NoTypeInformation
route print | Out-File "$out\11_routes.txt"

# 3. Processes with command line and parent
Get-CimInstance Win32_Process |
  Select-Object ProcessId,ParentProcessId,Name,ExecutablePath,CommandLine,CreationDate |
  Export-Csv "$out\12_processes.csv" -NoTypeInformation

# 4. Logged-on users and remote sessions
quser 2>&1 | Out-File "$out\13_quser.txt"
net session 2>&1 | Out-File "$out\13_netsession.txt"
Get-SmbSession | Export-Csv "$out\13_smbsessions.csv" -NoTypeInformation
```

`quser` lists sessions. `logoff <ID>` ends one ([quser](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/quser), [logoff](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/logoff)). **Logging someone off is containment, not triage.** Do it deliberately.

### Persistence

```powershell
# 5. Scheduled tasks and services
Get-ScheduledTask | Select-Object TaskPath,TaskName,State,
  @{n='Actions';e={($_.Actions | ForEach-Object { "$($_.Execute) $($_.Arguments)" }) -join '; '}} |
  Export-Csv "$out\20_tasks.csv" -NoTypeInformation
Get-CimInstance Win32_Service | Select-Object Name,State,StartMode,StartName,PathName |
  Export-Csv "$out\20_services.csv" -NoTypeInformation

# 6. Run keys
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run  | Out-File "$out\21_run_hklm.txt"
reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run  | Out-File "$out\21_run_hkcu.txt"

# 7. Local users and admin group members
Get-LocalUser | Select-Object Name,Enabled,LastLogon,PasswordLastSet | Export-Csv "$out\22_localusers.csv" -NoTypeInformation
Get-LocalGroupMember -Group Administrators | Export-Csv "$out\22_localadmins.csv" -NoTypeInformation

# 8. Autoruns (Sysinternals), all entries, CSV, with hashes and signature check
.\autorunsc64.exe -accepteula -a * -c -h -s | Out-File "$out\23_autoruns.csv"

# 9. Defender detections, if Defender is in use
Get-MpThreatDetection | Export-Csv "$out\24_defender.csv" -NoTypeInformation
```

### Event logs

Export the raw logs first (so you keep the real thing), then query.

```powershell
# 10. Raw export of the logs you care about
# (the TaskScheduler/Operational log is disabled by default, so its export may be empty)
foreach ($l in 'Security','System','Application','Microsoft-Windows-PowerShell/Operational',
               'Microsoft-Windows-TaskScheduler/Operational',
               'Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational') {
  $f = ($l -replace '[\\/]','_') + '.evtx'
  wevtutil epl $l "$out\30_$f"
}

# 11. Quick query: logons in the last 24 hours (4624 success, 4625 failure; needs an elevated session)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624,4625; StartTime=(Get-Date).AddHours(-24)} -MaxEvents 5000 |
  Select-Object TimeCreated,Id,Message | Export-Csv "$out\31_logons.csv" -NoTypeInformation
```

References: [wevtutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil) (`epl` exports a log), [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent).

### Event IDs worth searching first

IDs checked against Microsoft documentation and vendor-neutral references. Where a source differs, the log name matters: 7045 and 104 are in **System**, their Security-log cousins are 4697 and 1102.

| Log | ID | Meaning | Caveat |
|---|---|---|---|
| Security | [4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) / [4625](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) | Logon success / failure | Check logon type and source IP |
| Security | [4648](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4648) | Logon with explicit credentials | Seen in lateral movement and `runas` |
| Security | [4672](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4672) | Special privileges assigned to new logon | Admin-level logons |
| Security | [4688](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) | Process created | Needs process creation auditing. Command line needs a second policy |
| Security | [4697](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4697) | Service installed | Needs audit policy. System 7045 is the usual source |
| Security | [4698](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4698) | Scheduled task created | Needs audit policy |
| Security | [4720](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720) | User account created | |
| Security | [4732](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4732) | Member added to a security-enabled local group | Look for Administrators |
| Security | [1102](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-1102) | Security audit log cleared | [T1070.001](https://attack.mitre.org/techniques/T1070/001/) |
| System | 7045 | New service installed | No audit policy needed. Check the image path |
| System | 104 | A log file other than Security was cleared | Shows which log and who |
| PowerShell/Operational | 4104 | Script block text | Full logging needs the policy. Suspicious blocks are logged even without it |

A missing event can mean the attacker did nothing, or that auditing was off. Check the audit policy before you conclude anything.

### Containment on Windows (read the warnings)

```powershell
# EDR isolation is preferred. Manual alternative.
# This cuts YOUR remote session too. Use only with console access or a scheduled rollback.
netsh advfirewall set allprofiles firewallpolicy blockinbound,blockoutbound
```

> **Warning:** Do not run the firewall command over RDP or a remote shell without a second path in. It drops live connections (evidence) and can lock you out. See [Containment](../3%20-%20Containment/containment.md).

---

## Linux live-response triage

**Use when:** a Linux server or workstation may be compromised. Run as root from a trusted shell, saving to `/mnt/ir/`. Binaries on a compromised host may be trojaned, so for a suspected rootkit use statically linked tools from read-only media, or collect externally and analyze elsewhere.

```bash
# 0. Setup and timestamp
out=/mnt/ir/$(hostname)-$(date -u +%Y%m%dT%H%M%SZ); mkdir -p "$out"
{ date -u; uname -a; uptime; id; hostname; } > "$out/00_time_host.txt"
```

### Memory first (if you can)

```bash
# AVML writes a LiME-format memory image. Run from trusted media, write to external storage
sudo ./avml "$out/memory.lime"
```

[AVML](https://github.com/microsoft/avml) is Microsoft's open-source acquisition tool. Memory images are large (as big as RAM), so have the space ready.

### Volatile state

```bash
# 1. Sessions and users
w                      > "$out/10_w.txt"
who -a                 > "$out/10_who.txt"
last -aiF -n 200       > "$out/10_last.txt"      # reads /var/log/wtmp: -a host last, -i IP, -F full dates
lastb -aiF -n 200      > "$out/10_lastb.txt"     # failed logins, reads /var/log/btmp (root only)

# 2. Network: all TCP/UDP sockets with process info, numeric
ss -tupan              > "$out/11_ss_all.txt"
ss -tulpn              > "$out/11_ss_listening.txt"
lsof -nP -i            > "$out/11_lsof_net.txt"
{ ip addr; ip route; ip neigh; } > "$out/11_ip.txt"

# 3. Processes: tree, start times, full command line
ps -eo pid,ppid,user,lstart,etime,cmd --forest > "$out/12_ps.txt"

# 4. Deleted-but-running binaries (common for implants that remove themselves)
ls -l /proc/*/exe 2>/dev/null | grep -i '(deleted)' > "$out/12_deleted_exe.txt"

# 5. Loaded kernel modules and mounts
lsmod > "$out/13_lsmod.txt"; mount > "$out/13_mount.txt"
```

`ss` flags: `-t` TCP, `-u` UDP, `-p` process, `-a` all, `-n` numeric, `-l` listening ([man page](https://man7.org/linux/man-pages/man8/ss.8.html)). `last` and `lastb` options are from util-linux (`man last`). Attackers can edit `wtmp` and `btmp`, so a clean listing proves little. To recover a deleted running binary, copy it from `/proc/<pid>/exe` (`cp /proc/<pid>/exe "$out/pid_<pid>.bin"`) **before** you kill the process.

### Persistence and accounts

```bash
# 6. Cron and timers
for u in $(cut -d: -f1 /etc/passwd); do echo "== $u"; crontab -l -u "$u" 2>/dev/null; done > "$out/20_crontabs.txt"
ls -la /etc/cron* /var/spool/cron 2>/dev/null > "$out/20_cron_dirs.txt"
systemctl list-timers --all > "$out/20_timers.txt"

# 7. systemd services (enabled and running)
systemctl list-unit-files --state=enabled > "$out/21_enabled_units.txt"
systemctl --type=service --state=running  > "$out/21_running_services.txt"

# 8. SSH keys and config
find / -xdev -name authorized_keys -exec ls -l {} \; -exec cat {} \; > "$out/22_authorized_keys.txt" 2>/dev/null
cp /etc/ssh/sshd_config "$out/22_sshd_config.txt"

# 9. Accounts: UID 0, sudoers, recent changes
awk -F: '$3==0' /etc/passwd > "$out/23_uid0.txt"
cp /etc/passwd /etc/group /etc/shadow "$out/" 2>/dev/null
grep -rv '^#' /etc/sudoers /etc/sudoers.d 2>/dev/null > "$out/23_sudoers.txt"

# 10. Preload and profile hooks
cat /etc/ld.so.preload 2>/dev/null > "$out/24_ld_preload.txt"
ls -la /etc/profile.d /etc/rc.local 2>/dev/null > "$out/24_profile_hooks.txt"
```

### Files and logs

```bash
# 11. Recently modified files outside noisy directories (set the date to before first suspected activity)
find / -xdev -type f -newermt "<YYYY-MM-DD>" -not -path "/proc/*" -not -path "/sys/*" -ls > "$out/30_recent_files.txt" 2>/dev/null

# 12. Package integrity: changed files from installed packages (slow, heavy disk I/O).
#     rpm -Va on RPM systems; debsums -c on Debian-family if debsums is installed.
#     Both trust the local package database, which an attacker with root can alter.
rpm -Va > "$out/31_rpm_verify.txt" 2>/dev/null
debsums -c > "$out/31_debsums.txt" 2>/dev/null

# 13. Logs: copy, then query
cp -a /var/log "$out/var_log"
journalctl --since "2 days ago" --no-pager > "$out/32_journal.txt"
```

`journalctl --since` and `--until` are in the [man page](https://man7.org/linux/man-pages/man1/journalctl.1.html). Also read `/var/log/auth.log` (Debian family) or `/var/log/secure` (RPM family) for `sshd` and `sudo` activity, and shell history files. A missing history file is itself a clue.

For scripted, fuller collection, use [UAC](https://github.com/tclahr/uac).

---

## macOS live-response triage

**Use when:** a Mac may be compromised. Run as an admin from Terminal, saving to external storage (`/Volumes/IR/`). Platform protections (SIP, TCC, signed system volume) mean some tools need Full Disk Access.

```bash
# 0. Setup and timestamp
out=/Volumes/IR/$(scutil --get ComputerName)-$(date -u +%Y%m%dT%H%M%SZ); mkdir -p "$out"
{ date -u; sw_vers; uname -a; uptime; id; } > "$out/00_time_host.txt"
csrutil status      > "$out/00_sip.txt"
spctl --status      > "$out/00_gatekeeper.txt"
fdesetup status     > "$out/00_filevault.txt"
```

### Volatile state

```bash
# 1. Users and sessions
{ who; last | head -100; } > "$out/10_users.txt"

# 2. Network connections with process info
sudo lsof -nP -i                                        > "$out/11_lsof_net.txt"
netstat -an                                             > "$out/11_netstat.txt"
arp -a                                                  > "$out/11_arp.txt"

# 3. Processes with start time, parent and full command
ps -axo pid,ppid,user,lstart,command                    > "$out/12_ps.txt"
```

### Persistence

```bash
# 4. Launch daemons and agents (system-wide and per-user)
ls -laR /Library/LaunchDaemons /Library/LaunchAgents ~/Library/LaunchAgents > "$out/20_launch_items.txt" 2>&1
launchctl list                                          > "$out/20_launchctl_list.txt"

# 5. Background Task Management database (macOS 13 and later): login items, agents, daemons
sudo sfltool dumpbtm                                    > "$out/21_btm.txt"

# 6. System extensions
systemextensionsctl list                                > "$out/22_sysext.txt"

# 7. Local users and admin group
dscl . list /Users                                      > "$out/23_users.txt"
dscl . read /Groups/admin GroupMembership               > "$out/23_admins.txt"

# 8. Cron and periodic
{ sudo crontab -l; ls -la /etc/periodic /usr/lib/cron; } > "$out/24_cron.txt" 2>&1
```

### Logs

The macOS **unified log** is the main source. Collect an archive first, then query.

```bash
# 9. Collect a log archive (preserves everything for later analysis)
sudo log collect --last 2d --output "$out/unified.logarchive"

# 10. Query examples (live)
log show --last 1d --predicate 'process == "sshd"'   > "$out/30_sshd.txt"
log show --last 1d --predicate 'process == "sudo"'   > "$out/30_sudo.txt"
```

`--last` and `--predicate` are in the [`log(1)` man page](https://keith.github.io/xcode-man-pages/log.1.html). UAC (linked above) also supports macOS.

> **Warning:** macOS memory acquisition is much harder than on Linux or Windows. Do not count on a full memory image. Use your EDR for process and network telemetry, and run the volatile commands above **before** isolating the machine.

---

## Cloud and SaaS first-look commands

**Goal:** in 15 minutes, answer: *who am I, what did the suspect identity do, what can it access, and what changed?* Then export logs before they age out. The first block in each section is read-only. Containment commands come last, flagged.

Use a **dedicated IR role** with read access and have the case ID handy. Replace placeholders (`<...>`) and set your own time ranges.

### AWS

```bash
# Who am I (confirm you are in the right account and role)
aws sts get-caller-identity

# What did a user, key, or event do? (CloudTrail Event history: management events, last 90 days, per Region)
aws cloudtrail lookup-events --lookup-attributes AttributeKey=Username,AttributeValue=<user> \
  --start-time <YYYY-MM-DDTHH:MM:SSZ> --max-items 200
aws cloudtrail lookup-events --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=<AKIA...> --max-items 200
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin --max-items 100

# Credentials inventory
aws iam list-users
aws iam list-access-keys --user-name <user>
aws iam get-access-key-last-used --access-key-id <AKIA...>
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 -d > credential-report.csv

# GuardDuty findings (if enabled)
aws guardduty list-detectors
aws guardduty list-findings --detector-id <detector-id> --max-items 50
```

`lookup-events` only searches **management** events (and Insights events) from the **last 90 days in the Region you query**, and requests are rate-limited to 2 per second per account per Region ([AWS CLI docs](https://docs.aws.amazon.com/cli/latest/reference/cloudtrail/lookup-events.html)). Data events and anything older need your CloudTrail trail's S3 bucket (query with Athena or your SIEM). Run the command in every Region the account uses, and remember global services log to specific Regions.

**Contain (changes state, tips off the attacker, log it first):**

```bash
# Deactivate a key (reversible, keeps evidence)
aws iam update-access-key --user-name <user> --access-key-id <AKIA...> --status Inactive

# Snapshot a volume BEFORE any isolation or termination
aws ec2 create-snapshot --volume-id <vol-id> \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=IR-Case,Value=<case>}]'

# Move an instance into an isolation security group (keep it running to preserve memory)
aws ec2 modify-instance-attribute --instance-id <i-id> --groups <sg-isolation-id>

# Protect it from accidental termination
aws ec2 modify-instance-attribute --instance-id <i-id> --disable-api-termination
```

> **Warning:** Deactivating a key does not stop **temporary credentials** already issued from it, and changing a security group does not drop existing tracked connections. See [AWS: disabling permissions for temporary credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_disable-perms.html) and [connection tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html).

### Azure and Microsoft Entra ID

Use the Azure CLI for subscription (resource) activity and Microsoft Graph PowerShell for identity.

```bash
# Where am I?
az account show

# Subscription activity log: who did what to resources
az monitor activity-log list --start-time <YYYY-MM-DDTHH:MM:SSZ> --caller <user@domain> --output table

# Role assignments across scopes
az role assignment list --all --output table
```

```powershell
# Identity: sign-ins, directory changes, OAuth grants, MFA methods
Connect-MgGraph -Scopes "AuditLog.Read.All","Directory.Read.All","UserAuthenticationMethod.Read.All"

Get-MgAuditLogSignIn -Filter "userPrincipalName eq '<user@domain>' and createdDateTime ge <YYYY-MM-DDTHH:MM:SSZ>" -Top 200
Get-MgAuditLogDirectoryAudit -Filter "activityDateTime ge <YYYY-MM-DDTHH:MM:SSZ>" -Top 200
Get-MgOauth2PermissionGrant -All
Get-MgUserAuthenticationMethod -UserId <user@domain>
```

`az monitor activity-log list` supports `--start-time`, `--end-time`, `--caller` and more ([docs](https://learn.microsoft.com/en-us/cli/azure/monitor/activity-log?view=azure-cli-latest)). The Graph cmdlets are documented on Microsoft Learn: [`Get-MgAuditLogSignIn`](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.reports/get-mgauditlogsignin?view=graph-powershell-1.0), [`Get-MgAuditLogDirectoryAudit`](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.reports/get-mgauditlogdirectoryaudit?view=graph-powershell-1.0), [`Get-MgUserAuthenticationMethod`](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.identity.signins/get-mguserauthenticationmethod?view=graph-powershell-1.0). Entra sign-in and audit logs are kept only 7 to 30 days depending on license, so **export first**. Review app registrations and consent grants (the compromised-application playbook is [here](https://learn.microsoft.com/en-us/security/compass/incident-response-playbook-compromised-malicious-app)).

**Contain (changes state, log it first):**

```powershell
# Invalidate refresh tokens and session cookies (needs User.RevokeSessions.All or equivalent)
Revoke-MgUserSignInSession -UserId <user@domain>
```

See [`Revoke-MgUserSignInSession`](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users.actions/revoke-mgusersigninsession?view=graph-powershell-1.0) and the [revokeSignInSessions API](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0). Also reset the password, review MFA methods, and follow [Revoke user access in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access) for the full sequence, including how long already-issued access tokens may remain usable.

### Google Cloud (GCP)

```bash
# Who am I and what project?
gcloud auth list
gcloud config list project

# What did an identity do? (Cloud Audit Logs)
gcloud logging read 'protoPayload.authenticationInfo.principalEmail="<user-or-sa@domain>"' \
  --freshness=7d --limit=200 --format=json > audit-<user>.json

# Service account keys and IAM policy
gcloud iam service-accounts keys list --iam-account=<sa>@<project>.iam.gserviceaccount.com
gcloud projects get-iam-policy <project-id>

# Inventory
gcloud compute instances list
```

`gcloud logging read` takes a filter plus `--freshness` (default 1 day), `--limit` and `--format` ([docs](https://cloud.google.com/sdk/gcloud/reference/logging/read)). Admin Activity audit logs are on by default, while Data Access logs generally need to be enabled, so check what you actually have ([Cloud Audit Logs overview](https://cloud.google.com/logging/docs/audit)).

**Contain (changes state, log it first):**

```bash
# Disable (not delete) a service account key. Reversible
gcloud iam service-accounts keys disable <key-id> --iam-account=<sa>@<project>.iam.gserviceaccount.com

# Disable a service account entirely (will break anything that uses it)
gcloud iam service-accounts disable <sa>@<project>.iam.gserviceaccount.com

# Snapshot a disk for forensics
gcloud compute disks snapshot <disk-name> --zone=<zone> --snapshot-names=ir-<case>-<disk-name>
```

Docs: [keys disable](https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/disable), [service-accounts disable](https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/disable), [disks snapshot](https://cloud.google.com/sdk/gcloud/reference/compute/disks/snapshot).

### Microsoft 365 (Exchange Online and the unified audit log)

```powershell
Connect-ExchangeOnline

# Is auditing on? (should be True)
Get-AdminAuditLogConfig | Format-List UnifiedAuditLogIngestionEnabled

# Everything one user did in the last 7 days
Search-UnifiedAuditLog -StartDate (Get-Date).AddDays(-7) -EndDate (Get-Date) `
  -UserIds <user@domain> -ResultSize 5000 | Export-Csv audit-user.csv -NoTypeInformation

# Mailbox tampering operations across the tenant
Search-UnifiedAuditLog -StartDate (Get-Date).AddDays(-7) -EndDate (Get-Date) `
  -Operations New-InboxRule,Set-InboxRule,UpdateInboxRules,Set-Mailbox,Add-MailboxPermission `
  -ResultSize 5000 | Export-Csv audit-mailbox-changes.csv -NoTypeInformation

# BEC checks for one mailbox: hidden inbox rules, forwarding, delegates
Get-InboxRule -Mailbox <user@domain> -IncludeHidden |
  Format-List Name,Enabled,ForwardTo,ForwardAsAttachmentTo,RedirectTo,DeleteMessage,MoveToFolder
Get-Mailbox <user@domain> | Format-List ForwardingAddress,ForwardingSmtpAddress,DeliverToMailboxAndForward
Get-MailboxPermission <user@domain> | Where-Object { $_.User -notlike 'NT AUTHORITY*' }

# Tenant-wide mail flow rules
Get-TransportRule | Format-List Name,State,Priority,Comments
```

`Search-UnifiedAuditLog` takes `-StartDate`, `-EndDate`, `-UserIds`, `-Operations`, `-RecordType`, `-IPAddresses` and `-ResultSize` ([docs](https://learn.microsoft.com/en-us/powershell/module/exchange/search-unifiedauditlog?view=exchange-ps)). Microsoft's [mailbox rule search guide](https://learn.microsoft.com/en-us/purview/audit-log-identify-mailbox-rules) covers the inbox rule operations, and other operation names are listed in [Audited activities](https://learn.microsoft.com/en-us/purview/audit-log-activities), so check the exact spelling for your scenario. Other docs: [`Get-InboxRule`](https://learn.microsoft.com/en-us/powershell/module/exchange/get-inboxrule?view=exchange-ps) (note `-IncludeHidden`), [`Get-TransportRule`](https://learn.microsoft.com/en-us/powershell/module/exchange/get-transportrule?view=exchange-ps), [`Get-AdminAuditLogConfig`](https://learn.microsoft.com/en-us/powershell/module/exchange/get-adminauditlogconfig?view=exchange-ps). Pair these with the Entra commands above for sign-in logs, MFA methods, OAuth grants and session revocation.

> **Warning:** **Do not delete inbox rules or forwarding before you export them.** Rules are evidence. Remove them during [Eradication](../4%20-%20Eradication/eradication.md), and warn finance about payment changes before the attacker notices the cleanup.

**Prefer a guided tool?** [Compass Respond](https://compass.trifident.com/respond) (early access) collects this Microsoft 365 and Entra evidence for you, builds the timeline, and proposes containment that a person must approve. See [cost, access and limits](../../playbooks/account-takeover.md#microsoft-365-shortcut-compass-respond). *Disclosure: this guide's author develops and maintains Compass, and uses Respond on Microsoft 365 incidents.*

---

## Incident timeline template

**Use when:** the incident is declared. Keep one timeline in UTC that everyone edits. Separate attacker actions from your own. Fill it in *during* the incident, even when messy, and clean it up in [Lessons Learned](../6%20-%20Lessons%20Learned/lessonslearned.md).

### Header

| Field | Value |
|---|---|
| Incident ID | |
| Incident title | |
| Severity | |
| Incident commander | |
| Declared (UTC) | |
| Current status | Detected / Scoping / Contained / Eradicating / Recovering / Monitoring / Closed |
| Timezone for source systems | |
| Last updated (UTC) and by | |

### Events

| # | Time (UTC) | Source system / local time | Event | Actor (attacker / defender / business) | System or account | Evidence reference | Confidence (logged / artifact / inferred / reported) | Added by |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-01-01 03:12 | VPN gateway, 22:12 CST | Successful VPN login for `jdoe` from 198.51.100.7 | Attacker | jdoe | `vpn-2026-01-01.log` line 4412 | Logged | A. Analyst |
| 2 | | | | | | | | |

### Decision log

| Time (UTC) | Decision | Options considered | Rationale | Decided by | Approved by | Rollback |
|---|---|---|---|---|---|---|
| | | | | | | |

### Containment action log

| Time (UTC) | Action | System / account | Performed by | Approved by | Evidence captured first? | Result | Rolled back? |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

### Evidence log (chain of custody)

| Item ID | Description | Source host / system | Collected by | Collected (UTC) | Method / tool | SHA-256 | Stored at | Transfers (who, when) |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

### Key moments to mark

Initial compromise (best estimate, with range) · first attacker activity · detection · incident declared · first containment · containment validated · root cause identified · eradication complete · recovery complete · monitoring ended · incident closed. The time between these is your [metrics](../6%20-%20Lessons%20Learned/lessonslearned.md#metrics-worth-capturing).

---

## Communication templates

**Use when:** you must tell someone something now. Fill in the brackets, keep it short, state facts, state what you do not know, and give the time of the next update. **Do not speculate about the attacker, the cause, or the data until you can prove it.** Send anything external past Legal first.

> **Warning:** **Assume the attacker can read your email and chat** if identity or mail was compromised. Use your out-of-band channel for response coordination, and keep sensitive technical details out of broad announcements.

### Who to tell, and in what order

1. **Incident team** (immediately, out-of-band channel)
2. **Incident commander and security leadership**
3. **Legal and privacy** (they own the notification clock and privilege)
4. **Executives and business owners of affected systems**
5. **IT operations and help desk** (they get the calls)
6. **HR** (insider, employee data, or employee-account cases)
7. **Insurance carrier** (policies often require prompt notice, so check yours)
8. **Law enforcement** (decision with Legal; in the US, [IC3](https://www.ic3.gov/), the FBI and CISA are the usual routes)
9. **Regulators, customers and partners** (only after Legal confirms obligations)
10. **Public statements** (Legal and Communications only)

### Legal and regulatory deadlines: ask counsel

Deadlines depend on your jurisdiction, sector, contracts and the facts. **Confirm with counsel**, who should be in the room before the clock starts. Three commonly cited examples (not a complete list, and not legal advice):

| Regime | What it says | Source |
|---|---|---|
| **GDPR Art. 33** | A controller must notify the supervisory authority of a personal data breach without undue delay and, where feasible, within **72 hours** of becoming aware, unless the breach is unlikely to result in a risk to individuals | [Article 33 text](https://gdpr-info.eu/art-33-gdpr/) |
| **US SEC (public companies), Form 8-K Item 1.05** | Disclosure of a material cybersecurity incident is generally due **4 business days** after the company determines the incident is material | [SEC press release 2023-139](https://www.sec.gov/newsroom/press-releases/2023-139) |
| **HIPAA Breach Notification Rule** | Notice to affected individuals without unreasonable delay and no later than **60 days** after discovery of a breach | [HHS](https://www.hhs.gov/hipaa/for-professionals/breach-notification/index.html) |

Also consider state breach laws, sector regulators, payment card contracts, customer contracts and cyber insurance terms. Record the time you **became aware** and the time each determination was made, because those timestamps start clocks.

### Template 1: Initial internal notification (incident team)

```
Subject: [SEC INCIDENT] <ID>: <short neutral title>: <severity>

What we know: <1 to 3 factual sentences, e.g. "Anomalous sign-ins to <system> from <country> at <time UTC>.">
What we do not know yet: <scope, cause, data involved>
Actions underway: <e.g. scoping, evidence collection>
Do NOT: reboot, reimage, delete, or log in to <affected systems>. Do not discuss in <compromised channel>.
Join: <out-of-band bridge/channel>
Incident commander: <name, phone>
Next update: <time> or sooner if things change
```

### Template 2: Executive update

```
Subject: Incident <ID> update #<n>: <date/time UTC>

Status: <Detected / Contained / Eradicating / Recovering>
Business impact: <systems/services affected, number of users, customer impact>
What we know: <facts only>
What we are doing: <3 bullets>
Decisions needed from you: <e.g. approve taking <service> offline tonight; approve outside IR support>
Notification and legal: <obligations being assessed with counsel; clocks started at <time>>
Next update: <time>
Contact: <incident commander>
```

### Template 3: Help desk and employee notice

```
Subject: <Service> is unavailable / action required

What happened: We are responding to a security issue affecting <service>. 
What you should do: <specific steps, e.g. "Do not log in to <service> until you hear from us. If you already did today, call <number>. Do not reboot your laptop.">
What you should NOT do: <e.g. do not forward suspicious messages; report them to <address/number>>
Workaround: <alternate process>
We will update you by: <time>. Need help? <phone, not email>
```

Tell the help desk separately what to say, what not to say, and where to escalate calls that sound like the attacker (for example a "user" calling to reset an MFA method).

### Template 4: Status update during recovery

```
Subject: Recovery update #<n>: <date/time>

Restored and validated: <systems>
In progress: <systems> (conditions: <dependency or test>)
Not yet started: <systems>
What changed since last update: <or "No change">
Action required from users: <or "None">
Next update: <time>   (we will send an update even if nothing has changed)
```

### Template 5: Customer or partner notice (draft only, Legal approves)

```
Subject: Notice of a security incident affecting <service/data>

On <date>, we detected <plain-language description>. We took immediate steps to <contain/secure>, engaged <outside experts if true>, and notified <law enforcement/regulators if true>.

What happened: <facts, no speculation>
What information was involved: <specific data types, or "we are still determining">
What we are doing: <actions>
What you can do: <specific steps: reset passwords, watch for phishing, enable MFA, monitor accounts>
For more information: <contact, dedicated page>

We will provide updates at <location> as we learn more.
```

### Template 6: Handoff between shifts

```
Handoff <from> to <to>, <time UTC>
Current phase and priority: 
Open tasks (owner, due): 
Actions in flight (do not interrupt): 
Evidence in progress (what is being collected, where, hashes pending): 
Known risks / things I would worry about: 
Where the timeline and decision log live: 
Next scheduled stakeholder update: 
```

### Template 7: Incident closure summary

```
Incident <ID> closure
Dates: detected <>, contained <>, eradicated <>, recovered <>, closed <>
Summary: <3 to 5 sentences, plain language>
Root cause: <or "undetermined" with explanation>
Impact: <systems, accounts, data, business, regulatory notifications made>
Residual risk accepted by: <name, date>
Follow-up: <recommendations tracked at <link>; 30/60/90-day reviews on <dates>>
Evidence retention: <location, owner, retention period (Legal approved)>
```

---

## References

- [RFC 3227: Guidelines for Evidence Collection and Archiving](https://datatracker.ietf.org/doc/html/rfc3227)
- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [CISA Federal Government Cybersecurity Incident and Vulnerability Response Playbooks](https://www.cisa.gov/resources-tools/resources/federal-government-cybersecurity-incident-and-vulnerability-response-playbooks)
- [MITRE ATT&CK](https://attack.mitre.org/)
- Joshua Wright, [*Dynamic Incident Response*](https://dynamicincidentresponse.com) (CC BY 4.0). The communication, evidence and timeline ideas are adapted from his framework and rewritten here.
- Vendor documentation linked inline: Microsoft Learn, AWS, Google Cloud, man7.org and Apple `log(1)`.

---

*Something wrong, stale or missing? [Open a PR or issue](../../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
