# AGENTS.md

## Proyecto

- ID: `one-monokai-theme`
- Nombre visible: `One Monokai`
- Repositorio: <https://github.com/walkeralfaro/zed-one-monokai>
- Licencia: MIT, con aviso de copyright del tema original.

## Estructura

- `extension.toml`: manifiesto de la extensión.
- `themes/one-monokai.json`: tema y fuente de verdad. Debe estar en `themes/` (plural).
- `assets/preview.svg`: preview provisional.
- `README.md`, `LICENSE`, `.gitignore`.

## Estado actual

- Carpeta `themes/` (Zed solo descubre temas en `themes/`).
- `extension.toml` con autores en formato `Nombre <email>` e ID `one-monokai-theme`.
- `README.md` corregido: clonado, instalación, desarrollo local, créditos y licencia.
- `LICENSE` con copyright de Joshua Azemoh (2018) y Walker Alfaro Trelles (2026).
- `.gitignore` con entradas de macOS, Windows, editores y logs.
- Tema: autor actualizado y colores `created.background` y `error` unificados.
- Tema: eliminadas claves no soportadas (`vim.mode.text`, `error.foreground`, `terminal.cursor`).
- Tema: añadidas claves de UI (`editor.highlighted_line.background`, `scrollbar.thumb.border`, `scrollbar.track.border`, `minimap.thumb.border`).
- Tema: añadidos tokens de sintaxis (`comment.hint/info/note/warn`, `float`, `function.decorator`, `keyword.conditional.ternary`, `string.regexp`, `type.super`, `variant`).

## Reglas para agentes

- No hacer commits salvo que se pida explícitamente.
- No ejecutar validación con Python; el propietario se encarga de eso.
- Mantener `extension.toml` y el nombre del tema sincronizados.
- No mover el tema fuera de `themes/`.
- No añadir lenguajes, servidores LSP ni código Rust: la extensión solo provee temas.
- Si se cambia el ID, actualizar la documentación y revisar los requisitos de publicación.
- Probar con `zed: install dev extension` sobre la raíz y `zed: reload extensions` tras editar.
- Al publicar, subir `version` en `extension.toml`.
