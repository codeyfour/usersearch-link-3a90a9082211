# Module 06 — Social Networks & Digital Identities
## 🟡 Level: Intermediate

[← Module 05](05-images-metadata-geolocation.md) | [Next: Module 07 →](07-network-infrastructure.md)

---

## Social Networks as Intelligence Sources

Social media is the richest OSINT source for personal information: identities, relationships, locations, routines, opinions and contacts.

### What to Look for in a Profile

| Category | Information |
|----------|-------------|
| **Identity** | Real name, nicknames, photo, date of birth |
| **Location** | Declared city, check-ins, photo backgrounds, geo-tags |
| **Relationships** | Friends, family, acquaintances, organisations |
| **Activity** | Posting times (reveal routines), active days |
| **Devices** | Photo metadata, "Posted from iPhone/Android" |
| **History** | Old posts often reveal much more |

---

## Fake Identities (Sock Puppets)

A **sock puppet** is a fake identity created to infiltrate communities or obtain information. As an investigator you need to know how to **detect** them.

### Warning Signs of a Fake Account

```
□ Recently created account
□ AI-generated profile picture → check at https://www.aiornot.com
□ Few followers but many accounts followed
□ Posts only about one topic, very uniform
□ No organic interaction (comments from real friends)
□ Inconsistent or empty account history
```

---

## Social Network Analysis (SNA)

SNA studies relationships between individuals to identify key actors, groups and power structures.

**Key concepts:**
- **Node:** Each individual/account
- **Edge/Link:** Relationship between two nodes
- **Centrality:** Importance of a node in the network
- **Cluster:** Group of tightly connected nodes

> **Real-world application:** Applying SNA to leaked Conti chat logs identified the most connected actors (leaders and managers) based on their communication patterns — even when they didn't identify themselves as such.

**Tool:** [Maltego](https://www.maltego.com) — Most powerful for visual SNA

---

## Platform-Specific Techniques

### Twitter/X Advanced Search

```
from:username          # Tweets from specific user
to:username            # Tweets mentioning a user
"exact phrase"         # Exact phrase
lang:en                # By language
since:2022-01-01       # From a date
until:2022-12-31       # Until a date
geocode:lat,lon,10km   # By geographical location
filter:media           # Only tweets with photos/videos
-filter:retweets       # Exclude retweets
```

🔗 [twitter.com/search-advanced](https://twitter.com/search-advanced)

### LinkedIn via Google Dorks

```
site:linkedin.com/in "police officer" "New York"
site:linkedin.com "company name" "job title" "city"
```

### Facebook ID Lookup

```
# Find numeric profile ID
https://findmyfbid.in/
https://lookup-id.com/

# Access directly with ID:
https://www.facebook.com/profile.php?id=NUMERIC_ID
```

---

## Telegram: Criminal Intelligence Channel

Telegram is widely used by criminal groups due to its privacy features.

### Search in Telegram

- 🔗 [tgstat.com](https://tgstat.com) — Channel statistics and search
- 🔗 [telemetr.io](https://telemetr.io) — Channel and group search
- Direct search in the app by terms or @username

### Intelligence channels for investigators

```
@darktracer_official   — Ransomware victim tracking
@DarkfeedNews          — Dark web threat news
@ransomwatcher         — Ransomware group monitor
```

---

## Behaviour Pattern Analysis

Posting schedules reveal valuable information:
- User **time zone**
- **Daily routines** (work, rest)
- **Active vs inactive** days

---

[← Module 05](05-images-metadata-geolocation.md) | [Next: Module 07 — Network Infrastructure →](07-network-infrastructure.md)
