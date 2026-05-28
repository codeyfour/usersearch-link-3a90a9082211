# Module 05 — Images, Metadata & Geolocation
## 🟡 Level: Intermediate

[← Module 04](04-profiles-emails.md) | [Next: Module 06 →](06-social-networks-identities.md)

---

## Metadata: Hidden Information in Files

**Metadata** is data about data. Every digital file contains technical information about its creation and content.

| Type | Description | Examples |
|------|-------------|---------|
| **Descriptive** | Who, what, when, where | Photographer name, date, GPS coordinates |
| **Structural** | How the file is built | JPEG format, resolution, colour mode |
| **Administrative** | File management | Owner, licence, creation/modification date, software |

### Real-World Cases

- **John McAfee located in Guatemala** — GPS coordinates embedded in a selfie he published while wanted internationally
- **AstraZeneca vaccine contract** — EU published a PDF with hidden content in bookmark metadata
- **MH17 investigation** — Bellingcat used image/video metadata to identify the missile type, origin and perpetrators

---

## ExifTool: The Standard Metadata Tool

```bash
sudo apt install exiftool

exiftool photo.jpg                    # All metadata
exiftool document.pdf                  # PDF metadata
exiftool -GPS* photo.jpg              # Only GPS coordinates
exiftool -Author document.pdf         # Only author
exiftool -csv /folder/ > meta.csv     # Export to CSV
exiftool -all= photo.jpg              # REMOVE all metadata
```

### Pymeta: Metadata from Public Documents

```bash
git clone https://github.com/m8r0wn/pymeta.git
cd pymeta && pip install -r requirements.txt --break-system-packages
python3 pymeta.py -d company.com -t pdf    # Find PDFs and extract metadata
```

> 💡 **Use case:** Running Pymeta against a company domain can reveal employee names, internal directory structures and software versions through public document metadata.

---

## Reverse Image Search

| Service | URL | Strength |
|---------|-----|---------|
| **Yandex Images** | https://yandex.com/images/ | **Best for facial recognition** |
| **Google Images** | https://images.google.com | Most popular |
| **Bing Visual Search** | https://www.bing.com/visualsearch | Good alternative |
| **TinEye** | https://tineye.com | Exact image tracking |
| **PimEyes** | https://pimeyes.com | Facial recognition specialist |

**Tips:**
1. Start with **Yandex** — superior for facial recognition
2. Crop to isolate the face or object of interest
3. Remove background: https://cleanup.pictures/
4. Try multiple different crops

---

## Image Geolocation

Determine **where a photo was taken** from visual clues:

**Clues to analyse:**
- Architecture style (varies by region/country)
- Vegetation (characteristic plants for each area)
- Traffic signs (format varies by country)
- Vehicle number plates (reveal country/region)
- Language on signs
- Electrical infrastructure (poles, cables, transformers)
- **Shadows** (reveal sun position → time and latitude)

### Tools

| Tool | URL | Function |
|------|-----|---------|
| **GeoHints** | https://geohints.com | Visual clues guide by country |
| **SunCalc** | https://www.suncalc.org | Sun position by date, time and place |
| **ShadowFinder** | colab.research.google.com/github/Bellingcat/ShadowFinder | Geolocation via shadows |
| **GeoEstimation** | https://labs.tib.eu/geoestimation | AI-based location estimation |
| **Carnet.ai** | https://carnet.ai | Vehicle identification from images |

### Shadow Analysis Process

1. Identify objects with measurable shadows
2. Measure shadow angle relative to north
3. Estimate shadow length relative to object
4. Use SunCalc to find places/times producing that solar pattern
5. Combine with other visual clues to confirm

---

## Image Authenticity Verification

Before using an image as evidence, verify it hasn't been manipulated:

- 🔗 [Forensically](https://29a.ch/photo-forensics/) — Manipulation analysis
- 🔗 [FotoForensics](https://fotoforensics.com) — Error Level Analysis
- 🔗 [AI or Not](https://www.aiornot.com) — Detect AI-generated images
- 🔗 [Am I Real](https://seintpl.github.io/AmIReal/) — Detect AI-generated faces

---

[← Module 04](04-profiles-emails.md) | [Next: Module 06 — Social Networks & Identities →](06-social-networks-identities.md)
