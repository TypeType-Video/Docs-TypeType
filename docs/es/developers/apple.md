# Apps de iOS y tvOS

[TypeType-IOS](https://github.com/TypeType-Video/TypeType-IOS) funciona en iPhone y iPad, y
[TypeType-tvOS](https://github.com/TypeType-Video/TypeType-tvOS) en Apple TV, ambas desde la versión 17. Están
escritas en Swift, con licencia MPL-2.0, no usan ninguna WebView y solo hablan con un servidor TypeType.

## Organización del código {#layout}

| Ruta | Contenido |
| --- | --- |
| `TypeTypeIOS/App` | Punto de entrada y navegación |
| `TypeTypeIOS/Core` | Red, cuentas, almacenamiento, modelos, traducciones, seguridad |
| `TypeTypeIOS/DesignSystem` | Componentes de interfaz compartidos |
| `TypeTypeIOS/Features` | Una carpeta por familia de pantallas |
| `TypeTypePlayerKit` | El motor de reproducción, compartido por las dos apps |
| `TypeTypeTV` | La app de Apple TV (solo en el repositorio de tvOS) |
| `project.yml` | La descripción del proyecto para XcodeGen |

El repositorio de tvOS lleva la misma carpeta `TypeTypeIOS`: la app de Apple TV comparte la red, las cuentas y el
núcleo de reproducción con la app de iOS, y añade sus propias pantallas pensadas para el Siri Remote.

## Reproducción {#playback}

`TypeTypePlayerKit` no usa AVPlayer para YouTube. Lee los segmentos MP4 fragmentados de una sesión SABR desde el
servidor (`MP4`), los convierte en sample buffers (`Media`) y los muestra él mismo (`Player`), con una política de
búfer limitada (`BufferPolicy.swift`). Las apps informan al servidor del progreso, el historial y las sesiones de
reproducción como los demás clientes.

## Compilar y probar {#build}

Necesita Xcode y [XcodeGen](https://github.com/yonaskolb/XcodeGen).

```sh
xcodegen generate
open TypeTypeIOS.xcodeproj
xcodebuild -project TypeTypeIOS.xcodeproj -scheme TypeTypeIOSUnit \
  -destination "platform=iOS Simulator,name=iPhone 17" test
```

En el repositorio de tvOS, elija el esquema `TypeTypeTV` y un simulador de Apple TV.

## Publicación {#publication}

GitHub Actions ejecuta las pruebas unitarias y una compilación sin firmar en cada push y pull request. En el
repositorio de iOS, un tag de versión construye la IPA sin firmar y su SHA-256 y los adjunta a la release; la firma
quien la instala por su cuenta.
