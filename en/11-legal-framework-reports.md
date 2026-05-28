# Module 11 — Legal Framework & Expert Reports
## 🟠 Level: Advanced

[← Module 10](10-automation-frameworks.md) | [Home →](../README_EN.md)

---

## OSINT Legal Framework

### What is legal in OSINT?

OSINT is based on **publicly available and freely accessible information**. OSINT investigations conducted properly are legal because:

1. They do not access systems without authorization (not hacking)
2. They work with information the user themselves has made public
3. They do not violate privacy beyond what the subject has voluntarily exposed

### Fundamental legal limits

```
✅ LEGAL in OSINT:
   - Analyzing public social media profiles
   - Consulting public commercial and notarial records
   - Searching information on search engines and public websites
   - Analyzing metadata from publicly published documents
   - Consulting open databases from official bodies
   - Archiving and documenting available public information

❌ ILLEGAL / REQUIRES JUDICIAL AUTHORIZATION:
   - Accessing private accounts without authorization
   - Intercepting private communications
   - Breaching computer systems (Criminal Code)
   - Accessing personal data for unauthorized purposes (GDPR)
   - Installing spyware on third-party devices
   - Using data obtained for purposes other than those authorized
```

### Applicable Legislation

| Regulation | Scope | Relevance to OSINT |
|-----------|-------|-------------------|
| **Constitution / Bill of Rights** | Right to privacy and secrecy of communications | Fundamental limit |
| **Criminal Code** | Crimes against privacy | Illegal data access |
| **GDPR / National Data Protection Laws** | Personal data protection | Data processing |
| **Image Rights Law** | Right to honor, privacy and image | Use of photographs |
| **Criminal Procedure Law** | Criminal proceedings | Authorization of investigative steps |
| **Communications Laws** | Telecommunications sector | Operator data |

---

## OSINT as an Investigation Guide

One of the most important principles for the law enforcement investigator:

> *"It is difficult to defend information obtained through OSINT as valid evidence with full guarantees in judicial proceedings. However, it can **guide obtaining the same information through other channels**: platform requests, mutual legal assistance, expert reports, judicially authorized interventions, etc."*

### From OSINT lead to judicial evidence

```
OSINT INFORMATION
(guiding, not always admissible)
        ↓
IDENTIFICATION OF FORMAL CHANNEL
- Platform request (MLAT)
- International rogatory commission
- Operator data request (with authorization)
- Search and seizure (with court warrant)
        ↓
FORMAL JUDICIAL PROCEDURE
(admissible as evidence)
        ↓
COMPLETE CHAIN OF CUSTODY
```

### Digital Chain of Custody

For digital evidence to be valid in court:

1. **Document the collection:** Date, time, URL, tool used
2. **Generate file hash:** MD5 and SHA256
3. **Do not modify the original evidence:** Always work on copies
4. **Timestamp captures:** Notarial tool or similar
5. **Document the chain:** Who obtained it, who handled it, where it is stored

```bash
# Generate file hash for chain of custody
md5sum evidence.html
sha256sum evidence.html

# Save with date and time
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) - $(sha256sum evidence.html)" >> chain_of_custody.log
```

---

## Documentation of OSINT Investigations

### Screenshot with date and time

```bash
# On Linux with gnome-screenshot
gnome-screenshot --window --timestamp

# With scrot (lighter)
scrot '%Y-%m-%d_%H-%M-%S_capture.png'

# Add watermark with date
# convert image.png -gravity SouthEast -annotate +10+10 "$(date)" dated_image.png
```

### Web page archiving

```bash
# Save complete page with SingleFile (browser extension)
# Exports as a single HTML file with everything embedded

# Or with wget
wget --page-requisites --convert-links -P ./files/ https://target-url.com

# Upload to Wayback Machine for public evidence (if appropriate)
curl -X POST "https://pragma.archivelab.org" \
  -d "url=https://target-url.com"
```

### Folder structure for an investigation

```
Investigation_Case_XXX/
├── 00_planning/
│   ├── intelligence_requirements.md
│   └── playbook.md
├── 01_collection/
│   ├── social_networks/
│   ├── web/
│   ├── emails/
│   └── infrastructure/
├── 02_analysis/
│   ├── correlations.md
│   └── timeline.md
├── 03_evidence/
│   ├── captures/          (with date in filename)
│   ├── files/             (with MD5/SHA256 hash calculated)
│   └── chain_of_custody.log
└── 04_report/
    ├── strategic_report.md
    └── technical_report.md
```

---

## Structure of an OSINT Intelligence Report

### Strategic Report (for decision-makers)

```markdown
# INTELLIGENCE REPORT — CLASSIFICATION

**Case Number:** XXX/YYYY
**Date:** DD/MM/YYYY
**Prepared by:** [Unit]
**Classification Level:** [CONFIDENTIAL / OFFICIAL USE / LIMITED DISTRIBUTION]

## EXECUTIVE SUMMARY
[3-5 lines with main findings]

## SCOPE OF INVESTIGATION
[What was investigated and why]

## METHODOLOGY
[Sources consulted, tools used]

## KEY FINDINGS
[Most relevant results, without technical jargon]

## ASSESSMENT
[Information reliability according to Admiralty Code]

## CONCLUSIONS AND RECOMMENDATIONS
[Suggested next steps]

## INFORMATION CLASSIFICATION
[How this report must be handled]
```

### Technical Report (for investigators and judges)

```markdown
# TECHNICAL OSINT INVESTIGATION REPORT

## 1. PLANNING
### 1.1 Intelligence Requirements
| ID | Requirement | Priority |
|----|------------|---------|
| IR1 | ... | High |

### 1.2 Information Requirements
| IR | Requirement | Source | Tool |
|----|------------|--------|------|
| IR1 | ... | OSINT | VirusTotal |

## 2. METHODOLOGY
[Description of the process followed, tools and sources]

## 3. FINDINGS
### 3.1 [Category 1]
**Evidence:** [description]
**Source:** [URL / platform]
**Date obtained:** [date]
**Evidence hash:** [SHA256]
**Admiralty Code rating:** [A1 / B2 / etc.]

## 4. CORRELATIONS
[Relationships between findings]

## 5. TIMELINE
[Chronology of discovered events]

## 6. INDICATORS (if applicable)
[IOCs, TTPs, etc.]

## 7. CHAIN OF CUSTODY
[Reference to chain of custody log]

## 8. LIMITATIONS
[What could not be verified and why]

## 9. CONCLUSIONS
[Answers to the intelligence requirements raised]
```

---

## Formal Requests to Platforms

When OSINT information points toward a platform that holds additional private data (not accessible through open sources), the next step is a formal request.

### Law Enforcement Portals of Major Platforms

| Platform | Request Portal |
|----------|---------------|
| **Meta (Facebook/Instagram/WhatsApp)** | https://www.facebook.com/records/login/ |
| **Google** | https://support.google.com/transparencyreport |
| **Twitter/X** | https://t.co/legalrequests |
| **Microsoft** | https://www.microsoft.com/en-us/trust-center/privacy/le-governance |
| **Apple** | https://www.apple.com/legal/privacy/law-enforcement-guidelines/ |

### International Rogatory Commissions / MLA

To obtain data from platforms headquartered in other countries (USA, EU):
- Through the Ministry of Justice or via Europol/Eurojust
- The MLAT (Mutual Legal Assistance Treaty) process with the US has long timelines
- For urgent cases: emergency mechanism of the platforms exists

---

## Disinformation and Verification

> *"Through repetition, every lie becomes an irreversible fact upon which other lies are built."* — John Le Carré

### Risks of unverified OSINT

```
⚠️ Too much information → Hard to prioritize and process
⚠️ Source reliability → Not everything published is true
⚠️ Active disinformation → Criminal groups deliberately create noise
⚠️ False positives → Automated tools make mistakes
⚠️ Confirmation bias → Only seeing what confirms our hypothesis
```

### Verification Principles

1. **Two independent sources rule:** A data point is only reliable if it appears in two independent sources
2. **Verify the primary source:** Don't stop at the news, find the original source
3. **Check the date:** Old information may be outdated
4. **Be suspicious of things that "fit too perfectly":** Suspicious coincidences must be verified
5. **Admiralty Code:** Always assess source reliability and content credibility

---

## Investigator Self-Protection

A frequently overlooked aspect: the investigator can also be investigated.

### OPSEC Principle (Operational Security)

```
Ask yourself: What information about me is publicly available?
Could a criminal use OSINT against me?

Basic measures:
□ Don't post your workplace on social media
□ Review the privacy settings on your profiles
□ Be careful with the metadata in photos you publish
□ Don't use the same username on professional and personal networks
□ Use different passwords for each service
□ Enable two-factor authentication
□ Periodically check what information about you appears in searches
```

### Tool: Google Alerts for Self-Protection

```
# Set up Google Alerts for your name
# https://alerts.google.com
# You'll receive an email when your name appears in new results
```

---

## 📌 Module Summary

- OSINT is **legal** when working with public information; accessing private systems is not
- OSINT information is primarily an **investigation guide**, not direct evidence
- **Digital chain of custody** (hash, date, who accessed it) is critical for judicial value
- Document everything with **date, time, and hash**: digital evidence is volatile
- Reports must have a **strategic level** (for decision-makers) and a **technical level** (for the case file)
- Always apply the **Admiralty Code** to assess the reliability of each data point
- **OPSEC** protects you too: verify what public information about you is out there

---

## 🏋️ Final Exercise

1. Design a complete fictional investigation following the flow in this module:
   - Define the Intelligence Requirements
   - Document the sources you would consult
   - Create the folder structure
   - Write a one-page executive summary

2. Run an **OSINT audit on yourself**:
   - What information about you appears on Google?
   - Do your photos have GPS metadata?
   - What do your public profiles reveal?

---

## 🎓 End of Course — Next Steps

Congratulations on completing the **ARGOS OSINT** course. To keep improving:

- **Practice with OSINT CTFs:** [Trace Labs CTF](https://www.tracelabs.org/), [Sofia Santos OSINT Exercises](https://gralhix.com/list-of-osint-exercises/)
- **Stay updated:** Follow reference investigators on Twitter/LinkedIn
- **Join communities:** Bellingcat Community, OSINT Curious Project, TraceLabs
- **Advanced training:** SANS CTI courses, Recorded Future, OSCP certification

> *"The concepts learned are more important than remembering the specific tools. Some tools may stop working overnight. There are always multiple paths to reach the same information."*

---

[← Module 10](10-automation-frameworks.md) | [⬆ Home](../README_EN.md)
