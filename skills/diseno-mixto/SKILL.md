---
name: diseno-mixto
description: Flujo mixto (SVG nativo + VectorCraft) para crear gráficos vectoriales con buen acabado y poco gasto. Usar cuando se pida un logo, emblema, icono, insignia, ilustración vectorial o exportar un SVG a PNG o PDF, o cuando haya que decidir entre hacerlo nativo o con las apps Craft (VectorCraft, PhotoCraft, DesignCraft, FigCraft).
---

# Diseño mixto

**Regla:** dibujar en SVG nativo; usar VectorCraft para abrir, revisar y exportar.
La app no mejora el diseño. La calidad sale de las decisiones de diseño y de mirar el render y corregir.

## Requisitos y detección

No asumas rutas ni sistema operativo. Comprueba qué hay, en este orden:

1. Herramientas MCP `vectorcraft` en la sesión (búscalas con ToolSearch si están diferidas).
2. Si no, un navegador basado en Chromium (ver "Sin VectorCraft").
3. Si tampoco, entrega el SVG y di que no pudiste revisarlo visualmente.

Para instalar VectorCraft como MCP: `mcps/instalar-apps-craft.md` del repositorio ai-workflows.

## Flujo

1. **Encargo.** Define entregable (SVG, PNG, PDF), tamaño y uso. Pregunta solo si cambia el resultado.
2. **Dibujar.** Escribe el SVG completo de una vez, con `viewBox`, degradados, `clipPath` y `textPath` según haga falta.
3. **Revisar.** `mcp__vectorcraft__open_file` + `mcp__vectorcraft__render_preview` (`max_side` 600).
4. **Corregir.** Busca huecos entre formas que deben tocarse, texto cortado o descentrado, contraste y márgenes. Edita el SVG (no la app), y repite el paso 3 hasta que no quede nada.
5. **Ampliar antes de dar por bueno.** Si hay texto o curvas, mira los bordes ampliados, no solo la imagen entera.
6. **Exportar** con `mcp__vectorcraft__export`:
   - PNG: `scale: 2` (o más según el uso).
   - PDF para imprenta: `options: {"advanced": {"outlineText": true}}`.
7. **Entregar.** Deja los archivos dentro del proyecto actual e indica sus rutas.

## Detalles de VectorCraft

- El servidor solo lee y escribe en las carpetas que se le autorizaron (salen en sus instrucciones o en el error). Guarda en la carpeta del proyecto; si la rechaza, exporta a una autorizada y copia el archivo al proyecto.
- El documento abierto puede perderse si el servidor se reinicia: vuelve a abrir el SVG.
- Cada `open_file` abre un documento nuevo; reábrelo después de cada edición del SVG.

## Coste

- Carga de una vez solo `open_file`, `render_preview` y `export` (con ToolSearch si están diferidas).
- No explores el catálogo (`command_list`) salvo que necesites una función concreta, y entonces con `filter` y `brief: true`.
- No dibujes forma por forma en VectorCraft: en la prueba gastó unas 3 veces más solo en dibujar, y unas 20 veces más contando la preparación (estimado por tamaño de texto).

## Cuándo sí usar funciones de la app

Desplazar trazados, degradados de malla, distorsión, calco de imagen, CMYK o formatos AI/EPS. Si hay varios pasos, agrúpalos en `command_batch`.

## Solo nativo

Cuando el entregable es el propio SVG (p. ej., un icono para una web) y no hace falta PNG ni PDF.

## Sin VectorCraft

Localiza un navegador Chromium instalado (Chrome, Edge o Chromium). Renderiza al triple y reduce al tamaño final con interpolación bicúbica: la captura directa a 1x puede dejar halos de color en el texto.

```bash
"<navegador>" --headless --disable-gpu --hide-scrollbars --force-device-scale-factor=3 \
  --window-size=<ancho>,<alto> --screenshot="<salida-3x.png>" "<URL file:// del SVG>"
```

## Otros trabajos (según funciones anunciadas, sin probar)

| Trabajo | Herramienta |
|---|---|
| Retoque de fotos | PhotoCraft |
| Folletos, revistas, varias páginas | DesignCraft |
| Interfaces con diseño editable | FigCraft (código si el destino es el producto) |
| Pixel art, sprites | PixelLab |

Comprueba la versión instalada antes de juzgar sus resultados.

## Base de estas reglas

Dos pruebas pequeñas en Windows (2026-12-22) (un emblema con texto curvo y un icono de 5 formas):

- El mismo SVG se veía casi igual en Edge y en VectorCraft, pero VectorCraft dio bordes de texto limpios a la primera.
- Un error de dibujo (franja bajo una montaña) salió igual en ambos.
- Memoria: VectorCraft ~51 MB de pico; Edge ~240 MB.
- No se probó ilustración compleja ni las funciones avanzadas. Ajusta la skill si la experiencia dice otra cosa.
