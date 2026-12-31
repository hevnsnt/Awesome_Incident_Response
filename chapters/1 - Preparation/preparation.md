# Preparation

Preparation is the phase most likely to be skipped. It usually gets attention only after a company has taken heavy losses and hired outside consultants.

> **Do not skip this phase.** Do it now. You will thank me later, when you do not need to hire me to help you respond to an incident.

Awesome Incident Response happens _before_ the incident. A rehearsed team with working logs and an approved plan can start containing an attack in minutes. An unprepared team spends that time finding out who is in charge.

Incident response is not only an IT and Security job (surprise!). A major incident is a company-wide crisis. It needs Executives, Legal, Communications, HR, Disaster Recovery, IT Operations, Development and Security. Make sure each of them knows their role and has the authority to act.

> The basic premise of incident management is to respond to an incident in a structured way. Large-scale incidents can be confusing; a structure that teams agree on beforehand can reduce chaos. Formulating rules about how to communicate and coordinate your efforts before disaster strikes allows your team to concentrate on resolving an incident when it occurs. If your team has already practiced and familiarized themselves with communication and coordination, they don’t need to worry about these factors during an incident.
>
> --  [Google, Incident Response](https://sre.google/workbook/incident-response/)

## Do these 7 things now

| # | Action | Done when |
|---|---|---|
| 1 | [Write an Incident Response Plan and exercise it](#1-develop-an-incident-response-plan-and-exercise-it) | The plan is approved and a tabletop exercise has found its gaps |
| 2 | [Log the right events](#2-ensure-you-are-logging-the-correct-events) | Critical sources reach a separate system and are kept at least 90 days |
| 3 | [Patch on a schedule](#3-regularly-update-software-and-systems) | A written policy sets deadlines by severity |
| 4 | [Assess regularly, including third parties](#4-conduct-regular-security-assessments-and-third-party-risk-reviews) | Scans, pen tests and vendor reviews are on the calendar |
| 5 | [Train staff and set up a secure channel](#5-train-employees-and-set-up-a-secure-communications-channel) | Everyone knows how to report; the response team has tested the channel |
| 6 | [Sign an IR retainer](#6-establish-partnerships) | A contract and a 24/7 phone number exist |
| 7 | [Read your cyber insurance policy](#7-understand-what-your-cyber-insurance-covers-and-does-not-cover) | You know who to call first and who may touch your systems |

---

### 1. Develop an Incident Response Plan and exercise it

Write down what you will do before you need to do it. The Incident Response Plan (IRP) is the document your team opens at 3 AM. This repo has an [IRP template](../../templates/incident-response-plan.md).

#### What the plan must contain

| Component | What to put in it |
|---|---|
| **Purpose and scope** | Goals, audience, incident types covered, and explicit exclusions |
| **Roles and responsibilities** | A named person and a deputy for each role in the next table |
| **Categorization and classification** | Severity levels, incident types, and **who has the authority to declare an incident** (as opposed to a security event) |
| **Detection and reporting** | How incidents are found (intrusion detection, log analysis, threat intelligence, user reports), how to report one, and to whom |
| **Response procedures** | Step-by-step runbooks with actions, timelines and decision criteria for triage, containment, eradication and recovery |
| **Communication and notification** | Who is told, when and how. Include templates, update frequency and escalation paths |
| **Resources and contacts** | 24/7 contact details for staff, vendors, law enforcement, your IR firm and legal counsel. Add system inventories, network diagrams and technical documentation |
| **Legal and regulatory** | Data protection laws, breach notification deadlines and evidence handling rules |
| **Training and awareness** | Who is trained on what, and how staff learn to recognize and report incidents |
| **Testing and review** | Tabletop exercises, simulations and penetration tests, plus a review after every exercise and incident |
| **Document retention** | How long you keep logs, reports and evidence, and when you dispose of them |

#### Who does what

| Role | Responsibility |
|---|---|
| **Incident Commander** | Runs the response: coordinates teams, tracks tasks, makes key decisions and updates stakeholders |
| **Security analysts** | Investigate logs, network traffic and endpoints to find the nature, scope and damage. Handle most containment and eradication |
| **Forensic investigators** | Collect, preserve and analyze evidence: disk and memory images, deleted files, how the intrusion happened |
| **IT Operations** | Repair and patch systems, keep the business running, and restore service during recovery |
| **Legal counsel** | Advises on regulatory duties, lawsuits and law enforcement contact |
| **Communications/PR** | Handles messages to employees, customers and the media |
| **Executive leadership** | The CISO or CEO decide matters that affect the whole organization or its strategy |
| **External specialists** | Threat intelligence analysts, malware analysts or an outside IR firm |
| **Human Resources** | Handles personnel matters when insiders are involved or employees are affected |

The plan is a living document. **Review it at least yearly,** and after every incident or exercise.

#### Exercise it

"Train like you fight, fight like you trained" (or something like that). Run a tabletop exercise and check that your controls work as you expect. You will find something to fix. Need a scenario? Pick one from [@badthingsdaily](https://twitter.com/badthingsdaily) that could happen to you.

> **Who decides what?** The community-contributed [Incident Role Map](https://seturange.in/incident-role-map) by Cyber Whisper maps teams and decisions across the incident, with a free self-check (CC BY 4.0). It was a draft (v0.9.1) when added, so treat it as a conversation starter.

> [**The Missing Alert**](https://granthaldenbooks.com/team-training/) — In a 15-minute SOC drill, compare when a test event occurred with when it became searchable. Decide whether two successful runs justify signing off. Includes fictional records and a facilitator key.

---

### 2. Ensure you are logging the correct events

I have worked thousands of incidents. I have never seen an organization that logged every data source that would have helped detection or response. Usually the team did not know what to log, or had not yet won budget for it.

Build a logging plan, and build logging costs into every new application, service, network and asset **before** it launches. Otherwise you will keep going back to leadership for more money. Start that conversation with executives now.

**Baseline:**
- Log your most critical systems first.
- Send logs to a **separate system**, so an attacker who owns a host cannot erase its history.
- Keep them **at least 90 days**.

The retention notes below are guidance, not mandates. Regulations may require more. For example, PCI DSS requirement 10.5.1 calls for 12 months of audit log history, with the most recent 3 months immediately available for analysis. Check your obligations with Legal.

This is not an authoritative list, but it is a good start.

| Source | Priority | Suggested retention |
|---|---|---|
| [Authentication](#authentication-active-directory-identity-providers-applications-casb) | Critical | 12 months if you can |
| [Firewalls](#firewalls) | Critical | 90 days or more |
| [Proxy, web filter and DNS](#proxy-web-filter-and-dns) | High | 90 days or more |
| [Security tools (IDS/IPS, DLP, Zeek)](#security-tools-idsips-dlp-zeek-etc) | High | 90 days or more |
| [VPN](#vpn-connections) | Critical | 12 months if you can |
| [Operating systems](#operating-system-logs) | High | 90 days or more |
| [Anti-malware and EDR](#anti-malware-and-edr) | Critical | 90 days or more |
| [Endpoint command line](#endpoint-command-line) | Critical | 90 days or more |
| [DHCP](#dhcp) | Medium | 90 days or more |
| [Email filtering](#email-filtering-and-spam-filtering) | High | 90 days or more |
| [Web and application servers](#web-servers-and-application-servers) | High | 90 days or more |
| [Cloud and on-prem servers](#servers-cloud-and-on-prem) | High | 90 days or more |

Priority is my judgment for a typical organization. Adjust it to your risk.

#### Authentication (Active Directory, identity providers, applications, CASB)
If a user logs into it, you should have that log. Most authentication systems log well by default.

- **Log:** Every successful and failed sign-in, MFA prompts and results, password resets, privileged account use, and account and group changes. Record source IP, device and location where the system provides them.
- **Why:** This is where most investigations start. It shows when an account was compromised, from where, and what it did next. It also shows which privileged accounts the attacker could reach.
- **Keep:** The longest of any source. Stolen credentials can sit unused for a long time before an attacker tries them.

#### Firewalls
If a packet can go to it, you should have a log.

- **Log:** Allowed and denied connections, inbound and outbound, with source, destination, port, protocol, bytes and timestamp. Include rule and configuration changes.
- **Why:** Shows the attacker's path in, repeated probing from one address, and large outbound transfers that suggest data theft. A baseline of normal traffic makes the abnormal stand out.
- **Keep:** At least 90 days. Outbound logs let you check later whether a newly published malicious IP address ever talked to you.

#### Proxy, web filter and DNS
If a user visits a website or resolves a DNS name, you should know who did it, when, and from which system.

- **Log:** Requested URL or domain, user, source host, timestamp, action (allowed or blocked), and bytes sent and received. Log DNS queries and answers from your resolvers.
- **Why:** Reveals phishing clicks, malware downloads, command and control traffic and unusually large uploads. Repeated attempts to reach blocked sites can point to a compromised account or an insider.
- **Keep:** At least 90 days. These logs are often the only record of the first malicious click.

#### Security tools (IDS/IPS, DLP, Zeek, etc.)
- **Log:** Alerts and the evidence behind them (rule, source, destination, payload metadata), blocked and allowed actions, and tool health and rule changes.
- **Why:** Records what your detections saw and what was targeted. Some tools respond automatically, such as blocking an address, and the logs show whether that worked. They also expose false positives so you can tune rules.
- **Keep:** At least 90 days. An alert nobody acted on today may be the first sign of an intrusion you find next month.

#### VPN connections
- **Log:** Each connection attempt (success and failure), username, source IP, assigned internal IP, start and end time, and bytes transferred.
- **Why:** Shows who got into the network, from where, and for how long. Logins from unexpected countries, very long sessions and sudden large transfers can mean a stolen account or data theft.
- **Keep:** As long as authentication logs. The VPN is a front door, and the source IP here is often your best lead on the attacker.

#### Operating system logs
OS logs are among the hardest to collect and keep, and too often exist only on the device. But having them can **prevent** an expensive, slow forensic investigation. Consider [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) for richer Windows telemetry and [syslog-ng](https://github.com/syslog-ng/syslog-ng) to forward logs to your logging solution.

- **Log:** Windows Security, System and Application logs, and Linux authentication and system logs. Capture logins (successful and failed), software and service installation, account creation and changes, and configuration changes.
- **Why:** Builds the timeline of what happened on a host, and which accounts and files were involved. Also exposes misuse of valid credentials.
- **Keep:** At least 90 days, forwarded off the host. Local logs are the first thing an attacker clears.

#### Anti-malware and EDR
Anti-malware and Endpoint Detection and Response (EDR) logs are a contested topic in IR circles. Some people ask why they need logs of what the tool blocked. I think the opposite. The endpoint agent is often your last layer, and its logs show what made it past the others. Keep them. You will need them.

- **Log:** Detections (malware name, file path, process, user), actions taken (quarantine, delete, block), agent status, and any protection that was disabled or tampered with.
- **Why:** Identifies the malware and the systems it touched, and shows what to clean up during eradication. A host that stopped reporting or lost protection is itself a lead.
- **Keep:** At least 90 days. Check how long your vendor's console retains data, and export if it is shorter.

#### Endpoint command line
Command line logs are a **goldmine** for Awesome Incident Response, and the log most often missing. When we have them, identification goes far more smoothly. Historically the answer to "do we have them?" was **never**. Over the last couple of years more EDR products have started keeping them. Thank you!

- **Log:** The full command line of every process, with parent process, user, host and time. On Windows, process creation event 4688 includes the command line only after you enable the Group Policy setting "Include command line in process creation events," which is off by default. It also requires the "Audit Process Creation" policy. Sysmon event ID 1 records process creation as well, and most EDR tools capture it natively.
- **Why:** Shows exactly what the attacker ran: commands that disable security controls, open remote connections or move data. It also exposes insiders running commands they should not.
- **Keep:** At least 90 days. Volume is high, so ask your EDR vendor how long it holds this data.

> **Warning:** Command lines can contain passwords and tokens that users type. Restrict who can read these logs.

#### DHCP
- **Log:** Each lease: IP address, MAC address, hostname, and lease start and end time.
- **Why:** Alerts name IP addresses, but addresses move. DHCP maps an address at a given time to a device. It also helps find rogue devices and spot unusual bursts of requests.
- **Keep:** At least 90 days. If you cannot map an old IP address to a device, the rest of your logs lose value.

#### Email filtering and spam filtering
- **Log:** For each message: sender, recipients, subject, message ID, timestamp, attachment and URL verdicts, the action taken (delivered, quarantined, blocked), and later removals or user reports.
- **Why:** Phishing is a common way in. These logs show who received a malicious email, who else got the same campaign, and whether it was delivered. They also show why a campaign got through your filter.
- **Keep:** At least 90 days. Your email platform may purge message trace data sooner, so check and export.

#### Web servers and application servers
- **Log:** Every request (client IP, method, URL, status code, user agent, referrer, bytes), application errors, authentication events and admin actions. Capture the real client IP when a load balancer or CDN sits in front.
- **Why:** Shows attacks such as SQL injection and cross-site scripting, what the attacker accessed, and repeated login attempts. Bursts of errors can reveal an attack in progress or a flaw to patch. Traffic spikes can point to a denial of service.
- **Keep:** At least 90 days. Compromises of internet-facing servers are often found late.

#### Servers (cloud and on-prem)
- **Log:** Access attempts and logins, user and process activity, configuration changes and resource usage (CPU, memory, network). For cloud, include control plane audit logs (who created, changed or deleted resources), and turn on any logging that is off by default.
- **Why:** Reveals unauthorized access, unapproved configuration changes, and compromised servers running a malicious workload, which often appear as unexpected resource spikes.
- **Keep:** At least 90 days. Check your provider's default retention, because cloud audit logs may be kept for a limited time unless you export them.

---

### 3. Regularly update software and systems

Patch everything: operating systems, applications and every device on the network. Write a policy with **deadlines for Critical, High, Medium and Low severity patches** and a documented exception process. Use asset tracking and your regular assessments to check that it works.

[Brian Krebs](https://krebsonsecurity.com/2011/05/krebss-3-basic-rules-for-online-safety/) wrote "Krebs’s 3 Basic Rules for Online Safety" in 2011. They still hold:

- If you didn’t go looking for it, don’t install it.
- If you installed it, update it.
- If you no longer need it, remove it.

This guide does not cover vulnerability management in detail. A solid process for finding vulnerabilities, deploying updates and testing them is the surest way to rarely need your incident response plan.

---

### 4. Conduct regular security assessments and third-party risk reviews

Assessments find weaknesses before attackers do.

| Activity | Minimum frequency |
|---|---|
| Vulnerability scanning | Monthly, with every asset scanned at least once a quarter |
| Penetration testing | Yearly |
| Security audit | As your compliance requirements dictate |

This is not the Awesome Vulnerability Management plan, so I will spare you the details. If you want less reactive incident response, patch your systems and test them often.

#### Third-party risk

Over the past couple of years, a high share of the incidents I have worked began when a third party lost control of "our" data on "their" systems. You can build the most secure environment and still work an incident because a vendor did not.

- **Know who holds what.** Keep an inventory of which vendors have your data or access to your network. It shortens the time to find where an incident began.
- **Hold critical vendors to your standard.** Cloud providers qualify, and so do law firms, accountants, building management and similar firms (yikes).
- **Put notification terms in contracts.** Require vendors to tell you quickly when they have an incident.

---

### 5. Train employees and set up a secure communications channel

#### Train people

- **All employees:** how to recognize and report a security incident, and why data privacy matters. This raises awareness and prevents incidents.
- **Response team members:** their specific roles from the plan in step 1.

#### Choose a secure channel

In the early phase of an incident, **do not use corporate messaging.** An attacker may be reading it. I recommend [Signal](https://signal.org).

1. Have every Incident Response Team member install it and test it now.
2. When an incident starts, create a new group chat with a codename related to the incident.
3. Set messages to delete after 1 week.

Early in an incident you rarely know the full scope, and people make mistakes. This protects against the threat actor gaining inside information, and against legal discovery of those early messages.

> **Warning:** Check with Legal before you enable disappearing messages. They may conflict with your duty to preserve records during litigation or an investigation.

---

### 6. Establish partnerships

Outside experts add capacity and skill when you need them most. Set up an **Incident Response retainer** with an IR firm now. Finding help in the middle of an incident can be very hard, and sometimes it takes months to line up the right people.

Before you sign, **read your cyber insurance policy** (next step). Your insurer may require you to use its approved firms.

---

### 7. Understand what your Cyber Insurance Covers (and does not cover)

Most incident responders are technical. Awesome Incident Responders know a cyber incident is a company risk, so they read the policy before they need it.

I have been part of several incidents where the "boots on the ground" team had to stop all response actions, because the insurer required its own IR team to do the work. Knowing that beforehand would have cut rework and shortened time to mitigation.

> **Warning:** Some policies limit who may respond, require notice within a set time, or both. Check the terms and call your broker now, not during the incident.

#### Questions to answer today

| Topic | Ask |
|---|---|
| **Response services** | Does the policy include IR, forensics, legal and PR support? Who provides them? |
| **Approved vendors** | Must you use the insurer's panel of firms? Can your retainer firm be added? |
| **Notification** | Who do you call first, and by when? What is the 24/7 number? |
| **Financial coverage** | Are response costs, legal fees, regulatory fines, breach notification, credit monitoring, PR and lawsuits covered? What are the limits and exclusions? |
| **Contractual duties** | Do customer or partner contracts require specific coverage? Does your policy meet it? |
| **Gaps** | Which risks stay with you? Do you need more controls or supplemental coverage? |

Put the answers, the insurer's hotline and your policy number in the Resources and Contacts section of your IRP.

---

*Something wrong, stale or missing? [Open a PR or issue](../../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
