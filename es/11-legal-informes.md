# Módulo 11 — Marco Legal e Informes Periciales
## 🟠 Nivel: Avanzado

[← Módulo 10](10-automatizacion-frameworks.md) | [Inicio →](../README.md)

---

## Marco Legal del OSINT en España

### ¿Qué es legal en OSINT?

El OSINT se basa en información **pública y de libre acceso**. Las investigaciones OSINT realizadas correctamente son legales porque:

1. No acceden a sistemas sin autorización (no es hacking)
2. Trabajan con información que el propio usuario ha hecho pública
3. No vulneran la intimidad más allá de lo que el sujeto ha expuesto voluntariamente

### Límites legales fundamentales

```
✅ LEGAL en OSINT:
   - Analizar perfiles públicos de redes sociales
   - Consultar registros mercantiles y notariales públicos
   - Buscar información en buscadores y webs públicas
   - Analizar metadatos de documentos publicados públicamente
   - Consultar bases de datos abiertas de organismos oficiales
   - Archivar y documentar información pública disponible

❌ ILEGAL / REQUIERE AUTORIZACIÓN JUDICIAL:
   - Acceder a cuentas privadas sin autorización
   - Interceptar comunicaciones privadas
   - Vulnerar sistemas informáticos (art. 197 CP)
   - Acceder a datos personales con fines no autorizados (RGPD)
   - Instalar software espía en dispositivos ajenos
   - Utilizar datos obtenidos para fines distintos a los autorizados
```

### Normativa aplicable

| Norma | Ámbito | Relevancia para OSINT |
|-------|--------|----------------------|
| **Constitución Española (art. 18)** | Derecho a la intimidad y al secreto de las comunicaciones | Límite fundamental |
| **Código Penal (art. 197-200)** | Delitos contra la intimidad | Acceso ilegal a datos |
| **RGPD / LOPDGDD** | Protección de datos personales | Tratamiento de datos |
| **LO 1/1982** | Derecho al honor, intimidad e imagen | Uso de fotografías |
| **Ley de Enjuiciamiento Criminal** | Procedimiento penal | Autorización de diligencias |
| **Ley 11/2022 de telecomunicaciones** | Sector telecomunicaciones | Datos de operadoras |

---

## OSINT como Orientador de la Investigación

Una de las claves más importantes para el investigador policial:

> *"Es difícil defender la información obtenida por OSINT como medio de prueba válido y con todas las garantías en un proceso judicial. Pero sí puede **orientar la obtención de la misma información por otras vías**: solicitudes a plataformas, comisiones rogatorias internacionales, informes periciales, intervenciones judicialmente autorizadas, etc."*

### De la pista OSINT a la prueba judicial

```
INFORMACIÓN OSINT
(orientativa, no siempre admisible)
        ↓
IDENTIFICACIÓN DE LA VÍA FORMAL
- Solicitud a la plataforma (MLAT)
- Comisión rogatoria internacional
- Solicitud de datos de operadora (con autorización)
- Registro y entrada (con mandamiento judicial)
        ↓
DILIGENCIA JUDICIAL FORMAL
(admisible como prueba)
        ↓
CADENA DE CUSTODIA COMPLETA
```

### Cadena de custodia digital

Para que la evidencia digital sea válida en juicio:

1. **Documenta la obtención:** Fecha, hora, URL, herramienta utilizada
2. **Genera hash del archivo original:** MD5 y SHA256
3. **No modifiques la evidencia original:** Trabaja siempre sobre copias
4. **Firma las capturas con sello de tiempo:** Herramienta notarial o similar
5. **Documenta la cadena:** Quién la obtuvo, quién la ha manejado, dónde se almacena

```bash
# Generar hash de un archivo para cadena de custodia
md5sum evidencia.html
sha256sum evidencia.html

# Guardar con fecha y hora
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) - $(sha256sum evidencia.html)" >> cadena_custodia.log
```

---

## Documentación de Investigaciones OSINT

### Captura de pantalla con fecha y hora

```bash
# En Linux con gnome-screenshot
gnome-screenshot --window --timestamp

# Con scrot (más ligero)
scrot '%Y-%m-%d_%H-%M-%S_captura.png'

# Añadir marca de agua con fecha
# convert imagen.png -gravity SouthEast -annotate +10+10 "$(date)" imagen_fechada.png
```

### Archivado de páginas web

```bash
# Guardar página completa con SingleFile (extensión de navegador)
# Exporta como un único archivo HTML con todo embebido

# O con wget
wget --page-requisites --convert-links -P ./archivos/ https://url-objetivo.com

# Subir a Wayback Machine para evidencia pública (si es apropiado)
curl -X POST "https://pragma.archivelab.org" \
  -d "url=https://url-objetivo.com"
```

### Estructura de carpetas para una investigación

```
Investigación_Caso_XXX/
├── 00_planificacion/
│   ├── necesidades_inteligencia.md
│   └── playbook.md
├── 01_recoleccion/
│   ├── redes_sociales/
│   ├── web/
│   ├── emails/
│   └── infraestructura/
├── 02_analisis/
│   ├── correlaciones.md
│   └── linea_temporal.md
├── 03_evidencias/
│   ├── capturas/          (con fecha en nombre de archivo)
│   ├── archivos/          (con hash MD5/SHA256 calculado)
│   └── cadena_custodia.log
└── 04_informe/
    ├── informe_estrategico.md
    └── informe_tecnico.md
```

---

## Estructura de un Informe de Inteligencia OSINT

### Informe Estratégico (para decisores)

```markdown
# INFORME DE INTELIGENCIA — CLASIFICACIÓN

**Número de expediente:** XXX/YYYY
**Fecha:** DD/MM/YYYY
**Elaborado por:** [Unidad]
**Nivel de clasificación:** [CONFIDENCIAL / USO OFICIAL / DIFUSIÓN LIMITADA]

## RESUMEN EJECUTIVO
[3-5 líneas con los hallazgos principales]

## OBJETO DE LA INVESTIGACIÓN
[Qué se investigó y por qué]

## METODOLOGÍA
[Fuentes consultadas, herramientas utilizadas]

## HALLAZGOS PRINCIPALES
[Los resultados más relevantes, sin tecnicismos]

## VALORACIÓN
[Fiabilidad de la información según Código Almirante]

## CONCLUSIONES Y RECOMENDACIONES
[Qué pasos siguientes se sugieren]

## CLASIFICACIÓN DE LA INFORMACIÓN
[Cómo debe manejarse este informe]
```

### Informe Técnico (para investigadores y jueces)

```markdown
# INFORME TÉCNICO DE INVESTIGACIÓN OSINT

## 1. PLANIFICACIÓN
### 1.1 Necesidades de Inteligencia
| ID | Necesidad | Prioridad |
|----|-----------|-----------|
| NI1 | ... | Alta |

### 1.2 Requisitos de Información
| NI | Requisito | Fuente | Herramienta |
|----|-----------|--------|-------------|
| NI1 | ... | OSINT | VirusTotal |

## 2. METODOLOGÍA
[Descripción del proceso seguido, herramientas y fuentes]

## 3. HALLAZGOS
### 3.1 [Categoría 1]
**Evidencia:** [descripción]
**Fuente:** [URL / plataforma]
**Fecha de obtención:** [fecha]
**Hash de la evidencia:** [SHA256]
**Valoración Código Almirante:** [A1 / B2 / etc.]

## 4. CORRELACIONES
[Relaciones entre los hallazgos]

## 5. LÍNEA TEMPORAL
[Cronología de eventos descubiertos]

## 6. INDICADORES (si aplica)
[IOCs, TTPs, etc.]

## 7. CADENA DE CUSTODIA
[Referencia al log de cadena de custodia]

## 8. LIMITACIONES
[Qué no se pudo verificar y por qué]

## 9. CONCLUSIONES
[Respuestas a las NI planteadas]
```

---

## Solicitudes Formales a Plataformas

Cuando la información OSINT orienta hacia una plataforma que tiene datos privados adicionales (no accesibles por fuentes abiertas), el paso siguiente es una solicitud formal.

### Law Enforcement Portals de las grandes plataformas

| Plataforma | Portal de solicitudes |
|------------|----------------------|
| **Meta (Facebook/Instagram/WhatsApp)** | https://www.facebook.com/records/login/ |
| **Google** | https://support.google.com/transparencyreport |
| **Twitter/X** | https://t.co/legalrequests |
| **Microsoft** | https://www.microsoft.com/en-us/trust-center/privacy/le-governance |
| **Apple** | https://www.apple.com/legal/privacy/law-enforcement-guidelines/ |

### Comisiones Rogatorias Internacionales

Para obtener datos de plataformas con sede en otros países (EE.UU., UE):
- A través del Ministerio de Justicia o vía Europol/Eurojust
- El proceso MLAT (Mutual Legal Assistance Treaty) con EE.UU. tiene plazos largos
- Para urgencias: existe el mecanismo de emergencia de las plataformas

---

## Desinformación y Verificación

> *"Por repetición, cada mentira se convierte en un hecho irreversible sobre el que se construyen otras mentiras."* — John Le Carré

### Riesgos del OSINT sin verificación

```
⚠️ Demasiada información → Difícil de priorizar y procesar
⚠️ Fiabilidad de las fuentes → No todo lo publicado es cierto
⚠️ Desinformación activa → Grupos criminales crean ruido deliberado
⚠️ Falsos positivos → Las herramientas automáticas se equivocan
⚠️ Confirmation bias → Ver solo lo que confirma nuestra hipótesis
```

### Principios de verificación

1. **Regla de las dos fuentes independientes:** Un dato solo se considera fiable si aparece en dos fuentes independientes
2. **Verifica el origen primario:** No te quedes con la noticia, busca la fuente original
3. **Comprueba la fecha:** Información antigua puede estar desactualizada
4. **Desconfía de lo que "encaja demasiado bien":** Las coincidencias sospechosas deben verificarse
5. **Código Almirante:** Valora siempre fiabilidad de fuente y credibilidad del contenido

---

## Autoprotección del Investigador

Un aspecto frecuentemente olvidado: el investigador también puede ser investigado.

### Principio OPSEC (Seguridad Operacional)

```
Pregúntate: ¿Qué información mía está disponible públicamente?
¿Podría un delincuente usar OSINT contra mí?

Medidas básicas:
□ No publiques tu lugar de trabajo en redes sociales
□ Revisa la privacidad de tus perfiles
□ Cuidado con los metadatos de las fotos que publicas
□ No uses el mismo nick en redes profesionales y personales
□ Usa contraseñas distintas para cada servicio
□ Activa la autenticación en dos pasos
□ Revisa periódicamente qué información tuya aparece en búsquedas
```

### Herramienta: Google Alerts para autoprotección

```
# Crea alertas de Google para tu nombre
# https://alerts.google.com
# Recibirás un email cuando tu nombre aparezca en nuevos resultados
```

---

## 📌 Resumen del Módulo

- El OSINT es **legal** cuando trabaja con información pública; acceder a sistemas privados no lo es
- La información OSINT es principalmente un **orientador de la investigación**, no prueba directa
- La **cadena de custodia digital** (hash, fecha, quién accedió) es fundamental para el valor judicial
- Documenta todo con **fecha, hora y hash**: las evidencias digitales son volátiles
- Los informes deben tener **nivel estratégico** (para decisores) y **nivel técnico** (para el expediente)
- Aplica siempre el **Código Almirante** para valorar la fiabilidad de cada dato
- El **OPSEC** también te protege a ti: verifica qué información tuya es pública

---

## 🏋️ Ejercicio Final

1. Diseña una investigación ficticia completa siguiendo el flujo de este módulo:
   - Define las NI
   - Documenta las fuentes que consultarías
   - Crea la estructura de carpetas
   - Redacta un resumen ejecutivo de una página

2. Haz un **audit OSINT sobre ti mismo**:
   - ¿Qué información tuya aparece en Google?
   - ¿Tus fotos tienen metadatos GPS?
   - ¿Qué revelan tus perfiles públicos?

---

## 🎓 Fin del Curso — Próximos Pasos

Enhorabuena por completar el curso **ARGOS OSINT**. Para seguir mejorando:

- **Practica con CTFs de OSINT:** [Trace Labs CTF](https://www.tracelabs.org/), [Sofia Santos OSINT CTF](https://gralhix.com/list-of-osint-exercises/)
- **Mantente actualizado:** Sigue a investigadores de referencia en Twitter/LinkedIn
- **Únete a comunidades:** GINSEG, IntelCon, Bellingcat Community
- **Formación avanzada:** Cursos de SANS CTI, Recorded Future, certificación OSCP

> *"Son más importantes los conceptos aprendidos que recordar las herramientas concretas. Es posible que algunas herramientas dejen de funcionar de un día para otro. Siempre hay varios caminos para llegar a la misma información."*

---

[← Módulo 10](10-automatizacion-frameworks.md) | [⬆ Inicio](../README.md)
