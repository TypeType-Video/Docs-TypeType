# Seguridad y privacidad

Lo que guarda cada componente y lo que envía fuera. Un cambio que añade un nuevo tipo de dato guardado o una nueva
petición saliente debe actualizar esta página. [Límites de seguridad](/es/self-hosting/security) cubre lo mismo para
los admins: qué puertos exponer y qué secretos guardar.

## Servidor {#server}

El servidor es el único componente con datos personales. Los guarda en PostgreSQL:

| Datos | Notas |
| --- | --- |
| Cuentas | Nombre, correo si se dio, hash Argon2id de la contraseña, avatar, ajustes |
| Sesiones de inicio | El SHA-256 de cada token de refresco, nunca el token; los tokens de acceso se firman con `JWT_SECRET` |
| Biblioteca | Suscripciones y grupos, historial, progreso, listas, favoritos, ver más tarde, historial de búsqueda |
| Filtros | Canales, vídeos y palabras clave bloqueados, listas de permitidos, ajustes de familia y de enfoque |
| Notificaciones | Estado de lectura, dispositivos push (su dirección y sus claves), lo que ya se envió |
| Recomendaciones | Opiniones y ajustes, cuando la persona las usa |
| Servicios vinculados | Sesiones de YouTube, Bilibili y Twitch, cifradas con AES-GCM |
| Plugins | Plugins instalados y, para los plugins vinculados a una cuenta, los ajustes y secretos de cada persona, cifrados con `PLUGIN_SECRET_ENCRYPTION_KEY` |
| Informes de errores | Lo que escribió la persona y el contexto que adjuntó la app |

Parte del estado nunca llega a la base: las sesiones SABR y las cachés viven en Dragonfly y caducan, y las sesiones de
reproducción detrás de la presencia (`/sessions/playback/*`) se quedan en memoria.

El servidor no escribe ningún registro de accesos. Un error registra su id de petición y su ruta, no a la persona ni
su dirección.

### Lo que envía {#server-outgoing}

- A YouTube, Bilibili y NicoNico: las peticiones necesarias para extraer y reproducir lo que pidió una persona, desde
  la dirección del servidor, nunca la del espectador. Los medios pasan por las rutas `/media/` y SABR del servidor.
- A Token, Live, el Downloader y el Recommender: lo que cada uno necesita para una tarea, en la red interna. El
  Recommender recibe el historial que necesita para una portada y lo guarda unos minutos.
- A los servicios de push: una notificación cifrada (RFC 8291) por cada dispositivo que registró una persona.
- Desde los plugins: solo las peticiones que declara el manifiesto de un plugin, a hosts aprobados por el admin, nunca
  a direcciones privadas. Un plugin vinculado a una cuenta solo recibe lo que reproduce la persona después de que lo
  active, y sus datos se borran cuando lo desactiva. Véase
  [Plugins vinculados a una cuenta](/es/developers/plugins/account-plugins).

## Token, Live y Downloader {#services}

- **Token** genera los PO tokens, decodifica el reproductor de YouTube y prepara las sesiones SABR. Recibe del
  servidor ids de vídeo, no quién los pidió.
- **Live** habla con Twitch por el servidor. La cuenta de Twitch que vincula una persona la guarda, cifrada, el
  servidor, que solo pasa su token a Live con las peticiones hechas para esa cuenta.
- **Downloader** guarda sus tareas y los archivos terminados hasta que se borran o su limpieza los elimina. Solo
  descarga los streams que le da el servidor.

## Clientes {#clients}

La aplicación web, las apps de Android, TV, iOS y tvOS, y el complemento de Kodi solo hablan con el servidor. Guardan
la dirección del servidor, los tokens de sesión, los ajustes locales de la persona y cachés de lo que mostraron.
Ninguna incluye analítica ni un informador de fallos. Un informe de error solo sale cuando la persona lo envía, y va a
su propia instancia.

## Reglas para el código {#rules}

- Nunca registrar tokens, cookies, contraseñas, secretos, correos ni direcciones IP.
- Un secreto se lee de `NOMBRE` o de un archivo indicado por `NOMBRE_FILE`, nunca de una opción de línea de comandos.
- Una petición saliente nueva pasa por el servidor, desde su dirección. Los clientes nunca llaman a un sitio de
  terceros.
- Un campo guardado nuevo se borra con la cuenta, y aparece en la exportación de la cuenta cuando pertenece a la
  persona.
