# Awesome Incident Response [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
<img align="right" src="./images/awesome-incident-response.png" width="200" alt="Awesome Incident Response" title="Awesome Incident Response">
Welcome to "Awesome Incident Response," the ultimate open-source repository designed to simplify and guide you through the intricate world of incident response! Whether you're a seasoned cybersecurity professional or an aspiring enthusiast, this comprehensive collection of resources and tutorials will equip you with the knowledge and skills to effectively handle and mitigate security incidents. These strategies were developed with several decades of incident response experience and should guide you well through any type of cybersecurity incident. 
<br /><br />

**Using this Guide:**

The main page (this page) should be considered the consolidated aka the "For Dummies" version of the Awesome Incident Response guide. Each phase of Awesome Incident Response is described and gives you the best practices needed for an efficient and effective response.  But if you want more detail, or need additional guidance, each section will have a [Read More] that will go more in depth.

This curated list of tools and resources is aimed at helping security leaders, analysts, and [DFIR](http://www.acronymfinder.com/Digital-Forensics%2c-Incident-Response-%28DFIR%29.html) teams, and is always a work in progress. I hope you find this valuable, and as always Pull requests are encouraged and appreciated!


[-Bill (hevnsnt)](https://github.com/hevnsnt/Awesome_Incident_Response/blob/main/author.md)

---
**FUNDING:** 

If you believe that a community driven, open-sourced, and validated "Awesome Incident Response" resource is valuable for the internet to reference, please consider supporting this project. You can find more information for supporting the project in the right-sidebar, or by clicking the sponsor button below.  Anything you contribute is greatly appreciated and goes 100% to supporting this project!

[![](https://img.shields.io/github/sponsors/hevnsnt?label=Sponsor&logo=GitHub)](https://github.com/sponsors/hevnsnt)  

---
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

1. **Do not power off, wipe or reimage anything yet.** Isolate it from the network instead, so the evidence survives.
2. **Move the response off channels the attacker may read.** Treat corporate email and chat as compromised until shown otherwise.
3. **Name one Incident Commander** and start a timestamped log (UTC).
4. **Call legal counsel and your cyber insurer early.** Notification clocks may already be running, and your policy may dictate who can respond.
5. **Open the matching playbook below** and work its "First 60 minutes" list.

The [Cheat Sheets](./chapters/7%20-%20Cheat%20Sheets/index.md) have triage commands, a timeline template and communication templates.

---

## Playbooks by incident type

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
Oh preparation, the most likely of all steps to be skipped, and only gets attention after the company suffered substantial losses and had to hire external consultants.

**DO NOT SKIP THIS STEP**

**Please, do it now. You will thank me later when you do not need to hire me to help you respond to an incident.**

Awesome Incident Response happens _BEFORE_ an incident occurs. Preparation is EASY AND FUN. By preparing before a crisis occurs, you can minimize impact and ensure a quick response when faced with an attack. 
Also, you will look like a super hero!

> The basic premise of incident management is to respond to an incident in a structured way. Large-scale incidents can be confusing; a structure that teams agree on beforehand can reduce chaos. Formulating rules about how to communicate and coordinate your efforts before disaster strikes allows your team to concentrate on resolving an incident when it occurs. If your team has already practiced and familiarized themselves with communication and coordination, they don’t need to worry about these factors during an incident.
> 
> --  [Google, Incident Response](https://sre.google/workbook/incident-response/)

Awesome Incident Response requires a collaboration across multiple teams, this is not only for IT & Security (surprise!). Any major cyber-incident is a Company-wide crisis, and will require support from Executives, Legal, Communications, HR, Disaster Recovery, IT Operations, Development, and Security. Make sure these people know their role during an incident, and have the authority to act.
This section describes how to ensure that you have the right people, capabilities, authorities, and processes in place in order to effectively respond to a crisis. 
Then we will discuss how to test your IR capability to validate that everything is working as expected.

### Do these 7 things now to greatly improve your ability to respond to any cyber crisis:

### 1. Develop an Incident Response Plan and exercise it:

Your company should have a comprehensive plan in place that outlines the steps to be taken in the event of a cyber attack or breach. An Awesome Incident Response Plan (IRP) should cover several key components to ensure an effective and coordinated response to cyber incidents. The Incident Response Plan section of the [Preparation Chapter](./chapters/1%20-%20Preparation/preparation.md#1-develop-an-incident-response-plan-and-exercise-it) goes into much more detail of what should be included in your Awesome Incident Response Plan (IRP)

After you have a plan, Exercise it!  There is a saying "Train like you fight, Fight like you trained" (or something like that). Run a table top exercise and validate the controls you put into place are working as you expected! Trust me you will find something that needs some adjustment.  Need a place to start for a TTX idea? Go visit [@badthingsdaily](https://twitter.com/badthingsdaily) and pick something that might happen to you!

### 2. Ensure you are logging the correct events:

I have worked thousands of incidents, and I have never seen an organization that is logging all the data sources that would have been extremely helpful for the detection and/or response. Often this is because they simply do not know what to log, or a logging solution is something they have not tackled (or received expense approval for) yet. Having a logging plan is essential, as a security leader you can’t keep going back to get more budget as new applications, services, networks, or assets are introduced to your environment. These costs need to be built into the project BEFORE it was implemented, start that understanding at an executive level now. At the very basic level, you need to be logging the most critical areas of your environment, and these logs should be located on a separate system and retained for at least 90 days. For a indepth discussion about logging, see the Logging section of the [Preparation Chapter](./chapters/1%20-%20Preparation/preparation.md#2-ensure-you-are-logging-the-correct-events)

### 3. Regularly update software and systems: 

Keeping all software and systems up-to-date with the latest security patches and upgrades is essential. This includes not just operating systems, but also any applications and devices connected to the network. There should be a documented policy stating timelines for Critical, High, Medium, and Low severity software patches, with a documented exception process. Leverage asset tracking systems and your regular security assessments to validate that this process is working as intended. While I don't go into great detail in this guide, having a process for identifying vulnerabilities, deploying software updates, and regularly testing will go a long way to never having to leverage your incident response plan.


### 4. Conduct regular security assessments, and Third Party Risk Reviews:

Regular security assessments can help identify vulnerabilities in your systems before they are exploited. This can include regular penetration testing, vulnerability scans, and security audits. At the least, Vulnerability Scanning should happen monthly, with each asset on your network being scanned at least once every quarter. Penetration testing should occur at least yearly.

This isn't the Awesome Vulnerability Management plan, so I will spare you the details. But if you want less incident response (reactive) and are looking for a proactive solution, well please patch your systems, and test them often.

Over the past couple of years, a high percentage of the incidents I have worked were because a third-party had lost control of "our" data on "their" systems. You can build the most secure environment and still be working an incident response because a vendor of yours .... didn't. Knowing WHO has WHAT data and access can greatly reduce the time to identify where a security incident originated. If you have extremely critical (or secret) data residing at a 3rd party, ensure that their standards meet yours.  Of course Cloud providers meet this criteria, but expand your thinking to include Law Firms, Accounting, Building Management, etc. (yikes)


### 5. Train employees and setup a Secure Communications Channel:

As it pertains to Awesome Incident Response, you need to train your employees how to report security incidents, and train those individuals that have a an incident response responsibility (listed above) on their specific roles. I am trying to keep this guide focused on IR, but regular training for all employees on cybersecurity best practices and the importance of data privacy is crucial. This will not only raise awareness about potential risks, but also help prevent incidents from happening in the first place.

Now would be a good time to identify a secure messaging channel, it is my recommendation that during the initial phases of an incident, to not use any corporate messaging solutions.  I recommend [Signal](https://signal.org). Have every person identified as an Incident Response Team member ensure it is installed and tested. When you have an incident, create a new group chat with a codename related to the incident, and have the messages delete after 1 week. Often as the incident is spinning up, you are not confident on the full scope of the incident, and mistakes are made. Taking these actions will protect against the threat actor having inside information and legal discovery activities, but check with your legal team before you do this.


### 6. Establish partnerships:

Establishing partnerships with outside experts, such as cybersecurity firms or incident response teams, can provide additional support and expertise in the event of a crisis. Having these relationships in place before an incident occurs can help ensure a rapid and effective response. Right now is a good time to setup an Incident Response Retainer with an IR Firm. It can be exceedingly difficult to retain help during an incident (sometimes it can take months to get the right resources), so the sooner you have that done the better. But before you do this, please make sure you understand what your Cyber Insurance covers (and does not cover).


### 7. Understand what your Cyber Insurance Covers (and does not cover):
Most incident responders are technical, Awesome Incident Responders understand that a cyber incident is a Company risk. Therefore, knowing what your cyber insurance covers helps you align your incident response planning accordingly. It allows you to understand the resources and services available through your policy, such as access to incident response teams, forensic investigations, legal support, and public relations assistance. I have been a part of several incidents, where the "boots on ground" team had to stop all incident response actions, because the Cyber Insurance required their IR team to perform all actions. Knowing this prior to an incident would have helped dramatically, reduced re-work, and shortened the timeline to mitigation. This understanding ensures that your incident response plan considers the available coverage and leverages the insurance-provided resources effectively. The [Preparation Chapter](./chapters/1%20-%20Preparation/preparation.md#7-understand-what-your-cyber-insurance-covers-and-does-not-cover) goes into more detail on understanding your Cyber Insurance Provider.

---

## Identification
Before we _declare_ an incident, we need to identify the severity and impact of a security _event_. This section describes the best practices for building an effective Cyber Defense team, to ensure you are correctly monitoring the _correct things_ in your environment to quickly detect events as they occur in your environment. That said, Identification is much more than monitoring, I like to think of it as identifying all of the "Indicators of Compromise" as it pertains to the incident at hand.

Being able to fully understand the scope of a security incident, we need evidence to review. When did this happen? How long ago? How many systems are impacted? Was anything exfiltrated/destroyed? Who did this?.  All of these can be answered with an Awesome Logging strategy.  The logging section of the [Preparation Chapter](./chapters/1%20-%20Preparation/preparation.md#2-ensure-you-are-logging-the-correct-events) is a good starting point of systems that should be logged.

The core of Identification is triage and investigation. It's the process of taking a single indicator—an alert, a weird log entry—and building a complete picture of what's happening. This is where all that hard work you did in the Preparation phase pays off. Remember that Awesome Logging strategy we talked about? This is its time to shine. Without good data, you're flying blind. With it, you can start answering the critical questions every incident commander needs to know: Who is the attacker? What systems are they on? When did they get in? Where have they been? How did they do it? And why are they targeting us? Answering these questions quickly and accurately is the difference between a controlled response and pure chaos.

Do these 6 things to turn a confusing alert into actionable intelligence:

### 1. Acknowledge and Validate the Initial Alert: 
Detection can come from anywhere: a SIEM alert, an EDR tool flagging a suspicious process, a user reporting a weird email, or even a call from the FBI. The first step is to acknowledge the signal and begin the validation process. A single alert is rarely enough to declare an incident. Your first responders, often the SOC, need to perform initial validation by correlating the alert with other data sources. Does that network alert match up with endpoint process logs? Does that "impossible travel" alert make sense given the user's calendar? This initial filter is crucial to weed out the false positives so the CSIRT can focus on real threats.   

### 2. Establish Situational Awareness: 
Answer the 5 W's: Once an event is validated, the Incident Commander's primary goal is to establish situational awareness. This is the detective work. You need to immediately start answering the fundamental investigative questions :  

* **Who?** Which user accounts are compromised? Who is the adversary?
* **What?** What systems, applications, and data are affected? What is the nature of the attack (malware, data theft, etc.)?
* **When?** What's the timeline? When did the initial compromise occur?
* **Where?** Where in the network is the activity? Is it contained or spreading? On-prem or in the cloud?
* **How?** What was the entry point? What tools and techniques are being used?

The answers to these questions form the foundation for every strategic decision you'll make next.

### 3. Determine the Severity and Impact: 
Not all incidents are created equal. A single malware infection on a non-critical workstation is not the same as a domain controller compromise. You must use a formal process to classify the incident's severity, ensuring the response is proportional to the risk. This is where the Incident Classification Matrix from your Incident Response Plan comes into play. By evaluating the functional impact (what's broken?), the information impact (what data is at risk?), and the recoverability (how hard is it to fix?), you can assign a severity level—like Critical, High, Medium, or Low. This classification dictates everything that follows: who gets called, how fast you need to move, and what resources are mobilized.  

### 4. Correlate, Correlate, Correlate!: 
Never trust a single data point. A single alert is just a breadcrumb; it's not the whole trail. An Awesome Incident Response relies on building a case from multiple, corroborating pieces of evidence. This is where you leverage the full spectrum of logs you so diligently set up in the Preparation phase. Your job as the incident commander is to identify, obtain, and review all logs that may be relevant to the investigation.  

Think of it as pivoting. You start with one piece of data and use it to find the next. Discovered a compromised user account from a suspicious VPN login? That's your starting point.

* **Pivot from the connection:** What else did that attacker's source IP do? Pull the firewall, proxy, and DNS logs for that IP address at the time of the login. Did they immediately try to connect to a high-value server or resolve a known malicious domain?   
* **Pivot from the identity:** What other systems could that user account access? Query your identity management systems to understand the user's permissions and group memberships. This defines your potential blast radius and tells you where to hunt for lateral movement.  
* **Pivot from the endpoint:** What happened on the machine they logged into? Check the EDR and local event logs on that system for new processes, suspicious command line activity, or registry modifications that occurred moments after the login.  

By weaving together these disparate data sources—network traffic, host-based artifacts, and identity information—you transform a single, low-confidence alert into a high-confidence, well-understood incident.  

### 6. Start the Clock and Document Everything: 
The moment you begin investigating, start a timeline. Open a case in your incident tracking system. Every action taken, every piece of evidence found, every person contacted—it all needs to be documented with a timestamp. This isn't just bureaucratic busywork. This documentation is critical for the Post-Incident review, where you'll learn from what happened. It's essential for communicating status to leadership. And if the incident leads to legal action, this contemporaneous log will be your most valuable piece of evidence. In the chaos of a response, details are easily forgotten. Write. It. Down.  

### 6. Escalate According to the Plan: 
The Security Operations Center (SOC) can handle a Low-severity incident. The full CSIRT is needed for a Medium. But a High or Critical incident? That requires bringing in the heavy hitters. Your escalation procedures, defined in the IRP, are your guide. They tell you exactly when to notify the CISO, when to bring Legal and HR into the loop, and when to get the PR team on standby. Following these procedures is not optional. It prevents the IC from having to make these calls under pressure and ensures that all stakeholders are engaged at the appropriate time, preventing confusion and enabling a coordinated, enterprise-wide response.   

Read More on the [Identification Chapter](./chapters/2%20-%20Identification/identification.md)

---

## Containment
Stop the bleeding without destroying the evidence or tipping your hand before you understand the scope.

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
An amazing list of resources for an incident responder.

[Tools Index](./tools.md)

---

## Keep this guide awesome

Incident response changes constantly. Attackers move, portals get renamed, log retention changes and regulators publish new deadlines. **A stale playbook is worse than no playbook, because people trust it at 3 AM.**

So help keep it current:

- Found a dead link, a broken command or an outdated deadline? [Open an issue](https://github.com/hevnsnt/Awesome_Incident_Response/issues).
- Learned something the hard way? Send a pull request. Your lesson may save someone else's weekend.
- Used a playbook during an incident or exercise? Tell us what was missing, **without any sensitive details**.

See [CONTRIBUTING.md](./CONTRIBUTING.md) to get started.

*This guide is a starting point, not legal advice. Test commands before you need them, and confirm notification obligations with counsel.*
