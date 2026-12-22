---
name: photocraft
description: Editar imágenes en profundidad con PhotoCraft (clon open-source de Photoshop) vía MCP `photocraft` o `photocraft-cli`. Usar cuando se pida retocar, corregir color, gradar, recortar, enmascarar, aplicar filtros o capas de ajuste, procesar lotes de fotos, o abrir/guardar PSD; o se mencione PhotoCraft, .pcraft o .psd.
---

# PhotoCraft para agentes

Verificado con PhotoCraft 0.8.2. Repo: https://github.com/storytold/photocraft. Tiene 892 comandos.

## Requisitos y detección
- Usa las herramientas MCP `photocraft` si están en la sesión.
- Si no, busca `photocraft-cli` en el PATH o en la carpeta estándar de aplicaciones del sistema.
- Si no está instalado, dilo y ofrece otra vía. Instalación: `mcps/instalar-apps-craft.md` del repositorio ai-workflows.
- El servidor solo lee y escribe en las carpetas que se le autorizaron. Guarda en el proyecto actual; si lo rechaza, usa una autorizada y copia el archivo.
- Modo puente con la app abierta (solo si el usuario lo pide): `photocraft --control <puerto> --control-token-file <ruta privada>` y luego `photocraft-cli mcp --bridge 127.0.0.1:<puerto> --control-token-file <misma ruta>`. Usa un token de 256 bits. Las herramientas `ui_*` solo funcionan así.

## Herramientas MCP (verificadas con tools/list)
`command_list` (filter, enabled_only) · `command_run` (id, params, wait) · `command_batch` (steps, stop_on_error) · `doc_new` · `doc_open` · `doc_place` · `doc_save` · `doc_export` · `doc_export_layers` · `doc_inspect` · `doc_select` · `doc_close` · `session_list` · `render_preview` (index, max_side ≤ 2048, devuelve PNG) · `jobs_list` / `jobs_cancel` · bridge: `ui_inspect`, `ui_screenshot`, `ui_pointer`, `ui_menu_invoke`, `ui_set`, `control_call`.

## Reglas
1. **Parámetros:** `& $cli commands --json --filter <id>` muestra rangos y valores por defecto (por ejemplo `filter.cameraRaw`). Con MCP: `command_list` con `filter`. Las claves desconocidas de la herramienta dan error -32602; los `params` de cada comando los valida el propio comando.
2. **Experimentar sobre una copia:** antes de probar, `command_run {"id":"image.duplicate","params":{}}` o `history.newDocument`.
3. **No destructivo primero:** usar `layer.newAdjustmentLayer.*` (curves, levels, hueSaturation, vibrance…) antes que `image.adjustments.*`, que modifica píxeles. `filter.cameraRaw` sí modifica la capa activa.
4. **El orden importa:** los filtros actúan sobre la capa activa. Una capa de ajuste nueva pasa a ser la activa, así que hay que aplicar los filtros de píxel antes de crearla o volver a seleccionar la capa con `doc_select`.
5. **`command_batch` no es atómico:** si falla, los pasos anteriores quedan aplicados. Revisar con `doc_inspect` y deshacer con `edit.undo`, una vez por entrada de historial.
6. **Revisar el resultado:** usar `render_preview` y mirar la imagen tras cada bloque de cambios. Comparar con el original.
7. **Formatos:** `.psd` o `.pcraft` conservan las capas; JPG y PNG aplanan (la CLI avisa con "layers flattened"). Entregar el PSD con capas y además un JPG/PNG.
8. **Parámetros mal escritos dentro de `params` se ignoran sin error** (por ejemplo `select.modify.contract {"by":2}`: la clave correcta es `radius`). Consultar siempre con `--json`.
9. **Quitar fondo:** para fotos, `layer.removeBackground {"refine":true}` (máscara a partir de Select Subject). **Para pixel art o ilustración sobre un fondo liso del mismo color que los contornos o el tramado, fallan tanto `removeBackground` como `select.magicWand`:** cortan bordes, dedos y esquinas, porque se cuelan por los píxeles negros del tramado. Lo que funcionó fue una máscara por forma con Python/PIL:
   1. Marcar como objeto lo que no es fondo (`max(r,g,b) > 8`).
   2. Hacer un cierre morfológico (`MaxFilter(13)` y luego `MinFilter(13)`).
   3. Rellenar el fondo con `ImageDraw.floodfill` desde las cuatro esquinas; lo que no se rellena es el objeto (incluidos los huecos interiores).
   4. Usar ese resultado como `putalpha`.

   Verificar siempre componiendo sobre magenta (`alpha_composite` sobre un fondo `(255,0,255)`) y ampliando los bordes con zoom.
10. **CLI en Windows:** pasar el JSON de `--params` **desde Bash**, no desde PowerShell 5.1, porque PowerShell quita las comillas (error `key must be a string`).

## CLI rápida (desde Bash)
```bash
CLI="photocraft-cli"   # o su ruta completa si no está en el PATH
"$CLI" info foto.jpg --compact
"$CLI" commands --filter curves
"$CLI" run foto.jpg --cmd filter.cameraRaw --params '{"highlights":-40,"shadows":35,"vibrance":25}' \
  --cmd layer.newAdjustmentLayer.curves --params '{"points":[[0,8],[64,52],[192,206],[255,250]]}' --out foto.psd
"$CLI" convert foto.psd foto.jpg --quality 90
"$CLI" batch --actions grade.json --in ./raw --out ./graded
```

## Comandos útiles verificados
| Comando | Parámetros clave |
|---|---|
| `filter.cameraRaw` | exposure ±5, contrast/highlights/shadows/whites/blacks/clarity/dehaze/vibrance/saturation ±100, `gradeShadows/Midtones/Highlights {hue, sat, lum}`, `hslHue/hslSat/hslLum [8]`, sharpen*, noise*, grain*, vignette* |
| `layer.newAdjustmentLayer.curves` | `points [[in,out],…]` 0..255; `red/green/blue` por canal |
| `layer.newAdjustmentLayer.hueSaturation` | hue ±180, saturation/lightness ±100, por rango `reds…magentas {hue, saturation, lightness}`, colorize |
| `layer.newAdjustmentLayer.vibrance` | vibrance, saturation ±100 |
| `filter.sharpen.smartSharpen` | amount 1..500, radius 0.1..64, reduceNoise 0..100 |
| `filter.blur.gaussianBlur` | consultar con `--json` |
