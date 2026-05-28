# Module 08 — Dark Web & Underground Communities
## 🟠 Level: Advanced

[← Module 07](07-network-infrastructure.md) | [Next: Module 09 →](09-cyber-intelligence-threats.md)

---

## What is the Dark Web?

The **Dark Web** is a portion of the Deep Web that requires special software to access. It is not indexed by conventional search engines and hosts both legitimate content (journalism, privacy tools) and criminal activity.

> ⚠️ **Legal Notice:** Accessing the Dark Web itself is **not illegal** in most jurisdictions. However, many of the services it hosts **are illegal**. Law enforcement investigators must always act with proper authorization and within the legal framework. The information here is for professional training purposes only.

### Dark Web Access Technologies

| Network | Description | Access |
|---------|-------------|--------|
| **Tor** | Most popular. Uses .onion domains | Tor Browser |
| **I2P** | Alternative anonymous network. .i2p domains | I2P Router |
| **Freenet** | Decentralized, censorship-resistant network | Freenet Client |

---

## Safe Dark Web Navigation

### Minimum security setup

```
Before accessing the Dark Web in an investigation:

1. ✅ Virtual machine (never your primary device)
2. ✅ Tor Browser security level set to "Safest"
3. ✅ VPN active BEFORE starting Tor (VPN → Tor)
4. ✅ JavaScript disabled except on known sites
5. ✅ Never download files directly (analyze in sandbox)
6. ✅ Do not log in with real accounts
7. ✅ Document everything you visit
```

### Tor Browser: Basic Configuration

```
# Tor Browser security levels (recommended: "Safest")
# Standard: All features active
# Safer: JavaScript disabled on non-HTTPS sites
# Safest: JavaScript disabled on all sites
```

---

## Dark Web Directories for Investigators

> 🔒 These URLs are only accessible via Tor Browser.

### Indexes of legitimate .onion services

| Service | .onion URL | Description |
|---------|-----------|-------------|
| **Dark.fail** | `darkfailenbsdla5mal2mxn2uz66odvtvzd5qozslagrfzachha3f3id.onion` | Verified .onion directory |
| **Dark.fail (web)** | https://dark.fail | Surface web version of the directory |
| **DeepLink** | `deeeepv4bfndyatwkdzeciebqcwwlvgqa6mofdtsvwpon4elfut7lfqd.onion` | Onion directory |
| **Dread** | `dreadytofatroptsdj6io7l3xptbet6onoyno2yv7jicoxknyazubrad.onion` | Reddit-style Dark Web forum |
| **Darknet One** | https://darknetone.com/markets/ | Market index (surface web) |

---

## Underground Communities

### Cybercrime Forums

Investigators must be familiar with the main underground communities where the following are bought, sold, and traded:
- Stolen data (credentials, credit card numbers)
- Access to compromised systems
- Malware and exploits
- Criminal services (DDoS, phishing-as-a-service)

#### XSS.is (formerly DaMaGeLaB)

```
Key facts:
- Created in 2013, relaunched in 2018
- Primarily Russian-language
- Marketplace for illegal digital products
- Highly technical topics
- URL: xss.is (do not access without proper authorization and legal mandate)
```

#### Exploit.in

```
Key facts:
- Created in 2005
- Russian and English communication
- Hacking forum and marketplace
- Exchange of exploits and vulnerabilities
```

#### RAMP (Russian Anonymous Marketplace)

```
Key facts:
- Russian-speaking, private forum
- Specializes in ransomware
- Access by invitation or with good reputation on XSS.is / Exploit.in
```

> 📌 **Note for investigators:** In 2021, most underground forums banned ransomware communications from public threads, pushing those conversations to more private platforms and Telegram.

---

## Black Markets

Online black markets sell everything from drugs to stolen data, malware, and forged documentation.

### Genesis Market

One of the most sophisticated markets for buying "bots" (complete stolen digital identities):
- Sold full browser fingerprints, session cookies, and credentials
- International law enforcement operation "Cookie Monster" (2023) took it down
- Classic example of how criminal markets can be neutralized through joint police work

### STYX Marketplace

```
Surface web URL: styxmarket.com (possible scam — verify)
Specializes in: fraud services, money laundering, card data
```

---

## Ransomware Victim Monitoring

Ransomware groups publish victim lists on .onion sites to pressure payment. These "leak sites" are an intelligence source for investigators.

### Monitoring Tools

#### DarkFeed

- 🔗 [darkfeed.io](https://darkfeed.io/)
- Monitors ransomware victim posts
- Inventory of active groups with their "official" .onion URLs
- Alerts on new attacks

#### DarkTracer

- 🔗 [darktracer.com](https://darktracer.com)
- Free victim monitoring module
- Provides a brief inventory of each attack

#### Intelligence Telegram Channels

```
@darktracer_official   — DarkTracer alerts
@DarkfeedNews          — Dark Web news
@ransomwatcher         — Ransomware monitor
```

---

## Data Extraction Techniques from .onion Sites

To automate information gathering from Tor sites in authorized investigations:

### With Python and Stem

```python
# Install dependencies
# pip install stem requests[socks]

import requests

proxies = {
    'http': 'socks5h://127.0.0.1:9050',
    'https': 'socks5h://127.0.0.1:9050'
}

# Access a .onion site
response = requests.get(
    'http://example.onion',
    proxies=proxies,
    timeout=30
)
print(response.text)
```

### With wget through Tor

```bash
# Make sure Tor is running
sudo systemctl start tor

# Download content from a .onion site
torsocks wget -r -l 1 http://example.onion

# With proxychains
proxychains4 wget http://example.onion
```

---

## Forensic Analysis of Dark Web Content

Once content is collected, analyze it with caution:

### Verify files before opening

```bash
# Analyze hash in VirusTotal before executing
sha256sum suspicious_file.exe
# Search the hash at: https://virustotal.com

# Dynamic sandbox analysis (do not run locally)
# https://any.run
# https://www.joesandbox.com
# https://app.hybrid-analysis.com
```

---

## 📌 Module Summary

- The Dark Web uses networks like **Tor** to conceal identity and location
- Always access from **VM + VPN + Tor** in investigations
- Main underground forums (XSS.is, Exploit.in) operate primarily in Russian
- Ransomware groups publish victims on **.onion leak sites**
- **DarkFeed** and **DarkTracer** automatically monitor ransomware activity
- Any downloaded file must be analyzed in a **sandbox** before opening

---

## 🏋️ Practical Exercise

1. Install and configure Tor Browser on your VM
2. Visit [dark.fail](https://dark.fail) via Tor to browse a verified .onion directory
3. Set Tor Browser security level to "Safest"
4. Verify you're using Tor correctly at https://check.torproject.org
5. Explore [DarkFeed](https://darkfeed.io) to familiarize yourself with ransomware monitoring

---

[← Module 07](07-network-infrastructure.md) | [Next: Module 09 — Cyber Intelligence & Threats →](09-cyber-intelligence-threats.md)
