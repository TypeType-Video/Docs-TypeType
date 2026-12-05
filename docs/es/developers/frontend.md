# Aplicación web

[TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) es la aplicación web y su consola de
administración: un monorepo de Bun con una aplicación React 19 en `apps/web`, con licencia MIT.

## Organización del código {#layout}

| Ruta | Contenido |
| --- | --- |
| `apps/web/src/routes` | Páginas y sus cargadores de datos (TanStack Router) |
| `apps/web/src/components` | Interfaz compartida y la envoltura del reproductor |
| `apps/web/src/lib` | Clientes de la API, elección de flujos, mensajes de error |
| `apps/web/src/hooks` | Consultas y comportamiento de las funciones (TanStack Query) |
| `apps/web/src/settings`, `apps/web/src/stores` | Preferencias persistentes del cliente (Zustand) |
| `apps/web/messages` | Traducciones, un archivo JSON por idioma |
| `apps/web/tests` | Pruebas unitarias (`bun test`) |

## Ejecutarla contra un servidor local {#run}

```sh
bun install --frozen-lockfile
bun run dev
```

La aplicación se abre en `http://localhost:5173` y espera la API en `http://localhost:8080`. Para otro servidor, defina
`VITE_DEV_PROXY_TARGET` (adonde el proxy de desarrollo envía `/api`) y `VITE_API_URL` en `apps/web/.env`. Arranque el
[servidor](/es/developers/server#build) con `ALLOWED_ORIGINS=http://localhost:5173`.

## Traducciones {#translations}

Cada texto visible es un mensaje de `apps/web/messages/en.json`, traducido en los demás archivos de esa carpeta y
compilado por Paraglide (`bun run localize`, que también forma parte de la compilación). El código los lee como
`m.message_key()`. Un mensaje nuevo va en cada archivo de idioma; `bun run localization:report -- --markdown` lista lo
que falta.

## Comprobaciones {#checks}

Ejecútelas todas antes de hacer push; la CI ejecuta las mismas:

```sh
bun run check
bun run test
bun run knip
bun run sherif
bun run build
```

`check` compila los mensajes, comprueba que todos los idiomas los tengan y ejecuta Biome (formato y lint); `knip` busca
archivos y exportaciones sin usar, `sherif` revisa el monorepo, y `build` ejecuta `tsc -b` antes de Vite.

## Convenciones {#conventions}

- Un error del servidor se muestra por su `code`, mediante un mensaje, nunca como texto en bruto.
- El motor de reproducción de YouTube es [`@typetype/mse`](/es/developers/player), fijado a una versión exacta.
- Mantenga los componentes pequeños y separados por responsabilidad; la lógica compartida va en `lib` o `hooks`.
