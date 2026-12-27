# Cryptojacking

> Use this playbook when someone is using your compute (servers, cloud accounts, containers, endpoints, browsers) to mine cryptocurrency without permission.

The mining is an annoyance. The access that let the miner in is the incident. Commodity attackers usually get in through an exposed service or a leaked key, and the same foothold can serve something worse. Treat it as an intrusion first and a performance problem second. Related: [Linux server compromise](linux-server-compromise.md), [malware](malware.md), [AWS](aws.md), [Kubernetes and containers](kubernetes-containers.md).

## Signs you have this

- Sustained high CPU or GPU use with no matching workload, loud fans, slow servers.
- A cloud bill or quota spike: new instances in regions you do not use, large GPU instances, new container clusters, serverless functions running at maximum.
- Cloud provider alerts: for example Amazon GuardDuty `CryptoCurrency:EC2/BitcoinTool.B!DNS` when an instance queries a domain tied to mining ([GuardDuty crypto findings](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_crypto.html)).
- Outbound connections to mining pools (Stratum protocol) or DNS lookups for pool domains.
- Unknown processes with miner-like names or randomized names, running from `/tmp`, `/dev/shm`, hidden directories, or user profile folders.
- New cron jobs, systemd services or timers, scheduled tasks, WMI subscriptions, or startup items.
- Containers or pods you did not deploy; exposed Docker API, Kubernetes dashboard, or Redis/Jenkins/CI servers with weak access.
- Security tools disabled, competing miners killed, or SSH keys added to `authorized_keys`.
- Browser-based mining scripts injected into your website or served from ads.

## First 60 minutes

1. **Do not just kill the process.** It is evidence, and the persistence that started it will restart it. Capture first.
2. **Identify affected systems:** hosts, VMs, containers, cloud accounts and regions, build runners. Use EDR, cloud inventory, and billing.
3. **Capture volatile evidence** on a live host (Linux commands in the Evidence table) or take a memory image and a disk snapshot.
4. **Find the initial access** before you clean: exposed service, leaked cloud key, weak password, vulnerable app, malicious package or image.
5. **In cloud,** review IAM activity for the key or role that launched the resources (see Evidence) and **preserve CloudTrail** for the window.
6. **Check for credential theft.** Capable actors often grab cloud credentials, SSH keys, and environment variables too. Assume secrets on the host are exposed.
7. **Cap the cost.** Set budget alarms and service quotas. Stop, do not terminate, new instances: stopping keeps the disks for forensics (it does lose memory, so capture first if you can).
8. **Block the mining pool destinations** at DNS and egress.
9. **Plan containment** so you cut persistence and access in one window. See [Contain](#contain).
10. **Log the timeline** for cost recovery and any provider claim.

## Evidence to collect

| Source | What it shows | How to get it | Retention caveat |
|---|---|---|---|
| Linux process and network state | Miner process, parent, connections, command line | `ps -eo pid,ppid,user,%cpu,etime,args --sort=-%cpu \| head -20`; `ss -tunap`; `ls -l /proc/<pid>/exe`; `tr '\0' ' ' < /proc/<pid>/cmdline` | Lost on reboot or kill. Copy `/proc/<pid>/exe` if the binary was deleted. |
| Persistence on Linux | How it restarts | `crontab -l -u <user>`; `/etc/cron.*`; `systemctl list-timers --all`; `~/.ssh/authorized_keys`; `/etc/ld.so.preload` | Check all users. |
| Windows process and persistence | Miner, scheduled tasks, services, WMI | `Get-Process \| Sort-Object CPU -Descending \| Select-Object -First 10`; `Get-ScheduledTask`; `Get-CimInstance Win32_Service`; `Get-CimInstance -Namespace root/subscription -ClassName __EventConsumer` | Run from a trusted IR session where possible. |
| EDR / Defender XDR | Process trees, network to pools | Advanced hunting on `DeviceNetworkEvents` and `DeviceProcessEvents` ([schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicenetworkevents-table)) | Limited window. |
| DNS and proxy logs | Pool domain lookups | Search for pool domain lists and anomalous domains | Short retention. |
| AWS CloudTrail | Who launched what, from where | `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances` (management events, last 90 days); full trail in S3 or CloudTrail Lake | Event history is 90 days for management events. Export. |
| GuardDuty and other cloud detections | Crypto findings and the affected resource | GuardDuty console or API; Microsoft Defender for Cloud; GCP Security Command Center | Findings expire per service. |
| Cloud billing and cost tools | Start time, regions, instance types | Cost Explorer, billing exports | Useful for the timeline. |
| Container and Kubernetes | Unknown images, pods, privileged settings | `docker ps -a`; `docker inspect`; `kubectl get pods -A` | Ephemeral. Snapshot. |
| Web server and site content | Browser-based mining scripts | View source, file integrity, CMS audit | Check third-party scripts and ads. |

## Scope

- **How many systems?** Miners spread. Search every host for the same process name, hash, config, and network destination.
- **What was the entry point?** Exposed management interface, vulnerable web app, weak SSH or RDP, stolen key, poisoned image, supply chain.
- **Did the attacker do more than mine?** Look for credential access, data staging, reverse shells, lateral movement, and new admin accounts. See [data breach and exfiltration](data-breach-exfiltration.md) if you find it.
- **Which cloud accounts, regions, and projects?** Attackers often use regions you do not monitor.
- **Which secrets were reachable** from the compromised host or container?
- **How long was it running?** Billing and first-seen telemetry set the window.

Pivots: file hash of the miner across EDR; the pool or wallet address in config files, which also helps link to other victims; the IAM principal that created the resources; the container image digest across the cluster; outbound connection counts per host to a single destination.

## Contain

> **Warning:** Capture first, then stop. Killing a miner before capture loses its command line, config (with wallet), and parent process. Kill the parent and the persistence too, or it respawns.

- **Isolate at the network level** (EDR isolation, security group quarantine, blocked egress), not by rebooting. A reboot clears memory evidence.
- **Cloud:** disable or restrict the compromised access key or role (deactivate, do not delete, so you keep the trail). Revoke active sessions. Apply a deny policy or service control policy for the regions and instance types the attacker used. Stop instances instead of terminating if you need disks.
- Close the entry point: remove public exposure of Docker, Kubernetes, Redis, Jenkins, and other management interfaces; restrict with allow-lists.
- Rotate credentials found on the host, including cloud keys, SSH keys, tokens, and environment secrets.
- Block pool domains and IPs at DNS and egress. This also alerts you if anything restarts.
- If you suspect more than commodity mining, avoid tipping off the attacker: remove persistence, access, and credentials in one pass.

## Eradicate

- Rebuild from known-good images wherever possible. Cleaning in place often misses rootkits (`ld.so.preload`), extra SSH keys, and cron entries.
- Remove persistence: cron jobs, systemd units and timers, scheduled tasks, WMI subscriptions, registry run keys, authorized keys, startup scripts, malicious container images and tags.
- Delete unauthorized cloud resources after evidence capture: instances, clusters, functions, IAM users and roles, access keys, security group changes.
- Patch the exploited software; fix weak or default credentials.
- Rotate all secrets that could have been read.

## Recover

- Restore from clean images and redeploy; reapply least-privilege cloud permissions.
- **Validation:** CPU and cost back to baseline; no connections to pool destinations; no unknown instances, functions, or IAM principals in any region; no matching hashes in EDR; no new persistence over a defined watch period (for example 2 weeks).
- **Monitoring:** enable GuardDuty or the equivalent, budget alarms, quota limits, and alerts on new regions and large instance types; alert on outbound traffic to pool domains; image scanning and admission control for containers; EDR on servers.
- Contact the cloud provider about billing relief. Give them your timeline.

## Notify

Confirm with counsel. Pure cryptojacking with no data access normally does not trigger privacy breach laws, but you must establish that before you say so.

- **Data breach laws:** only if personal data was accessed or acquired. Then the standard clocks apply: GDPR 72 hours after awareness ([Art. 33](https://gdpr-info.eu/art-33-gdpr/)), HIPAA 60 calendar days after discovery ([45 CFR 164 Subpart D](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D)), California 30 calendar days, New York 30 days, Texas 60 days.
- **SEC 8-K Item 1.05:** only if material; 4 business days after the determination. Large cloud bills alone rarely qualify; stolen credentials and customer impact change that.
- **NIS2 and DORA:** a significant incident affecting in-scope service availability follows NIS2 24 hour, 72 hour, one month reports ([Art. 23](https://www.nis-2-directive.com/NIS_2_Directive_Article_23.html)); DORA's 4 hour (after classification, no later than 24 hours after awareness), 72 hour, and one month cycle ([Delegated Reg. 2025/301](https://eur-lex.europa.eu/eli/reg_del/2025/301/oj/eng)).
- **CIRCIA:** not in force; CISA accepts voluntary reports at [cisa.gov/report](https://www.cisa.gov/report).
- **Cloud provider:** for abuse handling and billing relief. **Insurer:** per policy.
- **Customers:** if your service was degraded or their workloads were affected.

## Common mistakes

- Killing the process and moving on. It comes back, and you never learn how it got in.
- Terminating cloud instances and losing the disks.
- Deleting the access key instead of deactivating it, then losing the trail.
- Only checking one region.
- Ignoring the secrets on the host.
- Assuming it is harmless because it only "uses CPU."
- Reimaging one host and leaving the exposed service that let it in.
- Forgetting developer laptops, CI runners, and containers.

## References

- [MITRE ATT&CK: Resource Hijacking (T1496)](https://attack.mitre.org/techniques/T1496/)
- [AWS: GuardDuty CryptoCurrency finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_crypto.html)
- [Microsoft: DeviceNetworkEvents table](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicenetworkevents-table)
- [Microsoft Defender for Endpoint: Take response actions on a device](https://learn.microsoft.com/en-us/defender-endpoint/respond-machine-alerts)
- Related: [Data breach and exfiltration](data-breach-exfiltration.md)

---
*Something wrong, stale or missing? [Open a PR or issue](../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
