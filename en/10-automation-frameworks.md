# Module 10 — Automation & OSINT Frameworks
## 🔴 Level: Expert

[← Module 09](09-cyber-intelligence-threats.md) | [Next: Module 11 →](11-legal-framework-reports.md)

---

## Why Automate?

In a real OSINT investigation, the volume of data to process is enormous. Automation allows you to:
- Monitor targets continuously without manual intervention
- Correlate information from multiple sources automatically
- Detect changes and developments in real time
- Save hours of repetitive manual work

---

## TheHarvester: Multi-Source Collection

TheHarvester gathers emails, names, subdomains, IPs and URLs from multiple sources in a single query:

```bash
# Installation (included in Kali Linux)
sudo apt install theharvester

# Basic search using all sources
theHarvester -d company.com -b all

# By specific sources
theHarvester -d company.com -b google
theHarvester -d company.com -b linkedin
theHarvester -d company.com -b shodan
theHarvester -d company.com -b github

# Limit results
theHarvester -d company.com -b all -l 500

# Save to HTML
theHarvester -d company.com -b all -f results.html

# Search in IP ranges
theHarvester -d company.com -b all -n -c
```

**Available sources:** google, bing, yahoo, linkedin, twitter, shodan, censys, github, securitytrails, otx, and many more.

---

## Spiderfoot: Complete Automated OSINT

**Spiderfoot** is one of the most comprehensive OSINT frameworks. It automates information collection from over 200 data sources:

- 🔗 [spiderfoot.net](https://www.spiderfoot.net)
- 🔗 [github.com/smicallef/spiderfoot](https://github.com/smicallef/spiderfoot)

```bash
# Installation
sudo apt install spiderfoot
# Or from GitHub:
git clone https://github.com/smicallef/spiderfoot.git
cd spiderfoot
pip install -r requirements.txt --break-system-packages

# Start the web interface
python3 sf.py -l 127.0.0.1:5001

# Access in browser: http://127.0.0.1:5001
```

### Spiderfoot Use Cases

1. **Person investigation:** Full name → emails, social networks, addresses, phones
2. **Company investigation:** Domain → infrastructure, employees, vulnerabilities, leaks
3. **IP/Domain investigation:** Reputation, DNS history, services, relationships
4. **Email investigation:** Associated accounts, breaches, organization

---

## Maltego: Relationship Visualization

**Maltego** is the most powerful tool for visualizing relationships between entities in graphical format. Ideal for understanding networks of people, organizations, and infrastructure.

- 🔗 [maltego.com](https://www.maltego.com)
- Free version: Maltego CE (Community Edition)

### Basic Concepts

- **Entity:** Any element (person, email, domain, IP, etc.)
- **Transform:** Action that obtains new information from an entity
- **Graph:** The visual map of all relationships

### Example Investigation with Maltego

```
Starting point: Email target@gmail.com

Applied transforms:
1. Email → Person name (linked name)
2. Email → Social networks (social profiles)
3. Person → Phone numbers (associated phones)
4. Email → Domain (company domain)
5. Domain → IPs (infrastructure)
6. Domain → Subdomains
7. IP → Location (geolocation)
8. IP → Organizations (registering organization)
```

---

## Recon-ng: Modular Framework

**Recon-ng** is a web reconnaissance framework with modular architecture, similar to Metasploit but focused on OSINT:

```bash
# Installation (included in Kali Linux)
sudo apt install recon-ng

# Start
recon-ng

# View available modules
[recon-ng] > marketplace search

# Install modules
[recon-ng] > marketplace install recon/domains-hosts/hackertarget
[recon-ng] > marketplace install recon/profiles-profiles/twitter_mentioned

# Create workspace for the investigation
[recon-ng] > workspaces create company_investigation

# Add target domain
[recon-ng][company_investigation] > db insert domains company.com

# Execute module
[recon-ng][company_investigation] > modules load recon/domains-hosts/hackertarget
[recon-ng][company_investigation][hackertarget] > run

# View results
[recon-ng][company_investigation] > show hosts
[recon-ng][company_investigation] > show emails
```

---

## Maryam: OWASP OSINT Framework

Open-source OSINT framework with modules for multiple investigations:

- 🔗 [owasp.org/www-project-maryam](https://owasp.org/www-project-maryam/)

```bash
# Installation
pip install maryam --break-system-packages

# Start
maryam

# Search across multiple engines
[maryam] > use search/bing
[maryam][bing] > set QUERY "target"
[maryam][bing] > run
```

---

## ELK Stack: Automation & Monitoring

The **ELK Stack** (Elasticsearch + Logstash + Kibana) allows storing, processing and visualizing large volumes of OSINT data in a professional manner.

### Components

```
Logstash  → Collect, transform, and ship data
           (reads from files, APIs, Twitter, etc.)

Elasticsearch → Store and search data efficiently
               (search-oriented database)

Kibana → Visualize data with interactive dashboards
        (charts, maps, dynamic tables)
```

### Installation with Docker Compose

```yaml
# docker-compose.yml (basic)
version: '3'
services:
  elasticsearch:
    image: elasticsearch:8.8.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
  
  kibana:
    image: kibana:8.8.0
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
  
  logstash:
    image: logstash:8.8.0
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline
    depends_on:
      - elasticsearch
```

```bash
# Start the stack
docker-compose up -d

# Access Kibana
# http://localhost:5601
```

### Use Case: Ransomware Victim Monitoring

```ruby
# File: pipeline_ransom.conf (for Logstash)
input {
  file {
    path => "/home/osint/victims.csv"
    start_position => "beginning"
  }
}

filter {
  csv {
    separator => ","
    columns => ["date", "group", "company", "country", "sector", "url"]
  }
  date {
    match => ["date", "yyyy-MM-dd"]
    target => "detected_date"
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "ransom_victims"
  }
}
```

```bash
# Run the pipeline
./bin/logstash -f pipeline_ransom.conf
```

### Use Case: Automatic TTP Extraction from MITRE ATT&CK

```bash
# Python script to extract TTPs from MITRE ATT&CK actors
# and send them to Elasticsearch

cd /home/osint/tools/attack_mitre
source venv/bin/activate

# Create file with actors to analyze
echo -e "Conti\nLockBit\nBlackCat" > actors.txt

# Run extraction
python3 main.py -f actors.txt --type actors
python3 main.py -f actors.txt --type ttps

# Data is automatically sent to Elasticsearch
# Create Kibana visualizations for analysis
```

---

## Social Media Monitoring with APIs

### Twitter/X Monitoring with ELK

```ruby
# logstash - twitter_recon.conf
input {
  twitter {
    consumer_key => "YOUR_CONSUMER_KEY"
    consumer_secret => "YOUR_CONSUMER_SECRET"
    oauth_token => "YOUR_TOKEN"
    oauth_token_secret => "YOUR_TOKEN_SECRET"
    keywords => ["ransomware", "lockbit", "cyberattack"]
    languages => ["en", "es"]
    full_tweet => true
    ignore_retweets => true
  }
}

filter {
  mutate {
    gsub => ["[source]", "<[^>]+>", ""]
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "twitter_osint"
  }
}
```

```bash
# Run real-time monitoring
cd /tools/Twitter_API_ELK/
./bin/logstash -f twitter_recon.conf
```

---

## Complete OSINT Workflow

### Playbook for investigating a ransomware incident

```
PHASE 1: PLANNING (15–30 min)
  1. Define Intelligence Requirements (IR)
  2. Identify starting point (hash, domain, actor)
  3. Create workspace in Recon-ng or Maltego
  4. Document in investigation template

PHASE 2: COLLECTION (1–4 hours)
  1. VirusTotal → Hash/IOC analysis
  2. AlienVault OTX → Related pulses
  3. MITRE ATT&CK → Actor TTPs
  4. TheHarvester/Spiderfoot → Domain information
  5. DarkFeed/DarkTracer → Victimology
  6. Shodan → C2 infrastructure
  
PHASE 3: ANALYSIS (2–8 hours)
  1. Correlate IOCs across platforms
  2. Map TTPs in ATT&CK Navigator
  3. Identify victimology patterns
  4. Evaluate each data point with Admiralty Code (A-F, 1-6)
  5. Visualize relationships in Maltego
  
PHASE 4: REPORT
  1. Strategic level: executive summary
  2. Operational level: TTPs and campaigns
  3. Tactical level: IOCs for blocking/detection
  4. Recommendations
```

---

## 📌 Module Summary

- **TheHarvester** automates collection of emails, subdomains and IPs from multiple sources
- **Spiderfoot** is the most complete OSINT framework with over 200 modules
- **Maltego** graphically visualizes relationships between entities
- **Recon-ng** is a modular framework with Metasploit-like architecture
- The **ELK Stack** allows storing, processing, and visualizing large OSINT data volumes
- Automated Twitter/X monitoring enables real-time threat detection

---

## 🏋️ Practical Exercise

1. Install and run Spiderfoot against a public domain, document the results
2. Install Maltego CE and investigate an example domain with basic transforms
3. Run TheHarvester against a known domain and export results to HTML
4. Deploy the ELK Stack with Docker Compose and create a basic dashboard
5. Design a complete playbook for investigating a corporate phishing case

---

[← Module 09](09-cyber-intelligence-threats.md) | [Next: Module 11 — Legal Framework & Reports →](11-legal-framework-reports.md)
