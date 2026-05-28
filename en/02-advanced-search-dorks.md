# Module 02 — Advanced Search & Google Dorks
## 🟢 Level: Beginner

[← Module 01](01-environment-setup.md) | [Next: Module 03 →](03-web-reconnaissance.md)

---

## Boolean Operators

| Operator | Function | Example |
|----------|---------|---------|
| `AND` | Both terms must appear | `laptop AND cheap` |
| `OR` | At least one term | `laptop OR tablet` |
| `NOT` / `-` | Exclude term | `man -murdered` |
| `" "` | Exact phrase | `"cheap laptop"` |
| `*` | Wildcard | `police * station` |
| `( )` | Group operators | `(officer OR detective) AND badge` |

---

## Google Dorks: Professional-Level Searches

Google Dorks exploit Google's special operators to locate very specific information that normal searches miss.

### Operators by Function

```
# Search within specific sites
site:fbi.gov
site:*.gov filetype:pdf
site:linkedin.com/in "police officer"

# Search by file type
filetype:pdf site:police.uk
ext:xls OR ext:xlsx site:gov.uk
allintext:password filetype:log

# Search in specific parts of the page
intitle:"admin panel"          # In the title
inurl:login inurl:admin        # In the URL
intext:"email" intext:"@fbi.gov"  # In body text

# Historical/temporal searches
filetype:log after:2022 before:2024
"keyword" before:2020

# Social media
from:username site:twitter.com
#hashtag site:instagram.com
```

### Practical Dorks for Law Enforcement

```
# Find law enforcement profiles on LinkedIn
site:linkedin.com/in "police officer" OR "detective"

# Find exposed admin panels
intitle:"webcamxp 5"
intitle:"index of" "/mysql"

# Find exposed password files (forensics)
allintext:password filetype:log

# Find WordPress vulnerabilities in a domain
site:target.com inurl:wp-admin
site:target.com inurl:wp-content

# Find exposed documents with internal paths
ext:pdf intext:"c:\\users\\"
```

### Google Hacking Database (GHDB)

Thousands of categorised dorks:
- 🔗 [exploit-db.com/google-hacking-database](https://www.exploit-db.com/google-hacking-database)

### Dork Generation Tools

- 🔗 [DorkGenius](https://dorkgenius.com/) — AI-powered dork generation
- 🔗 [Advangle](http://advangle.com/) — Visual search builder

---

## Other Search Engines

> 💡 **Key rule:** Each search engine indexes different content. What you can't find on Google may be on Yandex or Bing.

| Engine | URL | Strength |
|--------|-----|----------|
| **DuckDuckGo** | https://duckduckgo.com | Privacy-focused |
| **Yandex** | https://yandex.com | **Superior for reverse image search** (facial recognition). Finds content removed from Google |
| **Bing** | https://bing.com | Alternative indexing |
| **YouTube** | youtube.com search | Video-specific |

> 🔑 **Real example:** Content removed from Western platforms (documentaries, videos) is often still indexed on Yandex.

---

## Search in the Target's Language

> *"If we search in the target's language, we find much more information and get higher quality results."*

Use **DeepL** (better than Google Translate): 🔗 [deepl.com](https://www.deepl.com)

---

## Tips for Better Results

**Too many results?**
- Add more relevant terms with `AND`
- Search in more specific fields (`intitle:`, `inurl:`)
- Use exact quotes

**Too few results?**
- Add synonyms with `OR`
- Try a different search engine
- Use wildcards (`*`)

---

## 📌 Module Summary

- Boolean operators are the foundation of advanced searches
- **Google Dorks** reveal information invisible to normal searches
- The **GHDB** at exploit-db.com is a repository of thousands of categorised dorks
- **Yandex** outperforms Google for reverse image searches and removed content
- Always **search in the target's language**

---

## 🏋️ CTF Exercises

**Exercise 1:** Build a dork to find profiles of police officers on LinkedIn.
<details><summary>Solution</summary>

```
site:linkedin.com/in "police officer" OR "law enforcement"
```
</details>

**Exercise 2:** Find exposed log files containing passwords.
<details><summary>Solution</summary>

```
allintext:password filetype:log
```
</details>

---

[← Module 01](01-environment-setup.md) | [Next: Module 03 — Web Reconnaissance →](03-web-reconnaissance.md)
