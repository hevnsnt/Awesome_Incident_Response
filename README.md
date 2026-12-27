# Awesome Incident Response [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
<img align="right" src="./images/awesome-incident-response.png" width="200" alt="Awesome Incident Response" title="Awesome Incident Response">

**A free, practical guide for the person on call when the breach happens.** It has 30 playbooks, a six-phase response guide, cheat sheets and an IR plan template. Each one is written to be used under pressure, by security leaders, analysts and [digital forensics and incident response (DFIR)](http://www.acronymfinder.com/Digital-Forensics%2c-Incident-Response-%28DFIR%29.html) teams.

**Under attack now?** Go to [Having an incident right now?](#having-an-incident-right-now), then open your [playbook](#playbooks-by-incident-type).

**Quiet day?** Do the [7 preparation steps](#preparation) this week. They decide how your worst day goes.

This page is the short version: each phase gets the actions that matter, and a **Read More** link leads to the full chapter. Pull requests are welcome.

[-Bill (hevnsnt)](./author.md)

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/Awesome-Incident-Response-Logo-Darkmode.png">
  <img alt="Text changing depending on mode. Light: 'Awesome Incident Response Logo' Dark: 'Awesome Incident Response Logo'" src="./images/Awesome-Incident-Response-Logo.png">
</picture>
</p>

## Contents
- [Having an incident right now?](#having-an-incident-right-now)
- [Playbooks by incident type](#playbooks-by-incident-type)
- [Preparation](#preparation)
- [Identification](#identification)
- [Containment](#containment)
- [Eradication](#eradication)
- [Recovery](#recovery)
- [Lessons Learned](#lessons-learned)
- [Cheat Sheets](./chapters/7%20-%20Cheat%20Sheets/index.md)
- [Incident Response Plan Template](./templates/incident-response-plan.md)
- [Tools Index](#tools-index)
- [Keep this guide awesome](#keep-this-guide-awesome)

---

## Having an incident right now?

> **Warning:** Do not power off, wipe or reimage anything yet. Powering off destroys memory evidence, and a wipe destroys everything else. **Isolate the system from the network instead.**

1. **Isolate affected systems from the network.** Unplug the cable or use your EDR's isolate function. Do not power off.
2. **Move the response off channels the attacker may read.** Treat corporate email and chat as compromised until shown otherwise.
3. **Name one Incident Commander** and start a timestamped log in UTC.
4. **Call legal counsel and your cyber insurer early.** Notification clocks may already be running, and your policy may dictate who can respond.
5. **Open the matching [playbook](#playbooks-by-incident-type)** and work its "First 60 minutes" list.

Not sure what you are dealing with? Start with [Identification](#identification). The [Cheat Sheets](./chapters/7%20-%20Cheat%20Sheets/index.md) have triage commands, a timeline template and communication templates.

---

## Playbooks by incident type

Each playbook has the same sections: Signs, First 60 minutes, Evidence, Scope, Contain, Eradicate, Recover, Notify, Common mistakes and References.

| Category | Playbooks |
|---|---|
| **Identity and email** | [Account takeover](./playbooks/account-takeover.md) · [Phishing](./playbooks/phishing.md) · [Business email compromise](./playbooks/business-email-compromise.md) · [Active Directory and Entra ID](./playbooks/active-directory-entra-compromise.md) · [Deepfake and social engineering](./playbooks/deepfake-social-engineering.md) |
| **Cloud, SaaS and DevOps** | [AWS](./playbooks/aws.md) · [Azure](./playbooks/azure.md) · [Google Cloud](./playbooks/gcp.md) · [SaaS and OAuth abuse](./playbooks/saas-oauth-abuse.md) · [Kubernetes and containers](./playbooks/kubernetes-containers.md) · [Leaked secrets and CI/CD](./playbooks/leaked-secrets-and-cicd.md) · [Cryptojacking](./playbooks/cryptojacking.md) |
| **Network** | [Network intrusion, lateral movement and C2](./playbooks/network-intrusion.md) · [DDoS](./playbooks/ddos.md) · [Edge devices and zero-days](./playbooks/zero-day-edge-device-exploitation.md) · [DNS and domain hijacking](./playbooks/dns-and-domain-hijacking.md) · [Wireless and rogue devices](./playbooks/wireless-and-rogue-devices.md) |
| **Endpoint, server and application** | [Ransomware](./playbooks/ransomware.md) · [Malware](./playbooks/malware.md) · [Linux server](./playbooks/linux-server-compromise.md) · [Web application](./playbooks/web-application-compromise.md) · [RMM tool abuse](./playbooks/rmm-abuse.md) |
| **Data** | [Data breach and exfiltration](./playbooks/data-breach-exfiltration.md) · [Extortion without encryption](./playbooks/extortion-without-encryption.md) |
| **People, third party and physical** | [Insider threat](./playbooks/insider-threat.md) · [Supply chain and third party](./playbooks/supply-chain-third-party.md) · [Lost or stolen device and mobile](./playbooks/lost-stolen-device-and-mobile.md) · [Physical security](./playbooks/physical-security.md) |
| **Specialty** | [OT and ICS](./playbooks/ot-ics.md) · [AI and LLM systems](./playbooks/ai-and-llm-systems.md) |

---

## The response loop

The phases are numbered, but real incidents do not move in a straight line. New evidence sends you back: you scope, contain and eradicate, learn something, then scope again. Joshua Wright describes this well in the free book [Dynamic Incident Response](https://dynamicincidentresponse.com) (CC BY 4.0), and parts of this guide build on his work.

```mermaid
flowchart LR
  P[1 Preparation] --> I[2 Identification]
  I --> C[3 Containment]
  C --> E[4 Eradication]
  E --> R[5 Recovery]
  R --> L[6 Lessons Learned]
  E -. new evidence .-> I
  R -. attacker returns .-> C
  L -. improve .-> P
```

---
## Preparation
Preparation is the phase most likely to be skipped. It usually gets attention only after a company has taken heavy losses and hired outside consultants.

> **Do not skip this phase.** Do it now. You will thank me later, when you do not need to hire me to help you respond to an incident.

Awesome Incident Response happens _before_ the incident. Preparing lets you limit the damage and start the response fast. Also, you will look like a hero.

> The basic premise of incident management is to respond to an incident in a structured way. Large-scale incidents can be confusing; a structure that teams agree on beforehand can reduce chaos. Formulating rules about how to communicate and coordinate your efforts before disaster strikes allows your team to concentrate on resolving an incident when it occurs. If your team has already practiced and familiarized themselves with communication and coordination, they don’t need to worry about these factors during an incident.
>
> --  [Google, Incident Response](https://sre.google/workbook/incident-response/)

This is not only an IT and Security job (surprise!). A major incident is a company-wide crisis. It needs Executives, Legal, Communications, HR, Disaster Recovery, IT Operations, Development and Security. Make sure each of them knows their role and has the authority to act.

### Do these 7 things now

### 1. Develop an Incident Response Plan and exercise it

Write the plan your team will open at 3 AM: roles, severity levels, who can declare an incident, contacts, and notification duties. The [Preparation Chapter](./chapters/1%20-%20Preparation/preparation.md#1-develop-an-incident-response-plan-and-exercise-it) lists what to include, and there is an [IRP template](./templates/incident-response-plan.md).

Then exercise it. "Train like you fight, fight like you trained" (or something like that). Run a tabletop exercise (TTX) and check that your controls work as you expect. You will find something to fix. Need a scenario? Pick one from [@badthingsdaily](https://twitter.com/badthingsdaily) that could happen to you.

### 2. Ensure you are logging the correct events

I have worked thousands of incidents. I have never seen an organization that logged every data source that would have helped detection or response. Usually the team did not know what to log, or had not yet won budget for it.

Build logging costs into every new application, service, network and asset **before** it launches, so you do not keep going back to leadership for more money. Start that conversation with executives now.

**Baseline:** log your most critical systems, send the logs to a **separate system**, and keep them **at least 90 days**. The Logging section of the [Preparation Chapter](./chapters/1%20-%20Preparation/preparation.md#2-ensure-you-are-logging-the-correct-events) covers each log source.

### 3. Regularly update software and systems

Patch operating systems, applications and every device on the network. Write a policy with **deadlines for Critical, High, Medium and Low severity patches** and a documented exception process. Use asset tracking and your regular assessments to check that it works. I do not go deep on vulnerability management here, but a solid patching process is the surest way to rarely need your incident response plan.

### 4. Conduct regular security assessments and third-party risk reviews

- Run vulnerability scans monthly, and scan every asset at least once a quarter.
- Run a penetration test at least yearly.
- Know **who has what data and access.** Over the past couple of years, a high share of the incidents I worked began when a third party lost control of "our" data on "their" systems. You can build the most secure environment and still work an incident because a vendor did not. Hold vendors with critical data to your standard. That includes cloud providers, and also law firms, accountants and building management (yikes).

### 5. Train employees and set up a secure communications channel

- **Train everyone** to recognize and report security incidents, and train response team members on their specific roles.
- **Pick a secure channel before you need one.** In the early phase of an incident, do not use corporate messaging. I recommend [Signal](https://signal.org). Have every response team member install it and test it. When an incident starts, create a group chat with a codename and set messages to delete after 1 week. Early on you rarely know the full scope, and people make mistakes. This limits what the attacker can learn from you and what legal discovery can see.

> **Warning:** Check with your legal team before you enable disappearing messages.

### 6. Establish partnerships

Sign an **Incident Response retainer** with an IR firm now. Getting help in the middle of an incident can be very hard, and sometimes it takes months to line up the right people. Read your cyber insurance policy first, because it may limit which firms you can use.

### 7. Understand what your Cyber Insurance covers (and does not cover)

A cyber incident is a company risk, not only a technical one. I have been part of several incidents where the "boots on the ground" team had to stop all response actions, because the insurer required its own IR team to do the work. Knowing that beforehand would have cut rework and shortened time to mitigation. Find out what your policy covers, who you must call first, and whether that call has a deadline. The [Preparation Chapter](./chapters/1%20-%20Preparation/preparation.md#7-understand-what-your-cyber-insurance-covers-and-does-not-cover) has the questions to ask.

---

## Identification
Before you _declare_ an incident, work out the severity and impact of a security _event_. Identification is more than monitoring. It is the work of finding every Indicator of Compromise (IOC) for the incident at hand.

You need evidence for that. When did this happen? How many systems are affected? Was anything stolen or destroyed? Good logging answers these questions, and the Logging section of the [Preparation Chapter](./chapters/1%20-%20Preparation/preparation.md#2-ensure-you-are-logging-the-correct-events) lists what to collect. Without logs, you are flying blind.

Take 6 steps to turn a confusing alert into actionable intelligence:

### 1. Acknowledge and validate the initial alert
Alerts come from anywhere: a SIEM, an EDR tool flagging a suspicious process, a user reporting a strange email, even a call from the FBI. One alert is rarely enough to declare an incident. Check it against other data. Does the network alert match endpoint process logs? Does the "impossible travel" alert make sense given the user's calendar? This filter removes false positives so the Computer Security Incident Response Team (CSIRT) can focus on real threats.

### 2. Establish situational awareness
Once an event is validated, the Incident Commander answers the 5 W's:

* **Who?** Which accounts are compromised? Who is the adversary?
* **What?** Which systems, applications and data are affected? What kind of attack is it (malware, data theft, etc.)?
* **When?** What is the timeline? When did the first compromise occur?
* **Where?** Where is the activity? Is it contained or spreading? On-prem or in the cloud?
* **How?** What was the entry point? Which tools and techniques are in use?

Every strategic decision that follows rests on these answers.

### 3. Determine the severity and impact
A malware infection on a non-critical workstation is not a domain controller compromise. Use the Incident Classification Matrix from your Incident Response Plan to match the response to the risk. Rate three things:

* **Functional impact:** what is broken?
* **Information impact:** what data is at risk?
* **Recoverability:** how hard is it to fix?

Then assign a level: Critical, High, Medium or Low. The level decides who gets called, how fast you move and what resources you mobilize.

### 4. Correlate, correlate, correlate
Never trust a single data point. One alert is a breadcrumb, not the whole trail. Collect and review every log that may be relevant, then pivot: start with one piece of data and use it to find the next. Say a suspicious VPN login led you to a compromised account. That is your starting point.

* **Pivot from the connection:** What else did the attacker's source IP do? Pull firewall, proxy and DNS logs for that IP around the time of the login. Did it reach for a high-value server or resolve a known malicious domain?
* **Pivot from the identity:** What else can that account reach? Query your identity system for its permissions and group memberships. This sets your potential blast radius and shows where to hunt for lateral movement.
* **Pivot from the endpoint:** What happened on the machine they logged into? Check EDR and local logs for new processes, suspicious command lines or registry changes in the moments after the login.

Combining network, host and identity data turns one low-confidence alert into a well-understood incident.

### 5. Start the clock and document everything
When you begin investigating, start a timeline and open a case in your tracking system. Timestamp every action, every piece of evidence and every person contacted. This is not busywork. The log feeds the post-incident review, keeps leadership informed, and, if the incident leads to legal action, is your most valuable record. Details vanish in the chaos of a response. Write. It. Down.

### 6. Escalate according to the plan
The Security Operations Center (SOC) can handle a Low severity incident. A Medium needs the full CSIRT. A High or Critical needs the heavy hitters. Your IRP's escalation procedures say when to notify the CISO, when to bring in Legal and HR, and when to put PR on standby. Following them is not optional. It saves the Incident Commander from making those calls under pressure, and it gets the right people involved at the right time.

Read More on the [Identification Chapter](./chapters/2%20-%20Identification/identification.md)

---

## Containment
Stop the bleeding without destroying evidence or tipping your hand before you understand the scope.

1. **Decide the strategy.** Isolate now, or watch briefly while you finish scoping? Business risk decides, and someone with authority owns the call.
2. **Preserve first.** Capture memory and volatile data before you change a system.
3. **Isolate at every layer:** host, network, identity (accounts, sessions, tokens) and cloud (keys, roles, security groups).
4. **Coordinate the cut.** Containing 3 of 5 footholds teaches the attacker what you can see.
5. **Verify it worked,** then keep watching.

Read More on the [Containment Chapter](./chapters/3%20-%20Containment/containment.md)

---

## Eradication
Remove every way back in, not just the malware you noticed.

1. **Find the root cause** before you declare anything clean.
2. **Hunt persistence:** accounts, scheduled tasks, services, web shells, OAuth apps, mail rules, cloud roles and keys.
3. **Rotate credentials in order,** starting with the systems that issue trust (identity and key management).
4. **Rebuild from known-good** when you cannot prove a system is clean.
5. **Close the door they used,** then look for the same hole everywhere else.

Read More on the [Eradication Chapter](./chapters/4%20-%20Eradication/eradication.md)

---

## Recovery
Restore the business in a controlled way. Companies often rush here before containment and eradication are complete, and end up responding twice. Do not make this mistake.

1. **Restore by business priority,** from backups you have checked for the attacker.
2. **Define "good" before you reconnect:** patched, hardened, credentials rotated, logging on.
3. **Bring systems back in stages** with heightened monitoring.
4. **Set exit criteria** so the incident ends on purpose, not by exhaustion.

Read More on the [Recovery Chapter](./chapters/5%20-%20Recovery/recovery.md)

---

## Lessons Learned
The cheapest security improvements you will ever find are sitting in your last incident.

1. **Hold a blameless review** within 2 weeks, while memories are fresh.
2. **Ask what slowed you down:** detection, access, logs, decisions or communication.
3. **Give every action an owner and a date,** and track them to closure.
4. **Feed it back** into your plan, detections, playbooks and tabletop exercises.

Read More on the [Lessons Learned Chapter](./chapters/6%20-%20Lessons%20Learned/lessonslearned.md)

---

## Tools Index
Tools and resources for incident responders, grouped by task: [Tools Index](./tools.md)

---

## Keep this guide awesome

Incident response changes constantly. Attackers move, portals get renamed, log retention changes and regulators publish new deadlines. **A stale playbook is worse than no playbook, because people trust it at 3 AM.**

Help keep it current:

- Found a dead link, a broken command or an outdated deadline? [Open an issue](https://github.com/hevnsnt/Awesome_Incident_Response/issues).
- Learned something the hard way? Send a pull request. Your lesson may save someone else's weekend.
- Used a playbook during an incident or exercise? Tell us what was missing, **without any sensitive details**.

See [CONTRIBUTING.md](./CONTRIBUTING.md) to get started.

### Support the project
If you think a community-driven, open-source, validated incident response resource is worth having, please consider sponsoring it. Every contribution goes 100% to supporting this project. Use the sponsor button below or the right sidebar.

[![](https://img.shields.io/github/sponsors/hevnsnt?label=Sponsor&logo=GitHub)](https://github.com/sponsors/hevnsnt)

*This guide is a starting point, not legal advice. Test commands before you need them, and confirm notification obligations with counsel.*
