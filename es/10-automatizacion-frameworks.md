# Módulo 10 — Automatización y Frameworks OSINT
## 🔴 Nivel: Experto

[← Módulo 09](09-ciberinteligencia-amenazas.md) | [Siguiente: Módulo 11 →](11-legal-informes.md)

---

## ¿Por qué automatizar?

En una investigación OSINT real, la cantidad de datos a procesar es enorme. La automatización permite:
- Monitorizar objetivos de forma continua sin intervención manual
- Correlacionar información de múltiples fuentes automáticamente
- Detectar cambios y novedades en tiempo real
- Ahorrar horas de trabajo manual repetitivo

---

## TheHarvester: Recolección Multifuente

TheHarvester reúne emails, nombres, subdominios, IPs y URLs de múltiples fuentes en una sola búsqueda:

```bash
# Instalación (incluido en Kali Linux)
sudo apt install theharvester

# Búsqueda básica usando todas las fuentes
theHarvester -d empresa.com -b all

# Por fuentes específicas
theHarvester -d empresa.com -b google
theHarvester -d empresa.com -b linkedin
theHarvester -d empresa.com -b shodan
theHarvester -d empresa.com -b github

# Limitar resultados
theHarvester -d empresa.com -b all -l 500

# Guardar en HTML
theHarvester -d empresa.com -b all -f resultado.html

# Buscar en rango de IPs
theHarvester -d empresa.com -b all -n -c
```

**Fuentes disponibles:** google, bing, yahoo, linkedin, twitter, shodan, censys, github, securitytrails, otx, y muchas más.

---

## Spiderfoot: OSINT Automatizado Completo

**Spiderfoot** es uno de los frameworks OSINT más completos. Automatiza la recolección de información de más de 200 fuentes de datos:

- 🔗 [spiderfoot.net](https://www.spiderfoot.net)
- 🔗 [github.com/smicallef/spiderfoot](https://github.com/smicallef/spiderfoot)

```bash
# Instalación
sudo apt install spiderfoot
# O desde GitHub:
git clone https://github.com/smicallef/spiderfoot.git
cd spiderfoot
pip install -r requirements.txt --break-system-packages

# Iniciar la interfaz web
python3 sf.py -l 127.0.0.1:5001

# Acceder en navegador: http://127.0.0.1:5001
```

### Casos de uso en Spiderfoot

1. **Investigación de persona:** Nombre completo → emails, redes sociales, direcciones, teléfonos
2. **Investigación de empresa:** Dominio → infraestructura, empleados, vulnerabilidades, filtraciones
3. **Investigación de IP/dominio:** Reputación, historial DNS, servicios, relaciones
4. **Investigación de email:** Cuentas asociadas, filtraciones, organización

---

## Maltego: Visualización de Relaciones

**Maltego** es la herramienta más potente para visualizar relaciones entre entidades en formato gráfico. Ideal para entender redes de personas, organizaciones e infraestructuras.

- 🔗 [maltego.com](https://www.maltego.com)
- Versión gratuita: Maltego CE (Community Edition)

### Conceptos básicos

- **Entidad:** Cualquier elemento (persona, email, dominio, IP, etc.)
- **Transform:** Acción que obtiene información nueva a partir de una entidad
- **Grafo:** El mapa visual de todas las relaciones

### Ejemplo de investigación con Maltego

```
Punto de partida: Email objetivo@gmail.com

Transforms aplicados:
1. Email → Person name (nombre vinculado)
2. Email → Social networks (perfiles sociales)
3. Person → Phone numbers (teléfonos asociados)
4. Email → Domain (dominio de la empresa)
5. Domain → IPs (infraestructura)
6. Domain → Subdominios
7. IP → Location (geolocalización)
8. IP → Organizations (organización registrante)
```

---

## Recon-ng: Framework Modular

**Recon-ng** es un framework de reconocimiento web con arquitectura modular, similar a Metasploit pero orientado a OSINT:

```bash
# Instalación (incluido en Kali Linux)
sudo apt install recon-ng

# Iniciar
recon-ng

# Ver módulos disponibles
[recon-ng] > marketplace search

# Instalar módulos
[recon-ng] > marketplace install recon/domains-hosts/hackertarget
[recon-ng] > marketplace install recon/profiles-profiles/twitter_mentioned

# Crear workspace para la investigación
[recon-ng] > workspaces create investigacion_empresa

# Añadir dominio objetivo
[recon-ng][investigacion_empresa] > db insert domains empresa.com

# Ejecutar módulo
[recon-ng][investigacion_empresa] > modules load recon/domains-hosts/hackertarget
[recon-ng][investigacion_empresa][hackertarget] > run

# Ver resultados
[recon-ng][investigacion_empresa] > show hosts
[recon-ng][investigacion_empresa] > show emails
```

---

## Maryam: Framework OSINT de OWASP

Framework OSINT de código abierto con módulos para múltiples investigaciones:

- 🔗 [owasp.org/www-project-maryam](https://owasp.org/www-project-maryam/)

```bash
# Instalación
pip install maryam --break-system-packages

# Iniciar
maryam

# Buscar en múltiples motores
[maryam] > use search/bing
[maryam][bing] > set QUERY "objetivo"
[maryam][bing] > run
```

---

## Stack ELK: Automatización y Monitorización

El **Stack ELK** (Elasticsearch + Logstash + Kibana) permite almacenar, procesar y visualizar grandes volúmenes de datos OSINT de forma profesional.

### Componentes

```
Logstash  → Recopilar, transformar y enviar datos
           (lee de archivos, APIs, Twitter, etc.)

Elasticsearch → Almacenar y buscar datos de forma eficiente
               (base de datos orientada a búsquedas)

Kibana → Visualizar datos con dashboards interactivos
        (gráficas, mapas, tablas dinámicas)
```

### Instalación con Docker Compose

```yaml
# docker-compose.yml básico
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
# Iniciar el stack
docker-compose up -d

# Acceder a Kibana
# http://localhost:5601
```

### Caso de uso: Monitorización de víctimas de ransomware

```ruby
# Archivo: pipeline_ransom.conf (para Logstash)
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
# Ejecutar pipeline
./bin/logstash -f pipeline_ransom.conf
```

### Caso de uso: Extracción automática de TTPs de MITRE ATT&CK

```bash
# Script Python para extraer TTPs de actores de MITRE ATT&CK
# y enviarlos a Elasticsearch

cd /home/osint/herramientas/attack_mitre
source venv/bin/activate

# Crear archivo con actores a analizar
echo -e "Conti\nLockBit\nBlackCat" > actors.txt

# Ejecutar extracción
python3 main.py -f actors.txt --type actors
python3 main.py -f actors.txt --type ttps

# Los datos se envían automáticamente a Elasticsearch
# Crear visualizaciones en Kibana para análisis
```

---

## Monitorización con APIs de Redes Sociales

### Monitorización de Twitter/X con ELK

```ruby
# logstash - twitter_recon.conf
input {
  twitter {
    consumer_key => "TU_CONSUMER_KEY"
    consumer_secret => "TU_CONSUMER_SECRET"
    oauth_token => "TU_TOKEN"
    oauth_token_secret => "TU_TOKEN_SECRET"
    keywords => ["ransomware", "lockbit", "ciberataque"]
    languages => ["es", "en"]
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
# Ejecutar monitorización en tiempo real
cd /herramientas/Twitter_API_ELK/
./bin/logstash -f twitter_recon.conf
```

---

## Flujo de Trabajo OSINT Completo

### Playbook para investigar un incidente de ransomware

```
FASE 1: PLANIFICACIÓN (15-30 min)
  1. Definir Necesidades de Inteligencia (NI)
  2. Identificar el punto de partida (hash, dominio, actor)
  3. Crear workspace en Recon-ng o Maltego
  4. Documentar en plantilla de investigación

FASE 2: RECOLECCIÓN (1-4 horas)
  1. VirusTotal → Análisis del hash/IOC
  2. AlienVault OTX → Pulsos relacionados
  3. MITRE ATT&CK → TTPs del actor
  4. TheHarvester/Spiderfoot → Información del dominio
  5. DarkFeed/DarkTracer → Victimología
  6. Shodan → Infraestructura de C2
  
FASE 3: ANÁLISIS (2-8 horas)
  1. Correlacionar IOCs entre plataformas
  2. Mapear TTPs en ATT&CK Navigator
  3. Identificar patrones de victimología
  4. Evaluar cada dato con Código Almirante (A-F, 1-6)
  5. Visualizar relaciones en Maltego
  
FASE 4: INFORME
  1. Nivel estratégico: resumen ejecutivo
  2. Nivel operacional: TTPs y campañas
  3. Nivel táctico: IOCs para bloqueo/detección
  4. Recomendaciones
```

---

## 📌 Resumen del Módulo

- **TheHarvester** automatiza la recolección de emails, subdominios e IPs de múltiples fuentes
- **Spiderfoot** es el framework OSINT más completo con más de 200 módulos
- **Maltego** visualiza gráficamente las relaciones entre entidades
- **Recon-ng** es un framework modular con arquitectura tipo Metasploit
- El **Stack ELK** permite almacenar, procesar y visualizar grandes volúmenes de datos OSINT
- La monitorización automatizada de Twitter/X permite detectar amenazas en tiempo real

---

## 🏋️ Ejercicio Práctico

1. Instala y ejecuta Spiderfoot contra un dominio público, documenta los resultados
2. Instala Maltego CE e investiga un dominio de ejemplo con transforms básicos
3. Ejecuta TheHarvester contra un dominio conocido y exporta los resultados en HTML
4. Monta el Stack ELK con Docker Compose y crea un dashboard básico
5. Diseña un playbook completo para investigar un caso de phishing corporativo

---

[← Módulo 09](09-ciberinteligencia-amenazas.md) | [Siguiente: Módulo 11 — Marco Legal e Informes →](11-legal-informes.md)
