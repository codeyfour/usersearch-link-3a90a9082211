# Module 09 — Cyber Intelligence & Threat Analysis
## 🔴 Level: Expert

[← Module 08](08-dark-web-underground.md) | [Next: Module 10 →](10-automation-frameworks.md)

---

## What is Cyber Threat Intelligence (CTI)?

**Cyber Threat Intelligence (CTI)** is the process of generating actionable intelligence about threat actors, their capabilities, infrastructure, and motivations — with the goal of defending networks and organizations.

For a law enforcement investigator, CTI enables:
- Attribution of attacks to specific criminal actors
- Understanding the modus operandi of cybercrime groups
- Identifying victimology patterns
- Anticipating future victims or attacks
- Supporting judicial investigations with technical context

---

## The Three Intelligence Levels

| Level | Description | Example |
|-------|-------------|---------|
| **Strategic** | High-level, for executives and decision-makers | "The LockBit group operates as RaaS and has attacked 100+ companies in Spain" |
| **Operational** | Specific campaigns and TTPs | "LockBit uses compromised RDP as initial vector, followed by Cobalt Strike" |
| **Tactical** | Concrete, technical IOCs | Malware hashes, C2 IPs, malicious domains |

---

## Core CTI Tools

### VirusTotal: IOC Analysis

The most widely used platform for analyzing suspicious files, URLs, domains and IPs:

- 🔗 [virustotal.com](https://www.virustotal.com)

```bash
# Search a file hash
# URL: https://virustotal.com/gui/file/SHA256_HASH

# Via API
curl --request GET \
  --url "https://www.virustotal.com/api/v3/files/HASH" \
  --header "x-apikey: YOUR_API_KEY"

# Hash relationships (domains, IPs, related files)
# https://virustotal.com/graph/HASH
```

**What you can find in VirusTotal:**
- How many antivirus engines detect the file as malicious
- Malware family name (Conti, LockBit, etc.)
- Sandbox behavior (processes, connections, modified registry)
- Relationships with other IOCs (C2 IPs, domains, other samples)
- Community comments from the security community

### AlienVault OTX: Shared Threat Intelligence

Open Threat Exchange (OTX) is a collaborative platform where investigators share "pulses" (themed IOC collections):

- 🔗 [otx.alienvault.com](https://otx.alienvault.com)

```bash
# Search for an IOC (hash, IP, domain)
# URL: https://otx.alienvault.com/indicator/file/HASH

# Practical example: search for a Conti hash
# https://otx.alienvault.com/indicator/file/d3c75c5bc4ae087d547bd722bd84478ee6baf8c3355b930f26cc19777cd39d4c
```

### Hybrid Analysis: Free Dynamic Analysis

Runs malware samples in controlled environments (sandbox) and analyzes their behavior:

- 🔗 [hybrid-analysis.com](https://www.hybrid-analysis.com)

```
# Search by hash
https://www.hybrid-analysis.com/search?query=HASH

# Threat score: 0-100 (100 = maximum threat)
# Shows: executed processes, connections, created/modified files
```

### ANY.RUN: Interactive Analysis

Interactive sandbox where you can watch malware executing in real time:

- 🔗 [any.run](https://app.any.run)
- Free version available
- Choose the OS where to run the sample

### JoeSandbox: In-Depth Analysis

- 🔗 [joesandbox.com](https://www.joesandbox.com)
- Very detailed behavioral analysis
- Free with limitations

### Intezer: Code Genome Analysis

Compares malware code against databases to identify families:

- 🔗 [intezer.com](https://analyze.intezer.com)
- Detects code reuse between malware families

---

## MITRE ATT&CK: The Adversary Behavior Map

**MITRE ATT&CK** is a knowledge framework that categorizes the Tactics, Techniques, and Procedures (TTPs) used by threat actors in real attacks.

- 🔗 [attack.mitre.org](https://attack.mitre.org)

### ATT&CK Structure

```
Tactics (14): The "why" of each attack phase
  └── Techniques: The general "how"
        └── Sub-techniques: The specific "how"
```

**The 14 Tactics:**
1. Reconnaissance (TA0043)
2. Resource Development (TA0042)
3. Initial Access (TA0001)
4. Execution (TA0002)
5. Persistence (TA0003)
6. Privilege Escalation (TA0004)
7. Defense Evasion (TA0005)
8. Credential Access (TA0006)
9. Discovery (TA0007)
10. Lateral Movement (TA0008)
11. Collection (TA0009)
12. Command and Control (TA0011)
13. Exfiltration (TA0010)
14. Impact (TA0040)

### ATT&CK Navigator: Visualize TTPs

Interactive tool for navigating the matrix and visualizing actor TTPs:

- 🔗 [mitre-attack.github.io/attack-navigator](https://mitre-attack.github.io/attack-navigator/)

```
Practical use:
1. Select the actor to analyze (e.g.: Conti)
2. The Navigator highlights the techniques they use
3. Export the matrix for reports
4. Overlay two actors to compare TTPs
```

### Example: Conti Ransomware TTPs (infection process)

```
Initial Access:
  → Phishing (T1566): Email with malicious JavaScript/VBScript
  → Exploit Web (T1190): Exchange vulnerabilities

Persistence & Lateral Movement:
  → BazarLoader → Cobalt Strike Beacon
  → Mimikatz (T1003): Credential dumping
  → Zerologon CVE-2020-1472 (T1068): Privilege escalation
  → EternalBlue CVE-2017-0144 (T1210): SMB propagation

Impact:
  → Data encryption (T1486): Conti ransomware
  → Inhibit system recovery (T1490): Delete backups
  → Exfiltration to cloud (T1567.002): MegaNZ and pCloud via Rclone
```

---

## Intelligence Repositories on Threat Actors

### MITRE ATT&CK Groups

- 🔗 [attack.mitre.org/groups](https://attack.mitre.org/groups)
- Detailed profiles of APT and criminal groups
- TTPs, malware used, victims, references

### ETDA (Thailand APT Group)

- 🔗 [apt.etda.or.th](https://apt.etda.or.th/cgi-bin/aptsearch.cgi)
- Search by criminal group, malware, target sector

### Unit 42 Playbook Viewer

- 🔗 [pan-unit42.github.io/playbook_viewer](https://pan-unit42.github.io/playbook_viewer/)
- Visual playbooks of specific groups (e.g.: Conti, LockBit)

### APT Threat Tracking

- 🔗 [apt.threattracking.com](http://apt.threattracking.com)
- APT group tracker

### ORKL: CTI Report Repository

- 🔗 [orkl.eu](https://orkl.eu)
- Repository of CTI reports from security companies

### Ransomware Reports (GitHub)

- 🔗 [github.com/d4rk-d4nph3/Ransomware-Reports](https://github.com/d4rk-d4nph3/Ransomware-Reports)
- Collection of technical reports on ransomware groups

---

## Practical Investigation: Hash Analysis Workflow

### Complete workflow

```
STEP 1: Identify the threat type
  → VirusTotal: How many AVs detect it? What family?

STEP 2: Identify related IOCs
  → AlienVault OTX: Which pulses contain it?
  → VirusTotal Graph: What domains/IPs are related?
  → Hybrid Analysis / JoeSandbox: What is its behavior?
  → Intezer: What code family does it belong to?

STEP 3: Attribute to actor
  → MITRE ATT&CK: Which group uses this family?
  → ETDA: What do we know about the group?
  → Unit 42 Playbook: How do they operate?

STEP 4: Victimology
  → DarkFeed / DarkTracer: Who have they attacked?
  → Group's leak site: What victims do they publish?
  → Monitoring Telegram channels

STEP 5: TTPs
  → MITRE ATT&CK Navigator: TTP matrix
  → Technical reports (ORKL, repositories)
```

### Practical example with Conti hash

```
Hash: d3c75c5bc4ae087d547bd722bd84478ee6baf8c3355b930f26cc19777cd39d4c

1. VirusTotal:
   → 62/72 engines detect it as malicious
   → Type: PE EXE
   → Family: Conti Ransomware

2. AlienVault OTX:
   → 5 pulses related to Ransomware Conti
   → Categorized as Conti group IOC

3. MITRE ATT&CK:
   → software/S0575: Conti
   → groups/G0102: Wizard Spider (actor behind Conti)

4. Victimology:
   → Wizard Spider: financial, healthcare, government sectors
   → Target countries: USA, Canada, Germany, UK, Spain
```

---

## The Pyramid of Pain

The **Pyramid of Pain** (David Bianco) classifies IOCs by the "pain" caused to the adversary when we detect and block them:

```
         /\
        /  \     TTPs (maximum pain for the adversary)
       /----\
      /      \   Tools
     /--------\
    /          \  Network/Host Artifacts
   /------------\
  /              \ Domains
 /----------------\
/                  \ IPs
/--------------------\
       Hashes       (minimum pain, trivial to change)
```

**Practical implication:** Blocking hashes is easy but attackers change them trivially. Understanding and blocking TTPs has far greater impact.

---

## The RaaS Model: Understanding Ransomware Groups

### What is Ransomware as a Service?

```
┌──────────────────────────────────────────────────────────┐
│                    RaaS MODEL                            │
│                                                          │
│  RaaS Operator ──────────────── RaaS Affiliate           │
│  - Develops the ransomware      - Compromises networks   │
│  - Manages infrastructure       - Deploys ransomware     │
│  - Administers payments         - Receives 70-90% payout │
│  - Manages negotiations                                  │
│                                                          │
│  IAB (Initial Access Broker)                             │
│  - Sells compromised access to the highest bidder        │
│  - Source of initial access for affiliates               │
└──────────────────────────────────────────────────────────┘
```

### Major Ransomware Groups

| Group | Active Period | Notable Characteristic |
|-------|--------------|----------------------|
| **LockBit** | 2019–2024 | Most prolific: 3,000+ victims. Dismantled in Op. Cronos (2024) |
| **Conti** | 2019–2022 | Internal chats were leaked (Conti Leaks) |
| **BlackCat/ALPHV** | 2021–2024 | Cross-platform (Windows, Linux, ESXi) |
| **Black Basta** | 2022–present | Possible link to FIN7/Carbanak |
| **Royal/BlackSuit** | 2022–present | Possible Conti continuation |

---

## 📌 Module Summary

- **CTI** generates intelligence on threat actors, capabilities, and infrastructure
- **VirusTotal** and **AlienVault OTX** are the central platforms for IOC analysis
- **MITRE ATT&CK** is the standard framework for documenting and sharing TTPs
- The **RaaS model** divides criminal labor between operators, affiliates, and IABs
- The **Pyramid of Pain** explains why TTPs are more valuable than hashes
- Leaks like **Conti Leaks** are key resources for understanding criminal structures

---

## 🏋️ Practical Exercise

1. Search hash `d3c75c5bc4ae087d547bd722bd84478ee6baf8c3355b930f26cc19777cd39d4c` in VirusTotal and AlienVault OTX
2. Identify actor Wizard Spider (G0102) in MITRE ATT&CK and list their main TTPs
3. Open ATT&CK Navigator and visualize the TTP matrix of a ransomware group
4. Explore DarkFeed to see recent ransomware victims
5. Find the Conti playbook in the Unit 42 Playbook Viewer and document its infection flow

---

[← Module 08](08-dark-web-underground.md) | [Next: Module 10 — Automation & Frameworks →](10-automation-frameworks.md)
