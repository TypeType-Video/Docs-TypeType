# Migrar al servidor Go

Esta página pasa una instancia que todavía usa el servidor Kotlin al [servidor Go](./go-server). El servidor Go
responde a la misma API con la misma base de datos, los mismos ajustes y los mismos secretos: cuentas, bibliotecas y
sesiones siguen como estaban, y cada app sigue funcionando sin cambios.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/es/05-migrate-to-go.svg-->
</div>

## Comprobar lo que funciona {#check}

```sh
docker compose ps --format '{{.Service}} {{.Image}}' typetype-server
```

Una imagen llamada `typetype-server-go` significa que la instancia ya usa el servidor Go y no hay nada que hacer. Una
imagen llamada `typetype-server` es el servidor Kotlin.

El servidor Go lleva la versión de TypeType desde 1.21.0. Una stack fijada a una versión anterior con
`TYPETYPE_VERSION` se actualiza primero a 1.21.0 o posterior ([Actualizar](./maintenance#updating)).

## 1. Hacer una copia {#backup}

Haga una copia de la base de datos antes del cambio, como en [Copias de seguridad](./maintenance#database). El
servidor Go solo añade una tabla, `go_schema_state`, pero una copia permite volver exactamente al estado anterior.

## 2. Cambiar {#switch}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

El instalador añade `docker-compose.go.yml` a sus archivos Compose, crea el secreto que cifra los datos de los plugins
vinculados a una cuenta y reinicia el servidor. Mantiene la elección en las actualizaciones siguientes, con
`--version`, `--rc` o `--beta`.

A mano, añada el archivo a los archivos Compose que ya usa:

```sh
docker compose -f docker-compose.yml -f docker-compose.go.yml --env-file .env up -d typetype-server
```

## 3. Comprobar {#verify}

- `docker compose ps typetype-server` muestra el servidor sano.
- La aplicación web se abre y sigue con la sesión iniciada.
- Un vídeo se reproduce, y su historial y sus suscripciones están ahí.
- La consola de administración muestra los mismos usuarios y ajustes.

## Qué cambia {#changes}

- Los registros van a la salida del contenedor: `docker compose logs typetype-server`. El servidor Kotlin escribía
  archivos.
- El servidor necesita unos 200 MB de memoria, mucho menos que el servidor Java.
- Los ajustes que solo leía el servidor Kotlin, como sus opciones de memoria de Java, ya no tienen efecto.

## Volver atrás {#go-back}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server kotlin
```

Lo que escribió el servidor Go sigue siendo legible por el servidor Kotlin. Si algo salió mal, restaure la copia del
paso 1 e [infórmelo](./reporting-issues).
