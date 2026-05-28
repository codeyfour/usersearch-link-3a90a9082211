# Módulo 00 — Introducción al OSINT
## 🟢 Nivel: Básico

[← Inicio](../README.md) | [Siguiente: Módulo 01 →](01-entorno-preparacion.md)

---

## ¿Qué es el OSINT?

**OSINT** (Open Source Intelligence, o Inteligencia en Fuentes Abiertas) es la disciplina que consiste en **recopilar, procesar y analizar información de acceso público** para generar inteligencia útil en una investigación.

La información que maneja el OSINT es aquella que **cualquier persona puede obtener legalmente**, sin necesidad de acceder a sistemas privados ni vulnerar derechos. Esto incluye:

- Publicaciones en redes sociales
- Páginas web y blogs
- Registros públicos y bases de datos oficiales
- Documentos publicados por administraciones
- Noticias y medios de comunicación
- Foros y comunidades en internet
- Imágenes y vídeos públicos
- Metadatos de archivos

> 💡 **Clave:** La información disponible públicamente está **viva, en constante cambio y es volátil**. Lo que hoy está en internet, mañana puede no estar. Documenta siempre lo que encuentres.

---

## ¿Por qué es útil para un investigador policial?

Como Guardia Civil o Policía, el OSINT te permite:

- **Autoprotección:** Conocer qué información tuya o de tu unidad está expuesta públicamente
- **Preparar una investigación** antes de tomar medidas más intrusivas
- **Revelar la identidad** de objetivos anónimos
- **Localizar objetivos** a través de sus huellas digitales
- **Documentar con precisión** información de valor judicial
- **Orientar investigaciones** con mayor eficiencia
- **Preparar las declaraciones** de los investigados con más precisión

> ⚠️ **Importante:** La información obtenida por OSINT es difícil de defender como **medio de prueba directo** con todas las garantías en un proceso judicial. Sin embargo, puede **orientar la investigación** para obtener la misma información por vías formales (solicitudes, comisiones rogatorias internacionales, informes periciales, etc.).

---

## Las Capas de Internet

Para entender dónde se busca en OSINT, es fundamental conocer las tres capas de internet:

```
┌─────────────────────────────────────────────────┐
│                  SURFACE WEB                    │
│  Indexada por buscadores. Visible para todos.   │
│  ~5% del total de internet.                     │
├─────────────────────────────────────────────────┤
│                   DEEP WEB                      │
│  Accesible pero NO indexada. Intranets,         │
│  bases de datos privadas, correo, banca...      │
│  ~95% del total de internet.                    │
│  ┌───────────────────────────────────────────┐  │
│  │              DARK WEB                    │  │
│  │  Parte de la Deep Web. Requiere          │  │
│  │  tecnologías especiales (Tor, I2P...).   │  │
│  │  No indexada. Contenido restringido.     │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

El OSINT se centra principalmente en la **Surface Web** y partes accesibles de la **Deep Web** (registros públicos, etc.), aunque el módulo avanzado tratará la Dark Web.

---

## El Ciclo de Inteligencia

El OSINT sigue el mismo ciclo que cualquier proceso de inteligencia. Este ciclo se repite tantas veces como sea necesario, con información de mayor calidad en cada iteración:

```
  ┌──────────────────────────────────────────────┐
  │                                              │
  ▼                                              │
PLANIFICACIÓN                                    │
Define qué necesitas saber y por qué             │
        │                                        │
        ▼                                        │
RECOLECCIÓN                                      │
Busca y reúne información de fuentes abiertas    │
        │                                        │
        ▼                                        │
PROCESAMIENTO                                    │
Organiza, filtra y estructura los datos          │
        │                                        │
        ▼                                        │
ANÁLISIS                                         │
Interpreta, correlaciona y valora la información │
        │                                        │
        ▼                                        │
DIFUSIÓN                                         │
Comunica los hallazgos (informe, briefing...)    │
        │                                        │
        ▼                                        │
FEEDBACK ────────────────────────────────────────┘
¿Responde a las preguntas? ¿Qué falta?
```

### Planificación: Define tus Necesidades de Inteligencia (NI)

Antes de empezar cualquier búsqueda, pregúntate:

| Pregunta | Ejemplo práctico |
|----------|-----------------|
| ¿**Qué** tenemos? | Un alias en foros, una dirección IP, un número de teléfono |
| ¿**Qué** buscamos? | Identidad real, ubicación, conexiones, actividad |
| ¿**Quién** está detrás? | Adversarios, colaboradores, financiadores |
| ¿**Qué** usan? | Infraestructura, herramientas, plataformas |
| ¿**Dónde** actúan? | Países, sectores, regiones |
| ¿**Cuándo** actúan? | Líneas de tiempo, patrones horarios |
| ¿**Por qué** actúan? | Motivos, intenciones |
| ¿**Cómo** operan? | Comportamientos y patrones (TTPs) |

---

## Valoración de la Información: El Código Almirante

No toda la información tiene el mismo valor. Los servicios de inteligencia y los cuerpos policiales de los países de la OTAN y los 5 Eyes utilizan el **Admiralty Code** (Código Almirante) para valorar la información en dos dimensiones:

### Fiabilidad de la Fuente (A-F)

| Código | Significado | Descripción |
|--------|-------------|-------------|
| **A** | Completamente fiable | Sin dudas sobre su autenticidad. Historial total de fiabilidad |
| **B** | Generalmente fiable | Dudas menores. Historial previo de información válida |
| **C** | Fiable en algunos casos | Dudas sobre la autenticidad. Historial no siempre fiable |
| **D** | Generalmente no fiable | Ha proporcionado información válida alguna vez, pero rara vez |
| **E** | No fiable | Historial de información falsa o poco fiable |
| **F** | Fiabilidad desconocida | Sin historial previo evaluable |

### Credibilidad del Contenido (1-6)

| Código | Significado | Descripción |
|--------|-------------|-------------|
| **1** | Confirmada | Confirmada por otras fuentes independientes |
| **2** | Probablemente cierta | Coherente, pero no confirmada por otras fuentes |
| **3** | Posiblemente cierta | Razonablemente coherente, no confirmada |
| **4** | Dudosa | Posible, pero carece de lógica o coherencia |
| **5** | Improbable | Imposible o contradice otras informaciones |
| **6** | Veracidad desconocida | Sin base para evaluar la credibilidad |

> 💡 La **mejor valoración** es **A1**: fuente totalmente fiable y contenido confirmado.  
> La **peor valoración** es **F5**: fuente desconocida e información improbable.

**Ejemplo de aplicación:**

| Dato | Fuente | Credibilidad | Valoración |
|------|--------|--------------|------------|
| IP asociada a malware publicada por INCIBE-CERT | A | 1 | A1 ✅ |
| Tweet de usuario desconocido con una IP "sospechosa" | F | 4 | F4 ⚠️ |
| Informe de Europol sobre grupo criminal | A | 2 | A2 ✅ |

---

## Conceptos Fundamentales

### Huella Digital

Todo usuario deja una **huella digital** al navegar e interactuar en internet: cuentas registradas, comentarios, fotos, metadatos, direcciones IP, etc. El OSINT consiste en seguir esa huella.

### Pivoting

Técnica de pasar de un dato a otro relacionado. Por ejemplo:
```
Nombre → Email → Nombre de usuario → Perfiles en redes → Fotos → Localización
```

### IOC (Indicadores de Compromiso)

En investigaciones de ciberdelincuencia, los IOC son evidencias técnicas de actividad maliciosa:
- **Hashes de archivos** (MD5, SHA256)
- **Direcciones IP** maliciosas
- **Dominios** maliciosos
- **URLs** de phishing
- **Wallets** de criptomonedas

### TTPs (Tácticas, Técnicas y Procedimientos)

Los TTPs describen **cómo opera un adversario**. Son más valiosos que los IOCs porque los ciberdelincuentes pueden cambiar IPs o dominios, pero raramente cambian sus formas de actuar.

---

## Herramientas de Organización Básica

Antes de empezar, organiza tu espacio de trabajo:

### start.me — Tu base de operaciones web
Crea tu propio panel personalizado con todas las herramientas OSINT organizadas:
- 🔗 [start.me](https://start.me)
- Colecciones públicas recomendadas:
  - https://start.me/p/5vzB9A/offensive-osint-intel
  - https://start.me/p/jvzkXp/ciberintel

### GitHub como repositorio de herramientas
La mayoría de herramientas OSINT están en GitHub. Aprende a usarlo para encontrar, instalar y actualizar herramientas.

### KeePass — Gestión de contraseñas
Para gestionar las contraseñas de las cuentas utilizadas en las investigaciones:
- 🔗 [KeePass](https://keepass.info)

---

## 📌 Resumen del Módulo

- OSINT = Inteligencia generada a partir de información **pública**
- Para investigadores policiales: orientar investigaciones, no prueba directa
- Tres capas de internet: Surface Web, Deep Web, Dark Web
- El Ciclo de Inteligencia es la metodología base
- El Código Almirante permite valorar fuentes e información
- Siempre planifica antes de buscar: define tus Necesidades de Inteligencia

---

## 🏋️ Ejercicio Práctico

1. Accede a [start.me](https://start.me) y crea una cuenta gratuita
2. Añade los siguientes servicios a tu panel: Google, DuckDuckGo, Yandex, Shodan, VirusTotal
3. Piensa en una investigación hipotética y define al menos **3 Necesidades de Inteligencia (NI)**
4. Para cada NI, asigna una valoración de fiabilidad potencial (A-F) y credibilidad (1-6) a las fuentes que podrías usar

---

[← Inicio](../README.md) | [Siguiente: Módulo 01 — Preparación del Entorno →](01-entorno-preparacion.md)
