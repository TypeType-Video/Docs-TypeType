# Con un agente de IA

La plantilla de plugin está hecha para que un agente de programación pueda convertirla, con usted, en un plugin que
funcione. Lleva las reglas, el protocolo y las comprobaciones en una sola guía, `AGENTS.md`: las reglas que nunca son
opcionales, la organización del repositorio, el manifiesto, cada función y sus tipos, los códigos de error, cómo llamar
al sitio a través del host, las comprobaciones que ejecutar y cómo publicar. Los demás archivos solo indican esa guía a
cada agente:

| Archivo | Lo lee |
| --- | --- |
| `AGENTS.md` | Codex, OpenCode, Cursor, GitHub Copilot y los demás agentes que siguen la convención `AGENTS.md` |
| `CLAUDE.md` | Claude Code, que carga `AGENTS.md` desde él |
| `.claude/skills/typetype-plugin/SKILL.md` | Claude Code, como skill `typetype-plugin` |
| `.gemini/settings.json` | Gemini CLI, al que le indica que lea `AGENTS.md` |

## Cómo trabajar con él {#workflow}

1. Ejecute el [comando del catálogo de plugins](./index.md#ai-agent), o cree su repositorio a partir de
   [TypeType-Plugin-Template](https://github.com/TypeType-Video/TypeType-Plugin-Template), y abra la carpeta con su agente.
2. Dígale qué sitio debe admitir y qué quiere: búsqueda, vídeos, canales, comentarios, tendencias. Indíquele la
   documentación pública de la API del sitio si existe.
3. Deje que cambie `src/` y el manifiesto, y pídale que ejecute cada comprobación de la guía. Debe ejecutar
   `typetype-plugin test` y un `typetype-plugin run` de cada función contra el sitio real antes de dar el trabajo por
   terminado.
4. Lea usted el resultado: los hosts del manifiesto y lo que muestra `typetype-plugin validate`. El administrador
   aprueba exactamente esa lista.

## Lo que sigue siendo su trabajo {#your-job}

- **El permiso.** Escriba un plugin solo para un sitio cuyas condiciones se lo permitan, y nunca uno que eluda un muro
  de pago o una regla de cuenta. El índice los rechaza.
- **Los hosts.** Pida los menos hosts posibles para el servicio. Un agente puede ampliar la lista para que desaparezca
  un error; no lo acepte.
- **Los secretos.** Un plugin no tiene secretos propios. Las claves de API son ajustes que introduce el administrador,
  nunca un valor en el código.
- **La revisión.** Usted publica el plugin con su nombre. Lea el código antes de etiquetar una versión.

El protocolo con el que trabaja el agente es el que comprueba el servidor: ante la duda, puede imprimir la referencia
con `typetype-plugin protocol`.
