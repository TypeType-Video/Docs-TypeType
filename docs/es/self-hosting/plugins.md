# Plugins

Los plugins añaden servicios a su instancia, como PeerTube, sin cambiar TypeType. En cuanto un plugin funciona, su
servicio aparece en el selector de fuentes de las apps web, de TV, de Android y de Kodi, para todos los usuarios. Los
plugins necesitan el [servidor Go](/es/self-hosting/go-server).

Todo está en la consola de administración, en **Plugins**. La consola todavía no está traducida al español: los botones
aparecen en inglés y se citan así aquí.

## Activar los plugins {#turn-on}

Los plugins están desactivados en una instancia nueva, y en una instancia actualizada desde una versión que no los
tenía. Mientras están desactivados, ningún plugin funciona, el servidor no descarga ningún catálogo y los servicios
de los plugins desaparecen de todas las apps. Active **Plugins on this server** para usarlos. Activarlos no instala
nada por sí solo.

Desactivarlos detiene todos los plugins a la vez y los mantiene instalados con sus ajustes. Hágalo en cuanto deje de
confiar en un plugin o en una fuente: nada vuelve a funcionar hasta que los active de nuevo, y puede eliminar un
plugin mientras están desactivados.

## Fuentes {#sources}

Una fuente es un índice de plugins. Una instancia nueva tiene dos:

| Fuente | Por defecto | Contenido |
| --- | --- | --- |
| Official | activada | Plugins mantenidos por TypeType |
| Community | desactivada | Plugins escritos por otras personas |

Mientras los plugins están activados, el catálogo lista los plugins de las fuentes activadas. Para usar otros índices,
defina `PLUGINS_OFFICIAL_INDEX_URL` o `PLUGINS_COMMUNITY_INDEX_URL` en el servidor.

## Activar los plugins de la comunidad {#community}

Activar la fuente de la comunidad pide aceptar esta advertencia:

> Community plugins are written by other people. Each build is tied to its public source, and each plugin only
> reaches the sites you approve, but TypeType does not review what they do.

Es decir: los plugins de la comunidad los escriben otras personas; cada compilación está ligada a su código público y
cada plugin solo llega a los sitios que usted aprueba, pero TypeType no revisa lo que hacen. En la práctica:

- Cada compilación listada viene de un repositorio público con licencia libre, y una atestación de compilación prueba
  desde qué commit se compiló. Puede leer ese código desde el enlace **Source code**.
- Un plugin se ejecuta en un sandbox y solo puede llegar a los hosts que usted aprueba, nunca a su red local,
  salvo una dirección que usted escribe en sus ajustes y aprueba. Nunca ve las cuentas, el historial ni los tokens de sus
  usuarios, salvo lo que un usuario acepta dar a un plugin vinculado a cuentas (vea
  [Plugins vinculados a cuentas](#accounts)).
- Nadie comprueba lo que hace con los sitios a los que llega, ni si esos sitios lo permiten. Instale solo lo que
  ejecutaría con confianza en su instancia.

## Instalar {#install}

Elija un plugin en el catálogo y pulse **Install**. Antes de que funcione, usted autoriza los sitios a los que llega:

- **Data it reads**: los hosts a los que llama para la búsqueda, los vídeos y las páginas.
- **Video and images it streams**: los hosts de donde vienen sus medios. Los dispositivos de sus usuarios nunca contactan
  con ellos; la instancia retransmite los medios.
- **Links it opens**: los enlaces a estos hosts, pegados en la búsqueda, se abren en este plugin.

Después el plugin ejecuta sus propias pruebas contra el sitio real. Si fallan, no se activa y el error dice por qué. Dos
plugins no pueden poseer los enlaces de un mismo host: el segundo se rechaza y el mensaje nombra al primero.

## Ajustes {#settings}

Algunos plugins tienen ajustes, como las instancias de PeerTube que usar. Abra **Settings** en el plugin instalado.
Cuando un cambio añade hosts, los vuelve a aprobar antes de guardarlo.

## Plugins vinculados a cuentas {#accounts}

Algunos plugins actúan por cada persona que los activa, por ejemplo para mostrar en otro sitio lo que ve. Cuando
instala uno, la aprobación muestra una línea por cada permiso que pide, con su propio interruptor, y los hosts con los
que mantiene conexiones abiertas:

| Permiso | Qué da al plugin |
| --- | --- |
| What users play | El título, el canal y la posición, en el momento |
| Watch history | Lo que ya vieron. No lee nada de un usuario que no guarda historial |
| The sound of what users play | El sonido de los vídeos de YouTube, unos segundos antes, que puede silenciar por partes. TypeType nunca lo guarda y solo lo envía a una dirección que usted aprueba |
| Addresses on your network | Un servicio que usted ejecuta, como `http://192.168.1.20:8000`, escrito completo |

Rechace uno y el plugin funciona sin él. Para cambiar de opinión después, abra **Permissions** en el plugin instalado:
un interruptor apagado se aplica al instante. Ahí también se ve cuántos usuarios activaron el plugin y cuántas veces
usó cada permiso, nunca quién ni qué.

Una dirección de su red viene de un ajuste que usted rellena. El propio servidor, los servicios que usa TypeType y las
direcciones públicas se rechazan aunque los apruebe.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/es/06-account-plugins.svg-->
</div>

Instalarlo no lo activa para nadie. Cada usuario lo activa en **Settings > Plugins**, tras un aviso que indica lo que
recibe y los sitios a los que puede llegar. Desde entonces recibe lo que ese usuario aceptó, en todos sus
dispositivos. Si una actualización pide más, se le pregunta primero a usted y luego a cada usuario; hasta que dice que
sí, el plugin no recibe nada nuevo sobre él. Desactivarlo, quitar el plugin o borrar la cuenta elimina todo lo que el
usuario le dio.

Los campos secretos, como un token, se guardan cifrados con `PLUGIN_SECRET_ENCRYPTION_KEY`. Los scripts del stack
crean esta clave al instalar la instancia. Si ejecuta el servidor de otra forma, asígnele al menos 32 caracteres
aleatorios, o indique un archivo que la contenga con `PLUGIN_SECRET_ENCRYPTION_KEY_FILE`. Sin ella, los usuarios
pueden activar plugins pero no guardar secretos. Conserve la clave: si cambia, los secretos guardados ya no se pueden
leer y los usuarios tienen que escribirlos de nuevo.

## Actualizaciones y vuelta atrás {#updates}

Cuando una fuente lista una versión más reciente, el plugin muestra **Update to** esa versión. Las actualizaciones nunca
se instalan solas, y una actualización que necesita hosts o permisos nuevos se lo pregunta antes.

La versión anterior se conserva. **Go back to** la vuelve a poner en servicio. El servidor también lo hace solo cuando,
en los 30 minutos siguientes a una actualización, al menos la mitad de 10 llamadas o más fallan por culpa del plugin.

## Salud y cuarentena {#health}

Cada plugin muestra sus llamadas, errores, tiempo de respuesta y su último error con un identificador de petición que
encontrará en el registro del servidor.

| Estado | Significado |
| --- | --- |
| Running | Normal |
| Paused after failures | Cinco fallos seguidos por culpa del plugin; se reintenta tras un minuto, y luego tras pausas más largas de hasta quince minutos |
| Quarantined | Pausado cinco veces en una hora. Sigue apagado hasta que usted lo vuelva a activar |
| Disabled | Usted lo apagó |

Un vídeo que no existe o un sitio caído no cuentan contra un plugin; solo cuentan sus propias caídas, tiempos agotados
y respuestas no válidas. Los usuarios ven un mensaje que nombra al plugin o a su sitio, nunca a TypeType.

## Quitar {#remove}

**Remove** elimina el plugin. Su servicio desaparece de todas las apps. Reinstalarlo más tarde le da el mismo número de
servicio, así que el historial y los enlaces guardados siguen funcionando.

## Red {#network}

Los plugins llegan a los sitios desde la dirección del servidor. Para enviarlos por un proxy o una VPN, defina
`PLUGINS_OUTBOUND_PROXY_URL`. `PLUGINS_CACHE_DIR` guarda los plugins compilados entre reinicios para que el servidor
arranque más rápido; por defecto está en el directorio temporal del sistema.

Para escribir su propio plugin, consulte [Plugins para desarrolladores](/es/developers/plugins/).
