# Módulo 01 — Preparación del Entorno de Trabajo
## 🟢 Nivel: Básico

[← Módulo 00](00-introduccion-osint.md) | [Siguiente: Módulo 02 →](02-busqueda-avanzada-dorks.md)

---

## ¿Por qué necesitamos un entorno especial?

Cuando realizas investigaciones OSINT, necesitas protegerte a ti mismo tanto como al proceso de investigación:

1. **Separación de entornos:** No mezcles tu actividad personal con la investigación
2. **Anonimato operacional:** Evita que el investigado sepa que está siendo investigado
3. **Reproducibilidad:** Poder repetir exactamente el mismo proceso
4. **Seguridad:** Evitar comprometer tu equipo principal al acceder a sitios potencialmente peligrosos

---

## Máquina Virtual: Tu Laboratorio de Investigación

La base de todo entorno OSINT profesional es una **máquina virtual (VM)**. Se trata de un ordenador virtual que corre dentro de tu ordenador real, completamente aislado.

### ¿Por qué usar una VM?

- Puedes resetearla si algo va mal
- Está aislada de tu sistema principal
- Puedes tener varias VMs para distintos casos
- Si visitas una web peligrosa, solo afecta a la VM

### Software de Virtualización

**Opción 1 — VMware Workstation (recomendado):**
- 🔗 [VMware Workstation Pro](https://www.vmware.com/products/workstation-player.html) (gratuito para uso personal)
- Más rendimiento y funciones que VirtualBox

**Opción 2 — VirtualBox (alternativa gratuita):**
- 🔗 [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- Gratuito y de código abierto

### Sistema Operativo para la VM

**Kali Linux (recomendado para OSINT):**
- 🔗 [Kali Linux para VMs](https://www.kali.org/get-kali/#kali-virtual-machines)
- Incluye cientos de herramientas preinstaladas
- Descarga la imagen `.ova` y ábrela directamente con tu software de virtualización

**Otras opciones:**
- [Parrot OS](https://www.parrotsec.org) — Más ligero, también orientado a seguridad
- [Ubuntu](https://ubuntu.com) — Más amigable para principiantes

### Instalación de Kali Linux en VirtualBox

```bash
# Tras importar la imagen OVA:
# 1. Ajusta la RAM (mínimo 4GB recomendado)
# 2. Ajusta los procesadores (mínimo 2)
# 3. Configura la red: NAT para uso normal, Solo-Anfitrión para aislamiento

# Primer arranque - actualiza el sistema:
sudo apt update && sudo apt upgrade -y

# Instala las guest additions para mejor integración:
sudo apt install -y virtualbox-guest-additions-iso
```

---

## Comandos Básicos de Linux

Si vienes de Windows, estos son los comandos esenciales:

### Navegación y archivos

```bash
# Ver dónde estás
pwd

# Listar archivos
ls -la

# Cambiar de directorio
cd /ruta/al/directorio
cd ..          # Subir un nivel
cd ~           # Ir al directorio home

# Crear directorio
mkdir nombre_carpeta
mkdir -p ruta/completa/de/carpetas

# Copiar archivos
cp origen destino

# Mover/renombrar
mv origen destino

# Eliminar (¡cuidado, no hay papelera!)
rm archivo
rm -rf carpeta   # Elimina carpeta y todo su contenido

# Ver contenido de un archivo
cat archivo.txt
less archivo.txt   # Paginado (q para salir)
head -20 archivo.txt  # Primeras 20 líneas
tail -20 archivo.txt  # Últimas 20 líneas
```

### Búsqueda de archivos

```bash
# Buscar archivo por nombre
find / -name "archivo.txt" 2>/dev/null
locate archivo.txt   # Más rápido (usa base de datos)
sudo updatedb        # Actualiza la base de datos de locate

# Buscar texto dentro de archivos
grep -r "texto_buscado" /ruta/
grep -i "texto"       # Sin distinguir mayúsculas
grep -n "texto"       # Muestra número de línea
```

### Redes

```bash
# Ver configuración de red
ip a
ifconfig

# Ver conexiones activas
ss -tulpn
netstat -tulpn

# Hacer ping
ping google.com

# Trazar ruta
traceroute google.com

# Consulta DNS
nslookup dominio.com
dig dominio.com
```

### Descargar archivos

```bash
# Descargar un archivo
wget https://url.com/archivo.zip
curl -O https://url.com/archivo.zip

# Descargar una web completa (para análisis offline)
wget --accept html --mirror --page-requisites --convert-links --no-parent https://ejemplo.com

# Clonar página web
wget -mkEpnp https://ejemplo.com
```

### Verificar integridad de archivos

```bash
# En Linux
md5sum archivo
sha256sum archivo

# En Windows (PowerShell)
Get-FileHash .\archivo -Algorithm SHA256
```

---

## Navegadores para OSINT

Utiliza **navegadores separados** para la investigación. Nunca uses tu navegador personal.

### Firefox con extensiones OSINT

Firefox es el navegador más recomendado para OSINT por su extensibilidad.

**Extensiones recomendadas:**
- 🔗 [Awesome Browser Extensions for OSINT](https://github.com/osintambition/Awesome-Browser-Extensions-for-OSINT)

Extensiones esenciales:
| Extensión | Función |
|-----------|---------|
| **FoxyProxy** | Gestión de proxies por reglas |
| **SingleFile** | Guardar páginas web completas |
| **DownThemAll** | Descargar múltiples archivos |
| **Reverse Image Search** | Búsqueda inversa de imágenes |
| **Wappalyzer** | Identificar tecnologías web |
| **uBlock Origin** | Bloquear rastreadores |

### Marcadores organizados

Organiza tus herramientas OSINT como marcadores del navegador. Repositorio recomendado:
- 🔗 [OSINT Tool Collection](https://github.com/cipher387/osint_stuff_tool_collection)

---

## VPN: Protege tu IP Real

Una VPN (Virtual Private Network) oculta tu dirección IP real al navegar.

### ¿Cuándo usar VPN en OSINT?
- Cuando accedas a webs que podrían registrar tu IP
- Cuando investigues desde redes corporativas
- Cuando necesites acceder a contenido geolocalizado

### Opciones recomendadas

**Para investigaciones:** 
- [ProtonVPN](https://protonvpn.com) — Política sin registros verificada, sede en Suiza
- [Mullvad](https://mullvad.net) — Aceptan pagos anónimos

**Para pruebas básicas (gratuita):**
- [TunnelBear](https://www.tunnelbear.com) — Limitada pero válida para empezar

> ⚠️ Las VPNs gratuitas suelen registrar tu actividad y venderla. Evítalas en investigaciones reales.

---

## Tor: Anonimato Avanzado

**Tor** (The Onion Router) enruta tu tráfico a través de múltiples nodos cifrados, proporcionando un alto nivel de anonimato.

### Cómo funciona Tor

```
Tu PC → Nodo 1 (Guard) → Nodo 2 (Middle) → Nodo 3 (Exit) → Internet
        [Cifrado 3]       [Cifrado 2]        [Cifrado 1]
```

Cada nodo solo conoce al anterior y al siguiente, nunca el origen y destino completos.

### Tor Browser

La forma más sencilla de usar Tor:
- 🔗 [Tor Browser](https://www.torproject.org/download/)
- Navegador preconfigurado con todo lo necesario
- Permite acceder a sitios `.onion` (Dark Web)

### Proxychains (para herramientas de línea de comandos)

Permite usar Tor con cualquier herramienta de terminal:

```bash
# Instalar
sudo apt install tor proxychains4

# Configurar /etc/proxychains4.conf
# Añadir al final: socks5 127.0.0.1 9050

# Iniciar servicio Tor
sudo systemctl start tor

# Usar cualquier herramienta a través de Tor
proxychains4 curl https://check.torproject.org
proxychains4 nmap -sT objetivo.com
```

### Tor + Red de nodos

Herramienta para visualizar cómo fluye el tráfico Tor:
- 🔗 [TorFlow Visualization](https://torflow.uncharted.software/)

---

## Cuentas e Identidades de Investigación

Para muchas investigaciones necesitarás acceder a plataformas con una cuenta. **Nunca uses tus cuentas personales.**

### Correo Electrónico de Investigación

**ProtonMail (recomendado):**
- 🔗 [ProtonMail](https://proton.me/es-es/mail)
- No requiere número de teléfono para registrarse
- Cifrado extremo a extremo
- Sede en Suiza (jurisdicción favorable a la privacidad)

**Correos desechables (para verificaciones puntuales):**
- [Guerrilla Mail](https://www.guerrillamail.com/es/) — Temporal, sin registro
- [Mail.com](https://www.mail.com/mail/) — Gratuito

### Número de teléfono de investigación

- [Hushed](https://hushed.com) — Números virtuales temporales
- Tarjetas SIM prepago (sin vinculación a identidad personal)

---

## Firma Digital y Verificación

### User Agent

El User Agent es la cadena que tu navegador envía a los servidores web identificando tu navegador y sistema operativo. Para anonimizarte puedes cambiarla:
- Extension "User-Agent Switcher" para Firefox/Chrome

### IP Pública vs Privada

```
IP Privada: La de tu red local (192.168.x.x, 10.x.x.x) — solo visible en tu red
IP Pública: La visible en internet — asignada por tu ISP

Para ver tu IP pública:
https://ifconfig.me
https://whatismyip.com
```

---

## Buenas Prácticas Operacionales

### Reglas de oro del investigador OSINT

1. **Documenta todo** — Capturas de pantalla con fecha y hora, URLs visitadas
2. **Separa identidades** — Nunca mezcles cuentas personales con las de investigación
3. **Verifica la información** — Nunca te quedes con una sola fuente
4. **Preserva la cadena de custodia** — Si los hallazgos pueden tener valor judicial
5. **No alertes al objetivo** — Cuidado con seguir a alguien en redes sociales desde tu cuenta real
6. **Respeta la legalidad** — OSINT solo con información pública; cualquier intrusión en sistemas privados es ilegal

### Lista de verificación antes de investigar

```
□ ¿Tengo la VM iniciada?
□ ¿Estoy usando el navegador de investigación?
□ ¿Tengo activada la VPN o Tor?
□ ¿He creado una carpeta para documentar la investigación?
□ ¿He definido mis Necesidades de Inteligencia?
□ ¿Tengo claro el marco legal bajo el que actúo?
```

---

## 📌 Resumen del Módulo

- Usa siempre una **máquina virtual** para las investigaciones
- Kali Linux es el SO más completo para OSINT
- Aprende los comandos básicos de Linux (son simples)
- Usa **Firefox con extensiones OSINT** como navegador de trabajo
- **VPN + Tor** para proteger tu identidad durante la investigación
- Nunca uses cuentas personales en investigaciones
- **Documenta todo** desde el primer momento

---

## 🏋️ Ejercicio Práctico

1. Instala VirtualBox o VMware en tu equipo
2. Descarga e importa la imagen de Kali Linux
3. Actualiza el sistema: `sudo apt update && sudo apt upgrade -y`
4. Instala Firefox con las extensiones FoxyProxy y SingleFile
5. Comprueba tu IP pública visitando https://ifconfig.me
6. Instala Tor Browser y verifica que usas Tor correctamente en https://check.torproject.org

---

[← Módulo 00](00-introduccion-osint.md) | [Siguiente: Módulo 02 — Búsqueda Avanzada y Dorks →](02-busqueda-avanzada-dorks.md)
