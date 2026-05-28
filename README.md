<div align="center">

<img src="assets/logo.png" alt="ARGOS OSINT" width="400"/>

<br/>

# ARGOS OSINT

**Guía práctica de Inteligencia en Fuentes Abiertas**  
*De principiante a experto · Español & English*

<br/>

![Módulos](https://img.shields.io/badge/Módulos-12-0d1117?style=for-the-badge&logo=gitbook&logoColor=silver)
![Nivel](https://img.shields.io/badge/Nivel-Básico_›_Experto-0d1117?style=for-the-badge&logo=target&logoColor=silver)
![Idiomas](https://img.shields.io/badge/Idiomas-ES_·_EN-0d1117?style=for-the-badge&logo=googletranslate&logoColor=silver)
![Licencia](https://img.shields.io/badge/Licencia-MIT-0d1117?style=for-the-badge&logo=opensourceinitiative&logoColor=silver)

<br/>

> *"El ojo que todo lo ve no actúa en la oscuridad — actúa con la luz de la información."*

<br/>

[📖 Ver en Inglés](README_EN.md) · [🐛 Reportar un error](../../issues) · [💡 Sugerir contenido](../../issues)

</div>

---

## ¿Qué es ARGOS OSINT?

**ARGOS** es una guía de código abierto para aprender inteligencia en fuentes abiertas (OSINT) desde cero hasta nivel experto. Organizada en 12 módulos progresivos, cubre desde la preparación del entorno y los primeros Google Dorks hasta la ciberinteligencia avanzada, la monitorización de grupos de ransomware y el uso profesional del Stack ELK.

El nombre hace referencia al gigante mitológico griego **Argos Panoptes** — el ser de los 100 ojos que todo lo veía. Metáfora perfecta del investigador OSINT.

> ⚠️ **Aviso legal:** Todo el contenido tiene fines exclusivamente educativos. El uso de estas técnicas debe realizarse siempre dentro del marco legal vigente. El OSINT trabaja exclusivamente con información **pública y de libre acceso**.

---

## 📚 Módulos

| # | Módulo | Nivel |
|---|--------|-------|
| [00](es/00-introduccion-osint.md) | Introducción al OSINT — Conceptos, ciclo de inteligencia y Código Almirante | 🟢 Básico |
| [01](es/01-entorno-preparacion.md) | Preparación del Entorno — VM, Kali Linux, OPSEC y anonimato | 🟢 Básico |
| [02](es/02-busqueda-avanzada-dorks.md) | Búsqueda Avanzada — Google Dorks, operadores booleanos y GHDB | 🟢 Básico |
| [03](es/03-reconocimiento-web.md) | Reconocimiento Web — Wayback Machine, WHOIS, subdominios y certificados | 🟡 Intermedio |
| [04](es/04-perfiles-emails.md) | Perfiles y Emails — Sherlock, epieos, HaveIBeenPwned y gitrecon | 🟡 Intermedio |
| [05](es/05-imagenes-metadatos-geolocalizacion.md) | Imágenes y Geolocalización — ExifTool, búsqueda inversa y análisis de sombras | 🟡 Intermedio |
| [06](es/06-redes-sociales-identidades.md) | Redes Sociales — Sock puppets, análisis de redes y perfiles en plataformas | 🟡 Intermedio |
| [07](es/07-infraestructura-red.md) | Infraestructura de Red — DNS, Shodan, geolocalización IP y criptomonedas | 🟠 Avanzado |
| [08](es/08-dark-web-underground.md) | Dark Web — Tor, foros underground, mercados negros y monitorización ransomware | 🟠 Avanzado |
| [09](es/09-ciberinteligencia-amenazas.md) | Ciberinteligencia — VirusTotal, MITRE ATT&CK, análisis de IOCs y modelo RaaS | 🔴 Experto |
| [10](es/10-automatizacion-frameworks.md) | Automatización — TheHarvester, Spiderfoot, Maltego, Recon-ng y Stack ELK | 🔴 Experto |
| [11](es/11-legal-informes.md) | Marco Legal e Informes — Cadena de custodia, plantillas y solicitudes a plataformas | 🟠 Avanzado |

---

## 🛠️ Herramientas que aprenderás

<div align="center">

`Sherlock` · `Shodan` · `Maltego` · `TheHarvester` · `Spiderfoot` · `Recon-ng`  
`ExifTool` · `VirusTotal` · `AlienVault OTX` · `MITRE ATT&CK` · `Tor Browser`  
`Google Dorks` · `Wayback Machine` · `crt.sh` · `DarkFeed` · `ELK Stack`

</div>

---

## 🗺️ Ruta de Aprendizaje

```
🟢 BÁSICO          🟡 INTERMEDIO        🟠 AVANZADO          🔴 EXPERTO
─────────────      ──────────────       ─────────────        ──────────────
Módulo 00          Módulo 03            Módulo 07            Módulo 09
Conceptos OSINT    Reconocimiento web   Red e IP             CTI & IOCs

Módulo 01          Módulo 04            Módulo 08            Módulo 10
Entorno seguro     Perfiles & emails    Dark Web             Automatización

Módulo 02          Módulo 05            Módulo 11
Google Dorks       Imágenes & geo       Marco legal

                   Módulo 06
                   Redes sociales
```

---

## ⚡ Inicio Rápido

```bash
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/argos-osint.git
cd argos-osint

# Empezar desde el principio
cat es/00-introduccion-osint.md
```

O si prefieres, navega directamente desde el [Módulo 00 →](es/00-introduccion-osint.md)

---

## 📋 Metodología

Cada módulo sigue el **Ciclo de Inteligencia**:

```
Planificación → Recolección → Procesamiento → Análisis → Difusión
```

Y está estructurado en:
- Explicación teórica desde cero
- Herramientas con comandos listos para usar
- Casos de uso reales
- Ejercicio práctico al final

---

## 🌐 English Version

> The full English version of this course is available in the [`en/`](en/) folder.  
> See [README_EN.md](README_EN.md) for the English index.

---

## 🔗 Recursos Complementarios

| Recurso | Descripción |
|---------|-------------|
| [OSINT Framework](https://osintframework.com/) | Mapa visual interactivo de herramientas OSINT |
| [Bellingcat Toolkit](https://bellingcat.gitbook.io/toolkit/) | Herramientas de investigación periodística |
| [IntelTechniques](https://inteltechniques.com/tools/) | Herramientas de Michael Bazzell |
| [awesome-osint](https://github.com/jivoi/awesome-osint) | Lista curada de recursos OSINT |
| [Trace Labs CTF](https://www.tracelabs.org/) | Competiciones OSINT para practicar |
| [OSINT Exercises](https://gralhix.com/list-of-osint-exercises/) | Ejercicios prácticos con solución |

---

<div align="center">

*Contribuciones bienvenidas — abre un issue o pull request*

</div>
