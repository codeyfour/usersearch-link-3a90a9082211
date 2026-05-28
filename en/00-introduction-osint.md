# Module 00 — Introduction to OSINT
## 🟢 Level: Beginner

[← Home](../README_EN.md) | [Next: Module 01 →](01-environment-setup.md)

---

## What is OSINT?

**OSINT** (Open Source Intelligence) is the discipline of **collecting, processing and analysing publicly available information** to generate actionable intelligence for an investigation.

The information handled by OSINT is anything **any person can legally obtain** without accessing private systems or violating rights. This includes:

- Social media posts
- Websites and blogs
- Public records and official databases
- Documents published by government bodies
- News and media outlets
- Internet forums and communities
- Public images and videos
- File metadata

> 💡 **Key:** Publicly available information is **alive, constantly changing and volatile**. What's on the internet today may not be there tomorrow. Always document what you find.

---

## Why is it useful for a law enforcement investigator?

As a police officer or detective, OSINT allows you to:

- **Self-protection:** Know what information about you or your unit is publicly exposed
- **Prepare an investigation** before taking more intrusive measures
- **Reveal the identity** of anonymous targets
- **Locate targets** through their digital footprints
- **Accurately document** judicially valuable information
- **Guide investigations** more efficiently
- **Prepare the questioning** of subjects with greater precision

> ⚠️ **Important:** OSINT-derived information is difficult to defend as **direct evidence** with full legal guarantees in criminal proceedings. However, it can **guide the investigation** to obtain the same information through formal channels (formal requests, international letters rogatory, expert reports, judicially authorised interceptions, etc.).

---

## The Layers of the Internet

```
┌─────────────────────────────────────────────────┐
│                  SURFACE WEB                    │
│  Indexed by search engines. Visible to all.     │
│  ~5% of total internet.                         │
├─────────────────────────────────────────────────┤
│                   DEEP WEB                      │
│  Accessible but NOT indexed. Intranets,         │
│  private databases, email, banking...           │
│  ~95% of total internet.                        │
│  ┌───────────────────────────────────────────┐  │
│  │              DARK WEB                    │  │
│  │  Part of the Deep Web. Requires          │  │
│  │  special technology (Tor, I2P...).       │  │
│  │  Not indexed. Restricted content.        │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

---

## The Intelligence Cycle

The OSINT process follows the same cycle as any intelligence process:

```
Planning → Collection → Processing → Analysis → Dissemination → Feedback
```

### Planning: Define your Intelligence Requirements (IR)

Before starting any search, ask yourself:

| Question | Practical example |
|----------|------------------|
| What do we **have**? | An alias, an IP address, a phone number |
| What are we **looking for**? | Real identity, location, connections, activity |
| **Who** is behind it? | Adversaries, collaborators, financiers |
| What do they **use**? | Infrastructure, tools, platforms |
| **Where** do they operate? | Countries, sectors, regions |
| **When** do they act? | Timelines, time patterns |
| **Why** do they act? | Motives, intentions |
| **How** do they operate? | Behaviours and patterns (TTPs) |

---

## Source Evaluation: The Admiralty Code

Not all information has equal value. NATO and Five Eyes intelligence services and law enforcement use the **Admiralty Code** to evaluate information across two dimensions:

### Source Reliability (A-F)

| Code | Meaning | Description |
|------|---------|-------------|
| **A** | Completely reliable | No doubt about authenticity; total reliability history |
| **B** | Usually reliable | Minor doubts; previous history of valid information |
| **C** | Fairly reliable | Doubts about authenticity; has provided valid info before, not always |
| **D** | Not usually reliable | Has occasionally provided valid info, but mostly unreliable |
| **E** | Unreliable | History of false or unreliable information |
| **F** | Reliability unknown | No previous history to evaluate |

### Information Credibility (1-6)

| Code | Meaning | Description |
|------|---------|-------------|
| **1** | Confirmed | Confirmed by other independent sources |
| **2** | Probably true | Consistent, but not confirmed by other sources |
| **3** | Possibly true | Reasonably consistent, not confirmed |
| **4** | Doubtful | Possible but lacks logic or coherence |
| **5** | Improbable | Impossible or contradicts other information |
| **6** | Credibility unknown | No basis to evaluate credibility |

> 💡 **Best rating: A1** — Completely reliable source, confirmed content.  
> **Worst rating: F5** — Unknown source, improbable content.

---

## Key Concepts

**Digital Footprint:** Every user leaves traces online — registered accounts, comments, photos, metadata, IP addresses. OSINT means following that footprint.

**Pivoting:** Moving from one piece of data to another related one:
```
Name → Email → Username → Social profiles → Photos → Location
```

**IOC (Indicator of Compromise):** Technical evidence of malicious activity:
- File hashes (MD5, SHA256)
- Malicious IP addresses
- Malicious domains
- Phishing URLs
- Cryptocurrency wallets

**TTPs (Tactics, Techniques and Procedures):** Describe *how* an adversary operates. More valuable than IOCs because criminals can change IPs but rarely change their behaviour patterns.

---

## 📌 Module Summary

- OSINT = Intelligence generated from **public** information
- For law enforcement: guides investigations, not always direct evidence
- Three internet layers: Surface Web, Deep Web, Dark Web
- The Intelligence Cycle is the base methodology
- The Admiralty Code evaluates sources and information quality
- Always plan before searching: define your Intelligence Requirements

---

## 🏋️ Practical Exercise

1. Access [start.me](https://start.me) and create a free account
2. Add the following services to your panel: Google, DuckDuckGo, Yandex, Shodan, VirusTotal
3. Think of a hypothetical investigation and define at least **3 Intelligence Requirements (IR)**
4. For each IR, assign a potential reliability rating (A-F) and credibility (1-6) to the sources you could use

---

[← Home](../README_EN.md) | [Next: Module 01 — Environment Setup →](01-environment-setup.md)
