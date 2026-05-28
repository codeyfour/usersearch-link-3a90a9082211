# Módulo 09 — Ciberinteligencia y Análisis de Amenazas
## 🔴 Nivel: Experto

[← Módulo 08](08-dark-web-underground.md) | [Siguiente: Módulo 10 →](10-automatizacion-frameworks.md)

---

## ¿Qué es la Ciberinteligencia (CTI)?

La **Cyber Threat Intelligence (CTI)** es el proceso de generar inteligencia accionable sobre actores de amenaza, sus capacidades, infraestructura y motivaciones, con el objetivo de defender redes y organizaciones.

Para un investigador policial, la CTI permite:
- Atribuir ataques a actores criminales concretos
- Entender el modus operandi de grupos de cibercrimen
- Identificar patrones de victimología
- Anticipar futuras víctimas o ataques
- Apoyar investigaciones judiciales con contexto técnico

---

## Los Tres Niveles de Inteligencia

| Nivel | Descripción | Ejemplo |
|-------|-------------|---------|
| **Estratégico** | Alto nivel, para directivos y decisores | "El grupo LockBit opera como RaaS y ha atacado 100+ empresas en España" |
| **Operacional** | Campañas y TTPs específicos | "LockBit usa RDP comprometido como vector inicial, seguido de Cobalt Strike" |
| **Táctico** | IOCs concretos y técnicos | Hashes de malware, IPs de C2, dominios maliciosos |

---

## Herramientas Fundamentales de CTI

### VirusTotal: Análisis de IOCs

La plataforma más usada para analizar archivos, URLs, dominios e IPs sospechosas:

- 🔗 [virustotal.com](https://www.virustotal.com)

```bash
# Buscar un hash de archivo
# URL: https://virustotal.com/gui/file/HASH_SHA256

# Via API
curl --request GET \
  --url "https://www.virustotal.com/api/v3/files/HASH" \
  --header "x-apikey: TU_API_KEY"

# Relaciones de un hash (dominios, IPs, archivos relacionados)
# https://virustotal.com/graph/HASH
```

**Qué puedes encontrar en VirusTotal:**
- Cuántos motores antivirus detectan el archivo como malicioso
- Nombre de la familia de malware (Conti, LockBit, etc.)
- Comportamiento en sandbox (procesos, conexiones, registros modificados)
- Relaciones con otros IOCs (IPs de C2, dominios, otras muestras)
- Comentarios de la comunidad de seguridad

### AlienVault OTX: Compartición de Inteligencia

Open Threat Exchange (OTX) es una plataforma colaborativa donde investigadores comparten "pulsos" (colecciones de IOCs temáticos):

- 🔗 [otx.alienvault.com](https://otx.alienvault.com)

```bash
# Buscar un IOC (hash, IP, dominio)
# URL: https://otx.alienvault.com/indicator/file/HASH

# Ejemplo práctico: buscar hash de Conti
# https://otx.alienvault.com/indicator/file/d3c75c5bc4ae087d547bd722bd84478ee6baf8c3355b930f26cc19777cd39d4c
```

### Hybrid Analysis: Análisis Dinámico Gratuito

Ejecuta muestras de malware en entornos controlados (sandbox) y analiza su comportamiento:

- 🔗 [hybrid-analysis.com](https://www.hybrid-analysis.com)

```
# Buscar hash
https://www.hybrid-analysis.com/search?query=HASH

# Score de amenaza: 0-100 (100 = máxima amenaza)
# Muestra: procesos ejecutados, conexiones, archivos creados/modificados
```

### ANY.RUN: Análisis Interactivo

Sandbox interactivo donde puedes ver el malware ejecutándose en tiempo real:

- 🔗 [any.run](https://app.any.run)
- Versión gratuita disponible
- Permite elegir el SO donde ejecutar la muestra

### JoeSandbox: Análisis en Profundidad

- 🔗 [joesandbox.com](https://www.joesandbox.com)
- Análisis muy detallado del comportamiento
- Gratuito con limitaciones

### Intezer: Análisis Genético de Código

Compara el código del malware con bases de datos para identificar familias:

- 🔗 [intezer.com](https://analyze.intezer.com)
- Detecta reutilización de código entre familias de malware

---

## MITRE ATT&CK: El Mapa del Comportamiento Adversario

**MITRE ATT&CK** es un marco de conocimiento que categoriza las tácticas, técnicas y procedimientos (TTPs) usados por actores de amenaza en ataques reales.

- 🔗 [attack.mitre.org](https://attack.mitre.org)

### Estructura de ATT&CK

```
Tácticas (14): El "porqué" de cada fase del ataque
  └── Técnicas: El "cómo" general
        └── Sub-técnicas: El "cómo" específico
```

**Las 14 Tácticas:**
1. Reconocimiento (TA0043)
2. Desarrollo de Recursos (TA0042)
3. Acceso Inicial (TA0001)
4. Ejecución (TA0002)
5. Persistencia (TA0003)
6. Escalada de Privilegios (TA0004)
7. Evasión de Defensas (TA0005)
8. Acceso a Credenciales (TA0006)
9. Descubrimiento (TA0007)
10. Movimiento Lateral (TA0008)
11. Recolección (TA0009)
12. Comando y Control (TA0011)
13. Exfiltración (TA0010)
14. Impacto (TA0040)

### ATT&CK Navigator: Visualiza las TTPs

Herramienta interactiva para navegar la matriz y visualizar TTPs de actores:

- 🔗 [mitre-attack.github.io/attack-navigator](https://mitre-attack.github.io/attack-navigator/)

```
Uso práctico:
1. Selecciona el actor a analizar (ej: Conti)
2. El navigator colorea las técnicas que usa
3. Exporta la matriz para informes
4. Superpón dos actores para comparar TTPs
```

### Ejemplo: TTPs de Conti Ransomware (proceso de infección)

```
Acceso Inicial:
  → Phishing (T1566): Email con JavaScript/VBScript malicioso
  → Exploit Web (T1190): Vulnerabilidades en Exchange

Persistencia y Movimiento Lateral:
  → BazarLoader → Cobalt Strike Beacon
  → Mimikatz (T1003): Volcado de credenciales
  → Zerologon CVE-2020-1472 (T1068): Escalada de privilegios
  → EternalBlue CVE-2017-0144 (T1210): Propagación SMB

Impacto:
  → Cifrado de datos (T1486): Ransomware Conti
  → Inhibir recuperación del sistema (T1490): Eliminar copias de seguridad
  → Exfiltración a nube (T1567.002): MegaNZ y pCloud via Rclone
```

---

## Repositorios de Inteligencia sobre Actores

### MITRE ATT&CK Groups

- 🔗 [attack.mitre.org/groups](https://attack.mitre.org/groups)
- Perfiles detallados de grupos APT y criminales
- TTPs, malware usado, víctimas, referencias

### ETDA (Thailand APT Group)

- 🔗 [apt.etda.or.th](https://apt.etda.or.th/cgi-bin/aptsearch.cgi)
- Búsqueda por grupo criminal, malware, sector objetivo

### Unit 42 Playbook Viewer

- 🔗 [pan-unit42.github.io/playbook_viewer](https://pan-unit42.github.io/playbook_viewer/)
- Playbooks visuales de grupos específicos (ej: Conti, LockBit)

### APT Threat Tracking

- 🔗 [apt.threattracking.com](http://apt.threattracking.com)
- Rastreador de grupos APT

### ORKL: Repositorio de Informes de Inteligencia

- 🔗 [orkl.eu](https://orkl.eu)
- Repositorio de informes CTI de empresas de seguridad

### Ransomware Reports (GitHub)

- 🔗 [github.com/d4rk-d4nph3/Ransomware-Reports](https://github.com/d4rk-d4nph3/Ransomware-Reports)
- Colección de informes técnicos sobre grupos de ransomware

---

## Investigación Práctica: Análisis de un Hash

### Flujo de trabajo completo

```
PASO 1: Identificar el tipo de amenaza
  → VirusTotal: ¿Cuántos AV lo detectan? ¿Qué familia?

PASO 2: Identificar IOCs relacionados
  → AlienVault OTX: ¿Qué pulsos lo contienen?
  → VirusTotal Graph: ¿Con qué dominios/IPs está relacionado?
  → Hybrid Analysis / JoeSandbox: ¿Qué comportamiento tiene?
  → Intezer: ¿A qué familia pertenece el código?

PASO 3: Atribuir al actor
  → MITRE ATT&CK: ¿Qué grupo usa esta familia?
  → ETDA: ¿Qué sabemos del grupo?
  → Unit 42 Playbook: ¿Cómo opera?

PASO 4: Victimología
  → DarkFeed / DarkTracer: ¿A quién ha atacado?
  → Leak site del grupo: ¿Qué víctimas publica?
  → Telegram de monitorización

PASO 5: TTPs
  → MITRE ATT&CK Navigator: Matriz de TTPs
  → Informes técnicos (ORKL, repositorios)
```

### Ejemplo práctico con hash de Conti

```
Hash: d3c75c5bc4ae087d547bd722bd84478ee6baf8c3355b930f26cc19777cd39d4c

1. VirusTotal:
   → 62/72 motores lo detectan como malicioso
   → Tipo: PE EXE
   → Familia: Conti Ransomware

2. AlienVault OTX:
   → 5 pulsos relacionados con Ransomware Conti
   → Categorizado como IOC del grupo Conti

3. MITRE ATT&CK:
   → software/S0575: Conti
   → groups/G0102: Wizard Spider (actor detrás de Conti)

4. Victimología:
   → Wizard Spider: sectores financiero, salud, gobierno
   → Países objetivo: EE.UU., Canadá, Alemania, Reino Unido, España
```

---

## La Pirámide del Dolor

La **Pirámide del Dolor** (David Bianco) clasifica los IOCs según el "dolor" que causa al adversario cuando los detectamos y bloqueamos:

```
         /\
        /  \     TTPs (máximo dolor para el adversario)
       /----\
      /      \   Herramientas
     /--------\
    /          \  Artefactos de red/host
   /------------\
  /              \ Dominios
 /----------------\
/                  \ IPs
/--------------------\
       Hashes       (mínimo dolor, fácil de cambiar)
```

**Implicación práctica:** Bloquear hashes es fácil pero el atacante los cambia trivialmente. Comprender y bloquear los TTPs tiene mucho mayor impacto.

---

## Modelo RaaS: Entender los Grupos de Ransomware

### ¿Qué es el Ransomware as a Service?

```
┌─────────────────────────────────────────────────────────┐
│                    MODELO RaaS                          │
│                                                         │
│  Operador RaaS ────────────── Afiliado RaaS             │
│  - Desarrolla el ransomware   - Compromete redes        │
│  - Gestiona la infraestructura - Despliega ransomware   │
│  - Administra pagos            - Recibe 70-90% del pago │
│  - Gestiona negociaciones                               │
│                                                         │
│  IAB (Initial Access Broker)                            │
│  - Vende accesos comprometidos al mejor postor          │
│  - Fuente de acceso inicial para afiliados              │
└─────────────────────────────────────────────────────────┘
```

### Principales grupos de ransomware

| Grupo | Período activo | Característica notable |
|-------|---------------|----------------------|
| **LockBit** | 2019-2024 | Más prolífico: +3.000 víctimas. Desmantelado en Op. Cronos (2024) |
| **Conti** | 2019-2022 | Sus chats internos fueron filtrados (Conti Leaks) |
| **BlackCat/ALPHV** | 2021-2024 | Multiplataforma (Windows, Linux, ESXi) |
| **Black Basta** | 2022-presente | Posible vínculo con FIN7/Carbanak |
| **Royal/BlackSuit** | 2022-presente | Posible continuación de Conti |

---

## 📌 Resumen del Módulo

- La **CTI** genera inteligencia sobre actores, capacidades e infraestructura de amenaza
- **VirusTotal** y **AlienVault OTX** son las plataformas centrales para análisis de IOCs
- **MITRE ATT&CK** es el marco estándar para documentar y compartir TTPs
- El modelo **RaaS** divide el trabajo criminal entre operadores, afiliados e IABs
- La **Pirámide del Dolor** explica por qué los TTPs son más valiosos que los hashes
- Las filtraciones como **Conti Leaks** son recursos clave para entender estructuras criminales

---

## 🏋️ Ejercicio Práctico

1. Busca el hash `d3c75c5bc4ae087d547bd722bd84478ee6baf8c3355b930f26cc19777cd39d4c` en VirusTotal y AlienVault OTX
2. Identifica en MITRE ATT&CK el actor Wizard Spider (G0102) y lista sus TTPs principales
3. Abre el ATT&CK Navigator y visualiza la matriz de TTPs de un grupo ransomware
4. Explora DarkFeed para ver víctimas recientes de ransomware
5. Busca el playbook de Conti en Unit 42 Playbook Viewer y documenta su flujo de infección

---

[← Módulo 08](08-dark-web-underground.md) | [Siguiente: Módulo 10 — Automatización y Frameworks →](10-automatizacion-frameworks.md)
