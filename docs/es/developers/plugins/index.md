# Plugins

Un plugin añade algo a TypeType sin cambiar su código. Hay dos tipos.

| Tipo | Se ejecuta en | Ejemplo | Lo instala |
| --- | --- | --- | --- |
| Plugin de servidor | El servidor, en un sandbox WebAssembly | [PeerTube](https://github.com/TypeType-Video/TypeType-Plugin-PeerTube) | El administrador de la instancia, desde la consola |
| Integración cliente | Otra aplicación | [Complemento de Kodi](https://github.com/TypeType-Video/TypeType-Kodi) | Cada espectador, en esa aplicación |

Un plugin de servidor añade un **servicio**: su búsqueda, vídeos, canales, comentarios y tendencias aparecen a la vez en
las apps web, de TV, de Android y de Kodi, sin actualizar ninguna app. Un plugin de servidor también puede estar **vinculado a cuentas**: cada persona lo activa
para sí misma, y actúa por ella en otro sitio con lo que reproduce
([Plugins vinculados a una cuenta](/es/developers/plugins/account-plugins)). Una integración cliente es una app propia que
habla con la API de TypeType, como las apps oficiales.

## Empezar con su agente de IA {#ai-agent}

En el catálogo de plugins de su instancia, elija su agente para obtener un comando que crea un proyecto de plugin a
partir de la plantilla, con las instrucciones que lee su agente. También puede ejecutarlo usted mismo:

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType-Plugin-Template/main/install.sh | sh -s -- claude
```

Sustituya `claude` por `codex`, `opencode`, `gemini`, `cursor` o `copilot` para otro agente.

## Oficiales y de la comunidad {#tiers}

El índice [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) lista ambos:

- Los plugins **oficiales** se mantienen en repositorios de TypeType-Video. La fuente oficial está activada por defecto.
- Los plugins **de la comunidad** vienen de otros autores. Su fuente está desactivada hasta que un administrador la
  activa y acepta una advertencia. Cada uno debe ser público, tener una licencia libre y compilarse en su propia CI con
  una atestación de compilación que une el `.wasm` a su commit de origen; nadie revisa su código.

## Modelo de seguridad {#security}

Un plugin de servidor no puede dañar al servidor ni a sus usuarios, aunque su autor quiera:

- **Sandbox.** Se ejecuta en WebAssembly ([Extism](https://extism.org/)). WASI está disponible para los lenguajes que lo
  necesitan, sin carpetas ni sockets: sin sistema de archivos y sin red propia. Cada llamada tiene un límite de tiempo,
  un límite de memoria y un presupuesto de peticiones.
- **Red.** Su única salida es `tt_http_fetch` del host, limitada a los hosts que declara su manifiesto y que aprobó el
  administrador. Un plugin vinculado a cuentas también puede mantener un WebSocket abierto con los
  hosts que declara para ello. Las direcciones privadas y locales se rechazan, también tras redirecciones, salvo la
  dirección de un servicio que el administrador escribió y aprobó para ese plugin. El dispositivo del espectador nunca
  contacta con el sitio: imágenes y vídeo pasan por enlaces firmados de la instancia.
- **Datos.** Nunca ve cuentas, historial, cookies ni tokens. Recibe la petición (una búsqueda, un enlace, una página) y
  los ajustes que le dio el administrador, y guarda valores pequeños en su propio almacén. Un plugin vinculado a cuentas
  recibe además, por cada persona que lo activó, lo que ella aceptó (lo que reproduce, y su historial si lo pide) y los
  campos que rellenó, bajo un identificador opaco.
- **Aprobación.** Instalar, actualizar o cambiar los ajustes vuelve a pedir permiso al administrador cada vez que crece
  la lista de hosts o de permisos.
- **Fallos.** Un plugin que falla sin parar se pausa y luego se pone en cuarentena; una actualización que falla en la
  mayoría de sus llamadas vuelve sola a la versión anterior. Sus errores nombran al plugin, nunca a TypeType.

## En esta sección {#pages}

1. [Escribir un plugin de servidor](/es/developers/plugins/server-plugin): PeerTube de principio a fin.
2. [Plugins vinculados a una cuenta](/es/developers/plugins/account-plugins): actuar por cada persona que lo activa.
3. [Escribir una integración cliente](/es/developers/plugins/client-integration): el complemento de Kodi.
4. [Referencia del protocolo](/es/developers/plugins/protocol), generada a partir del código del servidor.
5. [Errores](/es/developers/plugins/errors): los códigos y lo que ve cada persona.
6. [Pruebas](/es/developers/plugins/testing) con la herramienta `typetype-plugin`.
7. [Publicación](/es/developers/plugins/publishing): versión, atestación e índice.
8. [Con un agente de IA](/es/developers/plugins/ai-agents): la plantilla y su skill.

Administradores: [Plugins](/es/self-hosting/plugins) explica cómo instalarlos y mantenerlos.
