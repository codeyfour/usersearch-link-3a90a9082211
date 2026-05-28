# Módulo 07 — Infraestructura de Red: DNS, IP y Shodan
## 🟠 Nivel: Avanzado

[← Módulo 06](06-redes-sociales-identidades.md) | [Siguiente: Módulo 08 →](08-dark-web-underground.md)

---

## Conceptos Básicos de Red

### IP: La Dirección de Internet

Una **dirección IP** es el identificador único de un dispositivo en internet.

```
IP Pública:   Visible en internet (asignada por el ISP)
IP Privada:   Red local (192.168.x.x, 10.x.x.x, 172.16-31.x.x)
IPv4:         4 bloques de números (93.184.216.34)
IPv6:         Formato hexadecimal (2001:0db8:85a3::8a2e:0370:7334)
```

### DNS: El Sistema de Nombres de Internet

El **Domain Name System** traduce nombres de dominio (ejemplo.com) a direcciones IP.

```bash
# Consultar la IP de un dominio
nslookup ejemplo.com
dig ejemplo.com

# Consultar registros DNS específicos
dig ejemplo.com A          # Registro A (IPv4)
dig ejemplo.com AAAA       # Registro AAAA (IPv6)
dig ejemplo.com MX         # Servidores de correo
dig ejemplo.com TXT        # Registros de texto (SPF, DKIM...)
dig ejemplo.com NS         # Servidores de nombres
dig ejemplo.com ANY        # Todos los registros

# Transferencia de zona (si está mal configurado, revela todos los registros)
dig axfr @ns1.ejemplo.com ejemplo.com
```

### WHOIS: El Registro de Dominios

```bash
# Consultar quién registró un dominio
whois ejemplo.com

# Consultar información de una IP
whois 93.184.216.34

# Herramientas online
# https://who.is
# https://whois.domaintools.com (historial)
# https://centralops.net
```

---

## Reconocimiento Pasivo de IPs y Dominios

### Shodan: El Buscador de Dispositivos Conectados

**Shodan** es un motor de búsqueda para dispositivos conectados a internet. A diferencia de Google (que indexa páginas web), Shodan indexa servicios, puertos abiertos, banners de software y vulnerabilidades.

- 🔗 [shodan.io](https://www.shodan.io)

> 💡 **Para investigadores policiales:** Shodan permite identificar qué servicios expone una organización, qué versiones de software usa (y si son vulnerables) y qué dispositivos tiene conectados a internet — todo sin contactar directamente con el objetivo.

#### Búsquedas básicas en Shodan

```
# Buscar por organización
org:"Guardia Civil"

# Buscar por país
country:ES port:3389

# Buscar por ciudad
city:"Madrid" port:80

# Buscar dispositivos con puertos específicos abiertos
port:22 country:ES            # SSH expuesto en España
port:3389 country:ES          # RDP expuesto (acceso remoto Windows)
port:445 country:ES           # SMB (compartición de archivos Windows)

# Buscar cámaras IP
"Hikvision" country:ES
title:"webcam" country:ES
has_screenshot:true port:554  # Cámaras RTSP con captura

# Buscar paneles de administración
title:"router admin" country:ES
title:"Mikrotik Router" country:ES

# Buscar ICS/SCADA (infraestructuras críticas)
"Modbus" country:ES
"Siemens" port:102 country:ES
```

#### Filtros avanzados de Shodan

```
hostname:ejemplo.com        # Buscar por nombre de host
net:93.184.216.0/24         # Buscar en un rango de IPs
os:"Windows"                # Por sistema operativo
product:"Apache"            # Por producto
version:"2.4.41"            # Por versión específica
vuln:CVE-2021-44228         # Dispositivos vulnerables a Log4Shell
ssl.cert.subject.cn:*.ejemplo.com  # Certificados de un dominio
```

#### Shodan CLI

```bash
# Instalar cliente de Shodan
pip install shodan --break-system-packages

# Inicializar con tu API key (registro gratuito)
shodan init TU_API_KEY

# Buscar desde terminal
shodan search "Hikvision" --fields ip_str,port,org

# Información sobre una IP
shodan host 93.184.216.34

# Estadísticas de una búsqueda
shodan count "Apache" country:ES

# Descargar resultados
shodan download resultados "Apache" country:ES
shodan parse --fields ip_str,port,org resultados.json.gz
```

---

## Análisis de una Dirección IP

Cuando obtienes una IP en una investigación (de un correo, un log de acceso, etc.):

### Geolocalización de IP

```bash
# Herramientas online:
# https://ipinfo.io/IP_ADDRESS
# https://ipgeolocation.io
# https://maxmind.com

# Con curl
curl https://ipinfo.io/93.184.216.34
curl https://ip-api.com/json/93.184.216.34
```

### Reputación de IP

- 🔗 [VirusTotal](https://virustotal.com) — Reputación y análisis
- 🔗 [AbuseIPDB](https://www.abuseipdb.com) — Base de datos de IPs maliciosas
- 🔗 [Talos Intelligence](https://talosintelligence.com) — Reputación de IPs y dominios
- 🔗 [Shodan](https://shodan.io) — Servicios expuestos

### Historial de una IP/dominio

- 🔗 [SecurityTrails](https://securitytrails.com) — Historial DNS completo
- 🔗 [PassiveTotal/RiskIQ](https://community.riskiq.com) — Inteligencia pasiva

---

## Herramientas de Reconocimiento Pasivo Adicionales

### TheHarvester (combinado en Módulo 10)

Reúne emails, nombres, subdominios e IPs de múltiples fuentes:

```bash
# Instalación (incluido en Kali Linux)
theHarvester -d ejemplo.com -b all

# Por fuente específica
theHarvester -d ejemplo.com -b google
theHarvester -d ejemplo.com -b linkedin
theHarvester -d ejemplo.com -b shodan
```

### DNSdumpster

Mapa visual DNS de un dominio:
- 🔗 [dnsdumpster.com](https://dnsdumpster.com)
- Muestra todos los registros DNS y crea un diagrama de infraestructura

### ViewDNS.info

Suite de herramientas DNS online:
- 🔗 [viewdns.info](https://viewdns.info)
- IP History, Reverse Whois, Port Scanner, etc.

---

## Rastreo de Criptomonedas

Las criptomonedas son ampliamente utilizadas en ciberdelincuencia. Las transacciones son **públicas** pero seudoanónimas.

### Blockchains públicas

```
# Bitcoin (BTC): verificar transacciones
https://www.blockchain.com/explorer
https://blockchair.com

# Ethereum (ETH)
https://etherscan.io

# Otras criptomonedas
https://blockchair.com (multichain)
```

### Herramientas de análisis de wallets

- 🔗 [Chainalysis Reactor](https://www.chainalysis.com) — Herramienta profesional (de pago)
- 🔗 [CipherTrace](https://ciphertrace.com) — Análisis forense de criptos
- 🔗 [Breadcrumbs](https://www.breadcrumbs.app) — Gratuito, análisis visual

### Qué buscar en una wallet

1. **Exchanges** donde convierte a dinero fiat (pueden tener KYC)
2. **Patrones de transacción** (montos, frecuencia, destinos)
3. **Mixers/tumblers** — indican intención de anonimizar
4. **Conexiones con wallets conocidas** de grupos criminales

---

## 📌 Resumen del Módulo

- **DNS** traduce dominios a IPs; múltiples registros revelan infraestructura
- **WHOIS** identifica al propietario de un dominio o bloque de IPs
- **Shodan** indexa dispositivos conectados: cámaras, servidores, routers, ICS
- El reconocimiento pasivo no contacta directamente con el objetivo
- Las transacciones de **criptomonedas** son públicas y trazables
- Herramientas como **TheHarvester** y **DNSdumpster** mapean la infraestructura de un objetivo

---

## 🏋️ Ejercicio Práctico

1. Con `dig`, obtén todos los registros DNS de un dominio público conocido
2. Accede a Shodan y busca dispositivos con el puerto 3389 (RDP) abierto en España — ¿cuántos hay?
3. Busca en Shodan cámaras IP abiertas en tu ciudad
4. Usa `whois` para identificar el proveedor de una IP concreta
5. Visita [dnsdumpster.com](https://dnsdumpster.com) y analiza la infraestructura de un dominio público

---

[← Módulo 06](06-redes-sociales-identidades.md) | [Siguiente: Módulo 08 — Dark Web y Underground →](08-dark-web-underground.md)
