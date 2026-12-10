L.M.P BOT

WhatsApp Sticker Bot · Termux · Windows · Linux

"Español" (README.md) | "English" (README.en.md)

Bot de WhatsApp desarrollado en Node.js que permite crear, modificar y convertir stickers a partir de imágenes, videos, audios y enlaces compatibles.

Diseñado para funcionar en Android mediante Termux, Windows y Linux.

---

Contenido

- "Características" (#características)
- "Seguridad y privacidad" (#seguridad-y-privacidad)
- "Comandos" (#comandos)
- "Comandos del propietario" (#comandos-del-propietario)
- "Stickers desde enlaces" (#stickers-desde-enlaces)
- "Límites y rendimiento" (#límites-y-rendimiento)
- "Instalación en Android" (#instalación-en-android-termux)
- "Instalación en Windows" (#instalación-en-windows)
- "Instalación en Linux" (#instalación-en-linux)
- "Configuración del propietario" (#configuración-del-propietario)
- "Solución de problemas" (#solución-de-problemas)
- "Cerrar sesión de WhatsApp" (#cerrar-sesión-de-whatsapp)
- "Desinstalación" (#desinstalación)

---

Características

- Conversión de imágenes y videos a stickers.
- Creación de stickers animados con sonido.
- Descarga de contenido multimedia desde enlaces compatibles.
- Conversión de stickers a imágenes y videos.
- Extracción de audio MP3.
- Recorte de videos en formato cuadrado.
- Personalización del nombre del paquete y del autor de los stickers.
- Sistema de comandos exclusivos para el propietario.
- Configuración del funcionamiento en grupos y chats privados.
- Control de uso para reducir el envío excesivo de solicitudes.
- Procesamiento simultáneo de hasta 3 videos.
- Actualización del bot mediante GitHub con autorización del usuario.

Seguridad y privacidad

L.M.P BOT utiliza una conexión de WhatsApp mediante un dispositivo vinculado, similar a WhatsApp Web.

Funcionamiento

- El bot responde a los comandos compatibles.
- No publica estados ni envía mensajes espontáneos.
- Los comandos de propietario están restringidos a los números autorizados.
- Los archivos temporales utilizados durante las conversiones se eliminan.
- La sesión de WhatsApp permanece almacenada localmente.

Conexiones externas

El bot utiliza los servicios necesarios para funcionar:

- WhatsApp: conexión y recepción de mensajes.
- GitHub: consulta de versiones y actualizaciones.
- npm y repositorios de paquetes: instalación de dependencias.
- yt-dlp: descarga de contenido desde determinados sitios.
- Instaloader: descarga de publicaciones públicas de Instagram.

Cuando se utiliza un enlace multimedia, el bot obtiene el contenido del servicio correspondiente para procesarlo.

Archivos importantes

Archivo o carpeta| Función
"baileys_auth_info/"| Credenciales de la sesión de WhatsApp.
"config/owners.json"| Números autorizados como propietarios.
"config/settings.json"| Configuración y preferencias del bot.
"temp/"| Archivos temporales.

Importante: nunca compartas la carpeta "baileys_auth_info". Quien tenga acceso a sus credenciales podría utilizar tu sesión de WhatsApp.

WhatsApp puede restringir cuentas que utilicen automatizaciones no oficiales. Se recomienda utilizar un número secundario si no quieres arriesgar tu número principal.

---

Comandos

Los comandos se escriben en el chat de WhatsApp junto con el archivo correspondiente o respondiendo al mensaje que contiene el contenido multimedia.

Comando| Descripción
"#menu"| Muestra el menú de comandos.
"#s"| Convierte una imagen o video en sticker.
"#s "texto""| Crea un sticker con texto.
"#s <link>"| Crea un sticker desde un enlace compatible.
"#s <link> completo"| Crea un sticker utilizando el video completo, sin recortarlo.
"#s+a"| Crea un sticker de video con sonido.
"#s+a <link>"| Crea un sticker con sonido desde un enlace.
"#toimg"| Convierte un sticker en imagen.
"#tomp4"| Convierte un sticker animado en video.
"#cmp3"| Extrae el audio de un video en formato MP3.
"#recortar" / "#r"| Recorta un video a formato cuadrado 1:1.
"#s-audio"| Agrega o cambia el sonido de un sticker.
"#sr"| Utiliza un sticker como reacción a un mensaje.
"#s-name "paquete" "autor""| Cambia el nombre del paquete y el autor de un sticker.
"#s-name "paquete""| Cambia el nombre del paquete y deja el autor vacío.

---

Comandos del propietario

Estos comandos son exclusivos de los números registrados en "config/owners.json".

El propietario puede utilizarlos incluso cuando el bot está desactivado para los demás usuarios.

Comando| Descripción
"#menu-owner"| Muestra los comandos del propietario.
"#grupos on/off"| Activa o desactiva el funcionamiento en grupos.
"#privado on/off"| Activa o desactiva el funcionamiento en chats privados.
"#limite on/off"| Activa o desactiva los límites adicionales de uso.
"#s-links on/off"| Permite o bloquea stickers desde enlaces.
"#listagrupos"| Muestra los grupos donde está el bot.
"#permitir <número>"| Autoriza un grupo.
"#quitar <número>"| Retira la autorización de un grupo.
"#paquete "nombre" "autor""| Cambia el paquete y el autor de los stickers.
"#paquete "nombre" +n"| Utiliza el nombre del usuario como autor.
"#paquete "nombre""| Establece un paquete sin autor.
"#paquete reset"| Restaura los valores predeterminados.
"#duracion"| Consulta la duración configurada para los stickers de video.
"#duracion <segundos>"| Cambia la duración de los stickers del propietario, entre 5 y 30 segundos.
"#duracion todos on/off"| Permite o impide que los usuarios utilicen la duración del propietario.

Los números utilizados por "#permitir" y "#quitar" corresponden a los identificadores mostrados mediante "#listagrupos".

También puedes ejecutar estos comandos directamente dentro del grupo sin especificar su número.

Si no hay grupos autorizados, el bot funciona en todos los grupos, según la configuración general.

---

Stickers desde enlaces

El bot permite crear stickers utilizando enlaces de contenido multimedia de:

- TikTok
- Facebook
- X (Twitter)
- YouTube
- Instagram
- Pinterest

Modos disponibles

Sticker cuadrado

"#s <link>"

Descarga el video, elimina los bordes negros y lo adapta al formato cuadrado.

Video completo

"#s <link> completo"

Mantiene el video completo centrado, sin recortarlo.

Sticker con sonido

"#s+a <link>"

Crea un sticker de video que conserva el audio.

Compatibilidad

Plataforma| Contenido compatible
TikTok| Videos públicos.
Facebook| Videos compatibles.
X| Videos compatibles.
YouTube| Videos, Shorts y enlaces "youtu.be".
Instagram| Publicaciones y Reels públicos.
Pinterest| Pines de video e imagen, incluidos enlaces "pin.it".

Restricciones conocidas:

- Instagram no permite obtener historias ni contenido de cuentas privadas.
- En carruseles de Instagram se utiliza el primer elemento multimedia.
- YouTube no admite canales ni listas de reproducción.
- Pinterest no admite tableros completos.
- Los enlaces de sitios no compatibles son rechazados.
- Los videos pueden pesar hasta 50 MB y durar hasta 2 minutos, excepto que Instagram no tiene la misma comprobación de duración.

Dependencias opcionales

Para utilizar las descargas desde enlaces necesitas:

- "yt-dlp" (https://github.com/yt-dlp/yt-dlp)
- "Instaloader" (https://instaloader.github.io/)

Ambas dependencias son opcionales. Las demás funciones del bot siguen disponibles sin ellas.

En Termux, el instalador "start.sh" intenta instalarlas cuando faltan.

En Windows:

winget install yt-dlp.yt-dlp
pip install instaloader

En Linux:

pipx install "yt-dlp[default]"
pipx install instaloader

También puedes colocar los ejecutables en "bin/yt-dlp" y "bin/instaloader", o establecer las variables "YTDLP_PATH" e "INSTALOADER_PATH".

---

Límites y rendimiento

El bot incorpora controles para evitar un uso excesivo y reducir el riesgo de saturación.

Límites de uso

El límite de 10 comandos cada 10 segundos por usuario está siempre activo.

Los siguientes límites adicionales se pueden activar con "#limite on":

Control| Límite
Intervalo entre comandos| 1 segundo.
Pausa entre conversiones pesadas| 5 segundos.
Conversiones pesadas| 6 por minuto.
Stickers por usuario| 15 por hora.
Comandos por grupo| 25 cada 10 segundos.
Comandos por usuario| 10 cada 10 segundos, siempre activo.

Las conversiones pesadas incluyen "#s+a", "#tomp4", "#cmp3", "#recortar" y "#s <link>".

Los límites se calculan utilizando ventanas de tiempo que se van liberando progresivamente. Los avisos de límite se envían como máximo una vez cada 30 segundos por usuario.

El propietario no está sujeto a estos límites y sus comandos no cuentan para el límite del grupo.

Aunque se desactiven los límites adicionales, el bot conserva sus controles básicos de protección y una pausa entre mensajes y stickers enviados.

Procesamiento multimedia

- Hasta 3 conversiones de video simultáneas.
- Las conversiones adicionales esperan su turno.
- El propietario tiene prioridad en la cola.
- Las conversiones que superan los 2 minutos se cancelan.
- Si hay más de 30 trabajos esperando, se rechazan nuevas solicitudes.

La velocidad depende del dispositivo, la conexión a internet y el tamaño del archivo.

Para mejorar el rendimiento en Termux puedes modificar la cantidad de conversiones simultáneas:

FFMPEG_MAX_CONCURRENT=5 bash start.sh

Para dispositivos con menos recursos:

FFMPEG_MAX_CONCURRENT=1 bash start.sh

Se recomienda desactivar la optimización de batería para Termux.

---

Instalación en Android (Termux)

Requisitos

- Android.
- "Termux" (https://github.com/termux/termux-app/releases).
- Conexión a internet.
- Una cuenta de WhatsApp para vincular.

Puedes obtener Termux desde "F-Droid" (https://f-droid.org/packages/com.termux/), "GitHub" (https://github.com/termux/termux-app/releases) o "Google Play" (https://play.google.com/store/apps/details?id=com.termux).

Instalación

Abre Termux y ejecuta:

pkg update -y && pkg upgrade -y -o Dpkg::Options::="--force-confnew" && pkg install -y git && git clone https://github.com/lmpstudios-dev/W-B.git ~/botstickers && cd ~/botstickers && bash start.sh

La primera instalación puede tardar varios minutos mientras se descargan las dependencias.

Vinculación con WhatsApp

Al iniciar, selecciona el método de vinculación:

1. Opción "1": código de vinculación.
2. Opción "2": código QR.

Después, introduce el número personal que utilizarás como propietario.

Si seleccionaste el código de vinculación, también tendrás que introducir el número de WhatsApp que deseas vincular.

Escribe los números con su código de país y sin espacios.

Ejemplo:

+50212345678

El código de vinculación tiene una duración limitada. Si caduca, solicita uno nuevo.

Iniciar nuevamente

cd ~/botstickers && bash start.sh

No necesitas volver a vincular WhatsApp mientras conserves "baileys_auth_info".

Detener el bot

Presiona:

"CTRL + C"

Si aparece un mensaje indicando que se reiniciará, vuelve a presionar "CTRL + C" antes de que termine la cuenta regresiva.

Si Termux se cerró, pero el proceso continúa en segundo plano:

pkill -f start.sh
pkill -f "node index.js"

---

Instalación en Windows

Requisitos

- Windows.
- "Node.js" (https://nodejs.org/) versión 22 o superior.
- Git, si deseas instalar mediante el repositorio.
- FFmpeg.

Instalar FFmpeg

Abre PowerShell o CMD:

winget install Gyan.FFmpeg

Descargar el proyecto

Puedes descargar el repositorio desde GitHub mediante la opción Code → Download ZIP.

También puedes utilizar Git:

git clone https://github.com/lmpstudios-dev/W-B.git

Entra en la carpeta del proyecto y ejecuta:

iniciar.bat

La primera ejecución instalará las dependencias necesarias.

Después, sigue las instrucciones de vinculación de WhatsApp que aparecerán en pantalla.

Detener el bot

Cierra la ventana de "iniciar.bat" o utiliza "CTRL + C".

Si Windows pregunta si deseas terminar el trabajo por lotes, escribe "S" y presiona Enter.

Iniciar nuevamente

Abre "iniciar.bat".

No necesitas volver a vincular WhatsApp mientras conserves la carpeta de sesión.

---

Instalación en Linux

Requisitos

- Node.js 22 o superior.
- Git.
- FFmpeg.
- Python y pipx si deseas utilizar descargas desde enlaces.

Clona el repositorio:

git clone https://github.com/lmpstudios-dev/W-B.git

Entra en el proyecto:

cd W-B

Inicia el bot:

bash start.sh

Sigue las instrucciones que aparecen en pantalla para instalar dependencias y vincular WhatsApp.

---

Configuración del propietario

El número del propietario se solicita durante la primera vinculación y se guarda en:

config/owners.json

Cambiar el propietario en Termux

Detén el bot y ejecuta el siguiente comando, sustituyendo el número de ejemplo:

cd ~/botstickers && echo '["50212345678"]' > config/owners.json && bash start.sh

Cambiar el propietario en Windows

1. Detén el bot.
2. Abre "config/owners.json".
3. Sustituye el número anterior.
4. Guarda el archivo.
5. Inicia nuevamente "iniciar.bat".

Varios propietarios

Puedes registrar varios números:

[
  "50212345678",
  "50287654321"
]

Utiliza el código de país y escribe cada número sin espacios ni símbolos adicionales.

Paquete predeterminado

Si no utilizas "#paquete", los stickers se generan con:

- Paquete: "GoodStickers"
- Autor: nombre de quien crea el sticker.

Si modificas el paquete mediante "#paquete", los nuevos stickers utilizarán los valores configurados. Los stickers que ya fueron creados no se modifican.

---

Solución de problemas

Error: "dpkg was interrupted"

Ejecuta:

dpkg --configure -a

Después vuelve a ejecutar el comando de instalación.

Error: "Failed to fetch"

Puede que el servidor de paquetes esté temporalmente fuera de servicio.

Ejecuta:

termux-change-repo

Selecciona un servidor de North America o Europe y vuelve a intentar la instalación.

El bot deja de responder

Comprueba que el proceso siga funcionando y que WhatsApp mantenga la sesión vinculada.

Si utilizas Android:

1. Ve a Ajustes.
2. Abre Aplicaciones.
3. Selecciona Termux.
4. Entra en Batería.
5. Selecciona Sin restricciones.

También puedes mantener activo el "wakelock" desde la notificación de Termux.

Problemas de conexión o sesión

Si WhatsApp cerró la sesión o el bot no consigue conectarse, puedes eliminar las credenciales locales y volver a vincularlo.

Advertencia: esto elimina la sesión guardada.

En Termux:

rm -rf ~/botstickers/baileys_auth_info
cd ~/botstickers && bash start.sh

En Windows, detén el bot y elimina la carpeta "baileys_auth_info".

El bot aparece conectado, pero no responde

Algunas versiones anteriores al 3 de diciembre de 2026 presentaban problemas de recepción de mensajes debido a cambios en WhatsApp.

Actualiza el proyecto y reinicia el bot. Después de actualizar, puede tardar unos minutos en ponerse al día con los mensajes pendientes.

---

Actualizar el bot

El bot comprueba si existe una nueva versión al iniciarse y solicita autorización antes de descargarla.

Termux

cd ~/botstickers && git pull

Después:

bash start.sh

Windows

Si utilizas Git:

git pull

Después abre "iniciar.bat".

Si utilizas un archivo ZIP, descarga la nueva versión y conserva tus archivos personales de configuración y sesión antes de sustituir la carpeta anterior.

Importante: no compartas ni elimines accidentalmente "baileys_auth_info", "config/owners.json" o "config/settings.json" durante una actualización.

---

Cerrar sesión de WhatsApp

Para desconectar el bot:

1. Abre WhatsApp en tu teléfono.
2. En Android, pulsa los tres puntos. En iPhone, abre Configuración.
3. Entra en Dispositivos vinculados.
4. Selecciona el dispositivo del bot.
5. Pulsa Cerrar sesión.

Después de cerrar la sesión, el bot ya no podrá utilizar esa conexión.

Para volver a utilizarlo, tendrás que vincularlo nuevamente.

---

Desinstalación

Android

1. Detén el bot.
2. Cierra la sesión desde WhatsApp.
3. Ejecuta:

rm -rf ~/botstickers

Si tampoco utilizas Node.js ni FFmpeg para otros proyectos, puedes desinstalarlos:

pkg uninstall -y nodejs-lts ffmpeg

Windows

1. Detén el bot.
2. Cierra la sesión desde WhatsApp.
3. Elimina la carpeta del proyecto.
4. Opcionalmente, desinstala Node.js y FFmpeg si no los utilizas en otros proyectos.

---

L.M.P BOT — L.M.P STUDIOS

Proyecto desarrollado para facilitar la creación y gestión de stickers en WhatsApp.
