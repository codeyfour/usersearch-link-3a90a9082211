# Módulo 08 — Dark Web y Comunidades Underground
## 🟠 Nivel: Avanzado

[← Módulo 07](07-infraestructura-red.md) | [Siguiente: Módulo 09 →](09-ciberinteligencia-amenazas.md)

---

## ¿Qué es la Dark Web?

La **Dark Web** es una parte de la Deep Web que requiere software especial para acceder. No está indexada por buscadores convencionales y aloja tanto contenido legítimo (periodismo, privacidad) como actividad criminal.

> ⚠️ **Aviso legal:** El acceso a la Dark Web en sí mismo **no es ilegal** en España. Sin embargo, muchos de los servicios que aloja **sí lo son**. Un investigador policial debe actuar siempre bajo autorización y dentro del marco legal. La información aquí recogida es puramente para formación profesional.

### Tecnologías de acceso a la Dark Web

| Red | Descripción | Acceso |
|-----|-------------|--------|
| **Tor** | La más popular. Dominios .onion | Tor Browser |
| **I2P** | Red anónima alternativa. Dominios .i2p | I2P Router |
| **Freenet** | Red descentralizada y resistente a la censura | Cliente Freenet |

---

## Navegación Segura en la Dark Web

### Configuración de seguridad mínima

```
Antes de acceder a la Dark Web en una investigación:

1. ✅ Máquina virtual (no el equipo principal)
2. ✅ Tor Browser en nivel de seguridad "Más seguro"
3. ✅ VPN activa ANTES de iniciar Tor (VPN → Tor)
4. ✅ Sin JavaScript activado salvo en sitios conocidos
5. ✅ Nunca descargar archivos directamente (analizar en sandbox)
6. ✅ No hacer login con cuentas reales
7. ✅ Documentar todo lo que se visita
```

### Tor Browser: Configuración básica

```
# Niveles de seguridad en Tor Browser (recomendado: "Más seguro")
# Estándar: Todas las funciones activas
# Más seguro: JavaScript desactivado en sitios no HTTPS
# Más seguro (máximo): JavaScript desactivado en todos los sitios
```

---

## Directorios de la Dark Web para Investigadores

> 🔒 Estas URLs solo son accesibles mediante Tor Browser.

### Índices de servicios .onion legítimos

| Servicio | URL .onion | Descripción |
|---------|-----------|-------------|
| **Dark.fail** | `darkfailenbsdla5mal2mxn2uz66odvtvzd5qozslagrfzachha3f3id.onion` | Directorio verificado de .onion |
| **Dark.fail (web)** | https://dark.fail | Versión surface web del directorio |
| **DeepLink** | `deeeepv4bfndyatwkdzeciebqcwwlvgqa6mofdtsvwpon4elfut7lfqd.onion` | Directorio Onion |
| **Dread** | `dreadytofatroptsdj6io7l3xptbet6onoyno2yv7jicoxknyazubrad.onion` | Foro tipo Reddit de la Dark Web |
| **Darknet One** | https://darknetone.com/markets/ | Índice de mercados (surface web) |

---

## Comunidades Underground

### Foros de cibercrimen

Los investigadores deben conocer las principales comunidades underground donde se compra, vende e intercambia:
- Datos robados (credenciales, tarjetas de crédito)
- Accesos a sistemas comprometidos
- Malware y exploits
- Servicios delictivos (DDoS, phishing as a service)

#### XSS.is (anteriormente DaMaGeLaB)

```
Características:
- Creado en 2013, relanzado en 2018
- Comunicación en ruso
- Marketplace para productos digitales ilegales
- Temática muy técnica
- URL: xss.is (no acceder sin autorización y marco legal adecuado)
```

#### Exploit.in

```
Características:
- Creado en 2005
- Comunicación en ruso e inglés
- Foro de hacking y marketplace
- Intercambio de exploits y vulnerabilidades
```

#### RAMP (Russian Anonymous Marketplace)

```
Características:
- Foro de habla rusa, privado
- Especializado en ransomware
- Acceso bajo invitación o con buena reputación en XSS.is y Exploit.in
```

> 📌 **Nota para investigadores:** En 2021, la mayoría de foros underground prohibieron comunicaciones sobre ransomware en sus foros públicos, empujando esas conversaciones a plataformas más privadas y a Telegram.

---

## Black Markets: Mercados Negros

Los mercados negros online venden desde drogas hasta datos robados, malware y documentación falsa.

### Genesis Market

Uno de los mercados más sofisticados para la compra de "bots" (identidades digitales completas robadas):
- Vendía fingerprints completos de navegador, cookies de sesión y credenciales
- Operación policial internacional "Cookie Monster" (2023) lo desmanteló
- Ejemplo clásico de cómo un mercado criminal puede ser neutralizado con trabajo conjunto de fuerzas policiales

### STYX Marketplace

```
URL surface web: styxmarket.com (posible scam, verificar)
Especializado en: servicios de fraude, lavado de dinero, datos de tarjetas
```

---

## Monitorización de Víctimas de Ransomware

Los grupos de ransomware publican listas de sus víctimas en sitios .onion para presionar al pago. Estos "leak sites" son fuente de inteligencia para investigadores.

### Herramientas de monitorización

#### DarkFeed

- 🔗 [darkfeed.io](https://darkfeed.io/)
- Monitoriza publicaciones de víctimas de ransomware
- Inventario de grupos activos con sus URLs .onion "oficiales"
- Alertas sobre nuevos ataques

#### DarkTracer

- 🔗 [darktracer.com](https://darktracer.com)
- Módulo gratuito de monitorización de víctimas
- Ofrece inventario pequeño de cada ataque

#### Grupos de Telegram de inteligencia

```
@darktracer_official   — Alertas DarkTracer
@DarkfeedNews          — Noticias Dark Web
@ransomwatcher         — Monitor de ransomware
```

---

## Técnicas de Extracción de Datos de Sitios .onion

Para automatizar la recopilación de información de sitios Tor en investigaciones autorizadas:

### Con Python y Stem

```python
# Instalar dependencias
# pip install stem requests[socks]

import requests

proxies = {
    'http': 'socks5h://127.0.0.1:9050',
    'https': 'socks5h://127.0.0.1:9050'
}

# Acceder a un sitio .onion
response = requests.get(
    'http://ejemplo.onion',
    proxies=proxies,
    timeout=30
)
print(response.text)
```

### Con wget a través de Tor

```bash
# Asegúrate de que Tor está corriendo
sudo systemctl start tor

# Descargar contenido de un sitio .onion
torsocks wget -r -l 1 http://ejemplo.onion

# Con proxychains
proxychains4 wget http://ejemplo.onion
```

---

## Análisis Forense de Contenido Dark Web

Una vez recopilado contenido, analízalo con precaución:

### Verificar archivos antes de abrirlos

```bash
# Analizar hash en VirusTotal antes de ejecutar
sha256sum archivo_sospechoso.exe
# Buscar el hash en: https://virustotal.com

# Análisis dinámico en sandbox seguro (sin ejecutar localmente)
# https://any.run
# https://www.joesandbox.com
# https://app.hybrid-analysis.com
```

---

## 📌 Resumen del Módulo

- La Dark Web usa redes como **Tor** para ocultar identidad y ubicación
- Accede siempre desde **VM + VPN + Tor** en investigaciones
- Los foros underground principales (XSS.is, Exploit.in) operan principalmente en ruso
- Los grupos de ransomware publican víctimas en **leak sites .onion**
- **DarkFeed** y **DarkTracer** monitorizan automáticamente actividad ransomware
- Cualquier archivo descargado debe analizarse en **sandbox** antes de abrirse

---

## 🏋️ Ejercicio Práctico

1. Instala y configura Tor Browser en tu VM
2. Visita [dark.fail](https://dark.fail) desde Tor para ver un directorio verificado de .onion
3. Configura el nivel de seguridad de Tor en "Más seguro"
4. Verifica que estás usando Tor correctamente en https://check.torproject.org
5. Explora [DarkFeed](https://darkfeed.io) para familiarizarte con el monitoreo de ransomware

---

[← Módulo 07](07-infraestructura-red.md) | [Siguiente: Módulo 09 — Ciberinteligencia y Amenazas →](09-ciberinteligencia-amenazas.md)
