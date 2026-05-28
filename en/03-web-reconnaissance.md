# Module 03 — Web Reconnaissance & Domains
## 🟡 Level: Intermediate

[← Module 02](02-advanced-search-dorks.md) | [Next: Module 04 →](04-profiles-emails.md)

---

## Wayback Machine: The Internet Archive

Recover deleted content or see how a site looked in the past:
- 🔗 [web.archive.org](https://web.archive.org)

```bash
# Get all historical URLs of a domain
go install github.com/tomnomnom/waybackurls@latest
waybackurls example.com > historical_urls.txt
```

---

## Identify Web Technologies

### WhatWeb
```bash
sudo apt install whatweb
whatweb https://example.com
whatweb -a 3 https://example.com      # Aggressive mode
whatweb --log-json=result.json https://example.com
```

Also use: **Wappalyzer** browser extension.

---

## Subdomain Enumeration

```bash
# AssetFinder
go install github.com/tomnomnom/assetfinder@latest
assetfinder --subs-only example.com > subdomains.txt

# Amass (more complete)
sudo apt install amass
amass enum -passive -d example.com

# Check which subdomains are live
go install github.com/tomnomnom/httprobe@latest
cat subdomains.txt | httprobe > live.txt
```

---

## Screenshot Multiple URLs

```bash
# Gowitness
go install github.com/sensepost/gowitness@latest
gowitness file -f urls.txt
gowitness server          # View results at http://localhost:7171
```

---

## WHOIS: Who Owns This Domain?

```bash
whois example.com
whois 93.184.216.34    # Also works for IPs

# Online: https://who.is | https://whois.domaintools.com
```

---

## SSL Certificates: Hidden Subdomains

```bash
curl -s "https://crt.sh/?q=%.example.com&output=json" | \
  python3 -m json.tool | grep name_value | sort -u

# Online: https://crt.sh
```

---

## Typosquatting: Detecting Phishing Domains

| Technique | Example (fbi.gov) |
|-----------|------------------|
| Addition | fbi**s**.gov |
| Substitution | f**p**i.gov |
| Homographic | fbi.g0v |
| Transposition | **bfi**.gov |

```bash
# Detect similar registered domains
sudo apt install dnstwist
dnstwist --registered fbi.gov
dnstwist --mxcheck fbi.gov      # Find phishing email domains
```

---

## Key Online Resources

| Tool | URL | Function |
|------|-----|---------|
| DNSdumpster | https://dnsdumpster.com | DNS map of a domain |
| SecurityTrails | https://securitytrails.com | DNS history, subdomains |
| VirusTotal | https://virustotal.com | URL/domain analysis |
| URLScan.io | https://urlscan.io | Detailed URL scan |

---

[← Module 02](02-advanced-search-dorks.md) | [Next: Module 04 — Profiles & Emails →](04-profiles-emails.md)
