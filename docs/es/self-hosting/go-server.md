# Servidor Go (beta)

TypeType Server funciona en Go: [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server).
Las instalaciones nuevas lo usan de forma predeterminada; está en beta. Responde a la misma API con la misma base de
datos, los mismos ajustes y los mismos secretos que el servidor Kotlin, así que la aplicación web y las
aplicaciones de Android y TV funcionan con él sin cambios. Las instalaciones hechas antes de que fuera el
predeterminado conservan el servidor Kotlin hasta que usted cambie.

## Antes de empezar {#requirements}

| Recurso | Cantidad |
| --- | --- |
| Memoria | Unos 200 MB |
| Disco | Unos 30 MB para la imagen |

Qué cambia en su stack: el contenedor `typetype-server` usa la imagen Go. En su primer arranque añade
una tabla, `go_schema_state`, a la base de datos y deja todo lo demás como está.

Haga primero una copia de la base de datos ([Copias de seguridad](./maintenance#database)) si la instancia está en uso.

## Pasar una instalación anterior al servidor Go {#install}

Si su instancia todavía usa el servidor Kotlin, le recomiendo empezar la migración ahora: el servidor
Go es más rápido, y sus comentarios ayudan a terminarlo.

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

El instalador conserva esta elección en las actualizaciones siguientes. El servidor Go sigue `--version`
y `--rc` como las demás imágenes. Sus imágenes llevan la versión de TypeType desde 1.21.0, así que un stack
fijado en una versión anterior conserva el servidor Kotlin. Con `--beta`, sigue sus imágenes beta.

## Usar el servidor Kotlin {#switch-back}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server kotlin
```

Sirve tanto para una instalación nueva como para una existente, y el instalador conserva la elección en
las actualizaciones siguientes. Lo que el servidor Go escribió sigue siendo legible por el servidor Kotlin.

## A mano {#install-by-hand}

Añada `docker-compose.go.yml` a los archivos de Compose que ya usa:

```sh
docker compose -f docker-compose.yml -f docker-compose.go.yml --env-file .env up -d typetype-server
```

## Conviene saber {#differences}

- Los registros del servidor van a la salida del contenedor (`docker compose logs typetype-server`), no a archivos.
