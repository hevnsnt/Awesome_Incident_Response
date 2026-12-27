# Identification

Identification answers three questions: **Did something happen? How bad is it? Who needs to know?** You can only answer them if the logs exist before the incident does.

Move fast, but do not declare an incident until you have checked severity and impact. A false alarm at 3 AM costs sleep. A missed real one costs far more.

## What this phase involves

1. **Detect.** Find potential security events from alerts (IDS, firewall, EDR), odd system behavior (a sudden spike in network traffic), user reports, third-party notices, or routine audits.
2. **Report.** Send every suspected incident to the IT department or incident response team through one known channel.
3. **Assess.** Confirm whether it is a real incident. Review system logs, network traffic and other evidence. Establish when it started, how long it has run, how many systems are affected, whether anything was stolen or destroyed, and who is behind it.

You can answer those questions only with logs. Send them to a separate system, so an attacker who owns a host cannot erase them, and keep them at least 90 days.

## Doing it well

- **Deploy detection.** IDS, antivirus/EDR and firewalls, plus monitoring of system behavior and network traffic.
- **Train everyone, not only IT.** Staff should know what to report and how.
- **Publish one reporting path.** Everyone should know whom to tell and how.
- **Audit regularly.** Checks and audits catch what alerts miss.
- **Triage fast.** Assess each report quickly, but with evidence, not a hunch.

Event ID reference for Windows and other platforms: [awesome-event-ids](https://github.com/stuhli/awesome-event-ids).

## What to log

At a minimum, you should be able to answer, for any user or host: **where did it log in from, what did it touch, and when?** The sections below list the sources that answer that.

### Authentication (Active Directory, identity providers, applications, CASB)

If a user logs in, you should have a log of it. Most authentication systems do this well. At a minimum, answer these:

- Which systems has USERX logged into over a given time frame?
- Where did USERX log in from?

On Windows, 4624 (successful logon) and 4625 (failed logon) in the Security log are the starting point. Cloud identity providers have their own sign-in logs. Turn them on and export them, because retention is often short.

### Firewalls

Log allowed and denied connections, with source, destination, port and bytes. Outbound logs show command-and-control (C2) traffic and data leaving. Inbound logs show scanning and exploitation.

### Proxy and web filtering (DNS)

Log every requested URL and every DNS query, with the client that made it. This is how you find which machines contacted a malicious domain.

### Security tools (IDS/IPS, DLP, Zeek, etc.)

Ingest the alerts and the underlying telemetry. Alerts tell you what a tool noticed. Raw telemetry (for example, Zeek connection logs) lets you search for what it did not flag.

### VPN connections

Log the user, source IP, assigned internal IP, start and end time. VPN logs tie a remote login to a real person and location.

### Anti-malware / EDR

Collect detections, process trees and network connections. Alerts that were quarantined or dismissed still matter for the timeline.

### Endpoint command line

Often overlooked, and a **goldmine** for incident response: it shows exactly what the attacker typed. Turn on:

- Process creation auditing with command line (Windows Security event 4688, plus the "Include command line in process creation events" policy), or Sysmon (event 1)
- PowerShell script block logging (event 4104)
- Shell history forwarding or `auditd` on Linux

### DHCP

Log lease assignments. Firewall and proxy logs show IP addresses, and DHCP logs turn an IP address at a point in time into a specific device.

### Email and spam filtering

Log message delivery, attachments, links and rule changes. Phishing is the most common way in, and these logs tell you who else got the message.

### Web servers and application servers

Log requests, status codes, user agents and errors. See "Web server logs" in the ReliaQuest excerpt below.

### Servers (cloud and on-premises)

Log operating system security events, administrative actions, and cloud audit trails (for example, AWS CloudTrail, Azure activity logs, Google Cloud audit logs).

---

## Often-overlooked log sources

The following is quoted from ReliaQuest's white paper, [Top 5 Log Sources You Should Be Ingesting but Probably Aren't](https://media.bitpipe.com/io_14x/io_147879/item_1961667/ReliaQuest-White-Paper-Top-5-Log-Sources-you-should-be-ingesting-but-pro....pdf). The text is ReliaQuest's, not this guide's. Only formatting was changed: repeated pull-quotes and a truncated orphan fragment from the PDF were removed, and dashes were replaced with commas or colons.

> The prioritization of which often-overlooked log sources to ingest depends on many factors, so we've listed the below items alphabetically, rather than ranking in order of importance. As a leading IT security provider, ReliaQuest works with enterprise organizations to develop and prioritize these and other processes to ensure consistent security, recognizing there is no effective one-size-fits-all approach.
>
> **1. CLOUD PLATFORM LOGS**
>
> More and more enterprises are turning to cloud providers such as Amazon Web Services (AWS), Microsoft Azure and Google Cloud Platform (GCP), or cloud services provided by Salesforce, Dropbox or Office 365 to house their data and applications. Unfortunately, many of these cloud platforms do not have consistent logging formats and require different parsers or methods of logging the events from the various applications contained on the platform. Building these parsers to scale to the number of events is a challenge for most security and analytics teams, but much like web applications, effectively pre-filtering the data before ingesting will prevent overwhelming your SIEM or logging tool by only handling the actionable events.
>
> While typically not an all-encompassing enterprise platform, Cloud Application Security Broker (CASB) solutions provide granular auditing capabilities at the application or service level and need to have the same logging and monitoring considerations as the full cloud platforms. CASB solutions are essential for incident response and forensic investigations since monitoring and alerting on unauthorized access to cloud services is often critical to detecting potential insider threats.
>
> Important items to watch to ensure visibility for cloud services and platforms are:
>
> - Administrative log ins to console portals
> - Remote user access and actions to sensitive data folders or storage buckets
> - Underlying cloud infrastructure changes such as instance creation/deletion or routing/access changes
> - Platform user or role permission changes
> - Unauthorized cloud application usage, i.e. Dropbox or file-sharing sites
> - Office 365 users emailing attachments to external email providers
> - Cloud-based DLP application alerts for sensitive content or files containing personally identifiable information (PII)
>
> **2. DATABASE LOGS**
>
> Database auditing and logging poses a challenge for most enterprises, as database administrators often avoid enabling any feature that could potentially affect server performance, rightfully so, and enabled auditing typically results in adverse performance.
>
> Auditing individual databases and tables is also very difficult given the large number of database servers present in a normal enterprise environment. Security teams may also struggle to gain access and visibility into operations occurring in databases created by third parties that may have placed restrictions on viewing the data or table structures.
>
> For sufficient visibility into these databases without enabling auditing functions on the database tables, consider one of the following options:
>
> 1. If Database Activity Monitoring (DAM) is present, ingest and correlate built-in rules and alerts into the SIEM, since it performs many of the same restrictive functions as a firewall or web application firewall (WAF).
>
>    OR
>
> 2. Create stored procedures that watch for specific actions. For example, build a script that watches for unencrypted PII stored in a field every 30 minutes, and write an event log with the record ID, date and time of the violating record entry to trigger an alert. These scripts are usually very low impact and can look for very specific scenarios, unlike the all-or-nothing approach for table auditing.
>
> Important scenarios to watch for with any collection method include:
>
> - System Administrator (SA) other administrative log ins
> - Connections from unauthorized hosts and users (servers typically are only accessed by specific service accounts and not directly by users)
> - Authorization failures
> - Built-in scripts or functions that perform or enable direct Operating System actions
> - Unauthorized server startup/shutdown commands
> - DDL, DML, or DCL schema operations
> - Queries returning or modifying abnormally large numbers of records
> - Unauthorized commands such as INSERT, UPDATE or DELETE into lookup or administrative tables
>
> **3. DOMAIN NAME SYSTEM (DNS) LOGS**
>
> Logs from DNS servers provide a wealth of information about what sites users visit and show if any malicious applications reach out to command and control sites.
>
> DNS has also been successfully used as a tunneling protocol for exfiltrating data since firewalls typically allow it out. These logs are challenging because of the volume of data, the traditionally difficult way to export them, and their multi-line format.
>
> Consider using Microsoft's new Analytical Event Logging method, which uses a more standard logging format, instead of the old method of turning on debugging and importing the flat file. The new Analytical logs have major performance gains over the debug method, and the events are stored in the common Windows Event Log format.
>
> Useful events to watch from a security standpoint include:
>
> - DNS queries made using transmission control protocol (TCP) rather than the common user datagram protocol (UDP)
> - Any non-standard record types such as TXT, or responses that contain large amounts of nonsense characters
> - DNS queries either to non-standard ports other than port 53, or requests at strange times when a typical user would not be browsing
> - Requests from Internal RFC 1918 IP addresses not on the company domain
> - Zone transfers to unauthorized DNS servers
> - Requests to uncommon country extensions such as .ru (Russia) or .cn (China), especially if you do not conduct business in those countries
> - Substantial amounts of lookup failures
> - Long or random hostname queries sent to the same or small set of domain addresses
> - Requests for unique hostnames that aren't commonly requested (i.e. other than the Top Alexa list) or that are very young from a registration standpoint
>
> **4. PHYSICAL SECURITY LOGS**
>
> Obtaining event logs from physical security applications such as camera systems, biometric/card access readers, or alarm systems is extremely valuable for cases involving insider threat. Combining these events with other evidence correlated from servers, workstations, firewalls, VPN or remote access devices is essential to demonstrate a person's presence at the time of violation or whether their credentials were stolen.
>
> One of the biggest challenges in obtaining these types of logs is the separation between the physical security team and IT security team. These two teams rarely work together because enterprises often outsource physical security personnel monitoring these systems, and most access control systems are on a closed legacy system. However, it's not impossible to ingest logs from these systems and efforts should focus on the following types of events:
>
> - Remote log in with corresponding badge entries
> - Unauthorized physical access to remote, unmanned facilities
> - Audit of authorized employees accessing potentially unauthorized areas of the company
> - Excessive biometric or card failures
> - Visitor/contractor access to unauthorized areas
> - After-hours alarm triggers or excessive open-door time alerts
>
> **5. WEB SERVER LOGS**
>
> According to vulnerability and exploit-tracking efforts such as the Verizon Data Breach Investigations Report (DBIR), the highest percentage of breaches trace back to holes in public-facing web applications, typically the log sources teams have the least visibility into.
>
> Web applications often have access to highly sensitive customer account information and should top everyone's to-monitor list, but high visitor volume of an average e-commerce site can make dealing with these logs unwieldy.
>
> Parsing web server logs is challenging as well because they are often in a multi-line or custom format, and possibly logged in a non-standard way to a text file or database as opposed to the native web server log, such as Internet Information Services (IIS) or Apache. If using standard web server logs, be sure to enable all the relevant fields since the default World Wide Web Consortium (W3C) layout in IIS doesn't capture some critical elements, such as page size and cookie values.
>
> By using extensive filtering before ingesting into the SIEM or logging tool, IT teams can exclude requests for static images or style content and reduce non-actionable events by up to 90 percent. Logging events from a WAF could also possibly achieve the same result without ingesting the raw server/application logs since it already watches for potentially malicious actions.
>
> Other scenarios that benefit from alerts or anomaly reporting include:
>
> - Excessive 500 or 404 request status errors
> - Successful 200 request status on unauthorized file extensions (.zip, .inc, .txt, etc.) or extremely low-usage files
> - Very long requests that could indicate buffer overflow attempts
> - Known injection (SQL, CSRF, etc.) patterns contained in the query string parameter
> - Unusually high page load times or page size
> - Access to administrative portals outside of regular business hours
> - Abnormal or blank User Agent values
> - Page requests by IP addresses instead of the domain name
> - Requests for known web shells
> - Base64 or other encoded data in the requested URL that could indicate an exfiltration attempt
> - Invalid or uncommon referrers or page request methods (POST vs. Get, TRACE, etc.)
>

---

*Something wrong, stale or missing? [Open a PR or issue](../../CONTRIBUTING.md). This guide stays awesome only if you help keep it current.*
