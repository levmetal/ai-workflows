# Nativo frente a VectorCraft

Dos pruebas pequeñas (2026-12-22): un emblema con texto curvo y un icono de 5 formas.

| Aspecto | Resultado |
|---|---|
| Diseño | Igual por ambas vías |
| PNG exportado | VectorCraft limpio a la primera; la captura de Edge dejó halos en el texto |
| Memoria pico | VectorCraft ~51 MB; Edge ~240 MB |
| Tokens al dibujar (estimado) | VectorCraft ~3 veces más; ~20 veces con la preparación |

**Conclusión:** dibujar en SVG nativo y usar VectorCraft para revisar y exportar. Ver `skills/diseno-mixto`.
