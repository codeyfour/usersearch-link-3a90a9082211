# Módulo 02 — Búsqueda Avanzada y Google Dorks
## 🟢 Nivel: Básico

[← Módulo 01](01-entorno-preparacion.md) | [Siguiente: Módulo 03 →](03-reconocimiento-web.md)

---

## El Arte de Buscar

La mayoría de la gente usa Google con una o dos palabras y se queda con los primeros resultados. Un investigador OSINT lleva la búsqueda al extremo, extrayendo información que para la mayoría permanece invisible.

> 💡 **Regla de oro:** *"Hay varios caminos para llegar a la misma información. Elige la herramienta correcta para cada cometido."*

---

## Operadores Booleanos: La Base de Todo

Los operadores booleanos son la gramática de las búsquedas avanzadas. Forman la base de los conjuntos matemáticos y la lógica para búsquedas en bases de datos.

| Operador | Función | Ejemplo |
|----------|---------|---------|
| `AND` | Ambas palabras deben aparecer | `portátil AND barato` |
| `OR` | Al menos una palabra | `portátil OR tablet` |
| `NOT` o `-` | Excluir término | `hombre -asesinado` |
| `" "` | Frase exacta | `"portátil barato"` |
| `*` | Comodín (rellena espacios) | `guardia * civil` |
| `( )` | Agrupar operadores | `(guardia OR policía) AND civil` |

---

## Google Dorks: Búsquedas de Nivel Profesional

Los **Google Dorks** (también llamados Google Hacking) son consultas avanzadas que explotan los operadores especiales de Google para localizar información muy concreta. Son una herramienta fundamental en cualquier investigación.

### Operadores por función

#### 🔍 Búsqueda en sitios específicos

```
site:guardiacivil.es
site:*.es inurl:wp-admin
site:es.linkedin.com/in "guardia civil"
```

#### 📄 Búsqueda por tipo de archivo

```
site:guardiacivil.es filetype:pdf
site:*.org (ext:doc OR ext:pdf OR ext:docx OR ext:xls)
filetype:log before:2020
allintext:password filetype:log
```

#### 🔤 Búsqueda en partes específicas de la página

```
# En el título
intitle:"panel de administración"
allintitle:guardia civil madrid

# En la URL
inurl:reset inurl:password
allinurl:admin login

# En el texto
intext:"correo electrónico" intext:"@guardiacivil.es"
allintext:password filetype:log

# En los enlaces
inanchor:"guardia civil"
```

#### 🗺️ Búsqueda en subdominios y dominios

```
site:*.guardiacivil.es
site:*.es -site:*.guardiacivil.es "guardia civil"
related:guardiacivil.es
```

#### 📅 Búsqueda temporal

```
filetype:log after:2022 before:2024
[incendio AND seseña] 10/04/2021..13/04/2021
```

#### 🔗 Búsqueda en redes sociales

```
@guardia site:twitter.com
#guardiacivil site:instagram.com
```

#### 💰 Búsqueda por precio y rango

```
portátiles 300€..400€
```

---

### Dorks prácticos para investigadores policiales

```
# Localizar perfiles de Guardias Civiles en LinkedIn
site:es.linkedin.com/in "guardia civil"

# Buscar documentos PDF de la Guardia Civil
site:*.guardiacivil.es filetype:pdf

# Encontrar metadatos de archivos Excel de la GC
site:*.guardiacivil.es (ext:xls OR ext:xlsx)

# Buscar cámaras IP expuestas
intitle:"webcamxp 5"
intitle:"live view" inurl:view.shtml

# Buscar paneles de administración expuestos
inurl:top.htm inurl:currenttime
intitle:"index of" "/mysql"
intext:bbva intitle:"index of/documents"

# Buscar archivos de contraseñas expuestos (análisis forense)
allintext:password filetype:log
ext:pwd inurl:(service | authors | administrators | users)

# Buscar rutas locales filtradas (Windows)
ext:pdf intext:"c users"
ext:pdf intext:"c documents and settings"

# Buscar aplicaciones Android expuestas
site:es.* intitle:"index of" *.apk

# Buscar vulnerabilidades en WordPress
site:*.es inurl:wp-admin
site:*.es inurl:wp-content

# Localizar documentales o vídeos eliminados
# Consejo: usar Yandex en lugar de Google para contenido retirado
```

---

### Google Hacking Database (GHDB)

La base de datos de Google Hacking contiene miles de dorks categorizados:
- 🔗 [exploit-db.com/google-hacking-database](https://www.exploit-db.com/google-hacking-database)

Categorías principales:
- Footholds (puntos de entrada)
- Files containing usernames
- Sensitive directories
- Web server detection
- Vulnerable files
- Error messages
- Files containing passwords

---

### Herramientas para generar Dorks automáticamente

- 🔗 [DorkGenius](https://dorkgenius.com/) — Genera dorks con IA
- 🔗 [DorkGPT](https://www.dorkgpt.com/) — Similar, basado en GPT
- 🔗 [Advangle](http://advangle.com/) — Constructor visual de búsquedas avanzadas
- 🔗 [Pentest-Tools Google Hacking](https://pentest-tools.com/information-gathering/google-hacking) — Dado un dominio, busca vulnerabilidades con dorks

---

## Otros Motores de Búsqueda

> 💡 **Regla clave:** Cada motor de búsqueda indexa contenido diferente. Lo que no encuentras en Google, puede estar en Yandex o Bing.

### DuckDuckGo
- No rastrea a los usuarios
- Bueno para búsquedas privadas
- 🔗 [duckduckgo.com](https://duckduckgo.com)

### Yandex (imprescindible para investigadores)
- Motor de búsqueda ruso
- **Excelente para encontrar contenido retirado de Google** (documentales, vídeos eliminados)
- **Muy superior en búsqueda inversa de imágenes** (reconocimiento facial)
- Indexa más contenido de habla rusa y del espacio post-soviético
- 🔗 [yandex.com](https://yandex.com)

> 🔑 **Ejemplo real:** Si buscas el documental "Hechos Probados" que fue retirado de todas las plataformas occidentales, lo encontrarás en Yandex cuando no aparece en Google.

### Bing
- A veces indexa contenido que Google no muestra
- El operador `ip:` permite buscar por dirección IP
- 🔗 [bing.com](https://bing.com)

### Búsquedas en YouTube
- Busca directamente en YouTube para encontrar vídeos que no aparecen en Google
- Usa `site:youtube.com "término"` en Google para búsquedas más precisas

### Búsquedas en Twitter/X
- 🔗 [x.com](https://x.com)
- Operadores útiles: `from:usuario`, `to:usuario`, `#hashtag`, `since:2022-01-01`, `until:2022-12-31`
- 🔗 [tweetdeck.twitter.com](https://tweetdeck.twitter.com) — Para monitorización avanzada

---

## El Idioma del Objetivo

> *"Si realizamos las búsquedas en el idioma del objetivo, encontraremos mucha más información y obtendremos resultados de mayor calidad."*

**Consejo práctico:** Usa **DeepL** en lugar de Google Translate para traducciones más precisas:
- 🔗 [deepl.com](https://www.deepl.com)

Si investigas a un ciudadano rumano, busca en rumano. Si investigas foros de habla rusa, usa Yandex y busca en ruso.

---

## Recomendaciones de Búsqueda

### Si obtienes demasiados resultados:
- Añade más conceptos relevantes y combínalos con `AND`
- Busca en campos más específicos (`intitle:`, `inurl:`)
- Elimina truncamientos: en vez de `deli*`, busca `delito`
- Usa comillas para frases exactas

### Si obtienes pocos resultados:
- Añade sinónimos combinándolos con `OR`
- Busca en campos más generales (cuerpo del texto)
- Usa truncamientos: en vez de `delito`, busca `deli*`
- Prueba otro motor de búsqueda

---

## Google Advanced Search

La búsqueda avanzada de Google ofrece una interfaz gráfica para construir dorks:
- 🔗 [google.es/advanced_search](https://www.google.es/advanced_search)

---

## 📌 Resumen del Módulo

- Los operadores booleanos (AND, OR, NOT) son la base de las búsquedas avanzadas
- Los **Google Dorks** permiten localizar información que no aparece en búsquedas normales
- La **GHDB** en exploit-db.com es un repositorio de miles de dorks categorizados
- **Yandex** es superior a Google para búsquedas de contenido retirado y reconocimiento facial en imágenes
- Busca **siempre en el idioma del objetivo**
- Un investigador usa múltiples motores de búsqueda, no solo Google

---

## 🏋️ Ejercicios Prácticos (CTF)

**Ejercicio 1:** Construye un dork para localizar perfiles de Guardias Civiles en LinkedIn.
<details>
<summary>Ver solución</summary>

```
site:es.linkedin.com/in "guardia civil"
```
</details>

**Ejercicio 2:** Busca archivos Excel publicados en el dominio de la Guardia Civil y extrae los metadatos del que encuentres.
<details>
<summary>Ver solución</summary>

```
# Dork:
site:*.guardiacivil.es (ext:xls OR ext:xlsx)

# Tras descargar el archivo, extrae metadatos con:
exiftool LISTADO_UNIDADES_ATGC.xls
```
</details>

**Ejercicio 3:** Usando Yandex, busca el documental "Hechos Probados" para ver online o descargar.
<details>
<summary>Ver solución</summary>

Busca directamente en [yandex.com](https://yandex.com): `"Hechos Probados" documental completo`. No necesitas ni dorks — basta con Yandex cuando Google no lo muestra.
</details>

---

[← Módulo 01](01-entorno-preparacion.md) | [Siguiente: Módulo 03 — Reconocimiento Web →](03-reconocimiento-web.md)
