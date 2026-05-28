# Módulo 05 — Imágenes, Metadatos y Geolocalización
## 🟡 Nivel: Intermedio

[← Módulo 04](04-perfiles-emails.md) | [Siguiente: Módulo 06 →](06-redes-sociales-identidades.md)

---

## Metadatos: La Información Oculta en los Archivos

Los **metadatos** son datos sobre datos. Todo archivo digital contiene información técnica sobre su creación, modificación y contenido que no siempre es visible a simple vista pero que puede ser extraordinariamente reveladora en una investigación.

### Tipos de metadatos

| Tipo | Descripción | Ejemplos |
|------|-------------|---------|
| **Descriptivos** | Quién, qué, cuándo y dónde | Nombre del fotógrafo, fecha, coordenadas GPS |
| **Estructurales** | Cómo está construido el archivo | Formato JPEG, resolución, modo de color |
| **Administrativos** | Gestión del archivo | Propietario, licencia, fecha de creación/modificación, software utilizado |

### Casos reales de metadatos como clave de investigación

**Caso 1 — McAfee localizado en Guatemala:**
El fundador de McAfee, buscado internacionalmente, publicó una foto con un periodista sin eliminar los metadatos EXIF. Las coordenadas GPS incorporadas en la imagen revelaron que se encontraba en Guatemala.

**Caso 2 — Contrato de vacunas AstraZeneca:**
La Unión Europea publicó un contrato de vacunas en PDF con contenido oculto en los metadatos de los marcadores, revelando datos que debían estar censurados.

**Caso 3 — Licitación y empresa adjudicataria:**
En una licitación pública, el pliego técnico en PDF contenía la palabra "Grusamar" en el campo autor y había sido guardado meses antes de la adjudicación. La empresa "Grusamar Ingeniería y Consulting" terminó ganando el concurso.

**Caso 4 — Bellingcat y el vuelo MH17:**
Bellingcat utilizó los metadatos de imágenes y vídeos publicados en redes sociales para identificar el tipo, origen y ruta del misil que derribó el avión MH17, así como los responsables.

---

## ExifTool: La Herramienta Estándar

**ExifTool** es la herramienta de referencia para leer, escribir y editar metadatos de prácticamente cualquier tipo de archivo.

```bash
# Instalación
sudo apt install exiftool

# Leer todos los metadatos de una imagen
exiftool foto.jpg

# Metadatos de un PDF
exiftool documento.pdf

# Metadatos de un archivo Word/Excel
exiftool documento.docx
exiftool hoja.xlsx

# Solo mostrar campos específicos
exiftool -GPS* foto.jpg              # Solo coordenadas GPS
exiftool -Author documento.pdf      # Solo el autor
exiftool -CreateDate foto.jpg       # Solo la fecha de creación

# Procesar múltiples archivos en una carpeta
exiftool /ruta/a/carpeta/

# Exportar a CSV
exiftool -csv /ruta/a/carpeta/ > metadatos.csv

# Eliminar todos los metadatos (para limpiar archivos propios)
exiftool -all= foto.jpg
```

**Ejemplo de salida con coordenadas GPS:**
```
GPS Latitude                    : 40 deg 24' 54.60" N
GPS Longitude                   : 3 deg 41' 34.80" W
GPS Altitude                    : 667 m Above Sea Level
GPS Date/Time                   : 2023:05:15 14:23:11Z
Author                          : Juan García
Software                        : Adobe Photoshop CS6
```

---

## Pymeta: Metadatos de Documentos Públicos

Busca y descarga documentos de un dominio, extrayendo automáticamente sus metadatos (especialmente útil para identificar usuarios internos de una organización):

```bash
# Instalación
git clone https://github.com/m8r0wn/pymeta.git
cd pymeta
pip install -r requirements.txt --break-system-packages

# Buscar documentos en un dominio y extraer metadatos
python3 pymeta.py -d empresa.com

# Solo buscar PDFs
python3 pymeta.py -d empresa.com -t pdf

# Solo buscar archivos Word
python3 pymeta.py -d empresa.com -t docx
```

> 💡 **Caso de uso:** Ejecutar Pymeta contra el dominio de una empresa puede revelar nombres de empleados, estructuras de directorio internas y versiones de software a través de los metadatos de sus documentos públicos.

---

## Herramientas Online para Metadatos

| Herramienta | URL | Tipo |
|-------------|-----|------|
| Jeffrey's Exif Viewer | https://exif.regex.info/exif.cgi | Imágenes |
| Metadata2go | https://www.metadata2go.com | Múltiples formatos |
| ExifData | https://www.exifdata.com | Imágenes |

> ⚠️ **Precaución:** Fíjate bien a dónde subes los archivos. En investigaciones sensibles, usa herramientas offline (ExifTool en tu VM) para no exponer los archivos.

---

## Búsqueda Inversa de Imágenes

La búsqueda inversa de imágenes permite encontrar otras apariciones de una foto en internet, identificar personas y localizar el origen de una imagen.

### Recomendaciones de uso

1. Empieza siempre por **Yandex** — es el más potente para reconocimiento facial
2. Continúa con **Bing Visual Search**
3. Usa **Google Images** como tercera opción
4. Si hay texto en la imagen, prueba con recortes del texto

### Motores de búsqueda inversa

| Servicio | URL | Punto fuerte |
|----------|-----|-------------|
| **Yandex Images** | https://yandex.com/images/ | Reconocimiento facial, más resultados |
| **Google Images** | https://images.google.com | Más popular, bueno para objetos |
| **Bing Visual Search** | https://www.bing.com/visualsearch | Buena alternativa a Google |
| **TinEye** | https://tineye.com | Rastreo exacto de imágenes |
| **PimEyes** | https://pimeyes.com | Especializado en reconocimiento facial |

### Técnicas para mejorar los resultados

```
1. Aumenta la resolución de la imagen antes de buscar
2. Recorta para aislar la cara o el objeto de interés
3. Elimina el fondo si es posible: https://cleanup.pictures/
4. Prueba con diferentes recortes de la misma imagen
5. Manipulación de imágenes para mejorar la búsqueda:
   - https://cleanup.pictures/
   - https://mever.iti.gr/forensics/ (análisis de autenticidad)
```

---

## Geolocalización por Imágenes

Una de las técnicas más poderosas del OSINT: determinar **dónde fue tomada una foto** a partir de pistas visuales.

### Pistas a analizar en una imagen

- **Arquitectura y edificios** — estilos diferentes por región/país
- **Vegetación** — tipos de plantas características de cada zona
- **Señales de tráfico** — formato varía por países
- **Matrículas de vehículos** — revelan país/región
- **Idioma en carteles** — idioma y alfabeto
- **Uniformes y banderas** — identifican nación o cuerpo
- **Infraestructura eléctrica** — postes, cables, transformadores
- **Sombras** — revelan posición del sol (hora y latitud)

### Herramientas de geolocalización

#### Google Maps / Street View
- Confirmar ubicaciones usando la vista de calle
- Comparar elementos visuales con el entorno real

#### GeoHints
- 🔗 [geohints.com](https://geohints.com)
- Guía de pistas visuales por país para geolocalización

#### GeoGuessr
- 🔗 [geoguessr.com](https://geoguessr.com)
- Juego que entrena la habilidad de geolocalización visual

#### Estimación de geolocalización por IA
- 🔗 [labs.tib.eu/geoestimation](https://labs.tib.eu/geoestimation/)
- Usa IA para estimar la ubicación de una imagen

#### Identificación de vehículos
- 🔗 [carnet.ai](https://carnet.ai)
- Identifica marca, modelo y año de vehículos en imágenes

---

## Geolocalización por Sombras

Las sombras en una imagen revelan la posición del sol en el momento de la foto, lo que permite calcular la hora del día, la estación del año y aproximar la latitud.

### ShadowFinder (Bellingcat)

```
# Notebook de Google Colab (no requiere instalación)
https://colab.research.google.com/github/Bellingcat/ShadowFinder/blob/main/ShadowFinderColab.ipynb
```

### Herramientas de posición solar

| Herramienta | URL | Función |
|-------------|-----|---------|
| **SunCalc** | https://www.suncalc.org | Posición solar por fecha, hora y lugar |
| **ShadowMap** | https://shademap.app | Mapa de sombras por hora y fecha |
| **ShadowMap App** | https://app.shadowmap.org | Versión 3D |

### Proceso de geolocalización por sombras

1. Identifica objetos con sombra medible (edificio, árbol, persona)
2. Mide el ángulo de la sombra respecto al norte (si se conoce)
3. Estima la longitud de la sombra respecto al objeto
4. Usa SunCalc para encontrar qué lugares/horas producen ese patrón solar
5. Combina con otras pistas visuales para confirmar

---

## Autenticidad de Imágenes

Antes de usar una imagen como evidencia, verifica que no ha sido manipulada:

- 🔗 [Forensically](https://29a.ch/photo-forensics/) — Análisis de manipulación de imágenes
- 🔗 [FotoForensics](https://fotoforensics.com) — Error Level Analysis (ELA)
- 🔗 [HIVE AI Detector](https://hivemoderation.com) — Detectar imágenes generadas por IA
- 🔗 [AI or Not](https://www.aiornot.com) — Detectar imágenes IA
- 🔗 [Am I Real](https://seintpl.github.io/AmIReal/) — Detectar caras generadas por IA

---

## Geolocalización de Redes WiFi

Las redes WiFi tienen una ubicación física. Con el SSID o BSSID de una red, es posible aproximar dónde se encuentra.

### Geowifi

```bash
# Instalación
git clone https://github.com/GONZOsint/geowifi.git
cd geowifi
pip install -r requirements.txt --break-system-packages

# Buscar por SSID (nombre de red)
python3 geowifi.py -s "Nombre_Red_WiFi"

# Buscar por BSSID (MAC del router)
python3 geowifi.py -b AA:BB:CC:DD:EE:FF
```

---

## 📌 Resumen del Módulo

- Los **metadatos** de fotos, documentos y archivos pueden revelar autor, fecha, software y coordenadas GPS
- **ExifTool** es la herramienta estándar para extraer metadatos de cualquier archivo
- **Pymeta** automatiza la búsqueda de documentos públicos de una organización y extrae sus metadatos
- **Yandex** es el mejor motor para búsqueda inversa de imágenes (especialmente reconocimiento facial)
- La **geolocalización por imágenes** combina múltiples pistas visuales para determinar ubicaciones
- Las **sombras** en fotografías revelan posición solar que permite aproximar lugar y hora
- Antes de usar una imagen como evidencia, verifica su **autenticidad**

---

## 🏋️ Ejercicio Práctico

1. Toma una foto con tu teléfono que tenga GPS activado y analiza sus metadatos con `exiftool`
2. Busca las coordenadas GPS extraídas en Google Maps — ¿coinciden con donde las tomaste?
3. Elige una imagen pública de internet y realiza búsqueda inversa en Yandex, Google e Bing
4. Practica geolocalización visual: [GeoGuessr](https://geoguessr.com)
5. **CTF:** Descarga el listado de unidades de Tráfico de la GC y extrae sus metadatos. ¿Quién creó el archivo?

---

[← Módulo 04](04-perfiles-emails.md) | [Siguiente: Módulo 06 — Redes Sociales e Identidades →](06-redes-sociales-identidades.md)
