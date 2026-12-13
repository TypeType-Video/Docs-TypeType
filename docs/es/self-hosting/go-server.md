# Servidor Go

TypeType Server está escrito en Go: [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server).
Todas las instalaciones nuevas lo usan.

Sustituye al servidor Kotlin, que está [archivado](https://github.com/TypeType-Video/TypeType-Server-Kotlin): la 1.22.0 es
la última versión Kotlin y ya no recibe actualizaciones, tampoco de seguridad. El servidor Go responde a la misma API con
la misma base de datos, los mismos ajustes y los mismos secretos, así que la aplicación web y las aplicaciones de Android
y TV funcionan con él sin cambios.

## Antes de empezar {#requirements}

| Recurso | Cantidad |
| --- | --- |
| Memoria | Unos 200 MB |
| Disco | De 30 a 45 MB para la imagen |

## ¿Todavía usa el servidor Kotlin? {#install}

Cambie ahora: [Migrar al servidor Go](./migrate-to-go) explica cada caso paso a paso, con el instalador, con los archivos
Compose oficiales o con su propio archivo.

## Conviene saber {#differences}

- Los registros del servidor van a la salida del contenedor (`docker compose logs typetype-server`), no a archivos.
- La imagen contiene un solo programa y ningún shell. `docker exec` con `sh`, `wget` o `curl` no funciona en ella.
- El healthcheck es `["CMD", "/ko-app/typetype-server", "health"]`. Desde fuera, use `GET /health` en el puerto 8080.
