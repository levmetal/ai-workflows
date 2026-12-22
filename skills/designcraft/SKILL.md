---
name: designcraft
description: Maquetar documentos con DesignCraft (clon open-source de InDesign) vía MCP `designcraft` o `designcraft-cli`. Usar cuando se pida crear o editar carteles, folletos, revistas, flyers, páginas o PDFs maquetados, o se mencione DesignCraft, .designcraft o scripts .dcs.
---

# DesignCraft para agentes

Verificado con DesignCraft 0.7.1 (pre-alpha). En otra versión, confirma los comandos con `describe`.

## Requisitos y detección
- Usa las herramientas MCP `designcraft` si están en la sesión.
- Si no, busca `designcraft-cli` en el PATH o en la carpeta estándar de aplicaciones del sistema. En los ejemplos, `$cli` es su ruta.
- Si no está instalado, dilo y ofrece otra vía (HTML o SVG). Instalación: `mcps/instalar-apps-craft.md` del repositorio ai-workflows.
- Plantilla probada: `template-cartel.dcs`, junto a este archivo.

## Qué vía usar
- **MCP** (por defecto): herramientas `execute`, `batch`, `inspect_document`, `get_story`, `set_story_text`, `new_document`, `open_document`, `save_document`, `place_image`, `render_page` (devuelve PNG para mirarlo), `export_png`, `list_commands`. Si no aparecen en la sesión → usar CLI.
- **CLI `script`**: para algo repetible o si el MCP no está cargado.
  `& $cli script x.dcs --save x.designcraft --export x.pdf --export x.png`
- **Modo conectado** (ver la ventana): solo si el usuario lo pide. `designcraft.exe --control 7979` + `mcp --connect 7979`. El puerto no tiene autenticación: avisar y cerrar al terminar.

## Reglas (todas verificadas en uso)
1. Antes de usar un comando nuevo: `& $cli describe <id>` o `& $cli commands <palabra>`. Los parámetros desconocidos **se ignoran sin error**.
2. `type.char` / `type.para` llevan `{"attrs": {...}}`. `{"size": 28}` sin `attrs` no hace nada (el ejemplo de docs/mcp.md está mal).
3. Offsets de texto = **bytes UTF-8**: á é í ó ú ñ ¿ ¡ · = 2, — € = 3. `\n` = 1 byte y separa párrafos. Para todo el texto: `"focus": 100000`.
4. Referencias en scripts: `"$N.campo"`, N desde **0**, los comentarios y las líneas vacías no cuentan. `$last` = paso anterior.
5. Archivo `.dcs`: UTF-8 **sin BOM** (el BOM rompe el paso 0; PowerShell lo añade con `|` y `Out-File`). Escribirlo con la herramienta Write o con `[IO.File]::WriteAllText($p, $t, (New-Object Text.UTF8Encoding $false))` y pasar el archivo, no stdin.
6. Nada de comentarios `#` al final de una línea de comando (`trailing characters`); comentarios solo en líneas propias.
7. Coordenadas en puntos (1/72"), y hacia abajo, `rect: [x0,y0,x1,y1]` en espacio de spread. A4 595×842, Letter 612×792. Páginas desde 0.
8. Muestras por nombre: propias (`"Tinta"`) o de sistema (`[Paper]`, `[Black]`). Crearlas antes de usarlas.
9. La partición silábica es en inglés: en español conviene `type.para {"attrs": {"hyphenate": false}}`.
10. En modo conectado, una petición fallida puede haberse aplicado: `inspect_document` antes de reintentar.

## Comandos verificados
| Comando | Parámetros | Devuelve |
|---|---|---|
| `file.new` | `{preset?: "A4"\|"Letter", width?, height?, pages?, facingPages?, columns?, gutter?, margins?, bleed?, title?}` | `{index}` |
| `swatch.create` | `{name?, color: "#rrggbb" \| {c,m,y,k} \| [r,g,b], spot?}` | `{name}` |
| `frame.create` | `{spread?, rect, shape?: rectangle\|ellipse\|polygon, content?: graphic\|text, text?, vertical?}` | `{id, story?}` |
| `object.fill` | `{swatch, tint?: 0..1, ids?}` | — |
| `object.stroke` | `{swatch?, tint?, weight?, align?, cap?, join?, end?, ids?}` | — |
| `text.select` | `{story, anchor, focus}` (bytes) | — |
| `type.char` | `{attrs: {fontFamily?, fontStyle?, size?, leading?, tracking?, fill?, capitalization?, underline?…}}` | — |
| `type.para` | `{attrs: {align?, leftIndent?, firstLineIndent?, spaceBefore?, spaceAfter?, dropCapLines?, hyphenate?…}}` | — |
| `script.run` | `{text}` (todo el script como un solo paso de deshacer) | `{results, steps}` |

## Flujo
1. Crear el documento (`new_document` o `file.new`) y luego `inspect_document`.
2. Crear las muestras → fondos (`frame.create` graphic + `object.fill`) → marcos de texto (guardar `story`).
3. Dar formato: `text.select` → `type.char` / `type.para`.
4. **Renderizar y mirar la imagen** (`render_page` o exportar un PNG y leerlo). Revisar desbordes (`overset` en `get_story`), solapes y contraste. Corregir.
5. Entregar el `.designcraft` + PDF/PNG en una carpeta del proyecto, nunca en rutas arbitrarias.

Para diseños con muchos pasos, generar el `.dcs` con un script que cuente los `$N` y calcule los bytes de cada tramo de color. Ese `.ps1` sí debe guardarse **con** BOM, porque PowerShell 5.1 lee como ANSI los archivos sin BOM y rompe los acentos. Si el texto se corta por desborde, agrandar el marco o bajar el tamaño o el interlineado.

Si un paso falla en un script, mirar `failedIndex` / `error`; `--keep-going` registra el error y sigue.
