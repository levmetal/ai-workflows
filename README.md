# ai-workflows

Skills y documentos para flujos de trabajo con IA en [Claude Code](https://claude.com/claude-code), centrados en diseño con las apps Craft. Se instala como plugin.

## Instalación

```bash
claude plugin marketplace add levmetal/ai-workflows
claude plugin install ai-workflows@ai-workflows
```

Abre una sesión nueva para que carguen las skills. Si ya las tienes copiadas en `~/.claude/skills`, no instales el plugin: quedarían duplicadas.

## Skills

| Skill | Para qué sirve | Necesita |
|---|---|---|
| [`diseno-mixto`](skills/diseno-mixto/SKILL.md) | Logos, emblemas, iconos e ilustración vectorial: dibuja en SVG, revisa y exporta | VectorCraft (o un navegador Chromium) |
| [`designcraft`](skills/designcraft/SKILL.md) | Carteles, folletos, revistas y PDF maquetados | DesignCraft |
| [`photocraft`](skills/photocraft/SKILL.md) | Retoque de fotos, color, máscaras y PSD | PhotoCraft |

El plugin **no instala las apps**. Para instalarlas y registrarlas como servidores MCP, sigue [esta guía](mcps/instalar-apps-craft.md).

## Uso

Pide la tarea en lenguaje normal y la skill correspondiente debería activarse:

> Hazme un logo para una cafetería y expórtalo a PNG.

O invócala por su nombre:

```
/ai-workflows:diseno-mixto
/ai-workflows:designcraft
/ai-workflows:photocraft
```

## El flujo mixto

```
dibujar en SVG  →  revisar el render  →  corregir el SVG  →  exportar con VectorCraft
```

La app no mejora el diseño por sí sola: la calidad sale de mirar el resultado y corregirlo. VectorCraft aporta un buen acabado al exportar y funciones como desplazar trazados o preparar PDF para imprenta. Los resultados de las pruebas están en [Nativo frente a VectorCraft](guias/nativo-vs-vectorcraft.md).

## Actualizar

```bash
claude plugin marketplace update ai-workflows
claude plugin update ai-workflows@ai-workflows
```

## Estructura

| Carpeta | Contenido | Se carga con el plugin |
|---|---|---|
| `skills/<nombre>/SKILL.md` | Flujos que se activan según la tarea | Sí |
| `agents/<nombre>.md` | Subagentes con un rol concreto (vacía por ahora) | Sí |
| `commands/<nombre>.md` | Comandos `/` (vacía por ahora) | Sí |
| `mcps/` | Instalación e inventario de servidores MCP | No |
| `prompts/` | Prompts reutilizables (vacía por ahora) | No |
| `guias/` | Comparativas y aprendizajes | No |
| `plantillas/` | Puntos de partida para [skills](plantillas/SKILL.plantilla.md) y [agentes](plantillas/agente.plantilla.md) | No |

## Añadir un documento

1. Clona el repositorio: `git clone https://github.com/levmetal/ai-workflows`
2. Parte de una plantilla y guarda el archivo en su carpeta.
3. Si cambia algo que carga el plugin, sube la versión en `.claude-plugin/plugin.json`.
4. Haz el commit y súbelo.

### Commits

[Conventional Commits](https://www.conventionalcommits.org/es/): `tipo(categoria): descripción`

- **Tipos:** `feat`, `fix`, `docs`, `refactor`, `chore`.
- **Categorías:** `skills`, `agents`, `commands`, `mcps`, `prompts`, `guias`, `plantillas`.

Ejemplo: `feat(skills): agregar skill de diseño mixto`

### Reglas

- **Agnóstico:** sin rutas de una máquina ni nombres de usuario. Cada skill detecta las herramientas disponibles, usa marcadores `<así>` y dice qué hacer si falta algo.
- **Seguro:** sin claves, tokens, contraseñas ni datos de clientes.
- **Propio:** lo de terceros se anota con su enlace.

## Estado

Proyecto personal en evolución. Las skills se han usado en Windows; en macOS y Linux no están probadas.
