# Módulo 06 — Redes Sociales e Identidades Digitales
## 🟡 Nivel: Intermedio

[← Módulo 05](05-imagenes-metadatos-geolocalizacion.md) | [Siguiente: Módulo 07 →](07-infraestructura-red.md)

---

## Redes Sociales como Fuente de Inteligencia

Las redes sociales son la fuente OSINT más rica en información personal: revelan identidades, relaciones, ubicaciones, rutinas, opiniones y contactos. Un perfil bien analizado puede proporcionar más información que horas de vigilancia física.

### Qué buscar en un perfil de red social

| Categoría | Información |
|-----------|-------------|
| **Identidad** | Nombre real, apodos, foto, fecha de nacimiento |
| **Ubicación** | Ciudad declarada, check-ins, fondos de fotos, etiquetas geográficas |
| **Relaciones** | Amigos, familiares, conocidos, organizaciones |
| **Actividad** | Horarios de publicación (revelan rutinas), días activos |
| **Dispositivos** | Metadatos de fotos, "Publicado desde iPhone/Android" |
| **Opiniones** | Ideología, afiliaciones, gustos |
| **Historia** | Publicaciones antiguas pueden revelar mucho |

---

## Identidades Falsas (Sock Puppets): Qué son y cómo detectarlas

Un **sock puppet** es una identidad falsa creada para infiltrarse en comunidades, obtener información o manipular conversaciones online. Como investigador debes saber:

1. **Cómo se crean** — para entender cómo operan los delincuentes
2. **Cómo detectarlas** — para identificar infiltrados o cuentas falsas en investigaciones

### Señales de alerta de una cuenta falsa

```
□ Cuenta creada recientemente (verificar en redes que muestran fecha de creación)
□ Foto de perfil generada por IA (verificar en https://www.aiornot.com)
□ Pocos seguidores pero muchas cuentas seguidas
□ Publicaciones solo en un tema o muy uniformes
□ Sin interacción orgánica (comentarios, reacciones de amigos reales)
□ Historia de cuenta inconsistente o vacía
□ Avatar de "thispersondoesnotexist.com"
```

### Herramientas para detectar imágenes IA

- 🔗 [AI or Not](https://www.aiornot.com) — Detecta si una foto fue generada por IA
- 🔗 [Am I Real](https://seintpl.github.io/AmIReal/) — Especializado en caras IA
- 🔗 [This Person Does Not Exist](https://this-person-does-not-exist.com) — Para entender el patrón de fotos IA

---

## Análisis de Redes Sociales (SNA)

El **Análisis de Redes Sociales** (Social Network Analysis) estudia las relaciones entre individuos para identificar actores clave, grupos y estructuras de poder.

### Conceptos básicos

- **Nodo:** Cada individuo/cuenta en la red
- **Arista/Enlace:** Relación entre dos nodos (seguidor, amigo, mención)
- **Grado:** Número de conexiones directas de un nodo
- **Centralidad:** Importancia de un nodo en la red
- **Clúster:** Grupo de nodos fuertemente interconectados

### Aplicación práctica

Aplicando SNA a los mensajes filtrados del grupo criminal Conti, se identificaron los actores con mayor relevancia en la red: aquellos que conectaban con más personas eran los líderes y gestores del grupo criminal, independientemente de si se identificaban como tales.

### Maltego (ver también Módulo 10)

La herramienta más potente para SNA en investigaciones OSINT:
- 🔗 [maltego.com](https://www.maltego.com)
- Versión gratuita (Maltego CE) disponible

---

## Investigación en Facebook

### Búsquedas avanzadas en Facebook

```
# Directamente en el buscador de Facebook:
"nombre apellido" + ciudad
Personas llamadas "nombre" que trabajan en "empresa"

# Usando Google Dorks:
site:facebook.com "nombre apellido"
site:facebook.com/people/ "nombre"
```

### Facebook ID y análisis de perfiles

```bash
# Encontrar el ID numérico de un perfil
# Visita: https://findmyfbid.in/
# O: https://lookup-id.com/

# Una vez con el ID, puedes acceder directamente:
https://www.facebook.com/profile.php?id=NUMERO_ID
```

### IntelX: Búsqueda en datos filtrados de Facebook

- 🔗 [intelx.io](https://intelx.io)
- Contiene bases de datos de filtraciones masivas

---

## Investigación en Instagram

### Técnicas básicas

```bash
# Ver publicaciones archivadas y etiquetas
# Perfil/Etiquetas: https://www.instagram.com/username/tagged/

# Herramienta: Osintgram
git clone https://github.com/Datalux/Osintgram.git
cd Osintgram
pip install -r requirements.txt --break-system-packages
python3 main.py PERFIL_OBJETIVO
```

### Metadatos de fotos en Instagram

Instagram elimina los metadatos GPS de las imágenes subidas, pero:
- Las fotos con etiquetas de ubicación manual siguen siendo rastreables
- El fondo de la foto puede revelar ubicación mediante análisis visual

---

## Investigación en Twitter / X

### Búsqueda avanzada

- 🔗 [twitter.com/search-advanced](https://twitter.com/search-advanced)

```
# Operadores de búsqueda de Twitter
from:usuario          # Tweets de un usuario específico
to:usuario            # Tweets mencionando a un usuario
@usuario              # Menciones de un usuario
#hashtag              # Por hashtag
"frase exacta"        # Frase exacta
lang:es               # Por idioma
since:2022-01-01      # Desde una fecha
until:2022-12-31      # Hasta una fecha
geocode:40.4,-3.7,10km # Por localización geográfica
filter:media          # Solo tweets con fotos/vídeos
filter:links          # Solo tweets con enlaces
-filter:retweets      # Excluir retweets
```

### Twint: Raspado de Twitter sin API

```bash
# Instalación
pip install twint --break-system-packages

# Tweets de un usuario
twint -u usuario

# Con fecha
twint -u usuario --since 2023-01-01 --until 2023-12-31

# Buscar por término
twint -s "guardia civil" --lang es

# Guardar en CSV
twint -u usuario -o resultados.csv --csv
```

### Análisis de patrones de actividad

Los horarios de publicación revelan información valiosa:
- **Zona horaria** del usuario
- **Rutinas diarias** (trabajo, descanso)
- **Días activos** vs inactivos

Herramienta: [Tweetbeaver](https://tweetbeaver.com)

---

## Investigación en LinkedIn

### Búsquedas sin cuenta

```
# Usar Google Dorks
site:es.linkedin.com/in "término de búsqueda"
site:linkedin.com "empresa" "cargo" "ciudad"
```

### Información útil en LinkedIn

- Historial laboral (fechas exactas)
- Conexiones y red profesional
- Formación y certificaciones
- Recomendaciones (revelan relaciones)
- Grupos de interés

---

## Telegram: Canal de Inteligencia Criminal

Telegram es ampliamente utilizado por grupos criminales, traficantes de datos y comunidades underground debido a sus características de privacidad.

### Búsqueda en Telegram

- 🔗 [tgstat.com](https://tgstat.com) — Estadísticas y búsqueda de canales
- 🔗 [telemetr.io](https://telemetr.io) — Buscador de canales y grupos
- Búsqueda directa en la app por términos o @username

### Canales de inteligencia sobre ransomware (relevantes para investigadores)

```
@darktracer_official   — Seguimiento de víctimas de ransomware
@DarkfeedNews          — Noticias sobre amenazas dark web
@ransomwatcher         — Monitor de grupos ransomware
```

> ⚠️ Estos canales contienen información sensible. Accede siempre desde tu entorno de investigación protegido (VM + VPN).

---

## Análisis de Patrones de Comportamiento

Los patrones de comportamiento online revelan información sobre el perfil psicológico y las rutinas del investigado:

### Análisis temporal

```python
# Analizar horarios de publicación
# Herramienta: Tweet Analyzer (disponible en GitHub)
# Genera gráficas de actividad por hora y día de la semana
```

### Análisis lingüístico

- **Vocabulario** — Puede revelar nivel educativo, región de origen
- **Errores ortográficos** — Patrón identificativo único
- **Expresiones locales** — Geolocalización por dialecto
- **Cambios de idioma** — Puede revelar origen o contactos internacionales

---

## 📌 Resumen del Módulo

- Las redes sociales revelan identidad, ubicación, relaciones y rutinas
- Los **sock puppets** son cuentas falsas; aprende a detectarlos con señales de alerta e IA
- El **Análisis de Redes Sociales (SNA)** mapea relaciones para identificar actores clave
- Cada red social tiene técnicas y herramientas específicas de investigación
- **Telegram** es una fuente clave de inteligencia sobre actividad criminal organizada
- Los **patrones de comportamiento** (horarios, lenguaje) son tan valiosos como el contenido

---

## 🏋️ Ejercicio Práctico

1. Crea una cuenta de prueba en Twitter y analiza el patrón de actividad de un perfil público usando la búsqueda avanzada
2. Usa los dorks de LinkedIn para buscar perfiles de una organización pública
3. Con una foto de perfil pública, verifica si fue generada por IA usando [AI or Not](https://www.aiornot.com)
4. **CTF:** Encuentra el patrón de actividad horaria de un usuario de Twitter de tu elección — ¿en qué franja horaria publica más? ¿Qué zona horaria sugiere?

---

[← Módulo 05](05-imagenes-metadatos-geolocalizacion.md) | [Siguiente: Módulo 07 — Infraestructura de Red →](07-infraestructura-red.md)
