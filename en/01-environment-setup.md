# Module 01 — Setting Up Your Work Environment
## 🟢 Level: Beginner

[← Module 00](00-introduction-osint.md) | [Next: Module 02 →](02-advanced-search-dorks.md)

---

## Why a Dedicated Environment?

1. **Separation of environments** — Never mix personal activity with investigations
2. **Operational anonymity** — Avoid alerting the subject under investigation
3. **Reproducibility** — Be able to repeat the exact same process
4. **Security** — Avoid compromising your main machine when visiting potentially dangerous sites

---

## Virtual Machine: Your Investigation Lab

### Virtualisation Software

| Option | URL | Notes |
|--------|-----|-------|
| **VMware Workstation Pro** | https://www.vmware.com/products/workstation-player.html | Free for personal use (recommended) |
| **VirtualBox** | https://www.virtualbox.org/wiki/Downloads | Free, open source |

### Recommended OS: Kali Linux

- 🔗 [kali.org/get-kali/#kali-virtual-machines](https://www.kali.org/get-kali/#kali-virtual-machines)
- Download the `.ova` image and import directly
- Hundreds of pre-installed OSINT and security tools

**Other options:** [Parrot OS](https://www.parrotsec.org) (lighter), [Ubuntu](https://ubuntu.com) (friendlier for beginners)

```bash
# First boot — update the system:
sudo apt update && sudo apt upgrade -y
```

---

## Essential Linux Commands

```bash
pwd                    # Where am I?
ls -la                 # List files (with hidden files)
cd /path/to/dir        # Change directory
mkdir folder           # Create directory
cp source dest         # Copy
mv source dest         # Move/rename
rm file                # Delete file (no recycle bin!)
cat file.txt           # Display file content
grep -r "text" /path/  # Search text in files
find / -name "file"    # Find file by name

# Download files
wget https://url.com/file
curl -O https://url.com/file

# Network
ip a                   # Network interfaces
nslookup domain.com    # DNS query
dig domain.com         # Detailed DNS query

# Verify file integrity
sha256sum file         # Generate SHA256 hash
md5sum file            # Generate MD5 hash
# Windows PowerShell:
# Get-FileHash .\file -Algorithm SHA256
```

---

## Browser Configuration for OSINT

Use **Firefox** as your investigation browser with these essential extensions:

| Extension | Function |
|-----------|---------|
| **FoxyProxy** | Proxy management by rules |
| **SingleFile** | Save complete web pages as single HTML |
| **Wappalyzer** | Identify web technologies |
| **uBlock Origin** | Block trackers |
| **Reverse Image Search** | Reverse image lookup |

Curated list: 🔗 [github.com/osintambition/Awesome-Browser-Extensions-for-OSINT](https://github.com/osintambition/Awesome-Browser-Extensions-for-OSINT)

Bookmarks collection: 🔗 [github.com/cipher387/osint_stuff_tool_collection](https://github.com/cipher387/osint_stuff_tool_collection)

---

## VPN and Tor: Protecting Your Identity

### VPN
| Option | URL | Notes |
|--------|-----|-------|
| ProtonVPN | https://protonvpn.com | No-logs policy verified, Switzerland |
| Mullvad | https://mullvad.net | Anonymous payments accepted |
| TunnelBear | https://www.tunnelbear.com | Free tier, limited |

> ⚠️ Free VPNs often log your activity and sell it. Avoid them in real investigations.

### Tor: Advanced Anonymity

Tor routes your traffic through multiple encrypted nodes. Each node only knows the previous and next hop.

```bash
# Install Tor and Proxychains
sudo apt install tor proxychains4

# Start Tor service
sudo systemctl start tor

# Route any tool through Tor
proxychains4 curl https://check.torproject.org
proxychains4 nmap -sT target.com

# Or use Tor Browser directly:
# https://www.torproject.org/download/
```

---

## Investigation Accounts

Never use your personal accounts in investigations.

| Need | Tool | Notes |
|------|------|-------|
| Email | [ProtonMail](https://proton.me/mail) | No phone needed, E2E encrypted |
| Temp email | [Guerrilla Mail](https://www.guerrillamail.com) | Disposable |
| Phone number | [Hushed](https://hushed.com) | Virtual numbers |
| Passwords | [KeePass](https://keepass.info) | Local password manager |

---

## Operational Security Checklist

```
□ VM started?
□ Using investigation browser (not personal)?
□ VPN or Tor active?
□ Investigation folder created for documentation?
□ Intelligence Requirements defined?
□ Legal framework clear for this investigation?
```

---

## 📌 Module Summary

- Always use a **virtual machine** for investigations
- Kali Linux is the most complete OS for OSINT
- **Firefox + OSINT extensions** as your work browser  
- **VPN + Tor** to protect your identity
- Never use personal accounts in investigations
- **Document everything** from the very beginning

---

[← Module 00](00-introduction-osint.md) | [Next: Module 02 — Advanced Search & Dorks →](02-advanced-search-dorks.md)
