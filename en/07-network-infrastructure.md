# Module 07 — Network Infrastructure: DNS, IP & Shodan
## 🟠 Level: Advanced

[← Module 06](06-social-networks-identities.md) | [Next: Module 08 →](08-dark-web-underground.md)

---

## Basic Networking Concepts

```
Public IP:  Visible on the internet (assigned by ISP)
Private IP: Local network (192.168.x.x, 10.x.x.x)
DNS:        Translates domain names to IP addresses
WHOIS:      Registry of domain/IP ownership information
```

---

## DNS Reconnaissance

```bash
# Query IP for a domain
nslookup example.com
dig example.com

# Specific DNS records
dig example.com A      # IPv4 address
dig example.com MX     # Mail servers
dig example.com TXT    # SPF, DKIM records
dig example.com NS     # Name servers
dig example.com ANY    # All records

# WHOIS lookup
whois example.com
whois 93.184.216.34    # Works for IPs too
# Online: https://who.is | https://whois.domaintools.com
```

---

## Shodan: The Search Engine for Connected Devices

Unlike Google (which indexes web pages), **Shodan** indexes **services, open ports, software banners and vulnerabilities** on internet-connected devices.

- 🔗 [shodan.io](https://www.shodan.io)

> 💡 **For law enforcement:** Shodan reveals what services an organisation exposes, what software versions it runs (and if they're vulnerable), and what devices it has connected to the internet — all without directly contacting the target.

### Basic Shodan Searches

```
org:"Police Department"           # By organisation
country:US port:3389              # RDP open in US
city:"Los Angeles" port:22        # SSH in LA
has_screenshot:true port:554      # IP cameras with screenshot
"Hikvision" country:US            # Hikvision cameras

# Exposed admin panels
title:"router admin"
title:"webcamxp 5"

# Vulnerable devices
vuln:CVE-2021-44228                # Log4Shell vulnerable
port:445 country:US                # SMB exposed
port:3389 country:US               # RDP exposed (Windows Remote Desktop)
```

### Shodan CLI

```bash
pip install shodan --break-system-packages
shodan init YOUR_API_KEY

shodan search "Apache" --fields ip_str,port,org
shodan host 93.184.216.34          # Info about a specific IP
shodan count "port:3389" country:US  # Count results
```

---

## IP Analysis

```bash
# Geolocate an IP
curl https://ipinfo.io/93.184.216.34
curl https://ip-api.com/json/93.184.216.34

# IP reputation
# https://virustotal.com (scan IP)
# https://www.abuseipdb.com (malicious IPs)
# https://talosintelligence.com (Cisco Talos)
```

---

## Cryptocurrency Tracing

Cryptocurrency transactions are **public** but pseudonymous.

```
Bitcoin explorer:   https://www.blockchain.com/explorer
Ethereum:           https://etherscan.io
Multi-chain:        https://blockchair.com
```

**What to look for in a wallet:**
1. Exchanges where crypto is converted to fiat (may have KYC)
2. Transaction patterns (amounts, frequency, destinations)
3. Mixer/tumbler use — indicates anonymisation intent
4. Connections to known criminal wallets

**Tools:**
- [Breadcrumbs](https://www.breadcrumbs.app) — Free visual analysis
- [Chainalysis Reactor](https://www.chainalysis.com) — Professional (paid)

---

## Key Online Resources

| Tool | URL | Function |
|------|-----|---------|
| DNSdumpster | https://dnsdumpster.com | Visual DNS map |
| SecurityTrails | https://securitytrails.com | DNS history |
| ViewDNS.info | https://viewdns.info | DNS toolkit |
| BGP.he.net | https://bgp.he.net | ASN/IP block lookup |

---

[← Module 06](06-social-networks-identities.md) | [Next: Module 08 — Dark Web & Underground →](08-dark-web-underground.md)
