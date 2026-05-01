**SC-200 Key Terms & Concepts**

**Certification**
- Microsoft SC-200 (Security Operations Analyst)

---

**1. Core Concepts (Foundation Layer)**
- SIEM (Security Information and Event Management)
- SOAR (Security Orchestration, Automation, and Response)
- XDR (Extended Detection and Response)
- Threat Intelligence (TI)
- MITRE ATT&CK (TTPs, tactics, techniques)
- Incident Response Lifecycle
- Detection vs Hunting vs Investigation
- False Positive / False Negative
- Indicators of Compromise (IoCs)
- Indicators of Attack (IoAs)

---

**2. Microsoft Sentinel**

**Data & Ingestion**
- Data Connectors
- Log Analytics Workspace
- Agents (AMA vs MMA)
- Syslog / CEF
- Tables (SecurityEvent, SigninLogs, etc.)

**Querying**
- KQL (Kusto Query Language)
- Filtering, parsing, joins, summarise
- Time range queries

**Detection**
- Analytics Rules (Scheduled / NRT)
- Alert vs Incident
- Fusion (correlation engine)

**Response**
- Playbooks (Logic Apps)
- Automation Rules
- Incident Management

**Threat Intelligence**
- TI Indicators
- TAXII / STIX
- Watchlists

---

**3. Microsoft Defender XDR Stack**

**Defender for Endpoint**
- EDR (Endpoint Detection & Response)
- Attack Surface Reduction (ASR)
- Device timeline
- Live Response
- Advanced Hunting

**Defender for Office 365**
- Safe Links / Safe Attachments
- Anti-phishing policies
- Threat Explorer
- Email entity analysis

**Defender for Identity**
- Lateral movement
- Pass-the-Hash / Pass-the-Ticket
- Domain controller signals

**Defender for Cloud Apps**
- App governance
- Session policies
- OAuth app risks

**Defender for Cloud**
- Secure Score
- Recommendations
- Workload protections

---

**4. Threat Hunting & Investigation**
- Hypothesis-driven hunting
- Advanced Hunting queries
- Entity mapping (user, IP, device)
- Timeline analysis
- Correlation across data sources
- Pivoting (IP → user → device)

---

**5. Incident Response & Management**
- Incident severity levels
- Incident triage
- Investigation graph
- Evidence collection
- Containment / eradication / recovery
- Post-incident review

---

**6. Identity & Access Signals**
- Azure AD Sign-in Logs
- Risky sign-ins
- Conditional Access
- MFA
- Identity Protection
- Privileged Identity Management (PIM)

---

**7. Automation & Orchestration**
- Logic Apps
- Playbooks
- Triggers & actions
- Automated response vs manual
- Ticketing integration (ServiceNow, etc.)

---

**8. Threat Intelligence Concepts**
- IOC feeds
- Reputation scoring
- Enrichment
- Threat actors
- Campaign tracking
- Kill chain

---

**9. Data Types & Logs**
- SecurityEvent
- SigninLogs
- AuditLogs
- DeviceEvents
- DeviceProcessEvents
- DeviceNetworkEvents
- EmailEvents

---

**10. KQL Must-Know Operators**
- where
- project
- summarize
- join
- extend
- parse
- mv-expand
- distinct
- count
- bin()

---

**Common Pitfalls**
- Not knowing which tool does what
- Weak KQL understanding
- Confusing alert vs incident vs rule
- Not understanding data flow into Sentinel
- Treating it as memorisation instead of analyst thinking

---

**Study Strategy**
1. Focus on Sentinel + KQL (40%)
2. Learn Defender XDR relationships (30%)
3. Practice real investigation scenarios (30%)

Use hands-on labs (e.g. TryHackMe, Microsoft Learn)
