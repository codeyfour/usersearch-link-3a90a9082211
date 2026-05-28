# Módulo 03 — Reconocimiento Web y Dominios
## 🟡 Nivel: Intermedio

[← Módulo 02](02-busqueda-avanzada-dorks.md) | [Siguiente: Módulo 04 →](04-perfiles-emails.md)

---

## ¿Por qué es útil el reconocimiento web en una investigación?

Cuando investigas a una persona, organización o grupo criminal, su **infraestructura web** es una mina de información:

- Revela identidades detrás de sitios web anónimos
- Muestra con qué otras entidades está relacionada
- Permite detectar dominios typosquatting (cibersuplantación)
- Puede revelar datos técnicos del operador (emails de contacto, dirección, teléfono)
- El historial de una web puede conservar información eliminada

---

## Wayback Machine: El Archivo de Internet

La **Wayback Machine** guarda copias históricas de sitios web. Ideal para recuperar contenido eliminado o ver cómo era una web en el pasado.

- 🔗 [web.archive.org](https://web.archive.org)

### Herramienta: waybackurls

Obtiene todas las URLs históricas indexadas de un dominio:

```bash
# Instalación
go install github.com/tomnomnom/waybackurls@latest

# Uso básico
waybackurls ejemplo.com

# Guardar resultados
waybackurls ejemplo.com > urls_historicas.txt

# Filtrar solo URLs con parámetros (útil para vulnerabilidades)
waybackurls ejemplo.com | grep "?"
```

> 💡 **Caso práctico:** Un sospechoso eliminó su web, pero gracias a Wayback Machine recuperas los contenidos anteriores, incluyendo datos de contacto e imágenes.

---

## Identificar Tecnologías de un Sitio Web

### WhatWeb

Identifica el CMS, servidor web, frameworks y otras tecnologías que usa un sitio:

```bash
# Instalación (incluida en Kali Linux)
sudo apt install whatweb

# Uso básico
whatweb https://ejemplo.com

# Modo agresivo (más información, más ruido)
whatweb -a 3 https://ejemplo.com

# Escanear múltiples URLs
whatweb --input-file urls.txt

# Guardar en formato JSON
whatweb --log-json=resultado.json https://ejemplo.com
```

**Ejemplo de salida:**
```
https://ejemplo.com [200 OK] Apache[2.4.41], Bootstrap, 
Country[SPAIN][ES], Email[admin@ejemplo.com], 
HTML5, HTTPServer[Apache/2.4.41 (Ubuntu)], 
IP[93.184.216.34], JQuery[3.5.1], WordPress[5.8]
```

### Wappalyzer (extensión de navegador)
- 🔗 Disponible para Firefox y Chrome
- Muestra tecnologías con solo visitar la web

---

## Enumeración de Subdominios

Los subdominios revelan servicios adicionales de una organización: correo, VPN, intranet, etc.

### AssetFinder

```bash
# Instalación
go install github.com/tomnomnom/assetfinder@latest

# Uso
assetfinder --subs-only ejemplo.com

# Guardar resultados
assetfinder --subs-only ejemplo.com > subdominios.txt
```

### Amass (más completo)

```bash
# Instalación
sudo apt install amass

# Enumeración pasiva (sin contactar directamente el objetivo)
amass enum -passive -d ejemplo.com

# Enumeración activa
amass enum -active -d ejemplo.com

# Con más fuentes (requiere API keys)
amass enum -d ejemplo.com -config ~/.config/amass/config.ini
```

### HTTProbe: Comprobar qué subdominios están activos

```bash
# Instalación
go install github.com/tomnomnom/httprobe@latest

# Uso: pasar lista de subdominios y comprobar cuáles responden
cat subdominios.txt | httprobe

# Guardar solo los que responden
cat subdominios.txt | httprobe > activos.txt
```

---

## Capturas de Pantalla Masivas

Cuando tienes una lista de URLs, las capturas de pantalla permiten revisar rápidamente el contenido sin visitar cada web manualmente.

### Gowitness

```bash
# Instalación
go install github.com/sensepost/gowitness@latest

# Captura de una sola URL
gowitness single https://ejemplo.com

# Captura de múltiples URLs desde archivo
gowitness file -f urls.txt

# Ver resultados en servidor web local
gowitness server
# Acceder en el navegador: http://localhost:7171
```

### Aquatone

```bash
# Instalación - descargar release desde GitHub
# https://github.com/michenriksen/aquatone/releases

# Uso típico: combinar con assetfinder
assetfinder ejemplo.com | aquatone
```

---

## WHOIS: ¿Quién registró este dominio?

WHOIS es un protocolo que permite consultar la información de registro de un dominio.

```bash
# Consulta WHOIS
whois ejemplo.com
whois 8.8.8.8   # También funciona con IPs

# Herramientas online:
# https://who.is
# https://whois.domaintools.com
```

> ⚠️ Desde la entrada en vigor del GDPR, muchos registros WHOIS están anonimizados. Sin embargo, datos históricos pueden estar disponibles en servicios como [DomainTools](https://whois.domaintools.com).

### Información útil del WHOIS:
- Nombre del registrante y organización
- Email de contacto
- Dirección postal
- Fechas de registro y expiración
- Servidor de nombres (DNS)
- Registrador

---

## Certificados SSL: Una Mina de Subdominios

Los certificados SSL/TLS a menudo revelan subdominios que no están en DNS público.

```bash
# Consultar certificados en crt.sh
curl -s "https://crt.sh/?q=%.ejemplo.com&output=json" | \
  python3 -m json.tool | \
  grep name_value | \
  sort -u
```

- 🔗 [crt.sh](https://crt.sh) — Búsqueda online de certificados

---

## Cibersquatting y Dominios Typosquatting

El **cibersquatting** es la técnica de registrar dominios similares a los legítimos para engañar a usuarios. Como investigador, te permite:
1. Detectar ataques de phishing contra tu institución
2. Identificar campañas de suplantación de identidad

### Técnicas de typosquatting

| Técnica | Ejemplo (guardiacivil.es) |
|---------|--------------------------|
| **Adición** | guardiacivil**s**.es |
| **Sustitución** | guardiacivi**l** → guardiacivi**b**.es |
| **Homográfico** | guardiaciviI.es (I mayúscula ≈ l minúscula) |
| **Separación** | guardia-civil.es |
| **Inserción** | guardia**s**civil.es |
| **Omisión** | guardiacivi.es |
| **Subdominio** | guardia.civil.es |
| **Transposición** | g**ua**rdiacivil → g**au**rdiacivil.es |
| **Cambio de TLD** | guardiacivil**.eu** |

### dnstwist: Detectar typosquatting automáticamente

```bash
# Instalación
sudo apt install dnstwist
# o:
pip install dnstwist --break-system-packages

# Uso básico
dnstwist guardiacivil.es

# Con más información
dnstwist --registered guardiacivil.es

# Buscar dominios similares registrados con MX (para phishing de correo)
dnstwist --mxcheck guardiacivil.es

# Formato JSON
dnstwist --format json guardiacivil.es > resultados.json
```

---

## Recursos Online para Reconocimiento Web

| Herramienta | URL | Función |
|-------------|-----|---------|
| Shodan | https://shodan.io | Dispositivos conectados a internet (ver Módulo 07) |
| BuiltWith | https://builtwith.com | Tecnologías usadas en una web |
| SecurityTrails | https://securitytrails.com | Historial DNS, subdominios |
| DNSdumpster | https://dnsdumpster.com | Mapa DNS de un dominio |
| VirusTotal | https://virustotal.com | Análisis de URLs, archivos, IPs |
| URLScan.io | https://urlscan.io | Análisis detallado de una URL |
| Wayback Machine | https://web.archive.org | Archivo histórico de webs |

---

## 📌 Resumen del Módulo

- La **Wayback Machine** permite recuperar contenido eliminado de webs
- **WhatWeb** identifica tecnologías de un sitio sin necesidad de acceder con credenciales
- **AssetFinder + HTTProbe** localizan subdominios activos de un dominio objetivo
- **WHOIS** revela datos del registrante de un dominio (aunque a veces están anonimizados)
- Los **certificados SSL** en crt.sh revelan subdominios no publicados
- **dnstwist** detecta dominios typosquatting para identificar ataques de phishing

---

## 🏋️ Ejercicio Práctico

1. Elige un dominio público (p.ej. `policia.es`)
2. Realiza una búsqueda WHOIS
3. Enumera sus subdominios con `assetfinder`
4. Verifica cuáles están activos con `httprobe`
5. Busca en crt.sh subdominios en sus certificados SSL
6. Ejecuta `dnstwist` para detectar posibles dominios typosquatting
7. Consulta la Wayback Machine para ver el historial de la web principal

---

[← Módulo 02](02-busqueda-avanzada-dorks.md) | [Siguiente: Módulo 04 — Perfiles y Emails →](04-perfiles-emails.md)
